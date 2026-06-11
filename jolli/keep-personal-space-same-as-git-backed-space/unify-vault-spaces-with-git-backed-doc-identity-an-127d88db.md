---
commitHash: 127d88db984712fef9fd550e209317f405cb48d3
branch: keep-personal-space-same-as-git-backed-space
author: foster.han
date: 2026-06-11T15:45:41+08:00
type: commit
commitType: squash
---
# Unify vault spaces with git-backed doc identity and shared git logic

- **Commit:** `127d88db984712fef9fd550e209317f405cb48d3`
- **Branch:** `keep-personal-space-same-as-git-backed-space`
- **Author:** foster.han
- **Date:** June 11, 2026 at 3:47 PM
- **Duration:** 2 days (Jun 10, 2026 — Jun 11, 2026)
- **Changes:** 29 files changed, +2202 insertions, −1419 deletions
- **Conversations:** 26 turns

---

## Plans & Notes (5)

- Plan: Surface backend-echoed `traceId` on the frontend
- Plan: Add Trace ID to Logs (JOLLI-1451 — client-side share)
- GitHub 限速子系统重构方案 (JOLLI-1597)
- 后续统一（2026-06-11 追加）：git-source 行构造 + marker 刷新
- Vault personal space 改用 docs 表真实 docId

## Quick recap

Personal vault spaces now give every document a real database identity. Previously, vault document IDs were computed on the fly from a hash of the file path and never stored in the database, which caused version history, comments, and cross-space navigation to fail or require special-case workarounds throughout the codebase. A new reconciler runs whenever a push lands or a user opens their vault, comparing the vault's git repository against the database and creating, updating, or retiring rows to keep them in sync. Legacy rows created before the vault migration are matched back to their original database entries by path and filename, so document IDs and deep links that existed before the migration are preserved.

With real database rows in place, the comments panel is now available in personal vault spaces. Version history queries use the same document ID parameter as every other space type, and the backend derives the file path from the database row rather than requiring the frontend to supply it. A regression caught during review — vault documents returning an empty body when read by their new row ID — was corrected so vault documents load their content the same way git-backed article spaces do. The reconciler also now detects when a file's content has changed in the mirror and refreshes the stored change-detection markers on the corresponding row, keeping content-comparison and lost-update detection accurate over time.

The git read logic that powers document version history, file listings, and rename tracking was consolidated from two near-identical implementations into a single shared module. Both the personal vault storage system and the team document space system previously maintained their own copies of every read operation, and the two copies had already drifted apart in small ways. Both modules now delegate to the shared layer while keeping their own public interfaces unchanged. Similarly, the four separate places in the codebase that each built git document records by hand were unified into a single shared construction module, so any future change to the record structure lands in one place and propagates automatically to all four creation paths.

---

## Source Commits (3)
- `ac6a8284` Refactor git-source doc row building into shared GitSourceDocRow module  _(+383 −115 · 9 turns · Jun 11, 2026)_
- `8cb46d95` Remove synthetic jrn passthrough from vault doc row builders  _(+35 −28 · 5 turns · Jun 10, 2026)_
- `abbe29e7` Unify personal vault spaces with docs-table git-backed spaces  _(+1361 −676 · 8 turns · Jun 10, 2026)_

---

## Summaries (10)

### 01 · Git document row construction unified into a single shared module `refactor`

**⚡ Why This Change**

Four separate places in the codebase each built the same style of document record for git-backed content by hand, meaning any change to the record structure required finding and updating all four locations with no guarantee all would be caught.

**💡 Decisions Behind the Code**

- **Preserving per-caller output exactly rather than normalizing differences**: The four callers have genuine semantic differences — presence or absence of commit markers, work branch, user title versus filename title. Rather than picking one canonical shape and migrating callers, the shared function uses optional parameters to express each variation. This means existing tests for all four callers act as regression guards with zero changes, and any output drift immediately fails those assertions.
- **Excluding the legacy-row adoption helper from the shared module**: The adoption path updates an existing row in place, preserving its database identifier and identifier string. Its semantics are fundamentally different from constructing a new row, so merging it into the shared builder would have obscured that distinction and risked accidental misuse.

**✅ What Was Implemented**

