---
type: plan
slug: plan-personal-memory-bank-jolly-breeze-ef13c575
---

# Personal Memory Bank — CLI / VSCode Plugin 端实施 Plan

## Context

本 plan 描述 Memory Bank 云同步在 `cli/` + `vscode/` 两个 workspace 的最终设计。Backend 实现在另一个仓库（`jolli-338/`）。

### 关键决策

| 决策 | 取值 | 原因 |
|---|---|---|
| Vault 物理位置 | `<localFolder>` 本身就是 git working tree | 一个目录承担 FolderStorage source-of-truth + git 仓库两个角色；GitHub 上 vault repo 与本地 1:1 |
| GitHub vault 与 StorageProvider 关系 | 独立 sync 层，不实现 `StorageProvider` | 锁顺序干净；存储接口语义不被污染 |
| AllowList 过滤 | 通过 `.gitignore` 静态过滤（不再运行时 mirror） | 跟 git 模型自然对齐 |
| Token 缓存 | 无 — 每 round 都 `POST /api/mb-sync/credentials` | 移除 cache 失效逻辑；token 用即弃 |
| `alreadyVaultBound=false`(原 `personalSpaceBacking="db"`,b7070569 重命名)首次迁移 | client 端 dump + push，backend 不动 git | 单一迁移驱动方；backend 维持 "issue tokens" 角色 |
| Tier 2 AI merge 调用方 | 只用本地 Anthropic key；没配则跳 Tier 2 直接 Tier 3 | 不强依赖 backend `/api/mb-sync/ai-merge`；用户可控；隐私 |
| `JolliPushService` 处置 | 保留 | "手动推 summary 到 Jolli Space" 与 "Memory Bank 云同步" 是两件事 |
| 状态栏 transient offline 视觉 | 不打扰（中性 `Jolli Memory`） | 网络瞬断不该看起来像签退；只有终态失败才报警 |

### 命名 & Logging

- **`jollimemory`** — 产品名；orphan branch prefix
- **`@jolli.ai/cli`** — CLI 包名
- **`jollimemory-vscode`** — VS Code 扩展 `package.json` `name`
- 新模块统一用 `cli/src/Logger.ts` 的 `createLogger("Sync:Engine")` / `"Sync:Vault"` / `"Sync:Mirror"` / `"Sync:Conflict"` 等 `Sync:*` 前缀

---

## 1. 架构总览

### 1.1 数据流向

```
FolderStorage 写盘 ───▶ <localFolder>/...  (本地 source-of-truth)
                              │
                              │ SyncEngine.runRound
                              ▼
                        git add + commit + push
                              │
                              ▼
                  GitHub private vault repo  (云端镜像)
                              │
                              │ 其它设备 pull
                              ▼
                        另一台机器的 <localFolder>
```

Sync engine 不做 "复制 / mirror"。`<localFolder>` 既是用户的 Memory Bank 文件夹，也是 git working tree —— FolderStorage 写到这里，sync engine 直接 `git add --all` + `commit` + `push`。

### 1.2 物理布局

```
<localFolder>/                              ← git working tree（默认 ~/Documents/jolli/，可配）
├── .git/                                   ← 唯一的 git 仓库
├── .gitignore                              ← 由引擎生成
├── <repoFolderName1>/
│   ├── .jolli/                             ← per-repo 聚合 (FolderStorage hidden JSON)
│   │   ├── summaries/<hash>.json
│   │   ├── transcripts/<hash>.json         ← AI 会话原文 (Settings.syncTranscripts 控制 *本设备* 是否上传，见 §2.5)
│   │   ├── manifest.json
│   │   ├── index.json
│   │   ├── branches.json
│   │   ├── catalog.json
│   │   └── shadow-status.json
│   ├── <branch-1>/<slug>-<hash8>.md
│   └── <branch-2>/<slug>-<hash8>.md
└── <repoFolderName2>/...
```

- `<localFolder>` 默认 `~/Documents/jolli/`，由用户 config 覆盖
- 每个源 repo 自己一个 `<repoFolderName>/` 子目录，里面所有 hidden + visible 文件都属于该 repo
- 没有 `<localFolder>` 顶层聚合目录 —— 所有聚合 JSON 都在 `<repo>/.jolli/` 下
- `<localFolder>/.jolli/repos.json` **例外**：仅在多源 repo 出现 slug 冲突时由 `RepoMapping` 创建。常规单源用户该文件不存在

### 1.3 不变量

- 一个用户 → 一个 GitHub private repo → 一个本地 working tree
- Multi-source-repo 以 `<localFolder>/<repoFolderName>/...` 子目录形式共存，git tracks 整棵树
- Vault repo 上的 layout 与 `<localFolder>` 1:1 镜像
- Token 永不落盘，永不进 argv —— 通过 `GIT_ASKPASS` env 传给 git 子进程
- 一切写操作可恢复 —— S3 backup + daily cron + reconciler
- 用户运行时 0 感知 git —— UI 文案不出现 git / repo / commit 字样

---

## 2. Sync Round 流程

`SyncEngine.runRound(opts)` 是唯一公开入口。流程：

