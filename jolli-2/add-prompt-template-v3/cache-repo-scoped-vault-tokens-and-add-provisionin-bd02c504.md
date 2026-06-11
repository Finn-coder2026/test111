---
commitHash: bd02c504835f3375cdb4ebfbc81a3a0740a1e305
branch: add-prompt-template-v3
author: foster.han
date: 2026-06-02T03:20:34.000Z
type: commit
commitType: amend
---
# Cache repo-scoped vault tokens and add provisioning fast path for bound spaces

- **Commit:** `bd02c504835f3375cdb4ebfbc81a3a0740a1e305`
- **Branch:** `add-prompt-template-v3`
- **Author:** foster.han
- **Date:** June 2, 2026 at 2:31 PM
- **Duration:** 1 day
- **Changes:** 4 files changed, +345 insertions, −182 deletions
- **Conversations:** 25 turns

---

## Quick recap

This commit tackled a GitHub API rate-limiting problem in the memory bank sync flow. Previously, a single sync round-trip could trigger four separate calls to GitHub's token-minting endpoint — a shared 5,000-per-hour cap across all vault users. The developer addressed this on two fronts: first, by adding a fast path in the provisioning service that skips all GitHub calls entirely when a user's vault is already set up (since the repository is guaranteed to exist at that point); second, by introducing a Redis-backed cache for repo-scoped tokens, so that all server-side callers — the plugin credentials endpoint, mirror refresh, flush, and ingest — share a single minted token per repository for roughly the duration of its one-hour lifetime. The cache includes a safety guard that refuses to serve tokens with less than fifteen minutes remaining, protecting against mid-operation expiry. Together these changes reduce token-mint calls from roughly four per sync to approximately one per repository per hour under normal steady-state conditions.

New users can now complete their first memory bank sync without encountering a persistent conflict error. The failure affected every new account: the backend provisioned each vault repository with a small placeholder commit, which put the remote into a state the plugin's first-sync logic was not designed to handle. The plugin would prepare a local commit, skip the push step, and then report that unpushed commit to the backend as the completed sync — which the backend's verification step correctly rejected, creating a loop with no exit. Repositories are now created completely empty, so the plugin's first push establishes the branch and the sync completes normally.

A related problem with cached access tokens was also fixed. When a user deleted and recreated their vault repository, the backend could serve a token tied to the old repository's identity, causing every push to the new repository to be rejected silently. The fix drops any cached token the moment a new repository is created, ensuring the plugin always receives a credential that matches the current repository. If the cache cannot be cleared due to a temporary outage, the stale token expires on its own schedule rather than blocking the user.

---

## Summaries (4)

### 01 · Skip GitHub API calls entirely when a vault repo is already provisioned `performance`

**⚡ Why This Change**

Every sync request — even for users who had already completed vault migration — was triggering a GitHub token mint and a repo-existence check, burning into the shared rate limit unnecessarily. The provisioning step was designed for first-time setup but ran unconditionally on every request.

**💡 Decisions Behind the Code**

- **Safety of skipping the existence check**: The fast path is safe because the vault metadata field is only stamped by the migration-completion endpoint, which itself verifies that a commit from the plugin has landed on GitHub before writing. There is no code path that stamps the field without a confirmed repo, so the existence check is genuinely redundant for bound spaces — skipping it introduces no correctness risk.
- **Hardcoding `alreadyVaultBound: false` in the slow path**: Rather than computing the flag from the space object (which would always be false at that point given the early return above), the value is set as a literal constant. This makes the invariant explicit in code and avoids a misleading read of `space.metadata?.vault` that could confuse future readers into thinking the bound case is still reachable there.

**✅ What Was Implemented**

- In `JolliVaultProvisioningService.ts`, added an early-return fast path immediately after the space lookup: if the space already has vault metadata stamped (meaning migration completed and the repo is verified to exist), the function returns immediately with `alreadyVaultBound: true` and `githubRepoCreated: false` — no token mint, no `GET /repos` call. The `alreadyVaultBound` flag in the slow path is now a compile-time constant `false` since the bound case can never reach it.
- Updated `JolliVaultProvisioningService.test.ts` to flip the default mock space to the pre-migration (unbound) state, since the GitHub-calling code path is now only reachable for unbound spaces. The already-bound test case explicitly overrides the mock and asserts zero mint calls and zero fetch calls.

**📁 FILES**
- `backend/src/services/JolliVaultProvisioningService.ts`

### 02 · Cache repo-scoped vault tokens in Redis to reduce token-mint API calls `performance`

**⚡ Why This Change**

The GitHub token-minting endpoint has a shared 5,000-per-hour cap across all vault users in the installation. A single sync round was minting the same repo-scoped token multiple times — once for the plugin credentials response, and again inside mirror refresh and ingest — with no reuse between calls or between requests.

**💡 Decisions Behind the Code**

- **Caching only repo-scoped tokens, not the unscoped installation token**: The unscoped token grants write access to every repository in the installation. Caching it in Redis would meaningfully expand the blast radius of a cache compromise. The repo-scoped token is already handed to the plugin and held in memory there, so caching it server-side in the same shared store that already holds sync locks does not introduce a materially new exposure surface.
- **Fifteen-minute minimum remaining lifetime guard**: The plugin holds a token for an entire pull-merge-push cycle, bounded by a five-minute lock TTL. A fifteen-minute floor gives comfortable headroom even if the plugin is slow or retries, preventing a token from expiring mid-operation after being handed out. Server-side callers finish in seconds, so the same floor is safely conservative for them too.
- **Cache as optimization, never a correctness dependency**: Every cache read and write is wrapped in try/catch and degrades to a miss on any failure. This means a Redis outage or serialization error causes an extra GitHub call rather than a broken sync — the same behavior as before this change. The module documentation was updated to reflect that repo-scoped tokens are now cached, replacing the previous blanket "tokens are never cached" note.

