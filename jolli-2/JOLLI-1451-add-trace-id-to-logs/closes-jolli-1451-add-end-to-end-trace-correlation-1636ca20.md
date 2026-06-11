---
commitHash: 1636ca20917ec1493ced8e600bc90c046aecb24d
branch: JOLLI-1451-add-trace-id-to-logs
author: foster.han
date: 2026-06-01T11:36:00.000Z
type: commit
commitType: amend
---
# Closes JOLLI-1451: Add end-to-end trace correlation across all service layers

- **Commit:** `1636ca20917ec1493ced8e600bc90c046aecb24d`
- **Branch:** `JOLLI-1451-add-trace-id-to-logs`
- **Author:** foster.han
- **Date:** June 1, 2026 at 8:17 PM
- **Duration:** 2 days (May 29, 2026 — Jun 1, 2026)
- **Changes:** 34 files changed, +1470 insertions, −166 deletions
- **Conversations:** 83 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2431](https://jolli.ai/very/articles?doc=2431)

---

## Plans & Notes (2)

- Plan: Add W3C Trace ID to Logs (JOLLI-1451 — client-side share)
- [Plan: Surface backend-echoed `traceId` on the frontend](https://jolli.ai/very/articles?doc=2430)

## Quick recap

The developer added a lightweight frontend fetch interceptor that surfaces the backend's trace identifier whenever an API request fails. When the backend processes a request, it already mints a unique trace identifier and echoes it on the response header; previously, a developer seeing a frontend error had no easy way to correlate it to the corresponding server-side log entries. The new interceptor wraps the global fetch function at application bootstrap — following the same pattern already established by the rate-limit interceptor — reads the trace identifier from failed responses (HTTP 400 and above), and logs it to the browser console so it can be used to grep backend logs. The implementation is deliberately read-only: it never modifies outgoing requests, never consumes the response body, and swallows any logging errors so the interceptor cannot break the request it is observing. A significant design pivot occurred during the session: an earlier plan to have the frontend generate and send its own trace identifiers was abandoned in favor of simply reading the identifier the backend already provides, which eliminated the main correctness risks around credentials and request mutation.

This commit resolved four test and code correctness issues that were blocking the trace-context work from landing cleanly. An orphaned test file for an unrelated feature had been accidentally swept into the trace commit, causing a hard TypeScript compile error across the entire backend; it was removed so it can return alongside its implementation when that separate branch merges. The audit middleware tests were broken because a new requirement — that an active trace context must exist before an audit context can be created — was not reflected in the test setup; the tests were updated to mount the trace middleware first and to assert on trace-based request identifiers rather than the old header-based ones. On the manager side, two categories of test failures were fixed: the Next.js response mock was missing the headers object that the new trace-header injection code writes to, and fetch call assertions were using exact-match comparisons that broke once the fetch wrapper began injecting a traceparent header. Finally, a subtle correctness bug in the fetch wrapper itself was fixed — the array-shaped headers path was appending a duplicate traceparent instead of replacing any existing one, which was corrected by normalizing all header shapes through a single unified approach.

The developer improved test coverage for two utility modules involved in distributed tracing and structured logging. The work was prompted by a coverage report flagging specific uncovered branches: a retry loop in the random identifier generator that guards against all-zero outputs, and a conditional path in the logger factory that wires in a caller-supplied context provider. Both gaps were closed by adding targeted unit tests rather than changing production code. The session also began with routine branch hygiene — switching to the feature branch and rebasing it onto the latest main before addressing the coverage gaps.

This session addressed two correctness issues discovered during code review of the W3C trace context feature. The first problem was that manager-mediated admin flows were breaking end-to-end trace correlation: the manager's outbound calls to the backend were minting brand-new trace identifiers instead of continuing the one already established for the incoming request, meaning the trace ID returned to the browser would never match the backend logs for bootstrap and invitation operations. The second problem was that the trace reporter was emitting spurious warnings on every logged-out page load, because the expected "not authenticated" response from the login endpoint was being treated as a failure worth surfacing. Both fixes were accompanied by test coverage additions to meet the project's 100% threshold, including a Biome formatter correction and a missing branch-coverage test for the fetch wrapper. Two lower-priority comment improvements were also applied: one clarifying that the sampling flag is parsed and propagated but not yet used for any gating decisions, and one documenting that the job queue payload intentionally carries an extra tracing key that is stripped before the job handler runs.

This commit introduced end-to-end W3C trace context propagation across the entire Jolli stack, giving developers a single trace identifier they can use to correlate a browser request with backend logs, audit records, and background job output. The frontend now surfaces the trace identifier in the browser console whenever an API call fails, making it easy to copy and grep. The backend Express layer picks up or mints a traceparent on every incoming request and threads it through the async local storage context so all log lines for that request automatically carry the same identifier. Manager middleware was extended to forward the resolved trace into both the outgoing response and the forwarded request headers, and a code-review finding caught a gap where the no-auth and public pass-through branches were only setting the response header, causing a second disconnected trace to be minted in local development flows. That gap was fixed by extracting a shared helper used by all pass-through branches.

This commit replaced the standard W3C `traceparent` header with a custom `x-jolli-trace` header carrying a simplified two-segment format — just a trace ID and span ID, with no version prefix or sampling flags. The decision emerged from a detailed conversation about what information actually carries value in a closed internal system: the version byte is always the same constant, and the sampling flag is never consulted to gate any behavior, so both were judged pure noise. Renaming the header off the W3C-reserved name prevents standards-aware network middleboxes from rejecting the non-conforming value. Alongside the format change, a review of the tracing feature surfaced several correctness issues that were also fixed: auth audit events were reading a request ID header that clients no longer send, a trace-reporting utility was incorrectly flagging expected "not logged in" responses as failures, and a redundant field in the trace parsing output was removed. All tests and type definitions were updated to match the new two-segment format throughout the backend, frontend, and shared library.

---

## E2E Test (1)

### 1. Trace ID appears in browser console on failed API requests

**Preconditions:** Have browser developer tools open to the Console tab. Have access to a page that makes API calls (e.g. any page that loads data from the server).

**Steps:**
1. Open the application in your browser and open the browser developer tools (press F12 or right-click and choose "Inspect").
2. Click on the "Console" tab in the developer tools panel.
3. Trigger a failed API request — for example, try to access a page or perform an action that results in an error (such as submitting a form with invalid data, or navigating to a resource that does not exist).
4. Look at the console output for a warning message after the error appears.
5. Check that the warning message contains a "traceId" value made up of 32 lowercase letters and numbers (for example: "4bf92f3577b34da6a3ce929d0e0e4736"), along with the HTTP status code and the URL of the failed request.
6. Note the traceId value and confirm it is present and non-empty.

**Expected Results:**
- A warning log entry should appear in the browser console whenever an API request fails (any error with a status of 400 or higher).
- The warning should include a "traceId" field containing exactly 32 lowercase letters and numbers.
- The warning should also show the HTTP status code (e.g. 400, 404, 500) and the URL of the failed request.
- Successful requests and "304 Not Modified" responses should produce no such warning in the console.

---

## Source Commits (2)
- `e3b9bc0f` Part of JOLLI-1451: Replace W3C traceparent with custom x-jolli-trace header  _(+191 −209 · 18 turns · Jun 1, 2026)_
- `e776c6ba` Part of JOLLI-1451: Add TraceIdReporter to surface backend traceId on failed API requests  _(+259 −0 · 24 turns · May 29, 2026)_

---

## Summaries (15)

### 01 · Surface backend trace identifier on failed API requests in the browser console `feature`

**⚡ Why This Change**

When an API request failed in the browser, developers had no way to connect the frontend error to the corresponding backend log entries. The backend already assigned a unique trace identifier to every request and logged it server-side, but that identifier was invisible to anyone looking at the browser console.

**💡 Decisions Behind the Code**

- **Read response header instead of generating and sending a trace identifier**: An earlier design had the frontend mint its own trace identifier and inject it into outgoing requests so the backend would reuse it, enabling end-to-end correlation. This was abandoned because the backend already echoes its own identifier on every response header, making the outgoing injection unnecessary for the core use case. Reading the response is also strictly safer: it requires no changes to outgoing requests, eliminates all risk of accidentally stripping credentials or other init fields, and avoids the complexity of handling the many different forms a fetch input can take.
- **Scope limited to failed responses only, with a 400-threshold guard**: Logging on every response would create noise that would make the feature counterproductive. The threshold was specifically raised from the idiomatic `!response.ok` to `status >= 400` after analysis of real backend logs showed that `304 Not Modified` responses are extremely common, carry the traceparent header, and would have triggered false-positive warnings on every cache hit. This keeps the console output meaningful and actionable.
- **Deferred frontend-generated trace identifiers and request grouping to a future ticket**: The session explored whether the frontend should generate its own trace identifiers to group multiple requests from a single user action under one identifier. This was deferred because the common HTTP client in the shared package already generates its own per-request identifiers and would bypass any global fetch wrapper, meaning grouping could not be achieved without also modifying that client — a substantially larger change that deserves its own ticket and design.

**✅ What Was Implemented**

- A new fetch interceptor (`TraceIdReporter.ts`) was added following the exact same bootstrap pattern as the existing rate-limit interceptor. It wraps `window.fetch` at module load time, reads the `traceparent` response header on any failed response (status 400 or above), parses out the trace identifier using the shared isomorphic helper from the common package, and emits a structured warning log entry containing the trace identifier, HTTP status, and URL. The wrapper is idempotent, never touches the outgoing request or response body, and catches all logging errors internally so it cannot affect the caller.
- The interceptor is installed in the application bootstrap file immediately after the rate-limit interceptor, before any early fetches fire, ensuring complete coverage from the very first request. The failure threshold was set to `status >= 400` rather than the more common `!response.ok` check after discovering that the backend produces many `304 Not Modified` responses that carry the header but are not failures — using `!response.ok` would have generated constant false-positive noise.

**📋 Future Enhancements**

- Frontend-generated trace identifiers with action-level grouping (multiple requests from one user action sharing a trace identifier) requires modifying the shared HTTP client in addition to the fetch wrapper, and should be a separate ticket.
- The two server-sent event connections in the frontend cannot carry custom headers and will never have trace identifiers surfaced by this mechanism; this is a known gap to document.

**📁 FILES**
- `frontend/src/util/TraceIdReporter.ts`
- `frontend/src/Main.tsx`

### 02 · Orphaned test file removed after being accidentally included in trace commit `bugfix`

**⚡ Why This Change**

A test file for a search feature that lives on a different, unmerged branch was accidentally swept into the trace-context commit, causing the entire backend TypeScript compilation to fail with a missing-module error.

**💡 Decisions Behind the Code**

- **Delete rather than stub**: The only correct fix was removal. Adding a placeholder implementation would have been misleading and would conflict when the real branch merged. Waiting for the other branch to merge first was not viable because the compile error was blocking all other work on this branch.

**✅ What Was Implemented**

Deleted `backend/src/adapters/tools/SearchJolliMemorySourceTool.test.ts` via `git rm`. The file's three imported symbols exist only on the unmerged `JOLLI-1336-memory-space-as-source` branch; no implementation is reachable from the current HEAD. The test will return naturally when that branch merges and brings the implementation with it.

**📁 FILES**
- `backend/src/adapters/tools/SearchJolliMemorySourceTool.test.ts`

### 03 · Audit middleware tests updated to require trace context before audit context `bugfix`

**⚡ Why This Change**

After the trace-context change made an active trace a hard prerequisite for creating an audit context, all nine audit middleware tests began throwing at runtime because they mounted the audit middleware in isolation without the trace middleware that must precede it.

**💡 Decisions Behind the Code**

- **Mirror production middleware ordering in tests**: Rather than relaxing the new requirement or adding a test-only bypass, the tests were updated to reflect the real application setup. This keeps the tests honest about the actual runtime contract and catches ordering mistakes early.
- **Assert on trace semantics, not the old request-ID header**: The `requestId` field's meaning changed from an arbitrary `X-Request-Id` header value to the W3C trace ID. Updating the assertion to send a known traceparent and verify the extracted trace ID documents this semantic shift explicitly rather than just checking that some non-null string is present.

**✅ What Was Implemented**

- Added a `auditApp()` helper in `AuditMiddleware.test.ts` that constructs an Express app with the trace middleware mounted first, mirroring the ordering used in the real application factory. All nine affected tests were switched to use this helper instead of a bare Express instance.
- Updated the `requestId` assertion to send an inbound W3C traceparent header and verify that the audit context's `requestId` equals the trace ID extracted from that header. Added a companion test asserting that when no inbound traceparent is present, a fresh 32-hex trace ID is minted and used as the `requestId`.

**📁 FILES**
- `backend/src/audit/AuditMiddleware.test.ts`

### 04 · Manager middleware tests fixed for response header injection and fetch header matching `bugfix`

**⚡ Why This Change**

After the manager middleware began injecting a traceparent onto every outgoing response, and after the fetch wrapper began wrapping caller headers in a Headers instance, two categories of test failures appeared: the response mock had no headers object for the injection code to write to, and fetch call assertions used exact object matching that broke when the new traceparent was added.

**💡 Decisions Behind the Code**

- **Use a real Headers instance in the mock rather than a plain object**: The middleware calls `headers.set(...)`, which is a method that does not exist on a plain object. Using a real `Headers` instance is the minimal fix that matches the actual runtime type without requiring changes to the production code.
- **Switch to partial matching with individual header checks**: Exact object matching was fragile because it would break again whenever any new header was added. Partial matching on URL/method/body combined with explicit per-header assertions gives precise coverage of what matters while tolerating future additions.

**✅ What Was Implemented**

- In `middleware.test.ts`, gave all three NextResponse mock shapes (next, redirect, json) a real `Headers` instance so the trace-header injection code can call `set` without throwing. Changed the six exact `toEqual` response-shape assertions to `toMatchObject` to tolerate the now-present headers property, and added a positive assertion that a well-formed traceparent is echoed on the pass-through response.
- In `BootstrapUtil.test.ts`, extracted a `expectBootstrapCalledWith()` helper used at all three fetch call sites. It matches URL, method, and body via `objectContaining` and then reads the resolved Headers instance to assert each expected header entry plus the injected traceparent pattern. Applied the same pattern inline in `OwnerInvitationEmailUtil.test.ts` at its single fetch call site.

**📁 FILES**
- `manager/src/middleware.test.ts`
- `manager/src/lib/util/BootstrapUtil.test.ts`
- `manager/src/lib/util/OwnerInvitationEmailUtil.test.ts`

### 05 · Fix broken trace correlation in manager-to-backend admin calls `bugfix`

**⚡ Why This Change**

When the manager server acts as an intermediary for admin operations like tenant bootstrapping and owner invitation emails, it was starting a completely new trace for its outbound backend calls instead of continuing the trace already established for the incoming request. This meant the trace identifier given to the browser would never match what appeared in the backend logs for those operations, defeating the end-to-end correlation the feature was designed to provide.

**💡 Decisions Behind the Code**

- **Single chokepoint rather than per-route changes**: Propagating the inbound trace inside `buildBackendHeaders` meant only one function needed to change rather than all five route handlers that eventually call the two utility functions. This kept the blast radius small and ensured any future callers automatically get correct propagation without needing to remember to thread the header through manually.
- **Preserve caller-supplied header rather than always overwriting**: Making the fetch wrapper respect an already-present trace header rather than replacing it allows the propagation logic to live in one place (the headers builder) while the fetch wrapper remains a safe fallback for any call site that genuinely has no trace context. Overwriting would have silently discarded the propagated header and re-introduced the original bug at the transport layer.
- **Graceful fallback outside request scope**: Using a try/catch around the Next.js header read rather than requiring callers to always be inside a request context keeps the utility usable in tests and any future non-HTTP call sites without a hard runtime crash, while still producing a valid (if unrelated) trace for observability purposes.

**✅ What Was Implemented**

- `buildBackendHeaders` in `manager/src/lib/util/BackendHeaders.ts` was made async and given a new `resolveOutboundTraceparent` helper that reads the inbound request's trace header via Next.js's request-scoped header store, then uses the shared `continueOrStartTrace` utility to produce a child span under the same trace identifier. When called outside a request scope (such as in unit tests), the header read throws and the helper falls back to minting a fresh trace.
- `tracedFetch` in `manager/src/lib/fetchJson.ts` was changed to preserve any `traceparent` already present in the caller-supplied headers rather than unconditionally overwriting it; it only mints a new trace when none is provided, preserving the "one call = one trace" invariant for genuinely originating requests.
- Both `BootstrapUtil.ts` and `OwnerInvitationEmailUtil.ts` were updated to `await` the now-async `buildBackendHeaders`, and their test files gained a `next/headers` mock so the fallback path is deterministic. A new dedicated test file for the fetch wrapper covers the previously missing mint-on-absence and preserve-existing branches to restore 100% coverage.

**📁 FILES**
- `manager/src/lib/util/BackendHeaders.ts`
- `manager/src/lib/fetchJson.ts`
- `manager/src/lib/util/BootstrapUtil.ts`
- `manager/src/lib/util/OwnerInvitationEmailUtil.ts`

### 06 · Suppress expected login-failure warnings from trace reporter `bugfix`

**⚡ Why This Change**

The trace reporter was logging a warning with a trace identifier on every response with a failure status code from the API, but a 401 from the login endpoint is the normal response for any user who is not yet authenticated. This meant a routine logged-out page load would flood the console with "API request failed" warnings, burying the genuinely unexpected failures the feature was meant to surface.

**💡 Decisions Behind the Code**

- **Follow the existing rate-limit interceptor precedent**: The codebase already contained an explicit exclusion for the login endpoint in a different interceptor, with the same rationale. Matching that pattern kept the two interceptors consistent and made the intent immediately recognizable to future readers rather than requiring them to reason about why the login path is special.

**✅ What Was Implemented**

- `isApiRequest` in `frontend/src/util/TraceIdReporter.ts` was updated to exclude the login endpoint from warning eligibility, mirroring an identical exclusion already present in the rate-limit interceptor for the same reason. The file's header comment was also corrected to reflect that the backend reuses the inbound trace identifier rather than always minting a new one, and to document the login exclusion.
- A new test case was added covering the login-401 exclusion to maintain full branch coverage.

**📁 FILES**
- `frontend/src/util/TraceIdReporter.ts`

### 07 · Trace identifier not forwarded to route handlers on unauthenticated pass-through paths `bugfix`

**⚡ Why This Change**

During a code review of the trace propagation work, a reviewer found that the middleware's no-auth and public-path branches only wrote the trace identifier onto the outgoing response header. The route handler never received it, so when the handler later built backend request headers it minted a completely separate trace, breaking the correlation the feature was designed to provide.

**💡 Decisions Behind the Code**

- **Shared helper over per-branch fixes**: Rather than patching each branch individually, the team extracted a single helper that encapsulates the "forward trace to request + echo on response" contract. This prevents the same mistake from recurring if a new pass-through branch is added later, at the cost of a small indirection. The alternative of fixing each branch in place was rejected because it would leave three copies of the same pattern to drift independently.
- **Keeping redirect and error branches unchanged**: Branches that return redirects, 401s, or 403s were deliberately left using the simpler response-only helper. Those responses never reach a route handler, so forwarding the trace onto request headers would be meaningless work. Keeping them separate also makes the code's intent clearer: the new helper signals "this request continues into the app."

**✅ What Was Implemented**

- A new shared helper function was introduced in `manager/src/middleware.ts` that clones the incoming request headers, stamps the resolved traceparent onto them, merges any extra headers (such as authenticated user fields), and calls `NextResponse.next` with the augmented request headers before also echoing the traceparent on the response. This ensures the route handler's header-reading APIs see the same trace the browser is told about.
- All three pass-through branches (public path, auth-not-configured, and valid-token) were updated to use this helper, eliminating the inconsistency. The valid-token branch also had its inline header-building logic removed and replaced with a call to the helper, reducing duplication.
- A new test case was added to `manager/src/middleware.test.ts` asserting that when auth is disabled the options passed to `NextResponse.next` carry a `traceparent` request header matching the one echoed on the response, which would have failed against the old bare `next()` call.

**📁 FILES**
- `manager/src/middleware.ts`

### 08 · W3C trace context propagation wired across frontend, backend, and manager `feature`

**⚡ Why This Change**

Developers debugging failures in production or local environments had no reliable way to connect a browser-visible error to the corresponding backend log lines, audit entries, or background job output. Each layer generated its own identifiers with no shared thread.

**💡 Decisions Behind the Code**

- **Async local storage for backend trace threading**: Rather than passing the trace identifier as an explicit parameter through every service and DAO call, the backend stores it in async local storage keyed to the current request context. This avoids touching every function signature in the call stack and keeps the logging integration invisible to business logic, at the cost of a small runtime dependency on Node's async context mechanism.
- **Frontend reads trace from response header rather than generating its own**: The browser reporter reads the traceparent the server echoes back rather than generating a client-side trace and sending it up. This means the identifier the developer copies from the console is guaranteed to match what the backend actually logged, eliminating a class of "I searched for this id and found nothing" confusion. The trade-off is that the identifier is only available after the response arrives, but that is exactly when it is needed for debugging.
- **Job trace strategy: inherit for triggered, fresh for scheduled**: One-shot jobs inherit the trace of the request that enqueued them so a developer can follow a user action all the way through async processing. Cron-triggered jobs mint a new trace because they have no parent request and inheriting a stale or absent context would produce misleading log groupings. This distinction was made explicit in the implementation rather than applying a single rule uniformly.

**✅ What Was Implemented**

- A shared, isomorphic trace context utility was added in the common package (`common/src/util/TraceContext.ts`) implementing W3C traceparent parsing, generation, and continuation. The backend Express layer mounts a new middleware (`backend/src/util/TraceMiddleware.ts`) that reads or mints a traceparent on every request and stores it in async local storage (`backend/src/util/TraceContextStore.ts`) so all downstream log calls automatically include the trace identifier without being passed it explicitly.
- The frontend gained a `TraceIdReporter` utility (`frontend/src/util/TraceIdReporter.ts`) that intercepts failed API responses, extracts the echoed traceparent from the response header, and logs a warning to the browser console containing the trace identifier, HTTP status, and URL. It is wired into the app's root in `frontend/src/Main.tsx`.
- Background job handling in `backend/src/jobs/JobScheduler.ts` was updated so one-shot jobs carry the enqueueing request's trace context into the job handler, while scheduled cron ticks mint a fresh trace, keeping job logs correlatable with the request that triggered them without polluting unrelated scheduled runs.

**📁 FILES**
- `common/src/util/TraceContext.ts`
- `backend/src/util/TraceMiddleware.ts`
- `backend/src/util/TraceContextStore.ts`
- `backend/src/jobs/JobScheduler.ts`
- `frontend/src/util/TraceIdReporter.ts`

### 09 · Replace W3C trace header with a simpler internal-only format `refactor`

**⚡ Why This Change**

The developer questioned whether the version prefix and sampling flag in the standard distributed tracing header had any real meaning within Jolli's own services, since the version is always the same constant and the sampling flag is never used to control what gets logged or recorded.

**💡 Decisions Behind the Code**

- **Dropping version and sampling rather than keeping them**: Both fields were confirmed to carry no actionable information in Jolli's closed loop. The version byte is a hardcoded constant that never changes, and the sampling flag is parsed and forwarded but never consulted to suppress or enable any logging. Keeping them would have been pure overhead — extra bytes on every request and extra fields in every log line — with no behavioral benefit until a future observability integration is actually built.
- **Renaming the header instead of keeping `traceparent`**: The W3C specification reserves the `traceparent` name for the four-segment format. Sending a two-segment value under that name risks silent rejection or misinterpretation by any standards-aware proxy, load balancer, or APM agent in the path. A custom name makes the non-standard format explicit and avoids that class of subtle interoperability failure.
- **Centralizing the header name as a shared constant**: Rather than letting each service hardcode the header string independently, a single exported constant was introduced in the shared library. This prevents the header name from drifting across services over time and makes a future rename a one-line change.

**✅ What Was Implemented**

- The core trace utility in the shared library was rewritten to produce and parse a two-segment `<traceId>-<spanId>` string instead of the four-segment W3C format. The `sampled` field was removed from the trace data structure entirely, and a new exported constant was introduced to hold the header name so it has a single authoritative definition across all services.
- Every service that reads or writes the trace header — the backend middleware, the frontend HTTP client, the manager proxy layer, and the CORS configuration — was updated to use the new header name and the new two-segment format. The backend's CORS allowed-headers list was updated at the same time, which also corrected a pre-existing gap where other custom headers the client was already sending had never been explicitly whitelisted.

**📁 FILES**
- `common/src/util/TraceContext.ts`
- `backend/src/util/TraceMiddleware.ts`
- `common/src/core/Client.ts`
- `backend/src/AppFactory.ts`

### 10 · Fix auth audit events losing their request correlation ID `bugfix`

**⚡ Why This Change**

After the tracing changes, logout and session-revocation audit records were being written with a null request identifier because the audit code was still reading a legacy request header that clients no longer send.

**💡 Decisions Behind the Code**

- **Reading from the active trace context rather than the request header**: The trace middleware runs before the auth hooks and stores the trace in a request-scoped context, so the trace ID is always available there for any code running within a request. Reading from the header directly was fragile because it depended on clients sending a specific header name that had already been changed, whereas the context-based approach is insulated from header naming decisions.

**✅ What Was Implemented**

Both audit hook sites in the authentication configuration — the logout handler and the session-revocation handler — were updated to read the request correlation ID from the active trace context instead of from the old request header. This aligns them with how the rest of the audit system already derives the request ID, so all audit events for a given request now share the same identifier.

**📁 FILES**
- `backend/src/auth/BetterAuthConfig.ts`

### 11 · Fetch wrapper corrected to replace rather than duplicate an existing trace header `bugfix`

**⚡ Why This Change**

The fetch wrapper handled three different header input shapes differently: the object and Headers-instance paths correctly replaced any existing traceparent, but the array path appended a new entry instead, meaning a caller that already supplied a traceparent would cause two copies to be sent on the wire.

**💡 Decisions Behind the Code**

- **Normalize all shapes through the Headers constructor**: The `Headers` constructor already accepts every valid `HeadersInit` shape (instance, array, or plain object), so routing all three cases through it eliminates the branching entirely. The alternative — fixing only the array branch — would have left the three-branch structure in place and required a future reader to verify all three paths again.

**✅ What Was Implemented**

Replaced the three-branch conditional in `manager/src/lib/fetchJson.ts` with a single unified path: all header input shapes are normalized through `new Headers(existingHeaders)` and then `set("traceparent", ...)` is called, which replaces any existing value regardless of how the caller originally supplied headers. The resulting code is also shorter and easier to read.

**📁 FILES**
- `manager/src/lib/fetchJson.ts`

### 12 · Close coverage gaps in trace ID generation and logger context provider wiring `test`

**⚡ Why This Change**

A coverage report showed two branches were not exercised by tests: the retry path that fires when random byte generation produces an all-zero result, and the branch that wires a caller-supplied context provider into the logger's per-log bindings.

**💡 Decisions Behind the Code**

- **Spy-then-defer for the retry path**: Rather than mocking the random source to always return zeros (which would cause an infinite loop) or restructuring production code to accept an injectable source, the test forces exactly one bad draw and then defers to real entropy. This keeps the test self-contained and safe while genuinely exercising the retry branch without requiring any production-code changes.
- **Capture internal options rather than observing output**: The mixin tests inspect the options object passed to the underlying logger constructor directly, rather than asserting on log output. This approach is more precise — it verifies the structural wiring (whether a mixin function is present and what it returns) independently of the logger's serialization behavior, making the tests less brittle to output-format changes.

**✅ What Was Implemented**

- Added a test for the all-zero retry guard in the span ID generator by spying on the platform's random byte source, forcing an all-zero result on the first call, then deferring to real entropy on subsequent calls. The test asserts that the returned ID is valid, non-zero, and that the random source was invoked more than once — confirming the loop-continue path was exercised.
- Added two tests for the logger factory's context provider branch: one passes a provider that returns bindings and verifies they are merged into the per-log output (including the fallback to an empty object when the provider returns nothing), and one omits the provider entirely and confirms no mixin is attached to the underlying logger options.

**📁 FILES**
- `common/src/util/TraceContext.test.ts`
- `common/src/util/LoggerCommon.test.ts`

### 13 · Clarify intent of sampling flag and job queue tracing key in comments `docs`

**⚡ Why This Change**

Two areas of the tracing implementation carried comments that either misdescribed runtime behavior or left implicit contracts undocumented, creating risk that future developers would misread the code and either assume sampling was being enforced or be surprised by an extra key appearing in the job queue payload.

**💡 Decisions Behind the Code**

- **Loud documentation over silent correctness**: Both pieces of code are functionally correct, but their behavior is non-obvious enough that a future developer could reasonably draw wrong conclusions. Adding explicit "this is intentional and here is why" comments costs nothing and prevents the kind of well-meaning cleanup that would silently break the tracing contract.

**✅ What Was Implemented**

- The `sampled` field comment in `common/src/util/TraceContext.ts` was expanded to explicitly state that the flag is parsed and propagated for standards compliance but is not yet consulted anywhere to gate logging or recording decisions.
- The job-queuing call in `backend/src/jobs/JobScheduler.ts` gained a comment explaining that the queue payload intentionally carries the extra tracing key and that the stored job record contains only the clean validated data.

**📁 FILES**
- `common/src/util/TraceContext.ts`
- `backend/src/jobs/JobScheduler.ts`

### 14 · Stop false failure warnings for expected unauthenticated responses `bugfix`

**⚡ Why This Change**

The frontend utility that reports trace IDs on failed requests was incorrectly treating normal "not logged in" probe responses as failures, which would spam the console with misleading warnings during OAuth flows and invitation acceptance.

**💡 Decisions Behind the Code**

- **Matching on the URL path rather than the full string**: The original substring approach would incorrectly classify requests to external services whose URLs happened to contain the API path segment, or requests where the path appeared in a query parameter. Restricting the match to the pathname makes the classification robust without requiring an exact match, which preserves compatibility if the API is ever served under a path prefix.
- **Suppressing by path prefix rather than exact match**: Using a prefix check rather than exact equality means the suppression still works correctly if the endpoint is ever mounted under a tenant-specific path segment, which is a real deployment pattern in this codebase.

**✅ What Was Implemented**

The trace reporter's request-filtering logic was updated in two ways: the URL matching was changed from a substring search on the full URL string to a check against just the path portion, eliminating false matches from query parameters or third-party URLs; and the list of endpoints whose error responses are expected and should be silently ignored was expanded to include the session-check endpoint that invitation and OAuth flows poll repeatedly while waiting for login to complete.

**📁 FILES**
- `frontend/src/util/TraceIdReporter.ts`

### 15 · Remove redundant field from trace parsing output `tech-debt`

**⚡ Why This Change**

A code review noted that the trace parser was returning a field that duplicated information already present under a different name in the same object, creating confusion about which field to use.

**💡 Decisions Behind the Code**

- **Removing only the redundant parse-site occurrence, not the field everywhere**: The field carries real meaning when a new span is being forked from an inbound trace — it records which upstream span is the parent of the newly minted span. Removing it from the parser output eliminates the confusing case where two fields in the same object always hold the same value, while preserving the field where it is semantically distinct.

**✅ What Was Implemented**

The `parentSpanId` field was removed from the return value of the trace header parser. In the parsing context this field was always identical to the `spanId` field, making it meaningless. The field is still set correctly in the trace continuation function, where it has genuine semantic value as the identifier of the upstream span that the current span descends from.

**📁 FILES**
- `common/src/util/TraceContext.ts`

---

*Generated by Jolli Memory · June 3, 2026 at 8:46 PM*