```
1. acquireSyncLock({ timeoutMs: 10_000 })            ← fail-fast 时返回 syncing 状态
2. checkGitInstalled() → 失败 emit offline + lastError.code="git_missing"
3. mintCredentials():
     - 每 round 都打 POST /api/mb-sync/credentials
     - 423 vault_locked → backoff schedule [1m, 3m, 5m] 重试 → 全失败 → code="vault_locked"
     - 401/auth → code="mint_failed"
     - 网络 → code="network"（UI 静默）
4. ensureGitTree(<localFolder>):
     - 不存在 → mkdir + git init + git remote add origin + git fetch
     - 存在无 .git → git init + git remote add origin (or set-url) + git fetch
     - 已是 git repo → git fetch origin
   失败按 §2.2 分类映射
5. 若 creds.alreadyVaultBound === false(原 `creds.personalSpaceBacking === "db"`):
     a. backend.getLegacyContent()
     b. 把 docs 写进 <localFolder>/legacy/<...>
     c. commit "[jolli-mb] migrate: N items from legacy space" + push
     d. backend.completeMigration()（idempotent，失败留下轮重试）
6. Auto-reconcile dirty working tree:
     若 git status --porcelain 非空 → stageAll + commit "[jolli-mb] reconcile: user-modified vault entries"
     （Memory Bank 允许用户手动改，pullRebase 不能在脏树上跑）
7. pullRebase:
     - 有冲突 → ConflictResolver（Tier 1.5 aggregate auto-merge → Tier 2 LocalAI → Tier 3 binary pick）
     - 全 skip → emit conflicts state、return
8. 解析 repo 映射（slug 冲突时走 RepoMapping.resolveOrAssignFolder）
9. ensureBootstrap:
     - 写 / 更新 <localFolder>/.gitignore（transcripts toggle 控制 `.jolli/transcripts/` 是被 deny 还是 allow）
     - **不**做 `git rm --cached` —— transcripts toggle 是被动开关（见 §2.5），从不主动撤回云端已存在的内容
10. stageAll + commit "[jolli-mb] <op>: ..." + pushWithRetry
      非 FF → pullRebase + retry，最多 3 次
      401/404 → tryRemint（同 round ≤1 次）+ retry
11. backend.notifyPush({ commitSha: HEAD, branch })（fire-and-forget）
12. releaseSyncLock、emit synced
```

### 2.1 `ensureGitTree` 与 first-bind

Backend 创建 vault repo 时**不** `auto_init`，远端是空仓库。客户端：
- 首次 fetch 后 `origin/main` 不存在（refusing to fetch into current branch 类错误兜底）
- 直接 stageAll + commit + push 把 `<localFolder>` 当前内容作为 initial commit 推上去

### 2.2 失败分类

`SyncErrorCode` 联合类型驱动 UI 表现：

| code | 触发场景 | UI 行为 |
|---|---|---|
| `network` | TLS handshake / DNS / 连接超时 / curl 错码 / `git pull --rebase` 网络错 / mint network error | 中性 `Jolli Memory`（**不报警**，下次 poll 自然恢复） |
| `vault_locked` | `/credentials` 4 次连续 423 | 黄底 `$(error) Personal Space busy`（可恢复，让用户知道） |
| `mint_failed` | `/credentials` 401 / 5xx / 其它非网络非锁错误 | 红底 `$(error) Sync failed` |
| `git_missing` | `git` 不在 PATH | 红底 `Sync failed` + tooltip 安装指引 |
| `clone_failed` / `fetch_failed` / `pull_failed` | 上述步骤的非网络 fatal 错 | 红底 `Sync failed` |
| `migration_failed` | db→git 首次迁移过程错误 | 红底 `Sync failed` |
| `sync_failed_after_retries` | clone/fetch/push step retry 用尽 | 红底 `Sync failed` |

具体网络错误识别由 `cli/src/sync/GitVaultClient.ts::isNetworkErrorMessage` 决定（匹配 GnuTLS、handshake failed、TLS reset、Could not resolve host、Connection timed out/refused/reset、early EOF、RPC failed、curl error codes 等）。

### 2.3 重试策略

**Step-level retry**（clone / fetch / push 各自一个独立的 attempt budget，默认 3）

每个 step 内若失败分类为：
- `unauthorized` (401) → `tryRemint`（同 round 最多 1 次）+ rebuild client + 继续循环
- `repoMissing` (404) → 同上（让 backend `ensureGithubRepoExists` 重建 repo）
- `nonFastForward`（仅 push）→ pullRebase + 继续循环
- `network` → 立即返回 `code="network"`，不重试（git CLI 内部已经重试过，再加客户端层意义不大）
- 其它 fatal → 立即返回对应 `code="*_failed"`
- 该 step attempts 用尽 → `code="sync_failed_after_retries"`

**Re-mint 幂等守门**：同 round 内最多 1 次 recovery mint（首次 mint 不算）。第二次再要求 force-remint 直接返回 `sync_failed_after_retries`，不打第二个 `/credentials`。保证：
- backend `ensureGithubRepoExists` 同 round 最多触发一次重建
- 不会出现 `<slug>-2` 重复 repo
- mirror / migration 同 round 也只跑一次，不重复写数据

**Vault_locked 专属 backoff**（不同于 step retry）

`mintCredentials` 收到 423 时按 schedule 重试：

| Attempt | 等待 | 累计 |
|---|---|---|
| 1（initial）| — | 0 |
| 2 | 1 min | 1 min |
| 3 | 3 min | 4 min |
| 4 | 5 min | 9 min |

