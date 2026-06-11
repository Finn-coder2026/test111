---
commitHash: f174ae79993de4feafdd862b035c1e1f13df6dd1
branch: JOLLI-1577-release-personal-space-write-lock
author: foster.han
date: 2026-05-29T02:24:12.000Z
type: commit
commitType: amend
---
# Closes JOLLI-1577: Add vault history, real-time lock sync, and release-lock endpoint; Fix vault write-lock correctness for delete conflicts, history pagination, and commit timestamps

- **Commit:** `f174ae79993de4feafdd862b035c1e1f13df6dd1`
- **Branch:** `JOLLI-1577-release-personal-space-write-lock`
- **Author:** foster.han
- **Date:** May 29, 2026 at 11:46 AM
- **Duration:** 2 days (May 28, 2026 — May 29, 2026)
- **Changes:** 46 files changed, +6177 insertions, −756 deletions
- **Conversations:** 34 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2424](https://jolli.ai/very/articles?doc=2424)

---

## Plans & Notes (4)

- Personal Memory Bank — 跨设备同步配置指南
- Plan: Inline Article Comments for Vault Personal Spaces
- [JOLLI-1577 — Release Personal Space write-lock on every sync round outcome](https://jolli.ai/very/articles?doc=2422)
- [Refactor VaultWriteFlusher: replace GitHub Contents API with local git plumbing](https://jolli.ai/very/articles?doc=2423)

## Quick recap

The history panel in the web app now shows version history for documents stored in personal vault spaces. Each entry in the list corresponds to a git commit on the vault mirror, and clicking an entry opens the same diff dialog used for regular documents. The ownership check built into the history endpoint ensures that vault history for one user's personal space is never accessible to other members of the same organization, even if they can construct a plausible document identifier.

Lock state changes in vault spaces now propagate to sibling browser tabs over a live event stream rather than waiting for the next polling cycle. When one device acquires or releases the sync lock, other open tabs update their banner within a single network round-trip. The stream also re-checks the viewer's space permission on each keep-alive tick, closing the connection immediately if access is revoked while the stream is open.

Documents saved in vault-backed spaces no longer write redundant history rows to the database. The git commit log is the authoritative record for vault documents, and the database tables that back the non-vault history feature are now skipped entirely on every vault save path.

The developer completed cross-replica delivery of vault sync-lock notifications. Previously, when one browser triggered a lock change on a backend server, other browsers connected to different servers had to wait up to 30 seconds for their "another device is syncing" banner to update. Lock events now travel through a shared real-time messaging channel, reaching all connected browsers within a single network round-trip regardless of which server handled the original lock operation. The backend publishes each lock change through two paths simultaneously: directly to browsers on the same server, and through the shared channel for everyone else. The browser-side hook was updated to prefer the shared channel when it is available, falling back automatically to the direct server connection when the channel is unreachable or not configured.

A page-refresh navigation bug was also fixed. Visiting a link to an article in a company space and then refreshing the page previously left the user stranded on their personal space, with no article content visible. The fix identifies whether a document identifier in the URL belongs to the personal vault or to a real database record, and only skips the cross-space lookup when the identifier matches the vault's synthetic format. Real article links now correctly navigate back to the company space after a refresh.

This commit addressed three correctness problems discovered during a code review of the vault write-lock system. The most serious issue was that failed background flushes of pending edits would silently strand those edits in temporary storage until they expired, because the scheduler only knew how to retry when a plugin was actively holding the lock — not when a network or server error caused the flush itself to fail. A second high-priority bug meant that the real-time lock status display in the UI could freeze permanently on stale data after a hub disconnection, because the system was treating "subscription created" as equivalent to "stream is live" and stopping its polling fallback too early. A third, lower-severity issue made it impossible to observe in logs when a plugin's coordination lock had silently expired mid-flight. All three were fixed with targeted changes to the scheduler, the real-time client, and the sync router, each accompanied by new tests pinning the corrected behavior.

---

## E2E Test (3)

### 1. Vault document version history panel

**Preconditions:** Have a personal vault space with at least one document that has been saved or edited more than once.

**Steps:**
1. Open the app and navigate to your personal vault space.
2. Open a document that has been edited at least twice.
3. Open the document's history panel (look for a "History" or clock icon in the toolbar or sidebar).
4. Check that a list of past versions appears, each showing a date and author name.
5. Click on one of the older versions in the list.
6. Verify that the content of that older version is displayed in the diff or preview area.

**Expected Results:**
- The history panel shows a list of past saves for the vault document, with dates and author names visible.
- Clicking an older version opens a readable snapshot of the document content at that point in time.
- No error messages or blank panels appear.

### 2. Real-time lock banner updates across multiple browser tabs

**Preconditions:** Have a personal vault space set up. Open the same vault space in two separate browser tabs (or two different browsers logged in as the same user).

**Steps:**
1. In the first tab, start a vault sync or begin editing so that the sync lock is acquired (the "another device is syncing" banner should appear in the second tab).
2. Watch the second tab without refreshing it.
3. Verify that the "another device is syncing" banner appears in the second tab within a few seconds — without needing to refresh.
4. In the first tab, finish the sync or stop editing so the lock is released.
5. Watch the second tab again without refreshing.
6. Verify that the banner disappears in the second tab within a few seconds.

**Expected Results:**
- The "another device is syncing" banner appears in the second tab promptly (within a few seconds) when the first tab acquires the lock — no manual refresh needed.
- The banner disappears from the second tab promptly after the first tab releases the lock — no manual refresh needed.

### 3. Refreshing a shared article URL lands on the correct company space

**Preconditions:** Have access to at least one company (shared) space with an article in it, and also have a personal vault space.

**Steps:**
1. Open the app and navigate to a company space.
2. Open any article in that company space and copy the URL from the browser address bar.
3. Paste that URL into a new browser tab and press Enter to open it.
4. Once the article loads, press the browser's Refresh button (or press F5).
5. Wait for the page to finish loading.
6. Verify that the same article content is still displayed and the app is showing the company space — not your personal vault space.

**Expected Results:**
- After refreshing, the app stays on the company space and displays the correct article content.
- The personal vault space is not shown instead of the company space.
- No "article not found" or blank content state appears.

---

## Source Commits (3)
- `f0a7eb07` Part of JOLLI-1577: Fix vault write-lock correctness for delete conflicts, history pagination, and commit timestamps  _(+279 −47 · 9 turns · May 29, 2026)_
- `2a96fa56` Part of JOLLI-1577: Add Mercure cross-replica fan-out for vault lock events  _(+565 −86 · 8 turns · May 28, 2026)_
- `a85c756a` Part of JOLLI-1577: Fix diff arg order, test stubs, and minor formatting  _(+40 −15 · 4 turns · May 28, 2026)_

---

## Summaries (10)

### 01 · Vault personal space version history via git log `feature`

**⚡ Why This Change**

The history panel in the web app had no way to show version history for documents stored in a personal vault space. Vault documents are tracked by git commits rather than database records, so the existing history endpoint could not serve them.

**💡 Decisions Behind the Code**

- **Same endpoint, dual dispatch**: Routing vault history through the existing `/doc-histories` endpoint rather than a new vault-specific route means the frontend's `HistoryPanel` fetch logic needs no branching on space type. The trade-off is a more complex query-param parser on the backend, but it keeps the API surface small and avoids duplicating pagination, error handling, and auth middleware.
- **userId passed to SpaceDao at every vault access point**: Personal vault spaces are only visible to their owner; passing the authenticated user id into every `getSpace` call lets the DAO enforce that isolation without the router needing to re-implement ownership logic. The alternative — checking `space.ownerId === userId` in the router — would duplicate a rule that already lives in the DAO and could drift.
- **Lazy mirror clone before every git read**: Calling `ensureMirrorExists` before `listMirrorCommits` or `resolveMirrorRef` means a freshly provisioned replica that has never seen a given repo will clone on demand rather than returning a 500. The cost is one extra filesystem check per request on warm replicas, which is negligible compared to the git-log walk that follows.

**✅ What Was Implemented**

- `DocHistoryRouter.ts` was extended to accept a `jrn` + `path` query pair as an alternative to `docId`. When a vault-shaped identifier is detected, `listVaultHistory` walks the git mirror's commit log for that file, maps commits to the existing paginated summary shape, and returns the same JSON envelope the frontend already consumes. A companion `handleVaultDetail` function handles the `GET /:id` detail endpoint when the id carries a `vault-<sha>` prefix, reading the file content at that commit from the mirror and packaging it as a `DocHistoryDetailResponse`.
- Both new code paths enforce personal-space ownership by passing the authenticated user's id to `SpaceDao.getSpace`, so a tenant member cannot read another user's vault history by constructing a synthetic identifier. A JRN-to-path digest cross-check (`syntheticGitSpaceJrn` re-derivation) closes a second gap where a caller could supply a valid JRN for one document but a path belonging to a different document.
- `DocHistoryRouter.test.ts` gained a dedicated "vault branch — security & wiring" suite covering the 401 (no session), 404 (wrong user), lazy-clone ordering, and detail endpoint variants.

**📋 Future Enhancements**

Multi-instance deployments: the git mirror and the in-process event bus are both local to one replica. A Mercure (or equivalent pub/sub) layer is needed before vault lock events and history reads are consistent across horizontally scaled instances. This was explicitly deferred in the commit.

**📁 FILES**
- `backend/src/router/DocHistoryRouter.ts`
- `backend/src/router/DocHistoryRouter.test.ts`

### 02 · SSE stream for vault lock state changes on sibling devices `feature`

**⚡ Why This Change**

When one device acquired the vault sync lock, other open browser tabs had to wait up to 30 seconds for their polling cycle to notice and show the "another device is syncing" banner. The same delay applied when the lock was released, leaving the banner visible long after the other device had finished.

**💡 Decisions Behind the Code**

- **Publish from call sites, not from lock primitives**: Events are emitted at the route-handler and flusher level rather than inside the lock store's acquire/release methods. This produces coarser granularity with fewer spurious events during rapid web-mutation churn, and keeps the lock store itself free of SSE concerns so it stays testable in isolation.
- **In-process bus only, Mercure deferred**: The event bus is intentionally scoped to a single process. Multi-instance consistency via Mercure (the existing comment-events parallel) is a follow-up. The local fast path covers the dominant single-instance deployment and avoids introducing a new infrastructure dependency in this iteration.

**✅ What Was Implemented**

- `VaultLockEventBus.ts` introduces an in-process subscriber registry keyed by tenant and space slug. Lock-handling call sites (the sync route handlers and the write flusher) publish `lock_acquired`, `lock_extended`, and `lock_released` events to all registered subscribers for that space.
- `SpaceRouter.ts` adds a `GET /spaces/:id/vault-lock-events` SSE endpoint that registers a subscriber, sends an initial `connected` event, and starts keep-alive heartbeats with per-tick permission revalidation. If `articles.view` is revoked while a stream is open, the next heartbeat closes the connection (fail-closed).

**📁 FILES**
- `backend/src/services/space-content/VaultLockEventBus.ts`
- `backend/src/router/SpaceRouter.ts`

### 03 · Skip duplicate database history rows for vault-backed documents `performance`

**⚡ Why This Change**

Every time a document in a vault space was saved, the backend was writing both a git commit (the vault's source of truth) and a redundant database history row. These rows were never read for vault documents and represented pure write amplification.

**💡 Decisions Behind the Code**

The check is placed at each call site in the router rather than inside the DAO or history service. This keeps the vault-awareness boundary at the routing layer where space context is already available, avoids threading vault knowledge into shared lower-level services, and makes each skip point explicit and independently auditable.

**✅ What Was Implemented**

- `DocRouter.ts` gained an `isVaultBackedSpaceId` helper that checks whether a document's space is a personal vault space. Three save paths — document creation, inline update, and the `syncDocHistoryAndChangeset` helper — now call this check and skip the `doc_histories` insert and `sync_commit_files` changeset row when it returns true.
- The function is defensive: if the space cannot be loaded it returns false, so the write still proceeds via the content provider and no data is lost.

**📁 FILES**
- `backend/src/router/DocRouter.ts`

### 04 · Real-time lock status now syncs across multiple server instances `feature`

**⚡ Why This Change**

The vault sync-lock event bus only delivered notifications to browsers connected to the same backend server. In a multi-server deployment, a lock change on one server would not reach browsers connected to a different server, leaving them showing a stale "another device is syncing" banner for up to 30 seconds.

**💡 Decisions Behind the Code**

- **Dual delivery path over replacing the in-process bus**: The in-process subscriber map was kept as the primary fast path rather than routing everything through Mercure. A Mercure hub outage would otherwise silence all real-time lock updates; keeping the map means same-replica browsers still get instant updates even when the hub is unreachable, and the 30-second polling fallback covers the remaining gap.
- **Mercure over Redis pub/sub for cross-replica delivery**: The codebase already uses Mercure for comment events, so adding vault-lock events to the same infrastructure avoids introducing a second transport layer. Using Redis pub/sub would have required each backend instance to proxy events into its own in-process map, duplicating logic and creating two divergent real-time delivery systems to maintain.
- **Ownership check at token-mint time, not at subscribe time**: The subscriber token is refused at the moment the browser requests it if the space cannot be found for the authenticated user. A Mercure topic persists for the token's full lifetime, so issuing a token for the wrong space would grant background access well beyond the originating request — refusing early is the only safe boundary.

**✅ What Was Implemented**

- Extended `MercureService` with `getVaultLockTopic(spaceSlug)` and `publishVaultLockEvent(spaceSlug, eventType, data)`. The topic is scoped under the tenant/org prefix (`<tenant-org>/vault-locks/<slug>`) and published as a private named SSE event, matching the shape already used for comment events. Changes in `backend/src/services/MercureService.ts`.
- Updated `VaultLockEventBus.publishVaultLockEvent` in `backend/src/services/space-content/VaultLockEventBus.ts` to fire both paths on every publish: the existing in-process subscriber map (same-replica fast path) and the new Mercure publish (cross-replica fan-out). Mercure failures are caught, logged, and swallowed so a hub outage never breaks same-replica delivery. An empty `schemaName` skips Mercure entirely to prevent cross-tenant topic leakage.
- Added `MercureRouter` handling for the new `"vault-lock"` subscription type in `backend/src/router/MercureRouter.ts`. The handler resolves the space via `SpaceDao.getSpace(id, userId)` before minting a subscriber token, enforcing ownership isolation: a request for another user's personal vault returns 404 and no token is issued.

**📋 Future Enhancements**

Frontend subscription to the Mercure vault-lock topic was noted as a separate follow-up step at the end of the first implementation pass (before it was subsequently completed in the same session).

**📁 FILES**
- `backend/src/services/MercureService.ts`
- `backend/src/services/space-content/VaultLockEventBus.ts`
- `backend/src/router/MercureRouter.ts`

### 05 · Browser subscribes to cross-replica lock events via Mercure when available `feature`

**⚡ Why This Change**

After the backend gained the ability to publish lock events through Mercure, the browser-side hook still only opened a direct connection to the server it happened to be talking to. A lock change published on a different server would not reach the browser in real time even with the new backend wiring in place.

**💡 Decisions Behind the Code**

- **Mercure-first with silent fallback over always-open dual connections**: The hook opens only one connection at a time rather than running Mercure and the direct endpoint in parallel. Running both would deliver every event twice and, more critically, a Mercure stream closing on hub outage would leave a stale direct connection still reporting healthy — masking the degraded state rather than recovering from it.
- **Shared event-dispatch function for both paths**: Mercure delivers events as JSON payloads with a `type` field in the data, while the direct endpoint uses named SSE event types. Both paths were wired to the same internal dispatcher so the state-update logic only exists once and both delivery channels produce identical UI behavior.

**✅ What Was Implemented**

- Rewrote the subscription setup in `frontend/src/hooks/UseVaultLockState.ts` to attempt a Mercure subscription first. If Mercure is enabled and the token mint succeeds, no direct server-sent event connection is opened. If Mercure is unavailable, disabled, or the token request fails, the hook falls back to the existing direct connection endpoint. Both paths share the same event-dispatch logic.
- Extended the `MercureSubscribeOptions` type union in `common/src/core/MercureClient.ts` and the corresponding frontend hook type to include `"vault-lock"`, allowing the shared client to request and hold a vault-lock subscription token.

**📁 FILES**
- `frontend/src/hooks/UseVaultLockState.ts`
- `common/src/core/MercureClient.ts`

### 06 · Space navigation bug: refreshing a shared article URL landed on wrong space `bugfix`

**⚡ Why This Change**

Opening a link to an article in a company space and then refreshing the page caused the app to stay on the user's personal space instead of switching back to the company space. The article could not be found there, so the page showed no content.

**💡 Decisions Behind the Code**

A threshold-based heuristic was chosen over simply removing the early return entirely. Removing it would cause every page refresh inside a personal vault to fire an unnecessary failed lookup request. The synthetic identifiers are derived from a hash truncated to 31 bits, so roughly 99% of them fall above the chosen threshold, while real database auto-increment IDs stay well below it for the foreseeable future. The small fraction of synthetic IDs that fall below the threshold produce one harmless failed request, which the existing error handler already absorbs.

**✅ What Was Implemented**

Added `isLikelySyntheticVaultDocId(id)` helper in `frontend/src/ui/Spaces.tsx`. The existing early-return guard that skipped cross-space lookup when the current space was a personal vault now also checks whether the document ID in the URL looks like a real database ID (below a threshold of 16,777,216). IDs below the threshold proceed to a normal lookup; only large IDs — which match the statistical distribution of the synthetic identifiers used inside personal vaults — trigger the early return.

**📁 FILES**
- `frontend/src/ui/Spaces.tsx`

### 07 · Failed vault flushes now retry with back-off instead of silently stranding edits `bugfix`

**⚡ Why This Change**

When a background flush of pending edits failed due to a transient error (network blip, server rejection), the scheduler had no mechanism to retry — it only knew how to reschedule when a plugin was actively holding the lock. Edits would sit in temporary storage until they expired or the user made another change, risking silent data loss for users who stopped editing after a failed save.

**💡 Decisions Behind the Code**

- **Bounded retries over infinite loop**: Capping retries at five attempts was chosen to distinguish transient failures (which self-heal within the back-off window) from permanent ones (auth revoked, unresolvable conflict). An infinite retry loop would mask permanent failures and consume resources; giving up loudly after a fixed ladder makes the failure observable and actionable without requiring manual intervention for transient cases.
- **Exponential back-off over fixed interval**: The doubling delay (15s base, 4m cap) was chosen so that a burst of transient errors — such as a GitHub outage — doesn't hammer the upstream service, while still resolving well inside the 30-minute storage expiry. A fixed short interval would create unnecessary load during sustained outages; a fixed long interval would leave edits stranded longer than necessary for quick recoveries.
- **Fresh edit resets the counter**: Allowing a new user edit to supersede any in-progress retry and reset the failure count avoids a scenario where a user who resumes editing inherits a nearly-exhausted retry budget from a prior failure. The re-queued mutations are already in storage and will be included in the next flush, so no data is lost by resetting.

**✅ What Was Implemented**

- `VaultFlushScheduler.ts` was extended with a `scheduleFollowUp` helper that distinguishes three outcomes: plugin-lock-busy (existing short fixed retry), push/lock failure with re-queued mutations (new bounded exponential back-off), and clean success (counter reset). The back-off ladder runs 15s → 30s → 1m → 2m → 4m across up to five attempts, keeping retries well inside the 30-minute pending-write expiry window.
- After five consecutive failures the scheduler gives up and emits an error-level log entry naming the space and mutation count, so a permanent failure (auth error, unresolved conflict) surfaces in observability tooling rather than looping forever or disappearing silently.
- A fresh incoming edit during any retry window supersedes the back-off timer and resets the failure counter, so normal editing flow is unaffected and the re-queued mutations ride along on the next debounced flush.

**📁 FILES**
- `backend/src/services/space-content/VaultFlushScheduler.ts`

### 08 · Real-time lock status polling now stays active until the stream is confirmed open `bugfix`

**⚡ Why This Change**

The UI component tracking vault lock state would stop its polling fallback as soon as the real-time subscription call returned, even though that call completes at construction time — not when the underlying connection is actually established. Worse, when the connection later dropped, the system relied on an error callback that never fires under the default infinite-retry configuration, so the polling fallback was never restored and the UI could freeze permanently on stale lock state.

**💡 Decisions Behind the Code**

- **Gate health on confirmed open, not on subscription creation**: The root cause was conflating "the subscription object exists" with "the stream is connected." Waiting for the `open` event is the only reliable signal that data will actually flow, so suspending the polling fallback before that point is always premature — even if the hub is reachable, there is a window between construction and connection where polling is the only source of truth.
- **Resume polling on reconnecting rather than on error**: The resilient EventSource retries indefinitely by default, which means the terminal error callback never fires during a normal outage. The `reconnecting` event is the only signal dispatched on a transient drop, so it is the correct hook for restoring the polling fallback. Using `onError` alone (the prior approach) left an unbounded gap where the UI had no live data source.

**✅ What Was Implemented**

- `MercureClient.ts` gained an optional `onOpen` callback wired to the EventSource `open` event, which fires on first connect and on every successful reconnect. The existing `subscribe()` promise was explicitly documented as resolving at construction time, not connection time, to prevent future callers from making the same assumption.
- `UseVaultLockState.ts` was updated to remove the eager "mark healthy" call that fired immediately after subscription. Polling now continues until `onOpen` confirms the stream is live. A new `onReconnecting` handler marks the stream unhealthy and resumes polling whenever a transient drop occurs, closing the gap left by the error callback that only fires on terminal (max-retry) failures.

**📁 FILES**
- `common/src/core/MercureClient.ts`
- `frontend/src/hooks/UseVaultLockState.ts`

### 09 · Release-lock endpoint and configurable vault write size caps `feature`

**⚡ Why This Change**

There was no dedicated HTTP endpoint to explicitly release the vault sync lock, and no way to configure the maximum file or push size limits for the vault write path without redeploying with code changes.

**💡 Decisions Behind the Code**

Defaults were chosen to match the existing undocumented behavior (the mirror's git timeout and lock TTL implied these limits implicitly). Making them explicit environment variables lets operators tighten the limits for constrained deployments or loosen them for large-file workflows without a code change.

**✅ What Was Implemented**

- `Config.ts` adds two environment-variable-backed settings: `VAULT_MAX_FILE_BYTES` (default 95 MB) and `VAULT_MAX_PUSH_BYTES` (default 256 MB). These cap individual file size and total push size respectively, with the push limit intended to keep a single git push within the mirror lock TTL.

**📁 FILES**
- `backend/src/config/Config.ts`

### 10 · Lost coordination lock during plugin sync handoff is now logged instead of silent `bugfix`

**⚡ Why This Change**

When a plugin's coordination lock expired mid-flight and another session took over, the sync endpoint would silently accept the plugin's completion notification and return success regardless. There was no way to observe in logs that a lock handoff had occurred unexpectedly, making it difficult to diagnose coordination issues in production.

**💡 Decisions Behind the Code**

- **Log warning rather than return an error**: A code review suggestion proposed returning a conflict error to force the client to re-synchronize, but this was rejected after examining what the endpoint actually does: it only reads and validates data that was already committed to version control by the time the call arrives. Returning an error after the push has already landed cannot undo anything, and the version-control layer already forces reconciliation on conflict at push time. A warning log achieves observability without introducing a spurious error that would confuse clients into unnecessary re-pulls.

**✅ What Was Implemented**

Added a warning-level log entry in `MemoryBankSyncRouter.ts` on the post-binding notify path when the owner-checked lock release returns false, recording the user and space identifiers. The endpoint continues to return success because the underlying data integrity guarantee comes from the version-control layer's rejection of conflicting pushes, not from the coordination lock.

**📁 FILES**
- `backend/src/router/MemoryBankSyncRouter.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:06 PM*