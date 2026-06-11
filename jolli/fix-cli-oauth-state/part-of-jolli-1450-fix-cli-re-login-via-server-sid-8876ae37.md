---
commitHash: 8876ae370daa2fb618a7c17719ace67930b4fa47
branch: fix-cli-oauth-state
author: foster.han
date: 2026-05-11T11:19:17+08:00
type: commit
commitType: squash
---
# Part of JOLLI-1450: Fix CLI re-login via server-side localhost routing only

- **Commit:** `8876ae370daa2fb618a7c17719ace67930b4fa47`
- **Branch:** `fix-cli-oauth-state`
- **Author:** foster.han
- **Date:** May 11, 2026 at 11:19 AM
- **Duration:** 1 day (May 11, 2026 — May 11, 2026)
- **Changes:** 6 files changed, +189 insertions, −59 deletions
- **Conversations:** 19 turns

---

## Source Commits (2)
- `8bfdd01c` Part of JOLLI-1450: Revert tools/jollimemory edits — server fix is sufficient  _(+3 −14 · 7 turns · May 11, 2026)_
- `a060c216` Fix CLI re-login by routing http://localhost legacy without state or generate_api_key  _(+160 −59 · 6 turns · May 11, 2026)_

---

## Summaries (5)

### 01 · Fix re-login failure for CLI users who already have a saved API key `bugfix`

**⚡ Why This Change**

Users of the shipped CLI who had already logged in once (and had a saved API key) could no longer re-authenticate after their token expired. The CLI only attached its identity tag and key-generation flag during first login, so re-login requests arrived at the server looking like anonymous traffic and were routed to a newer auth flow the old CLI couldn't handle.

**💡 Decisions Behind the Code**

- **Localhost as legacy signal**: Any plain-HTTP localhost callback without a CSRF state is treated as an old CLI build, because the shared allowlist already restricts plain-HTTP callbacks to localhost paths reserved for the old CLI. This avoids needing to know the CLI version and is safe because future CLI versions that support the newer flow are required to send a CSRF state.
- **Synthesise client identity on the frontend, not the backend**: Rather than making the backend guess the client type from URL shape alone, the frontend tags localhost legacy requests with the CLI identifier before forwarding. This keeps the backend's defence-in-depth check meaningful while fixing the gap for users who omit the tag.
- **Drop key-generation flag requirement on the backend**: The original backend guard required both the CLI identity tag and the key-generation flag together. Removing the flag requirement was safe because the flag was only an implicit side-effect of a frontend coupling that was simultaneously removed — keeping both requirements would re-trap the same users the fix was meant to help.
- **Always send client identity from the CLI**: Making the CLI unconditionally attach its identity tag costs nothing and ensures future re-login flows are correctly identified, reducing reliance on the frontend synthesising the tag as a fallback.

**✅ What Was Implemented**

- `frontend/src/ui/auth/CliAuthorizePage.tsx`: extended `shouldUseLegacyTokenPath` to accept a callback URL argument; added a rule that any plain-HTTP localhost callback without a CSRF state is unconditionally routed to the legacy token path. Also synthesises `client: "cli"` for localhost legacy requests where the original request had no client identifier.
- `backend/src/router/AuthRouter.ts`: relaxed `isCliLegacyEscape` to require only `client=cli`, dropping the previous additional requirement for a key-generation flag. Updated inline comments to document the JOLLI-1450 rationale.
- `common/src/core/AuthClient.ts`: decoupled the `client` parameter from the key-generation flag so client identity is always forwarded independently.
- `tools/jollimemory/src/auth/Login.ts`: CLI now always appends `client=cli` to the login URL; the key-generation flag remains gated on first login only.

**📋 Future Enhancements**

Trim the localhost legacy escape hatch in the backend once the CLI ships a code-exchange callback handler and its userbase has migrated.

**📁 FILES**
- `frontend/src/ui/auth/CliAuthorizePage.tsx`
- `backend/src/router/AuthRouter.ts`
- `common/src/core/AuthClient.ts`
- `tools/jollimemory/src/auth/Login.ts`

### 02 · Fix older CLI re-login broken by missing client identifier on re-auth

**⚡ Why This Change**

Users of an older CLI version who already had a saved API key were failing to re-authenticate. When their token expired and they re-logged in, the system routed them to the wrong auth path — one their CLI listener couldn't parse — resulting in "No token received" errors.

**💡 Decisions Behind the Code**

- **Decouple client tag from API key flag**: Previously, the client identifier was only forwarded when a new API key was being generated. Decoupling them means re-login flows (no new key needed) still carry the tag required for the backend's localhost legacy escape hatch, fixing the routing failure without changing the backend's security boundary.
- **Omit implicit client default at the call site**: Rather than stamping `client=unknown` in the URL when no client is specified, the call site now omits the param entirely and lets the backend default it. This keeps URLs cleaner and avoids a misleading explicit value that could confuse future routing logic.
- **Pin the decoupling with regression tests**: The review identified that these test files were modified but not yet committed alongside the fix. Landing them in the same commit ensures the build stays green and the behavioral contract is permanently enforced.

**✅ What Was Implemented**