4 次都 423 → 放弃，返回 `code="vault_locked"`。中途任意一次成功 → 继续 round。每次进 sleep 前 emit `VaultLockedWaitInfo` 给 UI（§2.4）。

### 2.4 锁等待 UI 反馈

`SyncEngineOpts.onLockedWait?` 回调，签名：

```ts
interface VaultLockedWaitInfo {
  readonly attempt: number;       // 1-indexed
  readonly totalAttempts: number; // 4
  readonly nextRetryInMs: number;
  readonly message: string;       // 来自 VaultLockedError
}
```

VSCode `StatusOrchestrator` 把该事件翻译成 `setSyncState("offline", { failed:true, failedCode:"vault_locked", lastError: "<msg> (retry N/M in Xs)" })`，状态栏从 `Syncing…` 立刻翻成 `Personal Space busy`，避免 9 分钟静默。Round 真结束时再被 `result.newState` 覆盖一次。

### 2.5 Transcripts 同步语义（Model 2：被动 per-device 开关）

转录（`.jolli/transcripts/<hash>.json`）包含 AI 会话**原始文本**，敏感度远高于摘要 — 默认 OFF，需用户显式 opt-in。

**Model 2 契约**（v0.99.0+，取代早期"toggle off 自动撤回"语义）：

| 方面 | 行为 |
|---|---|
| `syncTranscripts=true`（本设备） | 此设备**会**把新转录加入 `.gitignore` allow 列表，push 到 personal-space repo |
| `syncTranscripts=false`（本设备） | 此设备**不会**生成新的被 tracked 的转录文件（`.gitignore` deny），但**不会**主动删除云端 / 其他设备上**已经存在**的转录 |
| 跨设备不一致（A=ON, B=OFF） | A 持续上传新转录；B 拉到磁盘但不参与上传；**不打架、不 ping-pong**。两台 sync round 都是稳态 no-op |
| Toggle on → off | 仅当前 round 起 `.gitignore` 切换；**不**做 `git rm --cached`；旧转录留在 git 历史和 peers 磁盘上 |
| Toggle off → on | 仅 `.gitignore` 切换；从此 round 起新转录会被 stage |

**为什么不在 toggle off 时自动撤回**：早期实现 toggle off 触发 `git rm --cached -r '*/.jolli/transcripts/'`，再 push deletion commit。三个问题：

1. **隐私 under-protection（原 I8）** — `git rm --cached` 静默失败时（index lock、permission），bootstrap 只 WARN，下一步 stageAll + push **照样把转录带出去**。用户翻了 OFF 但实际还在泄漏。
2. **Auto-deletion without consent** — 用户翻 OFF 多数想"以后别发"（additive 心智），但代码默默执行"删干净并别发"（subtractive），peers `git pull` 拉到 deletion 后**本地副本被 git 删掉**，**数据不可逆丢失**。
3. **跨设备 ping-pong** — A=ON 持续 push，B=OFF 持续 `git rm --cached` push deletion，A pull 后 FolderStorage 重写并再 push，B 再删……循环。Pre-fix 之所以没人撞上，正是问题 1 的 silent failure 一脚把循环踩死，代价是 OFF 设备的意图根本没生效。

Model 2 把 toggle 重新定义为**纯设备级的"我是否参与上传"开关**。"清空云端"是一个独立的、显式确认的 one-shot 动作（follow-up，见下）。

**Follow-up（不在 v0.99 范围）**：单独的 Purge 命令 / UI 按钮（`jolli memory purge-transcripts --yes` + VS Code "Purge transcripts from cloud" 按钮），点击需要 modal 确认 + 显示影响范围（"will delete N transcripts from cloud and peers — cannot be undone"），是唯一的 retraction 通道。

**Migration（v0.99 升级路径）**：**无**。已经因为 toggle OFF 被自动撤回的老用户不补救（数据已丢，回不来），新行为只对新 toggle 操作生效。Release note 解释语义变化。

---

## 3. Backend 契约

权威设计：[`jolli-1316-aggregate-merge-design.md`](jolli-1316-aggregate-merge-design.md)。本节列 client 关心的接口形态。

### 3.1 Endpoints

5 个，全部走 `jolliApiKey` (`sk-jol-…`) auth + tenant 中间件（跟 `/api/push/jollimemory` 同形）。

| Endpoint | Method | Body / Response | Client 何时调 |
|---|---|---|---|
| `/api/mb-sync/credentials` | POST | `{}` → `{ token, expiresAt, repoFullName, repoCloneUrl, defaultBranch, githubRepoCreated, alreadyVaultBound }` (b7070569: `personalSpaceBacking: "db"\|"git"` → `alreadyVaultBound: boolean`) | 每 round 开头 |
| `/api/mb-sync/notify-push` | POST | `{ commitSha, branch }` → `{}` | 成功 push 后（fire-and-forget） |
| `/api/mb-sync/legacy-content` | GET | → `{ spaceId, spaceSlug, backingType, alreadyMigrated, docs[] }` | first-bind 且 `backing="db"` |
| `/api/mb-sync/complete-migration` | POST | `{}` → `{ alreadyMigrated }` | first-bind 迁移 push 成功后 |
| `/api/mb-sync/ai-merge` | POST | (不实现 — 501) | — |

