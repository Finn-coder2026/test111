---
type: plan
slug: clever-percolating-wirth-815e433d
---

# Plan: JOLLI-1666 — graceful client diagnostics for "non-JSON 2xx body" sync failure

## Context

Sync fails immediately with the toast **"Sync: Couldn't start — Sync backend returned non-JSON 2xx body"** (Urgent, blocks all sync). The first call of a sync round is `POST /api/mb-sync/credentials` (`mintGitCredentials`). When the backend/gateway returns a 2xx status but a body that fails `JSON.parse`, [`BackendClient.request`](cli/src/sync/BackendClient.ts#L426-L430) throws `SyncBackendError(502, "Sync backend returned non-JSON 2xx body", text.slice(0,1024))`. It propagates → `mint_failed` → `offline` → toast (`message` only).

**Root cause is server-side / link-layer** (a separate backend repo): the request reached something returning a non-JSON 2xx — most commonly an HTML page (login redirect, maintenance page, SPA `index.html` for an unknown route), an empty body, or plain text. This repo is the **client**; it cannot fix the backend. Per the ticket's "Suspected areas", the deliverable here is: **fail more gracefully and surface the raw body / status / content-type for debugging.**

**Decisions (confirmed with user):**
- Scope = **client diagnostics only**. No backend change, no URL/auth audit, no auto-recovery.
- Toast stays **short** — the user-facing `message` is unchanged. Extra detail (`Content-Type`, real HTTP status, longer body snippet) goes into the error's `body` field, which is already logged to `debug.log`.

## Why the diagnostics land in the right place

The toast shows only `lastError.message`. The error's `body` field is logged at [`SyncEngine.mintFresh`](cli/src/sync/SyncEngine.ts#L1723): `log.warn("Mint failed (other): %s body=%s", message, body)` → `~/.jolli/jollimemory/debug.log`. So enriching `body` (not `message`) keeps the toast terse while making the failure self-explanatory in logs. **No change to SyncEngine.ts or StatusOrchestrator.ts is needed.**

Note: the real upstream status is especially useful here because the wrapper hardcodes `502` — putting `status=200` (etc.) in the body distinguishes "we wrapped an upstream 200" from a genuine 502.

## Changes

### `cli/src/sync/BackendClient.ts` (only production file changed)

In `request` (around [line 399–430](cli/src/sync/BackendClient.ts#L399-L430)):

1. Add a module constant `const BODY_SNIPPET_LIMIT = 2048;` (longer than the current 1024, per "更长的响应体片段") near `DEFAULT_TIMEOUT_MS`.
2. Add a small file-local helper that formats a diagnostic body string from the response + text:
   ```ts
   function describeResponseBody(response: Response, text: string): string {
       /* v8 ignore next -- a string-bodied Response always carries a content-type; the ?? guards a header-less upstream we can't reproduce in unit tests */
       const contentType = response.headers.get("content-type") ?? "(no content-type)";
       return `status=${response.status} content-type=${contentType} body=${text.slice(0, BODY_SNIPPET_LIMIT)}`;
   }
   ```
   (The `/* v8 ignore next */` follows the existing defensive-fallback convention in this file — the fallback branch is unreachable from a string-bodied mock `Response`, which always sets a content-type.)
3. Replace the non-JSON 2xx throw so the `body` carries status + content-type + snippet; **`message` unchanged** (toast stays short):
   ```ts
   } catch {
       throw new SyncBackendError(502, "Sync backend returned non-JSON 2xx body", describeResponseBody(response, text));
   }
   ```
4. For parity (the ticket asks to surface status/body generally), use the same helper for the generic non-ok body at [line 423](cli/src/sync/BackendClient.ts#L422-L423):
   ```ts
   throw new SyncBackendError(response.status, `Sync backend returned ${response.status}`, describeResponseBody(response, text));
   ```
   Message unchanged; only the `body` becomes richer.

No change to the 401/403/423/503 typed-error branches or the empty-body early return (`text.length === 0 → {}`), which already produces the clear "incomplete mint response (missing …)" message downstream for mint.

### `cli/src/sync/BackendClient.test.ts`

Extend the existing non-JSON test ([~line 289](cli/src/sync/BackendClient.test.ts#L289)) and the generic-error tests to assert the enriched `body`, reusing the established `makeClient({ fetchImpl })` + `vi.fn(async () => new Response(...))` pattern:
- Non-JSON 2xx: assert `message` still contains `"non-JSON"` (toast unchanged) **and** `body` contains `status=200`, `content-type` (e.g. `text/html` when the mock returns `new Response("<html>…", { status: 200, headers: { "content-type": "text/html" } })`), and the body snippet.
- Generic non-ok (e.g. 500): assert `body` now contains `status=500` and the content-type, while `status`/`message` are unchanged.
- Confirm coverage stays ≥ the CLI floor (97/96/97/97); the only uncovered branch is the intentionally `v8 ignore`-d content-type fallback.

## Verification

1. `npm run all` (clean → build → lint → test) — must pass, including the CLI coverage floor.
2. Targeted test run:
   `npm run test -w @jolli.ai/cli -- src/sync/BackendClient.test.ts -t "non-JSON"`
3. Manual sanity (optional): with a stub `fetchImpl` returning `new Response("<html>", { status: 200, headers: { "content-type": "text/html" } })`, confirm the thrown `SyncBackendError.body` reads `status=200 content-type=text/html body=<html>…` while `.message` stays `"Sync backend returned non-JSON 2xx body"`.
4. Confirm the VS Code toast wording is unchanged (StatusOrchestrator untouched) — `npm run test:vscode -- src/sync/StatusOrchestrator.test.ts` should still pass without edits.

## Out of scope (handled elsewhere)

- The backend/gateway returning a non-JSON 2xx body — file/track against the backend repo separately.
- Auto-retry / re-mint, URL/auth-origin auditing, or detecting "HTML → you're not logged in" and routing to a distinct state.
