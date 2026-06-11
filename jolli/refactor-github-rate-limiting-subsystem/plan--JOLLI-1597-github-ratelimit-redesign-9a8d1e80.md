---
type: plan
slug: JOLLI-1597-github-ratelimit-redesign-9a8d1e80
---

# GitHub Rate-Limiting Subsystem Refactoring Plan (JOLLI-1597)

## 0. Reference Implementations (Every Decision Benchmarked Against Industry Practice)

| Source | Borrowed Concepts |
|:--|:--|
| **Octokit `@octokit/plugin-throttling`** (GitHub's official recommendation) | Separate callbacks for primary vs. secondary rate limiting; minimum interval for write requests; bucketing per installation |
| **Bottleneck** (underlying engine of Octokit throttling, de facto standard for Node cluster rate limiting) | `reservoir` = quota mirroring, `maxConcurrent` = concurrency, `minTime` = request interval, `priority` = priority, Redis+Lua cluster backend |
| **GCRA** (`throttled`, `go-redis/redis_rate`) | Single-value sliding window, atomic, no fixed-window 2× boundary burst |
| **GitHub REST best-practices documentation** | Write request interval ≥ 1s; avoid concurrent writes; check `retry-after` before `x-ratelimit-reset`; **304 responses from conditional requests (ETag) do not count against quota** |
| **Circuit breaker** (resilience4j / opossum) | Open a circuit breaker for installations that are repeatedly rate-limited, stopping requests to GitHub |

**Core Judgment**: GitHub already provides the ground truth for primary quota (`remaining`/`reset`) and secondary limit `retry-after` in every response header, free of charge. The current implementation discards all of this and approximates with a local hourly fixed window — exactly the problem Bottleneck's `reservoir` solved long ago. **The main thrust of this refactor = use server response headers as the source of truth; local logic only handles preventive smoothing and stampede prevention.**

---

## 1. Goals / Non-Goals

**Goals**: ① Mirror primary quota precisely using response headers, retiring the local hourly-window approximation; ② Recognize all rate-limiting signals (429 / 403+`remaining:0` / secondary / `retry-after`); ③ Replace fixed windows with a sliding token bucket to eliminate boundary bursts; ④ Have the rate limiter return a structured "decision," with wait/fail-fast scheduling lifted into a single unified loop; ⑤ Interactive traffic takes priority over background tasks; ⑥ Introduce ETags on the read path so 304s don't count against quota; ⑦ Eliminate duplicated logic across the two rate-limiter files.

**Non-Goals**: Do not change the A/B/C classification, do not change the ZSET lease core logic, do not change the token provider, do not introduce third-party rate-limiting libraries (reuse the existing Redis+Lua to avoid increasing bundle size / operational surface area).

---

## 2. Architecture Overview

```
 run(cmd) → GitHubGateway
              classify A/B/C → assemble Gate pipeline
              Scheduler(mode: wait | fail-fast):
                loop: d = pipeline.checkAll(ctx)
                      allow → exec → pipeline.onResponse(headers)
                      deny  → wait(d.retryAfterMs) | throw 429

 A: [LocalConc]
 B: [LocalConc, InstallLease, InstallBucket, RepoBucket, WriteSpacing, Breaker]
 C: [GlobalLease, InstallLease, QuotaMirror, EndpointPoints, WriteSpacing, Breaker]
        Each Gate = unified interface, single-segment atomic Lua
```

> **Note**: `WriteSpacing` and `EndpointPoints` both apply to class C — GitHub's secondary limits apply not only to git but also to REST: "content-generating requests ~80/min, ~500/h," "per-endpoint point budgets," and "write requests must be serialized with ≥ 1s intervals." Therefore `isWrite`/`cost` must be derived for `ApiCall` based on HTTP method (POST/PATCH/PUT/DELETE = write, higher cost), rather than the current behavior of only computing this for class B git operations and hardcoding `false` for class C (see `GitHubGateway.ts:194`, `GitHubGatewayClassifier.isWriteCall`).

---

## 3. Core Abstractions

**Decision interface** (replacing "throw exception / return null + sleep inside Gate"). **Every Gate that consumes a resource must return a reversible reservation handle** — concurrency gates, token buckets, and quota mirrors alike — otherwise we will repeat the current leak where "the class B install bucket has already been debited but the repo bucket fails with no rollback" (`GitHubGitRateLimiter.ts:162`). An explicit two-phase approach is used: `check` performs a **tentative reservation** and returns a handle with `rollback()`/`release()`; if any gate in `checkAll` denies, each already-acquired handle is individually `rollback()`ed.

```ts
export type GateDecision =
  | { allow: true; handle: GateHandle }                      // returned by every consuming Gate
  | { allow: false; retryAfterMs: number; reason: GateReason };

export interface GateHandle {
  /** Reverts this gate's reservation on overall admission failure (refills bucket token, INCRs quota back, ZREMs lease). */
  rollback(): Promise<void>;
  /** Called after op completes: concurrency gate releases slot; rate/quota gates are no-op (consumption should be retained). */
  release(): Promise<void>;
}

export interface Gate {
  readonly name: string;
  check(ctx: AcquireInput): Promise<GateDecision>;          // non-blocking / no throw / no sleep; tentative reservation
  onResponse?(ctx: AcquireInput, outcome: ResponseOutcome): Promise<void>;
}

export interface ResponseOutcome {
  status: number; rateLimited: boolean; retryAfterMs?: number;
  limit?: number; used?: number; remaining?: number;         // x-ratelimit-*
  resetAtMs?: number; resource?: string; secondary?: boolean;
  fromCache?: boolean;                                       // 304 hit: quota gate refunds the optimistic debit
}
export interface Clock { nowMs(): number; }                   // injected, controllable in tests
```

Two refund paths, clearly distinguished: ① **rollback** — a downstream gate denies during the admission phase, reverting this gate's tentative reservation; ② **onResponse + `fromCache`/304** — the op actually ran but GitHub did not charge quota (conditional request 304), so the quota gate `INCR remaining` to refund the optimistic debit. `Clock` injection solves the issue of `Date.now()/Math.random()` being restricted in script/test environments.

---

## 4. Individual Gate Designs

**4.1 `ServerQuotaMirror` (REST primary quota mirror, inspired by Bottleneck reservoir) ★ Most Critical**

What is stored goes beyond `{remaining, reset}` — `reserveFloor=10%` requires `x-ratelimit-limit`, and GitHub splits quota across multiple **resources** (core / search / graphql / integration_manifest…), identified by `x-ratelimit-resource`. Therefore:

- **Redis state**: `{limit, remaining, used, resetAtMs, resource}`, **key = `(appId, installationId, resource)`** — keying by installation alone is insufficient, as core and search buckets would pollute each other.
- `check`: if `now≥resetAtMs` → treat as new window, quota=limit → allow; if `remaining > floor` → optimistically `DECR` and return a `rollback`-capable handle → allow; otherwise deny, `retryAfterMs = resetAtMs - now`. `floor = priority==="interactive" ? 0 : ceil(limit * reserveFloorRatio)`.
- **Cold start** (no snapshot yet, common on process startup / key expiry): allow the **first** probe request (allow, limit falls back to configured default), and let its `onResponse` persist the real headers; other concurrent requests temporarily use the fallback window, avoiding "no snapshot = unlimited admission."
- **Window timing**: `onResponse` reconciles — if `header.resetAtMs > local resetAtMs`, treat as entering a new window and adopt the header values wholesale; within the same window, `remaining = min(local, header.remaining)` (prevents multi-node out-of-order overestimation).
- **Run in parallel observation mode before replacing `GH_API_RATE_PER_HOUR`** (see Phase 3) — confirm the mirror matches real headers before switching to decision mode and retiring the hourly window.

**Resolves issue #1 from the previous round (403 missed detection — the criterion is `remaining`, independent of whether the status is 403 or 429) and issue #3 (response headers unused).**

**4.2 `SlidingTokenBucket` (GCRA, fixes boundary bursts)**
Used for class B install req/min, repo read/s, push/min. Single-segment Lua, using `redis.call('TIME')` for a unified clock (**fixes cross-node clock skew**). Supports a `cost` parameter for point-based accounting — write operations have higher cost, which more closely matches GitHub's secondary limit billing than a binary `isWrite`.

```lua
-- KEYS[1]=bucket; ARGV: ratePerSec, burst, cost
local t=redis.call('TIME'); local now=t[1]+t[2]/1e6
local h=redis.call('HMGET',KEYS[1],'tk','ts')
local tk=tonumber(h[1]) or tonumber(ARGV[2]); local last=tonumber(h[2]) or now
tk=math.min(tonumber(ARGV[2]), tk+(now-last)*tonumber(ARGV[1]))
if tk<tonumber(ARGV[3]) then
  return math.ceil((tonumber(ARGV[3])-tk)/tonumber(ARGV[1])*1000)  -- >0 = deny, retryAfterMs
end
redis.call('HMSET',KEYS[1],'tk',tk-tonumber(ARGV[3]),'ts',now)
redis.call('PEXPIRE',KEYS[1],60000)
return 0  -- allow
```

**4.3 `ConcurrencyLease` (retain existing ZSET, minor changes)**
Clock changed to `redis.call('TIME')`; TTL still based on op duration (current approach is correct); on deny, return a short polling interval (~200ms) to the upper-level loop rather than sleeping inside the Gate.

**4.4 `CircuitBreaker` (formalizes existing cooldown, replaces two duplicate `waitOutCooldown` occurrences)**
Three states: CLOSED→OPEN→HALF-OPEN. The `retryAfterMs` in OPEN state uses GitHub's authoritative `retry-after`, **no longer overridden by a fixed 30s (fixes #2)**. Consecutive rate-limit events exponentially extend OPEN duration (reusing `util/Retry.ts` backoff + jitter).

**4.5 `WriteSpacing` (write request interval ≥ 1s, per GitHub's official recommendation) — class B git push + class C REST writes**
A `SlidingTokenBucket` instance with `rate=1/s, burst=1` — no new primitives needed. The "write" classification for class C is derived from HTTP method (POST/PATCH/PUT/DELETE), keyed by installation, serializing mutations.

**4.6 `EndpointPoints` (class C secondary point-budget limiting)**
GitHub REST secondary limits include "content-generating requests ~80/min, ~500/h" and per-endpoint point budgets. Expressed using `SlidingTokenBucket`'s `cost` parameter: read cost=1, write/content-generating cost is higher; bucket rate/capacity configured per GitHub documentation, keyed by installation. This is the primary mechanism for **preventing** secondary limits in class C (the Breaker is only a reactive fallback after hitting the wall).

---

## 5. Unified wait/fail-fast Scheduling (Fixes #5: 120s Truncation)

```ts
async function admit(pipeline, ctx, mode) {
  const deadline = clock.nowMs() + WAIT_BUDGET_MS;
  while (true) {
    const d = await checkAll(pipeline, ctx);        // any deny triggers rollback() on all acquired handles
    if (d.allow) return d.handle;                    // composite handle, unified release() after op
    if (mode === "fail-fast") throw new RateLimitedError(d.reason, d.retryAfterMs);
    // cooldown exceeds wait budget: don't wait idly — surface retryAfterMs so the queue can reschedule precisely (see below)
    if (clock.nowMs() + d.retryAfterMs > deadline)
      throw new RateLimitTimeoutError(d.reason, d.retryAfterMs);
    await sleep(d.retryAfterMs, ctx.signal);         // otherwise wait the real retryAfterMs, no longer min(…,120s)
  }
}
```

**Clarification of semantics (fixes Medium 4)**: This is not "unconditionally wait until cooldown ends." Cooldowns within budget are **waited in full** (no longer truncated with `min(…,120s)` as in the current code); **long cooldowns exceeding `WAIT_BUDGET_MS`** cause the worker to throw `RateLimitTimeoutError`, **carrying `retryAfterMs`**, which `KeyedJobQueueService` uses to reschedule precisely (replacing the current fixed `GH_GATEWAY_RATE_LIMIT_RETRY_AFTER_MS`, and fixing the existing issue where `RateLimitTimeoutError` loses `retryAfter`, see `GitHubGateway.ts:227`). In fail-fast mode, `retryAfterMs` is forwarded to the HTTP 429 `Retry-After` header. `checkAll` short-circuits in order and calls `rollback()` on failure — **incidentally fixing #4 (fail-fast leaks install-rate slots)**.

---

## 6. Priority / Quota Partitioning
`AcquireInput` gains `priority: "interactive" | "background"`. Front-door clients → interactive (`reserveFloor=0`); background jobs → background (`reserveFloor=10% limit`). When quota is tight, background tasks are cut off first and wait for reset, preserving the remaining quota for user-facing operations — a new capability that the current architecture cannot express.

## 7. ETag Conditional Requests (Reducing Quota on Read Path) — Boundaries Need Tightening (Medium 5)
Add `EtagCache` (Redis). `GitHubApiTransport` injects `If-None-Match` on GET requests; a **304 returns the cached body**. Four common pitfalls to watch for:

- **Cache key must be complete**: `appId:installationId:method:path:canonicalQuery` + **media type/`accept`**, **`x-github-api-version`**, and **auth identity and scope** that affect the response; also cache response headers (including `etag` and relevant `vary` fields). Omitting these will cause cross-identity/cross-version content to be served incorrectly.
- **Quota refund goes through onResponse**: admission still occurs before the transport layer; "304 doesn't debit quota" doesn't mean no debit at all — rather, an optimistic debit is made upfront, and `onResponse({fromCache:true})` causes `ServerQuotaMirror` to `INCR remaining` to refund it (see §3, two refund paths).
- **Octokit 304 must be normalized**: Octokit throws `RequestError` for non-2xx responses (including 304); `normalizeError`/transport must specifically catch 304 → retrieve cached body, mark `fromCache`, rather than treating it as an error.
- **Only correctly authorized idempotent GETs**: GitHub only guarantees that 304 responses to correctly authorized conditional requests don't count against primary quota; roll out via path allowlist, `GH_ETAG_CACHE_ENABLED` defaults to off.

High benefit for read-heavy paths (e.g., building repository lists), but belongs in the final phase and can be cut.

## 8. Observability and Degradation
Add `GitHubGatewayMetrics`: per-Gate `admitted/denied/cooldown` counters, per-installation `remaining` gauge, circuit breaker state (currently only `log.warn`). Degradation: when Redis is down, the API side retains an in-process fallback (local concurrency + token bucket); degrade-open does not mean unlimited.

## 9. Configuration (Following `Config.ts` configSchema/server)
Add `GH_API_RESERVE_FLOOR_RATIO` (0.10), `GH_ETAG_CACHE_ENABLED` (false), `GH_WRITE_MIN_SPACING_MS` (1000), `GH_API_POINTS_PER_MIN` (GitHub content-generating class ~80), `GH_API_POINTS_WRITE_COST`, `GH_BREAKER_MAX_OPEN_MS` (300000), `GH_API_LOCAL_FALLBACK_CONCURRENCY` (10); `GH_API_RATE_PER_HOUR` is demoted to a QuotaMirror cold-start / Redis fallback window and is no longer the primary decision input.

---

## 10. File-Level Inventory
**New**: `gates/Gate.ts`, `gates/ConcurrencyLeaseGate.ts`, `gates/SlidingTokenBucketGate.ts` (WriteSpacing/EndpointPoints/RepoBucket are all instances of this), `gates/ServerQuotaMirrorGate.ts`, `gates/CircuitBreakerGate.ts`, `GatePipeline.ts`, `EtagCache.ts`, `GitHubGatewayMetrics.ts` + corresponding `.test.ts` files.
**Modified**: `GitHubGateway.ts` (acquirePermit→admit, feedbackOnFailure→onResponse broadcast), `GitHubApiTransport.ts` (recognize 403+remaining:0, parse `x-ratelimit-limit/remaining/used/reset/resource`, catch and normalize 304, support HTTP-date in Retry-After), `GitHubGatewayClassifier.ts` (`isWriteCall`/`cost` derived from HTTP method for `ApiCall`, no longer only for git), `GitHubGatewayErrors.ts` (`RateLimitTimeoutError` carries `retryAfterMs`), `GitHubGatewayTypes.ts`, `GitHubGatewayFactory.ts` (assemble pipeline), `KeyedJobQueueService` (use surfaced `retryAfterMs` for precise rescheduling), `Config.ts`, `GitHubFrontDoorGateway.ts`/`GitBackingGateway.ts` (pass priority).
**Delete (after confirming no references)**: `GitHubApiRateLimiter.ts`, `GitHubGitRateLimiter.ts`, fixed-window functions in `GitHubGatewaySupport.ts` that have been superseded.

---

## 11. Phased Rollout (Each Phase Independently Releasable and Rollback-able)
- **Phase 0 | Stop the Bleeding (do first, standalone small PR)**: `normalizeError` recognizes 403+remaining:0; class C feedback uses `err.retryAfterMs ?? fixed value`; fix fail-fast slot leak. Zero architectural changes, immediately fixes #1/#2/#4.
- **Phase 1 | Introduce Gate Abstraction + Lift Scheduling**: **Wrap** the two existing rate limiters as Gates first (behavior unchanged) and run regression tests.
- **Phase 2 | Algorithm Upgrade**: ZSET→ConcurrencyLeaseGate (redis TIME), fixed window→SlidingTokenBucketGate, delete old support code.
- **Phase 3 | Quota Mirror + Priority**: ServerQuotaMirrorGate **in parallel observation mode first** (record only, no decisions, compare mirror vs. real headers) → once verified to match, switch to decision mode, replace hourly window + add priority/reserveFloor.
- **Phase 4 | Class C Secondary Prevention + ETag + Metrics + Local Fallback**: Add EndpointPoints/WriteSpacing to class C (observe and calibrate point values first), ETag, metrics, Redis fallback. All behind feature flags, deployed last.

## 12. Testing Strategy
Unit tests for each Gate with injected fake Clock + mock Redis: assert allow/deny boundaries, retryAfterMs, rollback leaves no leaks; GCRA asserts no burst exceeded; QuotaMirror asserts out-of-order takes min, reset crosses window, reserveFloor respects priority; Breaker asserts three-state transitions. Comply with `vite.config.ts` coverage thresholds; run `npm run all` only at the end per CLAUDE.md.

## 13. Risks and Rollback
| Risk | Mitigation |
|:--|:--|
| Cross-node out-of-order overestimation in quota mirror | onResponse takes `min`; optimistic debit, authoritative reconciliation |
| ETag cache returning stale content | Idempotent GETs only; 304 means latest; feature flag defaults to off |
| GCRA Lua behavior regression | Wrap old logic as Gate and run tests before switching algorithm in Phase 2 |
| Large one-shot change is hard to review | Strictly split into PRs per Phase 0→4, each independently rollback-able |
| Redis instability | Local fallback concurrency cap; degrade-open does not mean unlimited |
| Quota mirror missing the resource dimension | Key includes `x-ratelimit-resource`; core/search/graphql in separate buckets |
| Cold start with no snapshot = unlimited admission | Only the first probe request is admitted; others use fallback window; probe response persists real headers |
| EndpointPoints values don't match GitHub's actual billing | Phase 4: observe before deciding; point values and write cost are configurable, can be dry-run calibrated |
| Missing handle rollback causes leaks | Two-phase check→rollback/release; unit tests assert no residual state after any gate denies |

**Rollback**: Each phase is a standalone PR + configuration flag (`*_ENABLED`), allowing individual new Gates to be disabled and the old path restored.

---

## Open Questions
1. **Whether Phase 0 should land first on its own** — zero architectural changes yet fixes the most severe issues #1/#2/#4; recommended regardless of whether the larger refactor proceeds.
2. **Quota mirror vs. retaining the hourly window** — highest benefit but most substantial change; preference for aggressive replacement or parallel observation first then switch?
3. **ETag** is a nice-to-have; if GitHub call volume is low, this phase can be cut.

---

## 14. Gray-Release Findings + Observability/Alerting Additions (Post-Implementation Notes)

After running a local gray-release integration test (backend+worker connected to real GitHub running git-backing publish), two **design defects** were found and fixed, and an **operational alerting** mechanism was added per requirements.

### 14.1 Two Design Defects Fixed

| Defect | Problem | Fix |
|:--|:--|:--|
| **Local concurrency saturation is completely silent** | When `GH_GIT_GLOBAL_MAX_LOCAL` / `GH_API_LOCAL_FALLBACK_CONCURRENCY` is at capacity, `GitConcurrencyLimiter` silently queues with no logs and no metrics, making it impossible for operators to attribute "slowdowns/timeouts" to this limit | Added `stats()` to `GitConcurrencyLimiter` (active/max/queued); gateway `acquireLocalSlot` calls `recordLocalConcurrencyQueued()` + rate-limited `log.warn` (default: one per 5s) when about to queue. Added `localConcurrencyQueued` metric |
| **Admitted-but-unsent requests leak quota tokens** | Admission is outer, local slot is inner: requests that pass admission (tokens/quota already debited) but stall on a saturated local slot until the 120s timeout triggers an abort go through `release` (consumption retained) rather than a refund, wasting GitHub quota for requests that were never sent | Gateway `run` tracks `execState.executed` (set just before `coreExec` actually calls `transport.exec`); in finally: **not executed → `rollback()` (refund tokens/quota/lease), executed → `release()` (retain consumption)**. Abort mid-flight is conservatively treated as executed (better to over-debit than under-debit) |

> Note: The "admit outer, concurrency inner" ordering was not reversed — reversing it would reintroduce class A starvation by B/C (see §2 note). Queuing semantics are preserved; only observability and refund correctness are improved.

### 14.2 Operational Alerting (`GitHubGatewayAlerts.ts`)

Requirement: notify operators when rate limiting is triggered. Decision: **structured alert log sink** (zero new dependencies; AWS CloudWatch log alerts can directly match on the `alert` field), **severe events only**.

- `GatewayAlertNotifier.alert(kind, ctx)`, with **rate-limited deduplication** per `(kind, app, installation)` (`GH_ALERT_THROTTLE_MS`, default 5 min), logging at `error` level with a stable `alert:<kind>` marker field.
- Three categories of severe events, all **triggered from the gateway layer** (not coupled to individual gates):
  - `github-rate-limited`: real GitHub rate limit hit (429 / 403+remaining:0 / secondary) — `execAndReport` error path.
  - `circuit-open`: admit receives a denial with `reason==="breaker"` (circuit breaker tripping open).
  - `wait-timeout`: before admit throws `RateLimitTimeoutError` when the wait budget is exhausted.
- Sink is pluggable: default is logging; to add Slack/webhook/email/Sentry later, simply replace `createLogAlertNotifier` with the corresponding implementation — trigger points and throttle logic remain unchanged.

### 14.3 Configuration / File Additions

- New: `GH_ALERT_THROTTLE_MS` (300000).
- Removed: `GH_API_SECONDARY_COOLDOWN_MS` (old fixed cooldown, superseded by the circuit breaker; the only deprecated configuration in this refactor).
- New file: `GitHubGatewayAlerts.ts` (+test). Modified: `GitConcurrencyLimiter` (stats/tryAcquire), `GitHubGateway` (saturation observability + rollback/release semantics + alert triggering), `GitHubGatewayMetrics` (localConcurrencyQueued), `GitHubGatewayFactory` (assemble notifier), `Config.ts`.
- Accompanying plain-language documentation: `backend/src/services/github-gateway/RateLimitConfig.zh.md`.

### 14.4 Verification

Unit tests + real Redis integration tests (gate Lua, gateway end-to-end, priority floor, rollback leaves no leaks, circuit breaker single-probe) all green; backend `tsc` 0 errors; coverage thresholds met. Real integration test: quota mirror snapshot persisted from GitHub response headers (limit=5000/remaining reconciled in real time), both GCRA buckets + lease + circuit breaker active under real git-backing traffic, gateway zero errors.

### 14.5 Remaining Follow-ups (Not Yet Done)

- `KeyedJobQueueService` using `RateLimitTimeoutError.retryAfterMs` for precise rescheduling (currently only generic failure retry).
- Read-only query endpoint for `GitHubGatewayMetrics` (for gray-release reconciliation; currently only in-process snapshot / log inspection).
- Two legacy zero-reference configs `GH_GATEWAY_ACTIVE_ENTRY_STALE_TIMEOUT_MS` / `GH_GATEWAY_UNBLOCKABLE_AFTER_MS` (not introduced by this refactor; to be addressed separately).