---
commitHash: 36172b7fe09bc4643668a724d96df9a22d946c14
branch: wt/JOLLI-1597
author: foster.han
date: 2026-06-04T08:00:17.000Z
type: commit
commitType: commit
filesChanged: 23
insertions: 614
deletions: 178
---
# Part of JOLLI-1597: Optimize git-backed read path with targeted DAO queries, lease TTL fixes, and flush-safe JSON autosave

- **Commit:** `36172b7fe09bc4643668a724d96df9a22d946c14`
- **Branch:** `wt/JOLLI-1597`
- **Author:** foster.han
- **Date:** June 4, 2026 at 4:04 PM
- **Duration:** 1 day
- **Changes:** 23 files changed, +614 insertions, −178 deletions
- **Conversations:** 18 turns

---

## Quick recap

Several long-standing data-loss risks in the JSON editor were closed. Edits made within the two-second auto-save window were silently dropped whenever a user switched documents, closed a tab, or navigated away. The editor now captures a snapshot on every keystroke and flushes pending changes on document switch, page hide, and browser close. A secondary bug where an edit typed during an in-flight save was discarded has also been fixed: the save loop now re-runs itself for any newer snapshot that arrived while it was busy.

The git-backed document read path received two significant performance improvements. Loading a space's document list previously scanned the entire repository and read every markdown and JSON file into memory before applying the configured root folder and filtering rules. The read now issues a single scoped tree listing and fetches only the files that pass the filter, so a narrow root path inside a large repository no longer pulls in unrelated content. Separately, the background job that checks whether a published site needs rebuilding was performing a full content load even though it only needed file hashes to detect changes. That path now runs off a metadata-only tree listing with no file reads.

The rate limiter governing concurrent git operations against GitHub had a correctness bug: leases were sized to the two-minute wait budget rather than the actual operation duration. A long-running clone could outlast its lease, causing the limiter to treat the slot as free and admit more parallel operations than the configured limit. Leases are now sized to the operation's own timeout plus a small buffer, so a running clone holds its slot for as long as the operation is permitted to run.

---

## Summaries (8)

### 01 · Fix JSON editor silently dropping edits on document switch or tab close `bugfix`

**⚡ Why This Change**

Users editing JSON documents could lose their changes if they switched to another document or closed the tab before the two-second auto-save timer fired. The markdown editor had already solved this problem, but the JSON editor had never been wired up the same way.

**💡 Decisions Behind the Code**

- **Layout effect over passive effect for the flush call**: Passive effects can be dropped by the renderer during rapid document switches, which would silently lose the last sub-debounce edit. A layout effect runs synchronously after paint and is guaranteed to fire before the component tears down, matching the approach already used in the markdown editor.
- **Snapshot captured on every change, not only when idle**: Capturing the pending snapshot mid-save means a flush or the post-save re-run always has the newest content available. The alternative — only updating the snapshot when no save is running — would drop any edit typed during the in-flight window with no recovery path.
- **Flush routes through the adapter's flush method, not save**: The flush path needs keepalive support so requests survive page teardown. Reusing the existing save method would have required adding keepalive plumbing there; routing through a dedicated flush method keeps the two paths cleanly separated and matches the contract already established by the markdown editor's save adapter.

**✅ What Was Implemented**

- Rewrote `useJsonAutoSave.ts` to mirror the markdown editor's snapshot pattern: every keystroke captures a pending snapshot immediately (even while a save is already in flight), so no edit can be stranded inside the debounce window. The hook now flushes pending changes on component unmount, on page hide (`visibilitychange`), and on tab/browser close (`beforeunload`), all with keepalive so the request survives navigation teardown.
- Fixed a secondary bug where an edit made while a save was already running was silently discarded. The save loop now re-runs itself after a successful write if a newer snapshot arrived during the in-flight save, and rolls back the optimistic baseline on failure so the next debounce or flush retries the edit.
- Updated `JsonEditorPane.tsx` to capture the hook's flush handle and call it from a layout effect on document switch, seeding the new document's content during render (not in a passive effect) to prevent the hook from ever pairing the new document with the old document's content.

**📁 FILES**
- `frontend/src/hooks/useJsonAutoSave.ts`
- `frontend/src/ui/JsonEditorPane.tsx`

### 02 · Fix concurrency rate-limiter leases expiring during long git operations `bugfix`

**⚡ Why This Change**

The rate limiter that controls how many simultaneous git operations (clones, fetches) run against GitHub used a fixed two-minute lease lifetime. Long-running clones regularly outlast that window, causing the limiter to treat the slot as free and admit more operations than the configured limit allows.

