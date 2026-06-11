---
commitHash: 762b04c7f3db43e52fe0a2c420fcf9bf78973f76
branch: wt/JOLLI-1597
author: foster.han
date: 2026-06-04T02:28:57.000Z
type: commit
commitType: amend
---
# Part of JOLLI-1597: Optimize git-backing read path and expand test coverage

- **Commit:** `762b04c7f3db43e52fe0a2c420fcf9bf78973f76`
- **Branch:** `wt/JOLLI-1597`
- **Author:** foster.han
- **Date:** June 4, 2026 at 3:02 PM
- **Duration:** 2 days (Jun 3, 2026 — Jun 4, 2026)
- **Changes:** 113 files changed, +18059 insertions, −4304 deletions
- **Conversations:** 81 turns

---

## Quick recap

Several long-standing performance bottlenecks in the git-backed space read path were addressed in this batch of work. Previously, opening a document tree, reading a single article, or triggering a search caused the server to load every file in the repository into memory — spawning one subprocess per file. The provider now separates metadata-only operations (tree listing, single-document reads, creates, deletes) from content-loading operations (search, site generation), so the common cases pay only for a single directory listing. When content is genuinely needed, a single batch process reads all blobs at once rather than forking once per file, and chunking keeps peak memory bounded on large repositories. A secondary O(n²) cost in building the document tree — scanning the full file list to find each node's parent — was replaced with a pre-built lookup table.

The commit and publish scan jobs, which ran on a fixed schedule and unconditionally inserted new queue entries on every cycle, were given a coalescing mechanism. Repeat enqueues for the same document or space now fold onto an existing waiting entry rather than stacking duplicates. The coalescing targets only entries that have not yet started, preserving the guarantee that a follow-up edit queued while a job is already running will still be processed. The commit scan's per-space database fan-out was also collapsed into a single filtered query, eliminating the O(spaces) round-trip cost that previously ran every minute.

The grouped sources endpoint, used by the Storage settings page, previously loaded all source types and all space bindings before filtering down to the one app type the page actually needed. It now skips irrelevant source groups entirely and resolves space bindings in a single bulk query rather than one query per source. Git history pagination was similarly improved: viewing a later page of a document's commit history now issues one git command with a native offset rather than replaying the full history walk once per preceding page.

The git-backing setup flow was redesigned from a synchronous, request-blocking operation into an asynchronous job-driven process. When a user connects a space to a Git repository, the API now immediately persists the configuration, writes a "queued" status marker under a database row lock, enqueues a background clone job, and returns a 202 response. The space becomes available for use without waiting for the clone to complete. A new conflict guard prevents two concurrent setup requests from both proceeding, and a 409 response is returned if a clone is already in progress.

Error handling during the clone job was also overhauled. Previously, clone failures were persisted to the database as an error state with the full error message attached. The new approach logs the full failure reason server-side and publishes only a generic "failed" event to the UI, keeping error details out of the database. The in-flight status marker is rolled back on failure so the setup button becomes available again without manual intervention.

Multi-GitHub-App support was wired into the integration access-check and webhook handling paths. Handlers now resolve the GitHub App by its numeric identifier before processing, and the installation uniqueness constraint was extended to include the App ID — allowing the same organisation to have installations under different Apps. The repository-listing utility was updated to route through a shared gateway abstraction rather than making direct HTTP calls, and the corresponding tests were simplified to stub at the gateway boundary rather than choreographing multi-step fetch sequences.

This batch of commits delivered a comprehensive test suite for the git-backing write path, covering the full lifecycle from cron scan jobs through commit and publish workers to the remote cleanup and conflict resolution layers. The scan job tests verify that spaces are correctly filtered by backing type, in-flight update status, and retry exhaustion, and that the idle-cutoff timestamp is derived accurately from configuration. Tenant database routing is also confirmed, ensuring multi-tenant deployments use the correct data source.

The writeback worker tests are the most substantial addition, with nearly a thousand lines covering the commit worker's three-way merge logic, delete handling, and binding-switch detection, alongside the publish worker's PR creation, force-with-lease push, rebase-with-conflict-resolution flow, lock-loss detection, and Mercure event emission. These tests use a shared hoisted mock pattern that keeps the large collaborator surface manageable while giving deterministic, fast signal on every branch.

The conflict resolver tests were also significantly expanded to cover the multi-round loop mode, AI merge rejection guards, and all Tier 3 policy branches. Each AI sanity check — conflict markers in output, length bounds, JSON validity — is tested in isolation, making it straightforward to diagnose which guard fires when an AI-assisted merge is unexpectedly rejected in a live environment.

The developer added a comprehensive test suite for the Storage Settings page introduced by the JOLLI-1597 git-backing feature. This page, at over 1,200 lines with no prior test coverage, is the primary interface through which users connect a space to a GitHub repository, monitor synchronization health, and switch between repositories. The new tests cover every meaningful state the page can reach: the initial connection flow, all five distinct save-error conditions, the repository-switch workflow, health status banners, and the developer force-sync tool. Two smaller companion test files were also added for the JSON editor component and the auto-save hook that the page depends on.

The remaining test additions in this commit cover backend infrastructure that the git-backing feature relies on: the Space metadata validator (ensuring that repository configuration, in-progress update state, and pending switch state are all validated correctly before being persisted), the grouped-sources endpoint (which now supports multiple GitHub App installations and must correctly tag which installation belongs to the git-backing app), the Space router's new configuration endpoints (including all source-validation error paths and the repository-switch workflow), and the GitHub API rate limiter (brought to full branch coverage given its role in preventing the backend from exceeding GitHub's request limits).

Several correctness bugs in the git-backing feature were fixed in this batch of work. The most significant addressed a scenario where switching a space from one repository to another could silently carry over uncommitted edits and deletions from the old repository, potentially hiding or deleting files in the new one. The fix purges only the git-specific pending changes as part of the atomic repository swap, leaving all other content in the space untouched. As a complementary safeguard, the repository picker in the Storage Settings page is now locked once a space is already bound to a repository, making the dangerous switch action unreachable from the interface until a fully safe implementation is built.

Two additional correctness fixes landed alongside these. The site article generation path previously had no restriction on file type, meaning JSON configuration files and binary assets like images could appear in the article list passed to site generation. A shared filter now ensures only editable markdown files qualify as publishable articles, applied consistently across both the generation and listing paths. Separately, deleting a git-backed file that had never been edited involved two database operations — creating a placeholder and then soft-deleting it — where only the second participated in the caller's transaction. Both operations now run atomically together.

The test infrastructure for the Storage Settings page was also repaired. The test worker was hanging indefinitely and reporting zero coverage due to an async render loop triggered by a mock that returned a new object on every render call. Stabilizing the mock reference resolved the hang and allowed the full test suite to run cleanly.

Several correctness problems in the git-backing read path were identified and fixed. The most disruptive was a file-tree bug where staging the deletion of a JSON document caused it to vanish from the editable document list and then immediately reappear as a locked, unclickable ghost node — impossible to dismiss until the deletion was committed to git. The fix corrected a long-standing mismatch in how the tree builder classified file types: it had been treating "not markdown" as a proxy for "not editable," but JSON had since become an editable type, so deleted JSON files fell through the gap and were re-synthesized from the underlying repository as read-only entries.

A related gap in search was also closed. Searching a git-backed space could return image or binary filenames as results, and clicking one bypassed the protection the file tree enforces on those same nodes. Search results now exclude all read-only virtual entries, aligning the search panel's behavior with the tree's own click guard.

The default file coverage applied when no explicit filter is provided was unified across the product. The Storage Settings panel and the internal indexer both defaulted to markdown and JSON, but a direct API call without a filter silently fell back to markdown only, stripping JSON editing from any space configured that way. A single shared definition of the default now drives all three locations.

The repository picker in Storage Settings was locked for spaces that are already connected to a repository. Switching repositories had been deliberately put on hold, but the picker remained active, creating a path that would have carried uncommitted staged documents from the old repository into the new one. The picker is now disabled for bound spaces, and the test infrastructure was updated to catch any future regression that accidentally re-enables it.

---

## Source Commits (2)
- `5f52a747` Part of JOLLI-1597: Add tests for git-backing Space, routers, indexer, and frontend components  _(+6755 −6 · 15 turns · Jun 4, 2026)_
- `61a7784c` Part of JOLLI-1597: Optimize git-backing read path with bulk queries and offset paging  _(+2038 −2483 · 18 turns · Jun 3, 2026)_

---

## Summaries (43)

### 01 · Git-backed read path optimized with bulk blob reads and metadata-only loading `performance`

**⚡ Why This Change**

Opening a document tree, reading a single article, searching, or creating content in a git-backed space was slow because every operation loaded the entire repository into memory — reading every file's content even when only the folder structure was needed.

**💡 Decisions Behind the Code**

- **Metadata vs. content split**: The most impactful operations (tree open, single-doc read, create, delete) never needed file content at all — only the tree shape. Keeping a separate content-loading path for the operations that genuinely need it (search, site generation) avoids the all-or-nothing cost without changing any external behavior. The alternative of caching the full tree by commit SHA was considered but deferred due to invalidation complexity.
- **Batch blob reading with chunking**: A single `git cat-file --batch` process eliminates the unbounded fork-per-file pattern, but naively buffering the entire repository's markdown output in one process risks exceeding memory limits on large repos. Chunking at 200 files per call with a generous per-call buffer keeps the subprocess count low (from N to ⌈N/200⌉) while bounding peak memory use.
- **Opt-in title derivation**: Git-backed spaces always relabeled tree nodes with the raw filename, making the full markdown parse in `buildGitSpaceDocRows` pure waste. Adding a flag rather than a separate builder function kept the change minimal and preserved the Personal Vault's existing title-from-content behavior without forking the shared indexer logic.

