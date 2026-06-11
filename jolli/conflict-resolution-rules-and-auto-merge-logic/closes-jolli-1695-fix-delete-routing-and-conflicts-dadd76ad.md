---
commitHash: dadd76ade7c58a4a7a4a27ab66263cef7753a523
branch: conflict-resolution-rules-and-auto-merge-logic
author: foster.han
date: 2026-06-08T14:08:50+08:00
type: commit
commitType: squash
---
# Closes JOLLI-1695: Fix delete routing and conflicts for git-backed spaces

- **Commit:** `dadd76ade7c58a4a7a4a27ab66263cef7753a523`
- **Branch:** `conflict-resolution-rules-and-auto-merge-logic`
- **Author:** foster.han
- **Date:** June 8, 2026 at 2:09 PM
- **Duration:** 1 day (Jun 8, 2026 — Jun 8, 2026)
- **Changes:** 15 files changed, +726 insertions, −123 deletions
- **Conversations:** 12 turns

---

## Plans & Notes

- 冲突合并规则 + Auto-merge 逻辑（JOLLI-1597）

## Quick recap

Deleting a document in a git-backed article space now works correctly from both the document tree and the inline article editor. Previously, both entry points sent the delete request to a route that resolves documents by database ID — an approach that always fails for git-backed spaces, which surface synthetic identifiers with no corresponding database row. The fix extends the correct delete path, already in place for the personal vault, to cover all git-backed space types.

A separate gap on the backend was also closed: attempting to delete a read-only virtual file — such as a binary or image surfaced in the tree for display purposes — now fails immediately with a clear error. Previously the delete would proceed far enough to create a pending edit record that the background commit worker could never fulfill, leaving the space in a quietly broken state with no visible indication of the problem.

---

## Source Commits (3)
- `2421b989` Route git-backed doc deletes through JRN endpoint for vault and docs-table spaces  _(+107 −34 · 4 turns · Jun 8, 2026)_
- `b83b1fa8` Closes JOLLI-1695: Add real-git rebase convergence integration test; align NoopConflictUi to web-UI-wins  _(+202 −6 · 2 turns · Jun 8, 2026)_
- `085ce73e` Add web-UI-wins conflict rules and staged delete support (JOLLI-1597)  _(+417 −83 · 6 turns · Jun 8, 2026)_

---

## Summary (1)

### 01 · Fix delete routing for git-backed article spaces via shared endpoint `bugfix`

**⚡ Why This Change**

Deleting a document in a git-backed article space would silently fail with a 404 error. The delete request was sent to a route that looks up documents by a database ID, but git-backed spaces expose synthetic identifiers that have no matching database row — making every delete attempt fail regardless of which space type the user was working in.

**💡 Decisions Behind the Code**

- **Generalize the condition rather than add a separate branch**: The personal vault and docs-table git-backed spaces share the same fundamental constraint — synthetic tree identifiers that the by-ID soft-delete route cannot resolve. Encoding both cases under a single "uses git delete" flag keeps the two call sites consistent and prevents the same class of bug from recurring if a third git-backed space type is introduced later.
- **Reject read-only virtual nodes at the provider layer, not the API layer**: Blocking the delete before any database write is attempted avoids a failure mode where a pending edit row is created but can never be committed. Catching it at the outermost API boundary would require the caller to understand internal git-backing constraints; catching it in the provider keeps that knowledge co-located with the code that understands which nodes are editable.
- **Check actual backing type rather than the personal-space flag**: A personal space that has not yet migrated to git backing shares the personal-space identity but still has real database rows and supports recoverable deletion. Routing those spaces through the hard-delete path would strip users of trash and restore functionality, so the condition checks the actual backing type to avoid that regression.

**✅ What Was Implemented**

- `useSpaceTree.ts` was updated to replace a vault-only condition with a broader check covering all git-backed spaces. Both the personal vault and docs-table git-backed spaces now route delete operations through the JRN-addressed hard-delete endpoint. The optimistic trash update and post-delete trash check are also skipped for both space types, since neither supports recoverable deletion.
- `ArticleDraft.tsx` received the same routing fix for the inline article delete action, replacing the vault-only branch with the same generalized git-backing check so both the document tree and the article editor entry points behave consistently.
- `GitBackingWriteAwareContentProvider.ts` was hardened on the backend to reject delete attempts on read-only virtual nodes (e.g. binary or image files surfaced in the tree for display only). Previously only folders were rejected up front; staging a delete for a non-editable file would create a stuck pending edit record that the background commit worker could never fulfill, leaving the space in a quietly broken state.

**📁 FILES**
- `frontend/src/hooks/useSpaceTree.ts`
- `frontend/src/ui/ArticleDraft.tsx`
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

---

*Generated by Jolli Memory · June 11, 2026 at 9:06 AM*