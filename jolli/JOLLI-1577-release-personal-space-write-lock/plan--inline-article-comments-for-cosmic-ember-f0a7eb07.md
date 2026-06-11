---
type: plan
slug: inline-article-comments-for-cosmic-ember-f0a7eb07
---

# Plan: Inline Article Comments for Vault Personal Spaces

## Context

Personal Memory Bank vaults (Cosmic Ember) store article content in a git repo backing. Today the existing Comment system supports DB-backed Docs only — [frontend/src/ui/CommentsRailPanel.tsx](frontend/src/ui/CommentsRailPanel.tsx) explicitly disables comments for git-backed spaces, and the Comment table is keyed on `docId`, which doesn't exist for git-space articles (they're materialized on-demand from the mirror).

We want users to comment on vault articles. Constraints from the user:

- **Comments anchor on file path only** (no line/range). One comment ↔ one `(spaceId, filePath)` tuple.
- **File renames must be followed.** When the plugin pushes a commit that renames `A.md → B.md`, every comment whose `filePath = A.md` must be rewritten to `filePath = B.md` so the association survives.

Git does **not** store renames; it infers them from blob similarity. `git diff --find-renames <old>..<new>` will report R-entries when a delete+add pair has similar content, which is exactly what we need at ingest time.

## Approach

**Extend the existing Comment table** (per user direction) rather than building a parallel one. Reuse threading, soft-delete, SSE, and notification infrastructure already in [backend/src/dao/CommentDao.ts](backend/src/dao/CommentDao.ts) and [backend/src/router/CommentSSERouter.ts](backend/src/router/CommentSSERouter.ts).

A Comment row is anchored in one of two modes (mutually exclusive):
- DB-backed Doc: `docId` set, `spaceId`/`filePath` null (current behavior)
- Vault article: `spaceId` + `filePath` set, `docId` null

### 1. Schema migration

New migration under `backend/src/dao/migrations/`:

- Add columns to `comments`: `space_id UUID NULL`, `file_path TEXT NULL`.
- Make `doc_id` nullable.
- Add CHECK constraint: exactly one of `(doc_id)` or `(space_id, file_path)` is non-null.
- New partial index: `idx_comments_space_file ON comments(space_id, file_path) WHERE deleted_at IS NULL AND space_id IS NOT NULL` — supports the rename UPDATE and list-by-file query paths.

### 2. Model + DAO

- [backend/src/model/Comment.ts](backend/src/model/Comment.ts): add `spaceId?: string` and `filePath?: string` to the interface; reflect in Sequelize attributes.
- [backend/src/dao/CommentDao.ts](backend/src/dao/CommentDao.ts):
  - Add `listForVaultFile(spaceId, filePath, opts)` mirroring `listForDoc`.
  - Add `countForVaultFile(spaceId, filePath)`.
  - Extend `create(...)` to accept the vault-anchor variant.
  - New method `renameVaultPath(spaceId, oldPath, newPath, tx)` — `UPDATE comments SET file_path = :newPath WHERE space_id = :spaceId AND file_path = :oldPath AND deleted_at IS NULL`. Returns affected row count.

### 3. Router

- [backend/src/router/CommentRouter.ts](backend/src/router/CommentRouter.ts): accept `{ spaceId, filePath }` in place of `docId` on POST/list endpoints; route to the appropriate DAO method. Reuse existing permission middleware (space membership check via `TenantOrgContext`).
- [backend/src/router/CommentSSERouter.ts](backend/src/router/CommentSSERouter.ts): broadcast topic for vault comments keyed on `space/{spaceId}/file/{filePathHash}` so subscribers per-file get updates.

### 4. Rename detection at ingest (the load-bearing piece)

Hook into [backend/src/services/JolliVaultIngestService.ts](backend/src/services/JolliVaultIngestService.ts) `ingest()`, between `refreshMirror()` and aggregate validation:

```
oldSha = SpaceContentBacking.lastIndexedCommitSha  (may be null on first ingest)
newSha = commitSha resolved above
if oldSha && oldSha !== newSha:
  diff = git -C <mirror> diff --find-renames -M50% --name-status <oldSha>..<newSha>
  for each line starting "R":
    [_, oldPath, newPath] = line.split('\t')
    CommentDao.renameVaultPath(spaceId, oldPath, newPath, tx)
persist lastIndexedCommitSha = newSha (in same tx as the rename updates)
```

Helper goes in [backend/src/util/JolliVaultGitMirror.ts](backend/src/util/JolliVaultGitMirror.ts) as `diffRenames(repoFullName, oldSha, newSha): Promise<Array<{oldPath, newPath, similarity}>>` — uses the existing git invocation pattern there (the file already shells out to `git log --follow`).

Notes:
- `-M50%` is git's default similarity threshold; tune later if false-positives/negatives emerge.
- Wrap rename + lastIndexedCommitSha update in one transaction so we never advance the marker without applying the renames (crash safety = at-most-once advance, at-least-once rename).
- If `oldSha` is null (first ingest for this space), skip rename detection.
- Idempotency: re-running the same diff range produces zero matches the second time because `filePath = oldPath` no longer matches any rows.

### 5. Frontend

- [frontend/src/ui/CommentsRailPanel.tsx](frontend/src/ui/CommentsRailPanel.tsx): drop the git-backed-space disable; pass `{ spaceId, filePath }` for vault articles, `{ docId }` for DB articles.
- [frontend/src/ui/Comments.tsx](frontend/src/ui/Comments.tsx) + [frontend/src/hooks/useCommentSubscription.ts](frontend/src/hooks/useCommentSubscription.ts): accept the union target type; thread it through fetch + SSE topic.
- New i18n keys in [frontend/src/ui/Comments.content.ts](frontend/src/ui/Comments.content.ts) only if labels need to differ for vault files (likely not).

## Files modified

- `backend/src/dao/migrations/<date>-comments-vault-anchor.ts` (new)
- `backend/src/model/Comment.ts`
- `backend/src/dao/CommentDao.ts`
- `backend/src/router/CommentRouter.ts`
- `backend/src/router/CommentSSERouter.ts`
- `backend/src/services/JolliVaultIngestService.ts`
- `backend/src/util/JolliVaultGitMirror.ts`
- `frontend/src/ui/CommentsRailPanel.tsx`
- `frontend/src/ui/Comments.tsx`
- `frontend/src/hooks/useCommentSubscription.ts`

## Verification

1. **Unit:** new DAO methods (`listForVaultFile`, `renameVaultPath`) with fixtures covering: rename hits, no-match, soft-deleted rows untouched, cross-space isolation.
2. **Ingest integration:** spin up a temp bare repo as the mirror, commit `A.md`, ingest, post a comment on `A.md`, commit a rename `A.md → B.md`, ingest again, assert the comment now reports `filePath = B.md`. Also verify content-edit-only commits do **not** trigger spurious renames (similarity well above threshold but same path).
3. **Edge:** rename chain across two pushes (`A → B`, then `B → C`) — both should follow. Concurrent push + comment-create race: tx ordering means the new comment either lands on old path (then rename catches it) or new path (no-op).
4. **E2E manual:** in the dev frontend, open a vault article, leave a comment, rename the file from the plugin and push, refresh — comment still appears on the renamed article.
5. **Regression:** existing DB-backed Doc comment flows unchanged (CHECK constraint enforces invariant; old routes untouched).