---
commitHash: d8a3796249f56378bb419d59f1ec90c836ffc041
branch: refactor-github-rate-limiting-subsystem
author: foster.han
date: 2026-06-08T03:01:07.000Z
type: commit
commitType: amend
---
# Closes JOLLI-1696: Refactor GitHub rate-limiting to composable gate pipeline with GCRA buckets, quota mirror, and circuit breaker

- **Commit:** `d8a3796249f56378bb419d59f1ec90c836ffc041`
- **Branch:** `refactor-github-rate-limiting-subsystem`
- **Author:** foster.han
- **Date:** June 8, 2026 at 3:27 PM
- **Duration:** 1 day
- **Changes:** 57 files changed, +4281 insertions, −3029 deletions
- **Conversations:** 75 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2445](https://jolli.ai/very/articles?doc=2445)

---

## Plans & Notes

- [GitHub Rate-Limiting Subsystem Refactoring Plan (JOLLI-1597)](https://jolli.ai/very/articles?doc=2444)

## Quick recap

The GitHub rate-limiting subsystem was rebuilt from the ground up. The previous implementation used a local hourly fixed-window counter that ignored the quota information GitHub returns in every response, causing boundary bursts and missed rate-limit signals. The new system mirrors GitHub's actual remaining quota from response headers into Redis, keyed per installation and per resource bucket, and uses sliding token buckets for all local smoothing. A single admission loop in the gateway now handles all wait and fail-fast scheduling, waits the full retry duration reported by GitHub, and carries that duration on timeout errors so job queues can reschedule precisely.

Several bugs in the new pipeline were caught and fixed before the code shipped. The circuit breaker's half-open state previously admitted every concurrent request as a probe, which could flood a recovering GitHub installation; it now enforces a single probe via a Redis lease that expires naturally if the probe result is lost, preventing the breaker from getting permanently stuck. A Redis failure during post-operation quota reconciliation could also turn a successful GitHub write into a thrown error, causing callers to retry operations that had already completed; response feedback is now best-effort and failures are logged without affecting the operation result. The circuit breaker was also found to be keyed only by installation identity, meaning a REST search quota exhaustion would halt git clone and fetch operations for the same installation; each traffic type and REST resource bucket now maintains an independent circuit. The per-process concurrency cap that protects the system when Redis is unavailable was corrected to be a true singleton across all gateway clients, closing a path where two long-lived clients could together admit twice the intended maximum load.

Two access-control and usability issues on the frontend and API layer were also addressed. API routes that listed GitHub installations and repositories for a space were returning tenant-wide data, allowing any user with edit access to one space to enumerate the GitHub bindings of every other space in the organization; both routes now filter their responses to the single installation the space has explicitly connected. The frontend concept of "read-only git spaces," inherited from an older external git mirror feature, was removed: web editing, comments, and version history are now available in git-backed spaces, with the edit lock narrowed to apply only during an active repository switch.

Three security and correctness bugs found during code review were fixed alongside the larger refactoring work. The repository-enable endpoint now verifies that the installation identifier supplied by the caller matches the one recorded on the target space at connection time; previously a user with edit permissions could supply a different space's installation and probe or bind repositories through it. A comment was also added to flag an unresolved question about whether installations should be scoped to a tenant or to an individual org within a tenant, so the boundary can be confirmed and tightened in a follow-up.

The circuit breaker's close transition was restricted so that only the designated half-open probe can reset the breaker to a healthy state. Before this fix, a request that had been admitted while the circuit was still closed could return a successful response after a concurrent request had already opened the circuit, silently erasing the cooldown window and resetting the failure counter. The fix is encoded inside the atomic Redis script that manages breaker state, making it race-free across all nodes.

The quota mirror's cold-start behaviour was corrected so that the first real response from GitHub replaces the synthetic fallback reset time rather than being absorbed into it. The mirror now tags each snapshot as either a local estimate or an authoritative reading from GitHub's response headers, and the same-window reconciliation logic only applies when both the local and incoming readings are authoritative. Background tasks are no longer held past the point GitHub has already refreshed the quota window.

The broader refactoring replaced two legacy rate-limiter files with a pipeline of composable gate components. Each gate handles one concern and returns a structured decision with a rollback handle, so partial reservations are always cleaned up when a later gate denies a request. The quota mirror now uses GitHub's own response headers as the authoritative source for remaining quota, and sliding token-bucket windows replace the fixed windows that previously caused burst spikes at window boundaries.

---

## E2E Test (4)

### 1. Git-backed space: version history is now visible

**Preconditions:** Have a space that is connected to a GitHub repository (git-backed). Make sure you are logged in as a user with editor access to that space.

**Steps:**
1. Open the app and navigate to the git-backed space.
2. Open any document inside that space.
3. Look for the "History" or "Version history" panel — this may be in a side panel, toolbar, or right-click menu depending on your app layout.
4. Click to open the version history panel.
5. Check whether the history panel shows content (commits or versions) rather than a message saying history is unavailable.

**Expected Results:**
- The version history panel opens and displays the document's git history (a list of commits or versions).
- There is no message saying "Version history is not available for git-backed spaces."
- The panel behaves the same as it does for a non-git-backed space.

### 2. Git-backed space: comments are allowed on editable git-backed spaces

**Preconditions:** Have a git-backed space (connected to a GitHub repository) and a separate vault space. Be logged in as a user with access to both.

**Steps:**
1. Open the git-backed space and open any document inside it.
2. Look for the comments panel or the option to add a comment (often in a side rail or toolbar).
3. Verify that the comments panel is accessible and you can add or view comments.
4. Now open the vault space and open a document there.
5. Verify that the comments panel is also accessible in the vault space.

**Expected Results:**
- Comments are available and functional in the git-backed space — the panel is not locked or hidden.
- Comments are also available in the vault space as before.
- There is no error or "read-only" message blocking comments in the git-backed space.

### 3. Space GitHub installations list only shows the space's own connected installation

**Preconditions:** Have at least two spaces in the same organization, each connected to a different GitHub installation. Be logged in as an editor of one of those spaces (not an org admin).

**Steps:**
1. Open the settings or git-backing configuration panel for one of the spaces (the one you have editor access to).
2. Navigate to the section that lists connected GitHub installations or lets you pick a GitHub repository.
3. Check the list of GitHub installations shown.
4. Verify that only the installation connected to THIS space appears — not installations belonging to other spaces in the organization.
5. Repeat by opening the settings for the second space and checking its installations list shows only its own connected installation.

**Expected Results:**
- Each space's installation picker shows exactly one installation — the one that was connected to that specific space.
- Installations belonging to other spaces in the same organization are not visible.
- If a space has not yet connected any installation, the list is empty and the UI prompts the user to connect one.

### 4. Space GitHub repos list blocks access to another space's installation

**Preconditions:** Have two spaces in the same organization, each connected to a different GitHub installation. Be logged in as an editor of one space.

**Steps:**
1. Open the git-backing or repository settings for your space.
2. Navigate to the repository selection screen, which lists repositories for your space's connected GitHub installation.
3. Verify that repositories load correctly for your own space's installation.
4. Try to manually access the repository list for the OTHER space's installation — for example, by changing the installation ID in the URL to the other space's installation number.
5. Check what happens when you attempt to view repos for an installation that is not connected to your space.

**Expected Results:**
- Repositories load normally for your own space's connected installation.
- Attempting to access repositories for a different space's installation results in an access-denied response (a 403 error or a clear "not authorized" message in the UI).
- No repositories from the other space's installation are shown.

---

## Summaries (16)

### 01 · Circuit breaker scoped per traffic type to prevent cross-pipeline interference

**⚡ Why This Change**

When GitHub throttled any one type of request for an installation, the circuit breaker would also pause completely unrelated traffic — a REST quota exhaustion would halt git clone and fetch operations for the same installation.

**💡 Decisions Behind the Code**

- **Caller-supplied key over internal branching**: Making the key derivation a config parameter keeps the breaker gate itself free of pipeline-specific logic. Adding an internal flag or enum to select git vs. REST behavior would have coupled the gate implementation to the factory's topology, making future pipeline changes harder. A function parameter matches the pattern already used by the token-bucket gates in this codebase.
- **Per-resource REST scoping over per-installation scoping**: Scoping REST breakers by resource bucket (core, search, graphql) rather than by installation alone means exhausting one GitHub API quota cannot pause requests to a different bucket. Search quota exhaustion is common and should not affect primary API traffic; the trade-off is more Redis keys, but the isolation benefit is significant.

**✅ What Was Implemented**

- `CircuitBreakerGate.ts`: replaced the hardcoded key function with a caller-supplied `keyOf(ctx)` field on the config interface. The `check` and `onResponse` methods now derive the Redis key from this function on every call, removing the single shared key that caused cross-pipeline interference.
- `GitHubGatewayFactory.ts`: the git pipeline now passes a key scoped to installation identity under a `gh:breaker:git:` prefix, while the REST pipeline passes a key that additionally folds in the REST resource name (core, search, graphql, etc.) under `gh:breaker:api:`, giving each resource bucket its own independent circuit.
- `CircuitBreakerGate.test.ts` and `GatesRedisIntegration.test.ts`: updated all breaker construction sites to supply the now-required `keyOf` function, preserving existing assertion behavior.

**📁 FILES**
- `backend/src/services/github-gateway/gates/CircuitBreakerGate.ts`
- `backend/src/services/github-gateway/GitHubGatewayFactory.ts`

### 02 · Replace fixed-window rate limiters with composable gate pipeline and GCRA buckets `refactor`

**⚡ Why This Change**

The existing GitHub rate-limiting code used a local hourly fixed-window approximation that ignored the actual quota information GitHub returns in every response header, causing boundary bursts, missed rate-limit signals, and scattered sleep logic that was hard to reason about or test.

**💡 Decisions Behind the Code**

- **Server headers as truth source over local approximation**: The core architectural shift treats GitHub's response headers as the authoritative quota signal and uses local gates only for preventive smoothing and stampede prevention. The previous hourly fixed window was a local guess that diverged from reality, causing both over-admission (boundary bursts) and under-admission (ignoring remaining quota). Mirroring the real `remaining`/`reset` values means the system adapts to GitHub's actual state rather than a stale local estimate.
- **Two-phase check/rollback/release over single-phase acquire/release**: Every gate that consumes a resource returns a handle with both `rollback()` and `release()`. This was chosen over the previous pattern where a downstream failure left upstream tokens consumed with no way to refund them. The cost is slightly more complex gate implementations, but it eliminates an entire class of quota leak bugs present in the old code.
- **Admit loop outside the local concurrency slot**: Rate-limit admission runs before the per-process git concurrency slot is acquired. A call blocked waiting on a remote rate limit must not hold a local slot, or a flood of rate-limited class B/C calls would starve purely-local class A git operations. This ordering constraint was preserved from the old architecture and made explicit in the new one.

**✅ What Was Implemented**

- Deleted `GitHubApiRateLimiter.ts` and `GitHubGitRateLimiter.ts` entirely, replacing them with a composable gate pipeline (`gates/GatePipeline.ts`) whose individual gates (`ConcurrencyLeaseGate`, `SlidingTokenBucketGate`, `ServerQuotaMirrorGate`, `CircuitBreakerGate`) each implement a two-phase `check`/`rollback`/`release` contract. The pipeline short-circuits on the first deny and rolls back every already-acquired reservation, eliminating the previous leak where a downstream gate failure left upstream tokens consumed.
- `GitHubGateway.ts` was rewritten around a single `admit()` scheduler loop that waits the full `retryAfterMs` from the gate decision (no more 120-second truncation), throws `RateLimitTimeoutError` carrying `retryAfterMs` when the wait budget would be exceeded, and distinguishes `rollback` (operation never sent) from `release` (operation reached GitHub) so admitted-but-unsent requests no longer leak quota.
- `ServerQuotaMirrorGate.ts` mirrors GitHub's primary quota from `x-ratelimit-*` response headers keyed by `(appId, installationId, resource)`, with a configurable reserve floor that cuts off background traffic before interactive traffic, and a `decisionEnabled` flag for safe gray-release rollout.

**📋 Future Enhancements**

Consumer-side precise reschedule via `retryAfterMs` in `KeyedJobQueueService` was deferred: the gateway now correctly carries `retryAfterMs` on both error types, but wiring the job queue to use it for rescheduling was left as a follow-up to avoid breaking job processing without full mapping of that code path.

**📁 FILES**
- `backend/src/services/github-gateway/GitHubGateway.ts`
- `backend/src/services/github-gateway/gates/GatePipeline.ts`
- `backend/src/services/github-gateway/gates/ServerQuotaMirrorGate.ts`
- `backend/src/services/github-gateway/gates/SlidingTokenBucketGate.ts`
- `backend/src/services/github-gateway/GitHubGatewayFactory.ts`

### 03 · Circuit breaker single-probe enforcement and best-effort response feedback `bugfix`

**⚡ Why This Change**

The circuit breaker's half-open state admitted every concurrent request as a probe instead of exactly one, which could flood a recovering GitHub installation. Separately, a Redis failure during quota reconciliation after a successful GitHub write could turn that success into a thrown error, causing callers to retry operations that had already completed.

**💡 Decisions Behind the Code**

- **Probe lease with configurable timeout over a simple flag**: The probe is tracked as a Redis key with a TTL equal to the operation timeout rather than a simple boolean flag. If the probe's `onResponse` is lost due to best-effort handling, the lease expires naturally and a new probe is admitted, so the circuit breaker can never get permanently stuck in half-open. A simple flag with no expiry would require a separate cleanup mechanism.
- **Best-effort onResponse over propagating errors**: Response feedback (quota reconciliation, breaker state updates) is observability and smoothing work, not part of the operation's correctness contract. Propagating Redis errors from feedback would turn a successful GitHub write into a failure from the caller's perspective, likely triggering a retry of an already-completed mutation. The trade-off is that a Redis outage during feedback leaves the quota mirror slightly stale, which is acceptable given the mirror's conservative `min(local, header)` reconciliation.

**✅ What Was Implemented**

- `CircuitBreakerGate.ts` was updated to store a `probeUntilMs` lease in Redis when transitioning to half-open. The Lua script now has an explicit half-open branch that denies all requests while a probe is in flight and only admits a new probe after the lease expires, preventing the thundering-herd problem on circuit recovery.
- `GatePipeline.ts` `onResponse` was changed to best-effort: each gate's response handler is wrapped in an individual try/catch with a `log.warn` on failure, and errors are never propagated to the caller. A Redis blip during quota reconciliation or breaker close no longer masks the original operation result.

**📁 FILES**
- `backend/src/services/github-gateway/gates/CircuitBreakerGate.ts`
- `backend/src/services/github-gateway/gates/GatePipeline.ts`

### 04 · Fail-fast mode now returns immediately when local concurrency pool is saturated `bugfix`

**⚡ Why This Change**

When Redis was unavailable, front-door user requests in fail-fast mode fell through to a blocking local semaphore acquire, meaning those requests could wait up to the full timeout instead of immediately receiving a rate-limit response.

**💡 Decisions Behind the Code**

- **Non-blocking try-acquire over a timeout-bounded blocking acquire**: The fail-fast contract promises an immediate 429 to the caller. Any blocking acquire, even with a short timeout, violates that contract under load and wastes a thread. A non-blocking try is the only semantically correct implementation for fail-fast mode; the cost is that a saturated local pool in fail-fast mode always rejects rather than queuing, but that is the intended behavior for front-door traffic.
- **Saturation as a metric and throttled log rather than an error**: The local concurrency cap is a protective bound, not an error condition. Queuing behind it is expected under load. Surfacing it as a metric and a rate-limited warning rather than an exception or a silent block gives operators visibility without changing behavior or adding noise to normal operation.

**✅ What Was Implemented**

- `GitConcurrencyLimiter.ts` gained a `tryAcquire()` non-blocking method and a `stats()` occupancy snapshot method. `GitHubGateway.ts` `acquireLocalSlot` now checks the client mode before touching the fallback semaphore: `off` mode skips it entirely, `fail-fast` mode calls `tryAcquire()` and throws `RateLimitedError` immediately on failure, and only `wait` mode blocks.
- The same `stats()` addition enabled saturation observability: when the local pool is full and an operation is about to queue, a throttled `log.warn` is emitted and a `localConcurrencyQueued` metric is incremented, making a previously silent blocking condition diagnosable.

**📁 FILES**
- `backend/src/services/github-gateway/GitConcurrencyLimiter.ts`
- `backend/src/services/github-gateway/GitHubGateway.ts`

### 05 · Fix Redis-down fallback concurrency cap split across multiple gateway clients `bugfix`

**⚡ Why This Change**

The per-process concurrency limit meant to protect the system when Redis is unavailable was not actually process-wide. Each call to create a gateway client built a fresh set of limiters, so two long-lived clients could together admit roughly twice the intended maximum load on the exact failure path the limit was designed to bound.

**💡 Decisions Behind the Code**

Memoizing at the module level (a lazily initialized module variable) was chosen over dependency injection or a factory registry. The base dependencies are stateless with respect to per-client options — each client only varies its `resourceConfig` — and a module singleton is the simplest approach that cannot accidentally be bypassed by a new call site. This aligns with the existing comment in the codebase describing these objects as "process-global."

**✅ What Was Implemented**

`GitHubGatewayFactory.ts`: introduced a module-level memoized `getBaseDeps()` function that builds the shared limiters, token cache, and pipelines exactly once per process. `createGitHubClient` now calls `getBaseDeps()` instead of `buildBaseDeps()` directly, ensuring the fallback concurrency semaphore and the git concurrency limiter are true singletons regardless of how many client instances are created.

**📁 FILES**
- `backend/src/services/github-gateway/GitHubGatewayFactory.ts`

### 06 · Space-scoped GitHub installation proxy routes restricted to the bound installation `bugfix`

**⚡ Why This Change**

Two API routes that listed GitHub installations and repositories for a space were returning tenant-wide data, allowing any user with edit access to one space to enumerate the GitHub installations and repository bindings of every other space in the same organization.

**💡 Decisions Behind the Code**

Using the existing space metadata binding rather than adding a new database column was chosen for the fix. The space already stores its connected installation in metadata set at bind time, and every space-scoped read proxy can narrow through that value without a schema migration. Adding a column would have required a migration, DAO changes, and a backfill, all for a constraint that the metadata already expresses. The enforcement lives in the router rather than the database, but the router is the correct enforcement point for access control on these routes.

**✅ What Was Implemented**

- A `getConnectedInstallationId` helper was added to `SpaceRouter.ts` that reads the installation binding from the space's own metadata rather than querying the tenant-wide registry. Both proxy routes now call this helper: the installations listing filters the tenant-wide response to only the bound installation (returning an empty list when nothing is bound), and the repos route rejects requests for any installation ID that does not match the bound one with a 403.
- The `TODO` comment about adding a `bound_to_space_id` database column was removed and replaced with a note explaining that the metadata binding is the authoritative per-space link and the proxy routes now enforce it, making the column unnecessary.

**📁 FILES**
- `backend/src/router/SpaceRouter.ts`

### 07 · Remove legacy read-only git space concept blocking editing, comments, and history `bugfix`

**⚡ Why This Change**

The frontend had a concept of "read-only git spaces" inherited from an older external git mirror feature that was incorrectly blocking web editing, comments, and version history in the new git-backed spaces the current feature was designed to enable.

**💡 Decisions Behind the Code**

- **Preserve the repository-switch lock while removing the general read-only lock**: The old helper conflated two distinct conditions — legacy external git mirrors (permanently read-only) and spaces mid-repository-switch (temporarily read-only). Only the switch condition is still relevant. Removing the switch lock along with the legacy lock would have allowed edits during a repository switch, which could produce changes written to a half-configured binding that get lost or overwritten when the switch completes.
- **Allow comments and history for git-backed spaces**: The previous blocks on comments and history were inherited from the legacy mirror model where documents had synthetic identifiers that could not be resolved to database rows. The new git-backed spaces use real database document identifiers, so comments and history work correctly and the blocks were incorrect.

**✅ What Was Implemented**

- `isReadOnlyGitSpace` was deleted from `common/src/types/Space.ts`. All five call sites across `SpaceTreeNav.tsx`, `Spaces.tsx`, `CommentsRailPanel.tsx`, and `HistoryPanel.tsx` were updated: the tree edit lock was replaced with `isGitBackingSwitching` (locking only during an active repository switch), comments were changed to allow git-backed spaces while still blocking vault spaces, and the history panel's "not available" empty state was removed so git history is now visible.
- `HistoryPanel.content.ts` had its "Version history is not available for git-backed spaces" copy deleted, and `ArticleDraft.tsx` had a stale comment updated to reflect that git-backed spaces are now editable.

**📁 FILES**
- `common/src/types/Space.ts`
- `frontend/src/ui/spaces/SpaceTreeNav.tsx`
- `frontend/src/ui/CommentsRailPanel.tsx`
- `frontend/src/ui/rail/HistoryPanel.tsx`
- `frontend/src/ui/Spaces.tsx`

### 08 · Fix cross-space installation hijacking in repository enable endpoint `security`

**⚡ Why This Change**

A security review found that the endpoint for enabling a repository on a space accepted a caller-supplied installation identifier without checking whether that installation was actually bound to the target space. A user with edit permissions could supply a different space's installation identifier and probe or bind repositories through it.

**💡 Decisions Behind the Code**

- **Mirror the existing guard rather than centralising it**: The repository-list route already had the correct check. Replicating the same pattern in the enable route was the lowest-risk fix — it required no new abstractions and made the two routes visibly symmetric, making future audits easier. A centralised middleware approach was considered but deferred to avoid scope creep on a security fix.
- **Leave the org-scope boundary as a documented TODO**: Whether a GitHub installation should be scoped to a tenant or to an individual org within that tenant is a product-level question. Hardening the check without a confirmed answer risked breaking legitimate same-tenant cross-org flows. The decision was to document the ambiguity explicitly and defer the tightening until the intended boundary is confirmed.

**✅ What Was Implemented**

- `SpaceRouter.ts` now calls `getConnectedInstallationId` before passing the caller-supplied installation identifier to the core enable logic. If the identifier does not match the installation recorded on the space at connect time, the request is rejected with a 403 error. This mirrors the guard that already existed on the repository-list endpoint in the same file.
- A `TODO` comment was added to `connectGitBackingInstallationToSpace` documenting that the existing mapping check only rejects cross-tenant installations, not cross-org ones within the same tenant, and flagging it for a future product decision.

**📁 FILES**
- `backend/src/router/SpaceRouter.ts`

### 09 · Fix circuit breaker wiped by in-flight responses during cooldown `bugfix`

**⚡ Why This Change**

Under concurrent load, a request that was already in flight to GitHub could return a successful response after a separate request had just triggered a rate-limit and opened the circuit breaker. The successful straggler response was closing the breaker immediately, erasing the cooldown window and resetting the failure counter.

**💡 Decisions Behind the Code**

- **Guard at the Lua level rather than in application code**: The race condition exists between concurrent nodes sharing Redis state. Fixing it in application-layer TypeScript would still leave a window between the state read and the close call. Encoding the guard inside the atomic Lua script eliminates the race entirely, matching the pattern used for all other state transitions in this subsystem.
- **Only the half-open probe may close the circuit**: The half-open state is entered exactly once per cooldown expiry, and the probe is the only request admitted during that window. Restricting the close transition to that state means the cooldown duration and exponential backoff are always honoured, regardless of how many in-flight requests were already travelling when the circuit opened.

**✅ What Was Implemented**

- The Lua script that closes the circuit breaker in `CircuitBreakerGate.ts` was tightened so it only fires when the breaker is in the half-open probe state. Previously it fired whenever the breaker was not already closed, which included the open/cooling state. Now only the designated probe request can close the breaker; straggler successes from requests admitted before the circuit opened are ignored.
- A new integration test in `GatesRedisIntegration.test.ts` exercises the straggler scenario against a real Redis instance, confirming the breaker stays open after a clean response lands while the circuit is in the open state.

**📁 FILES**
- `backend/src/services/github-gateway/gates/CircuitBreakerGate.ts`

### 10 · Fix quota mirror holding synthetic reset past GitHub's real window boundary `bugfix`

**⚡ Why This Change**

On a cold start, the quota mirror seeded a local reset timestamp roughly one hour in the future as a safe fallback. When the first real response from GitHub arrived with an earlier reset time, the reconciliation logic treated the synthetic window as authoritative and kept the later local reset. Background tasks could be blocked for tens of minutes past the point GitHub had already refreshed the quota.

**💡 Decisions Behind the Code**

- **Distinguish fallback from authoritative state inside Redis rather than in application code**: The source marker travels with the quota hash in Redis, so every node in the cluster sees the same classification without coordination. An application-layer flag would require a separate read-then-write cycle and could race. Keeping the marker in the same atomic hash update was the only safe option in a multi-node deployment.
- **Adopt GitHub's reset wholesale on the first real header**: The alternative — always taking the later of the two resets — was the existing behaviour and the root cause of the bug. Taking the earlier (GitHub's) reset is conservative for rate-limit enforcement: it means the quota window closes sooner, which is safe. The only downside is that background tasks may be unblocked slightly earlier than the synthetic window would have allowed, which is the desired outcome.

**✅ What Was Implemented**

- `ServerQuotaMirrorGate.ts` now tags each quota snapshot with a source marker (`fb` for fallback-seeded, `hdr` for adopted from a real GitHub response header). The same-window reconciliation path — which preserves the later local reset — is now skipped when the local snapshot is still in the fallback state; instead the first real header is adopted wholesale, including GitHub's reset time.
- The Lua scripts for both the check and reconcile operations were updated to read and write the source marker atomically alongside the other quota fields. A new integration test covers the cold-start scenario, and the existing same-window reconciliation test was updated to first establish an authoritative snapshot before exercising the min-remaining logic.

**📁 FILES**
- `backend/src/services/github-gateway/gates/ServerQuotaMirrorGate.ts`

### 11 · Large-scale refactor of GitHub rate-limiting into composable gate pipeline `refactor`

**⚡ Why This Change**

The existing rate-limiting code used two separate files with duplicated logic, fixed time windows that caused burst spikes at window boundaries, ignored the quota information GitHub returns in every response header, and had no structured way to roll back partial resource reservations when a later gate in the chain denied a request.

**💡 Decisions Behind the Code**

- **Gates return decisions; the scheduler owns all waiting**: Earlier designs had each limiter sleep internally when it needed to back off. This scattered the retry logic across multiple files and made it impossible to enforce a single wait budget or propagate the precise retry delay to the job queue. Centralising the wait loop in one place also made it straightforward to distinguish "wait and retry" from "give up and reschedule" based on whether the remaining budget exceeds the required delay.
- **Two-phase reserve-then-rollback across the gate chain**: When a later gate in the pipeline denies a request, all earlier gates that already reserved capacity need to undo those reservations. The previous code leaked install-rate tokens whenever a per-repo gate fired. The explicit rollback handle on each gate decision makes the cleanup path mandatory and testable, and the integration tests assert that no reservation survives a pipeline rejection.
- **GitHub response headers as the quota truth source**: Local approximations of GitHub's hourly quota drifted across nodes and could not account for quota consumed by other processes using the same installation token. Using the headers GitHub returns on every response means the mirror converges to the real state within one request, and the cold-start fallback is only ever a temporary placeholder until the first real response arrives.

**✅ What Was Implemented**

- The two legacy rate-limiter files were deleted and replaced with a pipeline of independent gate components under `backend/src/services/github-gateway/gates/`. Each gate handles one concern (concurrency lease, sliding token bucket, quota mirror, circuit breaker) and returns a structured allow/deny decision with a rollback handle rather than sleeping or throwing internally. The gateway's admission loop is now the single place that waits, retries, or fails fast.
- `ServerQuotaMirrorGate.ts` and `SlidingTokenBucketGate.ts` use GCRA-style sliding windows implemented as single atomic Lua scripts, eliminating the fixed-window boundary bursts. The quota mirror reads `x-ratelimit-*` headers from every GitHub response and reconciles the local snapshot against them, making GitHub's own accounting the authoritative source rather than a local approximation.
- `GitHubGatewayAlerts.ts` was added to emit structured alert log entries for the three most operationally significant events: a real GitHub rate-limit hit, a circuit breaker opening, and a wait-budget timeout. Alert entries are deduplicated per installation over a configurable window to avoid log flooding.

**📋 Future Enhancements**

- `KeyedJobQueueService` should use the retry delay carried in the timeout error to reschedule jobs precisely rather than falling back to a fixed retry interval. This was deferred from the current commit.
- A read endpoint for the in-process metrics snapshot (`GitHubGatewayMetrics`) would make grey-area quota reconciliation observable without needing to read Redis directly. Deferred.
- Two legacy configuration keys with no remaining references (`GH_GATEWAY_ACTIVE_ENTRY_STALE_TIMEOUT_MS` and `GH_GATEWAY_UNBLOCKABLE_AFTER_MS`) were not removed in this commit; they predate this refactor and need a separate cleanup confirmation.

**📁 FILES**
- `backend/src/services/github-gateway/GitHubGateway.ts`
- `backend/src/services/github-gateway/GitHubGatewayFactory.ts`
- `backend/src/services/github-gateway/gates/Gate.ts`
- `backend/src/services/github-gateway/gates/GatePipeline.ts`
- `backend/src/services/github-gateway/GitHubGatewayAlerts.ts`

### 12 · ETag conditional GET cache avoids charging quota on repeated reads `feature`

**⚡ Why This Change**

GitHub does not charge primary quota for conditional GET requests that return a 304 Not Modified response, but the transport layer had no mechanism to send conditional requests or cache responses, so every read consumed quota even when the content had not changed.

**💡 Decisions Behind the Code**

- **Canonical query serialization over string concatenation**: Query parameters are serialized through `URLSearchParams` with sorted keys rather than joined as a raw string. A raw string is ambiguous when a value itself contains `&` or `=`, which would allow two different parameter sets to produce the same cache key and serve incorrect cached content. The `URLSearchParams` approach percent-encodes values, making the key unambiguous at the cost of slightly more computation per request.
- **Feature-flagged and allow-listed by default**: The ETag cache defaults to off (`GH_ETAG_CACHE_ENABLED=false`) and is intended to be rolled out path by path. GitHub only guarantees 304s don't count against quota for correctly authorized idempotent GETs, and serving a stale cached body to the wrong identity would be a correctness bug. The conservative default avoids that risk during initial rollout.

**✅ What Was Implemented**

- `EtagCache.ts` implements a Redis-backed cache keyed by a fully-qualified canonical key that includes installation identity, HTTP method, path, sorted query parameters, lowercased `accept` and `x-github-api-version` headers, and an anonymous/authenticated flag. The key design prevents cross-identity or cross-version cache pollution.
- `GitHubApiTransport.ts` was updated to inject `If-None-Match` on GET requests when a cached entry exists, capture the `etag` from fresh 2xx responses to populate the cache, and handle Octokit's 304 `RequestError` by returning the cached body marked `fromCache: true` with the live response headers. `ServerQuotaMirrorGate.ts` refunds the optimistic quota debit on a cache hit only when decision mode is enabled and the refund would not exceed the header-reported remaining value.

**📁 FILES**
- `backend/src/services/github-gateway/EtagCache.ts`
- `backend/src/services/github-gateway/GitHubApiTransport.ts`
- `backend/src/services/github-gateway/gates/ServerQuotaMirrorGate.ts`

### 13 · Ops alerting for severe GitHub rate-limit events with per-installation throttling `feature`

**⚡ Why This Change**

When GitHub rate-limited the application, when a circuit breaker tripped open, or when a request gave up waiting, there was no structured signal for operations staff to act on — only generic log lines that were hard to filter or alert on.

**💡 Decisions Behind the Code**

A structured log with a stable field marker was chosen over integrating a dedicated alerting service (Sentry, Slack webhook, email). The codebase had no existing oncall infrastructure beyond log aggregation, and adding a new dependency for alerting would increase operational surface area. A CloudWatch metric filter on `{ $.alert = "*" }` can page oncall from the existing log pipeline with no new infrastructure. The sink is behind an interface so it can be swapped for a richer implementation later without changing the gateway.

**✅ What Was Implemented**

- `GitHubGatewayAlerts.ts` introduces a `GatewayAlertNotifier` interface and a `createLogAlertNotifier` implementation that emits `error`-level structured logs with a stable `alert: <kind>` field. Alerts are throttled per `(kind, appId, installationId)` using an injected clock, so a storm of rate-limit responses produces at most one alert per installation per configurable window (`GH_ALERT_THROTTLE_MS`, default 5 minutes).
- `GitHubGateway.ts` fires alerts at three points: when GitHub itself returns a rate-limit response, when a circuit-breaker deny is encountered during admission, and when the wait budget is exhausted and a `RateLimitTimeoutError` is thrown.

**📁 FILES**
- `backend/src/services/github-gateway/GitHubGatewayAlerts.ts`
- `backend/src/services/github-gateway/GitHubGateway.ts`

### 14 · Lua script behavior verified against a real Redis instance in integration tests `test`

**⚡ Why This Change**

Every gate unit test mocked the Redis eval call, meaning the actual GCRA token bucket, concurrency lease, quota mirror, and circuit breaker Lua scripts had never been executed against a real Redis instance. Bugs in the Lua logic would pass all unit tests undetected.

**💡 Decisions Behind the Code**

Running integration tests against a real Redis instance rather than extending the mock-based unit tests was chosen for this layer of verification. The Lua scripts contain atomic operations, time-based token refill, and multi-key state transitions that cannot be meaningfully tested through mocks — a mock that returns a fixed value proves only that the JavaScript wrapper calls eval with the right arguments, not that the script produces correct results. The integration tests use a dedicated database number and self-skip when Redis is unavailable, so they are safe to run in CI environments that have Redis and are simply skipped in environments that do not.

**✅ What Was Implemented**

- `GatesRedisIntegration.test.ts` was added, connecting to a real Redis instance on database 15 (self-skipping when Redis is absent). It drives the actual Lua scripts for each gate: GCRA burst and refill behavior, lease capacity and TTL-based expiry, quota mirror cold-start seeding and same-window `min` reconciliation, 304 refund capping, and the circuit breaker's single-probe enforcement after the half-open window opens.
- `GitHubGatewayRedisIntegration.test.ts` was added to verify the full `admit → exec → onResponse` loop with real Redis and a factory-assembled pipeline, including priority-based quota floor enforcement and the no-leak guarantee after a gate denial.

**📁 FILES**
- `backend/src/services/github-gateway/gates/GatesRedisIntegration.test.ts`
- `backend/src/services/github-gateway/GitHubGatewayRedisIntegration.test.ts`

### 15 · Deprecated secondary-cooldown configuration key removed after rate-limiter deletion `tech-debt`

**⚡ Why This Change**

After the old fixed-window rate limiters were deleted, one configuration key they depended on remained in the schema with no consumers, creating dead configuration that could mislead future developers about how the system works.

**💡 Decisions Behind the Code**

Removing the key immediately rather than deprecating it was chosen because the key had zero references in the codebase after the limiter deletion — it could not be read by any running code. Keeping a dead configuration key risks future developers treating it as meaningful and writing code that reads it, or operators setting it expecting an effect. The circuit breaker keys that replace its function are already present and documented.

**✅ What Was Implemented**

`GH_API_SECONDARY_COOLDOWN_MS` was removed from `Config.ts`. The surrounding comment block was updated to explain that secondary-limit backoff is now handled by the circuit breaker via `GH_BREAKER_BASE_OPEN_MS` and `GH_BREAKER_MAX_OPEN_MS`, and that `GH_API_RATE_PER_HOUR` has been demoted to a cold-start fallback rather than a primary decision input.

**📁 FILES**
- `backend/src/config/Config.ts`

### 16 · Rate-limiting configuration documented in plain language with tuning guidance `docs`

**⚡ Why This Change**

The new rate-limiting subsystem introduced eleven new configuration keys alongside several existing ones, with no single reference explaining what each key controls, what the safe defaults are, or which keys should never be adjusted upward.

**💡 Decisions Behind the Code**

Writing the documentation in plain language with analogies (token bucket described as a water tap, circuit breaker as a fuse) rather than in technical terms was chosen after the first draft was judged too dense. The audience includes operators who need to tune the system under pressure without reading the source code, so the document prioritizes "what happens if I change this" over "how it is implemented internally."

**✅ What Was Implemented**

`RateLimitConfig.zh.md` was created in the gateway service directory. It covers all active configuration keys grouped by function (git remote limits, REST concurrency, quota mirror and priority, secondary limit prevention, circuit breaker, scheduling, ETag cache), with plain-language explanations of what each key controls, the default value, and guidance on whether and how to adjust it. Keys that correspond to hard GitHub limits are explicitly marked as unsafe to increase.

**📁 FILES**
- `backend/src/services/github-gateway/RateLimitConfig.zh.md`

---

*Generated by Jolli Memory · June 11, 2026 at 9:06 AM*