Status code 语义：
- `200` 正常
- `401` / `403` → `SyncBackendUnauthorizedError`
- `423` (vault_locked) → `VaultLockedError`
- `5xx` / 网络 → `SyncBackendError` 或 `SyncBackendNetworkError`
- `200` non-JSON / 字段缺失 → `SyncBackendError(502)`

### 3.2 db→git 首次迁移

Personal Space 在 v1 之前是 `backing_type = "db"`，docs 落在 PG `docs` 表里。Client 端负责迁移：

```
1. POST /api/mb-sync/credentials → backing="db"
2. git clone (空仓库)
3. GET /api/mb-sync/legacy-content
   - alreadyMigrated=true 或 docs=[] → 直接跳 step 6
4. 把 DB docs 写进 <localFolder>/legacy/<sanitized-path>/<slug>.<ext>
   - docType==="folder" 跳过
   - content-type 决定后缀（markdown→.md，json→.json，其它→.md fallback）
   - 与本地 4 个 aggregate file 冲突 → 走 Tier 1.5 aggregate merge
5. stageAll + commit "[jolli-mb] migrate: N items from legacy space" + push
6. POST /api/mb-sync/complete-migration
   - 失败非 fatal，下轮 round 仍 backing="db" → idempotent 重跑
```

Idempotent：`getLegacyContent` 在 `alreadyMigrated=true` 时返回空 docs；`applyLegacyContent` 按 path 覆盖（同 path 同内容 = 同 blob = 零 diff）；`completeMigration` 后端也 idempotent。

### 3.3 Personal Space 锁（vault_locked）

Backend 在每次 `/credentials` 时按 personal space 加 acquire 锁；`/notify-push` 时 release。锁主由 `jolliApiKey` owner 身份隐式确定 —— client **不传** lock token 在 wire 上。

Backend 锁状态对 client 不透明，唯一信号是 `/credentials` 的 HTTP 423 status。

Round 中途崩溃（没来得及 notify-push）由 backend TTL 兜底释放，client 不引入 `/release-lock` 端点。

### 3.4 4 个 Aggregate file client-side merge

Memory Bank 的 4 个 aggregate JSON（per-repo `<repo>/.jolli/{manifest,index,branches,catalog}.json`）行交错的内容不可能干净 git auto-merge。在 pullRebase 出冲突时由 `ConflictResolver` 的 **Tier 1.5** 自动按 schema 合并 —— 详见 [`jolli-1316-aggregate-merge-design.md`](jolli-1316-aggregate-merge-design.md) §3。

| File | 主键 | Tiebreak |
|---|---|---|
| `manifest.json` | `fileId` | newer `source.generatedAt` wins |
| `index.json` | `commitHash` | 2×2 表（parentCommitHash null vs non-null × generatedAt） |
| `branches.json` | `branch` | 任意一边 |
| `catalog.json` | `commitHash` | 任意一边 |
| `summaries/<hash>.json` | 文件名即主键 | content-addressed，git default merge 足够 |

`canonicalBranchFolder(branch)` 算法跟 backend 实现对齐（NFKD + lowercase + `[^a-z0-9-]+` → `-` + collapse + trim）。

---

## 4. 模块 map

新代码全部放在 `cli/src/sync/`，esbuild 自动 inline 进 `dist/Cli.js` + `vscode/dist/Extension.js`。VS Code-only 的 UI 胶水放 `vscode/src/sync/`。

