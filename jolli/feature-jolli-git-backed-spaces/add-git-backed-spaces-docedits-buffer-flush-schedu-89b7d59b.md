---
commitHash: 89b7d59bbc3d345d4318261455945b29315ea4b6
branch: feature/jolli-git-backed-spaces
author: foster.han
date: 2026-06-07T12:33:38.000Z
type: commit
commitType: commit
filesChanged: 54
insertions: 3949
deletions: 97
---
# Add git-backed spaces: doc_edits buffer, flush scheduler, and migration service

- **Commit:** `89b7d59bbc3d345d4318261455945b29315ea4b6`
- **Branch:** `feature/jolli-git-backed-spaces`
- **Author:** foster.han
- **Date:** June 7, 2026 at 8:36 PM
- **Duration:** 1 day
- **Changes:** 54 files changed, +3949 insertions, −97 deletions

---

## Plans & Notes (3)

- Refactor: unify backend git-CLI wrapping & cut GitHub API calls
- 设计方案：Company / JolliMemory 空间改造为 git-backed 存储
- 实施计划：Company / JolliMemory 空间转 git-backed

## Quick recap

This commit laid the foundational infrastructure for storing Company and JolliMemory space content in git repositories rather than directly in the database. Documents edited through the web interface are now saved into a durable Postgres buffer that survives server restarts, and a scheduler commits that buffer to git after the editor has been idle for 30 minutes. Multiple editors working on the same document within that window are all credited as co-authors of the resulting commit. The flush mechanism reuses the existing personal-vault push engine and adds orphan reconciliation — when a document is renamed or deleted, the old git path is cleaned up automatically on the next flush without requiring a separate immediate commit.

A new content provider handles all reads for these spaces by combining the git mirror tree with the live edit buffer, so editors see their own unsaved changes immediately. The `docs` table continues to supply stable document identifiers and display ordering, joined to the mirror tree by file path on every read. Reordering documents and editing brain metadata remain pure database operations that never produce git commits, keeping the git history clean and meaningful. A migration service handles the one-time conversion of existing spaces: it exports all published documents as markdown files, pushes a single baseline commit, verifies it landed on the mirror, and only then marks the space as git-backed — preserving a rollback path until the final database column cleanup in a later phase.

---

## Summaries (7)

### 01 · Durable edit buffer for git-backed spaces using a new database table `feature`

**⚡ Why This Change**

The team needed a way to hold in-flight document edits durably before they are committed to git, so that edits survive server restarts and are never silently lost during the 30-minute idle window before a flush.

**💡 Decisions Behind the Code**

- **Snapshot-precise buffer clear over space-wide delete**: Clearing only the rows whose `(docId, updatedAt)` pair matches the snapshot taken at flush start means a lock-free edit that arrives while a flush is in progress is never silently dropped. A simpler space-wide delete would be faster but would destroy any edit written between the snapshot and the delete, which is unacceptable for a system with no per-edit locking.
- **Postgres table over Redis queue**: The personal-vault path used a Redis pending queue for in-flight edits. Switching to a Postgres table makes the buffer durable across restarts without any extra recovery logic — the scheduler simply re-reads `doc_edits` on startup and re-arms timers. Redis is still used for the push-exclusive lock, but the content itself lives in the database where it is safe from eviction.
- **`updatedAt` as the debounce clock**: Rather than storing a separate "last edit time" field, the standard Sequelize `updatedAt` timestamp serves as the idle-window anchor. This keeps the schema minimal and means the snapshot key is always available without an extra column.

**✅ What Was Implemented**

- Introduced the `doc_edits` table and its full data-access layer (`backend/src/model/DocEdits.ts`, `backend/src/dao/DocEditsDao.ts`). The table holds one row per document with the buffered content, a list of all editors in the window (for commit co-authorship), and an `updatedAt` timestamp that drives the idle debounce. The DAO's `upsert` merges new editors into the existing co-author list without duplicating them, and `deleteCommitted` removes only rows whose `(docId, updatedAt)` snapshot still matches — rows edited mid-flush are left for the next cycle.
- Added the Phase 1 database migration (`2026-06-02-0000-git-backed-spaces-ownership-and-doc-edits.ts`) that adds `ownership_class`, `git_repo`, and `git_root_path` columns to the `spaces` table and creates the `doc_edits` table with its index. The migration also backfills existing personal-vault spaces with `ownership_class='jolli'` and their repo binding so they are correctly routed once the new factory discriminator goes live.
- Wired `DocEditsDao` into the central `Database` interface and mock (`Database.ts`, `Database.mock.ts`) so every downstream service and test can access it through the standard tenant context.

