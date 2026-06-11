---
type: plan
slug: valiant-percolating-bonbon-815e433d
---

# Plan: Add Trace ID to Logs (JOLLI-1451 — client-side share)

> **⚠️ CONTRACT UPDATED — supersedes the "W3C `traceparent`" mechanism described
> below.** The backend trace contract changed (jolli-338, JOLLI-1451) and is **no
> longer W3C**. Clients must originate a **Jolli-private** trace, not a W3C one:
> - **Header name: `x-jolli-trace`** — NOT `traceparent`. (Using the W3C-reserved
>   `traceparent` name for a non-W3C value invites standards-aware middleboxes to
>   reject it.)
> - **Value: `<traceId>-<spanId>`** — 32-hex traceId, `-`, 16-hex spanId. **No
>   `00-` version prefix, no `-01`/`-00` trace-flags suffix.** version + flags
>   were dropped (constant / never consulted in our closed loop).
> - Function names are unchanged (`buildTraceparent` / `newTraceparent` /
>   `currentTraceparent`) — only the **emitted value and header name** change.
>
> Throughout this doc, read `traceparent` → `x-jolli-trace`, `00-…-01` →
> `<traceId>-<spanId>`, "W3C" → "Jolli-private". The concrete artifacts below
> (format, regex, header name) have been corrected in place.

## Context

JOLLI-1451 ("Add Trace ID to Logs") introduces a uniform `traceId` so all logs
from one request / SSE session / background job can be correlated, and so the
same id propagates **across services**. The issue's listed scope (`backend` /
`worker` / `common` / `frontend`) lives in the **separate** `github.com/jolliai/jolli`
backend repo. The attachment retitles the work as **"Add W3C trace context
propagation across HTTP, jobs, and logs"** — i.e. the mechanism is the W3C
`traceparent` header.

This `jolliai` repo (jollimemory CLI + VS Code + IntelliJ) is **not** in the
backend scope, but it is a **client / trace originator**: when the CLI/VS Code/
IntelliJ call the backend (LLM proxy, mb-sync, push), they start the trace. To
make end-to-end correlation actually work, this repo must:

1. Generate a W3C `traceparent` per logical operation and **inject it on every
   outbound *Jolli-backend* HTTP call** (client originates; backend adopts the id).
2. Stamp the same `traceId` into the **local `debug.log`** lines so a developer
   holding both the local log and the backend logs can line them up.

**Governing principle (refined during impl): a trace id only has value where it
can be analyzed — the Jolli backend.** Therefore:
- It is injected **only** on HTTP calls to the Jolli backend (LLM proxy, mb-sync,
  push, jolli-memory, cli-exchange). It is **never** sent to non-Jolli hosts:
  the direct-Anthropic SDK path and all `git push/fetch` to GitHub carry no
  trace header.
- It is **never persisted into git-synced content**. The local `debug.log` and
  the gitignored `.jolli/` queue entry are fine; baking it onto a
  `CommitSummary` (which is pushed to the orphan branch → GitHub → all devices,
  where the id can never be used) is not. → the earlier "surface traceId in the
  webview banner" idea was **dropped** for exactly this reason (see §5).

Confirmed decisions: **CLI + VS Code + IntelliJ** coverage; local `debug.log`
**does** carry the traceId; **client-originates W3C `traceparent`** (display does
not depend on the backend shipping first).

**Per-surface mechanism (right-sized):**
- **CLI** (hooks / queue worker / sync round / command) — a genuine multi-step,
  multi-call, trace-aware-logging operation → ambient `AsyncLocalStorage` via
  `runWithTrace`, read by the logger + the out-call sites with `currentTraceparent()`.
- **VS Code & IntelliJ** — standalone one-shot HTTP calls, no ambient operation,
  no trace-aware logging → just mint one `traceparent` per request
  (`newTraceparent()` in TS / `TraceContext.newTraceparent()` in Kotlin). No
  `runWithTrace` wrappers, no ThreadLocal.

> Cross-repo dependency (RESOLVED): the backend reads the **`x-jolli-trace`**
> request header with value `<traceId>-<spanId>` (jolli-338 `TraceMiddleware`,
> `TRACE_HEADER_NAME`). It does **not** read W3C `traceparent`. Out-call sites
> here must send `x-jolli-trace`, not `traceparent`.

---

## 1. New ambient trace-context module (CLI core)

**New file `cli/src/core/TraceContext.ts`** — the single source of trace state,
bundled into VS Code automatically (esbuild inlines `cli/src/**`).

- `generateTraceId(): string` — 16 random bytes → 32 lowercase hex, via
  `crypto.randomBytes` (Node; available in CLI + VS Code extension host). **Not**
  `Math.random`.
