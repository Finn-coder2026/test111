---
commitHash: b52340550ffb3280f09ea0595379e95c4cf521a9
branch: add-prompt-template-v3
author: foster.han
date: 2026-06-02T03:20:34.000Z
type: commit
commitType: commit
filesChanged: 4
insertions: 218
deletions: 35
---
# Cache repo-scoped vault tokens and add provisioning fast path for bound spaces

- **Commit:** `b52340550ffb3280f09ea0595379e95c4cf521a9`
- **Branch:** `add-prompt-template-v3`
- **Author:** foster.han
- **Date:** June 2, 2026 at 11:22 AM
- **Duration:** 1 day
- **Changes:** 4 files changed, +218 insertions, −35 deletions
- **Conversations:** 3 turns

---

## Quick recap

This commit tackled a GitHub API rate-limiting problem in the memory bank sync flow. Previously, a single sync round-trip could trigger four separate calls to GitHub's token-minting endpoint — a shared 5,000-per-hour cap across all vault users. The developer addressed this on two fronts: first, by adding a fast path in the provisioning service that skips all GitHub calls entirely when a user's vault is already set up (since the repository is guaranteed to exist at that point); second, by introducing a Redis-backed cache for repo-scoped tokens, so that all server-side callers — the plugin credentials endpoint, mirror refresh, flush, and ingest — share a single minted token per repository for roughly the duration of its one-hour lifetime. The cache includes a safety guard that refuses to serve tokens with less than fifteen minutes remaining, protecting against mid-operation expiry. Together these changes reduce token-mint calls from roughly four per sync to approximately one per repository per hour under normal steady-state conditions.

---

## Summaries (2)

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

---

*Generated by Jolli Memory · June 2, 2026 at 1:06 PM*