**📁 FILES**
- `backend/src/model/DocEdits.ts`
- `backend/src/dao/DocEditsDao.ts`
- `backend/src/dao/migrations/2026-06-02-0000-git-backed-spaces-ownership-and-doc-edits.ts`
- `backend/src/core/Database.ts`
- `backend/src/core/Database.mock.ts`

### 02 · Flush scheduler that debounces git commits after 30 minutes of editing idle time `feature`

**⚡ Why This Change**

Once edits are buffered in the database, the system needed a mechanism to coalesce them into a single git commit after the editor goes idle, survive server restarts without losing pending edits, and handle concurrent flush attempts safely.

**💡 Decisions Behind the Code**

- **Reuse the personal-vault push engine rather than writing a new one**: The `VaultWriteFlusher` helpers (`buildChangeSet`, `chunkChanges`, `pushChunkWithRetry`) already handle stale-parent retries, chunking large commits, and collision detection. Duplicating that logic for Company/JM spaces would create two diverging code paths for the same git push mechanics. The flusher only differs in its source (Postgres buffer vs. Redis queue) and lock strategy.
- **Stateless orphan reconcile on every flush**: Instead of tracking each rename or delete as a discrete event, the flusher computes orphans by diffing the alive `docs` tree against the committed mirror tree on every flush. This is idempotent and requires no per-operation bookkeeping — a missed event or a restart cannot leave the git tree permanently out of sync. The cost is an extra mirror listing per flush, which is acceptable given flush frequency.
- **Single Redis NX lock instead of the vault's sync-lock store**: The personal-vault uses a two-party lock (plugin vs. web) to prevent device sync from colliding with web edits. Company/JM spaces have no device plugin, so a simpler exclusive lock per space slug is sufficient and avoids importing the vault-specific lock infrastructure.

**✅ What Was Implemented**

- Created `SpaceFlushScheduler` (`backend/src/services/space-content/SpaceFlushScheduler.ts`), a per-process debounce registry keyed by space slug. Each call to `scheduleFlush` resets a 30-minute timer; when the timer fires it calls `flushGitBackedSpace`. Re-arms that arrive while a flush is in progress are queued and trigger a new debounce cycle after the flush completes. Exponential back-off (up to 4 minutes, capped at 5 retries) handles transient push failures; lock-busy results retry after 10 seconds.
- Created `GitBackedSpaceFlusher` (`backend/src/services/space-content/GitBackedSpaceFlusher.ts`), which holds the exclusive per-space Redis lock, snapshots the `doc_edits` buffer, reconciles orphaned paths (renamed/deleted docs whose old git paths must be removed), emits `.jolli-folder` placeholder mutations for empty leaf folders, and delegates the actual push to the shared `VaultWriteFlusher` engine. The snapshot-precise `deleteCommitted` call runs only for paths that actually landed in a commit chunk.

**📁 FILES**
- `backend/src/services/space-content/SpaceFlushScheduler.ts`
- `backend/src/services/space-content/GitBackedSpaceFlusher.ts`

### 03 · Git-backed content provider for Company and JolliMemory spaces `feature`

**⚡ Why This Change**

With the buffer and flush infrastructure in place, the team needed a content provider that routes reads through the git mirror (with the edit buffer as an overlay) and routes writes to the buffer rather than directly to the database, matching the behavior of the personal-vault provider but for shared spaces.

**💡 Decisions Behind the Code**

- **Buffer rename/move content rather than committing immediately**: The design considered committing renames as immediate git operations (a `git mv` commit). Instead, renames update the database path and re-buffer the document's content at the new path, letting the normal 30-minute flush handle the git side. This avoids a separate commit path for structural changes and keeps the flush as the single write mechanism, at the cost of a brief window where the git tree and the database path are out of sync (resolved on the next flush).
- **Join `docs.id` and `sort_order` by path rather than storing them in git**: Git files carry no document id or sort order. Rather than embedding metadata in file content (which would produce commits with no real content change), the provider joins the mirror tree against the `docs` table by path on every read. This keeps git files clean and makes reordering a pure database operation with no git history pollution.
- **Flag-gated dual-discriminator routing during transition**: The factory checks `ownership_class` only when `GIT_BACKED_SPACES_ENABLED` is true, and falls back to the legacy `metadata.vault`/`backingType` discriminators otherwise. This means the new columns can be backfilled and the code can ship without changing any live routing until the flag is explicitly enabled per environment.