| 文件 | 职责 |
|---|---|
| [cli/src/sync/SyncTypes.ts](cli/src/sync/SyncTypes.ts) | 纯 type 模块：`RepoIdentity` / `GitCredentials` / `LegacyDoc` / `LegacyContentResponse` / `SyncState` / `SyncErrorCode` / `SyncRoundResult` / `SyncRoundOptions` / `VaultLockedWaitInfo` / `ConflictRecord` |
| [cli/src/sync/RepoIdentity.ts](cli/src/sync/RepoIdentity.ts) | 算源 repo 身份 + slug。`computeRepoIdentity(projectPath)` / `computeRepoFolderName(identity)` / `computeFallbackHashSuffix(repoIdentity)` / `encodeBranchFolderName(branch)` / `decodeBranchFolderName(folder)` |
| [cli/src/sync/SyncStateStore.ts](cli/src/sync/SyncStateStore.ts) | `~/.jolli/jollimemory/sync-state.json` 的读写。多用户 `Record<userSlug, SyncStateFile>` |
| [cli/src/sync/SyncLock.ts](cli/src/sync/SyncLock.ts) | `~/.jolli/jollimemory/sync.lock` PID + mtime 双因素锁（5 min stale 阈值，10 s acquire timeout，60 s mtime refresh） |
| [cli/src/sync/BackendClient.ts](cli/src/sync/BackendClient.ts) | 5 个 `/api/mb-sync/*` 端点 client。错误分类：`SyncBackendError` / `SyncBackendUnauthorizedError` / `VaultLockedError` / `SyncBackendNetworkError` |
| [cli/src/sync/GitAskpass.ts](cli/src/sync/GitAskpass.ts) | 生成 askpass shell/cmd 脚本到 `~/.jolli/jollimemory/askpass/`，通过 `GIT_ASKPASS` + env var 喂 token 给 git 子进程，永不暴露在 argv |
| [cli/src/sync/GitVaultClient.ts](cli/src/sync/GitVaultClient.ts) | git CLI 封装：`init` / `clone` / `fetch` / `pullRebase` / `stageAll` / `commit` / `push` / `currentHead` / `currentBranch` / `hasUncommittedChanges` / `readIndexStage` / `checkoutOurs/Theirs` / `rebaseContinue/Abort` / `hasUnmergedPaths`。导出 `isNetworkErrorMessage` / `isRepoMissingMessage` / `injectGithubAppUsername` |
| [cli/src/sync/ConflictResolver.ts](cli/src/sync/ConflictResolver.ts) | 三层冲突金字塔：Tier 1.5 aggregate auto-merge → Tier 2 `LocalAiMergeProvider` → Tier 3 binary pick（QuickPick/TTY）。`skip` 留 pendingConflicts |
| [cli/src/sync/AggregateMerge.ts](cli/src/sync/AggregateMerge.ts) + `AggregateTypes.ts` | 4 个 pure merge 函数 + 1 个 `canonicalBranchFolder`，对齐 design doc §3 |
| [cli/src/sync/VaultBootstrap.ts](cli/src/sync/VaultBootstrap.ts) | `ensureBootstrap`：写 `<localFolder>/.gitignore`（transcripts toggle 切换 `.jolli/transcripts/` 的 allow/deny）。Model 2 下**不**做 `git rm --cached`（见 §2.5）。`applyLegacyContent`：db→git 迁移时把 `LegacyDoc[]` 写进 `<localFolder>/legacy/<path>/<slug>.<ext>` |
| [cli/src/sync/AllowList.ts](cli/src/sync/AllowList.ts) | 翻译成 `.gitignore` 内容的规则源。允许 `.md` / `.json` / `<repo>/.jolli/**`；transcripts 路径 `<repo>/.jolli/transcripts/` 按 toggle 切换；拒绝 symlink、hidden、二进制文件 |
| [cli/src/sync/RepoMapping.ts](cli/src/sync/RepoMapping.ts) | 多源 repo slug 冲突时的 `<localFolder>/.jolli/repos.json` 元数据。`loadRepoMapping` / `resolveOrAssignFolder` / `saveRepoMapping` / `mergeRepoMapping`（Tier 1.5 hook） |
| [cli/src/sync/LocalAiMergeProvider.ts](cli/src/sync/LocalAiMergeProvider.ts) | Tier 2：用本地 `config.apiKey` 调 Anthropic SDK。Prompt 走源 plan §6 模板，返回 `accept` / `reject`。生产路径之外接 `vitest mock` |
| [cli/src/sync/CommitMessage.ts](cli/src/sync/CommitMessage.ts) | `buildCommitMessage({ op, summary, perFileFlags? })` ↔ `parseCommitMessage(msg)` 双向闭合。8 个 op：`add` / `delete` / `update` / `migrate` / `reconcile` / `aggregate-merge` / `bootstrap` / `merge` |
| [cli/src/sync/SyncEngine.ts](cli/src/sync/SyncEngine.ts) | 核心 orchestrator。`SyncEngineOpts` 接受 backend / `makeVaultClient` / `ai` / `ui` / `onStateChange` / `onLockedWait` / `vaultLockedRetrySchedule` / `maxPushRetries` 等。`runRound(opts)` 是唯一入口，按 §2 流程走 |
| [cli/src/sync/SyncBootstrap.ts](cli/src/sync/SyncBootstrap.ts) | DI 工厂。`buildSyncEngine(opts)` 读 config → 实例化 `BackendClient` / `LocalAiMergeProvider` / `defaultResolveContext` → 装配 `SyncEngine`。dormant 条件：`!config.jolliApiKey` |
| [cli/src/sync/CliConflictUi.ts](cli/src/sync/CliConflictUi.ts) | TTY `ConflictUi`，`viewDiff` 走 `git diff --no-index --color=always`；非 TTY 自动 skip 留 pendingConflicts |
| [cli/src/sync/QueueWorkerSyncBridge.ts](cli/src/sync/QueueWorkerSyncBridge.ts) | `maybeRunSync(cwd, reason)` —— 给 `QueueWorker.runWorker` finally 后调用。错误吞掉、不阻塞 commit |
| [cli/src/util/Backoff.ts](cli/src/util/Backoff.ts) | 抽象的 backoff helper（fixed delay / fixed schedule / exponential） |
| [vscode/src/sync/VsCodeSyncBootstrap.ts](vscode/src/sync/VsCodeSyncBootstrap.ts) | `activateSync(context, statusBar)` + `SyncRuntime` 类，lazy-build orchestrator |
| [vscode/src/sync/StatusOrchestrator.ts](vscode/src/sync/StatusOrchestrator.ts) | 长驻 plugin 的 round 调度 + 状态栏渲染。`buildDetail(result)` 把 `SyncRoundResult` 翻译成 `SyncStatusDetail`（`conflictCount` / `lastError` / `failed` / `failedCode`） |
| [vscode/src/sync/SyncCommands.ts](vscode/src/sync/SyncCommands.ts) | 3 个命令：`jollimemory.syncNow` / `jollimemory.viewSyncConflicts` / `jollimemory.signOutSync` |
| [vscode/src/sync/VsCodeConflictUi.ts](vscode/src/sync/VsCodeConflictUi.ts) | VS Code QuickPick 实现 `ConflictUi` |
| [vscode/src/util/StatusBarManager.ts](vscode/src/util/StatusBarManager.ts) | 5-state 状态栏，详见 §7 |

