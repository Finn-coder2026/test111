---
commitHash: 156bd683a79cdb90cebaf72baa255c5d349b2474
branch: feature/jolli-git-backed-spaces
author: foster.han
date: 2026-06-03T09:02:19.000Z
type: commit
commitType: commit
filesChanged: 54
insertions: 3949
deletions: 97
---
# WIP: git-backed spaces snapshot before switching branches

- **Commit:** `156bd683a79cdb90cebaf72baa255c5d349b2474`
- **Branch:** `feature/jolli-git-backed-spaces`
- **Author:** foster.han
- **Date:** June 3, 2026 at 5:06 PM
- **Duration:** 1 day
- **Changes:** 54 files changed, +3949 insertions, −97 deletions
- **Conversations:** 45 turns

---

## Plans & Notes (3)

- Refactor: unify backend git-CLI wrapping & cut GitHub API calls
- 设计方案：Company / JolliMemory 空间改造为 git-backed 存储
- 实施计划：Company / JolliMemory 空间转 git-backed

## Quick recap

This batch of commits delivered the core backend infrastructure for git-backed Company and JolliMemory spaces — a major architectural shift where git becomes the content source of truth instead of the database. Spaces can now be created with a Jolli-hosted git repository from the start: selecting "Start from scratch" in the creation dialog provisions an empty repository, stamps the space's git binding, and routes all subsequent reads and writes through the new provider. The entire creation flow is guarded by a feature flag that defaults to off, so production behavior is unchanged until the flag is explicitly enabled.

The read path serves document trees and content directly from a local git mirror, overlaying any in-flight edits that have not yet been committed. Document identity — stable IDs used for URLs and comment threads — is maintained in the database and joined to the mirror content by file path, so renames and moves do not break existing links. A 30-minute idle flush engine drains the edit buffer into a git commit, performing orphan reconciliation to remove stale paths and maintaining placeholder files for empty folders. The flush uses a snapshot-precise cleanup strategy so edits arriving during a flush are never silently discarded, even without a write lock on the buffer.

Folder creation, rename, and move operations were also implemented. These structural changes take effect immediately in the UI by updating the database, and the git side catches up on the next scheduled flush rather than producing an immediate commit. A pure reconcile function maps git diff output to database row operations and is shared across the read path, the migration baseline, and the future push-webhook integration.

---

## Summaries (8)

### 01 · Git-backed spaces: snapshot before switching branches `feature`

**⚡ Why This Change**

The developer was mid-way through implementing git-backed Company and JolliMemory spaces and committed a work-in-progress snapshot before switching git branches to continue work elsewhere.

**💡 Decisions Behind the Code**

The commit message explicitly marks this as a WIP snapshot taken before a branch switch, not a completed feature increment. No design decisions were finalized in this commit itself — all architectural choices were made in prior sessions and are recorded in the earlier topic blocks of this session.

**✅ What Was Implemented**

This is a WIP snapshot commit capturing the state of the git-backed spaces implementation across Phases 1–7 (plus partial Phase 8). The commit bundles schema migrations, new DAOs, provider infrastructure, flush scheduling, reconcile logic, search, site methods, and the space creation entry point into a single checkpoint. No single file or function is the focus — the commit preserves the entire in-progress feature branch state.

**📁 FILES**
- `backend/src/services/space-content/GitBackedSpaceContentProvider.ts`
- `backend/src/services/space-content/GitBackedSpaceFlusher.ts`
- `backend/src/services/space-content/SpaceFlushScheduler.ts`
- `backend/src/router/SpaceRouter.ts`
- `backend/src/services/SpaceGitMigrationService.ts`

### 02 · Space creation flow extended to support git-backed jolli repos `feature`

**⚡ Why This Change**

After successfully creating a git-backed space, the user discovered that creating folders and documents inside it failed immediately, and that the space creation UI had no way to choose a git-backed backing — newly created spaces always ended up as plain database-backed spaces.

**💡 Decisions Behind the Code**