**✅ What Was Implemented**

- Implemented `GitBackedSpaceContentProvider` (`backend/src/services/space-content/GitBackedSpaceContentProvider.ts`), a full `SpaceContentProvider` implementation. Reads list the mirror tree, join stable `docs.id` and `sort_order` from the database by path, and overlay in-flight `doc_edits` rows so editors see their own unsaved changes immediately. Writes (create, update, delete) buffer into `doc_edits` and arm the flush scheduler; reorder and brain edits are pure database operations that never touch git. Rename and move capture the affected documents' current content before the path change and re-buffer it at the new path so the flush commits the correct content.
- Added `DocEditsOverlaySource` (`backend/src/services/space-content/DocEditsOverlaySource.ts`) to translate `doc_edits` rows into the `VaultMutation` format consumed by the existing mirror overlay logic, and `VaultDocMapping` (`backend/src/services/space-content/VaultDocMapping.ts`) to share the mirror-row-to-`Doc` conversion between the personal-vault and Company/JM providers.
- Wired the provider into `SpaceContentProviderFactory` behind the `GIT_BACKED_SPACES_ENABLED` flag: non-personal spaces with `ownership_class='jolli'` are routed to the new provider when the flag is on; all other spaces fall through to the existing discriminators unchanged.

**📋 Future Enhancements**

- `updateDescendantPathsByPrefix` is not yet implemented and throws; needed for bulk folder renames.
- `deleteAllDocs` is not yet implemented; needed for space deletion.
- Change detection (`getChangedArticles`) currently marks every article as updated on every call; commit-sha drift to only rebuild when HEAD advances is a follow-up optimization.
- Full restore from a frozen blob sha (re-materializing deleted content from git history) is deferred to Phase 3b.

**📁 FILES**
- `backend/src/services/space-content/GitBackedSpaceContentProvider.ts`
- `backend/src/services/space-content/DocEditsOverlaySource.ts`
- `backend/src/services/space-content/VaultDocMapping.ts`
- `backend/src/services/space-content/SpaceContentProviderFactory.ts`

### 04 · Migration service that converts existing spaces to git-backed storage `feature`

**⚡ Why This Change**

The team needed a way to take an existing Company or JolliMemory space whose content lives in the database and move it to a git repository, exporting all published documents as markdown files in a single baseline commit before stamping the space as git-backed.

**💡 Decisions Behind the Code**

- **Stamp the binding last, after verifying the mirror**: The `ownership_class` column is written only after the baseline commit is confirmed present on the mirror. Writing it earlier would cause the factory to route the space to the git provider before any content is accessible, producing read errors for users. The space remains database-routed until the migration is fully verified.
- **Keep `docs.content` intact during migration**: The column is set to empty only at the final cutover (Phase 8 column drop), not during per-space migration. This preserves a rollback path: if the git provider has a problem, the flag can be turned off and the space reverts to database routing with its content still in place.
- **No frontmatter doc id in serialized files**: Documents are exported without embedding their `docs.id` in the file. Writing the id would require a second commit (a metadata-only change with no real content) immediately after the baseline, violating the project-wide rule against commits with no content change. Identity is maintained purely through the `docs` table and the path-based join.

**✅ What Was Implemented**

- Created `SpaceGitMigrationService` (`backend/src/services/SpaceGitMigrationService.ts`) with a single `migrateSpaceToGit` function. It provisions a GitHub repo via the existing provisioning service, serializes all alive published documents to markdown blobs (using `VaultDocSerializer`), pushes a baseline commit, verifies the commit landed on the mirror, normalizes `docs.path` entries to their canonical `.md` git paths, and finally stamps `ownership_class='jolli'` plus the repo binding on the space row. The function is idempotent — spaces already carrying `ownership_class` are returned immediately as a no-op.
- Created `VaultDocSerializer` (`backend/src/services/space-content/VaultDocSerializer.ts`) with `gitPathForDoc` (adds `.md`/`.mdx` extension when absent) and `serializeDocToBlob` (wraps content in minimal YAML frontmatter when a title is present, skips folders). These are shared by the migration and will be reused by the flush path.
- Integrated the migration into `SpaceRouter.ts` so that a space created with `backing: { kind: "jolli" }` triggers `migrateSpaceToGit` immediately after the space row is committed, returning a `502` with the space id if provisioning fails so the caller can retry or clean up.

