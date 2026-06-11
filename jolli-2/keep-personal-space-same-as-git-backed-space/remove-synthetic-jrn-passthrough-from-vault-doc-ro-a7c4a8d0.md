---
commitHash: a7c4a8d00eff4f1973fb07cf351c6730fc8f2f18
branch: keep-personal-space-same-as-git-backed-space
author: foster.han
date: 2026-06-10T15:50:59.000Z
type: commit
commitType: amend
---
# Remove synthetic jrn passthrough from vault doc row builders

- **Commit:** `a7c4a8d00eff4f1973fb07cf351c6730fc8f2f18`
- **Branch:** `keep-personal-space-same-as-git-backed-space`
- **Author:** foster.han
- **Date:** June 11, 2026 at 12:40 PM
- **Duration:** 1 day
- **Changes:** 8 files changed, +543 insertions, −713 deletions
- **Conversations:** 9 turns

---

## Quick recap

Vault document rows now receive their identifiers from the same database-generated mechanism used by git-backed document spaces. Previously, vault rows were created with an explicitly computed identifier derived from the file path, making vault a special case in the identity model. The change landed before the feature reached production, so the live database will only ever contain two identifier formats: legacy identifiers preserved from before the vault migration, and the standard database-generated form shared with git-backed spaces. Older clients that already hold a path-derived identifier continue to work through a permanent fallback in the read layer, which can reconstruct those values from the file path on demand.

The git read logic that powers document version history, file listings, and rename tracking was consolidated from two near-identical implementations into a single shared module. Both the personal vault storage system and the team document space system previously maintained their own copies of every read operation, and the two copies had already drifted apart in small ways. Both modules now delegate their read operations to the shared layer while keeping their own public interfaces unchanged, meaning all existing callers required no modifications. Two latent correctness gaps present in the old duplicated code were also closed as part of the consolidation.

---

## Summaries (2)

### 01 · Duplicate git read logic unified into a single shared module `refactor`

**⚡ Why This Change**

Two separate modules handled reading from git mirrors — one for personal vault storage and one for team document spaces — with nearly identical implementations of file listing, commit history, rename tracking, and ref resolution. This duplication meant bug fixes and improvements had to be applied twice, and the two implementations had already drifted apart in subtle ways.

**💡 Decisions Behind the Code**

- **Delegation wrappers over merged files**: The two mirror modules were kept as separate files with their existing public export signatures intact, delegating to the shared layer rather than being merged into one file. Merging would have produced an ~1800-line module mixing two incompatible addressing schemes, two lock systems, and two authentication token sources, making accidental cross-use of vault credentials in backing-space code much easier. Keeping the shells also meant all 13 test files that mock these modules and all 24 consumer import sites required zero changes.
- **Behavioral unification as a side effect**: Two minor behavioral inconsistencies were resolved as part of the consolidation rather than deferred. Both changes are safe no-ops in practice but close latent correctness gaps that would have been harder to notice and fix independently later.
- **`cwd` over `-C` argv for mirror path**: The shared layer passes the mirror directory as the `cwd` spawn option rather than prepending `-C <path>` to every git argument list. This keeps caller-supplied directory paths entirely out of the argument array, which is a cleaner security boundary and also simplified test assertions.

**✅ What Was Implemented**

- Created `backend/src/util/GitMirrorRead.ts` (423 lines), a new shared module containing single implementations of all read-side git operations: `mirrorResolveRef`, `mirrorListFiles`, `mirrorListCommits` (with deletion and copy incarnation boundary detection), `mirrorResolvePathAtCommit`, `mirrorResolvePreviousPath`, `mirrorReadCommitMeta`, plus shared validators (`assertGitRef`, `assertFilePath`) and the error-text extractor (`readGitFailureText`). All git calls now pass the mirror directory via `cwd` rather than `-C` argv, keeping caller-controlled paths out of the argument list.
- `JolliVaultGitMirror.ts` was reduced from ~1142 to ~834 lines by replacing each read function body with a one-line delegation to the shared layer. Interface types (`VaultGitTreeEntry`, `MirrorCommitMeta`, `MirrorCommit`) became type aliases pointing at the shared layer's types.
- `GitBackingMirror.ts` received the same treatment: `listBackingFiles`, `resolveBackingRef`, `listBackingCommits`, `resolveBackingPathAtCommit`, `resolveBackingPreviousPath`, and `readBackingCommitMeta` all became delegation wrappers. `assertGitRef` is re-exported from the shared layer for downstream callers. Three test assertions in `GitBackingMirror.test.ts` were updated to verify `cwd` option instead of `-C` argv.
- Two latent correctness gaps present in the old duplicated code were closed: the vault's commit-list walk now always explicitly anchors to HEAD (previously only did so when paginating), and the backing module's commit-list function now validates its optional `ref` argument through the shared validator (previously skipped).

**📁 FILES**
- `backend/src/util/GitMirrorRead.ts`
- `backend/src/util/JolliVaultGitMirror.ts`
- `backend/src/util/GitBackingMirror.ts`

### 02 · Vault document rows now use database-generated identifiers matching git-backed spaces `refactor`

**⚡ Why This Change**

Vault document rows were being created with a special synthetic identifier passed in explicitly, derived from the file path, while git-backed spaces let the database generate the identifier automatically. This inconsistency was identified as unnecessary and potentially confusing, especially since the feature had not yet shipped to production.

**💡 Decisions Behind the Code**

- **Change before launch rather than after**: The synthetic passthrough was originally added to smooth the deployment transition, but the provider's mirror fallback chain makes it redundant — older clients holding a path-derived identifier can always resolve it through that fallback regardless of what the new row stores. Changing before the branch ships means the production database will never contain a third identifier format, keeping the system to two forms (legacy adopted rows and DAO slug rows) rather than three.
- **Preserve fallback rather than migrate old identifiers**: Rather than writing a migration to update any existing synthetic identifiers, the team confirmed that the mirror fallback resolves them permanently by deriving the value from the file path. This avoids a data migration with no user-visible benefit and keeps the compatibility guarantee implicit in the read path rather than requiring a one-time script.

**✅ What Was Implemented**

- Removed the explicit synthetic identifier passthrough from `buildVaultDocRow` in `VaultDocTreeReconciler.ts` and from `buildCreateRow` in `VaultWriteAwareContentProvider.ts`. Both functions previously set the `jrn` field to a value derived from the file path; that field is now omitted entirely, letting `DocDao.createDoc` generate a slug-form identifier identical to what git-backing rows receive.
- Updated four test assertions across `VaultDocTreeReconciler.test.ts` and `VaultWriteAwareContentProvider.test.ts` to verify that the payload passed to `createDoc` does NOT contain a `jrn` field, and that the returned identifier matches the DAO-generated slug pattern rather than the synthetic path-derived form. Removed the `syntheticGitSpaceJrn` import from both test files and both production files.

**📁 FILES**
- `backend/src/services/space-content/VaultDocTreeReconciler.ts`
- `backend/src/services/space-content/VaultWriteAwareContentProvider.ts`

---

*Generated by Jolli Memory · June 11, 2026 at 12:40 PM*