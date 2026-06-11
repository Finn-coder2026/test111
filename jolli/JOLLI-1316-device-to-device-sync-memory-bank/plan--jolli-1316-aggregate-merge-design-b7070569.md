---
type: plan
slug: jolli-1316-aggregate-merge-design-b7070569
---

# JOLLI-1316 — Device-to-Device Sync: `.jolli/` Aggregate File Design

**Branch:** `JOLLI-1316-device-to-device-sync-memory-bank`
**Status:** Design locked, backend validation pending implementation (2026-05-18)
**Owner:** foster.han

---

## 1. Scope

> **Strictly scoped to user personal spaces (`spaces.is_personal = true`).**
> JOLLI-1316 introduces no change to:
> - Jolli Memory spaces (the `isJolliMemory` ones)
> - Regular (non-personal, non-JM) spaces
> - Article spaces (the JOLLI-1398 git-backed article feature)
>
> Any code introduced here — provisioning, vault repos, mirror, ingest,
> migration, Redis cache (see §8.4) — only activates when the request
> resolves to the caller's *own personal space*. The check is enforced
> at the route boundary via `spaceDao.getPersonalSpace(userId)`. Existing
> git-backed infrastructure (`git_space_docs`, `GitSpaceContentProvider`,
> `GitBackedSpaceJobs`) stays untouched for non-personal spaces.

Personal Memory Bank syncs four aggregate JSON files plus a content-addressed
summaries directory under `<localFolder>/.jolli/`. Each device performs its
own merge of the aggregate files **client-side before push**; the backend's
only role is **well-formed validation** of the pushed result.

`config.json` (per-device UI preferences) is **not** synced — ignore it.

```
<localFolder>/
├── .jolli/
│   ├── manifest.json        ← file inventory                (custom merge)
│   ├── index.json           ← commit metadata index         (custom merge)
│   ├── branches.json        ← branch → folder mapping       (custom merge)
│   ├── catalog.json         ← commit narrative catalog      (custom merge)
│   ├── summaries/
│   │   └── <commitHash>.json ← per-commit AI summary body   (no merge — content-addressed)
│   └── config.json          ← per-device UI prefs           (IGNORED)
├── .transcripts/            ← opt-in, gated by `syncTranscripts` (D11)
└── <content>.md / .json     ← Memory Bank documents (synced via git default)
```

Device-local, **never** synced (under `~/.jolli/jollimemory/`):
`sync-state.json`, `sync.lock`, `config.json` (CLI device key).

---

## 2. Schemas (verified against real sample 2026-05-18)

### 2.1 `manifest.json`

```ts
{
  version: 1,
  files: Array<{
    path: string,
    fileId: string,                  // hex digest, primary key
    type: "commit",                  // discriminator
    fingerprint: string,             // content hash
    title: string,
    source: {
      commitHash: string,
      branch: string,
      generatedAt: string            // ISO8601 — MERGE TIEBREAK FIELD (nested!)
    }
  }>
}
```

### 2.2 `index.json`

```ts
{
  version: 3,
  entries: Array<{
    commitHash: string,              // primary key
    parentCommitHash: string | null, // tiebreak field
    treeHash: string,
    commitType: "commit" | "amend",
    commitMessage: string,
    commitDate: string,              // ISO8601
    branch: string,
    generatedAt: string,             // ISO8601 — MERGE TIEBREAK FIELD
    topicCount?: number,
    diffStats?: { filesChanged: number, insertions: number, deletions: number }
  }>
}
```

### 2.3 `branches.json`

```ts
{
  version: 1,
  mappings: Array<{
    folder: string,                  // INVARIANT: folder === canonical(branch)
    branch: string,                  // primary key
    createdAt: string                // ISO8601 (NOT used in merge)
  }>
}
```

### 2.4 `catalog.json`

```ts
{
  version: 1,
  entries: Array<{
    commitHash: string,              // primary key
    recap: string,                   // long-form prose
    ticketId: string,
    topics: Array<{
      title: string,
      decisions: string,
      category: string,              // e.g. "bugfix" | "ux" | "docs"
      importance: string,            // e.g. "major" | "minor"
      filesAffected: string[]
    }>
  }>
}
```

### 2.5 `summaries/<commitHash>.json`

Content-addressed by commit hash. No custom merge — each commit produces an
immutable file; git default merge applies. The filename's hash **must
equal** an embedded `commitHash` field (validated server-side).

---

## 3. Merge rules (client-side)