- `generateSpanId(): string` — 8 random bytes → 16 hex.
- `buildTraceparent(traceId, spanId): string` → `<traceId>-<spanId>` (Jolli-private
  2-segment; no `00-` version, no `-01` flags). Name kept for continuity.
- `AsyncLocalStorage<{ traceId: string }>` store (`node:async_hooks`).
- `runWithTrace(traceId, fn)` — run `fn` inside the ALS scope. Generates a
  traceId if none passed.
- `getCurrentTraceId(): string | undefined` — read the ambient id (used by Logger).
- `currentTraceparent(): string | undefined` — if a trace is active, return
  `buildTraceparent(currentTraceId, generateSpanId())`. **A fresh span id per
  call** (each outbound request is its own client span under the trace).

Tests: `cli/src/core/TraceContext.test.ts` — assert id formats via regex
(`^[0-9a-f]{32}-[0-9a-f]{16}$`), uniqueness across calls, that
`runWithTrace` propagates and nests, and that `currentTraceparent` is `undefined`
outside any scope.

## 2. Stamp traceId into local logs

**`cli/src/Logger.ts`**
- `formatLogMessage(level, module, message, args, traceId?)` — add an **optional
  explicit `traceId` param** (keeps the function pure/testable). When present,
  render `[trace=<id>]` after the module tag:
  `[ts] LEVEL [module] [trace=<32hex>] msg`.
- In `createLogger`'s inner `log()`, read `getCurrentTraceId()` and pass it to
  `formatLogMessage`. The 96 `createLogger` call sites are untouched.
- Update `cli/src/Logger.test.ts` for the new rendering (with and without trace).

VS Code's `vscode/src/util/Logger.ts` wraps the core logger, so it inherits the
trace rendering with no change.

## 3. Set the trace boundary (`runWithTrace`) — "one trace per logical operation"

> **Critical: the chain spans multiple processes.** `post-commit`
> (`PostCommitHook.ts:108`) enqueues a persisted `GitOperation` and **spawns the
> QueueWorker as a detached child** (`launchWorker`); the worker may chain-spawn a
> successor. `AsyncLocalStorage` does **not** cross processes, so the traceId
> must travel *with the work*, not just in ambient memory. Two propagation
> mechanisms:
>
> 1. **Queue-entry field (authoritative).** Add `readonly traceId?: string` to
>    `GitOperation` (`cli/src/Types.ts:137`) — it is already persisted in the
>    `git-op-queue/` entry file. The enqueuer (`PostCommitHook` and every other
>    enqueue site) generates the id and stamps it on the op. The worker drains an
>    entry and does `runWithTrace(op.traceId, …)` so the LLM/push calls for that
>    commit inherit the **enqueuer's** id. Old entries without the field →
>    worker generates one (back-compat).
> 2. **`JOLLI_TRACE_ID` env-var fallback.** When a process spawns a child
>    directly (not via the queue), pass the current id through the child's env;
>    the child's entry point seeds `runWithTrace` from it if present. Covers
>    direct spawns and keeps a hook's own logs tied to the op it enqueues.

Wrap the entry of each logical operation so everything beneath shares one id:

- **Git/agent hook processes** — at each hook entry main
  (`cli/src/hooks/PostCommitHook.ts`, `StopHook.ts`, …): adopt
  `JOLLI_TRACE_ID` if set, else generate; wrap the body in `runWithTrace`. The
  enqueue path stamps that same id onto `GitOperation.traceId`.
- **QueueWorker** `cli/src/hooks/QueueWorker.ts` — wrap **per drained queue
  entry** with `runWithTrace(op.traceId ?? generateTraceId())`, so each commit's
  summarize/consolidate run carries the id assigned when it was enqueued. Pass
  the id via `JOLLI_TRACE_ID` to any child it spawns.
- **Sync** `cli/src/sync/SyncEngine.ts` — wrap **per sync round** (its calls are
  not tied to a queue entry; a fresh id per round is correct).
- **CLI commands** `cli/src/Cli.ts` — wrap each command invocation (`runWithTrace`
  around `main()`, adopting `JOLLI_TRACE_ID` if a parent set it). A command is a
  real multi-step operation that emits many trace-tagged log lines and may make
  several backend calls, so the ambient scope is justified here.
- **VS Code / IntelliJ** — **no `runWithTrace`.** These make standalone one-shot
  HTTP calls with no ambient operation and no trace-aware logging, so wrapping
  buys nothing (each call would mint its own id anyway). They mint a fresh
  `traceparent` per request directly — see §4.

## 4. Inject `x-jolli-trace` on every outbound *Jolli-backend* call

Only Jolli-backend HTTP calls get the header. Each is a standalone request, so
the value is `currentTraceparent()` when inside an ambient CLI scope, or
`newTraceparent()` for VS Code / IntelliJ (no scope).