**✅ What Was Implemented**

- In `JolliVaultTokenUtil.ts`, introduced a private `mintRepoScopedTokenCached` function as the single choke point for all repo-scoped token requests. It reads from a Redis cache keyed by repo slug, validates that the cached token has more than fifteen minutes of life remaining, and only calls GitHub if the cache misses or the token is too close to expiry. The cache entry TTL is set to the token's real expiry minus sixty seconds so a cached entry can never outlive the credential it carries. All cache failures degrade gracefully to a miss.
- Both public-facing functions (`mintVaultRepoScopedToken` and `mintVaultRepoScopedTokenWithExpiry`) now delegate to the cached entry point, so every caller — plugin credentials, mirror refresh, flush, ingest — automatically benefits without any signature changes.
- Updated `JolliVaultTokenUtil.test.ts` to mock the cache service with an in-memory map and added two new test cases: one asserting that a second call for the same repo slug returns the cached token without hitting GitHub, and one asserting that a near-expiry cached token triggers a fresh mint.

**📁 FILES**
- `backend/src/util/JolliVaultTokenUtil.ts`

### 03 · Fix new-user first sync always failing with a conflict error `bugfix`

**⚡ Why This Change**

New users attempting to sync their memory bank for the first time consistently received a "409" error and could never complete the initial setup. The problem persisted even after deleting the local vault, the remote repository, and all cached credentials, and starting over from scratch.

**💡 Decisions Behind the Code**

- **Empty remote over seeded baseline**: Creating the repository with no initial content was chosen over alternatives like force-pushing or rebasing the plugin's local history onto the remote baseline. A seeded remote forced the plugin onto a reconcile code path that had a latent bug — it could produce a local commit without pushing it, then report that commit as complete. An empty remote sidesteps the entire class of problem by keeping the plugin on its well-tested empty-vault path, and the backend's mirror layer already handles empty repositories gracefully.
- **Cache invalidation on repo creation, not on token mint**: The stale-token problem was fixed at the moment a new repository is created rather than at the moment a token is requested. Fixing it at mint time would require the token layer to detect repository recreation, which it has no reliable way to do. Fixing it at creation time is the only point where the system definitively knows the old cached token is invalid, and the invalidation is best-effort — a cache failure simply lets the stale entry expire on its own TTL rather than blocking provisioning.
- **Backend fix retained alongside plugin fix**: The plugin was independently fixed on a separate branch to handle the born-but-unpushed commit case. The backend change was kept anyway as defense in depth: an empty remote is safe for any plugin version, eliminates two unnecessary baseline commits from every user's vault history, and removes a code path (README cleanup) that had its own failure modes and test surface.

**✅ What Was Implemented**

- Root cause was traced through logs and git history: the backend's repository provisioning seeded every new vault with a baseline commit (an auto-generated README that was immediately deleted), making the remote "populated" from the start. The plugin's first-sync path, when the local vault was empty, skipped the push step entirely and sent a local commit hash to the backend that had never actually reached the remote — causing the backend's strict commit-verification check to reject it with a conflict error every time.
- `JolliVaultProvisioningService.ts` was updated to create new vault repositories with no initial content (`auto_init: false`), removing the `deleteAutoInitReadme` function and its associated token-minting call entirely. With an empty remote, the plugin's existing empty-vault first-bind path takes over: it pushes its first commit to create the branch, then completes the migration successfully.
- `invalidateCachedRepoToken` was added to `JolliVaultTokenUtil.ts` and called immediately after a fresh repository is created. When a vault repository is deleted and recreated under the same name, any previously cached access token is bound to the old repository's internal identifier and grants no access to the new one; dropping the cache entry at creation time prevents the plugin from receiving a stale token that would cause every subsequent push to be rejected.

**📋 Future Enhancements**

The plugin's empty-legacy branch still has a latent issue: it does not verify that a local commit has actually reached the remote before reporting it as the completed migration commit. This was worked around by the backend change but not fixed in the plugin codebase.

**📁 FILES**
- `backend/src/services/JolliVaultProvisioningService.ts`
- `backend/src/util/JolliVaultTokenUtil.ts`

### 04 · Increase test coverage for new token cache invalidation logic `test`

**⚡ Why This Change**

The newly added cache invalidation function needed test coverage to reach the project's 99% coverage target, and the provisioning tests were broken because their mock of the token utility was missing the new function.

**💡 Decisions Behind the Code**

Cache invalidation failure was explicitly tested as a swallowed error rather than a propagated one. The invalidation step is best-effort by design — a Redis outage at the moment of repository creation should not prevent the user from completing provisioning. Testing the silent-failure branch ensures this contract is enforced and does not accidentally regress if the error-handling code is later refactored.

**✅ What Was Implemented**

- `JolliVaultTokenUtil.test.ts` gained two new cases: one verifying that after invalidation the next token request goes back to the remote rather than serving the cached value, and one verifying that a cache storage failure during invalidation is silently swallowed rather than propagated to the caller.
- `JolliVaultProvisioningService.test.ts` was updated to replace the now-removed README-cleanup test cases with a revised creation test asserting exactly two network calls (lookup + create), `auto_init` set to false, no DELETE requests, and a call to the new cache invalidation function. The mock for the token utility was updated to expose the new invalidation function and remove the repo-scoped token mint that no longer exists in the production path.

**📁 FILES**
- `backend/src/util/JolliVaultTokenUtil.test.ts`
- `backend/src/services/JolliVaultProvisioningService.test.ts`

---

*Generated by Jolli Memory · June 3, 2026 at 8:46 PM*