All four functions are deterministic and order-independent. The version
field in the envelope is treated as opaque — if two devices disagree, the
merger keeps either (it's the backend's job to flag schema-breaking
divergence, not the merger's).

### 3.1 `manifest.json` — dedupe by `fileId`, newer `source.generatedAt` wins

```ts
mergeManifest(local: Entry[], remote: Entry[]): Entry[] {
  const byId = new Map<string, Entry>();
  for (const entry of [...local, ...remote]) {
    const existing = byId.get(entry.fileId);
    if (!existing || entry.source.generatedAt > existing.source.generatedAt) {
      byId.set(entry.fileId, entry);
    }
  }
  return [...byId.values()];
}
```

**Deletion semantics — zombie tolerance:** no tombstone. After merge, a
consumer that walks each entry's `path` against the working tree and finds
the file missing treats the entry as deleted. The next manifest regen
prunes the zombie permanently.

### 3.2 `index.json` — dedupe by `commitHash`, 2×2 tiebreak

```ts
mergeIndex(local: Entry[], remote: Entry[]): Entry[] {
  const byHash = new Map<string, Entry>();
  for (const entry of [...local, ...remote]) {
    const existing = byHash.get(entry.commitHash);
    if (!existing) {
      byHash.set(entry.commitHash, entry);
      continue;
    }
    const aHasParent = existing.parentCommitHash != null;
    const bHasParent = entry.parentCommitHash != null;
    if (aHasParent === bHasParent) {
      if (entry.generatedAt > existing.generatedAt) byHash.set(entry.commitHash, entry);
    } else {
      byHash.set(entry.commitHash, bHasParent ? entry : existing);
    }
  }
  return [...byHash.values()];
}
```

| local `parentCommitHash` | remote `parentCommitHash` | winner |
|---|---|---|
| has value | has value (equal or not) | newer `generatedAt` |
| `null` | `null` | newer `generatedAt` |
| has value | `null` | local |
| `null` | has value | remote |

### 3.3 `branches.json` — dedupe by `branch`

```ts
mergeBranches(local: Entry[], remote: Entry[]): Entry[] {
  const byBranch = new Map<string, Entry>();
  for (const entry of [...local, ...remote]) byBranch.set(entry.branch, entry);
  return [...byBranch.values()];
}
```

Invariant `folder === canonical(branch)` is plugin/CLI's write-time
responsibility; merge trusts it. Backend rejects pushes where the
invariant is broken.

### 3.4 `catalog.json` — dedupe by `commitHash`, no tiebreak

```ts
mergeCatalog(local: Entry[], remote: Entry[]): Entry[] {
  const byHash = new Map<string, Entry>();
  for (const entry of [...local, ...remote]) byHash.set(entry.commitHash, entry);
  return [...byHash.values()];
}
```

---

## 4. `.transcripts/` opt-in

Unchanged from final-plan D11:

- Default `syncTranscripts: false` → `.transcripts/` never enters git.
- On → plugin uncomments the `.transcripts/` line in the auto-managed
  `.gitignore`; `.txt` files inside `.transcripts/` are allow-listed; they
  merge via git default.

---

## 5. Backend validation (this repo's deliverable)

The backend webhook receives the post-merge `.jolli/` state from the
client. Validation is **well-formedness only** — it doesn't run merge.
Each file failing any check rejects the push with a descriptive error.

| File | Checks |
|---|---|
| `manifest.json` | Schema; unique `fileId` across `files[]`; each entry has `source.generatedAt` parseable as ISO8601 |
| `index.json` | Schema; unique `commitHash` across `entries[]`; each entry has `generatedAt`; `parentCommitHash` is string or null |
| `branches.json` | Schema; unique `branch` across `mappings[]`; **`folder === canonical(branch)`** for every entry |
| `catalog.json` | Schema; unique `commitHash` across `entries[]` |
| `summaries/<hash>.json` | Schema; embedded `commitHash` field (if any) equals filename hash |

`canonical(branch)` is the same function plugin/CLI use to derive folder
names from branch names (kebab-case slugification, replace `/` with `-`,
lowercase). The exact algorithm needs to be confirmed and made shared.

Backend impl location: TBD — likely a new validator module under
`backend/src/util/JolliMemoryAggregateValidator.ts` (or similar), wired
into the existing push / webhook router. Determined during implementation.

---

## 6. Implementation strategy

| Repo | Responsibility |
|---|---|
| `jolli-338` (this repo) | Backend validator + this design doc. No client-side merge code. |
| VSCode plugin repo (external) | Implements `mergeManifest/Index/Branches/Catalog` per §3. Follow-up PR. |
| `@jolli.ai/cli` repo (external) | Same — independent reimplementation, kept in sync with this spec. |

The three implementations of merge logic (backend reference, plugin,
CLI) are deliberately **independent** — no shared package. The spec in §3
is authoritative; each side cites it.

Risk: spec drift if the three implementations diverge. Mitigation:
backend validation rejects malformed merges, surfacing drift early.

---

## 7. Testing strategy

Backend validator unit tests:

- Each file: valid sample passes; duplicate primary key fails; missing
  required field fails; malformed JSON fails.
- `branches.json`: non-canonical folder fails (e.g., `folder: "main"` for
  `branch: "feat/foo"`).
- `summaries/<hash>.json`: embedded `commitHash` differs from filename →
  fails.

Optional (cross-file) checks deferred:

- `summaries/<hash>.json` exists for every `catalog.json` entry's
  `commitHash` (and vice versa).
- `manifest.json` `path` values resolve to actual files in the push set.

---

## 8. Pre-vault → vault-bound migration (first-sync bootstrap)

Personal spaces created before vault sync have **no `metadata.vault`** — their
docs live in the `docs` table. On the user's first sync, the plugin
bootstraps a one-way migration into the new git-backed vault. The flow is
**plugin-driven**; the backend's role is to (a) hand over the legacy DB
content, (b) stamp `metadata.vault` once the plugin has finished pushing.

**Schema decision (2026-05-21):** vault state lives in `spaces.metadata.vault =
{ repo }` (JSONB), **not** in `spaces.backing_type` and **not** in
`space_content_backings`. The latter two are reserved exclusively for the
existing article-style read-only git-backed space path (JOLLI-1398) and must
not be cross-contaminated. Personal vault spaces keep `backing_type='db'`
forever; the discriminator that routes reads/writes to
`VaultWriteAwareContentProvider` is `space.metadata?.vault != null`.

Only `repo` is stored — `branch` is the global `VAULT_DEFAULT_BRANCH = 'main'`
constant, controlled at provisioning, no per-space override. `repo` is
persisted (not derived from `space.slug`) so a future slug rename can't
silently retarget the vault to a non-existent GitHub repo: GitHub keeps the
original repo name, the stored `repo` keeps the binding stable. No data
migration is needed — pre-existing personal vault spaces (none in production
yet, per O8) are simply re-bound on the next `/complete-migration` call.

### 8.1 Step-by-step

| # | Actor | Action |
|---|---|---|
| 1 | Plugin | `POST /api/mb-sync/credentials` — same call as the steady-state. |
| 2 | Backend | Ensures vault repo (`<JM_VAULT_ORG>/<space.slug>`) exists; mints installation token. **Does not stamp `metadata.vault` yet** — that happens at step 8 after the push is verified. Response includes **`alreadyVaultBound: boolean`**. |
| 3 | Plugin | Sees `alreadyVaultBound === false` → calls `GET /api/mb-sync/legacy-content`. |
| 4 | Backend | Dumps every alive doc in the personal space (`spaceDao.getPersonalSpace` + `docDao.listDocs`) as JSON: `{ id, jrn, slug, path, docType, parentId, content, contentType, sortOrder, createdAt, updatedAt }`. Idempotent: returns `alreadyMigrated: true` + empty `docs[]` when the space is already vault-bound (defensive against retry races). |
| 5 | Plugin | Merges DB content into its in-memory Memory Bank state, then writes the merged result into the working folder (`<workspace>/.jolli/...`). |
| 6 | Plugin | `git push` to vault repo (regular `JolliApiKey` → git installation token flow). |
| 7 | Plugin | `POST /api/mb-sync/complete-migration` with the user's API key. |
| 8 | Backend | Stamps `spaces.metadata.vault = { repo }` (via `spaceDao.updateSpace({ metadata })`). Idempotent: re-calling on an already-bound space is a 200 no-op. |
| 9+ | Plugin | Steady-state: pure git pull/push + `notify-push`. No more `legacy-content` / `complete-migration` calls. |

### 8.2 Migration state — derived, not stored

There is **no separate `personal_space_migrations` table**. Migration
state is fully expressed by `spaces.metadata.vault`:

| `metadata.vault` | What it means |
|---|---|
| `undefined` | Personal space has never been migrated — DB is the source of truth |
| `{ repo }` | Migration completed — vault repo is the source of truth |

`spaces.updated_at` provides the flip timestamp; failures are logged via
the standard `getLog` channel, not persisted. An earlier draft of this
plan introduced a phase-tracking table (`pending` / `provisioned` /
`pushed` / `flipped` / `failed`); it was removed because every phase
collapsed to the "vault binding present yes/no" distinction once the
plugin took over the bootstrap push. See [feedback_schema_minimalism](/home/foste/.claude/projects/-home-foste-jolli-jolli-338/memory/feedback_schema_minimalism.md) —
derived state doesn't get its own column.

### 8.3 What stays in `docs` after migration

The old `docs` rows are **intentionally left in place** (no soft-delete, no
hard delete). Rationale: cheap rollback path. If git ever proves
catastrophic, ops can `UPDATE spaces SET metadata = metadata - 'vault'
WHERE id = X` and the old content reappears. Long-term, a follow-up ticket
can prune post-migration `docs` rows once the vault path has bedded in.
For now double-storage costs nothing on Jolli's scale.

### 8.4 Web UI read path — Redis-cached direct mirror read

**Decision (2026-05-19, schema-corrected 2026-05-21):** **personal vault
spaces** do **NOT** use `git_space_docs`. Reads go directly from the
local bare mirror with a Redis cache in front. `git_space_docs` stays
as-is and **continues to back JOLLI-1398 article spaces unchanged** —
the change is strictly isolated to spaces where
`space.metadata?.vault != null`.

Rationale:

- `git mirror` is the single source of truth; `git_space_docs` is
  derived state. Keeping it in sync requires a rebuild on every
  `notify-push` (20-100 ms DELETE + bulk INSERT) and carries a stale
  window if the rebuild fails after the git push succeeded.
- Redis-cached direct read gets to ~1-2 ms hot-path (vs ~5 ms DB index
  seek, ~50 ms uncached git fork) while keeping the mirror as the only
  authoritative store.
- Jolli already has Redis in the infrastructure (used for log-level
  state per [Config.ts](backend/src/config/Config.ts)) — no new
  dependency.

**Cache key shape** (commit-versioned, no explicit invalidation needed):

```
vault:tree:<spaceId>:<commitSha>     →  serialized tree listing (~100 KB / 500 files)
vault:doc:<spaceId>:<commitSha>:<path>  →  individual file content (optional)
```

Each commit produces fresh keys; old keys age out by TTL. notify-push
records the new `commitSha` somewhere queryable (existing
`space_content_backings.last_indexed_commit_sha` works) so reads find
the latest key without a per-request `git rev-parse`.

**TTL safety net**: 10 min, so any code path that forgot to bump
`last_indexed_commit_sha` (e.g. an out-of-band GitHub web edit before
the webhook lands) self-heals.

**What stays in JOLLI-1316 vs deferred:**

| Item | This ticket | Follow-up |
|---|---|---|
| `JolliVaultIngestService.ingest` validation of `.jolli/` | ✓ | — |
| `JolliVaultIngestService.ingest` reindex into `git_space_docs` | currently wired in | **to remove once direct-read lands** |
| Redis-cached direct read implementation | — | new ticket JOLLI-X |
| `SpaceContentProvider` routing (vault vs article) | — | new ticket JOLLI-X |

The currently-wired `reindexUserMarkdown` step lives on as a temporary
bridge: it makes the Web UI display correctly today via the same
`GitSpaceContentProvider` that article spaces use. Once the Redis-cached
direct-read provider ships, that reindex call is removed and vault rows
in `git_space_docs` get cleaned up.

### 8.5 Web UI editing of git-backed personal spaces

**Out of scope for JOLLI-1316.** After flip, the web UI is **read-only**
for the user's personal space. A separate ticket adds a web UI → vault
write path (web UI POSTs → backend commits via vault App installation
token → mirror updates → Redis cache invalidates). Until that lands,
all writes flow through plugin/CLI git push.

---

## 9. Outstanding items

| # | Item |
|---|---|
| O1 | Define `canonical(branch)` algorithm precisely — plugin/CLI/backend all need to agree. Likely a shared util that gets copied (since the three live in different repos). |
| O2 | Decide whether backend ever performs a "self-heal" merge of a malformed push (auto-fix and re-commit) or strictly rejects. Default: reject. |
| O3 | Decide validator hook point in backend (existing `PushRouter` vs new sync route vs webhook handler). |
| O4 | Cross-file consistency checks in §7 (deferred) — call out as future work or in scope? |
| O5 | Web UI write path for git-backed personal spaces — separate ticket (see §8.5). |
| O6 | `docs` table garbage collection after migration is fully bedded in (see §8.3). |
| O7 | Should backend verify the plugin actually pushed before flipping? Today `/complete-migration` trusts the plugin's claim; could pull mirror and check for non-empty content first. Defer until we see flips arriving without corresponding repo content. |
| O8 | **Redis-cached direct mirror read for vault spaces** (see §8.4) — **landed in this PR**. `VaultMirrorContentSource` + `SpaceContentProviderFactory` routing on `space.metadata?.vault != null`, with Redis cache. No once-migration to clean up `git_space_docs` was needed (no production personal space had ever been bound to vault before this change). |