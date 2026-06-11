---
type: plan
slug: fizzy-snacking-toucan-156bd683
---

# Refactor: unify backend git-CLI wrapping & cut GitHub API calls

> **Status (implemented):** Phases 1–3 done. Layering: `GitExec` (exec) → `GitRepo`
> (operations) → `GitClone` (ephemeral clone lifecycle + cache; **renamed** from
> `PublicGitClone`) / `JolliVaultGitMirror` (persistent mirror + write path) →
> `GitSpaceIndexer`. All source + tests type-clean. Decisions reached in conversation:
> `GitClone`↔`GitRepo` and `GitClone`↔`JolliVaultGitMirror` stay separate (distinct
> concerns; `GitRepo` is a clone-agnostic leaf reused by both lifecycles).

# Refactor: unify backend git-CLI wrapping & cut GitHub API calls (Phase 1)

## Context

Git/GitHub interaction in the backend is duplicated across several files and, in one
hot path, hammers the GitHub REST API per-file — a real rate-limit risk.

Two distinct layers exist today:

- **GitHub REST API**: a clean `GitHub` interface (`OctokitGitHub` + `S3CachedGitHub`
  decorator) exists but is narrow; the heavy callers bypass it. Worst offender:
  `GitSpaceIndexer.readPrivateGithubRepo` makes `1 (/branches) + 1 (/git/trees) + N
  (/git/blobs, one per file)` REST calls per private-repo reindex.
- **Git CLI**: invocation logic is duplicated across `PublicGitClone.ts`,
  `JolliVaultGitMirror.ts`, and `PublicGitHubApi.ts` (each re-declares timeout/buffer
  constants, env sanitization, ref validation).

Key seam: `readPublicGithubRepo` **already** does clone + local read via
`PublicGitClone`/`RepoCloneCache` and pays **zero** REST calls. The only reason the
*private* path can't do the same is that `PublicGitClone` clones unauthenticated.
`JolliVaultGitMirror.authHeaderArg()` already shows how to clone with auth
(`-c http.extraHeader=Authorization: Basic …`, token never persisted to disk).

**Phase 1 outcome**: extract one shared low-level git wrapper, teach the shallow-clone
path to authenticate, and rewrite `readPrivateGithubRepo` to clone + read locally —
taking private bulk reindex from `1 + N` REST calls to **0**. Public path, single-file
reads, and change-detection are deliberately left unchanged.

## 现状（重构前）

- **git 命令调用分散在 3 个文件**，各自重复声明超时/缓冲常量、凭据抑制环境、ref 校验：
  - `PublicGitClone.ts`：临时 clone（公开仓库，无鉴权），`execFileAsync("git", …)`，`GIT_TIMEOUT=120s` / `MAX_BUFFER=50MB`。
  - `JolliVaultGitMirror.ts`：持久 `--mirror`（带鉴权），自带 `authHeaderArg()` 与 `GIT_MAX_BUFFER=32MB`。
  - `PublicGitHubApi.ts`：`git ls-remote`（无鉴权），自带 `NO_CREDENTIAL_PROMPT_ENV`。
- **私有仓库索引走 REST API，存在 N+1**：`GitSpaceIndexer.readPrivateGithubRepo` 每次重新索引调用
  `1 (/branches) + 1 (/git/trees) + N (/git/blobs，每文件一次)` 次 REST —— 文件越多越接近 GitHub 限流。
- **公开仓库路径其实已经是 clone + 本地读（0 次 REST）**，私有路径无法复用，仅仅因为 `PublicGitClone` 不支持鉴权 clone。

## 重构后

- **新增唯一的底层 `GitExec.ts`**：`runGit()`、`authHeaderArg()`、`validateGitRef()`、超时/缓冲常量集中一处；
  `PublicGitClone` 与 `PublicGitHubApi` 都从它取（`JolliVaultGitMirror` 至少复用 `authHeaderArg`）。
- **`PublicGitClone.cloneShallow` 支持可选 token**：有 token ⇒ 带鉴权的 blobful clone，本地读取无需再联网。
- **`readPrivateGithubRepo` 改为 clone + 本地 `ls-tree`/`git show`**，commitSha 由本地 `git rev-parse` 得出 ——
  私有重新索引的 REST 调用从 `1 + N` 降为 **0**。
- 单文件读取与变更检测保持走 REST（有意保留的边界）。

## 重构的好处

1. **杜绝限流风险**：私有仓库批量索引由 `1+N` 次 REST 降到 0 次，文件再多也不会触发 GitHub rate limit。
2. **去重 / 单一职责**：git 调用、鉴权、ref 校验、超时常量集中到一个 `GitExec`，不再散落在 3 个文件、各写一份。
3. **公开/私有路径统一**：两条路径收敛成同一形态（仅 token + clone filter + commitSha 来源不同），更易读、易维护。
4. **更快、更稳**：blobful clone 一次性取全部内容，避免逐文件网络往返；本地读取确定性强，不受 API 抖动影响。
5. **安全不降级**：沿用现有 `validateGitRef` / 凭据抑制；token 经 `-c http.extraHeader` 传入，永不落盘到 `.git/config`。
6. **低风险、可独立合并**：单文件读取、变更检测、`JolliVaultGitMirror`、octokit 单例合并均不在本期触动，便于审查与回滚。