- Created `backend/src/services/space-content/GitSourceDocRow.ts` exporting two pure functions: `buildGitSourceDocRow` (accepts optional commit markers, work branch, blob hash, user title, template passthrough, and parent linkage to cover all four caller shapes) and `refreshGitSourceDocMarker` (updates only the commit/blob/path markers on an existing row, leaving identity and title untouched). The row contract — flat structure, empty content body, no folder rows, database-generated identifier — is now defined in one place.
- Thinned all four callers to parameter-passing: `GitBackingDocTree.buildDocumentDoc` passes full reindex markers; `GitBackedTreeStructureWriter.buildDocumentRow` passes template fields with no commit markers; `VaultDocTreeReconciler.buildVaultDocRow` passes commit and blob markers without a work branch; `VaultWriteAwareContentProvider.buildCreateRow` passes the user's title and content type with no commit marker. Each caller's output is field-for-field identical to its previous hand-rolled version.
- `GitBackingDocTree.refreshDocMarker` was replaced with a call to the shared `refreshGitSourceDocMarker`, unifying the marker-refresh path across both space flavors.

**📁 FILES**
- `backend/src/services/space-content/GitSourceDocRow.ts`
- `backend/src/services/GitBackingDocTree.ts`
- `backend/src/services/space-content/GitBackedTreeStructureWriter.ts`
- `backend/src/services/space-content/VaultDocTreeReconciler.ts`
- `backend/src/services/space-content/VaultWriteAwareContentProvider.ts`

### 02 · Duplicate git read logic unified into a single shared module `refactor`

**⚡ Why This Change**

Two separate modules handled reading from git mirrors — one for personal vault storage and one for team document spaces — with nearly identical implementations of file listing, commit history, rename tracking, and ref resolution. Bug fixes and improvements had to be applied twice, and the two implementations had already drifted apart in subtle ways.

**💡 Decisions Behind the Code**

- **Delegation wrappers over merged files**: The two mirror modules were kept as separate files with their existing public export signatures intact, delegating to the shared layer rather than being merged into one file. Merging would have produced an ~1800-line module mixing two incompatible addressing schemes, two lock systems, and two authentication token sources, making accidental cross-use of vault credentials in backing-space code much easier. Keeping the shells also meant all 13 test files that mock these modules and all 24 consumer import sites required zero changes.
- **`cwd` over `-C` argv for mirror path**: The shared layer passes the mirror directory as the `cwd` spawn option rather than prepending `-C <path>` to every git argument list. This keeps caller-supplied directory paths entirely out of the argument array, which is a cleaner security boundary and also simplified test assertions.
- **Behavioral unification as a side effect**: Two minor behavioral inconsistencies were resolved as part of the consolidation rather than deferred. Both changes are safe no-ops in practice but close latent correctness gaps that would have been harder to notice and fix independently later.

**✅ What Was Implemented**

- Created `backend/src/util/GitMirrorRead.ts` (423 lines), a new shared module containing single implementations of all read-side git operations: `mirrorResolveRef`, `mirrorListFiles`, `mirrorListCommits` (with deletion and copy incarnation boundary detection), `mirrorResolvePathAtCommit`, `mirrorResolvePreviousPath`, `mirrorReadCommitMeta`, plus shared validators (`assertGitRef`, `assertFilePath`) and the error-text extractor (`readGitFailureText`). All git calls now pass the mirror directory via `cwd` rather than `-C` argv.
- `JolliVaultGitMirror.ts` was reduced from ~1142 to ~834 lines by replacing each read function body with a one-line delegation to the shared layer. Interface types became type aliases pointing at the shared layer's types.
- `GitBackingMirror.ts` received the same treatment: all read functions became delegation wrappers, and `assertGitRef` is re-exported from the shared layer for downstream callers. Three test assertions were updated to verify `cwd` option instead of `-C` argv.
- Two latent correctness gaps were closed: the vault's commit-list walk now always explicitly anchors to HEAD (previously only did so when paginating), and the backing module's commit-list function now validates its optional `ref` argument through the shared validator (previously skipped).

**📁 FILES**
- `backend/src/util/GitMirrorRead.ts`
- `backend/src/util/JolliVaultGitMirror.ts`
- `backend/src/util/GitBackingMirror.ts`

### 03 · Personal vault spaces now use real database document identities `feature`

**⚡ Why This Change**

Personal vault spaces were using synthetic, path-derived document IDs that didn't exist in the database, causing version history, comments, and cross-space navigation to fail or require special-case workarounds throughout the codebase. The goal was to align vault spaces with git-backed spaces so both use real database rows as their document identity.