---

## 5. Hook 集成

`cli/src/hooks/QueueWorker.ts::runWorker` 的 `finally` 之后调 `maybeRunSync(cwd, "post-commit")`：

```ts
// In runWorker() finally:
clearInterval(refreshTimer);
await releaseWorkerLock(cwd);
log.info("=== Queue worker finished ===");
// ↓ 新加
await maybeRunSync(cwd, "post-commit");
```

`QueueWorkerSyncBridge.maybeRunSync` 内部：
- 调 `buildSyncEngine` —— `jolliApiKey` 缺失则 dormant 返回 `null`
- 调 `engine.runRound`，所有错误 catch + log，不向上抛
- chain-spawn（QueueWorker line 281-284）在 `maybeRunSync` 之前判断 —— 队列有积压时优先让下一个 worker 跑队列

**关键不变量**：
- `worker.lock` 在 `maybeRunSync` 之前已经释放。`sync.lock` 与 `worker.lock` 永不同时持有。
- `maybeRunSync` 内部错误吞掉 → backend 挂掉不会让 post-commit hook 失败、不阻塞用户 commit。
- attached 在 `runWorker` 主进程，不起 detached 子进程 —— 避免 200-500 ms 冷启动，日志单一。

---

## 6. 锁顺序与死锁分析

| 锁 | 作用域 | 路径 | 持有方 |
|---|---|---|---|
| `worker.lock` | per-worktree | `<cwd>/.jolli/jollimemory/worker.lock` | `QueueWorker.runWorker` |
| `orphan-write.lock` | per-repo（跨 worktree） | `<git-common-dir>/jollimemory/orphan-write.lock` | `SummaryStore.storeSummary`（毫秒级） |
| `sync.lock` | global per user | `~/.jolli/jollimemory/sync.lock` | `SyncEngine.runRound` |

**获取顺序**（永远自上而下）：
1. Worker 内：`worker.lock` → `orphan-write.lock`（短）→ 释 `orphan-write.lock` → 完成 → 释 `worker.lock`
2. **释完 `worker.lock` 才能 acquire `sync.lock`**（由 `maybeRunSync` 在 finally 之后调用强制保证）

**反例死锁推演**：

- 两个不同 worktree A/B 的 CLI hook 并发：A 持 `worker.lock(A)`、B 持 `worker.lock(B)`，路径不同；都竞 `orphan-write.lock`，按 poll 顺序拿。无环。
- A worker 跑完进 sync 阶段，B worker 同时启动：A 持 `sync.lock`，B 等 `worker.lock(B)` 拿到了开始干活，B 干完释 worker → 等 `sync.lock`。A 释 sync → B 进 sync。无环。
- Plugin watcher tick 在 CLI 正 sync 时触发：watcher 用 `acquireSyncLock({ timeoutMs: 0 })` **fail-fast**（不阻塞），下一个 polling tick 5-60 s 后自动重试。CLI hook 用 10 s budget 阻塞（一次性机会需要等）。

CLI fail-on-budget vs Plugin fail-fast 的不对称是故意的。

---

## 7. UI 状态机 & Settings

### 7.1 状态栏

5 state + 2 derived visual modifier（`failed` + `failedCode`）。

| state | failed | failedCode | 文本 | 背景 |
|---|---|---|---|---|
| `synced` | — | — | `$(check) Jolli Memory` | 无 |
| `syncing` | — | — | `$(sync~spin) Syncing…` | 无 |
| `conflicts` | — | — | `$(warning) N conflicts` | warning |
| `offline` | `false` | — | `Jolli Memory`（中性，**不打扰**） | 无 |
| `offline` | `true` | `vault_locked` | `$(error) Personal Space busy` | warning |
| `offline` | `true` | 其它 | `$(error) Sync failed` | error |
| `legacy` | — | — | `Jolli Memory` / `$(circle-outline) Jolli Memory (disabled)` | 同 0.99.x |

Tooltip：所有 offline 状态都附 `lastError.message`，对 `vault_locked` 加 "retry N/M in Xs"（详 §2.4）。

Transitions：
- `syncing` ←→ `synced` 是稳态循环
- 任意 state → `conflicts` 需要用户操作 → 恢复
- 任意 state → `offline` (network) 静默；下次 poll tick 自动恢复
- 任意 state → `offline` (terminal) 显示 `Sync failed` 或 `Personal Space busy`

### 7.2 Settings UI

[vscode/src/views/SettingsHtmlBuilder.ts](vscode/src/views/SettingsHtmlBuilder.ts) Memory Bank tab 三个独立单元：

```
[ Sync to Personal Space Now ]               ← 手动按钮（始终可用，前提 jolliApiKey 已配置）

☐ Auto-sync to Personal Space                ← 自动定时开关（绑 config.syncEnabled）
  Every (minutes): [ 90 ]                    ← 仅当 auto 打开时显示
  hint: Default 90 minutes (1.5 hours). Range: 90 – 1440 minutes (24 hours).
        Smaller values round up to 90 minutes to limit push frequency.

☐ Include transcripts (raw AI conversation logs)   ← 独立 group, this device only
  hint: Default off. Transcripts can contain pasted code, tokens, or sensitive snippets.
        Turning OFF stops THIS device from uploading new transcripts; it does NOT delete
        transcripts already on the cloud or your other devices. To purge, use the dedicated
        action (follow-up release).

⚠ If <localFolder> is also synced by iCloud/Dropbox/Syncthing, turn Jolli sync off...
```

