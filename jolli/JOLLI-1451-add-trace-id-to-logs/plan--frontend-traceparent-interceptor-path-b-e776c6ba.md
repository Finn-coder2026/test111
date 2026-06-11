---
type: plan
slug: frontend-traceparent-interceptor-path-b-e776c6ba
---

# Plan: Surface backend-echoed `traceId` on the frontend

> Follow-up to **JOLLI-1451** (W3C trace context on backend logs). Backend-only
> JOLLI-1451 is complete; track this as its own ticket.

> **Direction chosen (after review):** read the `traceId` the backend already
> echoes on each response and surface it in the browser — **do NOT** send a
> frontend-minted `traceparent`. Rationale in "Why this over the send-interceptor".

## Goal

When a frontend API call fails, emit a browser log line carrying the **backend's
`traceId` for that exact request**, so a developer can copy the ID and grep
`backend/dev.log` (and prod logs) for every server log line of that request.

Today nothing on the frontend exposes the trace, so correlating a browser-side
failure to its backend logs means guessing by timestamp/path.

## Why this over the send-interceptor (Path B as originally drafted)

The backend **already mints a unique per-request `traceId` and echoes
`traceparent` on every response** (`TraceMiddleware.ts:30`,
`res.setHeader(...)`). Therefore:

- **No frontend minting/sending is needed** to identify a request — the server
  ID already does, and the browser can just read it back.
- **Reading the response** avoids every risk the send-path carried: no rebuilding
  of `init` (30/44 calls use `credentials: "include"`), no `Request`-clone
  edge cases, no same-origin header-leak concern on outgoing requests. Those
  review blockers simply disappear.
- It directly serves the real use case ("a failure happened, here's the ID, go
  find the logs").

**A frontend-minted, sent `traceparent` is only required for cross-request
grouping** (one user action = one trace across its N requests). That needs
action-boundary instrumentation and is a larger, separate ticket — explicitly
**deferred**, not part of this work.

## Reusable helper (already isomorphic, already barrel-exported)

`common/src/util/TraceContext.ts` (via `common/src/index.ts`,
`export * from "./util/TraceContext"`) → importable from `jolli-common`:

- `parseTraceparent(value)` → `{ traceId, spanId, … } | null` — parse the echoed
  header to pull out the `traceId`. Browser-safe, no Node deps. Tree-shakeable;
  negligible bundle cost.

## CORS note

Reading a response header via `fetch` requires the header to be readable. All 44
calls are **same-origin** (verified) so every response header is readable. If a
cross-origin first-party endpoint is ever added, the server must include
`traceparent` in `Access-Control-Expose-Headers` for the read to work.

---

## Work items

### 1. NEW `frontend/src/util/TraceIdReporter.ts` (~35 lines)

Mirror the proven `RateLimitInterceptor.ts` pattern — wrap `window.fetch`, but
inspect the **response** (no outgoing mutation):

- `installTraceIdReporter(): void` — idempotent (guard on captured
  `originalFetch`); binds current `window.fetch`, returns a wrapper that:
  1. `await`s the real fetch,
  2. for **same-origin `/api` (and `/auth`)** responses that are **not ok**
     (`!response.ok`, i.e. 4xx/5xx), reads `response.headers.get("traceparent")`,
  3. `parseTraceparent(...)` → on success, logs via the frontend logger with a
     structured `traceId` field, e.g.
     `log.warn({ traceId, status, url }, "API request failed")`,
  4. returns the original `response` untouched (pure side-effect; never swallow
     or alter the response/body).
- `uninstallTraceIdReporter(): void` — restores original (test teardown).

Design choices:
- **Errors only by default** (`!response.ok`) to avoid log noise on every call;
  trivially flippable to all responses behind a `LOG_LEVEL`/debug flag later.
- **Never throw from the wrapper** — wrap the read/log in try/catch so a logging
  failure can't break a request. Always return the real `response`.
- **Don't read the body** — only headers; leaves the caller's
  `response.json()`/`.text()` stream intact.

### 2. EDIT `frontend/src/Main.tsx` (+1 import, +1 call)

Add `installTraceIdReporter()` next to the existing `installRateLimitInterceptor()`
call (~line 17), before `init()`'s early fetches so coverage is complete from the
first request. Both interceptors `bind` whatever `window.fetch` currently is, so
they compose regardless of order.

### 3. NEW `frontend/src/util/TraceIdReporter.test.ts`

Cover:
- a failed same-origin `/api` response **with** a `traceparent` header → logs
  once with the parsed `traceId`,
- a **successful** response → does **not** log (errors-only default),
- a failed response **without**/with a malformed `traceparent` → no throw, no
  bogus log,
- cross-origin response → ignored,
- the wrapper **returns the original response unchanged** and **does not consume
  the body** (caller can still `.json()`),
- a thrown logger does not break the request (try/catch guard),
- repeat `install` is a no-op; `uninstall` restores original fetch.

Use `TestUtils` helpers where applicable; no `data-testid` (non-React module).

### Not needed
- ❌ Backend changes (already echoes `traceparent`).
- ❌ i18n (no user-facing strings; log-only).
- ❌ New dependencies (`parseTraceparent` already in `common`).
- ❌ Any change to outgoing requests (so no `credentials`/`init`/`Request` risk).

---

## Verification

Trigger a failing API call (e.g. an unauthorized request). Browser console shows
a log line with a `traceId`. Grep `backend/dev.log` for `"traceId":"<id>"` and
confirm it returns that request's full server-side log set.

## Known gaps (document in code comments + ticket)

1. **SSE not covered** — `EventSource` exposes no response headers to JS, so the
   2 SSE streams (`UseAgentHub.ts:2264`, `UseVaultLockState.ts:170`) can't
   surface a trace this way.
2. **No cross-request grouping** — each request still has its own backend
   `traceId`; one user action that fires N requests yields N IDs. Grouping
   requires the deferred frontend send-interceptor + action boundaries.
3. **Errors-only** — successful requests don't log a traceId by default (noise
   control); add a debug flag if full coverage is wanted while diagnosing.

## Effort

1 new file (~35 lines) + a 2-line `Main.tsx` edit + 1 test file. Backend zero
changes. Lower risk than the send-interceptor (read-only, no outgoing mutation).