**💡 Decisions Behind the Code**

- **Preserve JRN stability, change only the numeric id**: The synthetic `git_<12hex>` JRN that vault documents have always carried is passed through explicitly when creating rows, so only the numeric id moves from synthetic to real. Changing the JRN would have broken every in-flight client holding a reference, caused 404s on running sessions, and severed persistent deep links with no user-visible benefit.
- **Non-cascading row retirement everywhere**: The DAO's soft-delete method cascades through parent-descendant links. Adopted legacy rows intentionally keep their old parent links (the vault tree is synthesized from the mirror, not from row links, so the links are harmless). Using the cascade would soft-delete adopted children whose files are still present in the vault, so both the reconciler and the provider use a plain update with `deletedAt` set instead.
- **Lazy reconcile on the read path, forced reconcile on write triggers**: Running reconciliation eagerly on every read would be expensive, but a stale rows table would cause identity mismatches. The Redis HEAD marker makes the steady-state read path pay only one cache GET. Forced reconciliation runs after push notifications and migration completion so document identities are ready before the next web read without waiting for a user to open the space.
- **Remove synthetic identifier passthrough before launch rather than after**: The synthetic passthrough was originally added to smooth the deployment transition, but the provider's mirror fallback chain makes it redundant — older clients can always resolve path-derived identifiers through that fallback. Changing before the branch ships means the production database will only ever contain two identifier formats (legacy adopted rows and database-generated slug rows) rather than three.
- **Preserve fallback rather than migrate old identifiers**: Rather than writing a migration to update any existing synthetic identifiers, the mirror fallback resolves them permanently by deriving the value from the file path. This avoids a data migration with no user-visible benefit and keeps the compatibility guarantee implicit in the read path.

**✅ What Was Implemented**

- `VaultDocTreeReconciler.ts` (new file) implements a stateless set-diff reconciler that compares the vault mirror's current file list against alive database rows and converges them in a single transaction: creating rows for new files, soft-retiring rows for deleted files, and — on first run — adopting pre-migration legacy rows in place (preserving their original id and JRN) via a two-tier path/slug matching strategy. A Redis HEAD marker provides a cheap no-op check on the read path, and a `setnxpx` in-flight guard prevents concurrent reconcile races.
- `VaultWriteAwareContentProvider.ts` was overhauled to use real docs-table identities throughout: `getTreeContent` and `search` lazily trigger reconciliation then swap mirror-synthesized ids for real row ids; `readDocument`/`updateDoc`/`deleteDoc` resolve the docs row first and derive the git path from it; `createDoc` persists a real identity row immediately after enqueuing the write. Row retirement uses a non-cascading update to avoid accidentally retiring sibling adopted rows that still reference a legacy folder as their parent.
- `DocHistoryRouter.ts` was simplified by removing the entire `(jrn, path)` addressing mechanism (~150 lines deleted): both `vault-<sha>` and `git-backing-<sha>` detail prefixes now resolve through the same handler, and the list endpoint requires `docId` for every space type.
- Vault document rows now receive database-generated identifiers matching the form used by git-backed spaces. The explicit synthetic identifier derived from the file path was removed from row construction; older clients holding a path-derived identifier continue to work through a permanent fallback in the read layer.

**📁 FILES**
- `backend/src/services/space-content/VaultDocTreeReconciler.ts`
- `backend/src/services/space-content/VaultWriteAwareContentProvider.ts`
- `backend/src/router/DocHistoryRouter.ts`
- `backend/src/router/DocRouter.ts`

### 04 · Vault reconciler now refreshes stale content markers when files change `feature`

**⚡ Why This Change**

The vault reconciler created and deleted document rows correctly, but never updated the change-detection markers on rows whose file content had changed in the mirror. Over time those markers would drift out of sync with reality, undermining future content-comparison and lost-update detection.

**💡 Decisions Behind the Code**

- **Skipping the write when hashes already match**: Reconcile runs are triggered on every mirror HEAD check. Writing unconditionally would produce spurious database updates and make the operation non-idempotent. The equality check ensures a second run against the same HEAD produces zero writes.
- **Using the shared marker-refresh function rather than an inline update**: This ties the vault reconciler's refresh semantics to the same code path used by the git-backing reindex, so both space flavors stay in sync if the marker contract ever changes.

