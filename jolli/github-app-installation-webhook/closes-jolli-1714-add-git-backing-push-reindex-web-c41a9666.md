---
commitHash: c41a9666df55c23d956959baa61dbda8968b0515
branch: github-app-installation-webhook
author: foster.han
date: 2026-06-09T12:16:36.000Z
type: commit
commitType: amend
---
# Closes JOLLI-1714: Add git-backing push-reindex webhook endpoint and consumer jobs

- **Commit:** `c41a9666df55c23d956959baa61dbda8968b0515`
- **Branch:** `github-app-installation-webhook`
- **Author:** foster.han
- **Date:** June 10, 2026 at 9:38 AM
- **Duration:** 1 day
- **Changes:** 21 files changed, +1299 insertions, −278 deletions
- **Conversations:** 29 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2472](https://jolli.ai/very/articles?doc=2472)

---

## Plans & Notes

- [Plan: Git-Backing GitHub App — Harden install→storage flow & split webhook](https://jolli.ai/very/articles?doc=2473)

## Quick recap

A dedicated webhook endpoint for the git-backing writeback GitHub App was added, separating its traffic entirely from the docs-source App's webhook stream. Previously both Apps shared a single endpoint verified against multiple secrets; now the git-backing endpoint verifies only its own secret and forwards only push events under a namespaced event name, preventing the two Apps' consumers from ever cross-firing. When a customer pushes to a repository that backs one or more spaces, a new event-triggered job picks up the push immediately and enqueues a publish for each affected space, rather than waiting up to 30 minutes for the next scheduled scan. The shared per-space publish enqueue logic was consolidated into a single helper used by both the scheduled scan and the new push-triggered path.

A security fix closed a repository leak in the Automation settings dialog. The "Add sources" picker was returning integrations from all configured GitHub Apps — including the git-backing and vault Apps — exposing repositories from other tenants' personal spaces and storage configurations. The endpoint now filters to the core docs-source App only before responding, with the filter keyed on the core App's ID rather than the git-backing flag, ensuring vault App repositories are excluded as well.

The install callback flow for git-backed spaces was hardened so space owners who do not hold org-level permissions no longer receive a confusing access-denied error after installing the GitHub App. The callback now always takes the space-scoped path, and a failed or invalid installation redirects back to the storage settings page with a contextual error message rather than dropping the user at the tenant root. The repository picker on that page also gained bounded retry logic with backoff, replacing the previous behavior of silently showing an empty dropdown when GitHub's repository list had not yet propagated after a fresh installation.

---

## E2E Test (4)

### 1. Push to git-backed repo triggers immediate space update

**Preconditions:** Have a space with git-backing configured and connected to a GitHub repository. Know the branch that the space is backed by (e.g. "main").

**Steps:**
1. Open the space in the app and note the current content visible in the space.
2. On GitHub, push a small change (e.g. edit a file) directly to the backed branch of the connected repository.
3. Wait approximately 60 seconds (do not wait the full 30 minutes the old cron would require).
4. Refresh the space in the app.
5. Check whether the content in the space reflects the change you just pushed.

**Expected Results:**
- The space should display the updated content within about a minute of the push, without needing to wait up to 30 minutes for the scheduled scan to run.

### 2. "Add sources" dialog no longer shows git-backing or vault repositories

**Preconditions:** Have a space where the git-backing GitHub App and/or a vault App are installed alongside the main docs-source App. At least one repository should be accessible via the git-backing App.

**Steps:**
1. Open any space in the app and go to its Automation settings tab.
2. Click "Add sources" (or the equivalent button to open the source picker dialog).
3. Look through the list of available GitHub repositories shown in the picker.
4. Check whether any repositories belonging to the git-backing writeback App or vault App appear in the list.

**Expected Results:**
- Only repositories from the core docs-source GitHub App should appear in the picker.
- Repositories associated with the git-backing or vault Apps should not be visible, preventing users from accidentally selecting repositories that belong to other tenants' configurations.

### 3. Git-backing App install callback gives contextual error on the storage settings page

**Preconditions:** Have a space with storage settings accessible. Be ready to simulate or trigger a failed git-backing GitHub App installation (e.g. revoke or use an invalid installation).

**Steps:**
1. Navigate to the storage settings page for a space.
2. Begin the process of connecting the git-backing GitHub App (click the button to install or connect it).
3. On GitHub, complete or cancel the installation in a way that results in a failed or invalid installation (e.g. immediately revoke it or use a bad installation ID).
4. Observe where the app redirects you after the failed installation.
5. Check the storage settings page for any error message or notification.

**Expected Results:**
- You should be redirected back to the storage settings page (not the generic tenant home page).
- An error message or toast notification should appear on the storage settings page explaining that the installation failed, giving you context about what went wrong right where you started the flow.

### 4. Repository dropdown shows retry option when loading fails after git-backing App install

**Preconditions:** Have a space with storage settings. Be ready to connect the git-backing GitHub App. To test the error state, you may need to temporarily disconnect from the network or use a test environment where the repository list call can be made to fail.

**Steps:**
1. Navigate to the storage settings page for a space.
2. Complete the git-backing GitHub App installation and get redirected back to the storage settings page.
3. If the repository list fails to load (the dropdown appears empty), look next to the repository picker for an error message and a retry option.
4. Click the "Retry" link or button shown next to the picker.
5. Check whether the repository list loads successfully after retrying.

**Expected Results:**
- When the repository list cannot be loaded, an inline message such as "Couldn't load repositories — Retry" should appear next to the picker instead of a silent empty dropdown.
- Clicking "Retry" should attempt to reload the list and populate the dropdown with available repositories.

---

## Summaries (5)

### 01 · Dedicated git-backing webhook endpoint with push-triggered reindex `feature`

**⚡ Why This Change**

The git-backing writeback GitHub App shared the same webhook endpoint as the docs-source App, meaning their traffic was interleaved and verified against multiple secrets simultaneously. A customer push to a backed repository also had no immediate effect — the space would only pick up new commits when the publish-scan cron ran, up to 30 minutes later.

**💡 Decisions Behind the Code**

- **Event namespace isolation over shared event names**: The push event is emitted as `github:git-backing:push` rather than reusing the existing `github:push` name. This prevents the git-backing reindex consumer and the docs-source workflow trigger from cross-firing on each other's pushes. The cost is a second event name to maintain, but the isolation means the two Apps can evolve their webhook handling independently without risk of accidental coupling.
- **Reuse the publish line rather than a new reindex job kind**: The push consumer enqueues the existing publish job (fetch → rebase work branch onto source tip → reconcile materialized docs → push to GitHub) rather than introducing a new "refresh" or "reindex" job kind. The publish worker already handles the idempotent case (fetches, finds nothing ahead, no-ops), so an idle space triggered by a push costs only a fetch. This avoided new job infrastructure and kept the reindex path consistent with the cron-triggered path.
- **Separate smee channel for local development**: A second optional `SMEE_GIT_BACKING_API_URL` environment variable starts a second smee.io relay pointing at the new endpoint. Without it, both Apps' webhooks would arrive on the same local channel and be routed to the wrong endpoint. In production no smee is used — the App's webhook URL is configured directly on GitHub — so this is a dev-only concern with no production footprint.

**✅ What Was Implemented**

- Added `POST /api/webhooks/github-git-backing` in `WebhookRouter.ts`, verified exclusively against the git-backing App's webhook secret. Only `push` events are forwarded (as the namespaced `github:git-backing:push` event); all other event types are acknowledged and logged without emitting. Duplicate deliveries are de-duped by delivery ID before any emit, and the de-dup claim is released on a 5xx so GitHub's retry is reprocessed. The shared `dispatchWebhook` helper was parameterized with an `allowedEventNames` set so the git-backing endpoint reuses the same registry-to-scheduler routing without coupling the two Apps' event streams.
- Created `GitBackingPushReindexJobs.ts`, an event-triggered consumer that reacts to `github:git-backing:push`. It applies a ref guard (ignores tag pushes and branch deletes), looks up all space-content backings for the pushed repo and branch, and enqueues a publish job per affected space via the shared `enqueueGitBackingPublishForSpace` helper. The publish worker already handles fetch, rebase onto the source tip, docs-tree reconciliation, and push, so no new job kind was needed.
- Extracted `GitBackingPublishEnqueue.ts` as a shared helper consolidating the per-space publish enqueue logic (installation ID resolution, retry-budget guard, payload build, keyed-queue enqueue, and drain trigger). `GitBackingPublishScanJobs.ts` was refactored to use it, removing a duplicated `resolveInstallationIdForBacking` function that had existed in three places.

**📋 Future Enhancements**

Existing git-backing App installations still point their webhook URL at the shared `/api/webhooks/github` endpoint. The shared endpoint retains the git-backing secret in its multi-secret verification during the migration window, but operators must manually repoint each App's webhook URL on GitHub to complete the traffic separation.

**📁 FILES**
- `backend/src/router/WebhookRouter.ts`
- `backend/src/jobs/GitBackingPushReindexJobs.ts`
- `backend/src/jobs/GitBackingPublishEnqueue.ts`
- `backend/src/jobs/GitBackingPublishScanJobs.ts`
- `backend/src/events/GithubEvents.ts`

### 02 · Repo leak fix: docs-source picker exposed git-backing and vault repositories `security`

**⚡ Why This Change**

The "Add sources" dialog on every space's Automation settings tab was showing repositories from all configured GitHub Apps — including the git-backing writeback App and the vault App — not just the core docs-source App. This meant users could see and potentially select repositories that belonged to other tenants' personal spaces or git-backed storage configurations.

**💡 Decisions Behind the Code**

- **Filter on core App ID rather than on the `isGitBacking` flag**: Filtering by `!isGitBacking` would have missed vault App integrations, which carry a vault App ID and therefore have `isGitBacking: false`. Filtering by the core App ID excludes git-backing, vault, and any future App in a single check, making the guard robust to new Apps being added later.
- **Server-side filter rather than frontend guard**: The fix is applied at the API response level so the picker cannot leak data regardless of frontend behavior. A frontend-only fix would leave the raw data accessible via direct API calls and would need to be re-applied in every future consumer of the endpoint.

**✅ What Was Implemented**

- In `SourceRouter.ts`, the `GET /spaces/:spaceId/sources/available-integrations` handler now filters the integration list to docs-source only before responding. GitHub integrations whose `metadata.githubAppId` is set to a non-core App ID are dropped; legacy rows with no `githubAppId` and all non-GitHub integration types (public repos, static files) pass through unchanged.
- Simplified `attachIsGitBackingToIntegrations` to unconditionally stamp `isGitBacking: false` on every surviving integration. The previous logic that looked up the git-backing App ID and compared it per-row became unreachable once the filter above removed all non-core GitHub integrations, so the dead branch was removed.

**📁 FILES**
- `backend/src/router/SourceRouter.ts`

### 03 · Harden GitHub App install callback routing for git-backed spaces `bugfix`

**⚡ Why This Change**

When a user installed the git-backing GitHub App and was redirected back to Jolli, the callback could fall through to the org-level completion path, which requires org-level permissions. Space owners who do not hold org permissions would receive a confusing 403 error. Additionally, a failed installation (revoked or invalid) would redirect to the tenant root page with no contextual feedback.

**💡 Decisions Behind the Code**

- **Hard-error on missing target path rather than silent fallthrough**: A git-backing install without a target storage page path is either a bug or a forged state — there is no legitimate org-level git-backing flow. Falling through to the org completion path would silently 403 space-only users with a misleading permission error. Failing loudly makes the contract explicit and surfaces problems during development rather than in production.
- **Redirect errors to the storage page rather than the tenant root**: Sending the user back to the page where they started the flow (storage settings) with a contextual error parameter gives them an immediate recovery path. Redirecting to the tenant root would leave them with no indication of what went wrong or where to retry.

**✅ What Was Implemented**

- In `GitHubConnectProvider.ts`, the `handleCallback` method now unconditionally takes the space-scoped fast path for `appKind === "gitBacking"`. A missing `afterCompletePath` (which the frontend always provides for git-backing flows) is treated as a malformed or forged state and returns a hard error redirect rather than falling through to the org-gated completion step.
- On installation verification failure, the redirect now targets the storage settings page with a `?gitBackingError=` query parameter instead of the tenant root, giving the user contextual feedback on the page where they initiated the flow.
- In `SpaceStorageSettings.tsx`, the post-install effect was updated to read `?gitBackingError` and surface a generic error toast, and to strip both `gitBackingInstallationId` and `gitBackingError` from the URL so a page refresh cannot re-trigger the effect.

**📁 FILES**
- `backend/src/connect/providers/GitHubConnectProvider.ts`
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx`
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.content.ts`

### 04 · Reliable repository list loading with retry and error recovery `ux`

**⚡ Why This Change**

After a user successfully installed the git-backing GitHub App and was redirected back to the storage settings page, the repository dropdown would sometimes appear empty with no explanation. GitHub's repository list can take a moment to propagate after a fresh installation, and any transient failure silently cleared the picker with no way to recover without a full page reload.

**💡 Decisions Behind the Code**

- **Bounded retry with backoff rather than a single attempt**: A fresh GitHub App installation races repository-list propagation and installation-token minting, making a single-attempt failure expected and recoverable. Two retries with short backoffs cover the common transient case without meaningfully delaying the user. After exhaustion, an explicit error state with a Retry button is shown rather than a silent empty picker, giving the user agency without requiring a full page reload.
- **Surface errors only on the explicit post-connect path**: Background refreshes (visibility change, periodic reload) failing silently avoids spurious toasts during normal use. The post-connect path is the one case where the user is actively waiting for the repo list and deserves feedback if it fails.

**✅ What Was Implemented**

- Rewrote `refreshSources` in `SpaceStorageSettings.tsx` to retry up to twice with 500ms and 1500ms backoffs before giving up. On exhaustion it sets an error state and renders an inline "Couldn't load repositories — Retry" affordance next to the picker rather than leaving an empty dropdown with no explanation.
- Added a concurrency guard (`refreshInFlightRef`) so simultaneous calls from the initial load, the post-connect effect, and the visibility-change handler cannot interleave and produce double state updates or double toasts.
- The `surfaceRepoError` option threads through `loadData` so only the explicit post-connect path shows a toast on failure; background and focus-triggered refreshes stay silent.

**📁 FILES**
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx`
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.content.ts`

### 05 · Remove duplicate function block introduced by a bad rebase in git-backing service `bugfix`

**⚡ Why This Change**

A TypeScript compilation error reported two duplicate exported functions in the git-backing remote cleanup service. The duplication was not introduced by the current feature work but by a prior rebase on the JOLLI-1693 branch that mechanically re-applied a patch onto a file that already contained the added functions.

**💡 Decisions Behind the Code**

The duplicate was a mechanical artifact of applying the same pure-insertion patch twice to the same file. Git does not detect this as a conflict when both sides are additive, so it silently produced two copies. The fix was applied in the current working branch to unblock compilation, but the canonical fix belongs in the JOLLI-1693 source commit to prevent the duplication from reappearing on the next rebase.

**✅ What Was Implemented**

Removed the duplicate copy of `findOpenPrByHeadBranch` and `findOpenJolliPrViaSearch` from `GitBackingRemoteCleanupService.ts`. The two blocks were byte-for-byte identical; the second copy (lines 347–493) was dropped, leaving one canonical definition of each function.

**📁 FILES**
- `backend/src/services/GitBackingRemoteCleanupService.ts`

---

*Generated by Jolli Memory · June 11, 2026 at 9:06 AM*