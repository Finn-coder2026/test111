---
type: plan
slug: sync-allowlist-staging-8d158924
---

# Sync staging: `git add --all` → owned-path allowlist

**Status**: proposed (v5.1 — single-delivery Phase 1 retained; root `.jolli/` corrected to host ONLY `repos.json` per user clarification "vaultFolder/.jolli/ 目录下只有 repos.json", classifier kinds reduced from 6 root-* + 5 repo-* to 2 root-* + 5 repo-*, `repos.json` documented as both identity registry AND chain-spawn source-cwd back-reference)
**Owner**: foster.han
**Branch (planned)**: `sync-allowlist-staging`
**Related**: [sync-symlink-quarantine-terminal.md](sync-symlink-quarantine-terminal.md) (§P2 quarantine — this plan retires it)
**Supersedes**: v1 in-memory write-journal proposal (rejected because the journal cannot bridge QueueWorker → SyncEngine across processes; see §"Why not a write journal" below).

## ROI & urgency

This is structural cleanup, not a fire. It closes a class of "I forgot a deny rule" bugs we haven't actually been bitten by, removes ~270 lines of `SymlinkSweep` + 7 sections of `.gitignore` + `LocalGitExclude` quarantine + AllowList §1, and replaces "trust everything except…" with "trust only what FolderStorage emits." Net code reduction roughly 500 lines. Worth doing, **not worth jumping queues for.**

**One concurrent-write data-loss class IS in production today** (R8/R9 in the risk table — see §"Standalone hotfix" below). That portion should be extracted and shipped independently of this plan, not packaged inside it. The rest of the plan can then be evaluated on its own merits.

## Standalone hotfix: sync ↔ QueueWorker exclusion (ship first, independently)

R8 (torn multi-file write being staged by `git add --all`) and R9 (`git pull` corrupting a working tree QueueWorker is concurrently writing to) exist under today's `stageAll` path, not just under this plan's `stageVault`. They're production bugs masquerading as Phase 1 prep.

Extract them: ship a separate PR — call it `sync-vault-write-lock` — that:

1. Adds the new `acquireVaultWriteLock(localFolder, mode)` helper alongside the existing `acquireWorkerLock`, scoped to the vault working tree (not per-source-repo); see §"Cross-process exclusion: vault-wide writer lock" for the full rationale.
2. Switches **QueueWorker** to acquire `vault-write.lock` (fail-fast) in addition to its existing per-repo `worker.lock` (which stays, narrower). This is the change that closes R8/R9 today — without it, a second-repo worker can write to the shared vault during a sync round.
3. Adds `vault-write.lock` acquisition to `SyncEngine.runRound` (blocking with 60 s wait, before `git pull`, release after `git push` / on every error path).
4. Wires mtime-refresh during long syncs so a slow network pull doesn't trip stale-lock reclamation.
5. Wires the chain-spawn-on-sync-release behaviour so post-commit hook entries that arrived during the held window don't sit stranded.
6. Adds / repurposes the `SyncPhase.waitingForWorker` UX label so the user sees "Sync: Waiting for AI summarization to finish…" during the lock-acquisition window instead of a misleading "Syncing memory bank…".

This PR is **independently revertible** and unblocks the rest of this plan. It also de-risks Phase 2's dogfood — without the hotfix, the `unowned` canary would false-fire on torn-write windows and we couldn't trust the signal.

Estimated effort: 1 day code + a day of dogfood watch. (Up from "half-day" — the per-vault scoping vs the wrongly-assumed per-worktree scoping is the difference.) After it ships, the rest of this plan starts at Phase 0 with R8/R9 already in the "neutralised" column.

## Motivation

Today the steady-state sync round ends with `git add --all` over the Memory Bank vault. Everything that isn't denied by `.gitignore` / `.git/info/exclude` ends up on the personal-space remote. That's blacklist thinking — anything we forget to deny leaks.

The denylist surface we currently maintain:

- `MemoryBankBootstrap.ensureBootstrap` writes a 7-section `.gitignore` (§0 deny-all → §1 re-allow `.gitignore` + dirs → §2 broad allow `*.md` / `*.json` → §3 deny dot-prefixed → §4 re-allow `.jolli/` selectively → §5 whitelist aggregates → §6 summaries `*.json` → §7 plans/notes extension filter → transcripts trailer per `syncTranscripts`). [cli/src/sync/MemoryBankBootstrap.ts:230-243](cli/src/sync/MemoryBankBootstrap.ts#L230-L243)
- `LocalGitExclude.appendLocalExclude` writes `.git/info/exclude` for the symlink quarantine dir.
- `SymlinkSweep` quarantines (`rename`) every symlink so `git add --all` can't see it — moves user files, which is itself questionable UX (per [sync-symlink-quarantine-terminal.md](sync-symlink-quarantine-terminal.md)).
- AllowList §1 covers the global `~/.jolli/jollimemory/config.json` (auth tokens / API keys) so the wrong file doesn't slip in if a misconfigured caller points the vault at the global config dir. (The per-vault `.jolli/config.json` at the vault root carries **repo identity** and **must sync** — see [AllowList.ts:14-25 + 50-58](cli/src/sync/AllowList.ts#L14-L58). The plan's classifier explicitly emits `root-config` / `repo-config` kinds for those, NOT null.)

