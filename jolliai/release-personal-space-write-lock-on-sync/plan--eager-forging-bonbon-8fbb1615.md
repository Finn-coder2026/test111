---
type: plan
slug: eager-forging-bonbon-8fbb1615
---

# JOLLI-1577 — Release Personal Space write-lock on every sync round outcome

## Context

The **backend** Personal Space write-lock (distinct from the local `vault-write.lock` file) is acquired by `POST /api/mb-sync/credentials` (mint) and identified by `lockOwnerToken`. Today only two success paths release it client-side: `notifyPush` (steady-state push) and `completeMigration` (first-bind). Every other outcome — push rejected, pull-rebase abort, Tier 3 abandoned, mint-then-throw, SIGINT mid-round, idle short-circuit, network drop after mint — leaves the lock held until the backend's 5–9 min TTL expires. During that window every other device the same user owns sees "Personal Space is being synced by another device" and can do nothing.

`pending-lock.json` (`PendingLockStore.ts`) already persists each minted token for 423-attribution; it does **not** free the lock. The ticket adds a real release-on-failure path.

Backend already ships `POST /api/mb-sync/release-lock` with body `{ lockOwnerToken: string }`, returning `202 { released: true }`. Rate-limited (`vault_release_lock`) so the plugin must call at most once per round teardown. Idempotent: a 404 from a never-held / TTL-expired token is recoverable; 400 is a client bug.

## Approach

Track per-round lock ownership in a small mutable holder object created in `runRound`, threaded into `doRound` and into the **wrapper helpers** that already gate every mint / release transition (`mintFresh`, `tryRemint`, `tryCompleteMigration`). On every success transition the wrapper itself mutates the holder, so adding new call sites in the future stays correct by construction. `runRound`'s existing `finally` block consults the holder and, when the lock is still considered held, calls `backend.releaseLock` (best-effort) before returning.

Choices already settled with the user:
- **Backend endpoint**: ✅ exists (`POST /api/mb-sync/release-lock`, `{lockOwnerToken}` body, 202 response).
- **Deferred `completeMigration`**: do NOT release in finally — the deferred retry in a later round handles it; accept one round of TTL latency over racing the backend with two release attempts.
- **Stale tokens from mid-round re-mint**: leave to TTL. Holder tracks only the LATEST `state.creds.lockOwnerToken`; the prior token is released by the next round's mint or by TTL — same as today.
- **`releaseLock` error handling**: best-effort. Log warn + swallow; TTL is the safety net. Round outcome unchanged.

## Bounds of the fix

