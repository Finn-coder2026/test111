---
commitHash: cffadea0033d48f3514395da0f8703934600fc22
branch: JOLLI-1453-push-memory-show-DuplicateNameError
author: foster.han
date: 2026-05-13T07:06:37.000Z
type: commit
commitType: commit
filesChanged: 2
insertions: 705
deletions: 59
---
# Part of JOLLI-1453: Add adopt-or-rename path to new-path push handler

- **Commit:** `cffadea0033d48f3514395da0f8703934600fc22`
- **Branch:** `JOLLI-1453-push-memory-show-DuplicateNameError`
- **Author:** foster.han
- **Date:** May 13, 2026 at 3:07 PM
- **Duration:** 1 day
- **Changes:** 2 files changed, +705 insertions, −59 deletions
- **Conversations:** 74 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2303](https://jolli.ai/very/articles?doc=2303)

---

## Plans & Notes

- [JOLLI-1453: Push Memory shows DuplicateNameError — adopt-or-rename server-side fix](https://jolli.ai/very/articles?doc=2302)

## E2E Test (4)

### 1. Stale doc ID self-heal: plugin reconnects to the correct document automatically

**Preconditions:** Have the VS Code plugin installed and connected to a Jolli Memory space. Have at least one document that was previously pushed from a different server environment (e.g. pushed to jolli.ai, now pushing to jolli.cloud), so the plugin's saved doc ID no longer matches the current server.

**Steps:**
1. Open VS Code and open a file that was previously pushed to a different Jolli Memory environment.
2. Push the file to Jolli Memory using the plugin's push command (the plugin will send the old, stale doc ID).
3. Wait for the push to complete.
4. Open the Jolli Memory web app and navigate to the space where the document should appear.
5. Check whether the document exists with the correct content and title.
6. Push the same file again from VS Code and verify the plugin no longer shows an error.

**Expected Results:**
- The push should succeed without any error message (no 500 error, no silent retry loop).
- The document in the web app should show the updated content from the push.
- On the second push, the plugin should behave normally, confirming it has corrected its saved doc ID.

### 2. Automatic rename when a document title is already taken by someone else

**Preconditions:** Have two different user accounts with access to the same Jolli Memory space. Have a document titled "Project Notes" already created by User A in the space.

**Steps:**
1. Log in as User B and use the VS Code plugin to push a file with the title "Project Notes" to the same space.
2. Wait for the push to complete.
3. Open the Jolli Memory web app and browse the space.
4. Look for documents with titles "Project Notes" and "Project Notes (2)".

**Expected Results:**
- The push should succeed (no error shown to User B).
- A new document titled "Project Notes (2)" should appear in the space, containing User B's content.
- The original "Project Notes" document belonging to User A should remain unchanged.

### 3. Automatic rename walks past multiple taken suffixes to find a free slot

**Preconditions:** Have documents titled "Meeting Summary" and "Meeting Summary (2)" already existing in the target space (created by a different user or from a different source).

**Steps:**
1. Use the VS Code plugin to push a file with the title "Meeting Summary" to the space where both "Meeting Summary" and "Meeting Summary (2)" already exist.
2. Wait for the push to complete.
3. Open the Jolli Memory web app and browse the space.
4. Look for a document titled "Meeting Summary (3)".

**Expected Results:**
- The push should succeed without any error.
- A new document titled "Meeting Summary (3)" should appear in the space with the pushed content.
- The existing "Meeting Summary" and "Meeting Summary (2)" documents should remain untouched.

### 4. Silent adoption: pushing a file that matches an existing document by path updates it in place

**Preconditions:** Have a document already in Jolli Memory that was pushed from the same repository, same branch, and same file path by the same user account. Clear or reset the plugin's local doc ID cache so it no longer has a saved ID for that file (simulating a fresh install or cache wipe).

**Steps:**
1. Open VS Code and open the file whose matching document already exists in Jolli Memory (but the plugin has no saved doc ID for it).
2. Push the file using the plugin's push command.
3. Wait for the push to complete.
4. Open the Jolli Memory web app and navigate to the document.
5. Check the document's content and version history.

**Expected Results:**
- The push should succeed and return a success response (no error, no duplicate document created).
- The existing document in the web app should show the updated content from the push.
- No second copy of the document should appear in the space.
- The document's version history should show a new revision, not a brand-new document.

---

## Summary (1)

### 01 · Server self-heal for push failures caused by stale or missing doc IDs `bugfix`

**⚡ Why This Change**

The VS Code plugin's local file-to-doc-ID cache is not partitioned by server environment, so IDs obtained from one deployment were being sent to another. This caused push requests to fail with a generic 500 error whenever the server found a doc with the same title already existed — trapping users in a silent retry loop with no actionable feedback.

**💡 Decisions Behind the Code**

- **Adopt over strict 4xx-only**: A 409/410 response would give the plugin a clear error signal but would not fix the push — the plugin cannot be modified in the short term, so the server must self-heal to unblock users immediately.
- **Generic path lookup, not JM-filtered**: Filtering the lookup to JM-source docs would make web-UI or agent-created docs invisible to the rename loop, causing an infinite retry cycle. Using the generic lookup ensures all colliders block the loop and advance the suffix counter.
- **Strict repoUrl equality on adoption, not legacy-permissive**: The docId path accepts an undefined repoUrl on the stored doc as a legacy match (the ID was server-issued and trusted). Path-based adoption is weaker evidence of identity, so undefined is rejected to prevent silent cross-binding upgrades.
- **Sequential suffixes, not random**: Random suffixes in the rename loop would produce non-contiguous numbering (e.g. "X (47)") that confuses users in the doc tree. The actual concurrency risk is low — this is a client state-divergence problem, not a hot-path race — so sequential is cleaner with no meaningful safety trade-off.
- **No re-run of adoption lookup after clean-create collision**: If a clean create hits a duplicate-name error (rare race), the handler goes directly to the rename loop rather than re-running the full adoption check. This accepts the edge case where two devices push the same title simultaneously and end up with "X" and "X (2)" instead of converging, in exchange for simpler control flow.

**✅ What Was Implemented**

Added an adopt-or-rename dispatch layer to the new-path push handler in `PushRouter.ts`:
- New `resolveLeafTarget` function: resolves the JM folder chain, computes the expected leaf path using the same sanitization pipeline as `createDoc`, queries `findDocByPath`, and returns one of four outcomes: update (existing docId found), adopt (path match passes all gates), rename (path match fails gates), or clean create
- New `passesAdoptionGates` function: enforces six conditions before adoption — not soft-deleted, JM source type, same owner, same parent ID, strict `repoUrl` equality, matching doc type
- New `runRenameLoop` function: probes sequential suffixes `(2)`, `(3)`, … up to `MAX_RENAME_N=100`; per-iteration catch on duplicate-name errors covers the probe-then-create race window
- Response shape extended: adoption responses include `adopted: true`; rename responses include `renamedFrom` and `renamedTo`
- Added `DuplicateNameError`, `buildTitlePath`, `sanitizeTitleForPath`, `stripPathUnsafeChars` to imports
- 12 new tests covering all dispatch branches; `ensureJolliMemoryFolder` mock refactored from order-keyed to title-keyed to survive the double invocation

**📋 Future Enhancements**

- When the plugin is eventually updated to partition its doc-ID cache by `(server origin, tenant ID)`, the adoption self-heal code should be removed — it will become dead code and the warn-level adoption log frequency dropping to zero is the signal that removal is safe.
- A path collision after adoption (the `moveDoc` collision in the update arm) is out of scope and filed as a follow-up.
- Users are not notified in the web UI when a doc is auto-renamed; they discover the ghost "X (2)" doc on their next visit. A follow-up should surface this in the frontend.

**📁 FILES**
- `backend/src/router/PushRouter.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:06 PM*