---
commitHash: 554297db06aab69b7731d38ac69045f8dc6ee8a1
branch: JOLLI-1577-release-personal-space-write-lock
author: foster.han
date: 2026-05-28T01:38:48.000Z
type: commit
commitType: commit
filesChanged: 8
insertions: 234
deletions: 82
---
# Part of JOLLI-1577: Gate SSE lock_released on releaseVaultLock boolean return and fix stale poll timeout on SSE connect

- **Commit:** `554297db06aab69b7731d38ac69045f8dc6ee8a1`
- **Branch:** `JOLLI-1577-release-personal-space-write-lock`
- **Author:** foster.han
- **Date:** May 28, 2026 at 10:26 AM
- **Duration:** 1 day
- **Changes:** 8 files changed, +234 insertions, −82 deletions
- **Conversations:** 7 turns

---

## Quick recap

Three user-facing bugs in the vault sync lock system were fixed in this batch of changes. The most critical was a lock-leak in the plugin credential handshake: if anything failed after the plugin acquired the vault lock — a database blip, a token minting error, or any unhandled exception — the lock would remain held for up to five minutes, blocking every other device from syncing. A safety net now guarantees the lock is always released on any non-successful exit from that flow.

The second fix addressed the real-time "vault busy" banner shown in browser tabs. The event that clears the banner was being broadcast even when the underlying release operation was a no-op — for instance, when the lock had already expired and been taken by a newer session. The release function now reports whether it actually freed the lock, and the broadcast is skipped when it did not. This closes a race that could cause the busy indicator to disappear on sibling devices while a sync was still in progress.

The third fix corrected the browser-side polling behavior. The hook that tracks vault lock state is designed to stop polling once a live event stream is established, but a timer scheduled before the stream opened was firing anyway, producing a redundant network request. The timer is now cancelled the moment the stream reports healthy, and the error-recovery path correctly detects whether polling needs to be re-armed if the stream later drops.

---

## E2E Test (3)

### 1. Vault lock released after a sync error (no 5-minute lockout)

**Preconditions:** Have two browser tabs open, both logged in to the same account. The account must have a personal vault space set up and connected to GitHub. You will also need the Jolli Obsidian plugin installed and authenticated.

**Steps:**
1. In one browser tab, open your personal vault space and note that the vault status banner shows no "busy" or "locked" indicator.
2. Using the Obsidian plugin, start a sync — but immediately disconnect your internet connection (or simulate a server error) right after the sync begins, so the handshake fails partway through.
3. Reconnect your internet and wait about 10 seconds.
4. In the second browser tab, refresh the vault space page and check the vault status banner.
5. Attempt to start a new sync from the Obsidian plugin.

**Expected Results:**
- The vault status banner in the second tab should NOT show a "vault busy" or "locked" message after the failed sync — it should return to its normal idle state within a few seconds, not after a 5-minute wait.
- The Obsidian plugin should be able to start a fresh sync immediately without being told the vault is locked.

### 2. "Vault busy" banner clears only when the correct sync session finishes

**Preconditions:** Have two browser tabs open to the same personal vault space. The Jolli Obsidian plugin must be installed and actively syncing.

**Steps:**
1. Start a sync from the Obsidian plugin and confirm the "vault busy" banner appears in both browser tabs.
2. While the sync is still in progress, open a third browser tab to the same vault space.
3. In the third tab, observe the vault status banner — it should still show "busy."
4. Let the sync complete normally in the plugin.
5. Watch all open browser tabs after the sync finishes.

**Expected Results:**
- While the plugin sync is actively running, all browser tabs should continue to show the "vault busy" banner — it must NOT disappear prematurely on any tab.
- Only after the plugin sync fully completes should the banner clear across all tabs simultaneously.

### 3. Browser stops polling for vault status once live event stream connects (no duplicate status checks)

**Preconditions:** Have a personal vault space open in the browser. Open your browser's developer tools and go to the Network tab so you can observe outgoing requests (filter by "vault-lock" or "lock-status" to narrow results).

**Steps:**
1. Navigate to your personal vault space page.
2. Watch the Network tab in developer tools for any requests to check vault lock status.
3. Wait 35 seconds without doing anything.
4. Count how many vault lock status requests appear in the Network tab during that 35-second window.

**Expected Results:**
- You should see exactly one vault lock status request fire when the page first loads.
- After the live event stream connects (usually within 1–2 seconds of page load), no additional vault lock status polling requests should appear during the 35-second wait — the browser should rely on the live stream instead of continuing to poll.

---

## Summaries (4)

### 01 · Vault lock always released after plugin handshake, even on unexpected errors

**⚡ Why This Change**

If anything went wrong after the plugin acquired the vault lock during the credential handshake — a database hiccup, a token minting failure, or any other unexpected exception — the lock would remain held for up to five minutes. During that window, every other device trying to sync would be blocked.

**💡 Decisions Behind the Code**

- **Try/finally over explicit release in each branch**: Putting the release in a `finally` block means new code paths added in the future automatically inherit the safety guarantee without requiring the author to remember to add a release call. The alternative — auditing every branch individually — had already failed once (the two 503 branches were missing the SSE broadcast), and would fail again as the handler grows.
- **`handedOff` flag to distinguish success from failure**: The finally block needs to know whether the plugin is legitimately keeping the lock (successful handshake) or whether it should be released. A boolean flag set just before `res.json` is the simplest way to express this intent without restructuring the control flow or introducing a custom exception type.