UI 文案严格不暴露 git / GitHub 字样。

### 7.3 关键命令

| 命令 | 行为 |
|---|---|
| `jollimemory.syncNow` | 调 `runtime.ensureBuilt()` → `orch.syncNow()` |
| `jollimemory.viewSyncConflicts` | 跳转到 sidebar conflicts 视图 |
| `jollimemory.signOutSync` | 信息提示（没有 cache 可清，token 每 round 都 mint） |

CLI: `jolli configure --set syncEnabled=true` / `--set syncPollIntervalSec=...` / `--set syncTranscripts=true`。

---

## 8. 测试策略

### Unit (vitest, 97/96/97/97 coverage)

每个 `cli/src/sync/*.ts` 配 `*.test.ts`：

- `RepoIdentity.test.ts` — Unicode、Windows-illegal chars、6-hex 后缀确定性、branch encode round-trip
- `SyncStateStore.test.ts` — atomic write、损坏 JSON → null、`chmod 0600` (POSIX)
- `SyncLock.test.ts` — fail-fast / blocking / 抢占 / PID-checked release
- `BackendClient.test.ts` — mock `fetch`,覆盖 200/401/423/5xx/network;mint response 含 `alreadyVaultBound`(b7070569: 原 `personalSpaceBacking`);`notifyPush` 用 `{commitSha, branch}` body;`getLegacyContent` 返回 `alreadyMigrated: true` 时 docs[] 为空;auth header 走 `jolliApiKey` + tenant 子域;423 → `VaultLockedError`
- `GitAskpass.test.ts` — 脚本首次写盘 + 幂等、`chmod 0700`、argv 不含 token、env 含 `JOLLI_SYNC_GIT_TOKEN`+`GIT_ASKPASS`
- `GitVaultClient.test.ts` — `git init --bare` fixture，跑通所有 method；`isNetworkErrorMessage` 表驱动 (TLS/DNS/connection/curl errcode/early EOF…)；`isRepoMissingMessage` 表驱动
- `ConflictResolver.test.ts` — Tier 1.5 (aggregate auto-merge) 不下到 Tier 2/3、Tier 2 happy path、4 个 guard 各自失败 → 升 Tier 3、`ai === null` 跳 Tier 2、`skip` 留 pending
- `AggregateMerge.test.ts` — 每个 merge function：empty/empty、dedupe by primary key、tiebreak 各分支；spec 提供的 sample fixture round-trip
- `LocalAiMergeProvider.test.ts` — mock Anthropic SDK，验证 prompt 结构 + response 解析
- `VaultBootstrap.test.ts` — `.gitignore` 内容随 transcripts toggle 切换；Model 2 回归保护：**transcripts off 不调用 `untrackPathGlob(TRANSCRIPTS_GLOB)`**；`applyLegacyContent` 写文件正确（path 映射、markdown/json/folder 分支、idempotent re-apply）
- `RepoMapping.test.ts` — 单源 round 不触发 mapping 创建；多源 slug 冲突 → 第二个 repo 拿到 `<slug>-<hash6>`；`mergeRepoMapping` dedupe by repoIdentity
- `CommitMessage.test.ts` — `buildCommitMessage` ↔ `parseCommitMessage` 双向闭合、所有 op 类型、unknown op → null
- `SyncEngine.test.ts` —
  - happy path（每 round mint，断言 `mintGitCredentials` 调用次数）
  - non-FF retry / lock contended / offline transition
  - `alreadyVaultBound=false`(原 `personalSpaceBacking="db"`)→ 走 firstBind 分支
  - `alreadyMigrated: true` race-condition 路径
  - `completeMigration` 失败时 round 仍 success
  - `push` 返回 `repoMissing` → re-mint 后重试成功
  - `fetch` 404 → re-mint 后 fetch 成功
  - 同 round 二次 re-mint 被守门拦截
  - vault_locked 2 次后第 3 次成功；4 次全 423 → `code="vault_locked"`
  - `onLockedWait` 在 3 次 backoff 前各 fire 一次；callback throw 不阻塞重试
  - GnuTLS handshake → `code="network"`（不报警）
  - pullRebase 非网络 fatal → `code="pull_failed"`（报警）
  - auto-reconcile dirty vault 在 pullRebase 前生效
- `AllowList.test.ts` — `.md` / `.json` / hidden / transcript gating；4 个 aggregate file allow；`.jolli/config.json` deny；`.jolli/summaries/<hex>.json` accept 7-64 hex
- `VsCodeConflictUi.test.ts` — mock `vscode.window` Quick Pick
- `StatusOrchestrator.test.ts` — 每条 transition 被 mocked engine event 触发；`buildDetail` 把 `lastError.code` 翻译成 `failed` + `failedCode`
- `StatusBarManager.test.ts` — 每种 state + detail 组合的 text / bg；`vault_locked` 是 warning bg 而非 error bg

### Integration / Acceptance (`cli/test/sync-acceptance/`, 真 git, mocked backend)