- **Structural writes defer to the flush rather than committing immediately**: Folder creation, rename, and move all update the database right away (so the change is visible instantly in the UI) but let the periodic flush handle the git side. This avoids a proliferation of tiny single-operation commits and keeps the git history clean, at the cost of a short window where the database and git are temporarily out of sync.
- **Flag-off degrades gracefully to a database-backed space**: When the feature flag is disabled, sending a git-backed preference silently produces a plain database-backed space instead of an error. This lets the frontend always send the preference without conditional logic, and means the flag can be toggled without breaking the creation UI.
- **"Customer repo" option returns a not-implemented response**: The API shape accepts the customer-owned repository choice (for future PR-based workflows) but immediately returns a not-supported error. This reserves the API contract for the future without shipping incomplete behavior.

**✅ What Was Implemented**

- The space creation API (`POST /spaces`) was extended to accept a backing choice. Selecting the "Start from scratch" option now provisions an empty Jolli-hosted git repository and stamps the space's git binding before returning. The flag kill-switch causes this choice to silently fall back to a plain database-backed space rather than returning an error, so the frontend can always send the git-backed preference without knowing the flag state.
- The frontend create-space dialog and the space switcher shortcut were both updated to send the git-backed preference when the user picks "Start from scratch." The "Guided setup" path was left unchanged — it continues to use the existing source-connection flow.
- Folder creation, rename, and move operations were implemented in the git-backed provider. These structural changes update the database immediately and re-buffer affected document content so the next scheduled flush commits the new layout to git. No immediate git commit is produced for structural changes — they ride the normal debounced flush.

**📋 Future Enhancements**

- Customer-owned repository backing (PR-based workflow) is accepted by the API but not implemented; it needs a full implementation pass.
- The "Guided setup" path creates a plain jolli space today; it should eventually trigger the git-backed provisioning path as well.

**📁 FILES**
- `backend/src/router/SpaceRouter.ts`
- `backend/src/services/space-content/GitBackedSpaceContentProvider.ts`
- `backend/src/services/space-content/GitBackedSpaceFlusher.ts`
- `frontend/src/hooks/UseCreateSpaceDialog.ts`
- `frontend/src/ui/spaces/SpaceSwitcher.tsx`

### 03 · Git-backed space read path, flush engine, and reconcile core built out `feature`

**⚡ Why This Change**

The implementation plan called for a complete backend pipeline — reading documents from a git mirror, buffering live edits in the database, flushing edits to git on a 30-minute idle timer, and keeping the database's document identity table in sync with the git tree.

**💡 Decisions Behind the Code**

- **Edit buffer lives in Postgres, not Redis**: The personal vault feature uses a Redis pending queue for in-flight edits. For Company/JM spaces, the buffer was placed in a dedicated Postgres table instead. This makes the buffer durable across server restarts and eliminates the need for a separate recovery mechanism — on restart, the scheduler simply re-reads the table and re-arms timers for any spaces with pending edits.
- **Flush derives deletes stateless from the live document tree**: Rather than tracking each delete or rename as an explicit pending operation, the flush compares the committed git tree against the set of alive documents in the database and removes any paths that no longer match. This means the flush is idempotent and self-healing — a missed flush or a partial failure leaves no permanent inconsistency, just a slightly stale git tree until the next flush runs.
- **Snapshot-precise buffer cleanup prevents silent data loss**: After a flush commits to git, only the buffer rows whose timestamp matches the snapshot taken at flush start are deleted. Rows that were updated during the flush (by a concurrent edit) are left for the next flush. This avoids the need for a write lock on the edit buffer while still guaranteeing no edit is ever lost.

**✅ What Was Implemented**

