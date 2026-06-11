---
commitHash: bfdddec3a7c0b07a60cb9ffa3b6d0e90c8bd971c
branch: fix-first-bind-completemigration-409
author: foster.han
date: 2026-06-01T10:15:29+08:00
type: commit
commitType: rebase
---
# Fix completeMigration defer to also guard born-but-unpushed HEAD

- **Commit:** `bfdddec3a7c0b07a60cb9ffa3b6d0e90c8bd971c`
- **Branch:** `fix-first-bind-completemigration-409`
- **Author:** foster.han
- **Date:** June 2, 2026 at 1:27 PM
- **Duration:** 1 day
- **Changes:** 2 files changed, +110 insertions, −16 deletions
- **Conversations:** 15 turns

---

## Plans & Notes

- Plan: Fix first-bind `completeMigration` 409 deadlock (bootstrap-merge regression)

## Quick recap

This commit fixed a deadlock that caused the first sync of a new memory folder to silently succeed in the UI while leaving the remote repository completely empty. The root cause was a hidden assumption in the migration gate: it used "does a local commit exist?" as a proxy for "is that commit already on the remote server?", which broke when the bootstrap-merge feature began creating local commits before pushing them. The fix replaced that proxy check with a direct ancestry query against the remote branch, so the gate now correctly defers when a commit exists locally but has not yet been uploaded. Eight existing tests were updated to reflect the corrected behavior, and a new regression test was added to cover the specific born-but-unpushed scenario that caused the deadlock.

---

## E2E Test (1)

### 1. First sync succeeds on a brand-new memory folder (no 409 deadlock)

**Preconditions:** Have a Jolli account with no memory folder set up yet (or use a second account / test account that has never connected a folder).

**Steps:**
1. Open the app and go through the setup flow to connect a new, empty memory folder for the first time.
2. Wait for the initial sync to complete and watch the sync status indicator in the app.
3. Check the sync status indicator — note whether it shows success or an error.
4. Open your connected private repository (e.g. on GitHub) and confirm it is no longer empty — at least one commit should be visible.
5. Trigger a second manual sync from the app (or wait for the next automatic sync cycle).
6. Check the sync status indicator again and confirm no error appears.

**Expected Results:**
- After the first sync, the status indicator shows a success state (not an error or spinner stuck indefinitely).
- The private repository contains at least one commit — it is not empty.
- The second sync completes without showing a 409 error or leaving the folder in a permanently stuck state.
- The memory folder remains fully functional and continues syncing normally on subsequent attempts.

---

## Summary (1)

### 01 · First sync deadlock: migration gate blocked push before commit reached remote `bugfix`

**⚡ Why This Change**

After setting up a new memory folder, the first sync showed a success indicator in the UI but the private repository remained completely empty. A second sync attempt then returned a 409 error, leaving the folder permanently stuck and unable to sync.

**💡 Decisions Behind the Code**

- **Ride existing defer machinery rather than adding a new push step:** The codebase already had a defer-then-retry path where the gate could signal "not ready yet," let the round's normal push step run, and then retry completion afterward. Inserting an extra push call inside the migration gate would have duplicated push logic and created ordering risks. Deferring instead keeps the fix minimal and self-contained within the existing round structure.
- **Test the real condition, not a proxy:** The original guard tested local HEAD existence as a stand-in for remote commit availability. This is inherently fragile — any future feature that creates a local commit before pushing would silently re-introduce the same class of bug. Switching to a direct remote-ancestry check makes the guard robust to new commit-creation paths without requiring those authors to know about this invariant.
- **Update existing tests rather than leaving them encoding broken behavior:** The eight affected tests were passing before the fix because their mocks happened to match the pre-fix code path, not because they were testing correct behavior. Leaving them unchanged would have meant the test suite actively validated the deadlock scenario as correct. Updating them to supply realistic mock values makes the suite a genuine safety net going forward.

**✅ What Was Implemented**

- The defer condition inside the migration completion gate in `SyncEngine.ts` was widened from "HEAD is unborn" to "HEAD is unborn OR HEAD is not yet reachable from the remote branch." Previously the gate only deferred when no local commit existed at all; after bootstrap-merge began creating local commits before pushing, the gate saw a born HEAD and immediately tried to register that commit with the backend — which returned 409 because the commit had never been uploaded. The fix uses an ancestry check against the remote tracking ref so both the empty-repo case and the born-but-unpushed case are handled identically.
- Eight existing tests in `SyncEngine.test.ts` were updated to supply a realistic remote-ancestry mock value of true, reflecting that in those scenarios the relevant commit genuinely is already on the remote. Without this correction the tests were encoding the pre-fix broken behavior as the expected outcome, meaning they would have passed even with the bug present.
- A new regression test was added covering the exact deadlock scenario: HEAD born locally but not yet pushed, causing the gate to defer, the steady-state push to upload the commit, and the deferred retry to complete migration successfully against the now-present commit.

**📁 FILES**
- `cli/src/sync/SyncEngine.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:29 PM*