**CLI** (inside an ambient `runWithTrace` scope → `currentTraceparent()`, omitted
when no trace active):
- `cli/src/core/LlmClient.ts` `callProxy` headers — `POST /api/push/llm/complete`.
  **Proxy path only** — the direct-Anthropic SDK path gets no header.
- `cli/src/sync/BackendClient.ts` `request()` headers — all `/api/mb-sync/*`.
- `cli/src/auth/CliExchange.ts` — `POST /api/auth/cli-exchange` (optional / low-value).

**VS Code** — `buildJolliApiHeaders` in `JolliPushService.ts` calls
`newTraceparent()` directly (it's a standard Jolli API header, so it's built
there). Covers push + delete + `JolliMemoryApiService` (spaces + bindings) for
free. No params change, no `runWithTrace` wrappers.

**IntelliJ** — `core/TraceContext.kt` exposes only id generation +
`buildTraceparent` + `newTraceparent()` (no `ThreadLocal`, no ambient — IntelliJ
has no multi-call/log-correlation need). `services/JolliApiClient.kt` adds
`.header("x-jolli-trace", TraceContext.newTraceparent())` to `callLlmProxy` and
`pushToJolli`. Jolli-private 2-segment format identical to the TS module.

Tests: header present on Jolli-backend calls — `LlmClient.test.ts`,
`BackendClient.test.ts` (via the `fetchImpl` seam; absent with no scope),
`JolliPushService.test.ts`.

## 5. (Dropped) Surface traceId in the VS Code error banner

**Removed by design.** Surfacing the failed-run trace id required persisting
`summaryErrorTraceId` on `CommitSummary`, which `storeSummary` writes to the
orphan branch and Sync pushes to **GitHub** (and syncs to every device). A trace
id is only useful where it can be analyzed — the Jolli backend — so baking it
into permanent, shared, git-synced content (where it is stale and unusable)
violates the governing principle above. The id of a failed run still lives in the
local `debug.log` (`[trace=…]` tag) on the device that ran it, which is where a
diagnosing developer already is. The error banner keeps its existing
"failed → Regenerate" message, unchanged.

<details><summary>Original (rejected) approach</summary>

Add `summaryErrorTraceId` to `CommitSummary`, stamp it at the QueueWorker
failure path, clear in `Regenerator`, render a copyable line in
`SummaryErrorBanner.ts` + CSS. The existing data flow (`SummaryWebviewPanel`
builds the banner HTML → `SummaryScriptBuilder` injects it) needs no change — the id rides on the
  summary the banner already receives.
</details>

---

## Critical-rule compliance

- `git commit -s` (DCO) on every commit; no `Co-Authored-By` / 🤖 footer.
- `npm run all` must pass before commit; **CLI coverage floor 97%** — every new
  branch in `TraceContext.ts`, the Logger change, and the header-injection sites
  needs a test.
- Cross-package `../../../cli/src/...` imports in `vscode/src` are intentional —
  `TraceContext` / `newTraceparent` are imported that way; do not "clean up".
- Worktree-aware: ALS is per-process, no working-tree assumptions — safe.
- Keep the TS and Kotlin `TraceContext` **Jolli-private 2-segment** format
  (`<traceId>-<spanId>`, header `x-jolli-trace`) byte-for-byte identical, and in
  lockstep with the backend contract (jolli-338 `TraceContext.ts`). Same spirit
  as the parseJolliApiKey lockstep rule.

## Verification

1. `npm run all` (clean → build → lint → test) — green, coverage thresholds met.
2. CLI end-to-end (the cross-process check that proves §3): `cd cli && npm run
   build && npm install -g .`, run a real commit in a test repo with hooks
   enabled, then `grep trace= .jolli/jollimemory/debug.log` — confirm the
   **post-commit enqueue line and the detached-worker summarize/push lines for
   that same commit share one id** (i.e. the id stamped on `GitOperation.traceId`
   propagated across the process boundary), and that a second commit gets a
   distinct id.
3. Outbound header: assert in unit tests (via the `fetchImpl` seam / stub fetch)
   that `POST /api/push/llm/complete` and the `/api/mb-sync/*` calls carry a
   well-formed `traceparent`, and that the **direct-Anthropic path and git
   push/fetch carry none** (no leak to non-Jolli hosts).
4. VS Code: `JolliPushService` test asserts every Jolli API request carries a
   well-formed `traceparent`.
5. IntelliJ: `cd intellij && ./gradlew runIde`; trigger an LLM proxy call and
   confirm the request carries `traceparent` (capture or debug log).
6. Cross-repo: with a real backend, grep backend logs by the `traceId` printed in
   the local `debug.log` and confirm the client-originated id appears on the
   backend side (validates the propagation contract from §1).
