---
commitHash: 4baca625db86bdf93cceef24c02688f2ee54b1d4
branch: JOLLI-1519-vscode-plugin
author: foster.han
date: 2026-05-13T11:15:50.000Z
type: commit
commitType: amend
---
# Part of JOLLI-1519: Add device_label support for per-device API key scoping

- **Commit:** `4baca625db86bdf93cceef24c02688f2ee54b1d4`
- **Branch:** `JOLLI-1519-vscode-plugin`
- **Author:** foster.han
- **Date:** May 15, 2026 at 11:23 PM
- **Duration:** 1 day
- **Changes:** 8 files changed, +268 insertions, −3 deletions
- **Conversations:** 114 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2335](https://jolli.ai/very/articles?doc=2335)

---

## Plans & Notes

- [JOLLI-1519: Per-device auto-generated API keys for VSCode plugin](https://jolli.ai/very/articles?doc=2334)

## Quick recap

This batch of commits introduced server-side support for per-device API key scoping, closing a long-standing collision where signing into the plugin on a second machine would silently invalidate the first machine's credentials. The backend now accepts an optional device name — typically the machine's hostname — and incorporates it into the API key's name, giving each device its own independent key row. Clients that do not send a device name retain the original behavior exactly, keeping the change fully backward compatible.

The shared authentication client library and the frontend authorization consent page were both updated to carry the new parameter through the full login handshake, from the initial URL construction all the way to the backend token endpoint. The parameter name settled on across the entire stack is `device_name`. A companion update to the VSCode plugin — which lives in a separate repository — is still pending; until that ships, VSCode users on multiple machines will not yet benefit from the new per-device guarantee.

A contract test was added to the authentication client to pin the exact query-parameter name sent over the network. Any future rename of that parameter on either the client or the server side will now fail loudly, protecting the VSCode plugin integration from silent breakage.

---

## E2E Test (1)

### 1. Second device login no longer breaks the first device's connection

**Preconditions:** Have two separate machines (or two browser profiles simulating two machines) where the same user account can log in to the Jolli plugin or CLI. Both machines should start logged out.

**Steps:**
1. On Machine A, open the Jolli plugin or CLI and log in. When prompted, authorize the connection in the browser. Confirm the plugin or CLI on Machine A is connected and working.
2. On Machine B, open the Jolli plugin or CLI and log in with the same user account. When prompted, authorize the connection in the browser. Confirm Machine B is connected and working.
3. Switch back to Machine A and attempt to use the plugin or CLI (for example, run a command or trigger any action that requires authentication).
4. Check whether Machine A is still connected and functioning normally.
5. Switch back to Machine B and perform the same action to confirm it is still working too.

**Expected Results:**
- Machine A should remain fully connected and functional after Machine B logs in — it should not be silently disconnected or show any authentication error.
- Machine B should also be connected and functional at the same time.
- Both devices should work independently without either one breaking the other.

---

## Summaries (3)

### 01 · Per-device API key scoping using machine hostname as device identifier `feature`

**⚡ Why This Change**

When the same user signed into the plugin on a second device, the backend deleted and regenerated the shared API key, silently breaking authentication on the first device. Users running the plugin on more than one machine experienced a flapping cycle where whichever device logged in most recently was the only one that worked.

**💡 Decisions Behind the Code**

- **Hostname over UUID as the device discriminator**: Using the machine hostname requires no persistent state — it is a single stateless call with no file I/O, compared to generating a UUID that must be written to and read from a config file on every install. The trade-off accepted is that renaming a machine or having two machines with identical hostnames under the same account can still cause a collision, but these cases are rare and self-healing (the user re-logs in once). The simplicity gain was judged worth the edge-case cost.
- **Old clients keep the original behavior, new clients get the fix**: Rather than changing the no-device-name code path to avoid deleting existing rows, the decision was to preserve the original behavior exactly for clients that omit the device name. This avoids any risk of breaking existing integrations and makes the server change purely additive. The stricter one-key-per-device guarantee only activates once a client actually sends the parameter.
- **"Name" over "label" as the parameter term**: The team weighed keeping `device_label` (semantically honest about the value being a non-unique, user-visible string) against switching to `device_name` (more consistent with the rest of the system, where the value lands in an API key name column). Consistency and readability end-to-end were judged more valuable than semantic precision, accepting that "name" slightly overstates the stability guarantee of a hostname. The rename broke wire compatibility with the existing VSCode plugin, a cross-repository coordination cost that was explicitly discussed and accepted.
- **VSCode plugin changes deferred to its own repository**: The VSCode plugin source lives in a separate repository, so this work only delivers the server-side contract and the shared client library update. The plugin follow-up — adding the hostname to the login URL and updating from the old `device_label` parameter name — will complete the end-to-end fix. This boundary was respected to avoid modifying code outside this repository's scope.

**✅ What Was Implemented**

- The backend authentication handler in `backend/src/router/AuthRouter.ts` was extended with two new helper functions: one that sanitizes an incoming device name string (stripping control characters, restricting to a safe character class, and capping length at 32 characters) and one that builds the API key name — returning the historical literal when no device name is present, or a device-scoped variant when one is supplied. The existing find-then-delete-then-create rotation logic was left completely unchanged; only the name fed into it changes, so different devices now rotate their own rows independently. The query parameter read by the backend is `device_name`. A bare `return;` replaces the earlier `return undefined;` in the sanitization helper to satisfy the project's linter rule against redundant explicit undefined returns.
- The shared authentication client in `common/src/core/AuthClient.ts` gained a new optional `deviceName` field on the `CliTokenOptions` interface and passes it as the `device_name` query parameter when building the login URL, giving any consumer a typed way to supply the hostname.
- The frontend consent page (`frontend/src/ui/auth/CliAuthorizePage.tsx`) and its session-storage stash layer (`frontend/src/util/CliCallbackStash.ts`) were updated to capture, validate, and forward the device name through the full OAuth-style handshake so it reaches the backend token endpoint. The storage key used is `cli_device_name`.

**📋 Future Enhancements**

- Follow-up PR in the VSCode plugin repository: add the hostname as the `device_name` query parameter on the login URL, and update from the old `device_label` parameter name. Until that ships, VSCode users on multiple machines continue to experience the original collision behavior.
- The same follow-up applies to the CLI tool if per-device scoping is desired there.

**📁 FILES**
- `backend/src/router/AuthRouter.ts`
- `common/src/core/AuthClient.ts`
- `frontend/src/ui/auth/CliAuthorizePage.tsx`
- `frontend/src/util/CliCallbackStash.ts`

### 02 · Contract test pinning the device name query parameter at the network boundary `test`

**⚡ Why This Change**

After the main device-name feature landed, coverage tooling flagged a branch in the authentication client that was never exercised by any test, leaving the exact wire-level parameter name unverified and vulnerable to silent breakage during future refactors.

**💡 Decisions Behind the Code**

- **Pinning the wire name rather than just the option**: The test was written to assert the exact query-parameter string sent over the network, not merely that the internal option was accepted. This means a future refactor that renames the parameter on either the client or the server side will fail the test immediately, protecting the VSCode plugin integration from silent breakage.
- **Dedicated test case over expanding an existing one**: Adding a standalone test case kept the intent readable and made the coverage gap traceable to a specific ticket. Folding the assertion into an existing test would have obscured which behavior was being verified and made future failures harder to diagnose.

**✅ What Was Implemented**

Added a new test case in `common/src/core/AuthClient.test.ts` that calls `getCliCode` with a `deviceName` option and asserts the full URL shape, including the literal query parameter name `device_name` and its value. The test mocks `fetch` at the global level and uses `expect.objectContaining` to verify the HTTP method alongside the URL, making the contract explicit at the network boundary.

**📁 FILES**
- `common/src/core/AuthClient.test.ts`

### 03 · Fix linter and formatter violations in device name sanitizer and router tests `tech-debt`

**⚡ Why This Change**

Running the project's linter and formatter after the feature work surfaced three violations introduced during development: a redundant explicit return value in the sanitization helper, and two test string literals using escaped double quotes instead of single quotes.

**💡 Decisions Behind the Code**

- **Bare return over removing the early-exit entirely**: Keeping the early-exit path but dropping the explicit `undefined` value was the minimal, safe fix. Removing the guard altogether would have required restructuring the function, adding risk for no benefit. The linter's own "safe fix" suggestion confirmed this was the intended resolution.
- **Single-quote rewrite over suppressing the formatter**: Adopting the formatter's preferred quote style keeps the codebase consistent and avoids per-line suppression comments that accumulate as maintenance debt. The change is purely cosmetic and carries no behavioral risk.

**✅ What Was Implemented**

- In `backend/src/router/AuthRouter.ts`, the bare `return undefined;` inside `sanitizeDeviceName` was changed to `return;`. The return type `string | undefined` is unchanged; the linter rule (`noUselessUndefined`) flags the explicit `undefined` as redundant.
- In `backend/src/router/AuthRouter.test.ts`, two string literals that embedded escaped double-quote characters were rewritten using single-quote delimiters, eliminating the backslash escapes and satisfying the formatter's quote-style rule.

**📁 FILES**
- `backend/src/router/AuthRouter.ts`
- `backend/src/router/AuthRouter.test.ts`

---

*Generated by Jolli Memory · June 3, 2026 at 8:46 PM*