**✅ What Was Implemented**

- Added a third action to the reconciler's set-difference loop in `VaultDocTreeReconciler.ts`: when a file is still present in the mirror but its blob hash differs from the stored value on the row, the row's commit and blob markers are refreshed using the shared `refreshGitSourceDocMarker` function. Title, identifier, and path are untouched.
- Added a `refreshed` counter to `VaultReconcileResult` and included it in the structured log line. When the blob hash already matches (steady state), no database write is issued, keeping repeated reconcile runs fully idempotent.

**📁 FILES**
- `backend/src/services/space-content/VaultDocTreeReconciler.ts`

### 05 · Comments now available in personal vault spaces `feature`

**⚡ Why This Change**

The comments panel was explicitly blocked for personal vault spaces with a message saying comments were unavailable for git-backed spaces. With vault documents now owning real database rows, the underlying reason for that block no longer applied.

**💡 Decisions Behind the Code**

The gate existed solely because vault documents had synthetic ids that the comments API could not resolve. Now that vault documents have real database rows, the comments endpoint resolves them identically to any other space — no behavioral change to the comments system was needed, only the removal of the frontend guard. A secondary benefit is that pre-migration comments anchored to a legacy row's id are automatically restored when that row is adopted by the reconciler.

**✅ What Was Implemented**

Removed the vault-space gate from `CommentsRailPanel.tsx` along with its `useCurrentSpace` and `isPersonalVaultSpace` dependencies. The `notAvailableForGitBacked` content key was deleted from `Comments.content.ts` and the corresponding mock entries removed from tests.

**📁 FILES**
- `frontend/src/ui/CommentsRailPanel.tsx`
- `frontend/src/ui/Comments.content.ts`

### 06 · Fixed empty document body returned when reading vault documents by row ID `bugfix`

**⚡ Why This Change**

After vault documents gained real database rows, reading a vault document by its row ID returned an empty body. The code path that materializes git-backed document bodies from the mirror was not running for vault spaces.

**💡 Decisions Behind the Code**

Adding vault to the existing gate condition rather than creating a separate vault-specific path keeps the logic consolidated and consistent with how git-backing already works. This was identified during review as a regression that would have been invisible until vault documents had real rows — the empty-content row shape is identical to git-backing rows, so the same materialization path applies.

**✅ What Was Implemented**

Extended the gate in `DocRouter.ts`'s `materializeGitBackedBodyIfNeeded` to also pass through personal vault spaces alongside docs-table git-backing spaces. The function's existing comment noted it was designed to be space-type-agnostic; vault rows follow the identical "tree in docs table, body in local git repo" contract.

**📁 FILES**
- `backend/src/router/DocRouter.ts`

### 07 · Fix test failures introduced by the mirror-module unification `bugfix`

**⚡ Why This Change**

After shared git mirror logic was extracted into a common module, three categories of test failures appeared: a history endpoint test was using a query format that had been removed, a mock in the git-backing mirror tests was too broad and accidentally hid a function the shared module now depends on, and several vault mirror wrapper functions had been silently changed from async to sync, breaking tests that expected rejected promises on invalid input.

**💡 Decisions Behind the Code**

- **Restoring async wrappers rather than updating callers to handle synchronous throws**: The wrappers' public contract has always been promise-based, and callers use `.catch()` and `await` throughout. Changing the contract to allow synchronous throws would require auditing every call site and would be a silent breaking change in production code, not just tests.
- **Partial mock over full replacement for the file-reader module**: The rename-resolution tests exist specifically to verify the parsing behavior of the shared layer. A full mock that hides the parser defeats the purpose of those tests; using `importOriginal` stubs only the file I/O while letting the real parsing run, which is the correct isolation boundary.

**✅ What Was Implemented**

- Fixed `DocHistoryRouter.test.ts`: the rename/move history test was still querying by identifier string and path, a form the router no longer accepts. Updated it to query by document ID and added the missing vault document DAO setup.
- Fixed `GitBackingMirror.test.ts`: the `GitMirrorFileReader` mock was a full replacement that only exported the file-reader stub, hiding the pure rename-parsing function that the shared layer now imports from the same module. Changed to a partial mock using `importOriginal` so the real parsing logic remains available.
- Fixed `JolliVaultGitMirror.ts`: six wrapper functions had been inadvertently changed from `async` to plain functions during the unification. Restored them to `async` with explicit `await` so that synchronous validation errors inside them are converted back to rejected promises, matching the public contract callers depend on.

