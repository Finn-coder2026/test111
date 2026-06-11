---
commitHash: 48a2a9b6c7fe9b6dc8b22b6c326c00777087bd70
branch: bug-clicking-a-renamed-file-in-the-changes-panel
author: foster.han
date: 2026-06-01T15:26:50+08:00
type: commit
commitType: rebase
---
# vscode: fix diff failure when opening a renamed file from the Changes panel

- **Commit:** `48a2a9b6c7fe9b6dc8b22b6c326c00777087bd70`
- **Branch:** `bug-clicking-a-renamed-file-in-the-changes-panel`
- **Author:** foster.han
- **Date:** June 2, 2026 at 10:43 AM
- **Duration:** 1 day
- **Changes:** 4 files changed, +134 insertions, −6 deletions
- **Conversations:** 60 turns

---

## Quick recap

This commit fixed a crash that occurred when a developer clicked a renamed file in the Changes panel of the Jolli Memory sidebar. The panel was requesting the file's content from the repository's history using the new filename, but the history only knows the file under its old name — so the read failed with a "nonexistent file" error. The fix teaches the handler to use the pre-rename filename when fetching the historical version, then diff it against the current working-tree file, matching behavior already present in the Commits panel. A second unrelated improvement was also included: a noisy warning that appeared in the terminal during memory bank sync was demoted to a quieter log level, since the paths it reported are intentionally excluded engine-internal files, not genuine errors.

---

## E2E Test (2)

### 1. Renamed file opens diff correctly from the Changes panel

**Preconditions:** Have a Git repository open in VS Code with at least one file that has been renamed (e.g. rename "Old.ts" to "New.ts") so it appears in the Changes panel with a rename indicator.

**Steps:**
1. Open the Changes panel in the Jolli Memory sidebar.
2. Locate the renamed file (it should show both the old and new name, or a rename indicator).
3. Click on the renamed file entry.
4. Check what opens in the editor.
5. Verify the left side of the diff shows the file's original content (from before the rename).
6. Verify the right side shows the current working-tree version of the file.

**Expected Results:**
- A diff view opens without any error message (no "Unable to resolve nonexistent file" or similar alert).
- The diff title reads something like "New.ts (HEAD ↔ Working Tree)".
- The left (HEAD) side displays the file's content under its old name, and the right side shows the current file content.

### 2. Renamed file with missing source info opens safely without crashing

**Preconditions:** Have a Git repository open in VS Code where a renamed file appears in the Changes panel but its original (pre-rename) name cannot be determined (an edge case that can occur with certain Git configurations or partial status records).

**Steps:**
1. Open the Changes panel in the Jolli Memory sidebar.
2. Click on a renamed file entry that has no recorded original path.
3. Check what opens in the editor.

**Expected Results:**
- No error message or crash appears.
- The file opens directly in a normal text editor view (not a diff view), showing the current contents of the renamed file.

---

## Summaries (2)

### 01 · Renamed file in Changes panel crashes diff viewer with nonexistent file error `bugfix`

**⚡ Why This Change**

Clicking a renamed file in the Changes panel threw a read error and never opened a diff. The error message indicated the extension was trying to read the file's new name from the repository's history, where only the old name exists.

**💡 Decisions Behind the Code**

- **Use old path for HEAD side only**: The fix mirrors the already-correct Commits panel handler, which uses the pre-rename path on the left (HEAD) side and the new path on the right (working tree). This is the only correct approach because git stores the file's content under its original name at HEAD — there is no blob at the new name until after the rename is committed.
- **Copies deliberately excluded**: During investigation, it was considered whether files with copy status should receive the same treatment. After checking the actual git command used to populate the Changes panel, it was confirmed that the porcelain status format never emits a copy status — copy detection only exists in git's diff path, not the status path. Adding a copy branch would be dead code, so it was explicitly left out with a comment explaining why.
- **Fallback to plain file open**: When a rename is detected but no source path is recorded, the handler opens the working-tree file directly rather than attempting a diff. This avoids re-triggering the same broken read while still giving the user access to the file, at the cost of not showing a diff for that edge case.

**✅ What Was Implemented**

- In `vscode/src/Extension.ts`, a dedicated branch was added to the working-tree file-open handler for files with rename status. When a rename is detected, the HEAD side of the diff is built from the pre-rename path (stored in `fileStatus.originalPath`) rather than the current path. A fallback opens the working-tree file directly when no source path is recorded, avoiding the broken read entirely.
- Two tests were added to `vscode/src/Extension.test.ts`: one asserting the HEAD side of the diff uses the old path for a rename with a recorded source, and one asserting the fallback behavior when no source path is present.

**📁 FILES**
- `vscode/src/Extension.ts`

### 02 · Sync command prints misleading warning about intentionally skipped internal files `bugfix`

**⚡ Why This Change**

Running the memory bank sync command printed a terminal warning about "unowned paths" being skipped, naming internal engine files that are deliberately never staged. This read as an error to end users even though the behavior was correct and expected.

**💡 Decisions Behind the Code**

- **Info level, not warn**: Warning and error messages always reach the terminal under the CLI's output model, while info messages are suppressed in the default silent mode. Demoting to info keeps the signal available in the debug log for engineers monitoring for genuine classifier drift, while eliminating the false alarm for end users. The symlink canary was deliberately left at warning level because a symlink at a classifier-matching path is a genuine security concern that operators must see.
- **Message text updated alongside level change**: The old message text ("classifier drift or foreign writer") accurately described genuine drift but was misleading when applied to expected engine-internal content. Updating the text to acknowledge both cases prevents future confusion for anyone who does encounter the message in the debug log.

**✅ What Was Implemented**

- In `cli/src/sync/StageVault.ts`, the log call for the unowned-paths canary was demoted from warning level to info level, and the message text was updated to clarify that engine-internal content is an expected occupant of this bucket alongside genuine drift. The module docstring was also updated to explain the severity split between the two canary signals.
- A regression test was added to `cli/src/sync/StageVault.test.ts` asserting that a sync run containing only bootstrap-stash paths still populates the internal report correctly but produces no console warning or error output.

**📁 FILES**
- `cli/src/sync/StageVault.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:29 PM*