- The read path (`GitBackedSpaceContentProvider`) was built to serve document trees and content from a local git mirror, overlaying any in-flight buffered edits on top of committed content. Document identity (stable IDs, sort order) is joined from the database by path, so URLs and comments survive renames. Search was implemented as a hybrid of git grep over committed content and a substring scan of the in-flight buffer.
- The flush engine (`GitBackedSpaceFlusher`, `SpaceFlushScheduler`) drains the edit buffer on a 30-minute idle debounce. Each flush performs orphan reconciliation (removing git paths that no longer correspond to alive documents) and maintains empty-folder placeholder files. The flush uses a snapshot-precise cleanup so edits arriving during a flush are never silently discarded.
- The reconcile core (`SpaceGitReconcile`) was built as a pure function that maps git diff output to database row operations (insert, rename, soft-delete). This is shared by the read-path enrichment, the migration baseline, and the future push-webhook hook.

**📋 Future Enhancements**

- Phase 5 wiring (push webhook triggering reconcile, E2B regeneration job, JolliMemory push routing) is not yet connected.
- The restore path clears the soft-delete flag but does not yet re-materialize the git file from the frozen blob sha; that is a noted follow-up.
- Site build change detection is conservative (always rebuilds); commit-sha drift optimization is deferred.

**📁 FILES**
- `backend/src/services/space-content/GitBackedSpaceContentProvider.ts`
- `backend/src/services/space-content/GitBackedSpaceFlusher.ts`
- `backend/src/services/space-content/SpaceFlushScheduler.ts`
- `backend/src/services/space-content/SpaceGitReconcile.ts`
- `backend/src/services/space-content/DocEditsOverlaySource.ts`

### 04 · Schema foundations and database wiring for git-backed spaces `feature`

**⚡ Why This Change**

The git-backed spaces feature required new database columns to track which spaces are git-backed and where their repositories live, plus a new table to hold in-flight edits before they are flushed to git.

**💡 Decisions Behind the Code**

- **Personal vault backfill is included in the same migration as the schema change**: The backfill must complete before the factory routing switch goes live, or existing personal vault spaces would be misrouted to the plain database provider. Combining them in one migration makes the dependency explicit and eliminates a class of deployment ordering mistakes.
- **The edit buffer uses a primary-key-per-document design with co-author merging**: Each document has at most one buffer row. When a second editor saves the same document, their user ID is merged into the existing row's author list rather than creating a new row. This keeps the flush simple (one row per document, one blob per flush) while preserving full attribution for the commit message.

**✅ What Was Implemented**

- A single migration adds three new columns to the spaces table (`ownership_class`, `git_repo`, `git_root_path`) and creates the `doc_edits` table. The migration also backfills existing personal vault spaces with their ownership class and git binding so the new routing logic does not misidentify them when it goes live. The migration is idempotent and additive — no existing columns are removed.
- `DocEditsDao` was created with an upsert operation that merges co-authors (all editors within a flush window are recorded for the commit attribution) and a snapshot-precise delete that removes only rows matching a specific timestamp, preventing concurrent edits from being silently discarded.
- The `GIT_BACKED_SPACES_ENABLED` feature flag was added to the configuration. When false (the default), all new routing and conversion logic stays inert and production behavior is unchanged.

**📁 FILES**
- `backend/src/dao/migrations/2026-06-02-0000-git-backed-spaces-ownership-and-doc-edits.ts`
- `backend/src/dao/DocEditsDao.ts`
- `backend/src/model/DocEdits.ts`
- `backend/src/model/Space.ts`
- `backend/src/config/Config.ts`

### 05 · Factory routing wired to send git-backed spaces to the new provider `feature`

**⚡ Why This Change**

The new git-backed provider and flush infrastructure were built but not yet connected to the request routing layer, so all spaces — including newly converted git-backed ones — still went through the old database provider.

**💡 Decisions Behind the Code**

The dual-discriminator transition design was chosen deliberately: the factory checks both the ownership class and the personal flag, and falls back to legacy routing for any space where the ownership class is not yet set. This means the migration can proceed space-by-space — unconverted spaces keep working exactly as before, and the new routing only activates for spaces that have been explicitly converted and have the flag enabled.

**✅ What Was Implemented**