**📁 FILES**
- `backend/src/util/JolliVaultGitMirror.ts`
- `backend/src/router/DocHistoryRouter.test.ts`
- `backend/src/util/GitBackingMirror.test.ts`

### 08 · Removed synthetic vault document ID heuristic from space navigation `refactor`

**⚡ Why This Change**

The space-switching logic in the navigation layer contained a heuristic that skipped a database lookup for vault document IDs that fell in a high numeric range, on the assumption those IDs were synthetic and would 404. With vault documents now having real database rows, this heuristic was both unnecessary and potentially harmful.

**💡 Decisions Behind the Code**

The heuristic was a probabilistic workaround — it correctly identified synthetic ids ~99% of the time but could misclassify real database ids that happened to fall in the high range. Removing it entirely is safer and simpler now that vault ids are real autoincrement values that the database lookup handles correctly. The history panel simplification follows the same logic: the editor-store dependency for vault JRN+path was only needed because the backend required that pair; with `docId` sufficient for all space types, the panel no longer needs to wait for editor hydration.

**✅ What Was Implemented**

Deleted `isLikelySyntheticVaultDocId` and its associated `SYNTHETIC_VAULT_DOC_ID_MIN` threshold from `Spaces.tsx`, along with the vault-specific early-return branch in `checkAndSwitchSpace`. The history panel's vault-specific loading state and the `isSyntheticIdSpace` gate on the doc-version prefetch effect were also removed from `HistoryPanel.tsx`.

**📁 FILES**
- `frontend/src/ui/Spaces.tsx`
- `frontend/src/ui/rail/HistoryPanel.tsx`

### 09 · One-shot admin endpoint to backfill vault document rows across all spaces `feature`

**⚡ Why This Change**

Existing vault spaces that were already migrated before this change had no docs-table rows. A mechanism was needed to converge those spaces without requiring each owner to open their vault first.

**💡 Decisions Behind the Code**

Reusing the same reconciler entry point as the lazy read path and the push/migration triggers means the backfill is automatically idempotent and exercises the same adoption logic — no separate migration script with its own code path to maintain. Placing it behind the existing dev-tools access gate keeps it out of reach of regular users while remaining callable without a deployment pipeline step.

**✅ What Was Implemented**

Added `POST /api/dev-tools/vault/reconcile-doc-rows` to `DevToolsRouter.ts`. The endpoint iterates every personal vault space in the current tenant, runs the reconciler with `force: true` on each, and returns per-space results. Failures on individual spaces are caught and logged without aborting the batch.

**📁 FILES**
- `backend/src/router/DevToolsRouter.ts`

### 10 · Fixed lint errors and test fixture gaps from the vault unification work `bugfix`

**⚡ Why This Change**

After the main vault unification implementation landed, lint reported several async functions missing await expressions and formatter violations across multiple files. Separately, tests for the read methods of the vault content provider were failing because the test fixtures did not include the new database dependencies the provider now requires.

**💡 Decisions Behind the Code**

The test fixture gap was a straightforward omission: the read path now calls `listDocs` and `readDocById` unconditionally, so any provider construction without a `docDao` would throw at runtime. Passing an empty row store rather than a fully populated one keeps the fix minimal and leaves existing assertions unchanged.

**✅ What Was Implemented**

- Removed unnecessary `async` modifiers from DAO mock functions in two test files (the implementations are synchronous; `Promise.resolve` is sufficient). In `DocHistoryRouter.ts`, the `createGitSpaceReaderForTarget` function was kept async and given a genuine `await` on the git-backing branch to satisfy the lint rule.
- Added `docDao` and `sequelize` stubs to the three provider construction sites in the read-methods describe block of `VaultWriteAwareContentProvider.test.ts` that were missing them, matching the shape the provider now requires. The fix passes an empty row store so the identity map is empty and mirror-synthesized ids flow through unchanged, keeping existing assertions valid.

**📁 FILES**
- `backend/src/router/DocHistoryRouter.ts`
- `backend/src/services/space-content/VaultWriteAwareContentProvider.test.ts`
- `backend/src/services/space-content/VaultDocTreeReconciler.test.ts`

---

*Generated by Jolli Memory · June 11, 2026 at 3:47 PM*