## Scope decisions (confirmed with user)
- Scope = **backend git-CLI unification** only.
- Strategy = **prefer git CLI over REST API**, **fix the N+1 loop**.
- **Reuse existing libs**; no new dependencies.
- **Do NOT** port cli-pro/SpawnGit hardening `-c` flags — out of scope, regression risk.
  Carry the *existing* backend hardening (`validateGitRef`, `isValidGitHubIdentifier`,
  `NO_CREDENTIAL_PROMPT_ENV`, `--` terminators) verbatim.
- Defer to later phases: migrating `JolliVaultGitMirror` onto the shared wrapper;
  consolidating the ~20 ad-hoc `createOctokit()` instances in `SiteRouter`; ETag/
  conditional-request caching.

## Critical files
- **NEW** `backend/src/util/GitExec.ts` — shared low-level wrapper
- `backend/src/util/PublicGitClone.ts` — add auth/blobful clone + local-ref helper; route through `GitExec`
- `backend/src/services/GitSpaceIndexer.ts` — rewrite `readPrivateGithubRepo` only
- `backend/src/util/PublicGitHubApi.ts` — coordinate `NO_CREDENTIAL_PROMPT_ENV` / `validateGitRef` source-of-truth
- `backend/src/services/GitSpaceIndexerRepoReader.test.ts` — update private-path assertions

## Steps

