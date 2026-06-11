---
type: plan
slug: sprightly-brewing-crayon-c843914d
---

# Refactor VaultWriteFlusher: replace GitHub Contents API with local git plumbing

## Context

`VaultWriteFlusher` is the sole egress for Personal Space (memory-bank vault) writes from the web. The current implementation calls the GitHub Contents API for every pending file:
- `GET  /repos/:o/:r/contents/:path?ref=...` to fetch the current blob SHA
- `PUT` or `DELETE /repos/:o/:r/contents/:path` to commit

So a single N-file flush burns roughly **2N REST calls**, and hitting GitHub's 5000/hr rate limit is only a matter of time. Each file also produces its own commit, generating a noisy history.

The backend already maintains a `--mirror` bare clone per user vault ([`JolliVaultGitMirror.ts`](backend/src/util/JolliVaultGitMirror.ts)), invoking local `git` via `execFileAsync("git", …)` and injecting the installation token through `-c http.extraHeader=`. This refactor moves the write path to local git plumbing + a single `git push`, with these goals:
- One flush, regardless of file count = **1 git push** (git protocol bandwidth, doesn't consume the REST budget)
- Multiple files coalesced into **1 commit** — clean history
- Only provisioning keeps REST calls (one-off, no rate-limit risk)

## Approach

### Write strategy: plumbing
On the bare mirror, construct the commit with `hash-object → read-tree → update-index → write-tree → commit-tree → update-ref`, no worktree required. `GIT_INDEX_FILE` points at a temp file so concurrent operations don't pollute each other.

### Concurrency model: reuse the per-space Redis lock
Status quo holds: `flushPendingWrites` already runs inside the per-space Redis mutex ([VaultWriteFlusher.ts:110–158](backend/src/services/space-content/VaultWriteFlusher.ts#L110-L158)), so flushes for the same space are naturally serialized and the plumbing temp index files won't clobber each other.

### Conflict handling: fetch + rebuild commit + retry once
The following three cases are all treated as "stale parent" and share one retry path:
- `git push` exits non-zero and stderr contains `non-fast-forward` / `rejected` / `fetch first`
- The three-argument local `git update-ref` CAS fails (the mirror was advanced by another path after we resolved parent)
- A pre-commit re-check via `getBlobShaAtRef(parent, ...)` finds that parent has moved

Handling:
1. `refreshMirrorBranch(branch)` force-fast-forwards the local ref (see §1 contract)
2. Re-run the plumbing flow against the refreshed parent (**preserving the source-mutation mapping from §3 step 3** — rebuild `changes` from `VaultMutation[]` again, because blob SHAs / existence may have changed under the new parent and the old `changes` may be stale)
3. Push again
4. Still fails → throw `VaultPushRejectedError`, and the **original `VaultMutation[]`** (not `VaultBlobChange[]`) goes back to the `failedMutations` queue to await the next flush cycle

> Note: since the mirror is a bare repo with no working tree, "rebase" here just means "rebuild the same commit under a new parent." Two-strike conflicts are very rare — server-side flushes for the same space are already serialized by the Redis lock; the only thing that can cause a non-fast-forward is a plugin-side push, and one retry covers the normal case.

## Key files

- [backend/src/util/JolliVaultGitMirror.ts](backend/src/util/JolliVaultGitMirror.ts) — add write-side helpers
- [backend/src/services/space-content/VaultWriteFlusher.ts](backend/src/services/space-content/VaultWriteFlusher.ts) — rewrite the main loop
- [backend/src/services/space-content/VaultWriteFlusher.test.ts](backend/src/services/space-content/VaultWriteFlusher.test.ts) — move the mock boundary
- [backend/src/util/JolliVaultGitHubApi.ts](backend/src/util/JolliVaultGitHubApi.ts) — kept (provisioning still uses it)
- [backend/src/config/Config.ts](backend/src/config/Config.ts) — add `VAULT_COMMIT_AUTHOR_NAME` / `VAULT_COMMIT_AUTHOR_EMAIL` / `VAULT_MAX_FILE_BYTES` / `VAULT_MAX_PUSH_BYTES` (uppercase env-style, matching the existing convention in [Config.ts:185](backend/src/config/Config.ts#L185) `configSchema.server`)

## Implementation steps

### 1. New exports in `JolliVaultGitMirror.ts`

All helpers run inside the existing `withRepoLock`, reusing the existing `runGitInMirror` (or, if it doesn't exist yet, extract one internal wrapper for `cwd`, `timeout`, `maxBuffer`, `stdin`):

```ts
export interface VaultBlobChange {
  readonly path: string;
  readonly op: "create" | "update" | "delete";
  readonly content?: string; // utf-8 text, required for create/update
}

// Invariant: the Space web UI only exposes text-editing entry points (no image/PDF
//            or other binary upload/edit UI), so VaultWriteFlusher will never see
//            a binary mutation. Binary assets only enter the vault via plugin push
//            and never go through this path.

export interface VaultCommitIdentity {
  readonly name: string;
  readonly email: string;
}

export interface PushResult {
  readonly newSha: string;
  readonly priorSha: string | undefined;
}

// Read: replaces fetchFileSha
export function getBlobShaAtRef(
  repoFullName: string,
  ref: string,
  path: string,
): Promise<string | undefined>;

// Single-branch refresh (used after a push failure)
// Contract: uses the explicit refspec `+refs/heads/${branch}:refs/heads/${branch}`
// to force-fast-forward the local bare mirror's branch ref to the remote tip.
// The default `git fetch origin <branch>` only touches FETCH_HEAD and does not
// update `refs/heads/<branch>` for a bare mirror, so a subsequent
// `resolveMirrorRef(branch)` would still return the stale value. The forced
// `+refs/heads/<branch>:refs/heads/<branch>` refspec is required, and a unit
// test must assert that `resolveMirrorRef(branch)` reflects the remote HEAD
// after the fetch.
export function refreshMirrorBranch(
  repoFullName: string,
  branch: string,
  installationToken: string,
): Promise<void>;

// Core: build the commit and push it
export function buildAndPushCommit(args: {
  repoFullName: string;
  branch: string;
  parent: string | undefined;
  changes: ReadonlyArray<VaultBlobChange>;
  identity: VaultCommitIdentity;
  message: string;
  installationToken: string;
}): Promise<PushResult>;
```

### 2. Plumbing implementation details

`buildAndPushCommit` runs the following sequence internally (all in the mirror directory, `GIT_DIR=.`):

```sh
INDEX=$(mktemp -p "$TMPDIR" vault-index.XXXXXX)
export GIT_INDEX_FILE="$INDEX"
trap 'rm -f "$INDEX"' EXIT

# 1. Populate the index from the parent tree; empty index if no parent
if [ -n "$parent" ]; then git read-tree "$parent"; else git read-tree --empty; fi

# 2a. For each create/update: git hash-object -w --stdin (content piped in as utf-8), collect BLOB SHAs
# 2b. A single git update-index --index-info, feeding the aggregated index changes via stdin:
#       upsert  -> "100644 <BLOB>\t<path>\n"
#       delete  -> "0 0000000000000000000000000000000000000000\t<path>\n"
#     —— critical perf win: N paths produce only 1 fork/exec; do NOT invoke update-index per path

# 3. Build the tree
TREE=$(git write-tree)

# 3a. Empty-commit guard: if parent exists and the new tree equals the parent tree → return early, do not push
if [ -n "$parent" ] && [ "$TREE" = "$(git rev-parse "$parent^{tree}")" ]; then
  exit 0  # caller treats as no-op success
fi

# 3b. commit
COMMIT=$(GIT_AUTHOR_NAME=… GIT_AUTHOR_EMAIL=… GIT_AUTHOR_DATE=… \
         GIT_COMMITTER_NAME=… GIT_COMMITTER_EMAIL=… GIT_COMMITTER_DATE=… \
         git commit-tree "$TREE" ${parent:+-p "$parent"} -m "$message")

# 4. Push first; only advance the local ref after the remote ACKs (avoid the
#    local mirror running ahead of the remote)
#    Push the commit object to the remote branch; the remote validates parent
#    via fast-forward.
git -c "$authHeaderArg" push origin "$COMMIT:refs/heads/$branch"

# 5. After a successful push, CAS the local ref: three-arg update-ref; a parent
#    mismatch (mirror advanced by another path after we read parent) goes through
#    the stale-parent retry (see §Conflict handling).
git update-ref refs/heads/"$branch" "$COMMIT" ${parent:-}
```

> **Ordering matters**: do not advance the local ref before push. Push can fail
> under auth / network / branch protection / signed-commit policies. If we
> `update-ref` first, the read path after
> [VaultWriteFlusher.ts:268](backend/src/services/space-content/VaultWriteFlusher.ts#L268)
> would pull a commit from the mirror **that the remote hasn't accepted**,
> violating the flusher's invariant. When push fails, the local ref still points
> at the old parent and naturally falls into the stale-parent retry path.
>
> Failure taxonomy:
> - push non-zero + stderr contains `non-fast-forward`/`rejected`/`fetch first` → stale parent, retry
> - push non-zero + other stderr (401/403/protected branch / signed commits) → throw `VaultPushRejectedError` immediately and do **not** advance the local ref
> - `update-ref` CAS failure → stale parent, retry (same handler as push reject)

**Time budget (N=10 files, ~50KB each)**: local plumbing ~235 ms (read-tree ~10 + hash-object ×10 ~150 + update-index --index-info ~30 + write-tree ~30 + commit-tree ~10 + update-ref ~5) + git push ~400 ms ≈ **~640 ms total**, vs. the current Contents API path at ~4000 ms (2N × 200ms HTTPS round trips) — a 5–6× speedup. The bottleneck is the push network leg.

Idempotency (the caller is responsible for stripping every no-op before hash-object):
- **create/update**: `getBlobShaAtRef(parent, path) === gitBlobSha1(content)` → skip
- **delete**: `getBlobShaAtRef(parent, path) === undefined` (the path isn't in parent) → skip
- If `changes.length === 0`, return early without entering plumbing.
- Backstop: the "new tree == parent tree" guard in §2 step 3a absorbs any edge-case no-ops (e.g. the caller missed a delete check), preventing empty commits.

### 3. `VaultWriteFlusher.ts` rewrite

Code blocks being replaced:
- Internal helpers: `fetchFileSha` ([424–437](backend/src/services/space-content/VaultWriteFlusher.ts#L424-L437)), `githubPutContents` ([439–464](backend/src/services/space-content/VaultWriteFlusher.ts#L439-L464)), `githubDeleteContents` ([466–476](backend/src/services/space-content/VaultWriteFlusher.ts#L466-L476)), `throwGithubApiError` ([513–524](backend/src/services/space-content/VaultWriteFlusher.ts#L513-L524)), `encodeRepoPath` ([538–543](backend/src/services/space-content/VaultWriteFlusher.ts#L538-L543)), `refreshMirrorWithRetry` ([478–501](backend/src/services/space-content/VaultWriteFlusher.ts#L478-L501)), `applyMutation` ([355–393](backend/src/services/space-content/VaultWriteFlusher.ts#L355-L393)) → **delete**
- Main loop [219–266](backend/src/services/space-content/VaultWriteFlusher.ts#L219-L266) → **rewrite**

New main loop (after `mintVaultRepoScopedToken`, around line 202):

1. `await refreshMirrorBranch(repoFullName, branch, token)` — fetch the latest parent.
2. `parent = await resolveMirrorRef(repoFullName, branch)`.
3. Iterate `mutations` to build `changes: VaultBlobChange[]` **and maintain the reverse-index `changeToMutation: Map<VaultBlobChange, VaultMutation>`** (text only, per the §1 invariant); retry and failure-requeue paths must both go back to the original `VaultMutation` through this map, because `VaultBlobChange` drops fields such as the create-time `title` and other mutation metadata, while the `failedMutations` queue stores `VaultMutation` (see [VaultPendingWritesStore.ts:28](backend/src/services/space-content/VaultPendingWritesStore.ts#L28)):
   - delete → `existingSha = await getBlobShaAtRef(parent, path)`
     - `existingSha === undefined` → skip (idempotent: the path isn't in parent)
     - otherwise → `{ op: "delete", path }`
   - create / update → `content = encodeFileBody(mutation)`; `existingSha = await getBlobShaAtRef(parent, path)`
     - `existingSha === gitBlobSha1(content)` → skip (idempotent)
     - `mutation.op === "create" && existingSha` → `failedMutations.push(mutation)`, preserving today's `VaultCreatePathCollisionError` semantics
     - otherwise → `{ op: mutation.op, path, content }`, record into `changeToMutation`
4. If `changes.length === 0` → don't push; `consumeAndRequeue` as usual.
5. `commitMessage`: single-file keeps the existing `"Create/Edit/Delete <path>"` wording; multi-file uses `"Update <N> files"` with the body listing the paths.
6. `identity` is read from Config (see step 5).
7. Call `buildAndPushCommit(...)` after `options.refreshLock()`. On stale parent:
   - `refreshMirrorBranch` → `resolveMirrorRef` to obtain the new parent
   - **Rebuild `changes` and `changeToMutation` from the original `VaultMutation[]`** (idempotency outcomes can change under the new parent)
   - If the second push still fails → requeue all `VaultMutation` values collected via `changeToMutation.values()` into `failedMutations`; do **not** enqueue `VaultBlobChange[]`.
8. Drop the old `refreshMirrorWithRetry` call — the local ref is advanced only after a successful push (§2 steps 4–5), so the branch already reflects the remote tip and no further fetch is needed. Keep **one** defensive `refreshMirrorBranch` at the end of the flush to absorb any plugin-side pushes that may have happened during the flush.

### 4. Delete / keep list

- **Inside VaultWriteFlusher.ts**, every GitHub REST helper listed above, plus `encodeRepoPath` and `refreshMirrorWithRetry`: delete
- **`JolliVaultGitHubApi.ts`**: keep ([`JolliVaultProvisioningService.ts`](backend/src/services/JolliVaultProvisioningService.ts) still depends on it for one-off repo create / README cleanup)
- **`gitBlobSha1`**: keep (idempotency comparisons still need it)
- Import cleanup: drop references to `GITHUB_API_BASE` and `githubHeaders`

### 5. Size-limit defense

GitHub repo / file hard limits (orthogonal to the write channel, but although push has more headroom than the Contents API, we still need to intercept proactively so we don't push something broken to the remote):

- **Single file ≤ 100 MB**: while building `changes`, check `Buffer.byteLength(content, "utf8")`; any mutation over the threshold goes straight to `failedMutations` with a new `VaultFileTooLargeError` (new error type, reusing collision's failure semantics). The threshold is exposed via Config: `VAULT_MAX_FILE_BYTES`, default `95 * 1024 * 1024` (keeping headroom under GitHub's 100 MB hard limit).
- **Total push bytes**: accumulate the `changes` content size, and if over threshold, split sequentially into multiple consecutive `buildAndPushCommit` calls (each still 1 commit); splitting preserves per-mutation atomicity (never split a single file). Threshold via Config: `VAULT_MAX_PUSH_BYTES`, **default `256 * 1024 * 1024` (256 MiB)**.
  - This value is chosen because the web write path only has text-editing entry points and a normal flush is far below it; meanwhile `JolliVaultGitMirror`'s current `GIT_TIMEOUT_MS = 120_000` ([JolliVaultGitMirror.ts:14](backend/src/util/JolliVaultGitMirror.ts#L14)) and Redis lock TTL = 240s ([JolliVaultGitMirror.ts:68](backend/src/util/JolliVaultGitMirror.ts#L68)) mean a single GB-scale push would time out / lose the lock outright.
  - If we ever do need large-push scenarios in the future, we must also: (a) raise `GIT_TIMEOUT_MS`, and (b) call `options.refreshLock()` periodically while push is in flight to extend the Redis lock. This refactor doesn't implement either, so the threshold is capped at 256 MiB rather than 1.8 GB.
- The entry-point check sits after `changes` is built (§3 step 3) and before hash-object, so invalid blobs never enter the mirror object store.

### 6. New Config entries

Add to `configSchema.server` in `backend/src/config/Config.ts` (uppercase env keys, matching the existing convention at [line 185](backend/src/config/Config.ts#L185)):
- `VAULT_COMMIT_AUTHOR_NAME` (default `"Jolli App"`)
- `VAULT_COMMIT_AUTHOR_EMAIL` (default `"jolli-app[bot]@users.noreply.github.com"`)
- `VAULT_MAX_FILE_BYTES` (default `95 * 1024 * 1024`, single-file hard-limit defense)
- `VAULT_MAX_PUSH_BYTES` (default `256 * 1024 * 1024`, per-push split threshold; see §5 for rationale)

Read out via `vaultCommitIdentity()` inside VaultWriteFlusher and pass through to `buildAndPushCommit`.

## Verification

1. **Unit tests** — extend [`VaultWriteFlusher.test.ts`](backend/src/services/space-content/VaultWriteFlusher.test.ts): swap the `fetch` mock for mocks of the new `JolliVaultGitMirror` exports. Cover:
   - N mutations → `buildAndPushCommit` is called **exactly once**, with `changes.length === N`
   - Idempotency: all blob SHAs hit → `buildAndPushCommit` is not called at all
   - Create-collision: `VaultCreatePathCollisionError` is still thrown as today, queue is preserved
   - Push rejected once → retry succeeds / rejected twice → the whole batch goes to `failedMutations`
2. **New** `JolliVaultGitMirror.write.test.ts`: spin up a real `git init --bare` repo in tmpdir, verify `buildAndPushCommit` can actually write blobs / build the commit / push to the bare remote (`file://` remote), and read it back with the existing `listMirrorFiles` / `readMirrorFile`. Cover UTF-8 fixtures containing CJK characters to confirm non-ASCII paths and content survive losslessly.
3. **Local e2e**: bring up the backend, fire a series of `curl -X POST`s to create + edit + delete three files, wait for the debounce flush; `git -C $JM_VAULT_MIRROR_DIR/<owner>/<repo>.git log --oneline <branch>` should show **only 1 new commit**, and the corresponding commit in the GitHub repo UI should contain a multi-file diff.
4. **Rate-limit regression**: emit a metric/log on the flush path confirming the GitHub REST request count per flush = 0 (git-protocol traffic only).

## Open Questions / Risks

- **Commit identity**: default `Jolli App <jolli-app[bot]@users.noreply.github.com>`, but GitHub won't put a "Verified" badge on unsigned commits. If we need Verified, we'd have to GPG-sign (out of scope for this refactor).
- **Token scope**: `mintVaultRepoScopedToken` already grants `contents: write`, and git push over HTTPS relies on the same `contents: write`, so no GitHub App permission changes needed.
- **Branch protection**: if a user's vault repo has "Require signed commits" enabled, push will be rejected. Provisioning doesn't enable branch protection by default, but it's worth a comment as a reminder.
- **First-push edge case**: provisioning creates the repo with an initial README commit, so `parent` always exists; if provisioning ever changes to create an empty repo, `buildAndPushCommit` will need an `--empty` branch.