- `tools/jollimemory/src/auth/Login.ts`: CLI now unconditionally sends `client=cli` in the browser launch URL, regardless of whether a new API key is being requested.
- `common/src/core/AuthClient.test.ts`: Updated fixture to reflect that an unspecified client no longer stamps `client=unknown` on the wire (backend defaults handle it); added a new test pinning that `client=` is forwarded even when `generateApiKey` is false.
- `tools/jollimemory/src/auth/Login.test.ts`: Added assertion that the browser-opened URL always contains `client=cli` on the existing-key re-login path.

**📁 FILES**
- `tools/jollimemory/src/auth/Login.ts`
- `common/src/core/AuthClient.ts`

### 03 · Revert CLI tool changes after server-side fix proved sufficient `bugfix`

**⚡ Why This Change**

After the end-to-end login test passed, the user clarified that the CLI tool files must not be modified — the server-side fix alone should be the complete solution.

**💡 Decisions Behind the Code**

- **Server-only fix is the constraint**: The user explicitly ruled out modifying the CLI tool files, so the fix had to live entirely in the server-side routing logic — the CLI changes were unnecessary once the server correctly handled legacy re-login requests without requiring `client=cli`.
- **Keeping CLI unchanged protects already-shipped versions**: Because the server fix covers all published CLI versions (including 0.99.0 which still carries the original bug), there is no need to ship a new CLI release or ask users to upgrade.

**✅ What Was Implemented**

- Reverted `tools/jollimemory/src/auth/Login.ts` to its original form: removed the unconditional `client=cli` parameter and the explanatory comment block; `client=cli` reverts to being sent only on first-login (when generating a new API key)
- Reverted `tools/jollimemory/src/auth/Login.test.ts`: removed the assertion that `client=cli` is always present in the login URL for the existing-key re-login case

**📁 FILES**
- `tools/jollimemory/src/auth/Login.ts`

### 04 · Verify malformed CSRF state still excluded from callback URL after routing change `test`

**⚡ Why This Change**

The existing test for malformed state injection assumed the request would be routed to the newer code-exchange path. After the routing fix, a localhost request with a malformed state (and no valid state) now falls to the legacy path instead — the test needed updating to confirm the malformed value still never appears in the callback URL regardless of which path is taken.

**💡 Decisions Behind the Code**

- **Preserve the security invariant, not the protocol branch**: The test's purpose was always to prove that a malicious state value cannot leak into the callback URL. After the routing change the branch taken is different, but the invariant is identical — so the assertion was updated to match the new branch while keeping the same security check.
- **Explicit state opt-in for code-exchange tests**: Rather than special-casing the routing logic in tests, any test that needs to exercise the code-exchange path now supplies a valid CSRF state, mirroring exactly what a real capable client would send. This keeps tests honest about the protocol contract.

**✅ What Was Implemented**

- `frontend/src/ui/auth/CliAuthorizePage.test.tsx`: updated the malformed-state test to expect a legacy token callback (`?token=`) instead of a code-exchange callback (`?code=`). Added a comment clarifying that the invariant being tested — malformed state must not surface in the callback URL or browser history — holds on both protocol branches.
- Several other localhost code-exchange tests were updated to opt in explicitly with a valid CSRF state, since without it they would now fall to the legacy branch and fail to exercise the code-exchange logic they were written for.

**📁 FILES**
- `frontend/src/ui/auth/CliAuthorizePage.test.tsx`

### 05 · Clarify auth guard is a regression sentinel, not a security boundary `security`

**⚡ Why This Change**

A security review flagged that the comment on the localhost CLI auth check overstated its security role: the guard is effectively a tautology for the legitimate flow, and the real security work is done by session cookies, the callback allowlist, and cross-origin response unreadability. The misleading comment needed to be corrected before the commits could be merged.

**💡 Decisions Behind the Code**

- **Accuracy over brevity**: The original comment implied the guard provided meaningful authentication, which the security review proved false. Correcting this prevents future engineers from relying on it as a security control and potentially removing one of the real layers by mistake.
- **Sentinel framing retained**: Rather than removing the guard entirely (it is a tautology for the happy path), it was kept and reframed as a loud failure mode for future regressions — a low-cost safety net with no false sense of security.
- **Test rename over new test**: The coverage gap turned out to be a documentation gap, not a code gap — a separate existing test already covered the omitted-parameter path. Renaming and redirecting the comment was cheaper and more accurate than adding a redundant test case.

**✅ What Was Implemented**

- `backend/src/router/AuthRouter.ts`: Rewrote the comment above the `isCliLegacyEscape` check to explicitly state it is a **regression sentinel, not authentication**, enumerate the three actual security layers (session cookie, `isAllowedCliCallback` allowlist, cross-origin unreadability), and describe the only remaining job of the guard — catching a future frontend code path that reaches the endpoint with `legacy=true` but forgets to set `client=cli`.
- `backend/src/router/AuthRouter.test.ts`: Corrected a misleading test name and comment that claimed to cover the "literally omitted `client=`" case; the test actually sends `client=intellij`, so the description was updated to match, with a pointer to the separate tests that cover the omitted-parameter path.

**📁 FILES**
- `backend/src/router/AuthRouter.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:06 PM*