**✅ What Was Implemented**

- `MemoryBankSyncRouter.ts` (the `/credentials` endpoint): wrapped the entire post-acquire block in a `try/finally`. The `finally` branch checks a `handedOff` flag; if the handshake did not complete successfully, it releases the lock and conditionally broadcasts the release event. The two explicit early-return 503 paths (`pending_flush_failed`, `token_mint_failed`) were simplified to remove their own release calls, which are now handled exclusively by `finally`.
- `MemoryBankSyncRouter.test.ts`: added a regression test that simulates a database fault inside the drain helper after lock acquisition and asserts the lock is released before the error response is returned. Also added a minimal `activeUserDao` stub to the shared test context, which was the root cause of six pre-existing tests returning 500 instead of their expected 200/503.

**📁 FILES**
- `backend/src/router/MemoryBankSyncRouter.ts`
- `backend/src/router/MemoryBankSyncRouter.test.ts`
- `===CATEGORY===`
- `bugfix`

### 02 · SSE lock-released broadcast gated on whether the lock was actually freed `bugfix`

**⚡ Why This Change**

The real-time event that tells browser tabs the vault is no longer busy was being sent even when the underlying release operation did nothing — for example, when a different sync session was holding the lock. This caused the "vault busy" banner to disappear prematurely on sibling devices.

**💡 Decisions Behind the Code**

- **Return boolean from the release function rather than having callers inspect lock state separately**: The alternative was to let callers re-query the lock owner after releasing to decide whether to broadcast. That would introduce a race window between the release and the re-query, and would require two round-trips to the cache. Returning the result of the atomic compare-and-delete operation is both cheaper and race-free.
- **Gate broadcast on the boolean at every call site**: An earlier version broadcast unconditionally on the assumption that the caller already knew it was the owner. The reviewer identified two call sites where that assumption was wrong — the lock could have expired and been re-acquired by another session between the caller's last check and the release. Gating on the boolean closes that gap at all four sites consistently.

**✅ What Was Implemented**

- `VaultSyncLockStore.ts`: changed `releaseVaultLock` to return `Promise<boolean>` instead of `Promise<void>`. The boolean reflects whether the owner-checked release actually freed the lock (`true`) or was a no-op due to a value mismatch (`false`). Cache errors now return `false` rather than swallowing silently.
- `MemoryBankSyncRouter.ts`: updated all four call sites (`/credentials` finally block, `/notify-push` post-binding branch, `/release-lock`, `/complete-migration`) to branch on the boolean before calling `publishVaultLockReleased`. `VaultSyncLockStore.test.ts` was extended with explicit assertions that a stale release returns `false` and an owner release returns `true`.

**📁 FILES**
- `backend/src/services/space-content/VaultSyncLockStore.ts`
- `backend/src/router/MemoryBankSyncRouter.ts`
- `backend/src/services/space-content/VaultSyncLockStore.test.ts`

### 03 · Frontend polling timer correctly cancelled when live event stream connects `bugfix`

**⚡ Why This Change**

The browser was supposed to stop polling for vault lock status once a live event stream was established, but a stale scheduled poll was firing anyway. A test confirmed the hook was making two polling requests when only one was expected.

**💡 Decisions Behind the Code**

The root cause was a sequencing gap: the initial probe scheduled its follow-up timeout before the event stream had a chance to open. Once the stream reported healthy, there was no code to cancel the already-queued timeout. Clearing it inside the `connected` handler is the minimal targeted fix — it does not change when polling starts or how the error recovery path works, only ensures the one stale timer is cancelled.

**✅ What Was Implemented**

- `UseVaultLockState.ts`: added `clearTimeout` inside the `connected` event listener so the already-scheduled fallback poll is cancelled the moment the stream reports healthy. Also added `timeoutHandle = undefined` at the top of the `probe` function so that when a scheduled poll fires, the handle is cleared before any async work begins — this lets the error handler correctly detect whether polling needs to be re-armed.
- `UseVaultLockState.test.ts`: added a regression test that arms the initial poll, fires the `connected` event, advances the clock by 30 seconds, and asserts exactly one polling request was made.

**📁 FILES**
- `frontend/src/hooks/UseVaultLockState.ts`

### 04 · Mirror refresh failure during vault flush treated as non-fatal `bugfix`

**⚡ Why This Change**

A test was asserting that a failed pre-flush mirror refresh should abort the entire flush operation and produce no commit. The implementation had been updated to treat that refresh as a best-effort step and continue anyway, leaving the test and the code in direct conflict and causing CI to fail.

**💡 Decisions Behind the Code**

The implementation's best-effort approach was kept and the test was updated to match it, rather than reverting the implementation to abort on refresh failure. The pre-flush refresh is an optimization to land commits on the freshest possible parent; if it fails, the push layer already has a retry path that refreshes and retries on a non-fast-forward rejection. Aborting on a transient mirror hiccup would stall web edits unnecessarily when the local mirror might already be current.

**✅ What Was Implemented**

Updated the test in `VaultWriteFlusher.test.ts` to match the current implementation: a failed pre-flush refresh now expects one successful commit and no failures, reflecting the "stale parent retry" safety net in the push logic. The test description was also rewritten to explain the intent.

**📁 FILES**
- `backend/src/services/space-content/VaultWriteFlusher.test.ts`

---

*Generated by Jolli Memory · June 3, 2026 at 8:46 PM*