**💡 Decisions Behind the Code**

- **Size the lease to the operation timeout, not the wait budget**: The two-minute constant was originally chosen as the maximum time a caller would wait to acquire a slot, but a lease must cover the entire time the slot is held — from acquisition through release. Decoupling the two values lets short API calls keep a short lease while long clones hold theirs for as long as the operation is permitted to run.
- **Add headroom rather than using the timeout exactly**: The operation is globally aborted at its timeout, but the release call still needs a moment to execute. A 30-second buffer covers release latency and clock skew without leaving a crashed worker's lease lingering for an unreasonable time.

**✅ What Was Implemented**

- Added a `leaseTtlMs` field to the rate limiter's acquire input type and exported a new `LEASE_TTL_HEADROOM_MS` constant (30 seconds). The gateway now populates `leaseTtlMs` as the operation's own timeout plus that headroom, so the lease is sized to the actual operation rather than the fixed wait budget.
- Updated all four lease-acquisition call sites across `GitHubApiRateLimiter.ts` and `GitHubGitRateLimiter.ts` to use the caller-supplied TTL, falling back to the previous constant when no value is provided.

**📁 FILES**
- `backend/src/services/github-gateway/GitHubGatewayTypes.ts`
- `backend/src/services/github-gateway/GitHubGatewaySupport.ts`
- `backend/src/services/github-gateway/GitHubGitRateLimiter.ts`
- `backend/src/services/github-gateway/GitHubApiRateLimiter.ts`
- `backend/src/services/github-gateway/GitHubGateway.ts`

### 03 · Optimize git-backed read path to avoid scanning entire repository on every load `performance`

**⚡ Why This Change**

Every time a git-backed space loaded its document list, the backend read every markdown and JSON file in the entire repository into memory before filtering down to the configured root folder and include/exclude rules. On a monorepo with a narrow root path, this meant fetching megabytes of unrelated content on every request.

**💡 Decisions Behind the Code**

- **Filter before fetching, not after**: The previous approach fetched all file contents first and discarded non-matching files afterward. Moving the filter to before the batch read means the number of files read scales with the configured editing surface, not the total repository size. The infrastructure for scoped tree listing already existed; it simply was not being used on the read path.
- **Degrade silently for malformed root paths**: The root path field is only trimmed upstream and is never validated against characters that git rejects as pathspecs. Rather than introducing a new validation error that could break existing spaces, the helper falls back to a full-tree scan for any value that would cause git to fail, preserving the previous behavior exactly.

**✅ What Was Implemented**

- Introduced `readBackingTree()` in `GitBackingWriteAwareContentProvider.ts`, which issues a single scoped `git ls-tree` call using the configured root path as a pathspec and applies include/exclude filtering before any file content is fetched. This replaces the previous pattern of two separate full-tree scans per load (one for editable files, one for metadata).
- Renamed `readMirrorEditableFiles` to `readEditableFileContents`, which now accepts a pre-filtered list of tree entries rather than re-scanning the tree itself. Added an early return for an empty entry list to skip the batch read entirely.
- Added `rootPathSpec()`, a helper that normalises the root path into a git pathspec string and returns `undefined` for values git would reject (leading dash, path traversal segments), degrading gracefully to a full-tree scan rather than throwing.

**📁 FILES**
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

### 04 · Avoid loading full document content when only checking for changes `performance`

**⚡ Why This Change**

The background job that decides whether a published site needs rebuilding was loading the full text of every article in the space, even though it only needed each article's file hash to detect changes. This made drift detection as expensive as a full site generation.

**💡 Decisions Behind the Code**

File hashes used for change detection come from the git tree listing, not from file content, so the metadata-only path produces byte-identical results to the previous full-content path. The split was safe to make without any behavioral change.

**✅ What Was Implemented**

Added `buildArticleDocsMetadata()` and `selectMetadataArticlesForSite()` to `GitBackingWriteAwareContentProvider.ts`. The change-detection path (`getChangedArticles` and `checkIfNeedsUpdate`) now calls the metadata-only loader, which issues one scoped tree listing with no blob reads. Full article content is still fetched when actually generating a site.

**📁 FILES**
- `backend/src/services/space-content/GitBackingWriteAwareContentProvider.ts`

### 05 · Push staged-edit database query filtering into SQL and add missing indexes `performance`

**⚡ Why This Change**

When building the live document tree for a git-backed space, the backend fetched every document row for the entire space — including unrelated agent and changeset rows with their full content — and then filtered down to git-backed edits in application code. The database table also lacked indexes for the query patterns used by git-backing jobs.

**💡 Decisions Behind the Code**