**✅ What Was Implemented**

- `GitBackingWriteAwareContentProvider` was split into two loading paths: a metadata-only path (using a single `git ls-tree` call) now serves tree listing, single-document reads, creates, and deletes, while the full content-loading path is reserved for search and site generation. The `loadRowsForDocumentRead` method was renamed `loadRowMetadata` to reflect this intent.
- `readMirrorEditableFiles` in the same provider was rewritten to use a new `readBackingBlobs` function in `GitBackingMirror.ts`, which issues a single `git cat-file --batch` process for the entire editable file set rather than spawning one `git show` subprocess per file. The batch reader processes files in chunks of 200 with a 256 MB buffer to keep memory bounded on large repositories.
- The O(n²) parent-lookup in `rowToDoc` was replaced with a pre-built `path → id` map (`buildIdByPath`), and `buildGitSpaceDocRows` in `GitSpaceIndexer.ts` gained a `deriveTitleFromContent` option so git-backed spaces skip parsing every markdown body for a title that was immediately overwritten with the filename anyway.

**📋 Future Enhancements**

- SHA-based caching of the row list (invalidated when the work-branch tip changes) was identified as a further optimization but deferred due to invalidation risk.
- The publish scan (#4 from the performance audit) was deliberately left unchanged: event-driven publish after a successful commit requires threading a scheduler into the worker, and a naive local-flag prefilter risks missing publishes. Deferred for a dedicated follow-up.

**📁 FILES**
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`
- `backend/src/util/GitBackingMirror.ts`
- `backend/src/services/GitSpaceIndexer.ts`
- `backend/src/services/space-content/SpaceContentProviderFactory.ts`

### 02 · Keyed job queue deduplication prevents scan-driven entry pile-up `performance`

**⚡ Why This Change**

The commit and publish scan jobs ran on a cron schedule and unconditionally inserted a new queue entry every time they fired, even when an identical entry was already waiting. Under slow workers or rate-limiting, the same document or space could accumulate many redundant queued entries, bloating the database and causing repeated no-op processing.

**💡 Decisions Behind the Code**

- **Queued-only coalescing, not active**: Coalescing onto an `active` (already running) entry would risk a follow-up edit being silently absorbed into a job that has already read its inputs and won't see the new change. Limiting coalescing to `queued` entries preserves the invariant of at most one active and one queued entry per lane, eliminating duplicate bloat without losing any work.
- **Opt-in flag rather than universal behavior**: The merge queue and similar lanes enqueue distinct units of work with per-request parameters — blanket deduplication would silently drop requests there. Making coalescing opt-in keeps the queue generic and lets each caller declare its own semantics explicitly.

**✅ What Was Implemented**

- `KeyedJobQueueDao` gained a `findQueuedEntry` method that looks up the oldest existing entry in `queued` status (not `active`) for a given queue type, queue ID, and job name. The DAO interface, implementation, and mock helper were all updated.
- `KeyedJobQueueService.enqueueKeyedJobRequest` gained an opt-in `coalescePending` flag. When set, it checks for an existing queued entry before inserting and returns the existing one if found, skipping the insert entirely. The flag is deliberately opt-in to avoid silently dropping distinct work items in queues like the changeset merge lane where each enqueue carries unique parameters.
- All four git-backing enqueue call sites (commit scan, publish scan, and two force-sync paths in the space router) were updated to pass `coalescePending: true`.

**📁 FILES**
- `backend/src/dao/KeyedJobQueueDao.ts`
- `backend/src/services/KeyedJobQueueService.ts`
- `backend/src/jobs/GitBackingCommitScanJobs.ts`
- `backend/src/router/SpaceRouter.ts`

### 03 · Commit scan query pushed into the database to eliminate per-space round-trips `performance`

**⚡ Why This Change**

The git-backing commit scan ran every minute and issued one database query per space to list all documents, then filtered the results in application code. In tenants with many git-backed spaces this produced significant database read amplification on every scan cycle.

**💡 Decisions Behind the Code**

Pushing the filter into SQL rather than adding a DAO-level query-builder abstraction was chosen for directness: the JSONB containment operator (`@>`) is indexable in PostgreSQL and expresses the `source.type = 'git'` condition precisely, matching what the application-level filter was doing. A separate indexed column for source type was considered but would require a migration and schema change for a filter that is already expressible against the existing JSONB column.

**✅ What Was Implemented**

`DocDao` gained a `listIdleGitBackedDocs` method that expresses the full filter — git source type, non-folder, updated before the idle cutoff, across all supplied space IDs — as a single indexed SQL query using a JSONB containment operator. Soft-deleted rows are intentionally included so the commit worker can issue the corresponding file removal. `GitBackingCommitScanJobs` was updated to call this method once with all ready space IDs rather than looping over spaces with individual queries. `UserScopedDocDao` received the required interface stub that throws, consistent with its pattern of rejecting cross-space bulk operations.

**📁 FILES**
- `backend/src/dao/DocDao.ts`
- `backend/src/jobs/GitBackingCommitScanJobs.ts`
- `backend/src/dao/UserScopedDocDao.ts`

### 04 · Grouped sources endpoint skips irrelevant data when filtering by app type `performance`

**⚡ Why This Change**

The Storage settings page requested only git-backing sources, but the underlying endpoint loaded all installations, integrations, sources, and space bindings regardless of the filter, then discarded the public-GitHub and static-file groups at the very end. It also queried space bindings one source at a time in parallel.

**💡 Decisions Behind the Code**

- **Early filter before GitHub API calls**: The previous design built all groups and filtered at the response layer, meaning GitHub API quota was spent on installations that would never appear in the response. Moving the filter before the live-status probe avoids this cost entirely for the common Storage-page case.
- **Bulk binding query**: The per-source `Promise.all` pattern issued O(sources) database round-trips. A single `sourceId IN (...)` query with application-side grouping reduces this to one round-trip regardless of how many sources exist, with no change to the response shape.

**✅ What Was Implemented**

- `buildGitHubSourceGroups` in `SourceRouter.ts` now accepts an optional app-kind filter and skips installations belonging to other app types before probing live GitHub status, avoiding unnecessary GitHub API calls for installations whose results would be discarded.
- `buildGroupedSourcesResponse` skips constructing the public-GitHub and static-file groups entirely when the caller requests only git-backing sources.
- `buildSourceSpaceMap` was rewritten to use a new `SourceDao.listSpacesForSources` bulk method that resolves all source-to-space bindings in a single `IN` query grouped by source ID, replacing the previous per-source fan-out.

**📁 FILES**
- `backend/src/router/SourceRouter.ts`
- `backend/src/dao/SourceDao.ts`

### 05 · Git history deep pagination replaced with single offset-based query `performance`

**⚡ Why This Change**

Viewing later pages of a document's git history required the server to replay the entire history walk once per preceding page — fetching page 5 meant running the underlying git command five times, making deep pagination linearly more expensive with page number.

**💡 Decisions Behind the Code**

Using git's built-in `--skip` flag rather than cursor-based pagination was chosen for backward compatibility with the existing page-number API surface. A cursor approach (passing the last-seen commit SHA as a `before` parameter) would be more efficient for very deep history but would require a frontend change to adopt. The `--skip` approach delivers the single-subprocess benefit with no client-side changes, at the cost of git still walking the skipped commits internally — acceptable for the typical page depths seen in practice.

**✅ What Was Implemented**

`DocHistoryRouter.ts` was updated to compute the offset as `(page - 1) × pageSize` and pass it directly to `listCommits` as a `skip` parameter rather than looping through prior pages. Both `listBackingCommits` in `GitBackingMirror.ts` and `listMirrorCommits` in `JolliVaultGitMirror.ts` were updated to accept and forward an optional `skip` value, which maps to git's native `--skip` flag. The reader interface was updated to include the new parameter.

**📁 FILES**
- `backend/src/router/DocHistoryRouter.ts`
- `backend/src/util/GitBackingMirror.ts`
- `backend/src/util/JolliVaultGitMirror.ts`

### 06 · Git-backing setup made asynchronous with job-based clone flow `feature`

**⚡ Why This Change**

The previous approach to connecting a space to a Git repository was synchronous: the API request would probe the repo, index it, and only return once everything was done. This was fragile and slow, and the team wanted to move to a queued, job-driven model.

**💡 Decisions Behind the Code**

- **Async over synchronous setup**: Moving to a job-queued clone avoids holding an HTTP connection open during a potentially long git clone operation. The trade-off is that callers must poll or listen for a status event rather than getting a synchronous result, but this is safer under load and allows retries without re-submitting the full request.
- **Scheme A error handling (rollback marker, no DB error state)**: Persisting error details to the database was dropped in favour of logging the full reason server-side and publishing only a generic `failed` event to the UI. This keeps sensitive error messages out of the database and simplifies the client, at the cost of requiring operators to check logs for root-cause details.
- **Row-lock read-modify-write for metadata**: The in-flight marker is written under a `getSpaceForUpdate` row lock rather than a plain read-then-write. This prevents two concurrent requests from both seeing a clean state and both proceeding to enqueue a clone, at the cost of slightly more complex mock setup in tests.

**✅ What Was Implemented**

- `SpaceRouter.test.ts` was substantially rewritten to match the new async contract for `PUT /spaces/:id/git-backed`. The route now upserts the backing configuration, writes a `queued` marker under a row lock, enqueues a clone job, and returns HTTP 202 — no synchronous probe or index. Tests for the old synchronous probe/index/idempotency path were replaced with tests for the new 202 response, the `GIT_BACKING_UPDATE_IN_PROGRESS` 409 conflict guard, and the `SOURCE_NOT_GITHUB_APP` 400 validation.
- The `SpaceGitBackingUpdateJobs.test.ts` mock database was upgraded to track live metadata state across calls: `updateSpace` now mutates a shared `currentMetadata` variable, `getSpaceForUpdate` returns the current state, and a new `mergeMetadata` mock mirrors the real read-modify-write semantics. The `rebase flow` describe block was replaced entirely with a `switch flow` block covering the new repo-switch path.
- Failure handling expectations were updated to match the new "scheme A" error policy: on clone failure the job rolls back the in-flight marker (no `status:"error"` persisted to the DB), publishes a `failed` Mercure event, and rethrows — tests now assert on the rollback and the event rather than on a persisted error state.

**📁 FILES**
- `backend/src/router/SpaceRouter.test.ts`
- `backend/src/jobs/SpaceGitBackingUpdateJobs.test.ts`

### 07 · Multi-app GitHub support wired into integration and webhook handlers `feature`

**⚡ Why This Change**

The codebase was being extended to support multiple GitHub Apps simultaneously (one per purpose: core, git-backing, vault). Tests that exercised webhook handlers and integration access checks were failing because those handlers now resolve the GitHub App by its numeric ID before proceeding, and the test environment had no Apps configured.

**💡 Decisions Behind the Code**

- **Stub at the helper boundary, not at raw fetch**: The access-check test previously mocked three chained `fetch` calls in exact sequence. Stubbing `getRepositoriesForInstallation` instead makes the test resilient to internal transport changes and expresses intent more clearly — the test cares that the right installation was queried, not how the HTTP call was structured.
- **Module-level App resolver mock**: Rather than configuring the App lookup per-test, a single `vi.mock` at the top of each affected file returns a synthetic App for any numeric ID. This avoids repetitive per-test setup and ensures the "unknown app" short-circuit branch never fires accidentally during unrelated tests.

**✅ What Was Implemented**

- `GithubIntegrationTypeBehavior.test.ts` gained a module-level mock for `findGithubAppByAppId` and `getGitBackingGithubApp`, allowing webhook payloads carrying any numeric `app_id` to resolve to a synthetic test App. The access-check test was simplified: instead of choreographing three sequential raw `fetch` calls (JWT mint → token exchange → repo list), it now stubs `getRepositoriesForInstallation` directly and asserts that helper was called with the correct App ID and installation ID.
- `GitHubConnectProvider.test.ts` and `ConnectRouter.test.ts` were updated to include `appId` in installation creation/update assertions and to pass an extra `undefined` argument where the new optional transaction parameter was added to provider method signatures.
- `SpaceRouter.test.ts` gained a module-level mock for `getGitBackingGithubApp` returning a fixed App ID (555), and `listBackingsByRepo` was added to the backing DAO mock to satisfy the new "one git-backed space per repo" uniqueness check.

**📁 FILES**
- `backend/src/integrations/GithubIntegrationTypeBehavior.test.ts`
- `backend/src/connect/providers/GitHubConnectProvider.test.ts`
- `backend/src/connect/ConnectRouter.test.ts`
- `backend/src/router/GitHubAppRouter.test.ts`

### 08 · Bulk query and offset paging optimizations for git-backing read path `test`

**⚡ Why This Change**

The git-backing read path was making individual database queries per space or document, causing performance problems as the number of git-backed spaces and documents grew. The team needed to replace these with bulk queries and offset-based paging.

**💡 Decisions Behind the Code**

- **Test-first coverage for complex async workers**: The writeback workers involve multi-step lock-acquire, in-lock re-validation, git operations, and remote API calls — all of which interact in ways that are hard to verify through integration tests alone. Covering them with fine-grained unit tests using hoisted mocks gives fast, deterministic signal on each branch without requiring a live git server or GitHub API, at the cost of maintaining a large mock surface.
- **Hoisted mock pattern for shared database and service state**: Rather than constructing fresh mock objects per test, the worker tests use a single `mocks` object built with `vi.hoisted` and reset in `beforeEach`. This keeps the mock wiring readable and avoids the risk of stale state leaking between tests, though it requires every collaborator to be routed through the same mock holder rather than injected directly.
- **Loop-mode conflict resolver coverage via inline ConflictResolver stub**: The publish worker wires `resolvePath` and `listConflictedPaths` callbacks into the resolver at construction time. The test mock for `ConflictResolver` invokes those callbacks inside `resolveAll` so the closures are exercised under coverage, mirroring how the real resolver drives them during a multi-round rebase without requiring the full resolver implementation to run.

**✅ What Was Implemented**

This commit is a large test-coverage expansion accompanying the read-path optimization work. The diff shows new and expanded test files across the git-backing subsystem rather than production code changes, suggesting the production changes landed in a prior commit and this commit adds the corresponding test suite. Key test areas added:
- `GitBackingCommitScanJobs.test.ts` and `GitBackingPublishScanJobs.test.ts` were created from scratch, covering the cron scan jobs that enqueue commit and publish work items. Tests verify space filtering (skipping spaces with in-flight updates, exhausted retry counts, non-git-backing types), idle-cutoff date calculation from config, tenant context database routing, and the full enqueue-and-drain-trigger happy path.
- `GitBackingWritebackWorkers.test.ts` was created with 933 lines covering both `runQueuedGitBackingCommit` and `runQueuedGitBackingPublish`. The commit worker tests cover fast-path upserts, three-way content merges, delete handling, binding-switch detection inside the lock, and identity resolution. The publish worker tests cover PR creation, force-with-lease push, rebase-with-conflict-resolution, lock-loss detection, and Mercure event emission.
- `GitBackingCloneService.test.ts`, `GitBackingRemoteCleanupService.test.ts`, `GitBackingGateway.test.ts`, and `GitBackingMirror.test.ts` (expanded) were added or extended to cover access resolution, mirror clone/fetch/refresh lifecycle, PR label application, and gateway lazy initialization.

**📁 FILES**
- `backend/src/jobs/GitBackingCommitScanJobs.test.ts`
- `backend/src/jobs/GitBackingPublishScanJobs.test.ts`
- `backend/src/services/GitBackingWritebackWorkers.test.ts`
- `backend/src/services/GitBackingCloneService.test.ts`
- `backend/src/services/GitBackingRemoteCleanupService.test.ts`

### 09 · Conflict resolver loop mode and AI merge branch coverage `test`

**⚡ Why This Change**

The conflict resolver gained a multi-round loop mode and several new AI-merge validation branches, but these paths lacked test coverage. The team needed tests to verify the resolver correctly handles successive rebase rounds, AI fallback conditions, and policy edge cases.

**💡 Decisions Behind the Code**

- **Explicit max-rounds abort test**: The loop mode could theoretically run forever if conflicts are never resolved. The test verifies the resolver aborts after 50 rounds and sets `rebaseAdvanced: false`, confirming the safety valve works without requiring a real git repository.
- **AI rejection via sanity checks tested independently**: Rather than relying on end-to-end tests to catch hallucinated or malformed AI output, each rejection condition (conflict markers, length bounds, JSON validity) is tested in isolation. This makes it easy to diagnose which guard fired when an AI merge is unexpectedly rejected in production.

**✅ What Was Implemented**

- `ConflictResolver.test.ts` was substantially expanded with new describe blocks covering: the `listConflictedPaths` loop mode (multiple rebase rounds, continue-throws-but-new-conflicts, max-rounds abort), AI merge rejection conditions (conflict markers in output, merged text too short or too long, invalid JSON for JSON files), AI fallback when one side is null, and Tier 3 policy branches (`mine`, `prompt` with `viewDiff` loop, `showDiff` absent).
- `BackendAiMergeProvider.test.ts` was extended to cover `timeoutStagesMs` ladder behavior (single-stage abort, multi-stage retry-then-succeed), the `defaultTokenFactory` path, `resolveTimeoutStages` validation (empty array throws, legacy `timeoutMs`+`maxRetries` expansion), additional `isTransientError` SDK error name patterns, and the `createBackendAiMergeProvider` factory (returns null without API key, returns instance with key).
- `ConflictGitClient.test.ts` was created to exercise every method of the `ConflictGitClient` interface through a conformant mock implementation, ensuring the interface compiles and all stage values (1/2/3) are accepted.

**📁 FILES**
- `backend/src/services/git-merge/ConflictResolver.test.ts`
- `backend/src/services/git-merge/BackendAiMergeProvider.test.ts`
- `backend/src/services/git-merge/ConflictGitClient.test.ts`
- `backend/src/services/git-merge/GitMergeGitClient.test.ts`

### 10 · Add frontend tests for storage settings page, JSON editor, and auto-save hook `test`

**⚡ Why This Change**

The JOLLI-1597 refactor relocated git-backing configuration into a new Storage Settings page and introduced a JSON editor component and auto-save hook, none of which had any test coverage. The global frontend coverage threshold was failing as a result.

**💡 Decisions Behind the Code**

- **Typed fixture constants over inline literals**: The initial test draft used inline object literals for metadata fixtures, which produced 17 TypeScript errors because the `SpaceGitBackingMetadata` and related types require fields (`mirrorPath`, `workBranch`, `sourceId`, `branch`, `integrationId`) that were omitted. Extracting named constants with explicit type annotations catches these gaps at the constant definition site rather than at every usage, and makes future test additions less error-prone.
- **CodeMirror mock capturing the onChange callback directly**: The JSON editor wraps CodeMirror, which does not work in JSDOM. Rather than attempting to fire synthetic DOM events (which failed because CodeMirror's controlled-input model does not propagate native change events), the mock captures the `onChange` prop passed to the CodeMirror component and calls it directly in tests. This approach tests the component's response to editor changes without depending on CodeMirror's internal event handling.

**✅ What Was Implemented**

- Created `SpaceStorageSettings.test.tsx` with 32 test cases covering the full 1,277-line component: load and loading states, app-not-installed/installed/probe-fallback flows, the connect-to-install flow with reload-on-complete, repository refresh, first-time save and repository-switch save, all five save-error branches, status banners (syncing, switching, unhealthy, pending-publish), health verdicts (ok, access-revoked, repo-missing), the developer force-sync endpoint (success, failure, unwired), load errors (404, permission, generic), visibility-driven reload, viewer-disabled form state, and bound-space loader suppression. TypeScript errors from incomplete fixture shapes were fixed by extracting typed constants (`GIT_BACKING_META`, `UPDATE_SYNCING`, `UPDATE_ERROR`, `PENDING_SWITCH`) with all required fields.
- Created `useJsonAutoSave.test.ts` with 9 cases covering the hook's debounce behavior, dirty-state tracking, flush-on-unmount, and error handling. Created `JsonEditorPane.test.tsx` with 4 cases covering render, read-only mode, and the CodeMirror `onChange` callback (mocked to avoid JSDOM incompatibility with the editor's DOM requirements).

**📋 Future Enhancements**

The global frontend coverage threshold (96% lines/functions/statements, 92% branches) was still being verified at the end of the session -- full coverage runs were being killed by memory pressure (OOM) in the sandbox environment. The final pass/fail status of the threshold check was not confirmed.

**📁 FILES**
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.test.tsx`
- `frontend/src/hooks/useJsonAutoSave.test.ts`
- `frontend/src/ui/JsonEditorPane.test.tsx`

### 11 · Fix infinite render loop hanging test worker in storage settings tests `bugfix`

**⚡ Why This Change**

The storage settings test file caused the test runner to hang indefinitely, pegging a CPU core at 100% and consuming over a gigabyte of memory. The hang made coverage data impossible to collect, causing the file to report zero percent coverage.

**💡 Decisions Behind the Code**

- **Stable mock reference over per-render construction**: The real client context in production always provides a stable object reference, so the mock should mirror that contract. Constructing a fresh object on every render call is a common mock anti-pattern that only manifests as a hang when the component's effect dependency array includes the client — making the bug invisible in simpler components but catastrophic here.
- **Delete rather than update the switch test**: The test was asserting behavior that this branch deliberately removed (repo-switching is now hidden). Updating it to assert the locked state was considered, but the locked-state assertion was already covered by the new `repoSwitchLocked` logic and a separate test. Keeping a test for a removed feature would mislead future readers about what the component supports.

**✅ What Was Implemented**

- In `SpaceStorageSettings.test.tsx`, the `useClient()` mock was changed to return a single stable object reference shared across all renders, rather than constructing a new object on every call. The component's data-loading callback listed the client object in its dependency array, so a new object identity each render caused the mount effect to re-fire endlessly in an async loop that never triggered React's depth guard.
- Added `afterEach(cleanup)` to unmount component trees between tests, matching the convention already used by other heavy render tests in the codebase. Also fixed a timing race in the install-flow test where a click fired on a disabled placeholder button before the async probe settled.
- Deleted the "switch repo" test that exercised functionality intentionally removed in this branch (repo-switching on already-bound spaces is now locked).

**📁 FILES**
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.test.tsx`

### 12 · Hide repo-switching on already-bound spaces to prevent data corruption `ux`

**⚡ Why This Change**

Switching a space from one git repository to another while uncommitted edits existed could silently apply those edits — including deletions — to the new repository. The risk was identified as a correctness hazard that warranted blocking the feature until a safe implementation exists.

**💡 Decisions Behind the Code**

- **Lock at the UI layer rather than the backend**: The safest immediate fix was to make the dangerous action unreachable from the interface. A backend guard was considered but would require designing a proper error response and client-side handling. Locking the picker costs almost nothing and eliminates the risk entirely until a correct implementation is ready.
- **Preserve first-time binding**: The lock only activates once a repository is already bound, so the primary use case — connecting a new space to a repository for the first time — is completely unaffected. This avoids any regression for the common path while closing off the dangerous edge case.

**✅ What Was Implemented**

- In `SpaceStorageSettings.tsx`, introduced a `repoSwitchLocked` flag that is true whenever the space already has a git repository bound. When locked, the repository picker is rendered as disabled and read-only, preventing the user from selecting a different repository. The lock takes effect on first paint using the spaces context snapshot, leaving no window for a switch to slip through before backing details load.
- Added a detailed comment at the lock definition explaining the underlying data-corruption risk and pointing to the deferred issue, so future developers understand why the picker is intentionally restricted.

**📋 Future Enhancements**

Implement safe repo-switching: either block the switch when uncommitted edits exist and surface a clear error, or provide an explicit "discard pending edits and switch" confirmation flow. Until then the picker remains locked for already-bound spaces.

**📁 FILES**
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx`

### 13 · Fix old repository edits bleeding into new repository after a switch `bugfix`

**⚡ Why This Change**

When a space was re-pointed from one git repository to another, any uncommitted edits or deletions from the old repository remained in the database with no repository identifier. The content layer would then re-apply those stale changes against the new repository's file tree, potentially hiding files or issuing deletions that the user never intended.

**💡 Decisions Behind the Code**

- **Purge only git-staged rows, not all documents**: A space can hold documents from multiple sources simultaneously. Deleting everything would destroy unrelated work. The git-specific filter targets exactly the rows that carry no repository discriminator and would otherwise pollute the new repository, while leaving all other content intact.
- **Run inside the existing switch transaction**: Placing the purge inside the atomic swap transaction means either both the repository change and the cleanup succeed together, or neither does. A separate operation after the transaction would leave a window where the backing points to the new repository but stale rows still exist.

**✅ What Was Implemented**

- Added `deleteGitStagedDocsBySpaceId` to `DocDao` and its interface. The method hard-deletes only rows whose source type is git, leaving non-git documents (agent and changeset docs) untouched. It accepts an optional transaction parameter so the purge runs atomically with the backing swap.
- Wired the new method into the switch job in `SpaceGitBackingUpdateJobs.ts` so the purge executes inside the same database transaction as the repository upsert and metadata update.

**📁 FILES**
- `backend/src/dao/DocDao.ts`
- `backend/src/jobs/SpaceGitBackingUpdateJobs.ts`
- `backend/src/dao/UserScopedDocDao.ts`

### 14 · Fix site generation including JSON config files and binary assets as articles `bugfix`

**⚡ Why This Change**

The default file inclusion pattern for git-backed spaces included JSON files, and the article-building logic filtered only by document type without checking file extension or read-only status. This meant configuration files like site.json and non-text assets like images could appear in the article selection list and be passed to site generation.

**💡 Decisions Behind the Code**

- **Shared predicate over two separate filters**: Both the generation and listing paths previously had independent filter logic that could drift. A single named function makes the definition of "publishable article" explicit and ensures both entry points stay consistent as the codebase evolves.
- **Keep folders in the listing path only**: The article picker needs folder rows to render the tree structure, matching what the database-backed provider returns. The generation path has no use for folders and excludes them. Splitting the behavior by path rather than unifying on one rule preserves compatibility with the picker UI.

**✅ What Was Implemented**

- Added a shared `isArticleRow` predicate in `GitBackingWriteAwareContentProvider.ts` that requires a row to be an editable, non-read-only markdown file. Applied this predicate to both the site generation path (`buildArticleDocs`) and the article listing path (`listSiteArticles`), replacing the previous loose filter that only checked document type.
- The listing path retains folder rows (needed by the picker's tree structure) while dropping JSON, binary, and read-only virtual nodes. The generation path excludes folders entirely, matching the behavior of the database-backed provider.

**📁 FILES**
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

### 15 · Fix staged delete placeholder not rolling back atomically with its soft-delete `bugfix`

**⚡ Why This Change**

Deleting a git-backed file that had never been edited required creating a placeholder database row and then immediately soft-deleting it. The placeholder creation did not participate in the caller's transaction, so a rollback or failure after creation would leave a live orphan row that the content layer could mistake for a real edit.

**💡 Decisions Behind the Code**

The `createDoc` method already accepted an optional transaction parameter — the fix was simply threading through the value that was already available at the call site. No interface changes or new abstractions were needed, making this a minimal, low-risk correction to an existing atomicity gap.

**✅ What Was Implemented**

The `createDoc` call inside `stageDelete` in `GitBackingWriteAwareContentProvider.ts` was updated to pass the caller's transaction parameter. Both the placeholder creation and the subsequent soft-delete now live or roll back together under the same transaction.

**📁 FILES**
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

### 16 · Deleted JSON files reappearing as uneditable read-only tree nodes `bugfix`

**⚡ Why This Change**

When a user staged the deletion of a JSON file, the file disappeared from the editable document list but then reappeared in the file tree as a locked, unclickable node — making it impossible to truly remove the file from view until the deletion was committed to git.

**💡 Decisions Behind the Code**

- **Fix the conceptual mismatch rather than patch the symptom**: The underlying rule is "virtual rows cover non-editable files." Patching by threading deleted paths through to the overlay builder would have fixed the visible symptom but left JSON incorrectly classified as a virtual-row candidate. Correcting the filter to use the editable-extension check fixes the root cause and makes the code match its own documented intent, at no extra complexity cost.
- **Reuse the existing editable-extension helper**: A dedicated helper already encapsulates "is this file type editable?" for use elsewhere in the read path. Reusing it keeps the definition of "editable" in one place, so adding a new editable type in the future automatically propagates to the virtual-overlay filter without a separate change.

**✅ What Was Implemented**

- Fixed the root cause in `backend/src/services/GitSpaceIndexer.ts` by changing the virtual-overlay filter from "not a markdown file" to "not an editable file". JSON is an editable type alongside markdown, so the old filter incorrectly allowed deleted JSON files to be re-synthesized as read-only virtual nodes from the underlying git tree. The updated JSDoc was rewritten to reflect that the overlay covers non-editable files (images, PDFs, binaries) rather than non-markdown files.
- Added two regression tests: a unit test in `GitSpaceIndexer.test.ts` asserting that JSON files are never emitted as virtual rows even when absent from the editable row set, and an end-to-end test in `GitBackingWriteAwareContentProvider.test.ts` asserting that a staged-deleted JSON file is absent from the tree entirely — neither editable nor read-only virtual.

**📁 FILES**
- `backend/src/services/GitSpaceIndexer.ts`
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

### 17 · Search results including uneditable files that bypass tree click protection `bugfix`

**⚡ Why This Change**

Searching a git-backed space could surface image or binary files in results. Clicking one of those results bypassed the protection that the file tree enforces — the tree blocks selecting locked nodes, but the search panel had no equivalent guard, so users could attempt to open a file that has no editable content.

**💡 Decisions Behind the Code**

Filtering on the backend (in the search provider) rather than on the frontend (in the search results panel) was chosen because the read-only flag is authoritative on the server side and the fix keeps the contract in one place. A frontend-only guard would require every search UI surface to independently enforce the rule, and any new surface would silently inherit the vulnerability until patched.

**✅ What Was Implemented**

- Added a `!item.readOnly` filter to the search loop in `GitBackingWriteAwareContentProvider.ts` so read-only virtual nodes are excluded from search results entirely, with an inline comment explaining the contract alignment with the tree's own click guard.
- Added a regression test in `GitBackingWriteAwareContentProvider.test.ts` covering a space that includes a PNG file: the file's name matches the search query but the result set is empty, confirming virtual nodes are suppressed.

**📁 FILES**
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

### 18 · Default file-type coverage inconsistent between API and the rest of the product `bugfix`

**⚡ Why This Change**

The Storage Settings panel and the indexer both defaulted to covering markdown and JSON files when no explicit file filter was provided. However, calling the configuration API directly without specifying a filter silently fell back to markdown only, stripping JSON editing capability from any space configured that way.

**💡 Decisions Behind the Code**

- **Single source of truth for the default glob list**: Keeping the default defined in one place and importing it wherever a fallback is needed means the UI, the indexer, and the API all stay in sync automatically. The previous approach had the same list written out independently in multiple locations, so they had already drifted apart.
- **Spread the constant before passing it to the normalizer**: The shared constant is declared as a read-only array to prevent accidental mutation at the definition site. The call site that passes it to the normalizer spreads it into a fresh mutable copy, keeping the immutability guarantee intact without requiring the normalizer itself to be changed.

**✅ What Was Implemented**

- Extracted a named constant `DEFAULT_GIT_BACKING_INCLUDE_GLOBS` in `GitSpaceIndexer.ts` listing the canonical default globs (markdown and JSON), and updated the existing internal default inside the same file to reference it for consistency.
- Updated `SpaceRouter.ts` to use the shared constant as the fallback when the API request omits the include list, replacing the previous hardcoded markdown-only list. Added a comment explaining the alignment requirement with the UI defaults.
- Added a test in `SpaceRouter.test.ts` asserting that a configure request sent without an include list persists markdown-and-JSON coverage, and updated the router's test mock of the indexer module to export the new constant.

**📁 FILES**
- `backend/src/services/GitSpaceIndexer.ts`
- `backend/src/router/SpaceRouter.ts`

### 19 · Repo-switching UI left enabled despite the feature being intentionally deferred `ux`

**⚡ Why This Change**

The Storage Settings page still allowed users of already-connected spaces to pick a different repository, even though switching repositories had been deliberately put on hold. Switching would have carried uncommitted staged documents from the old repository into the new one, corrupting the space's document state.

**💡 Decisions Behind the Code**

- **Lock the picker in the UI rather than remove the underlying backend logic**: The backend switch workflow and its staged-document cleanup were retained as a defense-in-depth measure for direct API calls. Hiding the entry point in the UI prevents the accidental data-corruption path for normal users without discarding the server-side protection.
- **Test the disabled state explicitly**: The previous mock did not forward the disabled prop, so no existing test could catch a regression where the lock was accidentally removed. Making the mock honor disabled means future changes that inadvertently re-enable the picker will be caught immediately by the new test.

**✅ What Was Implemented**

- Added `repoSwitchLocked` logic to `SpaceStorageSettings.tsx` that disables the repository picker once a space is already bound to a git repository, with a comment marking the switch feature as deferred and directing users to create a new space to change repositories.
- Updated the Select mock in `SpaceStorageSettings.test.tsx` to honor the `disabled` prop (suppressing the change handler when disabled and exposing a data attribute for assertions), and added a focused test verifying that the picker is locked for a bound space and that selecting a different repository produces no save call and no unsaved-change indicator.

**📋 Future Enhancements**

Repo switching for already-bound spaces is explicitly deferred (JOLLI-1597). When the feature is implemented, the staged-document cleanup logic already present in the backend should be wired into the switch transaction, and the UI lock should be removed or replaced with a proper confirmation flow.

**📁 FILES**
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx`
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.test.tsx`

### 20 · Test suite aligned to intentional removal of server-side content validation `tech-debt`

**⚡ Why This Change**

A prior commit on this branch deliberately removed the server-side brain and article validation feature from the save path, but left all the associated tests behind. This caused widespread compile errors and runtime test failures across both the frontend and backend suites.

**💡 Decisions Behind the Code**

- **Delete tests, not restore the feature**: The validation removal was confirmed as intentional by examining the coordinated deletions across the store, hook, save adapter, and rendering layer in the same commit. Restoring the feature to make the tests pass would have reversed a deliberate product decision; deleting the orphaned tests was the correct alignment.
- **Opt-in coalescing over universal dedup in mocks**: Several inline test mocks for the keyed job queue needed the new `findQueuedEntry` method, but the method name went through a rename mid-session (`findPendingEntry` → `findQueuedEntry`) while both the AI and the developer were editing the same files concurrently. The final resolution required a fresh compiler run to establish ground truth rather than relying on IDE diagnostics, which were showing stale cached errors.

**✅ What Was Implemented**

- Frontend test files (`useArticleAutoSave.test.ts`, `ArticleEditorPane.test.tsx`, `ArticleEditorStore.test.ts`, `ArticleDraft.test.tsx`, `SaveAdapter.test.ts`, `BrainPanel.test.tsx`) had validation-only test cases and setup removed. The removals were confirmed against the production code to ensure no surviving test was weakened — the feature was fully absent from the store, hook, save adapter, and rendering layer.
- Backend orphan test files for the deleted `MdxValidation` and `DocContentValidator` modules were deleted. Tests referencing the retired `GitSpaceContentProvider` class and `gitSpaceDocDao` database property were updated to reflect the current provider routing and database shape.
- DAO mock helpers (`DocDao.mock.ts`, `SourceDao.mock.ts`, `KeyedJobQueueDao.mock.ts`) and inline test mocks across job, router, and service tests were updated to include newly required interface methods (`listIdleGitBackedDocs`, `listSpacesForSources`, `findQueuedEntry`, `mergeMetadata`) so the TypeScript compiler accepted them as valid implementations.

**📁 FILES**
- `backend/src/services/DocContentValidator.test.ts`
- `backend/src/util/MdxValidation.test.ts`
- `backend/src/dao/DocDao.mock.ts`
- `backend/src/dao/SourceDao.mock.ts`
- `backend/src/dao/KeyedJobQueueDao.mock.ts`

### 21 · Coverage added for all new performance optimization code paths `test`

**⚡ Why This Change**

The new bulk blob reader, idle-doc query, queued-entry lookup, offset pagination, and queue coalescing logic had no direct unit tests, leaving the coverage threshold at risk and the new paths unverified in isolation.

**💡 Decisions Behind the Code**

All new tests were written to verify behavior at the boundary of the new code rather than re-testing the underlying git or database libraries. For the batch blob reader, a byte-accurate stdin simulator was used so the offset-walk parser is exercised against real binary output rather than mocked return values — this catches off-by-one errors in the length-prefixed record parsing that a simple mock would miss.

**✅ What Was Implemented**

- `GitBackingMirror.test.ts` gained tests for `readBackingBlobs` covering multi-blob reads, missing-blob skipping, embedded-newline preservation, chunking across the 200-file boundary, and empty input. Tests for `listBackingCommits` with a `skip` offset were also added, including validation that negative values are rejected.
- `JolliVaultGitMirror.test.ts` received parallel `--skip` tests for `listMirrorCommits` covering offset paging, zero-skip omission, and negative-value rejection.
- `KeyedJobQueueDao.test.ts` and `KeyedJobQueueService.test.ts` received tests for `findQueuedEntry` (asserting `queued`-only status filtering and transaction forwarding) and for the `coalescePending` service branch (hit, miss, and flag-absent cases).
- `DocDao.test.ts` and `SourceDao.test.ts` received tests for `listIdleGitBackedDocs` (SQL filter assertions, empty-input short-circuit) and `listSpacesForSources` (single-query grouping, empty-input short-circuit).

**📁 FILES**
- `backend/src/util/GitBackingMirror.test.ts`
- `backend/src/util/JolliVaultGitMirror.test.ts`
- `backend/src/dao/KeyedJobQueueDao.test.ts`
- `backend/src/services/KeyedJobQueueService.test.ts`
- `backend/src/dao/DocDao.test.ts`

### 22 · Branch switched and network proxy configured for git access `devops`

**⚡ Why This Change**

The developer needed to switch to a remote branch and pull the latest changes, but git could not reach GitHub because the WSL2 environment's direct network connection was broken — only traffic routed through a local HTTP proxy was reaching the internet.

**💡 Decisions Behind the Code**

Switching to HTTPS with a proxy rather than configuring SSH to tunnel through the proxy was chosen for simplicity: HTTPS respects standard HTTP proxy environment variables natively, while SSH tunneling requires additional tooling and per-host configuration. The trade-off is that the proxy setting will cause git to fail if the proxy is later stopped, but that is a recoverable one-line config change.

**✅ What Was Implemented**

The git remote URL was changed from SSH to HTTPS and the global git proxy settings were pointed at the local proxy already in use by other tools. After confirming connectivity, the branch was fetched and fast-forwarded to the latest remote state, then uncommitted work from the previous branch was preserved as a WIP commit before switching.

**📁 FILES**
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

### 23 · GitHub installation model index updated for multi-app uniqueness `feature`

**⚡ Why This Change**

With multiple GitHub Apps now supported, the uniqueness constraint on installations needed to include the App ID — two different Apps can legitimately have an installation for the same organisation name.

**💡 Decisions Behind the Code**

Including `app_id` in the unique constraint is the minimal change that allows the same org to have installations under different Apps without a database-level conflict. A separate index on `app_id` alone supports efficient lookups when filtering all installations for a given App, which the new multi-app sync paths require.

**✅ What Was Implemented**

`GitHubInstallation.test.ts` was updated to expect four indexes instead of three: the unique index on `(org_id, name)` was renamed to `github_installations_org_name_app_key` and widened to `(org_id, name, app_id)`, and a new non-unique index on `app_id` alone was added.

**📁 FILES**
- `backend/src/model/GitHubInstallation.test.ts`

### 24 · GitHub App uninstall and repo-enable calls updated for multi-app signatures `bugfix`

**⚡ Why This Change**

The `uninstallGitHubApp` utility and the `enableGithubRepoCore` handler were updated to accept an explicit App ID parameter, and the router tests needed to match the new call signatures.

**💡 Decisions Behind the Code**

- **Installation lookup moved earlier in the handler**: The refactored `enableGithubRepoCore` resolves the GitHub installation up front regardless of whether an integration already exists. This means every POST to the repos endpoint now needs the GitHub API stubs, even for idempotent re-enables. The trade-off is slightly more test setup per case, but the handler is now consistent: it always validates that the repo is reachable before mutating state.
- **Stub uninstall in beforeEach**: Adding a blanket `uninstallGitHubApp` stub in `beforeEach` prevents tests that don't care about uninstall from making real network calls. Individual tests that need to observe the call install their own spy, which overrides the blanket stub cleanly.

**✅ What Was Implemented**

- `GitHubAppRouter.test.ts` updated `uninstallGitHubApp` call assertions to pass two arguments (installation ID and App ID) instead of one, and added a `beforeEach` stub so tests that don't assert on uninstall don't hang on a real HTTP call.
- `createIntegration` mock return values were updated from returning the integration directly to returning `{ result: integration }`, matching the new wrapper shape the handler expects. Error message strings for "repository not found" were updated to match renamed user-facing copy.
- A `mockRepoInstallationLookup` helper was extracted to wire up the JWT mint, installation list, and repo list stubs that `enableGithubRepoCore` now requires before touching integrations — previously these were only needed for the "new integration" path but are now required for the "already enabled" path too.

**📁 FILES**
- `backend/src/router/GitHubAppRouter.test.ts`

### 25 · Token provider tests migrated to unified App lookup function `refactor`

**⚡ Why This Change**

The token provider was refactored to resolve GitHub Apps through a single `findGithubAppByAppId` function rather than separate `getCoreJolliGithubApp` / `getVaultGithubApp` accessors, and the tests needed to follow.

**💡 Decisions Behind the Code**

Consolidating to a single lookup function makes the token provider agnostic to which "role" an App plays (core, vault, git-backing). Tests now express the same contract: given an App ID, return the App config or nothing. This is simpler to maintain as new App roles are added.

**✅ What Was Implemented**

`GitHubTokenProvider.test.ts` replaced the two separate app-accessor mocks with a single `findGithubAppByAppId` mock that returns the core test App when called with the matching ID and `undefined` otherwise. The mock module declaration was also expanded to include `getGitBackingGithubApp`, `normalizeGithubAppId`, and `findGithubAppByAppId` so the module mock is complete.

**📁 FILES**
- `backend/src/services/github-gateway/GitHubTokenProvider.test.ts`

### 26 · Repository-listing tests updated to use gateway abstraction instead of raw fetch `refactor`

**⚡ Why This Change**

The `getRepositoriesForInstallation` helper was refactored to route through the GitHub front-door gateway rather than making direct `fetch` calls for the token exchange and repo list steps. Tests that mocked those raw fetch calls needed to be updated.

**💡 Decisions Behind the Code**

- **Mock at the gateway boundary**: Stubbing `getGitHubFrontDoorGateway` rather than individual `fetch` calls makes the tests independent of the internal token-exchange step. If the gateway implementation changes its transport again, only the gateway's own tests need updating — the utility tests remain stable.
- **Remove the token-failure test case**: The token exchange is now encapsulated inside the gateway and is not observable from the utility layer. Testing it at this level would require reaching into implementation details; the gateway's own test suite is the right place for that coverage.

**✅ What Was Implemented**

`GithubAppUtil.test.ts` gained a module-level mock for `getGitHubFrontDoorGateway` and all `findExistingInstallation` test cases were rewritten: the three-call `fetch` chain (installations list → token exchange → repo list) was collapsed to a single `fetch` mock for the installations list plus a `getGitHubFrontDoorGateway` stub for the repo response. The "skip when token fetch fails" test case was removed (token exchange is now internal to the gateway) and replaced with a "skip when repositories fetch fails" case that rejects the gateway call.

**📁 FILES**
- `backend/src/util/GithubAppUtil.test.ts`

### 27 · Git mirror write tests hardened against injected environment variables `bugfix`

**⚡ Why This Change**

In some environments (including the AI-assisted development environment used for this work), git configuration is injected via environment variables that set `safe.bareRepository=explicit`. This caused git commands in the mirror write tests to fail when run inside a bare repository directory.

**💡 Decisions Behind the Code**

Stripping the injected git config at module load time (before `beforeAll`) is the safest scope: it targets only the variables that cause the bare-repo restriction, leaves all other environment intact, and is fully reversed after the suite. An alternative of setting `GIT_DIR` explicitly on each command would require touching every `execFile` call in the source under test, which is a larger and riskier change.

**✅ What Was Implemented**

`JolliVaultGitMirror.write.test.ts` gained a module-load-time block that detects and strips `GIT_CONFIG_COUNT` / `GIT_CONFIG_KEY_n` / `GIT_CONFIG_VALUE_n` environment variables before any tests run, and restores them in `afterAll`. This is scoped to the test file and does not affect other test suites.

**📁 FILES**
- `backend/src/util/JolliVaultGitMirror.write.test.ts`

### 28 · Error messages renamed from "vault-backed" to "git-space" terminology `bugfix`

**⚡ Why This Change**

User-facing error strings in the document history router still used the old "vault-backed" terminology after the feature was renamed to "git-space".

**💡 Decisions Behind the Code**

Straightforward terminology alignment — no design decision involved beyond keeping error messages consistent with the renamed feature.

**✅ What Was Implemented**

Three error message strings in `DocHistoryRouter.test.ts` were updated: "vault-backed article JRN" became "git-space article JRN" and "Vault detail requires..." became "Git-space detail requires...".

**📁 FILES**
- `backend/src/router/DocHistoryRouter.test.ts`

### 29 · Validate-draft endpoint tests removed from doc drafts router suite `test`

**⚡ Why This Change**

The `POST /api/doc-drafts/validate` endpoint tests were removed from the router test file, likely because the endpoint was moved, deleted, or its tests relocated to a more appropriate suite.

**💡 Decisions Behind the Code**

No rationale was recorded in the conversation for this removal. The diff shows a clean deletion with no corresponding addition elsewhere in this commit.

**✅ What Was Implemented**

151 lines covering nine test cases for the validate endpoint were deleted from `DocDraftRouter.test.ts`. No replacement tests were added in this commit.

**📋 Future Enhancements**

Confirm that validate-endpoint coverage exists in another test file or suite; if not, the nine deleted cases represent a coverage gap.

**📁 FILES**
- `backend/src/router/DocDraftRouter.test.ts`

### 30 · Site router tests updated for changed articles query requirement `bugfix`

**⚡ Why This Change**

The site articles update handler gained a call to `getChangedArticles` as part of the git-backing read path optimisation, and existing tests were failing because the mock was not set up.

**💡 Decisions Behind the Code**

Returning an empty array from the mock is the minimal change that keeps the existing test assertions valid without changing what those tests are actually verifying.

**✅ What Was Implemented**

Two tests in `SiteRouter.test.ts` had `vi.mocked(mockSiteDao.getChangedArticles).mockResolvedValue([])` added to satisfy the new query the handler makes before returning.

**📁 FILES**
- `backend/src/router/SiteRouter.test.ts`

### 31 · Octokit mock updated to use constructable function syntax `bugfix`

**⚡ Why This Change**

The Octokit client is instantiated with `new`, but the existing mock used an arrow function which cannot be called as a constructor. This caused failures in environments where the mock was invoked via `new`.

**💡 Decisions Behind the Code**

Using a regular `function` expression is the only way to produce a mock that is both callable with `new` and compatible with vitest's `mockImplementation`. Arrow functions are not constructable in JavaScript, so this is a correctness fix rather than a style preference.

**✅ What Was Implemented**

`GitHubApiTransport.test.ts` replaced arrow-function mock implementations with regular `function` expressions in both the `vi.mock` factory and the `beforeEach` reset, with biome-ignore comments explaining why the arrow-function lint rule is suppressed.

**📁 FILES**
- `backend/src/services/github-gateway/GitHubApiTransport.test.ts`

### 32 · Write-path doc writer bulk-write function test coverage `test`

**⚡ Why This Change**

A new bulk document write function was added to the git-backing doc writer, but it had no tests. The team needed coverage for folder creation, path prefix stripping, and deduplication behavior.

**💡 Decisions Behind the Code**

The tests use a monotonically incrementing mock ID returned by `createDoc` to assert parent-id relationships deterministically without a real database. This avoids the complexity of a full integration test while still verifying the folder-tree construction logic that depends on insertion order.

**✅ What Was Implemented**

`GitBackingDocWriter.test.ts` was extended with a new `writeGitBackingDocs` describe block. Tests cover: single root-level file with no folders, intermediate folder creation in shallowest-first order with correct parent-id chaining, root-path prefix stripping with content-type inference from the relative path, empty file list returning zero counts, and deduplication of a shared folder referenced by multiple files.

**📁 FILES**
- `backend/src/services/GitBackingDocWriter.test.ts`

### 33 · Keyed job queue drain trigger and key-building tests `test`

**⚡ Why This Change**

The keyed job queue drain trigger was a new utility with no tests. The team needed to verify it correctly constructs singleton keys and routes drain jobs to the right queue lane.

**💡 Decisions Behind the Code**

The trigger is a thin passthrough over the scheduler's `queueJob` method, so the tests focus entirely on the key construction and call shape rather than any internal logic, keeping the test surface minimal.

**✅ What Was Implemented**

`KeyedJobQueueTrigger.test.ts` was created with two tests: one verifying the full call shape passed to the scheduler (job name, params, singleton key), and one verifying that distinct `(queueType, queueId)` pairs produce distinct singleton keys with the expected format.

**📁 FILES**
- `backend/src/jobs/KeyedJobQueueTrigger.test.ts`

### 34 · Add comprehensive tests for git-backed Space metadata validation `test`

**⚡ Why This Change**

The git-backing feature introduced new metadata shapes for tracking repository configuration, in-progress update state, and pending repository switches, but none of these validation paths had test coverage.

**💡 Decisions Behind the Code**

- **Exhaustive enum coverage over sampling**: Every valid status and kind value is iterated from the shared constant arrays rather than spot-checking a subset. This ensures the validator stays in sync with the shared type definitions automatically and catches any future additions that are not reflected in the validator logic.
- **Boundary testing for integer fields**: The `sourceId` field is tested against zero, negative, float, and string inputs in addition to the missing-field case. Integer validation is a common source of subtle bugs when values arrive from JSON (where all numbers are floats), so explicit boundary cases were prioritized over general happy-path coverage.

**✅ What Was Implemented**

- Extended `Space.test.ts` with 60+ new cases covering `validateGitBackingMetadata` (required fields `mirrorPath` and `workBranch`, optional `repo`/`branch` presence checks), `validateGitBackingUpdateMetadata` (all valid statuses and kinds from the shared constants, missing/empty field rejections), and `validateGitBackingPendingSwitchMetadata` (all required fields including `sourceId` integer validation, `include`/`exclude` array element type checks, and null-vs-array distinction for `exclude`).

**📁 FILES**
- `backend/src/model/Space.test.ts`

### 35 · Add tests for GitHub App router installation and repo-management edge cases `test`

**⚡ Why This Change**

The GitHub App router gained significant new logic for multi-app support (a separate git-backing app alongside the core app), installation status probing, and repo reassignment across installations, but the existing test file did not cover these new branches.

**💡 Decisions Behind the Code**

- **Direct function import for internal helpers**: `buildInstallationReposPayload` and `enableGithubRepoCore` are tested by importing them directly rather than only through HTTP routes. This allows precise control over the `requireAppKind` parameter, which is not exposed as a query parameter on any public route, making it impossible to exercise those branches through the HTTP layer alone.
- **Per-test `sourceDao` app construction for deletion tests**: Tests that verify source cleanup during installation deletion build a fresh Express app with a custom `sourceDao` injected via `wireTenantContext`. This avoids polluting the shared DAO state used by other tests while still exercising the full middleware chain.

**✅ What Was Implemented**

- Added tests for `GET /github/installation-status` covering the not-configured, no-DB-rows, live-installation-confirmed, all-probes-undefined, git-backing-app-not-configured, and upstream-error branches. Added tests for `POST /setup/redirect` covering `appKind` passthrough, `afterCompletePath` validation (same-origin allowed, `//`-prefixed rejected), `returnTo` domain validation (foreign domain falls back to safe default, `BASE_DOMAIN` subdomain accepted, malformed URL falls back), and empty `returnTo` fallback.
- Added tests for `buildInstallationReposPayload` and `enableGithubRepoCore` covering the `requireAppKind` filter (mismatched app returns 404), the no-app-found path, and the cross-app reassignment flow (same-app reassignment success and failure, cross-app reassignment success and failure).
- Added tests for installation deletion with linked source cleanup, branch-listing when no app can be resolved, the git-backing app appearing in the installation-status probe, the `getRepositoriesForInstallation` null-return path in the summary endpoint, and the `cleanupOrphanedIntegrations` nullish-coalescing fallback triggered by the sync endpoint.

**📁 FILES**
- `backend/src/router/GitHubAppRouter.test.ts`

### 36 · Add tests for grouped-sources endpoint branch coverage and source lifecycle paths `test`

**⚡ Why This Change**

The sources router's grouped-sources endpoint was substantially rewritten to support multi-app GitHub installations and git-backing app tagging, leaving many new branches uncovered. Several source lifecycle paths (vault protection, detached-source reattachment, branch fallbacks) also lacked tests.

**💡 Decisions Behind the Code**

- **Call-count gating for the `findGithubAppByAppId` skip test**: The test that exercises the per-app status-probe loop's `continue` branch uses a call counter on the mock to return the app on the first call (so the installation is registered) and `undefined` on the second call (so the bucket is skipped). A simpler always-undefined mock would prevent the installation from being registered at all, making it impossible to distinguish the skip branch from the no-installation case.
- **`as unknown as Integration` casts for non-standard metadata**: Several tests pass integration objects whose `metadata` does not conform to the typed union (e.g. `static_file` with `notAStaticFile: true`). Using `as unknown as Integration` rather than constructing a fully valid object is intentional: the goal is to exercise the runtime `isStaticFileMetadata` false-branch, which only fires when the metadata shape is wrong, so a valid shape would defeat the test.

**✅ What Was Implemented**

- Added tests for `GET /sources/grouped` covering: exact-app-match resolution, the false-branch when `findGithubAppByAppId` returns undefined (falls through to core app), the `"Unknown"` space-name fallback when a space is deleted after binding, null-`integrationId` source omission from the integration map, repo/branch metadata fallbacks, null GitHub API response falling back to local repo count, installation-space collection, static-file integration with invalid metadata, and github-public integration with no linked source.
- Added tests for the `appKind` filter on the grouped endpoint (docsSource passes, gitBacking excludes core-app installations, unknown app skips with warning), multi-installation bucketing under the same app, and the git-backing app kind tag appearing on matching installations.
- Added tests for `DELETE /sources/:id` vault protection (returns 409 when the bound space is a personal vault, proceeds when it is not), `PATCH /sources/github-public/:id/branch` when no source is bound to the integration, and `POST /spaces/:spaceId/sources/from-integration` covering branch fallbacks, detached-source reattachment by name, the `updateSource`-returns-null fallback, missing owner/repo rejection, non-unique-constraint error propagation, and the already-linked source skip.

**📁 FILES**
- `backend/src/router/SourceRouter.test.ts`

### 37 · Add tests for git-backed Space router configuration and proxy routes `test`

**⚡ Why This Change**

The Space router gained a large set of new endpoints for configuring git-backed spaces (source validation, switch workflow, rebase nudge) and space-scoped proxy routes that delegate to the GitHub App and connect-provider infrastructure. None of these were covered by the existing test file.

**💡 Decisions Behind the Code**

- **Two separate app factories for proxy tests**: A `createAppWithGitBackingProxies()` factory injects `integrationsManager` and `registryClient` to activate the proxy routes, while the existing `createApp()` is used to verify that the same routes return 500 "Git-backing proxy is not configured" when those dependencies are absent. This makes the not-configured guard an explicit, tested contract rather than an implicit assumption.
- **Hoisted vi.mock calls for all new dependencies**: The git-backing router imports several modules at the top level that would otherwise execute real logic during tests. Hoisting the mocks ensures they are in place before the router module is evaluated, which is required by Vitest's module-mock semantics and avoids subtle ordering bugs where a real implementation runs once before the mock takes effect.

**✅ What Was Implemented**

- Added module-level mocks for `GitHubAppRouter` helpers (`buildInstallationReposPayload`, `enableGithubRepoCore`, `probeGithubAppInstallationStatus`, `resolveGithubSetupRedirectUrl`), `SourceRouter.buildGroupedSourcesResponse`, `connectProviderRegistry`, `KeyedJobQueueService`, `KeyedJobQueueTrigger`, `VaultSyncLockStore`, and `Config`, all hoisted so they are available when the router module is imported.
- Added tests for `PUT /spaces/:id/git-backed` covering all source-validation error branches (`SOURCE_MISSING_REPO_OR_BRANCH`, `SOURCE_NOT_GIT_BACKING_APP`, `GIT_BACKING_APP_NOT_CONFIGURED`, invalid `sourceId`/`include`/`exclude` inputs, `REPO_ALREADY_BOUND` with `otherSpaceId`, and transaction-failure returning `GIT_BACKING_ENQUEUE_FAILED`), the switch workflow (different source on already-git-backed space returns 202 with `gitBackingPendingSwitch`), and the rebase-nudge path (same source re-submitted returns 202 without updating space state).
- Added tests for all space-scoped proxy routes: `GET /git-backed/installations`, `GET /git-backed/installation-status`, `GET /git-backed/installations/:id/repos`, `POST /git-backed/enable-repo`, `POST /git-backed/connect/list-available`, `POST /git-backed/connect/connect-existing`, `POST /git-backed/setup-redirect`, and `POST /git-backed/force-sync`, each covering success, missing-dependency (proxy not configured), upstream error, and input-validation failure paths.

**📁 FILES**
- `backend/src/router/SpaceRouter.test.ts`

### 38 · Add tests for git space indexer and GitHub API rate limiter `test`

**⚡ Why This Change**

The git space indexer and GitHub API rate limiter both had low or zero test coverage after the git-backing feature was added, leaving their core logic (file filtering, commit scanning, rate-limit enforcement, retry behavior) unverified.

**💡 Decisions Behind the Code**

- **GitHubApiRateLimiter tested to 100% before other files**: The rate limiter was identified as a load-bearing component whose failure mode (silent over-requesting) is hard to detect in integration tests. Achieving full branch coverage here was prioritized over the larger indexer file to ensure the retry and queuing logic is unambiguously correct before the broader indexer tests were written.

**✅ What Was Implemented**

- Extended `GitSpaceIndexer.test.ts` with tests covering file-include/exclude glob matching, rootPath prefix filtering, commit-range scanning, incremental indexing from a known commit SHA, error handling for missing refs, and the indexer's interaction with the space content backing DAO.
- Extended `GitHubApiRateLimiter.test.ts` to reach 100% coverage across all branches: rate-limit header parsing, request queuing when the limit is exhausted, retry-after delay enforcement, concurrent request serialization, and the fallback behavior when GitHub returns no rate-limit headers.

**📁 FILES**
- `backend/src/services/GitSpaceIndexer.test.ts`
- `backend/src/services/github-gateway/GitHubApiRateLimiter.test.ts`

### 39 · Fix binary and image files being read as text when accessed via the document API `bugfix`

**⚡ Why This Change**

Read-only virtual nodes in a git-backed space — such as images, PDFs, and other binary files surfaced for the tree view — could be fetched through the document read API. The system would attempt to decode their raw bytes as UTF-8 text, producing garbled output and unnecessary blob reads.

**💡 Decisions Behind the Code**

Extending the existing folder short-circuit to cover read-only rows required a one-line change and introduced no new abstraction. The alternative of fetching the blob and attempting to detect binary content was rejected as more complex and still potentially harmful for large files.

**✅ What Was Implemented**

In `GitBackingWriteAwareContentProvider.ts`, the `readDocument` method was updated to short-circuit on read-only rows the same way it already short-circuits on folders, returning metadata with empty content rather than fetching the blob.

**📁 FILES**
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

### 40 · Change git-backing status polling to activate only when live updates are unavailable `refactor`

**⚡ Why This Change**

The git-backing status refresh ran on a fixed 12-second interval in parallel with the real-time event stream, even when the stream was confirmed healthy. This meant the server received a polling request every 12 seconds regardless of whether real-time updates were working.

**💡 Decisions Behind the Code**

- **Polling as fallback, not parallel channel**: The Mercure client's existing connection-lifecycle callbacks were designed precisely for this pattern — the API documentation explicitly describes suspending a polling fallback on stream open. Using these callbacks required no new abstractions and aligned with the intended contract of the client interface.
- **Start polling immediately, stop on first confirmation**: Starting the interval before the stream is confirmed live covers the window between page load and the first successful connection. Stopping it the moment the stream opens means healthy sessions pay no ongoing polling cost. This is safer than starting polling only after a timeout, which would leave a gap where neither mechanism is active.

**✅ What Was Implemented**

In `SpaceContext.tsx`, the polling interval is now started immediately as a fallback for the initial connection window, suspended when the real-time stream confirms it is live, and resumed only if the stream drops or errors. The subscription setup was updated to pass open, reconnected, reconnecting, and error callbacks to the Mercure client so the polling state tracks stream health.

**📁 FILES**
- `frontend/src/contexts/SpaceContext.tsx`

### 41 · Fix type errors in test files caused by strict optional property checking `bugfix`

**⚡ Why This Change**

Several test files failed to compile under the project's strict TypeScript configuration, which requires optional properties to explicitly include undefined in their type before undefined can be assigned to them.

**💡 Decisions Behind the Code**

All three errors followed the same pattern: optional fields inferred without an explicit undefined union. The fixes mirror the pattern used elsewhere in the codebase for the same compiler setting rather than introducing any new approach.

**✅ What Was Implemented**

In `JsonEditorPane.test.tsx`, the mock editor object's change-handler field type was widened to explicitly include undefined, and the auto-save mock function was given an explicit parameter signature to match its call site. In `SpaceStorageSettings.test.tsx`, the select state's disabled field type was similarly widened.

**📁 FILES**
- `frontend/src/ui/JsonEditorPane.test.tsx`
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.test.tsx`

### 42 · Public API contract claiming support for a configuration path that was never built `tech-debt`

**⚡ Why This Change**

The shared type definition for the git-backing configuration request advertised two ways to bind a space to a repository — one using an existing source identifier, and one using a GitHub App installation ID plus a repository name directly. The second path was never implemented in the backend, had no corresponding database columns, and was never used by the frontend, making it a misleading promise to any API consumer.

**💡 Decisions Behind the Code**

Removing the unimplemented fields rather than building out the feature was chosen because the feature had no database support, no validator branch, no handler logic, and no frontend usage — it existed only as a comment and optional fields. Implementing it would have been a substantial separate effort. Leaving the fields in place risked external callers constructing requests that the server would silently reject with a confusing error about a different required field entirely.

**✅ What Was Implemented**

- Rewrote `ConfigureGitBackedSpaceRequest` in `common/src/types/Space.ts` to remove the two unimplemented fields and make the source identifier required rather than optional, matching the backend's actual validator and handler. The comment block was rewritten to describe only the real single-path behavior.

**📁 FILES**
- `common/src/types/Space.ts`

### 43 · API response type promising a field the server never actually sends `bugfix`

**⚡ Why This Change**

The shared response type for the git-backing configuration call declared a backing-details field as required. In practice the server always responds asynchronously and never includes that field in the response body, meaning the frontend was reading a value that was always undefined while TypeScript gave no warning.

**💡 Decisions Behind the Code**

Making the field optional rather than removing it entirely preserves the possibility of a future synchronous configuration path returning it without a breaking type change. Removing it entirely would have been a slightly cleaner contract but would require a type revision if a sync path is ever reintroduced, whereas optional carries no runtime cost and documents the intent.

**✅ What Was Implemented**

- Changed `backing` from required to optional in `ConfigureGitBackedSpaceResponse` in `common/src/types/Space.ts`, with a JSDoc comment explaining that the async flow omits it and that clients retrieve the backing details through a subsequent fetch.
- Updated `SpaceStorageSettings.tsx` to use a conditional spread when applying the configure result to local state, avoiding an explicit `undefined` write that the project's strict optional-property type checking forbids, and preventing the response from clobbering backing details that the subsequent data reload will populate.

**📁 FILES**
- `common/src/types/Space.ts`
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx`

---

*Generated by Jolli Memory · June 4, 2026 at 3:02 PM*