### 1. Create `backend/src/util/GitExec.ts` (no behavior change)
Centralize, keeping current values exactly:
- `GIT_TIMEOUT = 120_000`, `MAX_BUFFER = 50 * 1024 * 1024` (PublicGitClone's values).
- `gitExecEnv()` → `{ ...process.env, ...NO_CREDENTIAL_PROMPT_ENV }`.
- `validateGitRef(ref)` — move existing impl from `PublicGitClone`; **re-export** from
  `PublicGitClone` so other importers don't churn.
- `authHeaderArg(token)` — copy `JolliVaultGitMirror`'s impl verbatim
  (`http.extraHeader=Authorization: Basic base64("x-access-token:" + token)`).
- `runGit(args, { cwd?, token?, encoding?, timeoutMs? })` — prepends
  `["-c", authHeaderArg(token)]` when `token` is set; applies env/timeout/maxBuffer;
  calls `execFileAsync("git", …)`.
- Move `NO_CREDENTIAL_PROMPT_ENV` here and re-export from `PublicGitHubApi` (single
  source of truth). **No new `-c` hardening flags.**

### 2. Refactor `PublicGitClone.ts` to use `GitExec` (signatures unchanged for callers)
- `cloneShallow(owner, repo, branch, targetDir, depth = 1, token?)`:
  - `token` present ⇒ **blobful** clone (omit `--filter=blob:none`), keep
    `--bare --single-branch --branch=<b> --depth=<depth>`, pass token to `runGit`.
    (Blobful is required: a blobless authed clone makes `git show` lazily re-fetch each
    blob over the network with no persisted creds → fails. Bare stays bare; reads are
    local.)
  - `token` absent ⇒ identical blobless command as today.
- `RepoCloneCache.getOrClone(…, depth = 1, token?)`: thread `token`; extend cache key
  with `:auth`/`:noauth` derived from `token != null` (**never** the token value).
- `listFiles`/`readFile`/`readFileBuffer`/`gitLog`/`gitGrep`/`gitDiff`/`listTree`: swap
  `execFileAsync` bodies to `runGit`. Pure internal refactor.
- Add `resolveLocalRef(clonePath, ref)` → `git rev-parse refs/heads/<ref>` (validate
  first), returning trimmed sha. Replaces the private path's REST `/branches` call.

### 3. Rewrite only `readPrivateGithubRepo` in `GitSpaceIndexer.ts`
- Mint token via existing `getAccessTokenForGithubRepoIntegration(access.integration)`.
- `const cache = new RepoCloneCache(); try { dir = await cache.getOrClone(owner, repo, branch, undefined, 1, token) }`
  — map clone failures matching "Remote branch not found"/"not found" to the existing
  `GitSpaceIndexError("Unable to resolve owner/repo@branch")` (preserve error contract).
- `commitSha = await resolveLocalRef(dir, branch)`.
- `listFiles` → filter (reuse `shouldReadGitEntry`/`isIndexableGitEntry`) → `readFile`
  (markdown ⇒ text) / `readFileBuffer().toString("base64")` (else, `encoding: "base64"`)
  — structurally identical to `readPublicGithubRepo`.
- `finally { await cache.cleanup() }`.
- Factor the shared body into `readViaClone(access, backing, options, token?)` and have
  both public/private delegate; commit-sha source differs (public: existing ls-remote
  `getLatestCommitSha`; private: `resolveLocalRef`).

### 4. Leave REST paths untouched (conscious Phase-1 boundary)
Do **not** change `readGithubRepoFile`, `readGithubBlobFile`, the reader's
`getLatestCommitSha`, or the `githubApi()` fetch helper. Single-file reads are 1–2 REST
calls (used by `GitSpaceContentProvider` fast path + change detection for both public &
private); cloning to read one file would be strictly worse.

### 5. Optional single-line dedup
Have `JolliVaultGitMirror.ts` import `authHeaderArg` from `GitExec` instead of its
private copy (zero behavior change). Skip if it perturbs the mirror test suite — full
migration is Phase 2. Leave its `GIT_MAX_BUFFER = 32MB`, Redis locks, `--mirror`, and
stdin `spawn` path alone.

## Risks & tradeoffs (from reviewing the actual code/tests)
- **Bytes transferred (repo-shape dependent regression).** A blobful authed clone pulls
  the **entire tip working set**, whereas today's private REST path downloads only the
  *selected* (markdown) blobs and the public path lazily `git show`s only selected files.
  Fine for docs-centric backing repos (likely faster than N lazy fetches); a regression
  for a private **monorepo** with a small `docs/` subtree inside a large codebase (the
  `rootPath: "docs"` config suggests this shape exists). **Assumption: backing repos are
  docs-centric.** If large non-docs backings appear, Phase 2 adds an authed *partial*
  clone (credential-helper that injects the header so lazy `git show` can authenticate).
- **Missing-branch error mapping.** Two options — pick one:
  - (a) **Authed `ls-remote` first** (mirrors the public path's "resolve sha → clone"
    shape; clean branch-existence detection, no stderr parsing) — costs threading a
    `token?` into `PublicGitHubApi.getLatestCommitSha`. **Recommended** (robust).
  - (b) Clone-then-`rev-parse`, mapping clone-failure stderr ("Remote branch not found"/
    "not found") to `GitSpaceIndexError`. Fewer files touched but locale/version fragile.
- **Scope of the "0 REST" win.** Applies to the *reindex/read* path. Change detection
  still does ~1 REST per render via the reader's (unchanged) `getLatestCommitSha`. The
  headline is "private bulk **read**: 1+N → 0", not all private GitHub traffic.

## Tests (churn is larger than a light touch — budget for it)
- `GitExec`: unit-test `authHeaderArg` (base64 of `x-access-token:<t>`) and `runGit`
  token-injection ordering (`-c` before subcommand).
- `GitSpaceIndexerRepoReader.test.ts` — the file mocks `PublicGitClone` at module level
  (`getOrClone`/`listFiles`/`readFile`/`readFileBuffer`/`RepoCloneCache`), so the clone
  path is testable without network. **~8 private-path tests must be rewritten** from REST
  to the clone path: bulk read, non-markdown assets, non-base64 blobs, empty tree,
  "no commit sha", "failed API responses". Assert `getOrClone` is called **with a token**
  and that `listFiles`/`readFile`/`readFileBuffer` (not `fetch`) drive private bulk reads;
  binary case now buffer-derived base64.
- **Re-point the two `githubApi` error-surface tests** (502/503, currently driven through
  `reader.read()`): after migration the bulk path no longer calls `githubApi`, so move
  these to `reader.readFile()` (still REST) to preserve coverage of the non-404 +
  `statusText`-fallback branches. **Coverage thresholds are enforced** — verify these
  branches stay covered.
- Keep the public single-file `readFile` tests asserting **REST-with-no-auth unchanged**
  (proves the Step 4 boundary held). The `getLatestCommitSha` private tests (REST) stay
  as-is.
- Confirm `validateGitRef` re-export keeps existing importers compiling.

## Verification
- User runs the backend test suite (per standing preference, I will not run
  `npm run all` / its sub-commands). Focus: `GitSpaceIndexer.test.ts`,
  `GitSpaceIndexerRepoReader.test.ts`, plus any `PublicGitClone`/`PublicGitHubApi` tests.
- Manual smoke (optional): reindex a private GitHub-backed space and confirm via logs
  that no `/git/blobs` or `/branches` REST calls are made (clone + local reads only),
  and the indexed doc set matches the prior REST-based output.

## Net effect
Private bulk reindex: `1 + 1 + N` REST calls → **0**. One shared low-level git wrapper;
public, single-file, and change-detection paths unchanged.

---

# Phase 2 — JolliVaultGitMirror onto GitExec (full, incl. write path)

**Status:** Phase 1 complete (GitExec + PublicGitClone + PublicGitHubApi + GitSpaceIndexer
+ tests). Phase 2 in progress. User chose the **full** scope: migrate *every* git
invocation in `JolliVaultGitMirror.ts` — read, network, AND the vault write path — onto
the shared wrapper, not just `authHeaderArg`.

`JolliVaultGitMirror.ts` owns the Personal-Vault write path: `read-tree → hash-object →
update-index → write-tree → commit-tree → push` with local CAS `update-ref`, `--mirror`
push semantics, stdin-fed plumbing, custom `GIT_INDEX_FILE`/author-identity env, and a
Redis cross-replica lock. Correctness here is data-integrity-critical.

### GitExec additions
- `runGit` gains an optional `env?` — merged as `{ ...gitExecEnv(), ...options.env }` so a
  caller can layer `GIT_INDEX_FILE` / `GIT_AUTHOR_*` over the credential-suppression base
  **without losing** `NO_CREDENTIAL_PROMPT_ENV`. Callers pass **delta env only** (not a
  re-spread of `process.env`) so the ambient `GIT_ASKPASS`/prompt vars can't clobber the
  suppression.
- New `runGitWithStdin(args, stdin, { cwd, env, token?, timeoutMs? })` — `spawn`-based,
  feeds stdin, returns trimmed stdout, throws `Error & { stderr }` on non-zero/timeout.
  Replaces the module-local copy; used for `hash-object --stdin` and
  `update-index --index-info`. Token (if ever set) injected as leading `-c`, kept out of
  error text.

### JolliVaultGitMirror changes
- Delete the local `authHeaderArg`, `execFileAsync`, `runGitWithStdin`; keep a thin
  `runGitCapture` delegating to `runGit`.
- Route **all** git calls through `runGit`/`runGitWithStdin`: clone/fetch/remote-set-url
  (token via the `token` option, not hand-built `-c`), ls-tree/show/log/rev-parse (read),
  and the write path (`read-tree`, `update-index`, `write-tree`, `commit-tree`, `push`
  with `-c remote.origin.mirror=`, CAS `update-ref`).
- Change `gitEnv`/`commitEnv` to **delta-only** (`{ GIT_INDEX_FILE }` /
  `{ ...gitEnv, GIT_AUTHOR_* }`) — `process.env` now comes from `gitExecEnv()`.
- Keep local `GIT_TIMEOUT_MS` (Redis-lock TTL math depends on it) and pass
  `maxBuffer: GIT_MAX_BUFFER` (32MB) on calls to preserve the module's existing cap (do
  **not** silently inherit GitExec's 50MB default).
- Leave untouched: Redis lock (`withRepoLock`), `--mirror` semantics, the `assert*`
  validators, the CAS decision matrix (`classifyPostPushLocalRef`), error classifiers.

### Net effect (Phase 2)
Every git invocation in the backend's two persistent-git surfaces now flows through one
wrapper. Side benefit: the mirror's network fetches gain credential-prompt suppression
they previously lacked (a latent hang risk on a bad token). No behavior change to the
vault commit/push/CAS logic.

### Tests (Phase 2)
- Extend `GitExec.test.ts`: `runGit` env-merge (delta over `gitExecEnv()`, suppression
  preserved) and `runGitWithStdin` (stdin delivery, trimmed stdout, non-zero → throws with
  `.stderr`, token `-c` ordering).
- `JolliVaultGitMirror.test.ts` (if present): its git calls are likely mocked at the
  `child_process`/wrapper boundary — repoint mocks from `execFile` to the GitExec wrapper
  as needed; assert the write-path sequence and CAS branches still hold.

---

# Phase 3 — operation-level consolidation via a `GitRepo(dir)` handle

**Why:** Phases 1–2 unified the *exec mechanics* (`GitExec`), but the *git operations +
output parsing* (`ls-tree`, `show <ref>:<path>`, `rev-parse`, log parsing) are still
duplicated across `PublicGitClone` and `JolliVaultGitMirror`, plus two divergent ref/path
validators — and a latent bug: the mirror's `ls-tree` uses `-c core.quotePath=false`
(CJK-safe) but `PublicGitClone.listFiles` does **not** (CJK paths silently dropped). This
is the part the user flagged as "still scattered." User chose the **GitRepo handle** form.

### Layering (target end-state)
1. `GitExec` — exec mechanics (done).
2. **`GitRepo` (new)** — the shared *read/query operations* on a repo directory.
3. Domain modules — lifecycle only (ephemeral temp clone + cache / locked persistent
   mirror / `ls-remote`), delegating operations to `GitRepo`.

### `backend/src/util/GitRepo.ts` (new)
`class GitRepo { constructor(dir) }` with local read ops (no token — local only):
- `lsTree(ref, { recursive?, includeTrees?, pathPrefix? })` → `GitTreeEntry[]`, **always
  `-c core.quotePath=false`** (fixes the CJK inconsistency in one place).
- `showText(ref, path)` / `showBytes(ref, path)`.
- `revParse(rev)` (throws) / `tryRevParse(rev)` (→ `undefined` on "unknown revision /
  Needed a single revision").
- `blobShaAt(ref, path)`, `commitMeta(sha)`, `log({ … })` — shared parsers.
- `runText(args, { env? })` escape hatch (for grep/diff and the write-plumbing reads).
- Validates refs via a single canonical `validateGitRef` (extended in GitExec to also
  reject `//` and a leading `.`, folding in the mirror's stricter `assertGitRef` rules)
  and file-path args against option-injection.

### Domain-file changes
- `PublicGitClone`: `RepoCloneCache.getOrClone(...)` returns a **`GitRepo`** (was the dir
  string). `cloneShallow` still does the network clone, then wraps the dir. The standalone
  `listFiles`/`readFile`/`readFileBuffer`/`listTree`/`gitLog`/`gitGrep`/`gitDiff` either
  become thin `GitRepo` delegations or are removed in favor of methods.
- `JolliVaultGitMirror`: read ops (`listMirrorFiles`/`readMirrorFile`/`resolveMirrorRef`/
  `getBlobShaAtRef`/`listMirrorCommits`/`readMirrorCommitMeta`) build `new GitRepo(mirrorPath)`
  and delegate. Write plumbing, Redis lock, `--mirror` clone/fetch/push stay as-is.
- `GitSpaceIndexer.readViaClone`: uses the `GitRepo` returned by `getOrClone`.

### Blast radius (call sites of `getOrClone`/`listFiles`/`readFile`)
`getOrClone` returning `GitRepo` touches the agent-tool executors that consume it —
`SearchRepoTool`, `GetRepoDiffTool`, `ReadRepoFileTool`, `GetRepoCommitsTool`,
`ScanRepoDocsTool`, `BrowseRepoTreeTool`, `ImportRepoDocsTool` (+ their tests) — plus
`GitSpaceIndexer`. Each changes from `const dir = await getOrClone(); listFiles(dir, ref)`
to `const repo = await getOrClone(); repo.lsTree(ref, …)`. ~8 source files + tests. This
is the cost of the handle form; it's mechanical but real.

### Net effect
The duplicated git read-operations + parsers live in exactly one place; both persistent-git
surfaces delegate to it; the CJK `quotePath` inconsistency and the two validators are
resolved. Domain files shrink to lifecycle + the genuinely unique write/network paths.

---

# 中文版

## 重构：统一后端 git CLI 封装、减少 GitHub API 调用（第一阶段）

### 背景

后端的 git/GitHub 交互散落在多个文件里，且其中一条热点路径会逐文件打 REST API，存在真实的限流风险。

当前有两层：

- **GitHub REST API**：已有一套干净的 `GitHub` 接口（`OctokitGitHub` + `S3CachedGitHub` 装饰器），
  但覆盖面窄，重负载调用方都绕开了它。最严重的是 `GitSpaceIndexer.readPrivateGithubRepo`：
  每次私有仓库重新索引要打 `1 次 /branches + 1 次 /git/trees + N 次 /git/blobs（每文件一次）`。
- **Git CLI**：调用逻辑在 `PublicGitClone.ts`、`JolliVaultGitMirror.ts`、`PublicGitHubApi.ts` 里各写一份
  （超时/缓冲常量、环境变量清理、ref 校验都重复声明）。

关键切入点：`readPublicGithubRepo` 其实**已经**通过 `PublicGitClone`/`RepoCloneCache` 走 clone + 本地读，
**0 次 REST**。私有路径之所以做不到，只是因为 `PublicGitClone` 是无鉴权 clone。
而 `JolliVaultGitMirror.authHeaderArg()` 早就演示了带鉴权 clone 的做法
（`-c http.extraHeader=Authorization: Basic …`，token 不落盘）。

**第一阶段目标**：抽出唯一的底层 git 封装，让浅 clone 支持鉴权，把 `readPrivateGithubRepo` 改成 clone + 本地读，
使私有批量索引从 `1 + N` 次 REST 降到 **0**。公开路径、单文件读取、变更检测一律保持不变。

### 范围决策（已与用户确认）

- 范围 = 仅做**后端 git CLI 封装统一**。
- 策略 = **能用 git CLI 就不用 REST**、**修掉 N+1 循环**。
- **复用现有依赖**，不引入新库。
- **不**移植 cli-pro/SpawnGit 的加固 `-c` 标志——超出范围、有回归风险。
  现有后端加固（`validateGitRef`、`isValidGitHubIdentifier`、`NO_CREDENTIAL_PROMPT_ENV`、`--` 终止符）原样保留。
- 延后到后续阶段：把 `JolliVaultGitMirror` 迁到共享封装；合并 `SiteRouter` 里约 20 处临时 `createOctokit()`；
  ETag/条件请求缓存。

### 涉及文件

- **新增** `backend/src/util/GitExec.ts`——共享底层封装
- `backend/src/util/PublicGitClone.ts`——加鉴权/blobful clone 与本地取 ref 的辅助函数，内部改走 `GitExec`
- `backend/src/services/GitSpaceIndexer.ts`——只重写 `readPrivateGithubRepo`
- `backend/src/util/PublicGitHubApi.ts`——协调 `NO_CREDENTIAL_PROMPT_ENV` / `validateGitRef` 的唯一来源
- `backend/src/services/GitSpaceIndexerRepoReader.test.ts`——更新私有路径断言

### 步骤

**1. 新建 `backend/src/util/GitExec.ts`（不改行为）**
集中以下内容，数值保持不变：
- `GIT_TIMEOUT = 120_000`、`MAX_BUFFER = 50MB`（沿用 PublicGitClone 的值）。
- `gitExecEnv()` → `{ ...process.env, ...NO_CREDENTIAL_PROMPT_ENV }`。
- `validateGitRef(ref)`——从 `PublicGitClone` 原样搬过来，并从 `PublicGitClone` 再导出，避免其他引用方改动。
- `authHeaderArg(token)`——原样照搬 `JolliVaultGitMirror` 的实现。
- `runGit(args, { cwd?, token?, encoding?, timeoutMs? })`——有 token 时前置 `["-c", authHeaderArg(token)]`，
  套用环境/超时/缓冲，调用 `execFileAsync("git", …)`。
- 把 `NO_CREDENTIAL_PROMPT_ENV` 移到这里，由 `PublicGitHubApi` 再导出（单一来源）。**不加任何新的 `-c` 加固标志。**

**2. `PublicGitClone.ts` 改用 `GitExec`（对外签名不变）**
- `cloneShallow(owner, repo, branch, targetDir, depth = 1, token?)`：
  - 有 token ⇒ **blobful** clone（去掉 `--filter=blob:none`），保留 `--bare --single-branch --branch=<b> --depth=<depth>`，把 token 传给 `runGit`。
    （必须 blobful：带鉴权的 blobless clone 会让 `git show` 逐 blob 联网懒取，而读取阶段无凭据 → 失败。bare 保持 bare，读取走本地。）
  - 无 token ⇒ 与现在完全相同的 blobless 命令。
- `RepoCloneCache.getOrClone(…, depth = 1, token?)`：透传 token；缓存 key 追加 `:auth`/`:noauth`（由 `token != null` 推导，**绝不**放 token 本身）。
- `listFiles`/`readFile`/`readFileBuffer`/`gitLog`/`gitGrep`/`gitDiff`/`listTree`：函数体改用 `runGit`，纯内部重构。
- 新增 `resolveLocalRef(clonePath, ref)` → `git rev-parse refs/heads/<ref>`（先校验），返回去空白的 sha，替代私有路径的 `/branches` 调用。

**3. 只重写 `GitSpaceIndexer.ts` 里的 `readPrivateGithubRepo`**
- 用现有的 `getAccessTokenForGithubRepoIntegration(access.integration)` 取 token。
- `const cache = new RepoCloneCache(); try { dir = await cache.getOrClone(owner, repo, branch, undefined, 1, token) }`
  ——把匹配 "Remote branch not found"/"not found" 的 clone 失败映射成现有的 `GitSpaceIndexError("Unable to resolve owner/repo@branch")`，保持错误契约。
- `commitSha = await resolveLocalRef(dir, branch)`。
- `listFiles` → 过滤（复用 `shouldReadGitEntry`/`isIndexableGitEntry`）→ markdown 用 `readFile`（文本）、其余用 `readFileBuffer().toString("base64")`（`encoding: "base64"`）——形态与 `readPublicGithubRepo` 一致。
- `finally { await cache.cleanup() }`。
- 把公共主体抽成 `readViaClone(access, backing, options, token?)`，公开/私有都委托；commitSha 来源不同（公开用现有 ls-remote 的 `getLatestCommitSha`，私有用 `resolveLocalRef`）。

**4. REST 路径保持不动（本期有意的边界）**
不改 `readGithubRepoFile`、`readGithubBlobFile`、reader 的 `getLatestCommitSha`、`githubApi()` fetch 辅助。
单文件读取只 1~2 次 REST（被 `GitSpaceContentProvider` 快路径和变更检测在公开/私有都用到）；为读一个文件去 clone 整仓反而更差。

**5. 可选的一行去重**
让 `JolliVaultGitMirror.ts` 从 `GitExec` 引入 `authHeaderArg`，替掉它自己的私有副本（零行为变化）。
若动到镜像测试套件就跳过——完整迁移属于第二阶段。它的 `GIT_MAX_BUFFER=32MB`、Redis 锁、`--mirror`、stdin `spawn` 路径一概不碰。

### 风险与权衡（来自对真实代码/测试的复核）

- **传输字节数（与仓库形态相关的退化）**：带鉴权的 blobful clone 会拉取**整个 tip 工作集**；
  现在私有 REST 路径只下载*被选中*（markdown）的 blob，公开路径也只对选中文件懒取。对以文档为主的后端仓库无所谓
  （往往比 N 次懒取还快）；但对一个大代码库里只有小 `docs/` 子目录的私有 **monorepo** 就是退化
  （`rootPath: "docs"` 的配置说明这种形态确实存在）。**假设：后端仓库以文档为主。** 若出现大型非文档后端，
  第二阶段再加带鉴权的*部分* clone（用 credential-helper 注入鉴权头，让懒取的 `git show` 也能鉴权）。
- **缺失分支的错误映射**——二选一：
  - (a) **先做带鉴权的 `ls-remote`**（与公开路径“先取 sha 再 clone”一致；干净判断分支是否存在，无需解析 stderr）——
    代价是给 `PublicGitHubApi.getLatestCommitSha` 加 `token?` 参数。**推荐**。
  - (b) 先 clone 再 `rev-parse`，把 clone 失败 stderr 映射成 `GitSpaceIndexError`。改动更少，但对 locale/git 版本脆弱。
- **“0 次 REST”的范围**：指*重新索引/读取*路径。变更检测仍经 reader 那个（不变的）`getLatestCommitSha` 每次渲染打约 1 次 REST。

### 测试（改动量比“轻量更新”大，需预留工作量）

- `GitExec`：单测 `authHeaderArg`（`base64("x-access-token:" + t)`）和 `runGit` 的 token 注入顺序（`-c` 在子命令前）。
- `GitSpaceIndexerRepoReader.test.ts`——该文件已在模块级 mock 了 `PublicGitClone`，clone 路径可无网络测试。
  **约 8 个私有路径测试需从 REST 改写到 clone 路径**：批量读、非 markdown 资源、非 base64 blob、空树、“无 commit sha”、“失败的 API 响应”。
  断言 `getOrClone` **带 token** 调用，私有批量读由 `listFiles`/`readFile`/`readFileBuffer`（而非 `fetch`）驱动，二进制用例改为 buffer 派生 base64。
- **把两个 `githubApi` 错误面测试**（502/503，现经 `reader.read()` 触发）**改指到 `reader.readFile()`**：迁移后批量路径不再调用 `githubApi`，
  需移到仍走 REST 的单文件路径，以保住非 404 + `statusText` 回退分支的覆盖率（**仓库强制覆盖率阈值**）。
- 公开的单文件 `readFile` 测试保持 **REST 且无鉴权头不变**；`getLatestCommitSha` 私有测试（REST）保持原样。
- 确认 `validateGitRef` 再导出后现有引用方仍能编译。

### 验证

- 由用户跑后端测试套件（按既定偏好，我不执行 `npm run all` 及其子命令）。重点：
  `GitSpaceIndexer.test.ts`、`GitSpaceIndexerRepoReader.test.ts`，以及 `PublicGitClone`/`PublicGitHubApi` 相关测试。
- 手动冒烟（可选）：对一个私有 GitHub 后端的 space 重新索引，从日志确认不再有 `/git/blobs` 或 `/branches` REST 调用
  （只有 clone + 本地读），且索引出的文档集合与之前基于 REST 的结果一致。

### 净效果

私有批量**读取**：`1 + 1 + N` 次 REST → **0**（变更检测仍约 1 次 REST，不在本期范围）。一个共享的底层 git 封装；公开、单文件、变更检测路径均不变。

---

## Phase 2 — JolliVaultGitMirror 接入 GitExec（完整，含写路径）

**状态**：Phase 1 已完成；Phase 2 进行中。用户选择**完整**范围：把 `JolliVaultGitMirror.ts` 里**所有** git 调用（读、网络、以及 vault 写路径）都迁到共享封装,不只是 `authHeaderArg`。

该文件承载个人 Vault 写路径(`read-tree → hash-object → update-index → write-tree → commit-tree → push` + 本地 CAS `update-ref` + `--mirror` 推送 + stdin 喂入 + 自定义 `GIT_INDEX_FILE`/作者身份 env + Redis 跨副本锁),正确性关乎数据完整性。

**GitExec 增补**
- `runGit` 新增可选 `env?`,按 `{ ...gitExecEnv(), ...options.env }` 合并,让调用方在凭据抑制基底之上叠加 `GIT_INDEX_FILE`/`GIT_AUTHOR_*` 而**不丢失** `NO_CREDENTIAL_PROMPT_ENV`。调用方只传**增量 env**(不再 re-spread `process.env`),以免环境里的 `GIT_ASKPASS` 覆盖掉抑制。
- 新增 `runGitWithStdin(args, stdin, { cwd, env, token?, timeoutMs? })`:基于 `spawn`,喂 stdin,返回 trim 后 stdout,非零/超时抛 `Error & { stderr }`。替代模块内的同名实现,用于 `hash-object --stdin`、`update-index --index-info`。

**JolliVaultGitMirror 改动**
- 删除本地 `authHeaderArg`、`execFileAsync`、`runGitWithStdin`;保留一个委托给 `runGit` 的瘦 `runGitCapture`。
- **所有** git 调用改走 `runGit`/`runGitWithStdin`:clone/fetch/remote-set-url(token 走 `token` 选项)、ls-tree/show/log/rev-parse(读)、写路径(`read-tree`/`update-index`/`write-tree`/`commit-tree`/带 `-c remote.origin.mirror=` 的 `push`/CAS `update-ref`)。
- `gitEnv`/`commitEnv` 改为**增量式**(`process.env` 由 `gitExecEnv()` 提供)。
- 保留本地 `GIT_TIMEOUT_MS`(Redis 锁 TTL 依赖它),各调用传 `maxBuffer: GIT_MAX_BUFFER`(32MB)以保持原有上限(不静默继承 GitExec 的 50MB)。
- 不动:Redis 锁、`--mirror` 语义、`assert*` 校验器、CAS 决策矩阵 `classifyPostPushLocalRef`、错误分类器。

**净效果**:后端两个持久化 git 面的所有调用现在都经同一封装;附带修复:镜像网络 fetch 现在也有了之前缺失的凭据提示抑制(坏 token 时的潜在 hang)。vault commit/push/CAS 逻辑行为不变。

---

## Phase 3 — 用 `GitRepo(dir)` 句柄做操作层统一

**为什么**:Phase 1–2 统一了*执行机制*(`GitExec`),但*git 操作 + 输出解析*(`ls-tree`、`show <ref>:<path>`、`rev-parse`、log 解析)仍在 `PublicGitClone` 与 `JolliVaultGitMirror` 各写一份,还有两套不一致的 ref/path 校验器——以及一个潜在 bug:镜像的 `ls-tree` 带 `-c core.quotePath=false`(CJK 安全),而 `PublicGitClone.listFiles` 没带(CJK 路径静默丢失)。这正是用户指出的"仍然分散"。用户选择 **GitRepo 句柄**形态。

### 分层(目标终态)
1. `GitExec` — 执行机制(已完成)。
2. **`GitRepo`(新)** — 仓库目录上的共享*读/查询操作*。
3. 领域模块 — 只管生命周期(临时 clone+缓存 / 加锁的持久镜像 / `ls-remote`),操作委托给 `GitRepo`。

### `backend/src/util/GitRepo.ts`(新)
`class GitRepo { constructor(dir) }`,本地读操作(无 token,纯本地):
- `lsTree(ref, { recursive?, includeTrees?, pathPrefix? })` → `GitTreeEntry[]`,**始终带 `-c core.quotePath=false`**(在一处修掉 CJK 不一致)。
- `showText`/`showBytes`、`revParse`(抛)/`tryRevParse`(unknown revision → undefined)、`blobShaAt`、`commitMeta`、`log({…})`——共享解析。
- `runText(args, { env? })` 逃生口(供 grep/diff 与写路径的读用)。
- ref 用单一 `validateGitRef`(在 GitExec 里增强:也拒绝 `//` 与前导 `.`,合并镜像更严的 `assertGitRef` 规则);文件路径参数做防选项注入校验。

### 领域文件改动
- `PublicGitClone`:`RepoCloneCache.getOrClone(...)` 返回 **`GitRepo`**(原为目录字符串)。`cloneShallow` 仍做网络 clone,再包成 GitRepo。独立的 `listFiles`/`readFile`/… 改为瘦委托或直接由方法取代。
- `JolliVaultGitMirror`:读操作(`listMirrorFiles`/`readMirrorFile`/`resolveMirrorRef`/`getBlobShaAtRef`/`listMirrorCommits`/`readMirrorCommitMeta`)构造 `new GitRepo(mirrorPath)` 委托。写路径、Redis 锁、`--mirror` clone/fetch/push 保持不变。
- `GitSpaceIndexer.readViaClone`:使用 `getOrClone` 返回的 `GitRepo`。

### 影响面(`getOrClone`/`listFiles`/`readFile` 的调用点)
`getOrClone` 改返回 `GitRepo` 会波及消费它的 agent 工具执行器——`SearchRepoTool`、`GetRepoDiffTool`、`ReadRepoFileTool`、`GetRepoCommitsTool`、`ScanRepoDocsTool`、`BrowseRepoTreeTool`、`ImportRepoDocsTool`(及其测试)——以及 `GitSpaceIndexer`。每处从 `const dir = await getOrClone(); listFiles(dir, ref)` 改为 `const repo = await getOrClone(); repo.lsTree(ref, …)`。约 8 个源文件 + 测试。这是句柄形态的代价,机械但真实。

### 净效果
重复的 git 读操作 + 解析只存在一处;两个持久化 git 面都委托它;CJK `quotePath` 不一致与两套校验器都解决。领域文件收缩为生命周期 + 真正独有的写/网络路径。