**📁 FILES**
- `backend/src/services/SpaceGitMigrationService.ts`
- `backend/src/services/space-content/VaultDocSerializer.ts`
- `backend/src/router/SpaceRouter.ts`
- `backend/src/services/JolliVaultProvisioningService.ts`

### 05 · Git-to-database reconciliation for externally pushed commits `feature`

**⚡ Why This Change**

When an Agent job or other external process pushes commits directly to a space's repository, the `docs` table needs to be updated to reflect new files, renames, and deletions — without the system having initiated those changes itself.

**💡 Decisions Behind the Code**

The planner and executor are kept as separate pure functions so the same diff-to-ops mapping can be tested in isolation and reused by the read-path enrichment, the migration baseline, and the push webhook handler without any of those callers needing to know about the others. Copies (`C` status) are treated as new documents at the destination path rather than as renames, accepting that the source document's id is not inherited — this matches the git semantic (a copy is a new file) and avoids ambiguity about which row "owns" the content.

**✅ What Was Implemented**

- Created `SpaceGitReconcile` (`backend/src/services/space-content/SpaceGitReconcile.ts`) with a pure `planReconcileOps` function that maps a `git diff --name-status -M` result to typed operations (`insert`, `updatePath`, `softDelete`) and an `applyReconcileOps` executor that applies them to the `docs` table idempotently. Additions mint a new `docs` row at the exact git path; renames move the existing row's path while preserving its id (keeping URLs and comments intact); deletions soft-delete the row.

**📁 FILES**
- `backend/src/services/space-content/SpaceGitReconcile.ts`

### 06 · Hybrid search combining git content grep and in-flight edit scanning `feature`

**⚡ Why This Change**

Git-backed spaces have no full-text search index in the database, so the team needed a search strategy that covers both committed content (in the git mirror) and edits that have not yet been flushed to git.

**💡 Decisions Behind the Code**

The team explicitly chose this hybrid approach as an interim solution, accepting its limitations (no relevance ranking, no stemming, CJK matches only by byte substring) over the complexity of maintaining a separate full-text index or vector store. The upgrade path to RAG or semantic search is preserved — the service boundary is narrow enough that the implementation can be swapped without changing callers.

**✅ What Was Implemented**

Created `SpaceSearchService` (`backend/src/services/SpaceSearchService.ts`) with a `searchGitBackedSpace` function. It runs `git grep` over the mirror at the current HEAD commit to find matching file paths in committed content, then does a substring scan of the `doc_edits` buffer for in-flight edits. Results from both sources are merged and deduped by document id; a buffered edit's match supersedes the committed match for the same document. Title matches are checked against the mirror row list regardless of source. Content snippets are available for draft matches (the full text is in memory) but not for committed-only matches (grep returns paths, not bodies).

**📋 Future Enhancements**

- RAG / vector search upgrade when git grep quality or latency becomes insufficient at scale.

**📁 FILES**
- `backend/src/services/SpaceSearchService.ts`

### 07 · Access control gate that validates repo binding before any git operation `security`

**⚡ Why This Change**

Every git operation on a space's repository needs to verify that the caller has permission, that the space is actually git-backed, and that the repo path used comes from the stored binding rather than from request input — to prevent cross-tenant access and path traversal.

**💡 Decisions Behind the Code**

The mirror path and repo name are always derived from the persisted `git_repo` binding, never from any field in the incoming request. This is the single structural guarantee against path traversal: even if a caller supplies a crafted space id, the worst outcome is accessing a space they have permission for — the git path itself cannot be influenced by request data.

**✅ What Was Implemented**

Created `SpaceRepoAccess` (`backend/src/services/space-content/SpaceRepoAccess.ts`) with a `resolveSpaceRepoAccess` function that checks space existence, verifies `ownership_class` is set and `git_repo` is bound, enforces `articles.view` or `articles.edit` permission depending on the requested mode, mints a repo-scoped installation token, and derives the on-disk mirror path from the validated binding. All four failure modes (`not_found`, `not_git_backed`, `forbidden`, `no_token`) are typed discriminated union results rather than thrown exceptions.

**📁 FILES**
- `backend/src/services/space-content/SpaceRepoAccess.ts`

---

*Generated by Jolli Memory · June 11, 2026 at 9:06 AM*