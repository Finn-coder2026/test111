---
commitHash: 6076482fe9d8b8e21797c2270e20e3beb86870ee
branch: fix_some_bug
author: foster.han
date: 2026-06-11T06:16:13.000Z
type: commit
commitType: amend
---
# Fix SSH/https transport split by folding git remotes to canonical https form

- **Commit:** `6076482fe9d8b8e21797c2270e20e3beb86870ee`
- **Branch:** `fix_some_bug`
- **Author:** foster.han
- **Date:** June 11, 2026 at 3:06 PM
- **Duration:** 1 day
- **Changes:** 11 files changed, +702 insertions, −29 deletions
- **Conversations:** 21 turns

---

## Plans & Notes (3)

- Plan: Add Trace ID to Logs (JOLLI-1451 — client-side share)
- Plan: Fix first-bind `completeMigration` 409 deadlock (bootstrap-merge regression)
- Plan: JOLLI-1666 — graceful client diagnostics for "non-JSON 2xx body" sync failure

## Quick recap

The repository index file that tracks which local folder belongs to which remote repository was accumulating duplicate entries whenever the same repository was accessed via different connection styles — one entry for the SSH address and another for the standard web address. This caused false conflict warnings and prevented the sync system from recognizing the two entries as the same repository. The fix introduces a single shared normalization step that converts all SSH-style addresses into their web equivalent before any comparison is made, and this normalization is now used consistently by both the vault identity system and the local folder resolver.

On top of collapsing future duplicates, each sync round now automatically heals legacy index files: SSH-style rows written by older versions of the plugin are rewritten to their canonical form, and any repository folders present on disk but missing from the index are added back. The healing pass is strictly additive — it never removes rows that might belong to another device sharing the same index via git. The same transport-folding logic was also ported to the IntelliJ plugin, which writes to the same Memory Bank on disk, closing the gap that would have allowed the two plugins to disagree on which local folder a repository belongs to.

---

## Summaries (3)

### 01 · Fix duplicate repo entries when SSH and HTTPS remotes point to same repository `bugfix`

**⚡ Why This Change**

The shared repository index file was accumulating duplicate entries for the same repository — one entry using an SSH-style address and another using a standard web address — causing false "folder conflict" warnings and preventing sync from correctly recognizing that both entries referred to the same repo.

**💡 Decisions Behind the Code**

- **Single canonical form chosen over transport-agnostic stripping**: Rather than reducing all URLs to a bare `host/owner/repo` string, SSH forms are folded into the HTTPS form. This preserves the largest share of already-stored entries unchanged (most users clone via HTTPS), minimizing the number of rows that need rewriting on upgrade and keeping the stored values human-readable and round-trippable.
- **Shared function placed in the core layer, not the sync layer**: Both the local folder resolver and the vault identity system needed the same folding logic, but the sync layer already imports from core — not the reverse. Putting the function in core lets both consumers import it without creating a circular dependency, and makes the "one answer" guarantee enforceable at the type level rather than by convention.
- **Additive-only reconcile with ambiguity skip**: The reconcile pass never removes rows, because the index is shared across devices via git and a row absent on this machine may belong to a peer. Identities backed by more than one local folder are skipped entirely rather than guessed at, deferring to the per-repo sync round that has authoritative path information — a wrong guess here would split the Memory Bank in exactly the way the fix is trying to prevent.

**✅ What Was Implemented**