| # | 场景 |
|---|---|
| 1 | First opt-in (backing=git)：mint → init → push → status=synced；幂等二跑无 commit |
| 2 | 多设备：Device A push, Device B polling tick 内 pull 到 |
| 3 | Tier 2 AI merge happy path (mock Anthropic) |
| 4 | Tier 3 binary pick (Use theirs) |
| 5 | Re-stage 幂等 |
| 6 | `.gitignore` 兜底 — `.exe` / `.DS_Store` 不进 git |
| 7 | Offline → reconnect — `mintGitCredentials` 失败时 status=offline、恢复时自动 push |
| 8 | 跨设备 race — 两端同时 push、非 FF → rebase → push 成功 |
| 9 | Hidden / symlink — symlink 自动 reject |
| 10 | CLI without plugin — headless shell 触发 sync round |
| 11 | db→git first-bind — clone empty → getLegacyContent → applyLegacyContent → commit `[jolli-mb] migrate: N items` → push → completeMigration → 下轮 backing=git 走 steady-state |
| 12 | Aggregate Tier 1.5 merge — 两 vault 各自改同一 `manifest.json` 不同条目 → rebase → 自动合并 → 不走 Tier 2/3 |
| 13 | db→git race — Device A 完成迁移、Device B 同时进 firstBind → B 看到 `alreadyMigrated: true` → 不重复 push → 走 steady-state |
| 14 | completeMigration 失败重试 — push 成功、`POST /complete-migration` 5xx → round success → 下一轮 backing=db 再 idempotent 重跑 |
| 15 | Vault_locked 重试 — mock backend 前 3 次 423、第 4 次 200 → round 最终 synced |
| 16 | Vault_locked budget exhausted — 4 次全 423 → state=offline、`lastError.code="vault_locked"` |
| 17 | 网络错误归 silent — pullRebase 抛 GnuTLS handshake → state=offline、`lastError.code="network"`、UI 不报警 |
| 18 | Auto-reconcile — vault 有未 stage 的 user 编辑 → 引擎自动 commit "reconcile" → pullRebase 不被脏树挡 |
| 19 | Transcripts toggle 在 Model 2 下不打架 — A=ON 持续 push 新转录，B=OFF 拉到磁盘但**不** push deletion；多轮稳态，无 ping-pong；A 累积量、B 静默接收（见 §2.5） |

Acceptance suite 不依赖真 GitHub。CI 1-2 分钟跑完。Provisioning（真创建 GitHub repo）+ 真 db→git flip 只在 release 前手动 QA 一次。

---

## 9. 风险与缓解

| 风险 | 概率 | 影响 | Mitigation |
|---|---|---|---|
| `git` 不在 PATH（极少数 Windows / 精简容器） | 低 | 中 | `checkGitInstalled` 启动检测；offline + 安装指引 tooltip；本地 commit 继续走 orphan branch（旧路径），sync 队列等 git 装好就 drain |
| 用户的 `<localFolder>` 同时被 iCloud / Dropbox / Syncthing 同步 → 双 sync 撕扯 | 中 | 中 | Settings 静态 warning banner；不做主动检测（误报代价高） |
| Plugin 长驻 + CLI hook 并发 sync | 中 | 低 | `sync.lock` fail-fast 对 plugin、10 s budget 对 CLI；不会丢 commit |
| WSL GnuTLS handshake 频繁失败 | 中（WSL2 用户） | 低 | 归类为 `network` → UI 静默；下轮自然重试；Settings hint 提示切 openssl backend |
| `<localFolder>` 被 git rebase 中断留下 `.git/rebase-merge/` 状态 | 低 | 中 | round 开头检测 + auto-abort；详 §2 step 4 |
| 大型 vault (>1 GB) 单次 push 超时 | 低 | 低 | git 自身分块 + Installation Token 1h TTL，token 过期 401 走 §2.3 step retry + re-mint |

---

## 10. 参考

- **权威 backend 契约**：[`jolli-1316-aggregate-merge-design.md`](jolli-1316-aggregate-merge-design.md) — §3 aggregate merge spec、§5 backend validation、§8 db→git 首次迁移
- Backend 实际实现：[`jolli-338/backend/src/router/MemoryBankSyncRouter.ts`](../../jolli-338/backend/src/router/MemoryBankSyncRouter.ts) — 5 个路由
- Backend provisioning：[`jolli-338/backend/src/services/JolliVaultProvisioningService.ts`](../../jolli-338/backend/src/services/JolliVaultProvisioningService.ts) — `ensureGithubRepoExists` 幂等创建
- 项目结构：[CLAUDE.md](CLAUDE.md)
- 关键现有代码：
  - [cli/src/core/FolderStorage.ts](cli/src/core/FolderStorage.ts) — Memory Bank 文件布局 source-of-truth
  - [cli/src/core/StorageProvider.ts](cli/src/core/StorageProvider.ts) — 不修改
  - [cli/src/core/LockPrimitives.ts](cli/src/core/LockPrimitives.ts) — 共享 lock helper
  - [cli/src/hooks/QueueWorker.ts](cli/src/hooks/QueueWorker.ts) — `runWorker()` finally 后挂 sync bridge
  - [vscode/src/views/SettingsHtmlBuilder.ts](vscode/src/views/SettingsHtmlBuilder.ts) — Settings tab 注入点