The space content provider factory was updated with a flag-gated branch that routes non-personal jolli-owned spaces to the new git-backed provider. Personal vault spaces (also jolli-owned but marked as personal) and spaces without an ownership class set continue through the legacy routing path unchanged. The factory constructs the flush scheduler closure at routing time, capturing the tenant-scoped DAOs so the debounced flush can run without a request context.

**📁 FILES**
- `backend/src/services/space-content/SpaceContentProviderFactory.ts`

### 06 · Pre-existing flaky GitHub App tests fixed by adding missing network mocks `bugfix`

**⚡ Why This Change**

Several tests in the GitHub App router and utility test files were consistently timing out at five seconds. These failures appeared in every test run and were unrelated to the git-backed spaces work being developed alongside them.

**💡 Decisions Behind the Code**

The fix was applied exclusively to the test files rather than the production code. The production functions were working correctly; the tests simply omitted the network mocks that the rest of the test suite relied on. Changing production behavior to accommodate a test environment would have been the wrong direction.

**✅ What Was Implemented**

- The GitHub App router test file was updated to add default no-op spies for two network-calling utility functions in the shared `beforeEach` setup. Without these, the functions made real HTTP requests to GitHub's API that hung indefinitely in network-restricted environments. Individual tests that need specific behavior override the spies as before.
- One GitHub utility test was fixed by adding the missing fetch mock for the specific test case that called out to the GitHub API to list installations. The production code was not changed — only the test's mock setup was corrected.

**📁 FILES**
- `backend/src/router/GitHubAppRouter.test.ts`
- `backend/src/util/GithubAppUtil.test.ts`

### 07 · Migration scripts consolidated from two files into one `refactor`

**⚡ Why This Change**

The initial implementation split the schema change and the personal vault data backfill into two separate migration files. The developer suggested merging them since the backfill depends on the schema change and they belong together logically.

**💡 Decisions Behind the Code**

Merging the two migrations makes the dependency between the schema change and the backfill explicit and eliminates a file. The backfill is idempotent (guarded by a null check), so combining it with the DDL in a single transaction is safe. The separate file had been created to follow a convention of splitting structural and data migrations, but in this case the data migration has no independent lifecycle — it will never need to be retired separately from the schema change.

**✅ What Was Implemented**

The personal vault ownership backfill SQL was moved into the same migration file as the schema additions. The separate backfill migration file and its test were deleted, and the combined migration's test was updated to assert both the schema changes and the backfill behavior.

**📁 FILES**
- `backend/src/dao/migrations/2026-06-02-0000-git-backed-spaces-ownership-and-doc-edits.ts`
- `backend/src/dao/migrations/index.ts`

### 08 · Shared git mirror read helpers extracted to eliminate duplication `refactor`

**⚡ Why This Change**

The personal vault provider and the new git-backed Company/JM provider both needed to map git mirror rows into the document shape the rest of the system expects, but the mapping logic lived only inside the personal vault provider and could not be reused.

**💡 Decisions Behind the Code**

Extracting the mapping helpers rather than duplicating them ensures that any future fix or enhancement to how mirror rows are converted to documents applies to both the personal vault and Company/JM paths simultaneously. The generalization of the mirror read core was kept minimal — only the repository name and root path are parameterized, and the defaults preserve the existing behavior exactly.

**✅ What Was Implemented**

- Shared mapping helpers (`findRow`, `slugTitleFromPath`, `slugFromPath`, `rowToDoc`) were extracted into a new `VaultDocMapping` module. The personal vault provider was refactored to import from this shared module, removing its private copies.
- The mirror read core (`listVaultMirrorDocs`, `createVaultMirrorRepoReader`) was generalized to accept an optional repository name and root path override. When these are omitted, the functions behave exactly as before (using the personal vault binding), so no existing callers were affected.

**📁 FILES**
- `backend/src/services/space-content/VaultDocMapping.ts`
- `backend/src/services/space-content/VaultMirrorContentSource.ts`
- `backend/src/services/space-content/VaultWriteAwareContentProvider.ts`

---

*Generated by Jolli Memory · June 3, 2026 at 5:06 PM*