- Introduced `foldGitTransportToHttps` in `cli/src/core/KBPathResolver.ts` as the single shared normalization function: SSH shorthand (`git@host:path`), `ssh://`, `git+ssh://`, and `git://` URLs all fold into their `https://` equivalent. The function requires a `user@` prefix on the shorthand form to avoid misidentifying Windows drive paths or colon-containing folder names as SSH addresses.
- Wired the shared function into both the vault identity normalizer (`cli/src/sync/RepoIdentity.ts`) and the local folder-reuse predicate (`KBPathResolver.normalizeRemoteUrl`), so "is this the same repo?" now has one consistent answer across both subsystems. Added `canonicalizeRepoIdentity` and `repoIdentityFromConfig` exports to support healing already-persisted legacy rows.
- Added `canonicalizeRepoMapping` and `reconcileMappingAdditive` to `cli/src/sync/RepoMapping.ts`, and wired them into `SyncEngine.ts` so each sync round automatically collapses legacy SSH-style rows into their canonical HTTPS form and adds any on-disk repo folders missing from the index — without ever deleting rows that belong to other devices.

**📁 FILES**
- `cli/src/core/KBPathResolver.ts`
- `cli/src/sync/RepoIdentity.ts`
- `cli/src/sync/RepoMapping.ts`
- `cli/src/sync/SyncEngine.ts`
- `intellij/src/main/kotlin/ai/jolli/jollimemory/core/KBPathResolver.kt`

### 02 · Fix local Memory Bank folder split when user switches between SSH and HTTPS clone `bugfix`

**⚡ Why This Change**

When a user changed their repository's remote address from SSH to HTTPS (or vice versa) on the same machine, the plugin would create a second Memory Bank folder instead of reusing the existing one, splitting their notes across two locations.

**💡 Decisions Behind the Code**

- **IntelliJ port required alongside the TypeScript change**: Both the VS Code and IntelliJ plugins resolve local folders against the same on-disk Memory Bank. If only one plugin folded SSH to HTTPS, a user with both installed could still end up with split folders depending on which IDE ran first. The Kotlin implementation was added in the same commit with an explicit lockstep comment to make the coupling visible to future maintainers.
- **Existing split folders are not auto-merged**: Users who already have a `repo` and `repo-2` folder from a previous transport switch will have new writes routed back to the original folder, but the old secondary folder's contents are left in place. Automatically merging them would risk data loss and requires a separate migration strategy — the fix stops the bleeding without attempting recovery.

**✅ What Was Implemented**

The local folder-reuse check in `KBPathResolver.isSameRepo` now calls `foldGitTransportToHttps` before comparing addresses, so SSH and HTTPS forms of the same repository are treated as identical. The same fix was ported to the IntelliJ plugin's `KBPathResolver.kt` with matching regex patterns and a lockstep comment, since both plugins write to the same Memory Bank on disk and divergent behavior between them would recreate the split.

**📋 Future Enhancements**

The local folder-reuse predicate and the vault identity normalizer still differ on path case sensitivity: the local predicate lowercases the entire URL while the vault identity preserves path case. A repository whose remote URL changes only in path casing would be treated as the same repo locally but as a different repo in the shared index. This was explicitly noted as a known inconsistency and deferred for a separate decision.

**📁 FILES**
- `cli/src/core/KBPathResolver.ts`
- `intellij/src/main/kotlin/ai/jolli/jollimemory/core/KBPathResolver.kt`

### 03 · Hide auto-sync toggle in Settings panel until feature is ready `ux`

**⚡ Why This Change**

The auto-sync toggle and polling interval input were visible in the Settings panel but the feature was not ready to be surfaced to users.

**💡 Decisions Behind the Code**

Hiding rather than removing the DOM element was chosen to protect users who had already saved an enabled state. The settings save script reads the checkbox value directly from the DOM; removing the element would cause it to write `false` on the next save, quietly disabling auto-sync for anyone who had turned it on.

**✅ What Was Implemented**

Added the `hidden` CSS class to the auto-sync settings group in `vscode/src/views/SettingsHtmlBuilder.ts`. The elements remain in the DOM so the settings save logic continues to round-trip the stored value correctly — users who had already enabled auto-sync will not have it silently disabled.

**📁 FILES**
- `vscode/src/views/SettingsHtmlBuilder.ts`

---

*Generated by Jolli Memory · June 11, 2026 at 3:06 PM*