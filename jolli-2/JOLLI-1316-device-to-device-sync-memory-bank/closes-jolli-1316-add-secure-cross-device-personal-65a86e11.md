---
commitHash: 65a86e115b51e43ee206ec3c6bd0924b14e33dc2
branch: JOLLI-1316-device-to-device-sync-memory-bank
author: foster.han
date: 2026-05-24T09:54:34+08:00
type: commit
commitType: squash
---
# Closes JOLLI-1316: Add secure cross-device Personal Memory Bank vault sync

- **Commit:** `65a86e115b51e43ee206ec3c6bd0924b14e33dc2`
- **Branch:** `JOLLI-1316-device-to-device-sync-memory-bank`
- **Author:** foster.han
- **Date:** May 24, 2026 at 9:54 AM
- **Duration:** 5 days (May 19, 2026 — May 24, 2026)
- **Changes:** 89 files changed, +12680 insertions, −137 deletions
- **Conversations:** 372 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2382](https://jolli.ai/very/articles?doc=2382)

---

## Plans & Notes (11)

- Personal Memory Bank — CLI / VSCode Plugin 端实施 Plan
- Vault 单文档读取性能优化（方案 A）
- Personal Memory Bank Sync — Complete Flow
- Personal Memory Bank — 落地执行 Plan(GitHub-Backed)
- Personal Memory Bank — CLI / VSCode Plugin 端实施 Plan
- Personal Memory Bank — 跨设备同步配置指南
- Personal Memory Bank — Cross-Device Sync Setup Guide
- [Personal Memory Bank — Cross-Device Sync for the VS Code Plugin](https://jolli.ai/very/articles?doc=2378)
- [JOLLI-1519: Per-device auto-generated API keys for VSCode plugin](https://jolli.ai/very/articles?doc=2379)
- [Personal Memory Bank Sync — Complete Flow](https://jolli.ai/very/articles?doc=2380)
- [Personal Memory Bank — Implementation Plan (GitHub-Backed)](https://jolli.ai/very/articles?doc=2381)

## E2E Test (5)

### 1. Personal Memory Bank content visible and editable in the web UI after vault sync

**Preconditions:** Have a user account with a Personal Memory Bank space that has been synced at least once via the plugin so vault content exists.

**Steps:**
1. Log in and open the Personal Memory Bank space from the left sidebar.
2. Check that documents synced from the plugin are listed in the space — scroll through the document tree to confirm files appear.
3. Click on one of the synced documents to open it.
4. Verify that an edit button or editable text area is visible (not a read-only banner).
5. Make a small change to the document text and save it.
6. Refresh the page and reopen the document to confirm the edit was saved and is still visible.

**Expected Results:**
- The document tree shows the files that were synced from the plugin.
- Opening a document shows it in an editable state, not locked as read-only.
- After saving and refreshing, the edited text is still present in the document.

### 2. Web edits to a vault document are blocked while a plugin sync session is in progress

**Preconditions:** Have a Personal Memory Bank space that is vault-connected. Start a plugin sync session from a device so the sync lock is active (the plugin should be mid-sync and not yet finished).

**Steps:**
1. While the plugin sync is actively running on another device, log in to the web UI on a second device or browser tab.
2. Open the Personal Memory Bank space and click on any document.
3. Try to edit the document and save the change.
4. Check the response shown on screen.

**Expected Results:**
- The save attempt is rejected and an error message is displayed (such as a "locked" or "sync in progress" notice).
- The document is not silently overwritten — the edit does not appear as saved.
- Once the plugin sync completes, try saving again; this time the edit should succeed.

### 3. Vault migration completion is blocked if the sync lock expired mid-flight

**Preconditions:** Have a Personal Memory Bank space that has not yet been migrated to vault storage. Simulate or wait for a scenario where the plugin's migration push takes longer than five minutes (the lock TTL window).

**Steps:**
1. Start a vault migration from the plugin on a device.
2. Allow the migration process to run past the five-minute lock window without completing (or simulate the lock expiring).
3. Observe the plugin's response when it attempts to complete the migration after the lock has expired.
4. Check whether any web edits made during the gap are still visible in the web UI.

**Expected Results:**
- The plugin receives an error indicating the migration lock was lost and the migration did not complete.
- The space remains on the old database-backed content — no content switch has occurred.
- Any web edits made during the gap are still visible and have not been lost.
- The plugin can restart the migration from the beginning to try again.

### 4. Contributors cannot inject a vault repository binding through space settings

**Preconditions:** Have a space where you are a contributor (not the owner). The space should not be a personal vault space.

**Steps:**
1. Log in as a contributor to the space and open the space settings page.
2. If a "vault" or repository field is visible, try entering a repository name and saving the settings.
3. Log out and log back in as the space owner, then open the same space settings page.
4. Check whether the vault binding field shows the value the contributor tried to set.

**Expected Results:**
- The vault binding field either does not appear for contributors, or any value entered by a contributor is silently ignored on save.
- When the owner inspects the space settings, no vault repository binding has been added by the contributor's action.
- The space continues to serve content from its original source without any change.

### 5. Personal vault documents can be edited and deleted without a "not found" error

**Preconditions:** Have a Personal Memory Bank space with at least one document that was synced via the plugin (a vault-backed document).

**Steps:**
1. Log in and open the Personal Memory Bank space.
2. Click on a vault-synced document to open it.
3. Edit the document content and click Save.
4. Confirm the save succeeds, then right-click or use the document menu to delete the document.
5. Confirm the delete succeeds and the document is removed from the list.

**Expected Results:**
- Saving the edit completes without any "not found" or permission error.
- Deleting the document completes without any "not found" error.
- The document no longer appears in the document tree after deletion.

---

## Source Commits (6)
- `f411eb1d` Part of JOLLI-1316: Add readFile single-file fast path to VaultMirrorRepoReader  _(+203 −10 · 5 turns · May 24, 2026)_
- `455dcbda` Part of JOLLI-1316: Extract shared GitHub API helpers into JolliVaultGitHubApi util  _(+99 −31 · 5 turns · May 22, 2026)_
- `b7070569` Part of JOLLI-1316: Decouple vault binding from backing_type, store in metadata.vault  _(+805 −688 · 3 turns · May 21, 2026)_
- `8bfd147f` Part of JOLLI-1316: Add isPersonalVaultSpace helper and fix vault flush retry logic  _(+110 −23 · 6 turns · May 20, 2026)_
- `3de7f42f` Part of JOLLI-1316: Add vault write lock, pending queue, and debounce flush for device-to-device sync  _(+1436 −54 · 28 turns · May 20, 2026)_
- `2aa8f1b8` Part of JOLLI-1316: Add Personal Memory Bank cross-device sync backend (vault provisioning, git mirror, ingest, and migration endpoints)  _(+3753 −3 · 107 turns · May 19, 2026)_

---

## Summaries (16)

### 01 · Restore accidentally deleted vault GitHub app configuration lookup `bugfix`

**⚡ Why This Change**

After a large refactoring pass, the vault sync credentials endpoint began returning a server error for every user because the function that reads the vault GitHub app configuration had been deleted while all its callers remained intact.

**💡 Decisions Behind the Code**

The function was restored with an explicit undefined return rather than always returning an object. The previous implementation returned an object with empty `webhookSecret` and `privateKey` fields when unconfigured, which meant webhook signature verification would silently pass against an empty string — a security gap identified in review. Returning `undefined` forces callers to handle the unconfigured case explicitly at the type boundary.

**✅ What Was Implemented**

Restored `getVaultGithubApp` in `backend/src/model/GitHubApp.ts` with a corrected return type of `GitHubApp | undefined`, returning `undefined` when the feature is unconfigured rather than an object with empty string fields. This directly unblocked the credentials endpoint and all vault provisioning flows that depend on it.

**📁 FILES**
- `backend/src/model/GitHubApp.ts`

### 02 · Prevent cross-tenant vault repository name collisions with high-entropy personal space slugs `bugfix`

**⚡ Why This Change**

Personal space slugs were generated with a short random suffix that was only unique within a single tenant's database. Because all vault repositories share one GitHub organization across every tenant on the platform, two users on different tenants could end up with identical repository names, silently giving one user access to another's vault data.

**💡 Decisions Behind the Code**

- **12-character suffix over 22**: An earlier draft used 22 characters, but the math showed 12 is sufficient for any realistic platform scale. At 100 million spaces the collision probability is negligible, and the shorter slug keeps URLs and log lines more readable. The length is a named constant so it can be adjusted if growth projections change.
- **Reuse existing random primitive rather than reimplementing**: The codebase already had a cross-tenant-unique identifier generator backed by a cryptographically random alphabet. Introducing a second implementation would have been redundant and harder to audit; the personal space generator is a thin wrapper that documents its intent without duplicating entropy logic.
- **Only new spaces get the longer slug**: Migrating existing 7-character personal space slugs would require touching every vault-bound repository name in GitHub and every stored reference in the database. The vault feature is new, so no existing personal spaces are vault-bound yet, making a migration unnecessary for correctness.

**✅ What Was Implemented**

- `SlugUtils.ts` gained a new `generatePersonalSpaceSlug()` function that reuses the existing `generateTenantSlug` random primitive with a 12-character suffix (approximately 62 bits of entropy). At 100 million personal spaces platform-wide, the expected number of collisions is less than 0.002.
- `SpaceDao.ts` `createPersonalSpaceIfNeeded` was updated to call the new generator instead of the general-purpose 7-character slug function. Existing personal spaces are unaffected; only newly created ones use the longer suffix. A comment explains why the high-entropy generator is required here and must not be reverted to the short form.

**📁 FILES**
- `common/src/util/SlugUtils.ts`
- `backend/src/dao/SpaceDao.ts`

### 03 · Fix concurrent vault document creation allowing silent data loss `bugfix`

**⚡ Why This Change**

Two users or two browser tabs creating a document at the same path in a personal vault could both pass the duplicate-path check and have their content silently merged into one document, with the first writer's content discarded and no error shown to either party.

**💡 Decisions Behind the Code**

- **Atomic Lua script over application-level locking**: Closing the race required the check and the enqueue to be a single indivisible operation at the storage layer. An application-level lock around the check-then-push would have added latency and a second failure mode; a Lua script runs atomically on the Redis server with no extra round-trips and no lock to release.
- **Raise an error on collision rather than merging**: The previous behavior silently kept the last writer's content with no signal to either party. Surfacing a duplicate-name error is consistent with how the rest of the document creation API behaves and gives the user actionable feedback, at the cost of requiring the second concurrent creator to retry with a different name.

**✅ What Was Implemented**

- Added `rpushIfNoPendingCreate` to both the Redis cache client and the in-memory store. The Redis implementation uses a Lua script to atomically scan the pending-writes queue and push only when no existing entry with the same path and operation type is found, closing the race window between the check and the enqueue in a single round-trip.
- Added `tryAddCreateMutation` in `VaultPendingWritesStore.ts` as the typed entry point for this atomic operation, and introduced `enqueueCreate` in `VaultWriteAwareContentProvider.ts` that calls it. When the atomic check finds a collision, a duplicate-name error is raised immediately rather than silently merging content at flush time.
- Updated the shared-snapshot pattern in `readDocument` and `search` in `VaultWriteAwareContentProvider.ts`: pending mutations are now fetched once and passed into both the row-list and content-body reads, preventing a mutation landing between the two reads from producing a document whose title and body come from different overlay generations.

**📁 FILES**
- `backend/src/services/CacheService.ts`
- `backend/src/services/MemoryStore.ts`
- `backend/src/services/space-content/VaultPendingWritesStore.ts`
- `backend/src/services/space-content/VaultWriteAwareContentProvider.ts`

### 04 · Fix vault lock release racing concurrent web requests during save errors `bugfix`

**⚡ Why This Change**

When a save operation failed partway through, the error-handling path released the vault's write lock. If another browser tab or request was simultaneously saving to the same vault, that release would free the lock the other request was still relying on, potentially allowing a sync session to begin and overwrite in-flight edits.

**💡 Decisions Behind the Code**

Relying on the lock's expiry rather than releasing on error is the safer trade-off. An eager release on one request's failure frees a shared sentinel value that all concurrent web requests use, so the cleanup action is actually destructive to other sessions. The lock's expiry window is sized to cover the full debounce-plus-flush period, so an abandoned lock from a failed request expires well before it would block legitimate writes.

**✅ What Was Implemented**

Removed the defensive lock-release call from the error path in `VaultWriteAwareContentProvider.ts`. Lock acquisition was refactored into a dedicated `acquireWebLockOrThrow` helper, and the enqueue methods now rely on the lock's time-to-live expiry as the fail-safe for abandoned locks rather than releasing eagerly on failure.

**📁 FILES**
- `backend/src/services/space-content/VaultWriteAwareContentProvider.ts`

### 05 · Harden vault sync credentials endpoint with rate limiting, token expiry, and log sanitization `security`

**⚡ Why This Change**

The credentials endpoint that plugins call to obtain a GitHub token had several security gaps: it logged a sensitive session token on schema validation failures, computed token expiry from the server clock rather than GitHub's authoritative value, and had no per-device request cap to protect the shared GitHub API quota from runaway or compromised clients.

**💡 Decisions Behind the Code**

- **Rate limit by API key, not by user**: A user with multiple devices should not have all their devices throttled because one misbehaves. Keying the limit to the individual API key isolates the impact and also limits the damage if a key is leaked and used for credential-stuffing attempts.
- **30 per 5 minutes as the threshold**: GitHub's installation token endpoint has a shared 5,000-per-hour cap across all vault users. Normal plugin behavior is roughly one token refresh per hour per device, so 30 per 5 minutes is about 300 times the expected rate — generous enough that no legitimate use case triggers it, but tight enough that a single runaway key cannot consume more than roughly 7% of the platform's shared quota.
- **Use GitHub's expiry timestamp directly**: Computing expiry from the server clock introduces drift risk — a slow GitHub mint or a skewed server clock could leave the plugin holding a token it believes is valid past its real expiry. Forwarding GitHub's own value eliminates that class of bug entirely.

**✅ What Was Implemented**

- `MemoryBankSyncRouter.ts` now applies a per-API-key rate limit of 30 requests per 5 minutes on the credentials endpoint. The limit is keyed to the individual API key rather than the user account, so a runaway or compromised key is throttled independently of the user's other devices. Exceeding the limit returns a 429 response with a retry delay.
- Token expiry is now taken directly from GitHub's response rather than computed against the server clock. A new `mintVaultRepoScopedTokenWithExpiry` function in `JolliVaultTokenUtil.ts` returns both the token and GitHub's authoritative `expires_at` timestamp, which is forwarded to the plugin unchanged.
- The schema validation failure log was sanitized: the raw request body (which contains a session-binding lock token) is no longer recorded. Only the validation error structure and the names of the fields the caller sent are logged.

**📁 FILES**
- `backend/src/router/MemoryBankSyncRouter.ts`
- `backend/src/util/JolliVaultTokenUtil.ts`
- `backend/src/services/CacheService.ts`

### 06 · Block vault mirror refresh for repositories outside the configured GitHub organization `security`

**⚡ Why This Change**

The webhook endpoint that triggers vault mirror refreshes on push events had no check that the incoming repository belonged to the expected GitHub organization. A misconfigured installation or a leaked webhook secret could cause the server to fetch arbitrary repositories.

**💡 Decisions Behind the Code**

This is defense-in-depth on top of the existing webhook signature verification. Signature verification prevents unsigned requests, but a valid signature from a misconfigured or compromised installation could still carry a repository name from a different organization. The organization prefix check ensures that even a fully authenticated webhook cannot trigger disk and CPU work for repositories the vault feature has no business touching.

**✅ What Was Implemented**

`WebhookRouter.ts` now extracts the organization prefix from the incoming repository name and compares it against the configured vault organization before calling the mirror refresh. Mismatched repositories are rejected with a structured warning log and the refresh is skipped. The check only applies to the vault push handler; other webhook paths are unchanged.

**📁 FILES**
- `backend/src/router/WebhookRouter.ts`

### 07 · Harden git mirror utility with cross-instance locking and stricter input validation `security`

**⚡ Why This Change**

The git mirror utility used only an in-process mutex to prevent concurrent clones and fetches of the same repository. In a multi-replica deployment, two server instances could simultaneously run git operations against the same on-disk mirror, and path and ref inputs were validated too loosely, allowing control characters and git-special sequences that could corrupt mirror state.

**💡 Decisions Behind the Code**

- **Redis lock outside the in-process mutex**: The in-process mutex is fast and sufficient for serializing callers within one process, but it provides no protection across replicas sharing the same filesystem mount. The Redis lock adds cross-instance coordination without removing the in-process layer, so single-replica deployments pay no extra Redis round-trips for the common case.
- **Explicit ref rule enumeration over relying on git rejection**: Letting git reject bad refs means the rejection happens after a subprocess is spawned, and the error message comes from git's internals rather than the application. Explicit validation at the boundary produces clearer errors, prevents the subprocess from being spawned at all, and makes the security boundary auditable without reading git source code.

**✅ What Was Implemented**

- `JolliVaultGitMirror.ts` gained a Redis-backed distributed lock wrapping the existing in-process mutex. The Redis lock uses a TTL of twice the git timeout and a wait budget of three times the git timeout, ensuring that a second replica waits rather than proceeding concurrently. The in-process mutex is retained as a fast inner layer to avoid Redis round-trips for callers within the same process.
- The ref validation function was extended to explicitly reject git-special sequences (`..`, `@{`, `//`), refs starting or ending with a dot, and refs ending with `/` or `.lock` — covering the key rules from the git ref-format specification rather than relying on git's own rejection as a backstop.
- The file path regex was tightened to reject all ASCII control characters (including carriage return, newline, and DEL), not just null bytes. A newline in a path passed to the tree-listing command would break line-by-line output parsing and could produce phantom entries.

**📁 FILES**
- `backend/src/util/JolliVaultGitMirror.ts`

### 08 · Require shared cache at startup and on vault sync requests to prevent silent data divergence `bugfix`

**⚡ Why This Change**

Vault sync relies on cross-instance locks and a shared pending-writes queue. If the cache layer fell back to an in-process store — because Redis was not configured or the cache was accessed before initialization completed — two devices would each write to their own isolated store and never converge, with no visible error to the operator or user.

**💡 Decisions Behind the Code**

- **Hard fail at startup for missing credentials**: Previously, missing vault configuration produced a warning on every request. Failing at boot makes the misconfiguration impossible to miss and prevents a partially-configured deployment from serving requests that will always fail. The trade-off is that a deployment with vault sync enabled but credentials not yet in place cannot start — which is the intended behavior for a feature that requires all three configuration values to function.
- **503 on in-process cache rather than silent degradation**: Allowing vault sync to proceed against a per-process cache would produce data loss that is invisible to both the user and the operator — each device's writes would appear to succeed but never reach the other device. A hard 503 with a clear message is safer than silent divergence, even though it means the feature is unavailable until Redis is configured.

**✅ What Was Implemented**

- `CacheService.ts` gained an `isSharedCacheAvailable()` export that returns true only when the cache is backed by a real shared store (Redis or MemoryDB). The fallback-to-in-process-store log was upgraded from a warning to an error so the misconfiguration is unmissable in production dashboards.
- `Config.ts` gained `validateVaultSyncRequirements()`, called at startup, which throws immediately if vault sync is enabled but the required GitHub App credentials or installation ID are missing. This replaces per-request warnings that were easy to miss.
- `MemoryBankSyncRouter.ts` checks `isSharedCacheAvailable()` on every vault request and returns a 503 if the cache is not shared, with a message explaining the requirement.

**📁 FILES**
- `backend/src/config/Config.ts`
- `backend/src/services/CacheService.ts`
- `backend/src/router/MemoryBankSyncRouter.ts`

### 09 · Fix vault flush scheduler to serialize concurrent flushes and retry on lock contention `bugfix`

**⚡ Why This Change**

The flush scheduler that writes pending web edits to GitHub could start two concurrent flushes for the same space if writes arrived quickly, and it silently dropped queued mutations when the plugin sync lock was busy rather than retrying them.

**💡 Decisions Behind the Code**

- **Per-slug in-flight tracking over a global mutex**: Vault sync serves multiple tenants and spaces from one process. A global lock would serialize flushes across all spaces, turning one slow GitHub call into a bottleneck for every user. Per-slug tracking confines the serialization to the one space that needs it.
- **Short back-off on lock contention rather than dropping**: The pending writes queue has a 30-minute TTL in the cache. If the plugin holds the lock for several minutes (a large initial sync) and the scheduler drops the slot, mutations queued during that window could expire before anything retries them. A 10-second back-off is short enough to retry well within the TTL window.

**✅ What Was Implemented**

- `VaultFlushScheduler.ts` now tracks in-flight flushes per space slug. A new flush request arriving while one is already running sets a "needs rerun" flag instead of starting a second timer; when the in-flight flush completes, the flag triggers a fresh debounce cycle.
- When the plugin holds the sync lock, the scheduler now arms a 10-second back-off timer instead of dropping the slot. This ensures queued mutations are retried before they age out of the cache, even if the user closes the browser tab immediately after editing.
- The docstring was corrected: it previously claimed the credentials endpoint uses `forceFlush`, but that endpoint calls the flush function directly because it already holds the plugin lock.

**📁 FILES**
- `backend/src/services/space-content/VaultFlushScheduler.ts`

### 10 · Fix vault write flusher to refresh mirror before consuming queue and harden error handling `bugfix`

**⚡ Why This Change**

The vault write flusher consumed the pending mutation queue before refreshing the local mirror, meaning a refresh failure after mutations were already dequeued could strand them permanently with no way to replay them. GitHub error response bodies were also being logged verbatim and included in thrown error messages, potentially leaking untrusted content.

**💡 Decisions Behind the Code**

- **Refresh before consume, not after**: If the mirror refresh fails after mutations are dequeued, there is no safe way to put them back — the queue is a Redis list and re-insertion would change ordering. Refreshing first means a failure leaves the queue untouched and the next scheduled flush will retry the whole batch cleanly.
- **Time-based lock extension over count-based**: The previous approach extended the lock after every N mutations, which worked well at high throughput but could leave the lock unextended for minutes during a slow flush (large files, rate-limited GitHub calls). Extending at half the TTL interval guarantees the lock is refreshed at least twice per TTL window regardless of how many mutations are processed.

**✅ What Was Implemented**

- `VaultWriteFlusher.ts` now refreshes the mirror with up to three retries (with increasing back-off) before consuming any pending mutations. If all retries fail, the queue is left intact and the entire snapshot is reported as failed, so the next flush replays it.
- The lock refresh interval was changed from count-based (every N mutations) to time-based (every half-TTL). A slow or uneven mutation cadence could previously allow the lock to expire between extensions; the time-based approach extends the lock on a predictable schedule regardless of throughput.
- A new `throwGithubApiError` helper sanitizes GitHub API error responses: the full body goes to a structured log entry, but the thrown error message contains only the HTTP status and a 200-character prefix, preventing untrusted GitHub response content from surfacing in client-facing error messages.
- The shared `GITHUB_API_BASE` constant and private `githubHeaders` function were removed from this file and replaced with imports from the new `JolliVaultGitHubApi` utility module.

**📁 FILES**
- `backend/src/services/space-content/VaultWriteFlusher.ts`
- `backend/src/util/JolliVaultGitHubApi.ts`

### 11 · Fix vault mirror content source to surface initialization errors and improve read reliability `bugfix`

**⚡ Why This Change**

The vault mirror content source was silently returning an empty file list when the local mirror could not be initialized, making it impossible to distinguish a real empty vault from a broken one. Several other reliability issues were also present: a non-deterministic sort order, no concurrency limit on blob reads, and no validation of cached data shapes.

**💡 Decisions Behind the Code**

- **Rethrow mirror init errors rather than returning empty**: Silently returning an empty tree on a disk or permissions error meant users would see their vault as empty with no indication anything was wrong. A 500 error is more disruptive but makes the problem visible to both the user and the operator, and it cannot be confused with a legitimately empty vault.
- **Per-blob error isolation over all-or-nothing reads**: A single corrupt blob in a large vault would previously cause the entire read to fail. Skipping corrupt blobs with a log entry means the rest of the vault remains accessible while the problem is recorded for investigation.
- **Optional snapshot parameter for backward compatibility**: Callers that only make one of the two reads and don't need cross-call consistency continue to fetch fresh from the store on each invocation. This avoids a breaking change to the interface while giving write-path callers the consistency guarantee they need.

**✅ What Was Implemented**

- `VaultMirrorContentSource.ts` now rethrows errors from mirror initialization instead of swallowing them and returning an empty tree. The "no commits yet" case (a brand-new vault before the first push) is handled separately by the ref-resolution step returning undefined, which is a distinct and legitimate empty state.
- Blob reads are now bounded to 8 concurrent workers, with per-blob error handling that logs and skips corrupt blobs rather than failing the entire tree. The sort order counter is now a monotonically incrementing value rather than a size-based calculation that could produce non-deterministic results during iteration.
- Cached snapshot rows are now validated against an expected shape before use. Rows that do not match are treated as cache misses rather than being cast to the expected type, preventing partial or stale cache entries from feeding malformed data downstream.
- `listVaultMirrorDocs` and `VaultMirrorRepoReader.read` were updated to accept an optional pre-fetched pending-mutations snapshot, enabling callers to pass a single consistent snapshot across multiple reads.

**📁 FILES**
- `backend/src/services/space-content/VaultMirrorContentSource.ts`
- `backend/src/services/space-content/VaultWriteAwareContentProvider.ts`

### 12 · Fix vault delete to fail clearly when local article record is missing `bugfix`

**⚡ Why This Change**

When a user deleted an article from a vault-backed space and the local tree cache had no record for that article, the delete operation silently routed to the wrong backend endpoint, causing the server to reject it, the optimistic removal to roll back, and the user to see a confusing, flaky-feeling failure with no explanation.

**💡 Decisions Behind the Code**

- **Fail loudly over silent fallback**: The previous code fell through to the soft-delete endpoint as a best-effort attempt, but that endpoint always fails for vault spaces, producing a misleading rollback. Throwing an explicit error surfaces the real problem immediately and prevents a confusing partial-success state from reaching the user.
- **Ref-based space access in the callback**: Rather than keeping the full space object in the callback's dependency list — which would churn the callback's identity on every parent re-render — a ref is used to read the current space value at call time. This matches the existing pattern used for sort mode and filters in the same hook, keeping downstream memo chains stable.

**✅ What Was Implemented**

- `useSpaceTree.ts`: The vault delete branch was restructured so that a missing doc record now throws an explicit error rather than falling through to the soft-delete path. The vault and non-vault branches are now fully separated with no shared fallback.
- `useSpaceTree.test.ts`: The test covering this edge case was rewritten to assert the new defensive throw and confirm that neither delete endpoint is called when the doc record is absent.

**📁 FILES**
- `frontend/src/hooks/useSpaceTree.ts`

### 13 · Fix vault lock errors swallowed during article delete due to wrong error shape `bugfix`

**⚡ Why This Change**

When a user tried to delete an article while a vault sync was in progress, the server returned a "vault locked" response, but the client had no way to distinguish it from any other error. The result was a generic delete-failed message appearing alongside the syncing banner — contradictory feedback that left the user unsure what had actually happened.

**💡 Decisions Behind the Code**

- **Structured errors over plain errors**: Every other method in the client file already used the shared error helper to produce typed errors with status and code fields. Using a bare untyped error in the lock status method meant the hook consuming it could not distinguish a 401 from a 500 from a 423, and all failures were treated identically. Aligning to the existing pattern restores that distinction with no new abstraction.
- **Branch on vault-locked in the delete handler**: Rather than letting a 423 surface as a generic delete failure, the handler now recognizes it as a known transient state and activates the existing lock UI. This avoids showing two contradictory status messages at once and gives the user actionable context — the sync will finish and they can retry.

**✅ What Was Implemented**

- `SpaceClient.ts`: `getVaultLockStatus` was changed to use the shared error-throwing helper used by every other method in the file, so non-OK responses now produce a structured error object with a status code and error code rather than a plain untyped error.
- `ArticleDraft.tsx`: The delete error handler now checks for a vault-locked error code specifically. When detected, it activates the lock banner and shows the vault-locked description instead of a generic failure message, eliminating the contradictory UI state.
- `SpaceClient.test.ts`: The error assertion for the 500 case was updated to match the new structured error message format consistent with the rest of the file.

**📁 FILES**
- `common/src/core/SpaceClient.ts`
- `frontend/src/ui/ArticleDraft.tsx`

### 14 · Fix vault lock state hook to preserve locked status through network interruptions `bugfix`

**⚡ Why This Change**

The browser-side hook that tracks whether a vault space is locked by the sync plugin was clearing the locked state whenever a status probe failed due to a network error. This meant a user's editor could silently re-enable editing during a network interruption while the plugin was still actively syncing, creating a data loss window.

**💡 Decisions Behind the Code**

- **Preserve locked state on network failure rather than clearing it**: The previous behavior optimistically assumed a probe failure meant the plugin was gone. In practice, a brief network interruption is far more common than the plugin disappearing, and the cost of a false "unlocked" — user edits overwritten by the plugin — is much higher than the cost of a false "locked" — user waits a few extra seconds. Exponential back-off limits probe frequency during sustained outages without abandoning the check entirely.
- **Exponential back-off over fixed polling interval**: Fixed-interval retries during a sustained outage generate unnecessary traffic and log noise. Exponential back-off with a 5-minute cap means a device that loses connectivity for an extended period settles into a low-frequency check rather than hammering the server, while still recovering promptly when connectivity returns.
- **Stabilize callback via ref rather than memoizing on a primitive**: Passing a primitive boolean directly would have required threading an additional value through the hook's public interface. Using a ref keeps the change entirely internal, matches the pattern already established in the tree hook for sort mode and filters, and avoids any API surface change for callers.

**✅ What Was Implemented**

- `UseVaultLockState.ts`: The hook no longer clears the locked state on probe failure. Failures increment a counter, and the probe interval grows exponentially (doubling each failure, capped at 5 minutes) rather than retrying at a fixed rate. A successful probe resets the counter and returns to the normal polling interval.
- A ref is introduced to hold the current vault-space flag so that the `markLocked` callback reads from the ref at call time rather than closing over the value at creation time, allowing its dependency list to be empty and its identity to remain stable across re-renders.
- The effect dependency list was narrowed to the space identifier and vault status flag rather than the full space context object, preventing unrelated re-renders from tearing down and restarting the polling chain.
- For non-vault spaces, the locked state is only updated when it is currently true, avoiding redundant state updates that could trigger unnecessary re-renders in parent components.

**📁 FILES**
- `frontend/src/hooks/UseVaultLockState.ts`

### 15 · Cross-device Personal Memory Bank vault sync infrastructure `feature`

**⚡ Why This Change**

Users needed their personal notes to stay in sync across multiple devices, with no mechanism for the plugin on one machine to see edits made on another device or through the web interface.

**💡 Decisions Behind the Code**

- **GitHub App with scoped installation tokens over per-user OAuth**: End users never need a GitHub account and never interact with GitHub directly. The backend holds a single App private key and mints short-lived, single-repository tokens on demand, eliminating OAuth flows, user-to-repo permission mappings, and outside-collaborator grants.
- **System git CLI over a JavaScript git library**: The plugin invokes the system git binary via child process rather than bundling a JavaScript implementation. The target audience is developers who universally have git installed, and the native binary provides the strongest protocol compatibility and best performance for large files. Bundling a native library would have required per-platform compilation and ongoing CVE tracking inside the plugin itself.
- **Vault binding stored in space metadata rather than a dedicated database column**: Stamping `metadata.vault` on an existing personal space decouples the provisioning event from space creation and avoids a schema migration touching every space row. The web layer strips this field on update requests so clients cannot forge or clear a vault binding without going through the provisioning service.
- **Plugin-driven migration flow over a backend background job**: The backend exposes raw primitives (export legacy content, flip backing type) and lets the plugin orchestrate the migration sequence. This keeps the migration observable and resumable from the client side, avoids background-job complexity on the server, and means a failed mid-migration state is recoverable simply by re-running the plugin sync.
- **Idempotent provisioning over stateful tracking**: Every call to the credentials endpoint re-checks GitHub for repo existence rather than storing a provisioned flag in the database. This means the endpoint self-heals if a repo is manually deleted; a dedicated migration-state table was explicitly rejected as unnecessary complexity since the space's vault metadata already encodes the authoritative state.

**✅ What Was Implemented**

- New sync endpoints (`/api/mb-sync/credentials`, `/notify-push`, `/legacy-content`, `/complete-migration`, `/ai-merge`) were introduced in `MemoryBankSyncRouter.ts`, backed by a bare git-mirror layer with Redis tree caching, a Redis-backed pending-writes queue with debounced flusher for web edits, and a unified lock store preventing concurrent plugin and web sessions from writing simultaneously.
- `JolliVaultProvisioningService.ts` handles dynamic per-user private repository creation under the sync GitHub organization using idempotent repo-creation logic: it calls `GET /repos/{org}/{repo}` first and only issues `POST /orgs/{org}/repos` on a 404, with a 422 race-condition guard that re-checks existence before throwing.
- Vault binding state is stored in `space.metadata.vault` rather than a dedicated column; `SpaceRouter.ts` strips that field on PATCH requests to prevent client-side hijacking.
- Installation tokens issued to the plugin are scoped to a single repository with only contents-write and metadata-read permissions, passed via git's extra-header mechanism rather than embedded in URLs.
- A new `MEMORY_BANK_SYNC` API key scope was added, five new environment variables were added to the config schema, and a master feature-flag switch returns 503 on all endpoints when disabled.

**📋 Future Enhancements**

- Switch bulk vault blob reads from serial per-file git invocations to a batched approach for vaults with very large numbers of files (explicitly deferred, follow-up ticket recommended).
- Remove the sync scope from the default API key scope set so new keys must explicitly opt in — tracked as JOLLI-1349.

**📁 FILES**
- `backend/src/router/MemoryBankSyncRouter.ts`
- `backend/src/services/JolliVaultProvisioningService.ts`
- `backend/src/config/Config.ts`
- `backend/src/middleware/ApiKeyScopes.ts`
- `backend/src/dao/SpaceDao.ts`

### 16 · Redis-cached local git mirror as web UI read path for vault spaces

**⚡ Why This Change**

After the sync endpoints were working, the team questioned whether the existing cached index table used by other git-backed spaces was the right read path for vault content in the web UI, or whether reading directly from the local git mirror would be simpler and more correct.

**💡 Decisions Behind the Code**

- **Git mirror plus Redis over the shared index table**: The shared index table is a cache of git repo contents maintained by a background reindex job. For vault spaces it introduced a stale-data window and required a rebuild of potentially hundreds of rows

**✅ What Was Implemented**

- `VaultMirrorContentSource` was introduced as a new content provider for personal git-backed spaces. It reads the file tree directly from the local bare mirror using `git ls-tree` and `git cat-file --batch`, caches the result in Redis under a commit-SHA-versioned key, and falls back to re-reading the mirror on a cache miss.
- `SpaceContentProviderFactory` routes personal-plus-git spaces to this provider while leaving all other git-backed spaces on the existing path.
- The temporary bridge that had been writing vault file metadata into the shared index table was removed from the ingest service, along with its associated database cleanup migration.
- A pending-mutation overlay was added to both the tree listing and the repo reader used by search, so web edits appear immediately in the UI without waiting for the debounce flush to commit them to git.
- Two new exported interfaces — `VaultMirrorSnapshot` and `VaultMirrorRepoReader` — define the vault-specific read contract; `createVaultMirrorRepoReader` returns `VaultMirrorRepoReader` instead of the article-git reader type, and `read()` takes no arguments, capturing repo info from `space.metadata.vault.repo` at construction time via closure.

---

*Generated by Jolli Memory · June 3, 2026 at 8:46 PM*