- **New dedicated query rather than extending the existing general-purpose fetch**: The general fetch was designed for broad use and returns all columns including large content fields. A dedicated query can select only the columns the overlay needs and push all filter conditions into the database, keeping the application layer free of filtering logic that belongs in the data layer.
- **Rely on the automatic organisation isolation hook rather than explicit scoping**: The codebase applies organisation isolation automatically to all ORM operations via a registered hook. Newer DAO methods omit the explicit scope call and document the reliance on the hook instead, matching the pattern already established by the delete method in the same file. Existing methods with explicit scoping were left unchanged to avoid unnecessary churn.

**✅ What Was Implemented**

- Added `listStagedGitDocsForSpace()` to `DocDao.ts` and its interface, which narrows to git-source document rows at the SQL level using an indexed JSON containment check. Updated `overlayEditing()` in the content provider to call this method instead of the full-space fetch. Added the method to `UserScopedDocDao.ts` and all mock implementations.
- Added two new indexes to the `Doc` model: a GIN index on the source column (backing all three JSON containment queries used by git-backing) and a composite index on space and update time (backing space-scoped lookups and the idle-doc scan job). Removed the explicit organisation-scope call from `listIdleGitBackedDocs` and the new method, relying on the automatic hook already applied to all ORM operations.

**📁 FILES**
- `backend/src/dao/DocDao.ts`
- `backend/src/model/Doc.ts`
- `backend/src/dao/UserScopedDocDao.ts`
- `backend/src/dao/DocDao.mock.ts`

### 06 · Fix async state updates in storage settings after component unmounts `bugfix`

**⚡ Why This Change**

The GitHub repository settings page made several network requests and updated component state when they resolved. If a user navigated away before a request finished, the resolved result would attempt to update state on an unmounted component, potentially overwriting fresh input or surfacing error toasts on a page the user had already left.

**💡 Decisions Behind the Code**

The same mounted-ref pattern was already established in a closely related context component in the same codebase. Adopting the identical approach keeps the two components consistent and avoids introducing a new abstraction (such as an AbortController) for what is a straightforward guard against stale closures.

**✅ What Was Implemented**

Added an `isMountedRef` guard to `SpaceStorageSettings.tsx`, set to false in the component's cleanup effect. All four async handlers (`loadData`, `refreshRepos`, `checkInstallationOnGitHub`, `handleSave`) now check this ref before any state update that follows an await, matching the pattern already used elsewhere in the codebase.

**📁 FILES**
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx`

### 07 · Remove dead code and fix stale comments left from deferred features `tech-debt`

**⚡ Why This Change**

A batch cancellation function had no callers after the unbind flow it supported was removed. Several comments described features and registrations that no longer existed in the code, creating misleading documentation.

**💡 Decisions Behind the Code**

The batch cancellation function was removed rather than kept as a precaution. Worker self-validation already handles stale queue entries gracefully, and keeping unreachable code creates maintenance burden and misleads future readers about what paths are active.

**✅ What Was Implemented**

- Deleted `cancelQueuedEntriesByQueueIds` from `KeyedJobQueueService.ts` along with its documentation. The unbind flow that called it was removed in an earlier commit and no other callers existed.
- Corrected the comment in `AppFactory.ts` describing the reindex job registration: the previous comment incorrectly stated the job was "left registered as dead code," when it had in fact been fully unregistered. Updated the comment to accurately describe the job's trigger mechanism and confirm no orphaned scheduler entries exist.
- Removed a documentation block from `SpaceStorageSettings.tsx` that described a Disconnect button and two-step confirmation dialog that had been deleted from the component.

**📁 FILES**
- `backend/src/services/KeyedJobQueueService.ts`
- `backend/src/AppFactory.ts`
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx`

### 08 · Eliminate quadratic scan when building GitHub repository list for settings page `performance`

**⚡ Why This Change**

When the storage settings page loaded the list of repositories for a GitHub installation, the backend was searching through all integrations for each repository in the list. With many repositories and many integrations, this produced a number of comparisons that grew with the product of both counts.

**💡 Decisions Behind the Code**

The first-match semantics of the original search are preserved by the map construction loop, which skips a repository name if it has already been added. The change is purely mechanical with no behavioral difference.

**✅ What Was Implemented**

Replaced the per-repository linear search in `buildInstallationReposPayload` in `GitHubAppRouter.ts` with a pre-built map keyed by repository full name. Each repository lookup is now a constant-time map access.

**📁 FILES**
- `backend/src/router/GitHubAppRouter.ts`

---

*Generated by Jolli Memory · June 4, 2026 at 4:04 PM*