`FolderStorage` is the only writer that puts bytes into the vault working tree, and it owns a small, well-known set of path patterns: `.jolli/summaries/*.json`, `.jolli/index.json`, `<branch>/<slug>-<hash8>.md`, etc. If staging is restricted to those patterns, everything else (OS junk, IDE swap files, hostile peer symlinks materialised by `git pull`, user-created files we didn't put there) is structurally invisible to the commit. The change is from denylist (`.gitignore`) to allowlist (path-pattern classifier).

## Outcome

After this change:

- `SyncEngine.doRound` stages by enumerating `git status --porcelain -z` and filtering through `storage.classifyPath(relPath)`.
- `.gitignore` shrinks to a minimal deny-all + allow-self template, **kept tracked** under the `root-gitignore` classifier kind (see §".gitignore handling" for why "never committed" is wrong here).
- `SymlinkSweep` is deleted.
- `LocalGitExclude`'s quarantine line is deleted.
- AllowList §1's deny path stays — its target is the **global** `~/.jolli/jollimemory/config.json` which lives outside the vault tree and would never appear in `git status` anyway. The per-vault `.jolli/config.json` carrying repo identity IS classified as owned (`root-config` / `repo-config`) and continues to sync. Phase 3's deletion of AllowList §1 is therefore scoped: only the parts that overlap with the old denylist-via-`.gitignore` get removed; the global-config-path guard stays.
- FolderStorage writes acquire `O_NOFOLLOW` defense for the local-traversal case.

`core.symlinks=false` is **already enforced** — `GitClient` injects `-c core.symlinks=false` on every invocation plus `persistCoreSymlinks` after clone/init. Incoming hostile mode-120000 entries materialise as plain text files. No work needed for that layer.

## Why not a write journal

The first draft of this plan proposed an in-memory `VaultWriteJournal` populated by FolderStorage write/delete sites, drained by SyncEngine at round end. That design is incorrect for the actual process topology:

- **QueueWorker** is launched by the post-commit git hook as a detached process. It calls `setActiveStorage(createStorage(...))` ([QueueWorker.ts:243-244](cli/src/hooks/QueueWorker.ts#L243-L244)) and writes summaries / index entries to the vault. The process exits as soon as the queue is drained — any in-memory journal goes with it.
- **SyncEngine** runs inside the long-lived VS Code extension process (or a separate CLI invocation). Its `FolderStorage` instance is a different object in a different process. Its in-memory journal is empty even though the vault has new files from QueueWorker.

A journal therefore needs persistence + concurrency control — `O_APPEND` JSONL, atomic-rename drain, crash recovery for the in-flight drain. All to model state that `git status` already exposes for free.

The owned-path classifier (Option B) sidesteps the entire coordination problem:

- `FolderStorage` exposes a **pure function** `classifyPath(relPath) → kind | null` describing which paths it owns and how.
- SyncEngine runs `git status --porcelain -z`, filters entries through `classifyPath`, stages the survivors.
- Pattern recognition doesn't care which process wrote the file or when.
- No concurrency, no persistence, no drain logic.

The remaining risk is pattern drift (FolderStorage adds a new write site, forgets to update the classifier). The journal model had the same risk (forget to call `journal.add` at the new write site) — but the classifier risk is mitigated by a single round-trip integration test that asserts every file FolderStorage writes is classified non-null.

## Cross-process exclusion: vault-wide writer lock

**Allowlist staging alone is not enough.** `git status` is a *point-in-time snapshot*; if a writer is mid-round when SyncEngine reads it, the snapshot can capture an inconsistent view:

- Multi-file writes (a new summary + the `index.json` update that references it + a `shadow-status` flip) are atomic per-file but not across files. SyncEngine running `git status` between any two of those steps stages a commit that promises X but doesn't reference X.
- `git pull` during the sync round modifies the same working tree a writer might be writing to → real corruption (e.g. index merge from upstream colliding with a worker's in-flight index update).

### Why the existing `worker.lock` is the wrong primitive

The v2 plan proposed reusing QueueWorker's existing `worker.lock`. Two reasons that's broken against the actual code:

- **`acquireWorkerLock` is fail-fast, not blocking.** [Locks.ts:188](cli/src/core/Locks.ts#L188)-style implementations return `false` immediately when the lock is held; QueueWorker on `false` exits the process ([QueueWorker.ts:247-251](cli/src/hooks/QueueWorker.ts#L247-L251)). The plan claimed "a worker spawn blocks on the lock until release" — it doesn't. The worker exits and the queue entry sits stranded.
- **`worker.lock` is per-worktree, not per-vault.** The lock file lives at `<projectDir>/.jolli/jollimemory/git-op-queue/worker.lock` — per-source-repo. The vault is at `<localFolder>` and hosts content from **multiple source repos** as sibling `<repoFolder>/` subtrees. Sync acquiring repo A's worker.lock does NOT prevent repo B's QueueWorker from writing into the shared vault at `<localFolder>/<repoB>/.jolli/…` during sync. Cross-process safety only holds if the lock spans the **entire vault working tree**.

### The correct primitive: per-vault writer lock

Introduce a new lock file scoped to the vault. **Location must be outside the vault** because the vault's `.git/` doesn't exist before clone/init, and QueueWorker needs the lock acquirable **before any storage construction** (see "Acquisition order" below).

- Location: `~/.jolli/jollimemory/locks/vault-<sha256(canonicalLocalFolder)>.lock`. Per-user, keyed by the canonicalised absolute path of `<localFolder>`. Always reachable regardless of whether the vault has been initialised yet. Different `<localFolder>` values map to different lock files. **Canonicalisation contract** (shared helper used by sync AND worker — they MUST agree byte-for-byte):
  1. Resolve `~` to `os.homedir()`.
  2. Convert to absolute path via `path.resolve(s)` — lexical only, no fs access.
  3. Walk up the path looking for the **nearest existing ancestor** and `fs.realpathSync.native()` THAT (resolving any symlinks in the parent chain); then re-append the non-existent tail segments lexically. This handles the cold-start case where `<localFolder>` doesn't exist yet (about to be cloned into) — pure `realpath` would throw ENOENT. The ancestor-realpath approach gives a stable hash before AND after the vault materialises, so the lock the worker acquires at cold-start matches the one sync acquires post-init.
  4. Normalise case: lowercase on `process.platform === "win32"` or `"darwin"` (case-insensitive filesystems); preserve case on Linux.
  5. Trim trailing separator. Trim duplicate separators.
  6. Hash the resulting string with SHA-256.

  A single `canonicaliseLocalFolder(s): string` helper in `cli/src/sync/VaultLockPath.ts` encapsulates all six steps. Sync and worker import the same helper.
- Held by **anyone who mutates the vault working tree**: every QueueWorker for every repo using this vault, and every sync round.
- Implementation: extend the existing `Locks.ts` helpers (`acquireFileLock` / mtime-refresh / stale-reclaim) into a new `acquireVaultWriteLock(localFolder, opts)` with a **blocking-with-timeout** mode. The default 5-min stale threshold + mtime refresh pattern carries over.
- The lock directory `~/.jolli/jollimemory/locks/` is created at first acquisition with `mkdir -p`. Its existence and writability are themselves a precondition — if it can't be created (permission / disk full), worker AND sync abort with a clear error. This is the same trust boundary the existing global config dir already relies on.

### Acquisition order — QueueWorker must lock before constructing storage

`createStorage` → `createFolderStorage` → `resolveKBPath` has **side effects**: it creates `<localFolder>/<repoFolder>/.jolli/` and writes a stub `.jolli/config.json` if missing ([StorageFactory.ts:64](cli/src/core/StorageFactory.ts#L64)). [SyncBootstrap.ts:175](cli/src/sync/SyncBootstrap.ts#L175) explicitly defers `resolveKBPath` for this reason — calling it before clone/init resolves identity from a half-initialised vault and produces phantom `<repo>-N` directories.

Today's QueueWorker calls `createStorage` at [QueueWorker.ts:241](cli/src/hooks/QueueWorker.ts#L241) **before** `acquireWorkerLock` at line 247 — fine under per-worktree fail-fast semantics, broken under per-vault blocking semantics because two workers concurrently entering `createStorage` would race on KB path resolution.

The fix is to move lock acquisition **before** any storage / KB-path side effect:

```ts
// New ordering in QueueWorker.runWorker:
1. setLogDir(cwd);
2. const localFolder = await readLocalFolderFromConfig();  // pure read, no side effects
3. const vaultLock = await acquireVaultWriteLock(localFolder, "fail-fast");
   if (!vaultLock) { log.info("Another vault writer is active — exiting"); return; }
4. try {
5.   const storage = await createStorage(cwd, cwd);    // KB-path resolution now safe — we hold the lock
6.   setActiveStorage(storage);
7.   const workerLock = await acquireWorkerLock(cwd);  // per-repo queue-ordering lock, narrower
8.   ...
9. } finally { await vaultLock.release(); }
```

Sync uses the same ordering (lock first, then any vault-touching prep). The lock acquisition only depends on `<localFolder>` — which is config, read with no side effects — not on storage being constructed.

API shape:

```ts
type AcquireMode = "fail-fast" | { wait: number /* ms */ };

async function acquireVaultWriteLock(
  localFolder: string,
  mode: AcquireMode,
): Promise<{ release(): Promise<void>; refresh(): Promise<void> } | null>;
```

- `fail-fast`: existing semantics — return `null` if held, caller decides what to do. This is what QueueWorker uses today (via its lock) and continues to use.
- `wait: 60_000`: poll-with-backoff up to 60 s; return the handle on acquisition; `null` on timeout.

### How callers change

- **QueueWorker**: switches from `acquireWorkerLock` (per-worktree, fail-fast) to `acquireVaultWriteLock(localFolder, "fail-fast")`. A second worker on the same vault — for the same OR a different source repo — sees the lock held and exits. On the original worker's release, the existing chain-spawn pattern picks up any pending queue entries.
- **SyncEngine**: acquires `acquireVaultWriteLock(localFolder, { wait: 60_000 })` at round start (before `git pull`), refreshes mtime every 60 s during the round (so a slow pull doesn't trip stale-reclaim), releases on every exit path (commit success, push failure, mid-merge bail, thrown exception).

### Worker re-trigger after sync release

Because QueueWorker invocations during the held window exit immediately (fail-fast), there's a window where post-commit hooks fire, spawn a worker, the worker exits, and the queue entry sits stranded with no one to drain it.

Two fixes:

- **(a)** Switch `acquireVaultWriteLock` for QueueWorker to `wait`-mode too, so workers queue up behind sync. Trade-offs: simple to wire (workers just block instead of fail-fast), but it inverts the existing worker-vs-worker fast-fail semantics across all repos sharing a vault; a 60 s sync round means every post-commit hook in that window pays the wait latency. Manageable.
- **(b)** On sync release, sync explicitly chain-spawns a worker per source repo with a pending queue. Caveat: the queue is NOT under the vault — `git-op-queue/` is at `<sourceCwd>/.jolli/jollimemory/git-op-queue/` ([Locks.ts:10](cli/src/core/Locks.ts#L10), [SessionTracker.ts:507](cli/src/core/SessionTracker.ts#L507), [PostCommitHook.ts:117](cli/src/hooks/PostCommitHook.ts#L117)), and `launchWorker(cwd)` needs the source cwd. The "vault → source cwd[]" registry already has a home: **`<vaultRoot>/.jolli/repos.json`** carries a source-cwd back-reference per entry (see §"`repos.json` — the only root-level aggregate"). Sync release reads `repos.json`, for each entry checks if `<sourceCwd>/.jolli/jollimemory/git-op-queue/` is non-empty, calls `launchWorker(sourceCwd)`. No separate registry file. Phase 0.1 confirms the `repos.json` source-cwd field is present (or adds it as part of this plan's schema work).

**Recommend (a)** — wait-mode is structurally simpler and avoids the registry. The latency cost is bounded (worker waits at most 60 s, same as sync's own wait timeout). If wait-mode reveals worker-vs-worker pile-up issues in dogfood, swap to (b) later — wait-mode → (b) is reversible.

Phase 1 implements (a) and includes a test (`SyncEngine.workerLockWait.test.ts`) that asserts: sync holds lock → worker spawn → worker blocks → sync release → worker proceeds → queue drains. Worker `wait` timeout is the same 60 s as sync's; if it times out (sync wedged), worker exits with a warn log so the queue entry is visible to operators rather than silently lost.

### UX during the wait window

When sync is blocked acquiring the lock (worker is mid-LLM), the sidebar must say so rather than lying with "Syncing memory bank…". Reuse the existing `SyncPhase.waiting` channel (added in the current branch's PHASE_LABELS work):

- `SyncPhase.waiting` already exists and currently maps to "Sync: Another device is syncing — waiting…". Repurpose / extend.
- Either add a new `SyncPhase.waitingForWorker` value with label "Sync: Waiting for AI summarization to finish…", or relabel the existing `waiting` to be source-agnostic and pass extra context.

Small Phase 2 task; the actual indicator is already wired (see `StatusOrchestrator.PHASE_LABELS`).

### Why not the other direction (worker waits for sync)?

Worker invocations are post-commit and async — no user is waiting on them. Sync is the visible "memories are out of date until this finishes" path. Sync blocking on worker (with the 60 s timeout fallback) keeps sync latency bounded and predictable. The reverse would make user-perceived sync time depend on a queued AI summary call, which can run tens of seconds on a cold model.

### Lock semantics summary

| Lock | Scope | Mode | Held by |
|---|---|---|---|
| `sync.lock` (existing) | machine-wide per-user (see [SyncLock.ts:1](cli/src/sync/SyncLock.ts#L1)) | fail-fast (sync-vs-sync coalesce) | SyncEngine only |
| `vault-write.lock` (new) | per-vault, keyed by `sha256(canonicalLocalFolder)` at `~/.jolli/jollimemory/locks/vault-<hash>.lock` | blocking-with-timeout for sync; fail-fast for workers | sync + every worker on any repo in the vault |
| `worker.lock` (existing, per-worktree) | per-source-repo at `<projectDir>/.jolli/jollimemory/git-op-queue/worker.lock` | fail-fast | only QueueWorker (kept as a worker-vs-worker-for-same-repo lock, narrower than `vault-write.lock`) |

The two worker locks aren't redundant: `vault-write.lock` prevents any cross-repo concurrent writes inside one vault; `worker.lock` prevents two workers for the **same** source repo from racing on `<projectDir>/.jolli/jollimemory/git-op-queue/` (queue entry ordering). They protect different invariants.

### Phasing

The lock work ships as a **standalone PR** before this plan starts — see §"Standalone hotfix". By the time Phase 0 begins, R8/R9 are already closed in production and the dogfood signal in Phase 2 is trustworthy.

## Architecture

### `classifyVaultPath` — pure module-level function

The classifier is a **module-level function**, not a method on any storage instance — earlier drafts put it on `StorageProvider` but FolderStorage's constructor has side effects (creates KB directories, writes stub config) and forcing `RoundState` to carry a constructed instance would order-violate `fetchOrClone` (see §"Staging step in SyncEngine"). The classifier is grammar-only; it doesn't need any instance state.

```ts
// cli/src/sync/VaultPathClassifier.ts
// Path roots:
//   - <vaultRoot>                        = git working tree root (== <localFolder>)
//   - <vaultRoot>/.gitignore             = engine-managed gitignore (kept tracked)
//   - <vaultRoot>/.jolli/repos.json      = the ONLY root-level aggregate. Indexes
//                                          per-repo identity + source-cwd back-refs.
//                                          Other aggregates from AllowList's
//                                          ALLOWED_AGGREGATE_FILES (manifest /
//                                          index / branches / catalog / config)
//                                          do NOT live at vault root — they're
//                                          per-repo.
//   - <vaultRoot>/<repoFolder>/          = per-source-repo content. <repoFolder>
//                                          is the slug from KBPathResolver, NOT
//                                          a fixed string; one vault hosts N repos.
//   - <vaultRoot>/<repoFolder>/.jolli/   = per-repo aggregates + content dirs
//   - <vaultRoot>/<repoFolder>/<branch>/ = per-repo visible markdown
//
// Classifier patterns therefore split into a SHORT root-level form (only the
// gitignore + repos.json) and the much larger per-repo form.
export type OwnedPathKind =
  // Root-level (just two entries):
  | "root-gitignore"   // .gitignore — kept tracked for migration safety, see §".gitignore handling"
  | "root-repos"       // .jolli/repos.json — see §"repos.json schema" for the full responsibilities
  // Per-repo aggregates + content (live under <repoFolder>/):
  | "repo-config"      // <repoFolder>/.jolli/config.json — repo identity, MUST sync (see AllowList.ts:50-58)
  | "repo-index"       // <repoFolder>/.jolli/index.json
  | "repo-manifest"    // <repoFolder>/.jolli/manifest.json
  | "repo-branches"    // <repoFolder>/.jolli/branches.json
  | "repo-catalog"     // <repoFolder>/.jolli/catalog.json
  | "summary"          // <repoFolder>/.jolli/summaries/<hash>.json
  | "transcript"       // <repoFolder>/.jolli/transcripts/<hash>.json
  | "plan"             // <repoFolder>/.jolli/plans/<slug>.md   (markdown, not JSON)
  | "note"             // <repoFolder>/.jolli/notes/<id>.md     (markdown, not JSON)
  | "plan-progress"    // <repoFolder>/.jolli/plan-progress/<id>.json
  | "tree-hash-alias"  // exact location TBD by Phase 0.1
  | "shadow-status"    // <repoFolder>/.jolli/shadow-status.json — see §"shadow-status semantics"
  | "visible-summary"  // <repoFolder>/<branch>/<slug>-<hex{8}>.md
  | "visible-plan"     // <repoFolder>/<branch>/plan--<slug>.md
  | "visible-note";    // <repoFolder>/<branch>/note--<id>.md

/**
 * Returns the kind of vault path `relPath` represents, or null if `relPath`
 * is not a FolderStorage-owned location. Pure function — no I/O, no state.
 * The authoritative source for SyncEngine's staging allowlist.
 *
 * Input contract: POSIX-style forward-slash-separated relative path from
 * the vault root. Caller normalises (forward slashes only, no leading
 * "./", no ".." segments).
 *
 * Implementation imports the repo-folder and branch-folder validity
 * predicates from KBPathResolver / MetadataManager rather than rederiving
 * them (those modules are the source of truth for the slug grammars).
 */
export function classifyVaultPath(relPath: string): OwnedPathKind | null;
```

`StorageProvider` is **not** modified. The classifier lives in the sync layer alongside `stageVault`.

The kind enum exists because `SyncEngine` needs to know *what* a path is, not just *whether* it's owned — specifically for `syncTranscripts: false` it must drop `"transcript"` entries while keeping the rest. The kind is also useful for telemetry (log per-round counts by kind).

**The complete kind list above is provisional**; Phase 0.1 produces the authoritative version.

### `repos.json` — the only root-level aggregate

`<vaultRoot>/.jolli/repos.json` is the **single** root-level file the classifier recognises (besides `.gitignore`). It indexes every source repo that uses this vault and is the canonical "which projects live here" registry. Schema responsibilities the classifier needs to know about (full schema produced by Phase 0.1):

- Per-repo entry keyed by the `<repoFolder>` slug.
- Each entry carries: original remote URL, original repo name, **source-cwd absolute path** (the working-tree root of the project that owns this repo's content), last-seen timestamp.
- The source-cwd field is what `acquireVaultWriteLock`'s chain-spawn fallback (Option (b) in §"Cross-process exclusion") would consume if we ever needed to fall back from wait-mode workers. Recording it from the start costs nothing and keeps that path open.
- Concurrent updates from multiple QueueWorker processes (each writing its own entry) merge cleanly because each entry is keyed by `<repoFolder>` slug — git's default 3-way merge handles non-conflicting field edits, same model AllowList comments cite for `config.json`'s `sortOrder` field.

Other aggregates from `ALLOWED_AGGREGATE_FILES` (`manifest.json` / `index.json` / `branches.json` / `catalog.json` / `config.json`) do **not** live at the vault root — only `repos.json` does. The per-repo copies under `<repoFolder>/.jolli/` are the source of truth for everything else. Phase 0.1 confirms this by walking the actual on-disk layout of a steady-state vault.

### Classifier strictness policy

Patterns match the **exact lexical shape** FolderStorage emits, not a loose extension match:

- `<repoFolder>/<branch>/<slug>-<hex{8}>\.md`  (8 hex chars required), not `<branch>/*\.md`.
- `<repoFolder>/\.jolli/summaries/<hex{7,64}>\.json`, not `summaries/*\.json`.
- `<repoFolder>` and `<branch>` segments are validated by **importing the existing predicates**, not by re-deriving a grammar. `KBPathResolver.extractRepoName` does NOT lowercase ([KBPathResolver.ts:203](cli/src/core/KBPathResolver.ts#L203)) and the branch encoder in `MetadataManager` similarly preserves case ([MetadataManager.ts:335](cli/src/core/MetadataManager.ts#L335)). Re-implementing "lowercase, dash-separated" in the classifier would diverge silently from production reality and reject legitimate paths. Spec: export `isValidRepoFolderName(s): boolean` / `isValidBranchFolderName(s): boolean` from those modules and have the classifier call them. Phase 0.1 confirms the predicates exist (and adds them if not) before classifyPath gets written.

Rationale:

- **Smaller attack surface**: a hostile actor with fs access can only write something that gets staged if it matches the exact emitted-by-FolderStorage shape. Loose patterns (`*.md`) make every dropped file potentially in-scope.
- **Drift detection that works**: when FolderStorage changes its naming scheme, a tight classifier fires the `unowned` canary the moment the new shape lands in `git status`. Loose patterns silently absorb the change and the test suite is the only line of defence.
- **Round-trip test catches false negatives**: Phase 2's integration test (write every kind via every FolderStorage code path → assert each path classifies non-null) protects against the "tight pattern misses a legitimate write" failure mode.

If a future FolderStorage change needs a new pattern shape (e.g. a content-addressed plan format), the change lands as: classifier pattern update + round-trip test fixture update + canary watch on next dogfood round. Three lines of diff per change, no surprises.

### Staging step in SyncEngine

There are **four** broad-staging call sites in [SyncEngine.ts](cli/src/sync/SyncEngine.ts), not one — Phase 0.6 enumerates them and Phase 2 switches all four (or explicitly retains denylist protection for those still using `stageAll`):

- **Line 792** — steady-state staging in `doRound` (the one v1 of this plan focused on).
- **Line 563** — auto-reconcile path (recovery after a divergent fetch).
- **Line 962** — migration-time staging (one-time conversions to the v3 layout).
- **Line 1311** — branch-switch preservation (capturing in-progress work before checking out a new branch).

Each replacement looks like:

```ts
await stageVault(state.client, state.vaultRoot, {
  syncTranscripts: ctx.syncTranscripts,
});
```

**No `StorageProvider` is threaded into `RoundState`.** Earlier drafts of this plan proposed adding `state.storage: StorageProvider` and reusing the already-constructed instance — but `FolderStorage`'s constructor isn't side-effect-free. Constructing it (or anything that calls `resolveKBPath`) creates `<localFolder>/<repoFolder>/.jolli/` and writes a stub `config.json` ([StorageFactory.ts:64](cli/src/core/StorageFactory.ts#L64)); [SyncBootstrap.ts:175](cli/src/sync/SyncBootstrap.ts#L175) deliberately defers that resolution until **after** clone/init so a fresh vault doesn't get a phantom `<repo>-N` allocated against the wrong identity. Threading storage into `RoundState` would force engine construction to claim the KB path before `fetchOrClone`.

The classifier doesn't need an instance. Make it a **pure module-level function**:

```ts
// cli/src/sync/VaultPathClassifier.ts
export type OwnedPathKind = /* …same enum as before… */;
export function classifyVaultPath(relPath: string): OwnedPathKind | null;
```

Inputs are the POSIX-normalised relative path from the vault root and (implicitly via the imported predicates) the repo-folder + branch-folder grammars. No state, no construction, no side effects. `StorageProvider` keeps a `classifyPath` method only if other callers want to ask the active provider — but Phase 0.8's instance map will likely reveal that nobody does. `stageVault` calls the module function directly:

```ts
await stageVault(state.client, state.vaultRoot, { syncTranscripts });
```

`vaultRoot` is the working-tree root, which `RoundState` already has access to via `client.cwd` (no threading work needed). Phase 0.7 audit then narrows to: "is `vaultRoot` already on `RoundState` or trivially derivable? If yes, no threading needed at all."

`stageVault` does:

```ts
async function stageVault(
  client: GitClient,
  vaultRoot: string,
  opts: { readonly syncTranscripts: boolean },
): Promise<StageReport> {
  const entries = await client.statusPorcelainZ({ untracked: "all" });
  // entries: { path: string; oldPath?: string; status: "A"|"M"|"D"|"R"|"?" }[]
  // Renames (`R`) carry both path (the destination) and oldPath (the source).
  // The loop below decomposes them into delete(oldPath) + add(path) — the
  // parser keeps them as one record but stageVault treats them as two
  // operations, classified independently.

  const toAdd: string[] = [];
  const toRm: string[] = [];
  const byKind = new Map<OwnedPathKind | "skipped" | "unowned" | "symlink-blocked", number>();
  const unowned: string[] = [];    // matches no kind — canary warns
  const symlinked: string[] = [];  // matches a kind but is a symlink — canary warns + harder warn

  // Pre-pass: decompose renames into discrete operations the main loop
  // classifies independently. After this step, every operation is a single
  // (status, path) pair — no record carries oldPath.
  type Op = { kind: "add" | "del"; path: string };
  const ops: Op[] = [];
  for (const e of entries) {
    if (e.status === "R") {
      if (e.oldPath !== undefined) ops.push({ kind: "del", path: e.oldPath });
      ops.push({ kind: "add", path: e.path });
    } else if (e.status === "D") {
      ops.push({ kind: "del", path: e.path });
    } else {
      ops.push({ kind: "add", path: e.path });
    }
  }

  for (const op of ops) {
    const kind = classifyVaultPath(op.path);
    if (kind === null) {
      unowned.push(op.path);
      bump(byKind, "unowned");
      continue;
    }
    if (kind === "transcript" && !opts.syncTranscripts) {
      bump(byKind, "skipped");
      continue;
    }
    if (op.kind === "del") {
      toRm.push(op.path);
      bump(byKind, kind);
      continue;
    }
    // Symlink-shaped owned paths: a hostile / accidental writer can place a
    // symlink at a classifier-matching location (e.g. <repo>/.jolli/index.json
    // → ~/.aws/credentials). Phase 4 protects FolderStorage's OWN writes against
    // this; allowlist staging itself must also refuse to stage such a path,
    // otherwise the symlink's target-path string gets committed and a peer
    // device materialises the link on its disk.
    //
    // Check the leaf (lstat at the absolute path) AND the directory chain
    // (reuse assertNoSymlinksInPath from Phase 4). Either symlink → skip,
    // log warn, surface in the canary.
    if (await isSymlinkOrSymlinkParent(vaultRoot, op.path)) {
      symlinked.push(op.path);
      bump(byKind, "symlink-blocked");
      continue;
    }
    toAdd.push(op.path);
    bump(byKind, kind);
  }

  if (toAdd.length > 0) await client.stageAddPaths(toAdd);
  if (toRm.length > 0)  await client.stageRemovePaths(toRm);

  return { added: toAdd.length, removed: toRm.length, unowned, byKind };
}
```

`GitClient.stageAddPaths` / `stageRemovePaths`:

```ts
async stageAddPaths(paths: ReadonlyArray<string>): Promise<void> {
  for (const batch of chunk(paths, ARG_BUDGET_CHARS)) {
    // `-f` is REQUIRED. The minimal post-refactor `.gitignore` is `*` + `!.gitignore`,
    // so every owned path under it is ignored by default. The classifier — not gitignore —
    // is the staging allowlist authority; `-f` lets the explicit per-path add override the
    // catch-all deny. Without `-f`, `git add -- <ignored-path>` exits non-zero with
    // "The following paths are ignored by one of your .gitignore files." and the round fails.
    await this.run(["add", "-f", "--", ...batch]);
  }
}
async stageRemovePaths(paths: ReadonlyArray<string>): Promise<void> {
  for (const batch of chunk(paths, ARG_BUDGET_CHARS)) {
    await this.run(["rm", "--ignore-unmatch", "--quiet", "--", ...batch]);
  }
}
```

`ARG_BUDGET_CHARS = 16_384`. Platform floors are Windows ~32 KB / Linux ~131 KB / macOS ~256 KB; 16 KB stays under the lowest with margin.

`git rm --ignore-unmatch` is required because a path can show up as deleted in `git status` *and* the file might already be gone from the index (e.g. concurrent operations on the same vault between status and rm). `add` has no equivalent — if FolderStorage said it wrote a path but `git status` showed it, the file is on disk; ENOENT-on-add is a real bug and should fail loudly.

### `git status --porcelain -z` parsing

**A correct NUL-aware parser already exists** at [GitClient.ts:633-660](cli/src/sync/GitClient.ts#L633-L660) (`listDirtyPaths`). Extend it (or factor out the parser) rather than writing a second one — the existing version already handles the rename-source quirk:

- `-z` emits NUL-terminated records.
- Standard entries: `XY pathspec` — two status chars, space, path bytes — terminated by NUL.
- Rename/copy entries (`R` or `C` in either X or Y) span **two** NUL-separated records: the first record has the `XY ` prefix and carries the **destination** path; the **next** record has NO status prefix and carries the **source** path as raw bytes.

The existing implementation tracks rename state explicitly across records rather than using the "third char is space ⇒ standard prefix" heuristic, which misparses source paths whose third byte happens to be `0x20`.

What's new for `stageVault`'s needs:

- Surface the status code (`XY`) alongside the path, not just the path list. `listDirtyPaths` flattens to paths; `stageVault` needs to distinguish `D` (delete → `git rm`) from everything else (→ `git add`).
- Surface the rename source path so renames decompose into `delete(old) + add(new)` cleanly.

Concretely: refactor `listDirtyPaths` to call a shared `parsePorcelainZ(stdout): StatusEntry[]` helper that returns `{ status: string; path: string; oldPath?: string }[]`; `listDirtyPaths` keeps its current return type by mapping over the result. Tests for the parser live in a new `GitClient.parsePorcelainZ.test.ts`.

### Observability canary

`stageVault` returns `{ added, removed, unowned, symlinked, byKind }`. SyncEngine logs:

- `info`  per-round: counts of `added` / `removed` / `skipped` / `unowned` / `symlinked` + per-kind breakdown.
- `warn`  per-round if `unowned.length > 0`: lists the first N (5?) untracked / modified paths that didn't match any owned pattern. Canary for:
  - **Drift**: FolderStorage added a new write site that the classifier doesn't recognise yet.
  - **Foreign writer**: something other than FolderStorage put a file in the vault.
- `warn` (louder, with the operator-action prompt) per-round if `symlinked.length > 0`: a classifier-owned path on disk is a symlink. Indicates either a hostile placement (most likely an attacker probing) or a misbehaving local tool that replaced a real file with a link. The path is **not staged**; operator should unlink and let the next FolderStorage write recreate it. Log includes the symlink target so the operator can audit what it pointed at.

Dogfood watchers grep for `unowned` AND `symlinked` warnings. All are fix-required signals; allowlist staging silently dropping data is the failure mode we cannot accept.

### `syncTranscripts` semantics

The setting gates **staging**, not writing. FolderStorage / SummaryStore still write transcripts to disk regardless. `stageVault` filters them out when `syncTranscripts === false`. This preserves today's semantics (the old `.gitignore` had a conditional transcripts trailer that did the same thing at the git layer) and keeps local consumers — QueueWorker re-reads, the optional `jolli summarize --reuse-transcript` path — working.

### `.gitignore` handling

Post-refactor `.gitignore` content (written by `MemoryBankBootstrap`):

```
# Vault is engine-managed. Allowed paths are stage-classified by FolderStorage.
# Anything else — IDE swap files, OS metadata, manually-dropped files —
# is intentionally not synced.
*
!.gitignore
```

The §1-§7 whitelist sections become dead code.

**Tracking status: keep it committed (kind = `root-gitignore`).** The v1 plan proposed "never committed, regenerated locally per clone." That breaks migration: existing vaults already have `.gitignore` tracked on the orphan branch. If the new classifier returns `null` for it, two things go wrong:

- Locally rewritten file stays permanently dirty (modification to a tracked file that the new staging step refuses to stage) — `git status` is always non-empty and the canary fires every round.
- On the remote, the old `.gitignore` content lingers forever (we never `git rm` it). Peer devices keep pulling the stale denylist version.

Either we need a one-time `git rm --cached .gitignore` migration commit, or we keep the file tracked under the new classifier. **Keep tracked is simpler**: classifier returns `root-gitignore` for `.gitignore` at vault root; staging treats it like any other owned path. The content change (7 sections → minimal 2 lines) flows through as a normal commit on first sync after upgrade. No migration step needed.

Trade-off: the bootstrap-chicken-and-egg concern (an older peer pulls the new minimal version and writes its 7-section version back) is a real-but-bounded data race. Mitigated by: `MemoryBankBootstrap.ensureBootstrap` is conditional, not unconditional. Spec — bootstrap reads the existing `.gitignore` content if present and SHA256s it, then:

- **Content matches the new minimal template**: leave alone (already migrated).
- **Content matches a known-old-version checksum** (from Phase 0.5's catalogue): rewrite to the new minimal template. This is the migration path — old versions get replaced; the resulting modification flows through the next sync's `stageVault` as a normal commit on the `root-gitignore` kind.
- **Content matches nothing in the catalogue** (user manually edited or unknown shape): leave alone and emit a one-time diagnostic at warn level. Don't clobber user customisation; surface it for follow-up. The minimal template ships in a separate file path or as the bootstrap function's hardcoded constant so the user's customisation isn't overwritten on every boot.
- **File missing**: write the new minimal template (fresh-init path).

### Symlink-safe write path (Phase 4)

Allowlist staging doesn't protect against FolderStorage *itself* following a symlink at write time. With `SymlinkSweep` retired in Phase 3, this layer needs a real replacement — and the replacement is **broader than a leaf-level `O_NOFOLLOW`**.

**The actual threat surface has two parts**, both must be covered:

#### Part 1 — Intermediate-segment symlinks (the bigger threat)

`atomicWrite` works by `mkdirSync(dirname, recursive)` then `writeFileSync(target.tmp, data)` then `renameSync(target.tmp, target)` ([FolderStorage.ts:959-963](cli/src/core/FolderStorage.ts#L959-L963)). The leaf `target` is the **rename destination**, not a write target — `rename` does NOT follow symlinks at the destination (rename replaces a symlink in place rather than writing through it).

So a leaf-level `O_NOFOLLOW` on the `target.tmp` write doesn't address the realistic exploit. The exploit is **a symlink somewhere in the directory chain**:

- `<vaultRoot>/<repoFolder>/.jolli/` is a symlink to `/etc/`.
- `mkdirSync('<vaultRoot>/<repoFolder>/.jolli/summaries', recursive)` follows the symlink and creates `/etc/summaries/`.
- `writeFileSync('<vaultRoot>/<repoFolder>/.jolli/summaries/abc.json.tmp', data)` writes to `/etc/summaries/abc.json.tmp`.
- Rename produces `/etc/summaries/abc.json`. Arbitrary path traversal achieved.

`SymlinkSweep` caught these today by walking the tree and quarantining any symlink. Without it, we need a per-write verification step:

```ts
// Before mkdirSync/writeFileSync, verify every path segment from vaultRoot
// to dirname(target) is a real directory (not a symlink).
async function assertNoSymlinksInPath(vaultRoot: string, absPath: string): Promise<void> {
  const rel = path.relative(vaultRoot, absPath);
  if (rel.startsWith("..")) throw new Error("Path escapes vault root");
  const segments = rel.split(path.sep);
  let cur = vaultRoot;
  for (const seg of segments.slice(0, -1)) { // exclude the final basename
    cur = path.join(cur, seg);
    try {
      const s = await fs.promises.lstat(cur);
      if (s.isSymbolicLink()) throw new Error(`Symlink in vault path: ${cur}`);
    } catch (e) {
      if ((e as NodeJS.ErrnoException).code === "ENOENT") continue; // will be created
      throw e;
    }
  }
}
```

Called from `atomicWrite`, `markDirty`, and both `MemoryBankBootstrap.writeFile` sites before any directory or file is created. ELOOP-equivalent surfaces as the thrown error; caller catches, logs warn with the offending path, skips the write.

#### Part 2 — Leaf-level `O_NOFOLLOW` (defence-in-depth)

For completeness, also harden the `target.tmp` write itself against the (less likely) case where `target.tmp` happens to already exist as a symlink. `O_NOFOLLOW` on the `openSync` of `target.tmp`:

```ts
const fd = fs.openSync(
  tmpPath,
  fs.constants.O_WRONLY | fs.constants.O_CREAT | fs.constants.O_TRUNC | fs.constants.O_NOFOLLOW,
  0o644,
);
try { fs.writeSync(fd, data); } finally { fs.closeSync(fd); }
```

ELOOP → caller catches, logs, skips. The file does not get staged on the next round either.

Windows has no real `O_NOFOLLOW` (`fs.constants.O_NOFOLLOW === 0` → no-op). Acceptable: Windows lacks the same symlink-traversal exploit surface, and the path-segment check above covers it anyway via `lstat`-per-segment.

#### Sites to update

All FolderStorage writes funnel through:

- `atomicWrite()` at [FolderStorage.ts:959](cli/src/core/FolderStorage.ts#L959) — 4 callers (lines 366, 637, 793, 870) + `writeHiddenFile` (line 932).
- `markDirty()` direct `writeFileSync` at [FolderStorage.ts:104](cli/src/core/FolderStorage.ts#L104).
- `MemoryBankBootstrap.writeFile` at [MemoryBankBootstrap.ts:243](cli/src/sync/MemoryBankBootstrap.ts#L243) (`.gitignore`) and `:480` (sentinel).

Each site adds the `assertNoSymlinksInPath` call before its existing logic and switches the inner `writeFileSync` to the `openSync(O_NOFOLLOW)` form.

## Data-loss risks

Each risk maps to the design choice that neutralises it. Phase 0 audits exist specifically to confirm these mappings hold.

| # | Risk | Why allowlist-from-status neutralises it |
|---|---|---|
| R1 | QueueWorker writes summaries between sync rounds; SyncEngine (different process) doesn't know | `git status` sees QueueWorker's writes as untracked/modified. `classifyPath("summary path")` returns `"summary"`. Staged on the next round regardless of process boundaries. |
| R2 | Upgrade from old to new code with pre-existing unstaged changes in the working tree (already-written-but-not-yet-pushed) | First post-upgrade `git status` lists them. They flow through `classifyPath` and get staged. No special migration logic needed. |
| R3 | FolderStorage adds a new write kind, classifier missing the pattern | Canary fires (`unowned` warning per round). Caught in dogfood before users notice. **The Phase 0.1 owned-path catalog + a round-trip integration test that writes every kind is the structural defence.** |
| R4 | Read-only FolderStorage instance (e.g. `KbFoldersService` for sidebar) accidentally writes | Classifier is a pure function; it doesn't matter which instance wrote the file. The path either matches an owned pattern (and gets staged) or doesn't (and shows as unowned in the canary). |
| R5 | Conflict-recovery / rebase code drops a file directly under `<memoryBankRoot>` bypassing FolderStorage | If the path matches an owned pattern, it gets staged; if not, the canary fires. **Phase 0.1 audit produces an explicit list of such writes so we can decide per-site: route through FolderStorage, or accept that the path is owned and document it.** |
| R6 | Process crashes mid-round | `git status` is stateless. Next round re-derives the staging set from disk. No in-memory state to lose. |
| R7 | Multiple FolderStorage instances per process (sidebar read instance + sync write instance) | Classifier is `static` in spirit — same input → same output. Instance identity is irrelevant. |
| R8 | QueueWorker mid-write when `git status` snapshots → partial multi-file write staged (summary committed but index.json reference missing, or vice versa) | Sync acquires `vault-write.lock` (blocking, 60 s timeout) before `git pull` and holds it through `git push`. Every QueueWorker for every repo in the vault also acquires this lock (fail-fast) before constructing storage. See §"Cross-process exclusion". |
| R9 | `git pull` during sync merges incoming commits into the vault working tree while a worker is also writing → working-tree corruption | Same `vault-write.lock` acquisition. Pull, merge, conflict resolution, and stage all happen under the lock. |

The single failure mode not on this table: **`classifyPath` lies** (returns a kind for a non-owned path, or vice versa, due to a coding bug). Mitigated by:

1. Unit tests per kind asserting both directions (matching + non-matching).
2. The round-trip integration test in §"Test strategy".
3. The `unowned` canary in production.

## Phase 0 — Audits (prerequisites)

These produce the inputs Phase 1 needs to write `classifyPath` correctly the first time.

### 0.1 Owned-path catalogue

Enumerate every relative path FolderStorage writes (directly or via SummaryStore writing into it). For each, record the relative path pattern (with the variable segment marked) and the proposed `OwnedPathKind`. Sources:

- [FolderStorage.ts](cli/src/core/FolderStorage.ts) — `atomicWrite` callers, `markDirty`, `writeHiddenFile`, delete methods.
- [SummaryStore.ts](cli/src/core/SummaryStore.ts) — all `store.writeFiles(...)` call sites, since they're the entry points QueueWorker hits.
- Anything that resolves a path via `kbRoot` / `getKbPath()` / similar.

Output: a table of `{ kind, pattern, source-of-truth function, sample path }`. This becomes the authoritative reference for `classifyVaultPath` + the round-trip test fixtures.

**`repos.json` schema sub-deliverable** (part of 0.1, called out explicitly because chain-spawn fallback depends on it):

- Read today's `repos.json` from a steady-state vault (or trace the writes in `SummaryStore`).
- Confirm it carries: `{<repoFolder slug>: { remoteUrl, repoName, sourceCwd, lastSeen, …}}` — or document what's missing.
- If `sourceCwd` is not present today, add the field schema to this plan: each QueueWorker writes it on first round per repo, FolderStorage merges-on-conflict using the per-slug-key safety property. No migration needed for old vaults — entries that lack `sourceCwd` are simply skipped by the chain-spawn registry path (wait-mode workers are unaffected).
- **Confirm `repos.json` is the ONLY file under `<vaultRoot>/.jolli/` directly.** If the audit finds any other file at that level (manifest, index, etc.), the classifier must be updated to recognise it — but the expected layout per the user's clarification is `repos.json`-only at root level, with everything else under `<repoFolder>/.jolli/`.

### 0.2 Direct vault-write audit

Enumerate every `fs.writeFile` / `writeFileSync` / `createWriteStream` / `rename` / `fs.cp` call that targets a path under `<memoryBankRoot>` and is **not** funnelled through FolderStorage. Sources:

- [cli/src/sync/](cli/src/sync/) — `ConflictRecovery`, `SyncEngine` itself, `MemoryBankBootstrap`, etc.
- [vscode/src/sync/](vscode/src/sync/) — `VsCodeConflictUi`.
- Anything else that imports `getKbRoot` / `kbRoot` and writes.

Output: a table of `{ file, line, path written, target handling }` where target-handling is one of:

- **route**: refactor to call a FolderStorage method (preferred when the write is conceptually owned by FolderStorage anyway).
- **classify**: leave the write alone but ensure `classifyPath` returns an `OwnedPathKind` for the path. The write site documents itself in the classifier.
- **drop**: the write shouldn't sync at all (e.g. lock files, recovery markers). Verify `classifyPath` returns `null` for it and add to the test suite as a negative case.

### 0.3 `shadow-status.json` commit semantics

Verify whether `.jolli/shadow-status.json` is committed to the orphan branch today (look at recent orphan-branch commits or grep for the path in `.gitignore` rules). Decide explicitly:

- **Commit it**: include in classifier as `"shadow-status"`. Risk: extra commit churn per round (every round touches it). Useful when a peer device needs to see "this device has unpushed writes pending".
- **Don't commit it**: classifier returns `null`. `.gitignore` minimal version (`*` + `!.gitignore`) covers it locally. `markDirty` writes the file but it never enters a commit.

Recommended: don't commit. It's per-device state. Phase 0.3 just confirms there's no existing peer-device feature depending on it.

### 0.4 `LocalGitExclude` caller graph

`LocalGitExclude` today is called for the quarantine path. Grep for every caller and decide module-level fate:

- All callers are quarantine-related → delete the module in Phase 3.
- Other callers exist → keep the module, delete only the quarantine call site.

Output: one-line confirmation + the disposition decision.

### 0.5 `.gitignore` checksum list

Collect the SHA256 of every historical `.gitignore` shape that `MemoryBankBootstrap` may have written (current 7-section version, any prior versions in git history of the file). Feed this list into the new bootstrap rule: "rewrite `.gitignore` only if its current content matches one of these checksums OR doesn't exist." This prevents the rewrite-loop where two devices on different versions overwrite each other on every sync.

Output: a list of `{ version-tag, sha256 }` pairs, plus the canonical post-refactor content + its sha256.

### 0.6 Multi-staging-site enumeration

Confirm and document the four broad-staging sites in `SyncEngine.ts` (lines 563, 792, 962, 1311). For each:

- What state is the working tree in when this site runs?
- Is `stageVault` semantically appropriate, or does this site genuinely need `stageAll` (e.g. one-time migrations where unowned files SHOULD migrate)?
- If `stageVault`, what `syncTranscripts` value applies?
- If `stageAll` retained, does Phase 3's denylist removal break it?

Output: a table `{ line, function, working-tree state, switch-to-stageVault?, notes }`. The decision per-site gates Phase 2's scope.

### 0.7 `RoundState` vault-root accessibility

The classifier is pure (`classifyVaultPath(relPath)` — module-level function, no instance state) so `RoundState` does NOT need a `StorageProvider`. What it DOES need is the vault working-tree root for `stageVault` to call `git status` against and to anchor the symlink-leaf check. Audit:

- Does `RoundState` already expose `vaultRoot` (or `cwd` / `client.cwd` that's the same path)?
- If yes, no threading is needed — `stageVault(client, vaultRoot, ...)` just reads the value.
- If no, add it as a small field; setting happens at the same builder step that sets `client`.

This is meaningfully simpler than the v3-draft threading proposal and avoids the early-side-effect trap from constructing `FolderStorage` before `fetchOrClone`.

Output: one-line confirmation that vaultRoot is accessible + the minimal patch (if any).

### 0.8 Multi-instance FolderStorage map

Already partially enumerated: `KbFoldersService` (sidebar, likely read-only), `SyncCommand` (CLI, write), `QueueWorker` (post-commit, write), tests. For each `new FolderStorage(...)` call site:

- Is the instance used to read, write, or both?
- If write, does it go through a path that should be staged?

Output: a table. Confirms R7 doesn't actually surface (since classifier is path-based, not instance-based).

**Phase 0 estimate**: half-day to a full day. Outputs are short tables / lists, but the FolderStorage / SummaryStore code paths are dense and the catalogue must be exhaustive — better to overspend here than discover a missing kind mid-dogfood.

## Phase 1 — Allowlist staging + symlink-safe writes + denylist retirement (single delivery)

Phases 1-4 collapse into one branch / one PR. **No intermediate dormant version, no inter-phase dogfood gate.** Reasoning: the four phases only existed in earlier drafts to give a rollback granularity that's unnecessary once the work is small and the code paths are tested together. Shipping incrementally means maintaining `stageAll` AND `stageVault` plus the SymlinkSweep-AND-`O_NOFOLLOW` overlap window, all of which is throw-away. Land it once, tested end-to-end, behind a single revert.

The **Standalone Hotfix** (vault-write.lock) is still independent and lands first — it fixes R8/R9 in current production, orthogonal to the allowlist refactor.

### Build order within the single delivery

Build in dependency order so unit tests run green at every commit boundary on the feature branch (helps reviewers + bisects):

1. **`classifyVaultPath`** — module-level pure function in `cli/src/sync/VaultPathClassifier.ts` with the `OwnedPathKind` enum. Patterns built against the Phase 0.1 catalogue. Imports `isValidRepoFolderName` / `isValidBranchFolderName` from `KBPathResolver` / `MetadataManager` (export those predicates if not already exported).
2. **`parsePorcelainZ`** — extract the existing NUL-aware parser from `listDirtyPaths` into a shared helper returning `{ status, path, oldPath? }[]`. `listDirtyPaths` keeps its current return type by mapping over the result.
3. **`assertNoSymlinksInPath`** — helper in `cli/src/sync/VaultSymlinkGuard.ts`. Pure, throws on any symlink in the directory chain or path-escape. Built first because `stageVault`'s symlink check reuses it.
4. **`GitClient.stageAddPaths` / `stageRemovePaths`** — next to `stageAll`. `stageAddPaths` uses `git add -f` (required because the new minimal `.gitignore` ignores every owned path; classifier is the staging authority). Chunked to 16 KB.
5. **`stageVault(client, vaultRoot, opts)`** in `cli/src/sync/StageVault.ts`. Loop: porcelain → decompose renames → classify → symlink-check → `toAdd` / `toRm` / `unowned` / `symlinked`. Returns the `StageReport`.
6. **Symlink-safe write path** — wire `assertNoSymlinksInPath` into `atomicWrite`, `markDirty`, and both `MemoryBankBootstrap.writeFile` sites. Switch the inner `writeFileSync` / `writeFile` calls to `openSync(O_NOFOLLOW) + writeSync + closeSync` form (defence-in-depth on the leaf).
7. **Replace 4 staging call sites** in `SyncEngine.ts` (lines 563, 792, 962, 1311 per Phase 0.6): `stageAll()` → `stageVault(client, vaultRoot, { syncTranscripts })`. Each replacement's pre/post conditions verified per Phase 0.6's per-site decision (some may keep `stageAll` if Phase 0.6 says so, e.g. migration paths that intentionally stage non-owned content).
8. **Wire canary + telemetry** — warn-log when `stageVault` returns non-empty `unowned` or `symlinked`; info-log `added` / `removed` / `skipped` counts + per-kind breakdown.
9. **Shrink `MemoryBankBootstrap`'s `.gitignore` writer** to the minimal two-line version. The file stays tracked (`classifyVaultPath('.gitignore') === "root-gitignore"`). Bootstrap rewrites only on known-old-version checksum match (Phase 0.5 catalogue); unknown user-customised content is left alone with a one-time warn.
10. **Delete `SymlinkSweep`** and its tests. Safe because step 6 (symlink-safe write path) is now in the same delivery, no overlap window.
11. **Delete the `LocalGitExclude` quarantine call site** (and the module itself if Phase 0.4 confirms no other callers).
12. **Scope down AllowList §1** (do not delete): keep the global `~/.jolli/jollimemory/config.json` guard (defence against misconfigured callers pointing the vault at the global config dir); remove only the parts that overlapped with the old `.gitignore`-driven denylist for vault-relative `config.json` (now handled structurally by the classifier).
13. **Update docs** (CLAUDE.md, README) that still describe the denylist-era flow.

### Tests landing in the same PR

- `VaultPathClassifier.test.ts` — positive case per kind (using paths produced by the existing `extractRepoName` + branch-encoder predicates, NOT hand-crafted ones) + negative cases for global config.json, dot-files, random user files, edge cases (paths with `..`, absolute paths, leading `./`, mixed separators).
- `GitClient.parsePorcelainZ.test.ts` — parser cases: single untracked, multiple modifications, deletions, renames (R: dest record then bare source record), already-staged (A), space-as-status, paths with `0x20` at offset 2, NUL-terminator handling, empty stdout.
- `GitClient.stageAddPaths.test.ts` / `stageRemovePaths.test.ts` — `-f` flag present, chunking, empty input, ENOENT-on-add propagates, ENOENT-on-rm tolerated, ignored-path-with-`-f` succeeds (positive integration case).
- `stageVault.test.ts` — mocked porcelain + classifier → asserts add/rm/unowned/symlinked split; symlink-at-leaf → goes to `symlinked` not `toAdd`; transcripts-off → `transcript` kind skipped; rename `R` → decomposes into `del(old) + add(new)`.
- `assertNoSymlinksInPath.test.ts` — symlink at every depth (root segment, middle, parent of target, target itself), ENOENT segments allowed, absolute-path escape detection.
- `FolderStorage.atomicWrite.symlinkParent.test.ts` — pre-place a symlink at an intermediate segment, assert `atomicWrite` throws cleanly and the symlink target is untouched.
- `FolderStorage.atomicWrite.symlinkLeaf.test.ts` — pre-place a symlink at `target.tmp`, assert `O_NOFOLLOW` produces ELOOP.
- **`SyncEngine.crossProcessStaging.test.ts`** — the critical R1 integration test. Writes happen via QueueWorker's exact code path (`SummaryStore.persistNewSummary(...)` in-process, reproducing the write surface without actually forking); SyncEngine.runRound called separately; commit tree must contain the writes. Single test, single PR — no separate dogfood window.
- `MemoryBankBootstrap.test.ts` — updated: `.gitignore` content shrinks to the 2-line version; bootstrap rewrites only on known-old-checksum match; the file IS committed (asserts `root-gitignore` flows through staging).
- `SyncEngine.test.ts` — `stageAll` mocks replaced with `stageVault` mocks at all four sites.
- `SymlinkSweep.test.ts` — deleted.
- `LocalGitExclude` quarantine-related tests — deleted.
- AllowList tests — keep the global config deny case; remove the per-vault config deny case.

### Rollback

One revert of the feature-branch merge. Restores `stageAll`, restores `SymlinkSweep`, restores the 7-section `.gitignore`, restores `LocalGitExclude` quarantine, restores AllowList §1's vault-relative deny — all in one commit. The Standalone Hotfix's `vault-write.lock` stays unaffected (separate PR, separate concern).

### Validation before merge

- `npm run all` passes (clean → build → lint → test). The cross-process round-trip integration test (`SyncEngine.crossProcessStaging.test.ts`) plus the symlink tests above are the load-bearing checks.
- Manual smoke: run the CLI's `jolli sync` against a local test vault with several pre-seeded summaries + at least one symlink + at least one OS-junk file (e.g. `.DS_Store`). Verify the resulting commit's tree contains exactly the owned files and nothing else; verify the canary surfaces the unowned `.DS_Store` and the symlink in the warn log.

The user's choice not to gate on inter-phase dogfood is fine because (a) the cross-process test exercises the R1 critical path in CI, (b) the canary surfaces drift instantly on the first post-merge sync round, and (c) one-PR revert is faster than multi-phase rollback unwinding.

## Test strategy

New unit tests:

- `FolderStorage.classifyPath.test.ts` — per-kind positive + thorough negative cases (config.json, .gitignore, dotfiles, deeply nested non-owned paths, paths with weird characters).
- `GitClient.statusPorcelainZ.test.ts` — parser cases including renames, already-staged adds, NUL handling.
- `GitClient.stageAddPaths.test.ts` / `stageRemovePaths.test.ts` — chunking, ENOENT propagation.
- `stageVault.test.ts` — classifier mocking + add/rm split.
- `FolderStorage.atomicWrite.symlink.test.ts` (Phase 4) — pre-placed symlink → ELOOP.

New integration test:

- **`SyncEngine.crossProcessStaging.test.ts`** — the critical R1 test. Writes happen via QueueWorker's exact code path; SyncEngine runs separately; commit tree must contain the writes. Without this test there is no guarantee against R1.

Updated tests:

- `MemoryBankBootstrap.test.ts` — `.gitignore` content asserts shrink to the 2-line minimal version; assert the file IS committed (`classifyVaultPath('.gitignore') === "root-gitignore"` → stages normally on first sync after upgrade); bootstrap rewrites only on known-old-checksum match (not unconditionally).
- `SymlinkSweep.test.ts` — deleted (Phase 3).
- `SyncEngine.test.ts` — replace `stageAll` mocks with `stageVault` mocks.

Removed tests:

- `LocalGitExclude` quarantine tests.
- AllowList §1 tests for the **vault-relative** `config.json` deny (now handled structurally by classifier). The **global** `~/.jolli/jollimemory/config.json` deny test stays.

## Migration concerns

- **Existing vault content stays on the orphan branch.** New staging logic only affects future rounds.
- **First round after upgrade**: any pre-existing unstaged-but-owned changes are picked up by `git status` and staged through `classifyPath`. No special upgrade logic needed (R2 confirms).
- **First round on a fresh clone**: vault is empty, `git status` is empty, no commit. Subsequent FolderStorage writes flow through normally.
- **Conflict resolution path**: resolved by the Phase 0.2 audit. By the time Phase 2 ships, every direct vault write is either re-routed through FolderStorage or covered by an `OwnedPathKind`.
- **Round crashes mid-stage**: `git status` is stateless; next round re-derives. No corruption (R6).

## Open questions

1. **`stageVault` location** — `SyncEngine.ts` or `cli/src/sync/StageVault.ts`? Marginal. Lean towards the latter once it exceeds ~30 lines so the test surface is clean.

2. **Renames in status**: easier to model as `delete(old) + add(new)`, or to use `git mv` if both are owned? The first works mechanically; the second saves zero bytes on the orphan branch (no deltas). Default to delete+add.

3. **What if `classifyPath` and `git status` disagree on path normalisation?** Windows path separators, `./` prefixes, NFC vs NFD on macOS. Spec: `classifyPath` accepts forward-slash-only POSIX-style relative paths; the parser normalises before lookup. Document this contract in the interface JSDoc.

4. **shadow-status decision deferred to Phase 0.3.** If it stays out of commits, no further work. If it goes in, classifier needs the kind and the round-trip test grows by one fixture.

## Non-goals

- Rewriting history to remove already-leaked files. Out of scope.
- Refactoring FolderStorage's atomic-write semantics. Phase 4 adds `O_NOFOLLOW` to the existing call shape, nothing else.
- Changes to `OrphanBranchStorage` plumbing. The new `classifyPath` returns `null` unconditionally.
- Changes to git or agent hooks.
- Changes to the personal-space remote's branch layout.
- Touching IntelliJ. Inherits CLI changes via the same hooks + vault layout.
- Adding signed-commit verification on the orphan branch.

## Estimated effort

- **Standalone hotfix** (ships first, independently): ~1 day code + 1 day dogfood watch. Vault-write lock + chain-spawn / wait-mode + mtime refresh + canonicaliseLocalFolder helper + UX label.
- **Phase 0**: 1 day. Eight sub-audits (read-only).
- **Phase 1** (allowlist + symlink-safe writes + denylist retirement, single PR): ~3 days. Build order steps 1-13 + ~12 test files + smoke. No dogfood gate; cross-process integration test in CI is the load-bearing safety net.

Total active engineering: ~5 days across ~1 week elapsed (down from ~5.5 days across 2-3 weeks because the inter-phase dogfood window is gone).

---

# 中文版（v4 — 已对照实际代码二次校对）

> **英文版为权威实现规范**。中文版是给中文 reviewer 的导读，省略了部分实现细节（接口签名、helper 名、test 文件清单等）。如果实现细节跟英文版不一致，**以英文版为准**。中文版不打算逐字翻译，所以两边表述可能有侧重差异，但**架构决策必须一致** — 发现冲突请优先按英文版改。
>
> 中文版最近一次和英文版同步的版本：v5（含 v3 → v5 修订列表，文末）。

## 一句话

把 sync 的 staging 从 `git add --all + .gitignore`（黑名单）改成 `classifyVaultPath` 纯函数声明哪些路径模式 owned + 过滤 `git status` 输出（白名单）。顺手砍掉 `SymlinkSweep`、`.gitignore` 7 节复杂度、`LocalGitExclude` 隔离调用、`AllowList §1` 重叠规则 — 约 -500 行净代码。

不紧急，是结构性清理。**但其中一类并发数据丢失（R8 / R9）在当前生产里已经成立**，所以那部分（vault-write.lock）拆出来先单独发，跟本 plan 解耦。

## 关键设计决策（v4）

| 决策 | 选择 | 否决理由 |
|---|---|---|
| 写入追踪机制 | 不要 journal，用 `git status` + 纯函数 classifier | journal 跨进程（QueueWorker vs SyncEngine）无法工作 |
| Classifier 形态 | **模块级纯函数** `classifyVaultPath(relPath)` | 放 `StorageProvider` 上需要传 instance 进 RoundState，构造 FolderStorage 会触发 `resolveKBPath` 副作用，破坏 fetchOrClone 顺序 |
| `.gitignore` | **保持 tracked**（kind = `root-gitignore`）| "不再 commit" 让现有 vault 永远 dirty + 远端老内容删不掉 |
| `config.json` 同步 | **必须同步**（kind = `root-config` / `repo-config`）| 它承载 repo identity，不同步会触发 phantom `<repo>-N` 目录 |
| 跨进程互斥锁 | 新建 **vault-wide** `vault-write.lock` | 现有 `worker.lock` 是 per-worktree + fail-fast — 跨 repo 共享 vault 时挡不住跨 repo worker |
| 锁文件位置 | `~/.jolli/jollimemory/locks/vault-<sha256>.lock`（vault 外）| 放 `<localFolder>/.git/` 里在 pre-init 阶段不存在，QueueWorker 锁不到 |
| Symlink 防护 | parent-segment lstat + leaf `O_NOFOLLOW` 双层 | leaf-only `O_NOFOLLOW` 防不了中间路径段是 symlink（真正的攻击面）|
| Stage add 标志 | **必须 `git add -f`** | 新最小 `.gitignore` (`*` + `!.gitignore`) 把所有 owned path 都 ignore 了，不加 `-f` 全失败 |

## 路径根结构（之前漏掉的）

Vault git 仓库根在 `<localFolder>`，下面是**很扁**的两层结构 —— 根级 `.jolli/` 只放 `repos.json` 一个聚合文件，其它所有聚合都是 per-repo 的：

```
<localFolder>/                              ← git working tree root
├── .gitignore                              ← kind: root-gitignore
├── .jolli/                                 ← 根级聚合（只有 repos.json）
│   └── repos.json                          ← root-repos（per-repo 索引 + source-cwd 反向引用）
└── <repoFolder>/                           ← 每个 source repo 一个子目录
    ├── .jolli/
    │   ├── config.json                     ← repo-config (per-repo identity, MUST sync)
    │   ├── index.json                      ← repo-index
    │   ├── manifest.json                   ← repo-manifest
    │   ├── branches.json                   ← repo-branches
    │   ├── catalog.json                    ← repo-catalog
    │   ├── shadow-status.json              ← shadow-status（Phase 0.3 决定是否 commit）
    │   ├── summaries/<hash>.json           ← summary
    │   ├── transcripts/<hash>.json         ← transcript（受 syncTranscripts 开关）
    │   ├── plans/<slug>.md                 ← plan（注意是 .md 不是 .json）
    │   └── notes/<id>.md                   ← note
    └── <branch>/
        ├── <slug>-<hex{8}>.md              ← visible-summary
        ├── plan--<slug>.md                 ← visible-plan
        └── note--<id>.md                   ← visible-note
```

`repos.json` 是**根级唯一**的聚合文件，索引每个 `<repoFolder>` slug 对应的 (remote URL, repo name, **source-cwd 绝对路径**, last-seen 时间戳)。source-cwd 字段让 chain-spawn 的 fallback 方案（Option (b)）有现成的 registry 可用，不需要额外的 source-cwds.json。

Classifier 同时识别两层。模式严格度策略：精确匹配（`<hex{8}>` 不是 `*`），不松匹配。`<repoFolder>` 和 `<branch>` 的合法性 **导入** `KBPathResolver.isValidRepoFolderName` / `MetadataManager.isValidBranchFolderName`（如果没导出就在 Phase 1 加 export），不自己再写一遍 grammar — 因为现有这些函数**不** lowercase，自己写"lowercase, dash-separated"会跟生产真实行为偏离。

## Staging 流程

```ts
await stageVault(client, vaultRoot, { syncTranscripts });
```

`stageVault` 做的事：

1. `git status --porcelain -z` 抓变化（复用 [GitClient.ts:633](cli/src/sync/GitClient.ts#L633) 已有的 NUL-aware parser，把 parser 抽成 `parsePorcelainZ` 供 `listDirtyPaths` + `stageVault` 共用）。
2. 每条 entry 过 `classifyVaultPath`：
   - 返回 `null` → 进 `unowned` 列表（不 stage，warn）。
   - `kind === "transcript" && !syncTranscripts` → 跳过。
   - **leaf 是 symlink 或路径链中有 symlink** → 进 `symlinked` 列表（不 stage，**更高级别** warn — 这是潜在攻击信号或本地工具异常）。
3. 删除项进 `git rm --ignore-unmatch`。
4. 其它进 `git add -f`（**必须 `-f`** — 新 `.gitignore` 是 `*` + `!.gitignore`，所有 owned path 都被 ignore，不加 `-f` 会全失败）。

两边分批 chunk 到 16 KB（覆盖 Windows ~32 KB ARG_MAX 下限）。

Staging 落点**是 4 个，不是 1 个**：[SyncEngine.ts](cli/src/sync/SyncEngine.ts) 行 563（auto-reconcile）、792（steady-state）、962（migration）、1311（branch-switch preservation）。Phase 0.6 决定每一处切 `stageVault` 还是保留 `stageAll` + denylist 兜底。

## 跨进程互斥（独立 Hotfix 先发）

**Plan v2 想复用 `worker.lock` 的方案不成立**：

- `acquireWorkerLock` 是 fail-fast（[Locks.ts:188](cli/src/core/Locks.ts#L188)），QueueWorker 拿不到就直接退出（[QueueWorker.ts:247](cli/src/hooks/QueueWorker.ts#L247)）。说"worker 会 block 等 sync" 不成立。
- `worker.lock` 是 **per-worktree** 的，多 repo 共享 vault 时 sync 拿到 repo A 的 lock 阻止不了 repo B 的 worker 同时写。

**新建 vault-wide lock `vault-write.lock`**：

- 位置：`~/.jolli/jollimemory/locks/vault-<sha256(canonicalLocalFolder)>.lock`（vault 外，pre-init 也可达）。
- 持有者：sync round（整轮持有）+ 任意 repo 的任意 QueueWorker（构造 storage 之前就要拿）。
- API：`acquireVaultWriteLock(localFolder, mode)`，sync 用 `{ wait: 60_000 }`，worker 用 `"fail-fast"`。
- Sync 持锁期间 mtime refresh 防止慢网络 / 大 pull 被 stale-reclaim。
- Sync 释放时显式扫各 repo 的 `git-op-queue/`，对非空的 chain-spawn 一个 worker — 补偿 sync 持锁期间 hook 派生的 worker 直接退出造成的悬空。
- UX：sync 等锁时 sidebar 用 `SyncPhase.waiting` 通道，文案"Sync: Waiting for AI summarization to finish…"。

**QueueWorker 必须改顺序**：

```
旧（错）：createStorage → acquireWorkerLock
新（对）：readLocalFolderFromConfig → acquireVaultWriteLock → createStorage → acquireWorkerLock
```

理由：`createStorage → resolveKBPath` 有副作用（建目录 + 写 stub config）；两个 worker 并发跑这段会撞坏 KB path identity。锁必须在副作用之前拿。

锁语义对比：

| 锁 | 作用域 | 模式 | 持有者 |
|---|---|---|---|
| `sync.lock`（现有）| per-vault | fail-fast | 只有 SyncEngine（sync-vs-sync 合并）|
| `vault-write.lock`（新）| per-vault（vault 外）| sync: blocking 60s / worker: fail-fast | sync + 任意 repo 的任意 worker |
| `worker.lock`（现有 per-worktree）| per-source-repo | fail-fast | 仅 QueueWorker（保留作为同一 repo 内 worker-vs-worker 的队列顺序锁）|

不冗余：`vault-write.lock` 防跨 repo 共享 vault 的并发写；`worker.lock` 防同一 repo 两个 worker 抢 queue entry。守护**不同**不变式。

## Symlink 防护（Phase 4，必须先于 Phase 3 删 SymlinkSweep）

`atomicWrite` 是 `mkdirSync(parent) + writeFileSync(target.tmp) + renameSync(target.tmp, target)`。`rename` 不 follow leaf symlink，所以 leaf-only `O_NOFOLLOW` **防不到真正的 exploit**。

真正的攻击面是**中间路径段是 symlink**：`<vaultRoot>/<repoFolder>/.jolli/` 指向 `/etc/`，`mkdirSync` 跟着走，后续 `writeFileSync` 写到 `/etc/...`，rename 完成任意路径覆写。

Phase 4 双层防护：

1. `assertNoSymlinksInPath(vaultRoot, absPath)` — 从 vaultRoot 起 `lstat` 每一段，任一段是 symlink 抛 ELOOP。接入 `atomicWrite` / `markDirty` / 两处 `MemoryBankBootstrap.writeFile`。
2. `target.tmp` 的 `openSync` 加 `O_NOFOLLOW` — 兜 leaf 也是 symlink 的边角。

外部进程（不走 FolderStorage）直接放 symlink 到 owned 位置：`stageVault` 在 add 前 lstat 一次，是 symlink 就拒（进 `symlinked` 报警，不 stage）。

`core.symlinks=false` 已经在 [GitClient.ts](cli/src/sync/GitClient.ts) 全局强制，敌意 peer pull 下来的 mode 120000 entry 被 git 当文本物化，不会真物化成 symlink — Phase 4 守的是其它进程（包括用户手动）在工作树里造的 symlink。

## `.gitignore` 处理（保持 tracked）

新模板：

```
*
!.gitignore
```

`classifyVaultPath('.gitignore')` 返回 `root-gitignore`，跟其它 owned path 一样 stage。

**Bootstrap 改成内容感知**（Phase 0.5 列历史 checksum）：

- 内容 = 新模板 → 不动。
- 内容 ∈ 已知历史版本 → **rewrite 成新模板**（迁移路径），下次 sync 走正常 commit。
- 内容 ∉ catalog（用户改过的） → 不动 + 一次性 warn（人工跟进，别覆盖）。
- 文件不存在 → 写新模板。

## 数据丢失风险登记

| # | 风险 | 由什么消解 |
|---|---|---|
| R1 | QueueWorker 跨进程写，SyncEngine 看不到 | `git status` 看见 → classifier 认领 → stage |
| R2 | 升级后老工作树残留 unstaged-but-owned 文件 | 第一轮 `git status` 列出 → stage。无需迁移代码 |
| R3 | FolderStorage 加新写类，classifier 漏模式 | `unowned` canary 当轮报警 + Phase 2 round-trip 集成测试 |
| R4 | 只读 FolderStorage 实例误写 | classifier 是纯函数，跟实例无关 |
| R5 | Conflict recovery / rebase 绕过 FolderStorage 直写 | Phase 0.2 audit 列全部直写点 → route 或 classify |
| R6 | 进程中段 crash | `git status` 无状态，下轮重导 |
| R7 | 同一进程多 FolderStorage 实例 | classifier 纯函数 |
| R8 | QueueWorker 多文件写中段，sync 偷拍 → stage 出半成品 commit | `vault-write.lock` 整轮持有（独立 Hotfix）|
| R9 | `git pull` 跟 worker 并发腐化工作树 | 同一把 `vault-write.lock` |
| R10（新）| 外部进程在 owned 路径放 symlink，被 stage 出去 | `stageVault` lstat leaf + 路径链，是 symlink 进 `symlinked` 报警不 stage |

## 分阶段路线

### 独立 Hotfix — 先发，独立 PR（~1 day 编码 + 1 day dogfood）

`acquireVaultWriteLock` 新增（vault 外位置 + canonical localFolder hash）+ QueueWorker 改顺序（锁在 createStorage 之前）+ SyncEngine 整轮持锁 + wait-mode worker + mtime refresh + UX 文案。**R8 / R9 在生产里就关掉**。Hotfix 之后 R8/R9 已消解，本 plan 才进入 Phase 0。

### Phase 0 — Audits（read-only，~1 day）

- 0.1 Owned-path catalog（穷举 FolderStorage 写哪些路径模式 + 确认 KBPathResolver / MetadataManager predicate exports）
- 0.2 直写 vault 但绕过 FolderStorage 的位置
- 0.3 `shadow-status.json` 进不进 commit
- 0.4 `LocalGitExclude` 调用图
- 0.5 `.gitignore` 历史版本 checksum 清单
- 0.6 SyncEngine 4 个 staging 落点逐一分类
- 0.7 `vaultRoot` 是否已在 `RoundState` 可达
- 0.8 多 FolderStorage 实例化点（读 vs 写分类）

### Phase 1 — Allowlist + Symlink 防护 + 删 denylist（**一个 PR 一次性发，~3 days**）

之前草稿把这部分拆成 4 个 phase（建管线 → 切换 → 删 denylist → symlink 防护），每个 phase 之间留 dogfood 窗口。**合并成一个 delivery**，理由：增量发布意味着工作树里同时维护 `stageAll` 和 `stageVault` 两条路径，以及 `SymlinkSweep` 和 `O_NOFOLLOW` 两层防御的重叠期 — 都是临时代码。一次发完更干净。

构建顺序（让 feature branch 的每个 commit 都能跑通单测，方便 reviewer 和 bisect）：

1. `classifyVaultPath` 纯模块函数 + `OwnedPathKind` 枚举，导入 `KBPathResolver` / `MetadataManager` 现有 predicate。
2. `parsePorcelainZ` 从 `listDirtyPaths` 抽出来共用。
3. `assertNoSymlinksInPath` helper（pure，throws on path-chain symlink 或越界）。
4. `GitClient.stageAddPaths` / `stageRemovePaths`（`stageAddPaths` 用 `git add -f`，因为新最小 `.gitignore` 让 owned path 默认 ignore）。
5. `stageVault(client, vaultRoot, opts)` — 处理 rename 解构 + classify + symlink check + 4 个 bucket（toAdd / toRm / unowned / symlinked）。
6. Symlink-safe 写路径：`atomicWrite` / `markDirty` / `MemoryBankBootstrap.writeFile` 都过 `assertNoSymlinksInPath`，内层 write 改 `openSync(O_NOFOLLOW)`。
7. 4 个 staging 落点（SyncEngine.ts 行 563 / 792 / 962 / 1311）改用 `stageVault`，按 Phase 0.6 的逐点决策保留或切换。
8. Canary + telemetry（`unowned` / `symlinked` 非空就 warn-log + per-kind 计数 info-log）。
9. `MemoryBankBootstrap` 的 `.gitignore` writer 缩到 2 行（保持 tracked，靠 `root-gitignore` kind 走正常 commit）。
10. 删 `SymlinkSweep`（步骤 6 已经把防护补上，没有重叠窗口）。
11. 删 `LocalGitExclude` quarantine 调用（模块整体存废看 Phase 0.4）。
12. 缩 AllowList §1 到只保留全局 `~/.jolli/jollimemory/config.json` 拦截（vault 相对的 config.json deny 由 classifier 结构性接管，不删全局保护）。
13. 更新 docs（CLAUDE.md / README）里描述旧 denylist 流的部分。

**Tests 跟着同一个 PR 落地**：classifier / parser / stage helpers / symlink guard / cross-process round-trip integration test。`SymlinkSweep.test.ts` 删除；AllowList tests 只删 vault-relative case，保留全局 case。

**Rollback** 是 feature branch merge 的一行 revert — 同时恢复 `stageAll` / `SymlinkSweep` / 7 节 `.gitignore` / `LocalGitExclude` / AllowList §1 vault-relative deny。Hotfix 的 `vault-write.lock` 不受影响（独立 PR）。

**为什么不要 dogfood 窗口**：cross-process 集成测试在 CI 跑 R1 关键路径；canary 在合并后第一轮 sync 就能看出 drift；一个 PR revert 比多 phase rollback 简单。

## 总工程量

| 阶段 | 编码 | 等待 |
|---|---|---|
| Hotfix | 1 day | 1 day dogfood |
| Phase 0 | 1 day | — |
| Phase 1（合并 1-4）| 3 days | — |
| **合计** | **~5 days active** | **~1 周 elapsed** |

## 不在范围内

- 改写 git 历史去除已经泄漏的文件。
- `OrphanBranchStorage` 的 plumbing 改动（v4 classifier 是纯函数，连 `StorageProvider` 接口也不动）。
- `RoundState` 加 storage 字段（v4 改用纯函数后取消了）。
- git/agent hooks 改动。
- 远端 branch layout 变化。
- IntelliJ 插件（自动继承 CLI 变化）。
- Orphan branch 的 signed-commit 校验。

## v3 → v5 主要修复（按版本累积）

**v4 相较 v3（code-grounded review 修复）**

1. `stageAddPaths` 用 `git add -f` — 最小 `.gitignore` 让所有 owned path 默认 ignore，不加 `-f` 全失败。
2. `vault-write.lock` 位置从 `<localFolder>/.git/` 改到 `~/.jolli/jollimemory/locks/` — pre-init 阶段 `.git` 不存在；QueueWorker 必须在 `createStorage` 之前拿锁。
3. `stageVault` 加 symlink-leaf 检查 — 外部进程放在 owned 路径的 symlink 不被 stage。
4. Classifier 从 `StorageProvider.classifyPath` 实例方法改成 `classifyVaultPath` 模块级纯函数 — 避免构造 FolderStorage 触发 `resolveKBPath` 副作用、破坏 fetchOrClone 顺序、不需要 thread storage 进 RoundState。
5. `.gitignore` checksum 规则修正 — 已知老版本 → **rewrite**（不是 leave alone），未知用户改过的 → leave alone + warn。
6. Repo / branch folder grammar 改成 import 现有 predicate，不自己写 lowercase rule（实际代码不 lowercase）。
7. 风险表、Phase 1 步骤、Phase 3 步骤、Outcome 节 v2 残留全部清扫。

**v4.1 相较 v4（第三轮 review 清理）**

8. Lock summary table 位置修正（`<localFolder>/.git/` → `~/.jolli/jollimemory/locks/...`），`sync.lock` 范围修正为 machine-wide per-user。
9. Phase 2 step 5 残留的 `state.storage` 改成 `state.vaultRoot`。
10. AllowList §1 改 "scope-down 不是 delete"（保留全局 config guard）；`.gitignore` 测试改 "assert 仍 commit"，跟 "kept tracked" 决策一致。
11. Chain-spawn-on-release 改成 wait-mode worker（更简单，避免 vault → source cwd registry 的额外工作）；保留 registry 方案作为 fallback 文档。
12. `canonicaliseLocalFolder` 6 步规范，含 pre-init fallback（nearest-existing-ancestor realpath + 尾段 lexical 拼回）。
13. `stageVault` 循环新增 pre-pass 把 rename 解构成 `del(old) + add(new)` 两条独立 op，闭合 rename 契约。
14. 中文版加 "英文为准" 横幅。

**v5 相较 v4.1（按用户指示）**

15. Phases 1-4 合并成一个 PR 一次性发，去掉中间 dormant 状态和 inter-phase dogfood 窗口。Standalone Hotfix 仍独立（R8/R9 跟 allowlist refactor 正交）。
16. 总工程量从 ~6.5 days / 2-3 周 elapsed 压到 ~5 days / 1 周 elapsed。
17. Rollback 简化成 feature branch merge 的一行 revert。
18. Validation 替换：CI 里的 cross-process round-trip 集成测试 + canary 当 dogfood 的替身。
19. **路径根结构修正**：`<vaultRoot>/.jolli/` 下**只有** `repos.json` — 其它 ALLOWED_AGGREGATE_FILES (`manifest.json` / `index.json` / `branches.json` / `catalog.json` / `config.json`) 全部是 per-repo 的。Classifier 枚举从 6 个 `root-*` kind 砍到 2 个（`root-gitignore` + `root-repos`）。`repos.json` 同时承担 chain-spawn fallback 用的 source-cwd 反向引用 registry。