- **Unwinding exceptions are covered** — any throw inside `doRound` (or its descendants) unwinds through `runRound`'s `try/catch/finally`, so the finally always runs and `releaseLock` fires.
- **SIGINT / SIGTERM / SIGKILL / hard crash / power loss are NOT covered** — there is no `process.on("SIGINT", …)` handler in `cli/src` or `vscode/src`; the CLI just awaits `engine.runRound` (see `SyncCommand.ts:90`). Default SIGINT terminates the process without unwinding pending `await`s, so the finally never runs. Those outcomes still rely on the backend's 5–9 min TTL. Adding graceful signal handling is a separate, larger piece of work (CLI entry + VS Code extension activation lifecycle) and is explicitly out of scope here.
- **Cross-round concurrency**: in `runRound`'s finally the new `releaseLock` call runs **BEFORE** `releaseSyncLock` (see §2b for the order rationale), so the next round cannot start until the backend lock has been released. This eliminates a self-423 race that would otherwise force the next round's mint into a 60 s `vaultLockedRetrySchedule` first-delay wait (the schedule's first entry at `SyncEngine.ts:272`).

## Critical files to modify

### 1. `cli/src/sync/BackendClient.ts`
Add a `releaseLock` method that mirrors `notifyPush`'s shape:

```ts
async releaseLock(args: { readonly lockOwnerToken: string }): Promise<void> {
  await this.request<unknown>("POST", "/api/mb-sync/release-lock", {
    lockOwnerToken: args.lockOwnerToken,
  });
}
```

Docstring should:
- State this is the per-round teardown safety net (success paths still go through `notifyPush` / `completeMigration` first).
- Note backend's 202 response and idempotency for TTL-expired tokens.
- Note callers MUST swallow errors — TTL is the backstop.

Also update `notifyPush`'s existing docstring (line 232–234): the line "If the round crashed before reaching this point, backend's lock TTL releases the lock without client action" is now incorrect — replace with a pointer to `releaseLock` as the failure-path counterpart, with TTL listed only as the SIGKILL backstop.

### 2. `cli/src/sync/SyncEngine.ts`

**2a. Lock-holder type (private to the engine, not exported)**

```ts
interface RoundLockHolder {
  /** Latest minted lockOwnerToken this round, or null if mint never succeeded. */
  token: string | null;
  /** True iff finally should call releaseLock. Cleared on every success path
   *  that released the lock via notifyPush / completeMigration, AND on the
   *  "deferred to next round" branch where backend TTL is the chosen path. */
  releaseInFinally: boolean;
}
```

**2b. `runRound` (lines 456–538) — holder construction + finally wiring**

- Construct `const lockHolder: RoundLockHolder = { token: null, releaseInFinally: false }` before the try.
- Pass `lockHolder` into `doRound(round, ctx, lockHolder)`.
- In the **existing finally** at line 521, **BEFORE** `releaseSyncLock()` (and before `clearInterval`'s effect lapses), add:

  ```ts
  // JOLLI-1577 — release backend Personal Space write-lock on every round
  // outcome (success + failure). Placed BEFORE releaseSyncLock: the next
  // runRound is gated by sync.lock, and if we released sync.lock first,
  // the next round's mint would race our in-flight releaseLock HTTP call
  // and likely 423 → backend retry schedule kicks in with a 60 s first
  // delay (SyncEngine.ts:272), pushing user-visible "Personal Space busy"
  // for the worst part of a minute. Holding sync.lock for the extra
  // ~100-500 ms of the release POST is the cheaper trade.
  //
  // Signal / hard-crash caveat: there is no SIGINT handler installed, so
  // Ctrl-C / SIGKILL / power loss still leak the lock to TTL.
  if (lockHolder.token !== null && lockHolder.releaseInFinally) {
    try {
      await this.opts.backend.releaseLock({ lockOwnerToken: lockHolder.token });
      // pending-lock.json self-lock evidence — same posture as the notifyPush
      // / completeMigration success paths.
      await this.clearPersistedLock();
    } catch (e) {
      // pending-lock.json is intentionally NOT cleared on release failure:
      // the persisted entry then drives the next round's 423-attribution
      // toward `selfLocked=true`, surfacing "Personal Space busy — last
      // round failed" instead of attributing the lock to a peer.
      log.warn(
        "release-lock failed (swallowed; backend TTL will release): %s",
        (e as Error).message,
      );
    }
  }
  ```

  Place this BEFORE `releaseSyncLock()` (next-round race rationale above) AND BEFORE the existing `onRoundComplete` chain-spawn so a chain-spawned worker sees the released lock state.

**2c. Mutate holder INSIDE wrappers (not at call sites)**

To stay correct as call sites multiply or move, mutate in the central wrapper for each transition.

- **`mintFresh` (line 1387)** — the only `backend.mintGitCredentials` caller; covers `doRound`'s initial mint (line 615) and `tryRemint`'s recovery mint (line 1509) automatically. Mutate **IMMEDIATELY after `mintGitCredentials()` resolves at line 1408**, BEFORE the `await this.persistMintedLock(creds)` at line 1412:
  ```ts
  const creds = await this.opts.backend.mintGitCredentials();
  // Backend lock is now held. Update holder BEFORE any awaited local
  // persistence — if persistMintedLock throws (disk full, permission
  // error, …), mintFresh's catch returns { ok: false, code: "mint_failed" }
  // and the round unwinds with the lock still on the backend. Setting
  // the holder here ensures finally still releases it.
  lockHolder.token = creds.lockOwnerToken;
  lockHolder.releaseInFinally = true;
  await this.persistMintedLock(creds);
  return { ok: true, creds };
  ```
  Re-mint overwriting an earlier token is correct: the earlier token is intentionally TTL-released per the user choice above.

- **`tryRemint` (line 1499)** — already calls `mintFresh`, so no separate mutation needed; `mintFresh` already updated the holder.

- **`tryCompleteMigration` (line 1321)** — wraps `backend.completeMigration` (line 1350); called from three sites (1110 deferred-retry, 1208 first-bind body, 1305 recovery path).
  - On the `{ ok: true, deferred: false }` branch (after `clearPersistedLock` at line 1357), set `lockHolder.releaseInFinally = false`.
  - On the `{ ok: true, deferred: true }` branch at line 1346 (HEAD unborn — backend was NOT called this turn), also set `lockHolder.releaseInFinally = false`. Rationale below in the deferred-completion bullet.

- **`notifyPush` call sites (2 — lines 1140, 1290)** — no engine-side wrapper; inline a one-line mutation in each successful try-branch, AFTER `clearPersistedLock`:
  ```ts
  lockHolder.releaseInFinally = false;
  ```
  Confirmed sites by grep `notifyPush(` in SyncEngine.ts (only these two; line 26 is a docstring reference).

- **Deferred-completion sites (TWO, not just the retry block)**:
  - **Migration body sets `completionDeferred = true`** at `SyncEngine.ts:782` (via `migrationResult.completionDeferred`). Add the holder clear at the SAME LINE — the moment we KNOW completion is deferred, finally must NOT release.
  - **`tryCompleteMigration` returns `{ ok: true, deferred: true }`** at line 1346 — already covered by the previous bullet.
  - **The retry block at line 1109–1118** (deferred → retry → still deferred): no further mutation needed because the holder was already cleared upstream. If the retry itself SUCCEEDS, `tryCompleteMigration`'s success branch is the one that calls `clearPersistedLock`; the holder stays cleared. If it FAILS, the holder is also already cleared — backend TTL covers this token, next round mints a fresh one.

  Rationale for clearing AS SOON AS defer is established: any throw / early return between `completionDeferred = true` (line 782) and the retry block (line 1109) — e.g., auto-reconcile failure, pull-rebase abort, push failure — would otherwise hit finally with `releaseInFinally = true` and release the lock. The deferred retry in **this** round (if it ran) and the next round's `completeMigration` both need the backend lock to still exist for the verification step; releasing it early would force the next round into a re-mint cycle and lose `complete-migration`'s idempotency benefit.

**2d. Signature plumbing**

Add `lockHolder: RoundLockHolder` as the trailing parameter on every private method that either calls a mutating wrapper or sits on the path between `runRound` and one. Confirmed list (grep both `mintFresh` and `tryRemint` callers):

- `doRound` (line 607) — calls `mintFresh` (615) and threads down everywhere.
- `mintFresh` (1387) — mutates.
- `tryRemint` (1499) — calls `mintFresh`.
- `tryCompleteMigration` (1321) — mutates.
- `pushWithRetry` (search by name) — calls `tryRemint` on non-FF / 401 / 404 recovery.
- `runFirstBindMigration` (1181) — produces `completionDeferred`, calls `tryCompleteMigration`.
- **`fetchOrCloneWithRetry` (line 1761)** — calls `tryRemint` at line 1827 on 401 / 404 recovery. Missing this thread breaks typecheck AND means clone/fetch recovery mints don't update the holder.

Do NOT add it to `RoundState`: `RoundState` is per-`doRound`; `lockHolder` outlives `state` so the finally in `runRound` can consult it. Threading as an explicit trailing parameter keeps lifetimes visible at every site.

### 3. `cli/src/sync/BackendClient.test.ts`
Add a `releaseLock` test mirroring the existing `notifyPush` tests:
- Posts to `/api/mb-sync/release-lock` with `{lockOwnerToken}` body.
- 202 success returns without throwing.
- Backend 4xx surfaces as `SyncBackendError` (verify 400 invalid_request and 404 personal_space_not_found shapes don't crash the request layer).

### 4. `cli/src/sync/SyncEngine.test.ts`

Add backend-mock fixture upgrade — `releaseLock: vi.fn().mockResolvedValue(undefined)` must land on EVERY existing backend mock builder (search `mintGitCredentials:` in the test file and add a sibling key). Without this, existing tests that previously didn't care about `releaseLock` will throw because the new finally calls an undefined mock method.

Then add the leak-fix matrix (use existing "persists lockOwnerToken …" test around line 1506 as the template):

| # | Scenario | Assertion |
|---|---|---|
| 1 | Push fails after successful mint | `releaseLock` called once with the minted token; `pending-lock.json` cleared |
| 2 | Clone/fetch fails after successful mint | `releaseLock` called once; `pending-lock.json` cleared |
| 3 | `doRound` throws unexpectedly after successful mint | `releaseLock` called once from `runRound`'s outer catch path (via finally) |
| 4 | `persistMintedLock` throws (e.g., EACCES) after `mintGitCredentials` succeeds | `releaseLock` called once with the minted token — confirms the holder is updated **before** the disk persistence await (High #1) |
| 5 | `notifyPush` succeeds | `releaseLock` NOT called |
| 6 | `completeMigration` succeeds | `releaseLock` NOT called |
| 7 | `completionDeferred = true` set (via either line 782 migration body or line 1346 `{ ok: true, deferred: true }`), then a downstream step throws BEFORE the deferred-retry block | `releaseLock` NOT called — confirms the holder clears at the moment defer is established, not only at the retry-failure branch (Medium #4) |
| 8 | `completionDeferred = true`, retry succeeds in same round | `releaseLock` NOT called (retry's success branch already cleared via `tryCompleteMigration`) |
| 9 | `releaseLock` itself throws | warn logged; round result unchanged; `pending-lock.json` NOT cleared (drives next round's selfLocked attribution) |
| 10 | Mid-round re-mint via `tryRemint` (any of its callers) | `releaseLock` called with the LATEST token; the original is left to TTL |
| 11 | Mid-round re-mint via `fetchOrCloneWithRetry` 401 / 404 recovery (line 1827) | Same as #10 — confirms `fetchOrCloneWithRetry` was threaded with `lockHolder` (Medium #3) |
| 12 | sync.lock acquisition miss at line 462 (never reaches mint) | `releaseLock` NOT called (token is null) |
| 13 | Finally ordering: `releaseLock` resolves BEFORE `releaseSyncLock` is called | Spy on `backend.releaseLock` + `releaseSyncLock` (or its instrumented surrogate) with a recording timeline; assert `releaseLock` settled first. Backs the "no self-423 race" invariant (Medium #5) |

### 5. Doc-comment touch-ups in `cli/src/sync/SyncEngine.ts`

- Around line 1120 (`notifyPush` call site comment): remove "backend releases the lock here" framing-as-only-release; mention `releaseLock` as the failure-path complement.
- Around line 1340 (`completeMigration` call site comment): same edit.
- Around line 1099–1118 (deferred-completion branch): add a sentence noting the explicit holder mutation and why (defer release to next round's `completeMigration`).

## Verification

- **Unit**: `npm run test -w @jolli.ai/cli` — focus on `SyncEngine.test.ts` (the new 9-row matrix) and `BackendClient.test.ts` (the new `releaseLock` tests).
- **Coverage**: must stay ≥ 97% statements / 96% branches / 97% functions / 97% lines (cli/vite.config.ts). The new finally branch is a cold path — tests 1, 2, 3, 7 above exercise it explicitly.
- **Typecheck**: `npm run typecheck` (cli + vscode).
- **Lint**: `npm run lint` (Biome — warnings fail).
- **Full chain**: `npm run all` before commit.
- **Acceptance**: re-run `vitest.acceptance.config.ts`; confirm zero new regressions vs the four pre-existing failures.
- **Manual smoke (optional, if backend reachable)**: SIGINT the CLI between mint and push; observe via backend logs / a second device's status bar that the lock releases within seconds (not the 5–9 min TTL).

## Out of scope

- **Adding the backend endpoint** — already shipped.
- **Releasing stale tokens from mid-round re-mint** — explicit user choice; TTL handles them.
- **Graceful signal handling (SIGINT / SIGTERM)** — would require installing process-level handlers on both the CLI entry and the VS Code extension activation lifecycle, plus a way for those handlers to reach into the running `runRound` for cleanup. Tracked as a follow-up; the backend's 5–9 min TTL is the backstop for those terminations as well as SIGKILL / hard crash / power loss.
- **`vault-write.lock` semantics** — different lock, different ticket.
- **Server-side WebSocket / SSE for sibling-tab UI flips** — handled by backend's existing `publishVaultLockReleased`.