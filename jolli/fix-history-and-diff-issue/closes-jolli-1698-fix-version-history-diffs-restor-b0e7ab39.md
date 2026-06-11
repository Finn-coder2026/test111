---
commitHash: b0e7ab392a102241a066eb5c1eb8b19c828ac97d
branch: fix-history-and-diff-issue
author: foster.han
date: 2026-06-10T16:43:51+08:00
type: commit
commitType: squash
---
# Closes JOLLI-1698: Fix version history diffs, restore, and git-backing

- **Commit:** `b0e7ab392a102241a066eb5c1eb8b19c828ac97d`
- **Branch:** `fix-history-and-diff-issue`
- **Author:** foster.han
- **Date:** June 10, 2026 at 4:49 PM
- **Duration:** 2 days (Jun 8, 2026 — Jun 10, 2026)
- **Changes:** 55 files changed, +3000 insertions, −2771 deletions
- **Conversations:** 79 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2451](https://jolli.ai/very/articles?doc=2451)

---

## Plans & Notes (4)

- 设计方案：Company / JolliMemory 空间改造为 git-backed 存储
- Fix version-history restore + change diff semantics
- 统一后端 git-CLI 封装:把 vault 与所有直接 git 调用并入单一执行层
- [Fix version-history restore + change diff semantics](https://jolli.ai/very/articles?doc=2450)

## Quick recap

The version history panel received a thorough overhaul of how diffs are presented. Each version entry now shows only what that specific version introduced — the change between it and its immediate predecessor — rather than everything accumulated between that point and the current document. Every version entry, including the current one, is now clickable to view its diff, and the restore button is hidden only for the current version where restoring would have no effect. The oldest version of a file shows the entire document as newly added.

Several correctness gaps in git-backed spaces were closed at the same time. When a file was renamed or moved, the history panel previously showed the entire file as newly added; the system now detects renames and reads the predecessor content from the correct location in the older commit. When a file was deleted and a new file was created at the same path, the history panel previously included commits from the old deleted file, and clicking those entries produced an error; the fix detects the most recent deletion of a path and limits the history walk to commits made after that point, treating the recreated file as a distinct file with its own independent history. The "Current" badge in git-backed and personal vault spaces now correctly appears on the newest history entry, giving users a clear anchor point in the list.

Timestamps in the version history panel now reflect when each edit was actually made rather than when the content was published. The publish process had been rewriting all timestamps in a batch to the same instant, collapsing a series of distinct edits into a single moment in the history rail. Errors encountered while reading a previous file version — such as timeouts or mirror corruption — no longer silently produce a diff showing the entire file as newly added; only a genuinely missing path is treated as a new-file addition, while all other failures surface as an explicit error.

The restore flow was made reliable end-to-end. A successful restore now immediately updates the visible editor and leaves the autosave system with no stale content to write back, closing a window where a subsequent auto-save could silently overwrite the restored content with whatever had been on screen before.

The local development server's stop command was also fixed. It previously failed to terminate the actual server process, leaving it running in the background and blocking the port. Subsequent restarts would silently bind to a different port, causing requests to continue hitting the old server. The fix records the entire process group at startup and terminates all processes in that group on stop, so the port is reliably freed and the next start always takes over correctly.

Version history for git-backed spaces received several interconnected fixes. The history list now correctly marks the most recent entry as the current version, and clicking any past entry shows only what that version introduced rather than the cumulative difference from today's document. Full commit history is now available: repositories were previously cloned with only the most recent commit, so the history panel showed a single entry regardless of how many changes had been made. Existing repositories with this limitation are automatically upgraded to full history on their next scheduled update.

Restoring a past version now visibly updates the editor immediately. Previously, the restore operation saved the content on the server but left the editor showing the old text, creating a window where the editor's autosave could silently overwrite the restored version. The editor now reloads in place as soon as the restore completes, and the autosave is suspended during the reload.

Two long-standing blockers for git-connected spaces were also resolved. Spaces connected to a GitHub repository could not be deleted because no disconnect option existed, leaving them permanently stuck. Deletion now succeeds and preserves enough information for future automated cleanup of the associated pull request and branch; users see a warning explaining what will need manual attention on GitHub. The repository picker in space settings now shows which repositories are already in use by another space, with those entries disabled, so users learn about conflicts before attempting to save rather than after receiving an error.

Version History in git-backed and personal vault spaces received several interconnected fixes. Files that had been renamed now show correct diffs across the rename boundary: the history panel resolves the name a file had at each historical commit before reading its content, so clicking any version in the list produces the right comparison rather than a "file not found" error. The diff for each version now shows what that version introduced relative to its predecessor, and the predecessor lookup correctly crosses rename boundaries in both directions.

The history list itself was also corrected to stop including commits where the file did not exist. Git's similarity detection can mistakenly chain a file's history into an unrelated file; the backend now detects the point where each file's current incarnation began and excludes earlier, unrelated commits from the list.

For git-backed spaces specifically, the history panel now queries by document identity rather than by file path. This eliminated a bug where spaces with a configured root path would silently produce empty history, and it also means the panel follows document switches immediately — switching documents while the history panel is open now updates the list at once rather than freezing on the previous document's history.

---

## E2E Test (6)

### 1. Version history diff shows what each version introduced, not all changes since then

**Preconditions:** Have a document in any space with at least 3 saved versions in its version history.

**Steps:**
1. Open a document that has multiple versions in its history and click the version history icon or panel to open the history list.
2. Click on the second-oldest version in the list (not the very oldest, not the current one).
3. Look at the diff view that appears — note the label at the top showing which two versions are being compared.
4. Verify that the diff shows only the changes introduced by that specific version (what changed between the version before it and itself), not everything that has changed since that point up to today.
5. Now click the very oldest version in the list.
6. Verify that the diff shows the entire document as newly added (since there is no prior version to compare against), and that no "Restore" button appears when the currently active version is selected.

**Expected Results:**
- For a middle version, the diff compares the previous version against that version — the label should read something like "Previous (vN) → This version (vN+1)" rather than referencing the current live document.
- Only the lines that changed between those two consecutive versions are highlighted, not the full accumulated history.
- For the oldest version, the entire document content appears as newly added (green), with no "previous" side.
- When the version already shown in the editor is selected, the Restore button is hidden.

### 2. Restoring a historical version immediately updates the visible editor

**Preconditions:** Have a document with at least 2 saved versions so you can restore an older one.

**Steps:**
1. Open a document and note its current content on screen.
2. Open the version history panel and click on an older version whose content is visibly different from the current document.
3. In the diff view, click the "Restore" button to restore that older version.
4. After the success message appears, look at the editor on screen without refreshing the page.
5. Make no further edits and wait about 30 seconds (long enough for an auto-save to run).
6. Refresh the page and verify the document still shows the restored content.

**Expected Results:**
- Immediately after clicking Restore and seeing the success toast, the editor on screen should update to show the restored version's content — no manual refresh needed.
- After waiting for auto-save, the restored content should remain unchanged (auto-save should not overwrite it with the old stale content).
- After a full page refresh, the document should still display the restored content.

### 3. Version history scoped to current file only — deleted-and-recreated files show no old history

**Preconditions:** Have a git-backed space or personal vault where a file has been deleted and then a new file created at the exact same path.

**Steps:**
1. Open the file that was recreated at a previously-used path and open its version history panel.
2. Scroll through the entire history list and look for any entries that belong to the old deleted file (entries dated before the file was recreated, or a "deleted" entry).
3. Click each entry that appears in the list to open its diff view.

**Expected Results:**
- The history list should show only commits that belong to the current incarnation of the file — no entries from before the file was deleted should appear.
- No entry in the list should be a deletion commit for the old file.
- Clicking any entry in the list should open a diff view without any 404 error or broken state.

### 4. Version history timestamps show individual edit times, not the publish/rebase time

**Preconditions:** Have a git-backed space or personal vault where several edits were made at different times and then published together in a batch (which triggers a rebase).

**Steps:**
1. Open a document that had multiple edits published together in a single publish operation and open its version history panel.
2. Look at the timestamps shown next to each version entry in the history list.

**Expected Results:**
- Each version entry should show the time when that individual edit was actually made, not the same shared timestamp for all entries in the batch.
- If three edits were made at 9:00, 9:15, and 9:30 and then published together at 10:00, the history list should show three distinct timestamps (9:00, 9:15, 9:30) — not three entries all showing 10:00.

### 5. "Current" badge appears on the latest entry in git-backed space history lists

**Preconditions:** Have a document in a git-backed space or personal vault with at least one commit in its history.

**Steps:**
1. Open a document in a git-backed space or personal vault and open its version history panel.
2. Look at the topmost (most recent) entry in the history list.
3. Scroll down to check a second or third entry further down the list.

**Expected Results:**
- The topmost entry in the history list should display a "Current" badge or ribbon, clearly marking it as the version currently shown in the editor.
- Entries further down the list should not show the "Current" badge.
- The topmost entry should still be clickable (pointer cursor, hover highlight) so its diff can be viewed, even though it is the current version.

### 6. Rename or move commit diff shows actual changes, not whole file as newly added

**Preconditions:** Have a git-backed space or personal vault where a file has been renamed or moved to a different path, with content that existed before the rename.

**Steps:**
1. Open the renamed or moved file and open its version history panel.
2. Find the commit in the history list that corresponds to the rename or move operation and click it.
3. Look at the diff view that appears.

**Expected Results:**
- The diff should show only the lines that actually changed in that commit (if the rename was a pure rename with no content edits, the diff should show no additions or deletions).
- The diff should NOT show the entire file as newly added (a wall of green lines) — that would indicate the old path was not found correctly.

---

## Source Commits (3)
- `716fa1c0` Fix history panel rename-tracking, copy-boundary scoping, and git-backing docId routing  _(+1083 −206 · 18 turns · Jun 10, 2026)_
- `4f172e57` Fix history diff to show previous→this version instead of historical→current  _(+564 −132 · 3 turns · Jun 8, 2026)_
- `733574fa` Fix history/diff to use author date and scope commits to current file incarnation  _(+210 −71 · 17 turns · Jun 8, 2026)_

---

## Summaries (24)

### 01 · Version history diff now shows what each specific version introduced `feature`

**⚡ Why This Change**

Clicking a version in the history panel showed a diff comparing that historical snapshot against the current live document, so users saw all accumulated changes since that point rather than what that specific version actually changed.

**💡 Decisions Behind the Code**

- **Backend supplies the predecessor snapshot**: Computing the diff purely on the frontend by comparing adjacent rows in the paginated list would break across page boundaries and would break for git-space histories where gaps between commits touching a file are common. Fetching the predecessor server-side in the detail response keeps the frontend stateless and correct in all cases.
- **Clickability restored for the current version**: Making the current version non-clickable was a reasonable guard when the diff was always "historical → current" — the diff would be empty or misleading. With the diff direction flipped to "previous → this", the current version has the most useful diff of all, so clickability was restored while the restore action itself was suppressed via the confirm button flag.
- **Deleting the old dialog rather than updating it**: The old popover dialog still implemented the discarded "historical → current" diff path. A thorough search confirmed it was unreachable in production for all space types — only its own test file referenced it. Updating it would maintain dead code and a misleading test suite.
- **Shared classification helper**: The "is this the current/latest version?" logic was previously inlined in the list item component. Extracting it into a single exported function means the two call sites cannot drift apart — a future change to what counts as "current" only needs to happen in one place.
- **Distinguish "file didn't exist yet" from "read failed" for the predecessor**: When reading a file at an older commit, a missing-path error means the file was introduced in the selected version and the diff should show everything as added — a valid, expected state. Any other error must surface as a server error rather than being silently treated as "no predecessor," which would produce a misleading diff. The two cases are separated by inspecting the specific error message from git.

**✅ What Was Implemented**

- Extended the backend history detail endpoint: `DocHistoryDao.ts` gained `getPreviousDocHistory(docId, version)` to find the largest version strictly below the given one. `DocHistoryRouter.ts` now attaches a `previousSnapshot` field to the detail response — for database-backed articles it queries the predecessor record; for git-space articles it walks the file's commit history one step back and reads the file at that prior commit, with rename-aware path resolution and strict error classification to distinguish a genuinely missing path from any other failure.
- Updated `VersionHistoryTypes.ts` to declare `previousSnapshot?: DocSnapshot` on `DocHistoryDetailResponse`. `HistoryPanel.tsx` diff helpers now diff `previousSnapshot → docSnapshot`; the oldest version or first commit shows the whole document as newly added. The now-redundant parallel fetch of the current doc inside the DB-backed version-click handler was removed.
- Added i18n keys (`diffPreviousLabel`, `diffThisLabel`, `diffInitialLabel`) to `HistoryPanel.content.ts`, replacing the old "Historical (vN) → Current (vN)" format with "Previous (vN) → This version (vN)".
- `VersionHistoryItem.tsx` had `isNonClickable` narrowed to only cover move entries. The current and latest versions are now clickable with pointer cursor and hover styling. A new exported `getVersionItemFlags()` function centralises the "is this the current version?" classification so both the list item and the panel use the same rule. `HistoryPanel.tsx` now passes `showConfirm={!selectedIsCurrent}` to the diff dialog, hiding the restore button when the selected version is already the current one.
- `VersionHistoryDialog.tsx` and its test file were deleted after confirming no production code imported them. The orphaned `CurrentDocInfo` type was also removed from `VersionHistoryTypes.ts`.

**📁 FILES**
- `backend/src/dao/DocHistoryDao.ts`
- `backend/src/router/DocHistoryRouter.ts`
- `frontend/src/ui/rail/HistoryPanel.tsx`
- `frontend/src/components/version-history/VersionHistoryTypes.ts`
- `frontend/src/components/version-history/VersionHistoryItem.tsx`

### 02 · Restoring a historical version now reliably updates the visible editor `bugfix`

**⚡ Why This Change**

Clicking "Restore" in the version history panel showed a success toast and saved to the database, but the editor on screen never changed. A subsequent auto-save could then silently overwrite the restored content with the stale visible content still in the editor.

**💡 Decisions Behind the Code**

- **Event-driven reload over direct coupling**: The history panel and the editor pane live in separate parts of the component tree with no shared ref or callback prop. A window-level custom event — matching the existing changeset-apply pattern already in the codebase — lets the panel signal the editor without introducing new prop drilling or context wiring. A `VersionHistoryContext` provider already existed as dead code and was never rendered, confirming it was the wrong abstraction.
- **Synchronous store hydration before the async reload**: The reload event is fire-and-forget by design — it triggers a full editor remount in a separate component with no return channel. Writing the restored content into the store synchronously before the reload is dispatched closes the autosave race at the point where it originates without restructuring the event-driven reload architecture. The async reload's role is then narrowly to refresh the visible editor surface; persistence is guaranteed by the synchronous store update regardless of the reload's outcome.
- **No pre-mutation of the store before saving**: The original restore code updated the zustand store directly before saving, but the visible editor is driven by local React state initialized from a load effect gated on JRN changes, making same-JRN store updates invisible to the editor surface. Removing the pre-mutation and relying on the post-save store update and reload makes the store and the screen consistent from a single source of truth — the freshly fetched server doc — and eliminates the window where a stale autosave could undo the restore.

**✅ What Was Implemented**

- Added `DocHistoryEvents.ts` exports: a new `DOC_VERSION_RESTORED_EVENT` constant, a `dispatchDocVersionRestored(jrn)` helper, and an `isDocVersionRestoredEventForJrn` guard, mirroring the existing doc-history-changed event pattern.
- Refactored `ArticleEditorPane.tsx` to extract a `reloadDocInPlace(jrn)` callback — shared by the changeset-apply path and the new restore path — that re-fetches the doc, calls `syncStoreFromDoc` to re-hydrate store state, bumps the editor remount key, and fires the history-changed event. A new `useEffect` listens for `DOC_VERSION_RESTORED_EVENT` and calls this callback when the event's JRN matches the open document.
- `HistoryPanel.tsx` now synchronously updates the editor store with the restored content immediately after the save completes, before dispatching the async reload event. For git-backed spaces this calls `setSplitContent`; for other spaces it calls `setFullMarkdown`. This makes the store internally consistent so autosave sees no dirty state and cannot overwrite the restored content even if the subsequent reload is slow or fails.
- Simplified `HistoryPanel.tsx` `handleConfirmRestore`: removed the pre-save store mutations that were invisible to the editor surface, and replaced them with a `dispatchDocVersionRestored` call after `saveNow` succeeds.

**📁 FILES**
- `frontend/src/util/DocHistoryEvents.ts`
- `frontend/src/ui/ArticleEditorPane.tsx`
- `frontend/src/ui/rail/HistoryPanel.tsx`

### 03 · Version history scoped to current file incarnation, not deleted predecessors `bugfix`

**⚡ Why This Change**

When viewing the version history of a file that had been deleted and recreated at the same path, the history panel showed commits belonging to the old deleted file — including the deletion commit itself — which caused a 404 error when clicking those entries.

**💡 Decisions Behind the Code**

- **Fix at the list layer, not the detail layer**: The first implementation tried to make the detail endpoint gracefully handle deletion commits by falling back to the parent commit's content. This was abandoned after recognizing that the real problem was the list endpoint surfacing commits that belong to a different, deleted file. Fixing the list means the deletion commit is never presented to the user and can never be clicked, which is the correct product behavior — a file recreated at the same path is a new file with its own independent history.
- **Boundary detection without rename tracking**: The deletion-boundary probe deliberately omits rename-following, while the main history walk uses it. This ensures the probe finds deletions of the exact current path rather than deletions of a renamed predecessor, correctly identifying where the current file's incarnation begins.

**✅ What Was Implemented**

- Added `findBackingDeletionBoundary` in `GitBackingMirror.ts` and `findMirrorDeletionBoundary` in `JolliVaultGitMirror.ts`. Each function runs a targeted git probe to find the most recent commit that deleted the given file path, then `listBackingCommits` / `listMirrorCommits` constrains the history walk to commits strictly newer than that deletion boundary, excluding the deleted file's entire prior history.
- An earlier approach that attempted to recover the deleted file's content from the parent commit when the detail endpoint returned 404 was implemented and then fully reverted. The correct fix was recognized as a list-layer problem — the deletion commit should never appear in the history rail at all — so the parent-commit fallback was removed and the boundary-scoping approach was applied instead.
- Unit tests in `GitBackingMirror.test.ts` and `JolliVaultGitMirror.test.ts` were updated to account for the new deletion-probe git call that now precedes the main log call; existing argument assertions were retargeted to the last call, and new incarnation-scoping test cases were added.

**📁 FILES**
- `backend/src/util/GitBackingMirror.ts`
- `backend/src/util/JolliVaultGitMirror.ts`

### 04 · History diff no longer shows whole file added after a file rename or move `bugfix`

**⚡ Why This Change**

When a file was renamed or moved in a git-backed space, viewing that commit's history diff showed the entire file as newly added rather than showing what actually changed. The commit list correctly tracked the file across renames, but the diff viewer was reading the wrong location in the older snapshot.

**💡 Decisions Behind the Code**

- **No pathspec on the diff command**: The rename-detection diff is run across the entire commit without filtering to the specific file path. Supplying a pathspec would cause git to silently drop the old path when it doesn't match the new name, reporting the file as a brand-new addition — exactly the bug being fixed. The trade-off is a slightly broader diff output to parse, but correctness requires it.
- **Shared parser, per-implementation resolver**: The NUL-separated output parsing lives in the shared utility layer, while each mirror type (vault vs. git-backing) owns its own resolver that calls the appropriate git command for its directory layout. This avoids coupling the two mirror implementations to each other while keeping the parsing logic in one place.

**✅ What Was Implemented**

- Added `renamedFromPath()` to `backend/src/util/GitMirrorFileReader.ts` — a shared parser for rename-aware diff output (NUL-separated, no pathspec) that extracts the old path of a renamed file given its new path.
- Added `resolveMirrorPreviousPath()` to `JolliVaultGitMirror.ts` and `resolveBackingPreviousPath()` to `GitBackingMirror.ts`, each running the rename-aware diff between the two commits and returning the file's old path (or the current path when no rename occurred). Added `readPreviousFile()` to the `GitSpaceHistoryReader` interface in `DocHistoryRouter.ts`, implemented by both vault and git-backing readers, which resolves the predecessor path before reading the blob.
- Updated `readPreviousGitDocSnapshot()` in `DocHistoryRouter.ts` to call `readPreviousFile()` instead of `readFileAtCommit()` for predecessor lookups. Added a rename-scenario test to `DocHistoryRouter.test.ts` asserting the predecessor is read under its old path with the correct content.

**📁 FILES**
- `backend/src/util/GitMirrorFileReader.ts`
- `backend/src/util/JolliVaultGitMirror.ts`
- `backend/src/util/GitBackingMirror.ts`
- `backend/src/router/DocHistoryRouter.ts`

### 05 · History timestamps now reflect actual edit time rather than publish time `bugfix`

**⚡ Why This Change**

After a publish operation rebased the work branch, all commits in a batch showed the same timestamp in the version history panel — the moment of the rebase — rather than the individual times when each edit was actually made.

**💡 Decisions Behind the Code**

The publish pipeline rebases the work branch onto the updated default branch, which rewrites every replayed commit's committer date to the single instant the rebase ran. Author date is preserved through a rebase unchanged, so it reliably reflects when the user actually made each edit. Using committer date was technically correct for non-rebased histories but produced misleading collapsed timestamps in the common publish flow.

**✅ What Was Implemented**

Changed the git log format string in both `GitBackingMirror.ts` and `JolliVaultGitMirror.ts` from `%cI` (committer date) to `%aI` (author date), affecting both the list format constant and the single-commit metadata read used by the diff detail view. Comments were added explaining why author date is the correct choice given the rebase-on-publish workflow. Corresponding test descriptions and comments in both mirror test files were updated to reflect that the field now represents author date.

**📁 FILES**
- `backend/src/util/GitBackingMirror.ts`
- `backend/src/util/JolliVaultGitMirror.ts`

### 06 · Git errors during history diff no longer silently appear as full-file additions `bugfix`

**⚡ Why This Change**

When loading the previous version of a file to generate a diff, any error — including timeouts, mirror corruption, or permission failures — was silently treated as "the file didn't exist yet," causing the diff to show the entire file as newly added and hiding the real problem from users and operators.

**💡 Decisions Behind the Code**

Classifying by stderr content rather than exit code was chosen because git does not use distinct exit codes to distinguish "path not found" from "timeout" or "corrupt object." The only reliable signal is the specific fatal message on stderr. Matching against the two known message patterns git produces for missing paths is more precise than any exit-code heuristic and avoids swallowing real failures that happen to share the same exit code.

**✅ What Was Implemented**

- Added `isGitPathMissingError()` to `GitMirrorFileReader.ts`. It inspects the stderr of a failed git command for the specific messages git emits when a path genuinely does not exist at a given commit, returning false for all other failure shapes.
- Updated `readPreviousGitDocSnapshot()` in `DocHistoryRouter.ts` to use this classifier. Genuine missing-file errors still return `undefined` (treated as a new file addition). All other errors are logged with the commit SHA and path, then rethrown so the route returns a server error response rather than a misleading diff.

**📁 FILES**
- `backend/src/util/GitMirrorFileReader.ts`
- `backend/src/router/DocHistoryRouter.ts`

### 07 · Current version badge now appears correctly in git-backed space history lists `bugfix`

**⚡ Why This Change**

In spaces backed by a git repository or personal vault, the version history list never showed the "Current" badge on any entry, leaving users unable to identify which entry represented the current state of the document.

**💡 Decisions Behind the Code**

A server-side flag was chosen over a frontend heuristic (such as "first item in the list is always current") to keep the component stateless and correct across future changes to sort order or filtering. This also avoids the component needing to reason about its own position in the list, which would couple rendering logic to pagination state.

**✅ What Was Implemented**

- `DocHistoryRouter.ts` now sets `isCurrent: true` on the first item of page 1 in the git-space list response. Items on later pages are never flagged.
- `VersionHistoryTypes.ts` adds `isCurrent?: boolean` to `DocHistorySummary`, and `VersionHistoryItem.tsx` derives `isLatestVersion` for git items from `item.isCurrent === true` rather than hardcoding `false`. The existing ribbon styling, non-clickable behavior, and short-SHA circle label all apply automatically once the flag is set. The badge test-id was also changed to key off the commit SHA rather than the version integer, preventing collisions when multiple git items share version 0.

**📁 FILES**
- `backend/src/router/DocHistoryRouter.ts`
- `frontend/src/components/version-history/VersionHistoryTypes.ts`
- `frontend/src/components/version-history/VersionHistoryItem.tsx`

### 08 · Dev server stop script fixed to reliably kill all child processes `devops`

**⚡ Why This Change**

Running the stop command for the local development server repeatedly failed to free the port, leaving orphaned background processes that blocked subsequent restarts and caused the new server to silently bind to a different port.

**💡 Decisions Behind the Code**

- **Process group kill over port-based kill**: Killing by port would work for the immediate problem but is fragile — it requires knowing the port at stop time and fails if the port changes. Killing the entire process group is self-contained: the group ID is recorded at start time alongside the PID file, and the kill covers every process in the tree regardless of which one holds the port.
- **`setsid` to establish a stable group**: Without `setsid`, the process group ID is inherited from the terminal session and shared with unrelated processes, making a group kill unsafe. Wrapping the launch in `setsid` creates an isolated group that contains only the dev server tree, so the group kill is precise even after the npm parent exits.

**✅ What Was Implemented**

Both `backend/start-dev.sh` and `frontend/start-dev.sh` were rewritten to launch the server inside a new process session using `setsid`, recording the session leader's PID as the process group ID. The stop logic now sends signals to the entire process group (using the negative-PID convention), so all child and grandchild processes — including the deeply nested build tool process that actually holds the port — are terminated together. The previous implementation recorded the PID of the short-lived npm parent process, which exited quickly after spawning children; by the time stop ran, that PID was already gone, so the liveness check reported "not running" and exited without killing anything.

**📁 FILES**
- `backend/start-dev.sh`
- `frontend/start-dev.sh`

### 09 · Version history diffs now show what each version changed, not the gap to latest `feature`

**⚡ Why This Change**

When users opened the version history panel and clicked on a past version, the diff showed the difference between that version and the current document. Users expected to see only what that specific version introduced, the way a single commit diff works.

**💡 Decisions Behind the Code**

- **Backend supplies the previous snapshot rather than the frontend fetching it separately**: Fetching the predecessor in the same detail request keeps the diff computation self-contained and avoids a second round-trip from the browser. The frontend already had all the wiring to display a diff once both sides were available, so the change was additive with no restructuring needed.
- **Oldest version shows the whole document as added**: When there is no predecessor, showing the full content as a green addition is the most honest representation of what that version introduced. The alternative of showing an empty diff would be misleading and less useful.

**✅ What Was Implemented**

- Extended the backend history detail endpoint to fetch and return the previous version's snapshot alongside the requested one. For database-backed articles this queries the next-lower version row; for git-backed spaces it reads the file content at the parent commit. The previous snapshot is attached to the response as an optional field and omitted for the oldest version.
- Updated the frontend diff helpers in `HistoryPanel.tsx` to compare the previous snapshot against the current one rather than comparing against the live document. When no previous snapshot exists (the oldest version), the entire document renders as newly added. Removed the now-unused reference to the live document content in the diff path.
- Added `previousSnapshot` to `DocHistoryDetailResponse` and `VersionHistoryTypes.ts` so the shape flows end-to-end from `DocHistoryRouter.ts` through `DocHistoryDao.ts` to the frontend component.

**📁 FILES**
- `backend/src/dao/DocHistoryDao.ts`
- `backend/src/router/DocHistoryRouter.ts`
- `frontend/src/ui/rail/HistoryPanel.tsx`
- `frontend/src/components/version-history/VersionHistoryTypes.ts`

### 10 · Restoring a version now visibly updates the editor without requiring a page reload `bugfix`

**⚡ Why This Change**

Clicking "Restore" in the version history panel showed a success toast but the editor continued displaying the old content. The restored content could then be silently overwritten by the editor's autosave before the user noticed anything was wrong.

**💡 Decisions Behind the Code**

- **Reuse the existing changeset-apply reload path rather than building a new one**: The editor already had a proven pattern for reloading content in place after an external write. Extracting it into a shared helper and triggering it via a custom event kept the restore fix consistent with that existing behavior and also closed the autosave race, since resetting the store disables autosave until the editor re-activates.
- **Event-based coordination rather than a direct callback**: The history panel and the editor pane are siblings with no shared parent that could pass a callback down. A document-scoped custom event lets the panel signal the editor without introducing a new context or prop-drilling chain, matching the style already used for history-changed and doc-renamed notifications.

**✅ What Was Implemented**

- Added a new browser event `DOC_VERSION_RESTORED_EVENT` in `DocHistoryEvents.ts` with a dispatch helper and a per-document guard, mirroring the existing pattern used for history-changed notifications.
- Modified `ArticleEditorPane.tsx` to listen for this event and call an extracted `reloadDocInPlace` helper that resets the editor store, re-hydrates content from the freshly saved document, and bumps the editor remount key. This is the same in-place reload path already used when a changeset is applied.
- Updated `HistoryPanel.tsx` to dispatch the new event after a successful restore save, replacing the previously dead `VersionHistoryContext` hook that was never wired to a live provider.

**📁 FILES**
- `frontend/src/util/DocHistoryEvents.ts`
- `frontend/src/ui/ArticleEditorPane.tsx`
- `frontend/src/ui/rail/HistoryPanel.tsx`

### 11 · Current version badge now appears correctly in git-backed space history `bugfix`

**⚡ Why This Change**

The version history list for git-backed spaces never highlighted which entry was the current version. The badge that marks the active version was suppressed for all git history items because they carry commit hashes rather than integer version numbers.

**💡 Decisions Behind the Code**

The current version entry is kept non-clickable, consistent with how database-backed history works. Even though the new diff semantics would make the HEAD commit's diff meaningful, preserving the existing non-clickable behavior for the current entry avoids introducing an inconsistency between the two storage modes and matches what users already expect from the database-backed panel.

**✅ What Was Implemented**

- Updated the git-space history list endpoint in `DocHistoryRouter.ts` to mark the first item on page one as current (`isCurrent: true`), since the list is returned newest-first and the HEAD commit is the current version.
- Added `isCurrent` to `DocHistorySummary` in `VersionHistoryTypes.ts` and updated `VersionHistoryItem.tsx` to derive `isLatestVersion` from this flag for git items rather than from a version-number comparison.

**📁 FILES**
- `backend/src/router/DocHistoryRouter.ts`
- `frontend/src/components/version-history/VersionHistoryItem.tsx`
- `frontend/src/components/version-history/VersionHistoryTypes.ts`

### 12 · Git-backed space history now shows full commit log instead of a single entry `bugfix`

**⚡ Why This Change**

Version history for git-backed spaces showed only one version. The root cause was that the initial repository clone used a shallow clone limited to the most recent commit, so the underlying log command had no history to walk.

**💡 Decisions Behind the Code**

- **Migrate existing shallow mirrors lazily on next refresh rather than eagerly**: Triggering an unshallow fetch for every existing mirror at startup or on first history view would add latency and complexity. The next scheduled update or manual refresh is a natural, low-risk trigger point, and the shallow probe is a cheap local operation that adds negligible overhead to the refresh path.
- **Full-history clone going forward rather than a deeper depth limit**: The version history feature requires walking the complete log. A larger depth value would only defer the problem. Full history is the correct default now that the mirror serves more than snapshot reads.

**✅ What Was Implemented**

- Removed the `--depth=1` flag from the fresh-clone path in `GitBackingCloneService.ts` so new mirrors are cloned with full history. Updated the comment explaining the rationale.
- Added an `isShallowRepo` probe in `GitBackingMirror.ts` using `git rev-parse --is-shallow-repository`, and wired it into the existing mirror refresh path so that legacy shallow mirrors automatically receive a `--unshallow` fetch on their next update, backfilling the complete history in one pass.
- Added `unshallow` as an option to `buildFetchArgs` in `GitHubGatewayCommands.ts` with a note that callers must gate on a shallow check before using it.

**📋 Future Enhancements**

A space that has never been updated since binding will still show only one version in the history panel until its first refresh job runs. There is no lazy unshallow triggered by opening the history view itself.

**📁 FILES**
- `backend/src/services/GitBackingCloneService.ts`
- `backend/src/util/GitBackingMirror.ts`
- `backend/src/services/github-gateway/GitHubGatewayCommands.ts`

### 13 · Deleting a git-connected space now succeeds with a warning instead of being blocked `bugfix`

**⚡ Why This Change**

Attempting to delete a space that was connected to a GitHub repository returned an error and refused to proceed. There was no way to disconnect the repository first because no unbind option existed in the product.

**💡 Decisions Behind the Code**

- **Allow deletion with deferred remote cleanup rather than requiring a disconnect step first**: No disconnect flow existed, so the existing block made spaces permanently undeletable in practice. Keeping the backing row after soft-deletion preserves all the pointers needed for a future automated cleanup job, and the frontend warning gives users enough information to clean up GitHub manually in the meantime.
- **Filter deleted spaces out of the repo-binding lookup**: Without this filter, the orphaned backing row from a deleted space would permanently mark its repository as taken, preventing any other space from ever binding it. The filter is the minimal change needed to restore the "one active space per repo" invariant after deletion.

**✅ What Was Implemented**

- Removed the hard rejection from the space deletion endpoint in `SpaceRouter.ts` and replaced it with a log entry noting that remote cleanup is deferred. The backing row is intentionally preserved after deletion so a future cleanup pass can still resolve the installation token needed to close the pull request and remove the work branch.
- Added a `deleted_at IS NULL` filter to `listBackingsByRepo` and `listBackingsByRepoBranch` in `SpaceContentBackingDao.ts` so that a deleted space's surviving backing row does not block another space from binding the same repository.
- Updated `DeleteSpaceDialog.tsx` to show a warning on the confirmation screen when the space is git-connected, telling users the open pull request and work branch on GitHub will not be removed automatically.

**📁 FILES**
- `backend/src/router/SpaceRouter.ts`
- `backend/src/dao/SpaceContentBackingDao.ts`
- `frontend/src/ui/spaces/settings/DeleteSpaceDialog.tsx`
- `frontend/src/ui/spaces/settings/SpaceSettings.content.ts`

### 14 · Repository picker shows which repos are already in use by another space `feature`

**⚡ Why This Change**

When configuring a git-backed space, users could select any repository from the picker and only discover it was already taken after the save attempt failed with an error. There was no visual indication of which repositories were unavailable before trying.

**💡 Decisions Behind the Code**

- **Single bulk query for all bindings rather than per-repo lookups**: Fetching all active bindings in one query and building a map avoids an N+1 database round-trip for every repository in the picker list. The map lookup is then O(1) per repository entry when building the response.
- **Exclude the requesting space's own repository from the disabled state**: Re-selecting the currently bound repository is the legitimate rebase path. Disabling it would prevent users from switching branches on the same repository, which is a supported operation. The server-side uniqueness check already allows this case.

**✅ What Was Implemented**

- Added `listActiveGitRepoBindings` to `SpaceContentBackingDao.ts` and its interface, fetching all active repo-to-space mappings in a single query with the same live-space and active-row filters used by the existing per-repo lookup.
- Updated the available-repos endpoint in `SpaceRouter.ts` to call this new method once and stamp each repository entry with a `boundToSpace` field when it is already taken by another live space. The requesting space's own repository is excluded from stamping so the rebase path remains selectable.
- Updated `SpaceStorageSettings.tsx` to render stamped entries as disabled with an "In use by [space name]" label, and added `boundToSpace` to the `GitBackingAvailableRepo` type in `common/src/types/Space.ts`.

**📁 FILES**
- `backend/src/dao/SpaceContentBackingDao.ts`
- `backend/src/router/SpaceRouter.ts`
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx`
- `common/src/types/Space.ts`

### 15 · History panel rename tracking: show correct diff across file renames `bugfix`

**⚡ Why This Change**

When a file had been renamed, clicking older versions in the Version History panel either showed a 404 error or displayed the wrong diff. The panel could not find the file's content at commits that predated the rename.

**💡 Decisions Behind the Code**

- **Single walk, no extra git calls**: the rename chain is resolved by replaying the `--follow --name-status` log that git already produces, rather than issuing a separate `git diff-tree` or `git show` per commit. This keeps the per-click latency flat and avoids a second round-trip to the mirror for every history detail request.
- **`atParent` flag on the same resolver**: rather than a separate function for the parent-side name, an option on the same resolver applies the target commit's own rename entry before returning. This keeps the two cases (commit-side and parent-side) in one place and makes the pagination cursor logic explicit at the call site.

**✅ What Was Implemented**

- Added `resolveBackingPathAtCommit` to `GitBackingMirror.ts` and `resolveMirrorPathAtCommit` to `JolliVaultGitMirror.ts`: both walk the `--follow` rename chain from the current tip down to the target commit, returning the name the file had at that point in history. An `atParent` option additionally applies the target commit's own rename, yielding the name on the parent side — needed when a pagination cursor starts at `<sha>^` across a rename boundary.
- Updated the git-backing and vault history readers in `DocHistoryRouter.ts` to call these resolvers before every `readFileAtCommit` and `readPreviousFile` call, so the correct historical path is used for both the clicked version and its predecessor diff.
- Added corresponding tests in `GitBackingMirror.test.ts` and `JolliVaultGitMirror.test.ts` covering the rename-commit boundary, pre-rename commits, the `atParent` flag, and the fallback when a SHA is not on the chain.

**📁 FILES**
- `backend/src/util/GitBackingMirror.ts`
- `backend/src/util/JolliVaultGitMirror.ts`
- `backend/src/router/DocHistoryRouter.ts`

### 16 · History panel copy-boundary scoping: stop listing unrelated commits `bugfix`

**⚡ Why This Change**

The Version History panel sometimes listed commits where the file did not exist at all. Clicking those entries produced a "file not found" error. This happened when git's similarity detection mistakenly chained a file's history into a completely unrelated file.

**💡 Decisions Behind the Code**

- **Copy boundary, not rename boundary**: only copy (`C`) events are treated as the start of a new incarnation; rename (`R`) events are not. A renamed file legitimately carries its full history across the rename, while a copy event means the file was created from another source — commits behind that point belong to the source file, not this one.
- **Parallel probes**: the deletion and copy boundary probes are independent git queries, so they run concurrently. This avoids adding latency to every history list request even though most files will have neither boundary.

**✅ What Was Implemented**

- Added `findBackingCopyBoundary` in `GitBackingMirror.ts` and `findMirrorCopyBoundary` in `JolliVaultGitMirror.ts`: each runs `git log --follow --diff-filter=C -n1` to find the most recent commit where the file's `--follow` chain records a copy event — the point where this file's incarnation began.
- Updated `listBackingCommits` and `listMirrorCommits` to run the deletion probe and the new copy probe in parallel, then pass both as `^<rev>` exclusions to the main `git log`. The copy commit itself is kept in history (`^<copy>^` excludes only its ancestors); plain renames are not treated as boundaries.
- Updated tests in both mirror test files to reflect the new two-probe call sequence and assert the correct exclusion arguments.

**📁 FILES**
- `backend/src/util/GitBackingMirror.ts`
- `backend/src/util/JolliVaultGitMirror.ts`

### 17 · Git-backing history now routed by document ID instead of path `refactor`

**⚡ Why This Change**

The Version History panel for git-backed spaces sent the file path from the browser to the backend to look up history. This caused a double-prefix bug when a space had a root path configured, and made the panel dependent on the editor finishing its load before history could be fetched.

**💡 Decisions Behind the Code**

- **Document ID as the sole key for git-backing**: git-backing documents are materialized database rows, so the server already has the authoritative repository path. Sending the path from the browser was redundant and error-prone — the root-path double-prefix bug was a direct consequence. Vault documents have no database rows, so they retain the `(jrn, path)` form.
- **Explicit rejection of the old path-based form for git-backing**: a `(jrn, path)` list request against a git-backing space now returns a 400 error rather than attempting to guess a mirror layout. This makes the client contract unambiguous and surfaces mismatches immediately.
- **Separate detail handlers instead of a unified one**: splitting vault and git-backing detail into distinct handlers removes the prefix-vs-space-type consistency check that the unified handler needed, and makes each handler's input contract self-contained and easier to test.

**✅ What Was Implemented**

- Added `resolveGitBackingHistoryTarget` in `DocHistoryRouter.ts`: looks up the document's database row by its ID, verifies the caller has access to the space, and reads the canonical repository path from the row's stored metadata — the client no longer sends a path.
- Replaced the shared `handleGitSpaceDetail` handler with two separate handlers: `handleGitBackingDetailByDocId` (accepts `git-backing-<sha>?docId=`) and the simplified vault handler (retains `vault-<sha>?jrn=&path=`). Added `dispatchGitBackingHistoryListByDocId` to intercept list requests for git-backed documents before they fall through to the database history branch.
- Updated `HistoryPanel.tsx` so git-backing spaces query history by document ID (matching the DB-backed path), while vault spaces continue using the editor store's live document for the `(jrn, path)` pair. The stale-editor guard that previously blocked git-backing list requests was removed.

**📁 FILES**
- `backend/src/router/DocHistoryRouter.ts`
- `frontend/src/ui/rail/HistoryPanel.tsx`

### 18 · History panel no longer freezes on previous document after switching `bugfix`

**⚡ Why This Change**

When a user switched from one document to another while the Version History panel was open, the panel continued showing the old document's history. The panel would not update until the page was refreshed.

**💡 Decisions Behind the Code**

- **Generation counter over cancellation**: rather than cancelling the in-flight request when the document switches, the component lets it complete but discards its result if a newer generation has started. This avoids the complexity of abort signal propagation through the fetch layer while still preventing stale results from overwriting the current list.

**✅ What Was Implemented**

- Updated `InfiniteScroll.tsx` to introduce a generation counter: each initial load increments the counter and owns it; responses from superseded loads are discarded when they resolve. The loading guard that previously blocked all concurrent loads now only queues pagination requests, allowing a new initial load to fire immediately when the data source changes.
- Updated `HistoryPanel.tsx` to remove the stale-editor guard for git-backing spaces (now that history is keyed by document ID, the panel follows `selectedDocId` directly without waiting for the editor to hydrate).

**📁 FILES**
- `frontend/src/components/ui/InfiniteScroll.tsx`
- `frontend/src/ui/rail/HistoryPanel.tsx`

### 19 · Test coverage added for new git mirror file-reading and path-resolution utilities `test`

**⚡ Why This Change**

After rebasing onto the latest main branch, coverage reporting showed that several newly introduced utility functions had no direct tests, and the coverage threshold for the branch would not be met without adding targeted tests for these helpers.

**💡 Decisions Behind the Code**

Targeted unit tests for pure helpers were added rather than relying on router-level integration coverage. The router tests mock out the lower-level git utilities, so the helpers' own logic — input validation, output parsing, error classification — was never exercised. Adding direct unit tests for each helper gives precise coverage of edge cases (missing-path vs. other errors, rename token alignment, CJK path handling) that the integration tests cannot reach.

**✅ What Was Implemented**

- Created a new test file for the git mirror file reader utility, covering the path-missing error classifier, the rename-path parser (including token-alignment edge cases with mixed entry types), and the file-read function's input validation guards for unsafe refs and paths.
- Added test blocks to the existing vault mirror and git-backing mirror test files covering the predecessor-path resolution functions and the commit metadata reader, including validation that invalid inputs are rejected before any git process is spawned.
- Fixed a rebase regression in the history router tests where three vault detail tests were calling the router factory without a required argument introduced by the main branch merge, causing those tests to fail.

**📋 Future Enhancements**

The full backend test suite has one known false failure in the vault write tests caused by the sandbox environment enforcing a bare-repository safety setting. This is a pre-existing environment issue unrelated to this work and is documented separately.

**📁 FILES**
- `backend/src/util/GitMirrorFileReader.test.ts`
- `backend/src/util/JolliVaultGitMirror.test.ts`
- `backend/src/util/GitBackingMirror.test.ts`
- `backend/src/router/DocHistoryRouter.test.ts`

### 20 · Remove dead GitHub rate-limit environment variables and demote internal tuning constants `tech-debt`

**⚡ Why This Change**

The GitHub gateway configuration had accumulated over 30 environment variables, including two that were completely unused anywhere in the codebase and roughly ten that the documentation itself described as internal tuning values with no real per-deployment use case.

**💡 Decisions Behind the Code**

- **Demote to constants rather than delete**: The six tuning values are still needed by the code — they just don't need to be adjustable per deployment. Keeping them as named constants with comments preserves the intent and makes future promotion back to environment config straightforward, while eliminating the schema surface, documentation burden, and test maintenance cost of treating them as operator-facing configuration.
- **Three per-install and quota variables deliberately retained**: `GH_API_RATE_PER_HOUR`, `GH_GIT_CONCURRENCY_PER_INSTALL`, and `GH_API_CONCURRENCY_PER_INSTALL` were kept as environment variables. The rate-per-hour value is injected as `2` in an integration test to exercise the cold-start fallback path, making it a useful test seam. The per-install concurrency values are genuine per-environment capacity dials relevant during gradual rollout.

**✅ What Was Implemented**

- Deleted two zero-reference config entries (`GH_GATEWAY_ACTIVE_ENTRY_STALE_TIMEOUT_MS` and `GH_GATEWAY_UNBLOCKABLE_AFTER_MS`) from `Config.ts` and marked them as removed in the rate-limit documentation.
- Demoted six internal tuning constants (`GH_GIT_RATE_PER_MIN`, `GH_API_POINTS_WRITE_COST`, `GH_BREAKER_BASE_OPEN_MS`, `GH_BREAKER_MAX_OPEN_MS`, `GH_ETAG_CACHE_TTL_MS`, `GH_ALERT_THROTTLE_MS`) from environment-configurable schema entries to named module-level constants in `GitHubGatewayFactory.ts`, following the existing pattern of similar constants already present in that file. The corresponding entries were removed from `Config.ts` and from the fake config objects in both gateway test files.

**📁 FILES**
- `backend/src/config/Config.ts`
- `backend/src/services/github-gateway/GitHubGatewayFactory.ts`

### 21 · Remove dead code left over from deleted version history dialog `tech-debt`

**⚡ Why This Change**

After the popover version history dialog was removed, several files it depended on — a context provider, its translations file, and a mock entry in the test translation registry — were left behind with no remaining callers outside their own tests.

**💡 Decisions Behind the Code**

All three artifacts were confirmed to have no callers outside their own test files before deletion, making removal safe with no behavioral impact.

**✅ What Was Implemented**

Deleted `frontend/src/contexts/VersionHistoryContext.tsx` and its test file, deleted `frontend/src/ui/components/VersionHistoryDialog.content.ts`, and removed the corresponding mock block from the test translation registry.

**📁 FILES**
- `frontend/src/contexts/VersionHistoryContext.tsx`
- `frontend/src/ui/components/VersionHistoryDialog.content.ts`

### 22 · Remove retired dead-code writer that was never called in production `tech-debt`

**⚡ Why This Change**

A code review surfaced that an older document-writing module had been superseded by a newer approach but was never deleted from the repository. It had no callers in production code, yet its test file and mock references in other tests were still being maintained, creating confusion about which path was actually active.

**💡 Decisions Behind the Code**

- **Keeping the surviving assertion rather than deleting the whole test block**: The `.not.toHaveBeenCalled()` guards existed specifically to prove the new path no longer routes through the old writer. Once the writer is gone, those guards are meaningless, but the surrounding `upsertBacking` assertion still validates the correct post-clone behavior. Removing only the dead-writer guards while keeping the live assertion preserves the regression coverage that matters without leaving phantom mocks for a deleted module.
- **Deleting rather than commenting out or deprecating**: The module had been superseded for long enough that no callers remained anywhere in production or test code. Leaving dead code in place creates ongoing maintenance cost — future readers must determine whether it is safe to call, and test infrastructure must keep mocking it. A clean deletion removes that ambiguity permanently.

**✅ What Was Implemented**

- Deleted `backend/src/services/GitBackingDocWriter.ts` and its companion test file `GitBackingDocWriter.test.ts` via `git rm`. The module exported `writeGitBackingDocs` and `applyGitBackingDocsDiff`, both confirmed to have zero production imports across the entire codebase.
- Cleaned up `backend/src/jobs/SpaceGitBackingUpdateJobs.test.ts`: removed the `vi.mock` block for the deleted module, the two `mockResolvedValue` setups, the two `.not.toHaveBeenCalled()` assertions, and the now-unnecessary import. Updated the inline comment to reflect the current model ("git is the source of truth, the docs table is never populated") without referencing the deleted writer.

**📁 FILES**
- `backend/src/services/GitBackingDocWriter.ts`
- `backend/src/jobs/SpaceGitBackingUpdateJobs.test.ts`

### 23 · Lint errors and missing mock method fixed after initial commit `bugfix`

**⚡ Why This Change**

After the main feature commit landed, running the linter and type checker revealed formatting violations, import ordering issues, and a missing method on a hand-rolled test mock that caused a type error.

**💡 Decisions Behind the Code**

- **Flush pattern over biome-ignore for act blocks**: For the two `act` blocks in `ArticleEditorPane.test.tsx`, adding a real async flush (`setTimeout(0)`) was chosen over suppressing the lint rule. This is both more correct — it ensures the async restore handler actually settles before assertions run — and consistent with how other async-dispatch tests in the codebase are written.
- **biome-ignore for the async mock**: The async mock in `DocHistoryRouter.test.ts` must return a `Promise` to satisfy the typed signature of the function it mocks, even though the mock body itself has no `await`. Suppressing the rule with a comment was the right call here rather than restructuring the mock, since the async shape is a contract requirement, not a logic choice.

**✅ What Was Implemented**

- Ran Biome's auto-fix across 6 changed files (`GitHubGatewayFactory.ts`, `HistoryPanel.tsx`, `ArticleEditorPane.tsx`, and three test files), correcting formatting and import ordering violations automatically.
- Fixed two `useAwait` lint warnings in `ArticleEditorPane.test.tsx` by adding a `setTimeout(0)` flush inside each `act` block, matching the existing convention used elsewhere in the test suite for flushing async event handlers.
- Added `getPreviousDocHistory: vi.fn()` to the `createMockDocHistoryDao` factory in `AgentHubToolTestUtils.ts`, which was missing the new interface method introduced in this ticket and causing a TypeScript conversion error at the cast site.

**📁 FILES**
- `backend/src/adapters/tools/AgentHubToolTestUtils.ts`
- `frontend/src/ui/ArticleEditorPane.tsx`
- `frontend/src/ui/rail/HistoryPanel.tsx`

### 24 · Source polling schedule now works for git-backed spaces `bugfix`

**⚡ Why This Change**

Attempting to configure a scheduled polling interval for a git-backed space returned an error. The restriction treated storage type and content-source polling as the same concern, but they are independent: a space can be backed by git for storage while still having separate sources that need to be checked for updates on a schedule.

**💡 Decisions Behind the Code**

The restriction was added when git-backed spaces were read-only and could not receive generated content from sources. Now that git-backed spaces support writes, the original justification no longer applies. The webhook-triggered update path had already been treating storage type and source polling as orthogonal, so aligning the scheduled path with it restores consistency rather than introducing new behavior.

**✅ What Was Implemented**

- Removed the early rejection in `SpaceRouter.ts` that blocked saving a polling schedule for git-backed spaces.
- Changed the space prefetch in `SpacePollJobs.ts` from the default query (which filtered to database-backed spaces only) to an explicit all-spaces query, aligning it with the webhook-triggered update path that already included git-backed spaces. Renamed the "non-db-backed" skip log entry to "space-missing" to reflect the only remaining skip reason.

**📁 FILES**
- `backend/src/router/SpaceRouter.ts`
- `backend/src/jobs/SpacePollJobs.ts`

---

*Generated by Jolli Memory · June 11, 2026 at 9:06 AM*