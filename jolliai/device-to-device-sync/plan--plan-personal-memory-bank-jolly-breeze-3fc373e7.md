---
type: plan
slug: plan-personal-memory-bank-jolly-breeze-3fc373e7
---

# Personal Memory Bank — CLI / VSCode Plugin 端实施 Plan

## Context

这份 plan 把两份上游设计文档拆解到 CLI + VS Code Plugin 端的可执行 PR。**架构不再讨论**：

- **主干**：[`vscode-plugin-memory-bank-final-plan.md`](vscode-plugin-memory-bank-final-plan.md) — 1 user = 1 GitHub repo (`github.com/jolli-vaults/<user-slug>`)、plugin shell out `git` CLI、`GIT_ASKPASS` 喂 Installation Token、冲突金字塔 Tier 1/2/3、复用 `spaces` + `space_content_backings` schema。
- **流程**：[`vscode-plugin-memory-bank-sync-flow-en.md`](vscode-plugin-memory-bank-sync-flow-en.md) — sync round 时序、三层 fetch (`notify-push` + webhook + reconciler)、token 1h TTL。**注**：源 plan §7/§11 的"`expiresAt - 5min` 跨 round cache"已被 §0.6 替代为"每 round 都 mint"。

本 plan 范围 = 仓库 `/home/foste/jolli/jolliai` 里 `cli/` + `vscode/` 两个 workspace 的客户端落地。Backend mint endpoint / provisioning / mirror 在另一份 PR 里做。

**已 align 的客户端选择**：

| 决策 | 取值 | 原因 |
|---|---|---|
| GitHub vault 与 StorageProvider 关系 | **独立 sync 层**，不实现 `StorageProvider`、不入 `StorageFactory` | 锁顺序干净（`orphan-write.lock` 永不与网络 I/O 重叠），存储接口语义不被污染 |
| vault clone 物理位置 vs `<localFolder>` | **vault clone 独立**在 `~/.jolli/vaults/<user-slug>/`，`<localFolder>` (= 0.99.x FolderStorage 目标) **保持现状不动**。但 **vault 内部布局 100% 按源 plan §2.2**（`<repoFolderName>/<branchFolderName>/...`、`.transcripts/` 在 vault 根、`.gitignore` 内容固定） | 0.99.x 用户零冲击、PR revert 性强；同时 GitHub 上看到的目录结构跟源 plan 严格一致；本地 KB 文件用户视角不变。**注意**：这是相对源 plan §2.3 的偏差（源 plan 让 `<localFolder>` 自身就是 git working tree）；选这条路是为了避免 0.99.x → 1.x 大规模本地目录迁移 |
| Tier 2 AI merge 调用方 | **只用本地 Anthropic key**（`config.apiKey`）；没有本地 key → 跳 Tier 2 直接 Tier 3 | 不强依赖 backend `/api/mb-sync/ai-merge`；用户可控；隐私 |
| `JolliPushService` 处置 | **保留，不删** | 「手动推 summary 到 Jolli Space」与「全量自动 sync 到 GitHub vault」是两种不同的产品功能；`BindingChooser*` 同理保留 |
| Vault 镜像策略 | **每次 sync round 都跑一次 mirror**（不是首次 setup 一次性） | mirror 是幂等 rsync 行为，git status 干净时不 commit；自然处理 FolderStorage 后续写入 |

**syncEnabled 默认值**：v1 阶段保守 **opt-in（默认 off）**，存量用户零影响；新装用户在 Settings UI 看到 toggle，自行开启。

**版本号建议**：sync engine 是新大功能 + 引入新顶层目录 `~/.jolli/vaults/`，建议 ship 为 **1.0.0**（不是 0.99.x patch）。release/0.99.x 长寿分支留给老路径 hotfix。

**Logging convention**：新模块统一用 `cli/src/Logger.ts` 的 `createLogger("Sync:Engine")` / `createLogger("Sync:Vault")` / `createLogger("Sync:Mirror")` / `createLogger("Sync:Conflict")` 等 `Sync:*` 前缀，便于过滤。

---

## 0.5 Backend 契约更新（JOLLI-1316, 2026-05-18）

Backend 的 `jolli-1316-aggregate-merge-design.md` 在 2026-05-18 锁定了两点关键设计，**client 必须配合**：

### A. db → git 首次迁移（§8 of design doc）

Personal Space 在 v1 之前是 `backing_type = "db"`，docs 落在 PG `docs` 表里。第一次 sync 时 client 负责把 DB 内容 dump 出来、merge 到本地、push 到 git，然后通知 backend flip 成 `git`。Backend 自己 **不做** 任何 git 操作；plugin/CLI 是唯一的迁移驱动方。

流程（plugin 视角，逐步对应 `MemoryBankSyncRouter.ts`）：

```
1. POST /api/mb-sync/credentials                  → 拿到 token + repoCloneUrl + personalSpaceBacking
   personalSpaceBacking === "git" ──▶ go to 7（steady-state）
   personalSpaceBacking === "db"  ──▶ continue
2. git clone (空仓库)
3. GET /api/mb-sync/legacy-content                → 拉 DB docs (idempotent — git-backed 返回空 docs[])
4. 把 DB docs 写进 vault 工作树（详见 §1.VaultMirror.applyLegacyContent）
5. git add + commit `[jolli-mb] migrate: N items from legacy space` + push
6. POST /api/mb-sync/complete-migration            → backend flip backing_type=git (idempotent)
7. (steady-state) git pull/push + POST /api/mb-sync/notify-push
```

**关键不变量**：
- Step 4 必须在 step 7 (notify-push) 之前 — backend mirror 不能在 git-backed 之前拉到内容
- Step 6 失败 client 必须重试（下一轮 round 再 POST 一次；idempotent 保证安全）
- 一切 4xx/5xx 都不能让 `backing_type` 残留在不一致状态：客户端要么完成全链路 (clone → push → complete-migration)，要么完全不动（pre-clone 失败留 backing="db" 给下一轮）

### B. `.jolli/` 4 个 aggregate 文件的 client-side 合并（§3 of design doc）

Memory Bank 的 4 个 aggregate JSON 文件在每台设备本地都有副本，**git rebase 会冲突**（行交错的 JSON 不可能干净 auto-merge）。Backend **不做 merge**，只做 well-formedness 校验。所以 Tier 2 conflict resolution 之前需要插一个 **Tier 1.5：aggregate merge**，按 schema 定义的字段做去重 + tiebreak。

涉及 4 个文件 + 1 个目录：

| File | 主键 | Tiebreak 规则 |
|---|---|---|
| `manifest.json` | `fileId` | newer `source.generatedAt` wins |
| `index.json` | `commitHash` | parentCommitHash 是否 null × generatedAt 的 2×2 表（design doc §3.2） |
| `branches.json` | `branch` | 任意一边（无 tiebreak） |
| `catalog.json` | `commitHash` | 任意一边（无 tiebreak） |
| `summaries/<commitHash>.json` | 文件名即主键 | content-addressed，git default merge 足够 |

Backend 校验：每个文件的 primary key 必须唯一、字段必须 ISO8601 可解析、`branches.json.folder === canonical(branch)` 等（design doc §5）。Client merge 函数必须保证 backend 校验通过。

**关于 `canonical(branch)`**（design doc §9 O1 outstanding）：plugin/CLI/backend 三家需要一致的算法（kebab-case + `/` → `-` + lowercase）。Client 端首先复用现有 `encodeBranchFolderName`（`/` → `^`），但要确认跟 backend 实现一致；如果对不上，spec 优先，调整 client。

### C. 端点契约 vs 原 plan 差异表

| 端点 | 原 plan | 实际 backend（MemoryBankSyncRouter.ts） |
|---|---|---|
| `POST /api/mb-sync/credentials` response | `{ gitUrl, token, expiresAt }` | `{ token, expiresAt, repoFullName, repoCloneUrl, defaultBranch, githubRepoCreated, personalSpaceBacking }` |
| `POST /api/mb-sync/notify-push` body | `{ sha }` | `{ commitSha, branch }`（zod schema 强校验：commitSha 7-40 hex、branch 1-255 char） |
| `GET /api/mb-sync/legacy-content` | 不存在 | **新增** — db→git 首次迁移用 |
| `POST /api/mb-sync/complete-migration` | 不存在 | **新增** — flip backing_type |
| `POST /api/mb-sync/ai-merge` | 计划提供 (Tier 2 backend proxy) | **501 not implemented** — 走本地 Anthropic key 路径（与决策 2 一致） |

Client 端的 `GitCredentials` 类型要扩展，BackendClient 要加两个新 method。

---

## 0.6 Token 生命周期与失败恢复修订（2026-05-19）

**Supersedes**：源 plan `vscode-plugin-memory-bank-sync-flow-en.md` §7 (Phase 5 Token Renewal)、§11 invariant "Token TTL ≤ 1h | GitHub hard limit + cache until `expiresAt - 5min`"、本文件 §1 `TokenCache.ts` 模块描述、§3 `runRound` step 3。

### 起因

老设计在长驻 VS Code 进程里跨 round 复用 `expiresAt - 5min` 内的 Installation Token。生产场景命中如下 bug：

1. 用户首次 sync — backend `ensureGithubRepoExists` 建 repo + 发 token，client cache 起来。
2. 用户手动删除 GitHub repo + 把 DB `space.backing_type` 改回 `db`（测试 / 灾后恢复）。
3. 用户 1 小时内手动 "Sync now"。
4. Engine `ensureCredentials` 命中 cache → **不打 `/credentials`** → 用旧 token 直接 `git fetch` / `git push` → GitHub 404。
5. `GitVaultClient.push()` 只识别 401，不识别 404 → 走 "非 FF 且非 401" 分支 → engine `report("offline")`，**backend 完全不知道 repo 被删了**，下一轮还是同样结局。

### 决策

**1. 拿掉跨 round token cache**：`SyncEngine` 每轮 round 开头都调 `BackendClient.mintGitCredentials()`。token 只在 round 内通过局部变量 `creds` 传递，进程退出 / round 结束即丢。

理由：
- backend `/credentials` → `ensureGithubRepoExists` 自身**幂等**（[jolli-338/backend/src/services/JolliVaultProvisioningService.ts:131-184](../jolli-338/backend/src/services/JolliVaultProvisioningService.ts) `GET <org>/<slug>` → 200 短路 / 404 → POST 同名重建 / 422 race re-check），多次 mint 只命中 GET 短路，不会创建 `<slug>-2`。
- backend RTT cost：默认 90min poll，一天十几次，可忽略。
- 不需要 cache 失效逻辑（无 ttl 边界、无 sign-out clear 钩子、无 401/404 invalidate），代码面骤减。
- 对应源 plan §11 invariant "token never leaves plugin process memory" 反而更强（token 一用即弃）。

**2. 失败按类型分类 + step-level 重试**

`GitVaultClient.push()` 失败结果加 `repoMissing: boolean`（导出 `isRepoMissingMessage` helper 匹配 `remote: Repository not found` / `repository '...' not found` / `404` on git transport）。

`SyncEngine` 对 `clone` / `fetch` / `push` 三步各自最多 3 次尝试，分类处理：

| 失败码 | 恢复动作 |
|---|---|
| `repoMissing`（404） | 调一次 `mintGitCredentials()`（受同 round 上限守门）→ rebuild client → 继续循环 |
| `unauthorized`（401） | 同上 |
| `nonFastForward`（仅 push） | `pullRebase()` → 继续循环 |
| 其他 | 立即终止该步 |

**3. round 内 re-mint 幂等上限**

`mintedThisRound: number` 计数器，**round 起手的初次 mint 不计；之后的恢复性 re-mint 最多 1 次**。第二次 force-remint 直接返回 `sync_failed_after_retries`，不打第二个 `/credentials`。这条守门保证：

- 不会因为 fetch 404 → push 404 在同一 round 内连续打两次 backend `/credentials`；
- 后端 `ensureGithubRepoExists` 每轮至多触发 1 次重建，**不会重复建 private repo**；
- 同一 round 内 mirror / migration 都是 idempotent，不会重复写数据。

**4. UI surfacing**

`SyncRoundResult` 加 `lastError?: { code: string; message: string }`。`code = "sync_failed_after_retries"` 时，VS Code 状态栏 text 显示 `Sync failed`（错误背景），其他 offline 原因（network / mint_failed）保持 `Offline`。tooltip 始终透出 `lastError.message`。

### 客户端代码影响

- 删除 `cli/src/sync/TokenCache.ts` + `TokenCache.test.ts`。
- `SyncEngine.ensureCredentials` → 改为局部 `mintCredentials`，每 round 起手必调一次；新增 `tryRemint`（同 round 仅 1 次）。
- `SyncEngine` 现有 401 重试路径（旧版本在 `doRound` 里独立写）并入步级循环，统一恢复点。
- `vscode/src/sync/SyncCommands.ts` `jollimemory.signOutSync` 命令：原本调 `clearCachedCredentials()`，新设计下没有持久 cache 可清，退化为信息提示（"Token is minted per sync round; nothing to clear"）。

### Test 影响

- 删 `TokenCache.test.ts`。
- `SyncEngine.test.ts` 新增：每 round mint 一次 + 同 round re-mint 受守门 + step-level 重试上限 + `sync_failed_after_retries` 出现在 `lastError`。
- `GitVaultClient.test.ts` 新增：`push` 404 stderr → `repoMissing: true`、`isRepoMissingMessage` 单测。
- `SyncCommands.test.ts` 更新：sign-out 不再断言 `clearCachedCredentials`。

---

## 0.8 Personal Space 锁契约（2026-05-19）

**合约**(backend 驱动,client 仅看 HTTP 状态码):

```
1. POST /api/mb-sync/credentials
   → 200  { token, repoFullName, ... }       ← 跟 §0.6 后的返回体一致,无锁字段
   → 423  { error: "vault_locked" }          ← 另一设备正在同步同一 Personal Space
2. git clone/fetch/push to repoFullName using token
3. POST /api/mb-sync/notify-push  body: { commitSha, branch }
   → backend ingest + 释放锁
```

### 设计要点

- **锁按 Personal Space 隔离**,backend 以 `jolliApiKey` 的 owner 身份作为锁主。客户端不需要传 lock token —— 锁主一一映射到 API key holder。
- `/credentials` 是 acquire(隐式)、`/notify-push` 是 release(隐式)。两个接口里**都没有** `lockOwnerToken` / `lockTtlSeconds` 字段,**完全透明**。
- 锁 TTL 由 backend 自己维护,兜底"round 中途崩溃没来得及 notify-push"的场景 —— client 不参与 TTL 计算或 renew。

### 客户端实现

**1. `BackendClient`**

- 新增 `VaultLockedError extends SyncBackendError`(status=423)。
- `request()` 统一拦截层在拿到 status 423 时 throw `VaultLockedError`。其它 4xx/5xx 沿用原路径。
- `mintGitCredentials` / `notifyPush` 的 response/body shape **保持 §0.6 后的样子,不动**(无 lock 字段)。

**2. `SyncEngine.mintFresh` 对 `VaultLockedError` 做按 schedule backoff 重试**

- `VAULT_LOCKED_RETRY_SCHEDULE_MS = [60_000, 180_000, 300_000]` —— 1 min / 3 min / 5 min(3 个 retry 间隔)
- 初次尝试 + 3 次重试 = **4 次尝试**,总预算 **9 分钟**
- 可通过 `SyncEngineOpts.vaultLockedRetrySchedule: readonly number[]` 覆盖(test 传 `[0, 0, 0]` 保留次数但跳过 wall-clock 等待)
- 全失败 → 返回 `{ ok: false, code: "vault_locked", message: "Personal Space is being synced by another device" }`
- doRound 把 `code` 透到 `lastError`,UI 状态栏专门为 `code === "vault_locked"` 渲染 `$(error) Personal Space busy`(warning bg,可恢复)而非红色 `Sync failed`;tooltip 显示完整原因。

**3. `SyncErrorCode` 联合类型** 新增 `"vault_locked"` 成员。

**4. round 中途崩溃** —— client 不做任何额外动作,backend TTL 兜底。**不引入** `/release-lock` 端点。

**5. 同 round 内 re-mint(§0.6 401/404 恢复)** —— 重新 mint 不带额外 lock 复杂度;锁仍归当前 API key holder,backend 在再次 acquire 时把同一 owner 的旧锁覆盖/接续即可(backend 实现细节)。

### 不变式

- **锁状态不暴露给 client**:`GitCredentials` shape 没有 lock 字段,client 唯一信号来源是 HTTP 423 status。
- **`notifyPush` 失败不阻塞 round 结果**:webhook + reconciler 兜底 ingest;锁靠 backend TTL 释放。

### Test 影响

- `BackendClient.test.ts`:`/credentials` 返回 423 → throws `VaultLockedError(status=423)`,`message` 含 "Personal Space"。
- `SyncEngine.test.ts`:
  - mint 前两次 423、第三次成功 → round `synced`,`mintGitCredentials` 调用 3 次。
  - mint 连续 4 次 423(初次 + 3 retries 全 lock) → round `offline` + `lastError.code="vault_locked"`,`mintGitCredentials` 调用 4 次。
  - 两个测试都通过 `(engine as ...).opts.vaultLockedRetrySchedule = [0, 0, 0]` 保留 3 个 retry slot 但跳过 wall-clock 等待,保持 test runtime 在毫秒级。

---

## 0.12 锁等待期间的 UI 进度反馈（2026-05-19）

**起因**：§0.8 把 423 vault_locked 的重试 backoff 调到 1 min / 3 min / 5 min（共 9 分钟），但整个 9 分钟里状态栏一直只显示 `$(sync~spin) Syncing…`。用户根本看不出来引擎在等什么 —— 像挂死了一样。`Syncing…` 这种笼统进度提示对 9 分钟级别的锁等待**不够友好**。

### 决策

引擎在每次收到 423、决定 sleep backoff 之前，emit 一个**进度事件** `VaultLockedWaitInfo`：

```ts
interface VaultLockedWaitInfo {
  readonly attempt: number;       // 1-indexed
  readonly totalAttempts: number; // 4
  readonly nextRetryInMs: number;
  readonly message: string;       // 来自 VaultLockedError
}
```

UI（VS Code 状态栏）订阅事件：把状态栏从 silent `Syncing…` 翻到 `$(error) Personal Space busy`（warning 背景，§0.6+§Sync-failed UX 已有的 vault_locked 视觉）并在 tooltip 里附带 `retry N/4 in Xs`。

### Flow（4 attempts 全 423 的极端情况）

```
T=0s    user clicks Sync Now
        statusBar: $(sync~spin) Syncing…
T=1s    mint → 423 (attempt 1) → onLockedWait fires
        statusBar: $(error) Personal Space busy
                   tooltip: "...retry 2/4 in 60s"
T=61s   mint → 423 (attempt 2) → onLockedWait fires
        statusBar: $(error) Personal Space busy
                   tooltip: "...retry 3/4 in 180s"
T=241s  mint → 423 (attempt 3) → onLockedWait fires
        statusBar: $(error) Personal Space busy
                   tooltip: "...retry 4/4 in 300s"
T=541s  mint → 423 (attempt 4, final) → no onLockedWait, returns vault_locked
        round ends offline + lastError.code=vault_locked
        statusBar (via setSyncState in tick): $(error) Personal Space busy
                                              tooltip: "...Personal Space is being synced by another device"
```

中途任意一次 mint 成功 → 引擎继续后续 fetch/pull/mirror/push → round 最终 `synced` → status bar 自然翻到 `$(check) Jolli Memory`。状态栏从 "busy" → "synced" 的过渡也是有意义的（用户看到锁解了、回到正常）。

### 实现要点

1. **CLI 侧**
   - `cli/src/sync/SyncTypes.ts`: 新增 `VaultLockedWaitInfo` 接口
   - `cli/src/sync/SyncEngine.ts`: `SyncEngineOpts.onLockedWait?: (info) => void`；`mintFresh` 在 backoff sleep 前 fire 一次；callback throw 不阻塞重试（catch+log）
   - `cli/src/sync/SyncBootstrap.ts`: `BootstrapOpts.onLockedWait` 透传给 `SyncEngine` 构造参数

2. **VSCode 侧**
   - `vscode/src/sync/VsCodeSyncBootstrap.ts`: `ensureBuilt` 传入 closure，捕获 `this.statusBar`，回调里 `setSyncState("offline", { failed:true, failedCode:"vault_locked", lastError:"<msg> (retry N/M in Xs)" })`
   - 不需要改 `StatusBarManager` —— vault_locked 的视觉已经在 §0.6 UX update 里加好了
   - **Caveat**：mid-round 直接喊 `setSyncState("offline")` 在 state machine 上"看着像 round 结束了"。实际行为 OK，因为后续 round 真结束时 `tick()` 的 `setState(result.newState, ...)` 会再覆盖一次到最终状态。Status bar 本身不感知 round 生命周期，这种"中转视觉"对它来说是合法操作。

### Test 影响

- `SyncEngine.test.ts`:
  - `onLockedWait` 在 4 次连续 423 时调用 3 次（最后一次终态不 sleep 所以不 emit）
  - 每次调用参数：attempt 递增、totalAttempts=4、message 含 "Personal Space"
  - callback 抛错 → 重试循环不受影响、最终仍返回 vault_locked

---

## 0.11 网络层错误统一归类成 `network`（2026-05-19）

**起因**：用户在 WSL 上看到 `git pull --rebase` 报 `GnuTLS, handshake failed: The TLS connection was non-properly terminated.`，引擎报 `code: "pull_failed"`，状态栏渲染成红色 `$(error) Sync failed`。但这只是 WSL ↔ github.com 的瞬断 TLS 握手，下一 poll tick 几乎必然恢复 —— 没必要打扰用户。同类错误也出现在 fetch / clone / push 路径上，分别报 `fetch_failed` / `clone_failed` / `sync_failed_after_retries`，全部触发红色告警。

跟 §0.6 中 mint 端的 `SyncBackendNetworkError → code: "network"` 已经有先例对应：HTTP 层瞬断走静默 UI。但 git CLI 失败的几条路径之前没有等价处理，本节补齐。

### 决策

新增 `isNetworkErrorMessage` 分类器（`cli/src/sync/GitVaultClient.ts`），覆盖 git stderr 中所有真正"网络/传输层"特征：

- TLS/SSL：`gnutls` / `handshake failed` / `tls connection.*(terminated|reset|closed|aborted)` / `ssl[\s_]?error` / `error: ssl`
- DNS：`could ?n['o]?t resolve host`
- Connection：`failed to connect to` / `connection (timed out|refused|reset|closed)` / `operation timed out` / `network is unreachable`
- 远端断开 / curl 错码：`empty reply from server` / `\bearly eof\b` / `unexpected disconnect while reading sideband packet` / `the remote end hung up unexpectedly` / `rpc failed` / `curl.*(\(56\)|\(28\)|\(35\))`

分类器在 `SyncEngine.classifyGitError` 的优先级：`unauthorized` > `repoMissing` > `network` > `fatal`。auth / repo-missing 信号永远优先（401 页可能也含连接关键字，但需要走 auth recovery；404 同理）。只有这两类都未命中时才考虑 network。

### 路由变更

| 路径 | 之前的 `lastError.code` | 现在的 `lastError.code` |
|---|---|---|
| `fetch` / `clone` 失败 with network signal | `fetch_failed` / `clone_failed`（红色 Sync failed） | **`network`（中性 Jolli Memory，不打扰）** |
| `pullRebase` 失败 with network signal | `pull_failed`（红色） | **`network`** |
| `push` 硬失败 with network signal | `sync_failed_after_retries`（红色） | **`network`** |
| `push` 非 FF 重试期间 inner pullRebase 抛网络错 | `sync_failed_after_retries`（红色） | **`network`** |
| 其它非网络层 fatal（`fatal: bad object HEAD` / `cannot pull with rebase: ... unstaged changes` 等） | 不变 | 不变 |

UI 联动（StatusOrchestrator.buildDetail，§0.6 + 0.7 + UX update）：

- `code === "network"` → `failed` 不设 → 状态栏走"不打扰"分支 → 仍显示 `Jolli Memory`（legacy 中性）
- 其它 terminal code → `failed: true` + 对应视觉

### 设计权衡

**不重试 network 错误本身**：跟 §0.8 的 `vault_locked` 6 × backoff 不同，network 错误**不在客户端重试**。理由：

1. WSL/macOS git CLI 已经做了一层 retry（curl 内部、TLS 握手 retry）。再加客户端层 retry 是重复劳动。
2. Network 错误的恢复时间不可预测（可能秒级，也可能分钟级），固定 schedule 没法适配。
3. 反正下次 poll tick（默认 90 min）或用户手动 Sync Now 会自然重试。

### Lock 释放健壮性留作 follow-up

`releaseIfOwned` 在 WSL 上偶尔留下 lock 文件（rm 没生效），导致接下来 5 分钟内点 Sync Now 都被 `Skipping round — sync.lock held by another process` 挡掉。本节不修，但需要：

- 加诊断日志（rm 真的失败时 log.error 必须可见）
- 或者 round 结束时做"双保险" unlink（force + 兜底检查）

### Test 影响

- `GitVaultClient.test.ts`：新增 `isNetworkErrorMessage` 表驱动测试，覆盖 11 个网络层正例 + 6 个非网络层反例（包括跟 unauthorized/repoMissing 不重叠的边界用例）。
- `SyncEngine.test.ts`：
  - fetch GnuTLS handshake → `code === "network"`（新增）
  - 原"fetch fatal"用例的 message 从 `SSL handshake failed` 改为 `bad object HEAD`，避免被 network 分类器命中
  - pullRebase TLS 错 → `code === "network"`（新增）
  - pullRebase 非网络错（unstaged changes）→ `code === "pull_failed"`（新增对照）
  - push 硬失败 with `Connection timed out` → `code === "network"`（新增）

---

## 0.10 Vault layout 跟本地 Memory Bank 1:1（2026-05-19）

**Supersedes**：源 plan §2.2 把 vault layout 定义为 `<repoFolderName>/<branchFolderName>/<rel>`，其中 `branchFolderName` 被引擎硬编码为 `"main"`。该层级在客户端没有任何 source-of-truth 对应：

| | Layout |
|---|---|
| 本地 FolderStorage | `<localFolder>/<repo>/<src-git-branch>/<file>.md` |
| Vault（修订前） | `<vaultRoot>/<repoFolderName>/main/<src-git-branch>/<file>.md` |
| Vault（修订后，本节） | `<vaultRoot>/<repoFolderName>/<src-git-branch>/<file>.md` |

`main/` 在 GitHub 上对用户造成困惑（"这一层是干什么的？") 且毫无功能（无 vault 分支概念，永远是同一个值），砍掉。

### 客户端代码影响

- `cli/src/sync/RoundContext`：删 `branchFolderName: string` 字段。
- `cli/src/sync/SyncBootstrap.defaultResolveContext`：不再设 `branchFolderName`。`encodeBranchFolderName` 不再被该处使用（仍可能被其它路径用，按需保留导出）。
- `cli/src/sync/VaultMirror`：构造参数 + 字段 + `targetRelativePath` + `removeStaleTargets` 全部砍 `branchFolderName`。layout 变成 `<repoFolderName>/<rel>`（`<rel>` 由本地 FolderStorage 提供，已包含源 git 分支层）。
- `cli/src/sync/SyncEngine`：`VaultMirrorFactory` 签名 + `defaultMirrorFactory` + 两处 mirror 构造（steady-state 路径 + first-bind migration 路径）的 `branchFolderName` 参数全部删除。
- `cli/src/sync/SyncTypes.SyncStateFile`：删 `branchFolderName` 字段。设备本地持久化 JSON 里如果还残留这个字段，read path 静默忽略——type 不再要求它。

### 数据迁移

无客户端自动迁移。用户场景：

1. **手动清理**（接受方案）：用户自己删 GitHub vault repo 上的旧 `<repo>/main/...` + 本地 vault clone `<repo>/main/...`，下一轮 sync 写新 layout。
2. **根治方案**（留作 follow-up）：扩 `VaultMirror.removeStaleTargets` 的 prune 范围 —— 基于 `<vaultRoot>/.jolli/repos.json` known set 自动清扫 vault 顶层所有非 known `<repoFolderName>` 目录。同时一并解决 `00042dc8-jolli/` 类历史 slug 残留 + transcripts toggle 不清旧文件的 bug（"prune 范围太窄"是一类问题）。

### Test 影响

- `VaultMirror.test.ts`：所有路径断言去掉中间的 `"main"` 段（已批量替换）。
- `SyncEngine.test.ts` / `SyncBootstrap.test.ts` / `SyncStateStore.test.ts` / `test/sync-acceptance/_helpers.ts`：`RoundContext` / `SyncStateFile` literal 不再带 `branchFolderName`。

---

## 0.9 自动 reconcile 用户手动修改的 vault（2026-05-19）

**起因**：Memory Bank 在设计上允许用户手动添加 / 删除 / 修改本地内容。但 vault clone（`~/.jolli/vaults/<user>/`）是个普通 git working tree —— 一旦有未 staged 改动（譬如用户 `rm -rf` 了一个旧目录、或上一轮 round 在 mirror 之后崩溃留下未 commit 的 diff），`git pull --rebase` 会报：

```
error: cannot pull with rebase: You have unstaged changes.
```

整轮 round 直接 offline，并且**自我恢复无能**——下次 sync 还是一样卡。

### 修复

在 `doRound` 的 step 3c（fetch 之后、pullRebase 之前）插入 auto-reconcile：

```ts
if (await state.client.hasUncommittedChanges()) {
  log.info("Vault has uncommitted changes — auto-staging before pullRebase");
  await state.client.stageAll();
  await state.client.commit("[jolli-mb] reconcile: user-modified vault entries", ctx.author);
}
```

要点：

- **失败容错**：整个 reconcile 块 try-wrap，里面任何异常只 `log.warn` 不 down-state —— pullRebase 本身仍然是真正的 gate，那才报错给用户。
- **commit message 固定**："[jolli-mb] reconcile: user-modified vault entries"，让 GitHub 历史能看出这条不是引擎主流程产出的 diff。
- **content-addressed mirror 仍是 source-of-truth**：reconcile commit 推上去后，下一轮的 `mirrorFolderToVault` 仍会按 FolderStorage 重写工作树。用户手改的 vault 内容如果跟 FolderStorage 不一致，最终被 mirror 覆盖（这是设计 —— vault 不是另一份 source）。但**用户的删除**（如清掉 `00042dc8-jolli/`）会保留，因为 FolderStorage 本来也不含那些 path，mirror 不会再重新创建。

### `GitVaultClient` 新增

```ts
async hasUncommittedChanges(): Promise<boolean>;
// 实现：`git status --porcelain` 输出非空即 true。
```

### Test

- `GitVaultClient.test.ts`：fresh clone → false；写新文件 → true；删 tracked 文件 → true；stage+commit 后 → false（4 个用例）。
- `SyncEngine.test.ts`：
  - 脏 vault → pre-pullRebase 触发 reconcile commit（断言 commit message 含 "reconcile" 且在 pullRebase 之前发生）。
  - 干净 vault → 不触发 reconcile（断言 commit 只被调用一次 —— 来自后面的 mirror 流程）。
  - reconcile 抛错 → 不 down-state round。

---

## 0.7 Settings UI 重构（2026-05-19）

**Supersedes**：本文件 §11 / VS Code Settings webview 里原本的 "Enable Memory Bank cloud sync" 总开关 + 嵌套子选项布局。

### 起因

原 UI 是单个 `syncEnabled` 总开关 → 打开后才显示子选项（transcripts、间隔、Sync Now 按钮）。问题：

- "Sync to Personal Space Now" 是个**手动一次性动作**，跟"是否定时自动 sync"是两件事，但被强行绑成一个总开关后面，逻辑不清。
- `Include transcripts` 是**内容过滤维度**（要不要把 `.transcripts/` 推到 vault），跟"sync 频率"完全正交，但被塞在同一个 group 里。
- 用户的心智模型是"我要手动推一次"和"我希望它自动定时推" —— 应该是两个独立的可见入口，不该共用一个总开关。

### 决策

**Settings 布局重组成三个独立单元**：

```
[ Sync to Personal Space Now ]               ← 手动按钮（始终可用，前提是 jolliApiKey 已配置）

☐ Auto-sync to Personal Space                ← 自动定时开关（绑 config.syncEnabled）
  Every (minutes): [ 90 ]                    ← 仅当 auto 打开时显示
  hint: Default 90 minutes (1.5 hours). Range: 90 – 1440 minutes (24 hours).
        Smaller values round up to 90 minutes to limit push frequency.

☐ Include transcripts (raw AI conversation logs)   ← 独立 group
  hint: Default off. Transcripts can contain pasted code, tokens, or sensitive snippets.

⚠ If <localFolder> is also synced by iCloud/Dropbox/Syncthing, turn Jolli sync off...
```

### 行为变化

| 维度 | 旧 | 新 |
|---|---|---|
| `syncEnabled` 语义 | 总开关：控制 sync 是否启用 | 只控制**自动 poll**是否启动 |
| 手动 `Sync Now` 前置条件 | 需要 `syncEnabled=true` + `jolliApiKey` | 只需 `jolliApiKey` |
| `VsCodeSyncBootstrap.ensureBuilt` | `!syncEnabled \|\| !jolliApiKey` → dormant | `!jolliApiKey` → dormant（不再卡 syncEnabled） |
| `StatusOrchestrator.start()` poll tick | 总会跑（前提 syncEnabled 已打开） | 仅当 `syncEnabled=true` 才 schedule，否则只有 manual tick |
| `Include transcripts` 可见性 | syncEnabled 打开后才可见 | 始终可见，独立 toggle |

### 客户端代码影响

- `vscode/src/views/SettingsHtmlBuilder.ts`：删除 `syncEnabled` 父 toggle 和 `syncOptions` wrapper，重排成上面三段。
- `vscode/src/views/SettingsScriptBuilder.ts`：删除 "auto-hide `#syncOptions` when syncEnabled=false" 的行为，新增"间隔输入框跟 auto toggle 联动 disable/hide"。
- `vscode/src/sync/VsCodeSyncBootstrap.ts`：`ensureBuilt` 移除 `!config.syncEnabled` 短路；改为只在 `config.syncEnabled === true` 时调用 `orch.start()` 启动 poll，否则 orchestrator 静默存在等 `syncNow()` 被叫到。
- `vscode/src/sync/SyncCommands.ts`：无逻辑变化（`ensureBuilt` 仍是入口；它的 dormant 判定收紧了即可）。
- `cli/src/Types.ts`、`cli/src/commands/ConfigureCommand.ts`：`syncEnabled` 字段名沿用（避免存量 config 迁移），文档 / `--sync-enable` 描述更新成"Auto-sync to Personal Space"。

### Test 影响

- `vscode/src/views/SettingsHtmlBuilder.test.ts`：断言不再包含 "Enable Memory Bank cloud sync" / `id="syncOptions"`；新增断言 Sync Now 按钮独立 + auto toggle 文案。
- `vscode/src/views/SettingsScriptBuilder.test.ts`：断言间隔输入框 visibility 受 auto toggle 控制，不再受 syncEnabled 父 toggle 控制（因为已经合一）。
- `vscode/src/sync/VsCodeSyncBootstrap.test.ts`：dormant 判定改成只看 jolliApiKey；start-polling 单独受 syncEnabled 控制。
- `vscode/src/sync/SyncCommands.test.ts`：syncNow 在 syncEnabled=false 但 jolliApiKey 已配置时也能成功（不再走 dormant 提示）。

---

## 1. 模块 map

新代码全部放在 `cli/src/sync/`，esbuild 自动 inline 进 `dist/Cli.js` + `vscode/dist/Extension.js`（沿用 CLAUDE.md "VS Code extension bundles the CLI" 模式，不引入新 workspace 包）。VS Code-only 的 UI 胶水放 `vscode/src/sync/`。

### `cli/src/sync/SyncTypes.ts` — 纯 type 模块

```ts
export interface RepoIdentity {
  readonly repoIdentity: string;   // normalized git remote URL, or workspace folder basename if no remote
  readonly slug: string;           // slugify(repoName from KBPathResolver.extractRepoName) — source-repo slug, NOT user-slug
}
export interface GitCredentials {
  readonly gitUrl: string;              // mapped from response.repoCloneUrl
  readonly token: string;
  readonly expiresAt: number;
  // From `POST /api/mb-sync/credentials` — JOLLI-1316 §8:
  readonly repoFullName: string;        // "jolli-vaults/<user-slug>"
  readonly defaultBranch: string;       // typically "main"
  readonly githubRepoCreated: boolean;  // true on first call (informational, not branched on)
  readonly personalSpaceBacking: "db" | "git";  // drives first-bind migration path
}

/** Doc dump returned by `GET /api/mb-sync/legacy-content` when backing === "db". */
export interface LegacyDoc {
  readonly id: number;
  readonly jrn: string;
  readonly slug: string;
  readonly path: string;          // hierarchical path under the personal space
  readonly docType: string;
  readonly parentId: number | null;
  readonly content: string;
  readonly contentType: string;   // e.g. "text/markdown", "application/json"
  readonly sortOrder: number;
  readonly createdAt: string;     // ISO8601
  readonly updatedAt: string;     // ISO8601
}
export interface LegacyContentResponse {
  readonly spaceId: number;
  readonly spaceSlug: string;
  readonly backingType: "db" | "git";
  readonly alreadyMigrated: boolean;   // true → docs[] empty, skip write
  readonly docs: ReadonlyArray<LegacyDoc>;
}
export type SyncState = "synced" | "syncing" | "conflicts" | "offline";
export interface SyncStateFile {
  readonly version: 1;
  readonly userSlug: string;            // GitHub repo name = spaces.slug from backend (parsed from gitUrl)
  readonly repoFolderName: string;      // sha256(repoIdentity)[:8] + "-" + slugify(sourceRepoName)
  readonly branchFolderName: string;    // current branch, "/" → "^"
  readonly lastFetchAt?: string;
  readonly lastPushAt?: string;
  readonly lastSyncStatus: SyncState;
  readonly lastError?: { code: string; message: string; at: string };
  readonly pendingConflicts: ReadonlyArray<ConflictRecord>;
  readonly checkoutPath: string;        // 绝对路径：~/.jolli/vaults/<user-slug>/
}
export interface ConflictRecord {
  readonly path: string; readonly tier: 2 | 3; readonly detectedAt: string;
  readonly oursOid?: string; readonly theirsOid?: string; readonly baseOid?: string;
}
export interface SyncRoundResult {
  readonly fetched: boolean; readonly pulled: boolean; readonly pushed: boolean;
  readonly conflicts: ReadonlyArray<ConflictRecord>; readonly newState: SyncState;
}
export interface SyncRoundOptions {
  readonly cwd: string;
  readonly reason: "post-commit" | "poll" | "manual" | "first-bind";
  readonly transcripts: boolean;
}
```

### `cli/src/sync/RepoIdentity.ts`

复用 [cli/src/core/KBPathResolver.ts](cli/src/core/KBPathResolver.ts) 的 `extractRepoName` + `getRemoteUrl`，加 `node:crypto` 算 8-hex 前缀。

```ts
export function computeRepoIdentity(projectPath: string): RepoIdentity;
export function computeRepoFolderName(identity: RepoIdentity): string;  // 8-hex + "-" + slugify(sourceRepoName)
export function encodeBranchFolderName(branch: string): string;         // "/" → "^"
export function decodeBranchFolderName(folder: string): string;
```

**`computeRepoIdentity` fallback 链**（按源 plan §2.2 的"Plugin 计算"列）：

1. `getRemoteUrl(projectPath)` → 归一化（去 `.git` 后缀、去 user-info、统一 scheme/host 小写）
2. 失败（没有 remote）→ workspace folder basename，即 `path.basename(projectPath)`

`KBPathResolver.extractRepoName` 现有的"remote URL basename → main-repo basename → directory name"三层 fallback 直接复用，但需要 verify 其 normalization 满足 sync 需要（特别是 worktree-aware 部分）。

**`slugify(sourceRepoName)`** 规则跟 [common/src/util/SlugUtils.ts](common/src/util/SlugUtils.ts) 的 `slugify` 对齐（NFKD + lowercase + 非 `[a-z0-9-]` → `-` + 合并连续 `-` + 去首尾 `-`），不再 mint 随机后缀（slug 仅作 vault 内部目录名，不进 GitHub repo 命名，无碰撞需求）。

### `cli/src/sync/SyncStateStore.ts`

读写 `~/.jolli/jollimemory/sync-state.json`，atomic write 复用 [cli/src/core/SessionTracker.ts](cli/src/core/SessionTracker.ts) 的 tmp+rename 模式（如未导出，提取到 `cli/src/core/AtomicWrite.ts`）。

```ts
export function getGlobalSyncDir(): string;
export async function loadSyncState(userSlug: string): Promise<SyncStateFile | null>;
export async function saveSyncState(state: SyncStateFile): Promise<void>;
export async function recordConflict(userSlug: string, c: ConflictRecord): Promise<void>;
export async function clearConflict(userSlug: string, path: string): Promise<void>;
```

POSIX 下写入后 `chmod 0600`；Windows 不动 ACL。

### `cli/src/sync/SyncLock.ts`

跟 [cli/src/core/Locks.ts](cli/src/core/Locks.ts) 一模一样的 PID + mtime 模式，但锁文件落在 `~/.jolli/jollimemory/sync.lock`（**global per user**，跨所有 worktree 与 plugin watcher）。

```ts
export const SYNC_LOCK_FILE = "sync.lock";
export const SYNC_LOCK_TIMEOUT_MS = 5 * 60 * 1000;
export async function acquireSyncLock(opts?: { timeoutMs?: number; pollMs?: number }): Promise<boolean>;
export async function releaseSyncLock(): Promise<void>;
export async function refreshSyncLockMtime(): Promise<void>;
export async function isSyncLockHeld(): Promise<boolean>;
```

独立模块的原因：目录解析用 `homedir()`，不是 [Locks.ts:149-175](cli/src/core/Locks.ts#L149-L175) 的 `git --git-common-dir`，复用同一个文件会混淆已经写好的 per-worktree 语义。

### ~~`cli/src/sync/TokenCache.ts` — **纯进程内存**~~ — **DELETED by §0.6**

模块已删除。Token 每 round 都从 backend 现拿，进程级 cache 不再存在。`SyncEngine` 内部用局部变量 `creds: GitCredentials` 在 round 内传递，round 结束即丢。详见 §0.6。

### `cli/src/sync/BackendClient.ts`

参考 [vscode/src/services/JolliPushService.ts](vscode/src/services/JolliPushService.ts) 的 `buildJolliApiHeaders` — 这是 sync 路径的 auth 参照实现。`/api/mb-sync/*` 端点跟 `/api/push/jollimemory` 走**同一套** auth middleware：

- token：`jolliApiKey` (sk-jol-…) 从 `loadConfig()` 拿 (NOT OAuth `authToken`)
- base URL：`parseJolliApiKey(apiKey).u` (tenant 子域；bare `jolli-local.me` 会 403 tenant_resolution_failed)
- headers：`Authorization: Bearer <apiKey>` + `x-tenant-slug` (from URL path) + `x-org-slug` (from keyMeta.o) + `x-jolli-client` + `Content-Type: application/json`

```ts
export class BackendClient {
  // POST /api/mb-sync/credentials
  // 第一次调时 backend 透明 provisioning GitHub repo + space_content_backings 行；
  // 后续调一致返回同一 repo 的 creds。
  async mintGitCredentials(): Promise<GitCredentials>;

  // POST /api/mb-sync/notify-push (fire-and-forget — webhook + reconciler 兜底)
  // Body shape: { commitSha: hex7-40, branch: string }
  async notifyPush(args: { commitSha: string; branch: string }): Promise<void>;

  // GET /api/mb-sync/legacy-content (db → git 迁移)
  // Idempotent — git-backed space 返回 { alreadyMigrated: true, docs: [] }
  async getLegacyContent(): Promise<LegacyContentResponse>;

  // POST /api/mb-sync/complete-migration (db → git flip)
  // Idempotent — git-backed space 返回 { alreadyMigrated: true }
  async completeMigration(): Promise<{ readonly alreadyMigrated: boolean }>;
}
```

**4 个端点**，对应 backend `MemoryBankSyncRouter.ts`。`/api/mb-sync/ai-merge` 后端目前返回 501（Tier 2 backend proxy 暂未实现），client 不调用 — Tier 2 走本地 `LocalAiMergeProvider`，与决策 2 一致。

**Provisioning 不需要独立端点**：第一次调 `mintGitCredentials` 时 backend 的 `ensurePersonalRepoForUser` 自动完成 GitHub repo 创建 + `space_content_backings` upsert + 返回 `personalSpaceBacking="db"`。Client 看到 `"db"` 后走 §0.5.A 的 6 步流程，看到 `"git"` 直接进入 steady-state。

**`repoIdentity` 不进 request body**：backend 通过 `Bearer <jolliApiKey>` + tenant 子域反查用户的 personal space，client 不需要也不应该告诉 backend"我现在在哪个 source repo"。vault 的内部分目录是**纯 client 端布局**（`<repoFolderName>/`），backend 只关心 1 用户 1 GitHub repo，不区分 source repo。

**Notify-push 的 branch 字段**：传 vault working tree 的当前分支（默认 `defaultBranch` from mint response，通常 `"main"`），不是 source repo 的分支。`commitSha` 用 `git rev-parse HEAD` 拿到的 40-hex full SHA。

### `cli/src/sync/GitAskpass.ts`

**env-var 不走 stdin**：git 调起的 askpass 脚本以 argv 收到 `Password for 'https://...': ` 提示，stdin 由 git 占用，唯一可用通道是 env。

```ts
export interface AskpassHandle {
  readonly scriptPath: string;       // ~/.jolli/jollimemory/askpass/git-askpass.sh，0700
  readonly envVar: "JOLLI_SYNC_GIT_TOKEN";
  readonly env: NodeJS.ProcessEnv;   // 已合并好，直接给 spawn options
}
export async function prepareAskpass(token: string): Promise<AskpassHandle>;
```

脚本内容（首次使用时写盘，content-hash 校验后幂等）：

```sh
#!/usr/bin/env sh
printf '%s\n' "$JOLLI_SYNC_GIT_TOKEN"
```

Windows 同时写 `git-askpass.cmd`：

```cmd
@echo off
echo %JOLLI_SYNC_GIT_TOKEN%
```

spawn 时额外塞 `GIT_TERMINAL_PROMPT=0`，让 git 在 askpass 失败时立刻报错而不是退到 TTY。

**Token 不进 argv** — `ps -ef` 看不见；只在 `/proc/<pid>/environ`（uid-gated）。

### `cli/src/sync/GitVaultClient.ts`

所有针对 vault working tree 的 git 调用都过这里，统一注入 askpass env。底层用 [cli/src/core/GitOps.ts:29-57](cli/src/core/GitOps.ts#L29-L57) 的 `execGit` 模式（`execFile`，10 MB buffer，返回 `{stdout, stderr, exitCode}`）。

```ts
export class GitVaultClient {
  constructor(opts: { vaultRoot: string; credentials: GitCredentials });
  async clone(gitUrl: string): Promise<void>;
  async fetch(): Promise<void>;
  async pullRebase(): Promise<PullResult>;
  async stageAll(): Promise<void>;
  async commit(message: string, author: { name: string; email: string }): Promise<string>;
  async push(): Promise<PushResult>;                  // 含 nonFastForward 标志
  async readIndexStage(path: string, stage: 1|2|3): Promise<string|null>;  // git show :N:path
  async checkoutOurs(path: string): Promise<void>;
  async checkoutTheirs(path: string): Promise<void>;
  async rebaseContinue(): Promise<void>;
  async rebaseAbort(): Promise<void>;
  async hasUnmergedPaths(): Promise<ReadonlyArray<{ path: string; stages: ReadonlySet<1|2|3> }>>;
  async currentHead(): Promise<string>;
  async checkGitInstalled(): Promise<{ ok: true; version: string } | { ok: false }>;
}
export interface PullResult { readonly fastForwarded: boolean; readonly conflicted: ReadonlyArray<string>; }
export type PushResult = { readonly ok: true } | { readonly ok: false; readonly nonFastForward: boolean };
```

**关键**：vault working tree 在 `~/.jolli/vaults/<user-slug>/`，**与** 用户可见 `<localFolder>/<repoName>/` **不是同一个目录**，也**不是** [GitOps.ts:268-428](cli/src/core/GitOps.ts#L268-L428) 那条 orphan branch 路径。三者互不冲突。

### `cli/src/sync/ConflictResolver.ts`

Tier 2 + Tier 3 实现。

```ts
export interface ConflictUi {
  promptBinaryPick(path: string, mineOid: string, theirsOid: string):
    Promise<"mine" | "theirs" | "skip" | "viewDiff">;
}
export interface AiMergeProvider { merge(req: AiMergeRequest): Promise<AiMergeResponse>; }
export interface AiMergeRequest {
  readonly path: string; readonly base: string;
  readonly ours: string; readonly theirs: string;
  readonly fileKind: "md" | "json";
}
export interface AiMergeResponse { readonly merged: string; readonly confidence: number; }

export class ConflictResolver {
  constructor(opts: { client: GitVaultClient; ai: AiMergeProvider | null; ui: ConflictUi });
  async resolveAll(paths: ReadonlyArray<string>): Promise<ConflictResolutionReport>;
}
```

**Tier 2 流程**（每个冲突 path）：

1. `base = readIndexStage(p, 1)`、`ours = readIndexStage(p, 2)`、`theirs = readIndexStage(p, 3)`。
2. `ai === null`（用户没配 Anthropic key）→ 直接走 Tier 3。
3. 否则 `ai.merge({ path, base, ours, theirs, fileKind })`。
4. 输出 guard：
   - 不含 `<<<<<<<` / `=======` / `>>>>>>>`
   - 长度 ∈ `[0.5 × max(|ours|, |theirs|), 4 × max(...)]`
   - `fileKind === "json"` → `JSON.parse` 不抛
   - `response.confidence >= 0.6`
5. 通过 → 写文件、`git add <path>`；不通过 → 升 Tier 3。
6. 全部处理完后 `git rebase --continue`（如果所有 path 都 skip 则 `git rebase --abort`）。

**Tier 2 commit message**：rebase --continue 产生的 commit 由 `ConflictResolver` 在调用 `git rebase --continue` 之前用 `git commit --amend -m "..."` 替换 message，内容由 `buildCommitMessage(...)` 生成：

```
[jolli-mb] merge(notes/foo.md): preserved both branches [model=claude-sonnet-4-6]
```

多个文件合并时按源 plan §3 阶段 2 step 6 只发一个总 commit message：

```
[jolli-mb] merge: 3 files via AI
```

per-file detail 写进 commit body（多行），backend mirror 解析 body 拿 per-file flags。

**Tier 3 流程**：

- `ui.promptBinaryPick(path, oursOid, theirsOid)` 返回四选一。
- `mine` → `checkoutOurs` + `git add`；`theirs` → `checkoutTheirs` + `git add`。
- `skip` → 写进 `sync-state.json.pendingConflicts`、`git rebase --abort`、状态置 `conflicts`、等用户下次手动 resolve。
- `viewDiff` → UI 层负责打开 diff 视图，回弹再次 prompt。
- commit message: `[jolli-mb] pick(<path>): mine|theirs`（每个 pick 一个 commit；多文件同 round 时多个 commit 接力）。

**`AiMergeProvider` 实现**（决策 2：本地 key only）：

```ts
// cli/src/sync/LocalAiMergeProvider.ts
export class LocalAiMergeProvider implements AiMergeProvider {
  constructor(private anthropicApiKey: string);
  async merge(req: AiMergeRequest): Promise<AiMergeResponse>;
}
```

构造 `ConflictResolver` 时：`const ai = config.apiKey ? new LocalAiMergeProvider(config.apiKey) : null;`。`ai === null` 时 Tier 2 跳过、Tier 3 直接接管。**不实现 `BackendAiMergeProvider`**。

### `cli/src/sync/VaultMirror.ts` （原 `MigrateService`，改名）

**改名原因**：源 plan §4 用 "migrate" 一词暗示一次性操作；实际语义是「每次 sync round 都跑一次幂等 mirror」—— FolderStorage 后续写入只能靠这条路径进 vault。改名为 `VaultMirror` 让职责更准确。

```ts
export class VaultMirror {
  constructor(deps: {
    vaultClient: GitVaultClient;
    vaultRoot: string;        // ~/.jolli/vaults/<user-slug>/
    folderRoot: string;       // <localFolder>/<repoName>/   (FolderStorage 写入目标)
    repoFolderName: string;   // 8hex-slugify(sourceRepoName)
    branchFolderName: string; // 当前 branch，"/" → "^"
    transcripts: boolean;
  });

  /** 把 folderRoot 的内容增量 mirror 到 vaultRoot/<repoFolder>/<branchFolder>/ 下。
   *  第一次跑 = full copy; 后续跑 = 增量 (按内容 hash 比对, git 自动 diff)。
   *  幂等：内容相同就不写文件，git status 干净就不 commit。 */
  async mirrorFolderToVault(): Promise<{ filesWritten: number; bytes: number; commitMade: boolean }>;

  /** 维护 vault 根的 .gitignore + README.md。每次 round 跑一遍。
   *  .gitignore 内容随 transcripts 设置切换。 */
  async ensureVaultBootstrap(): Promise<void>;

  /** 把 backend `/legacy-content` 返回的 DB docs 写进 vault。
   *  仅在 firstBind 且 `personalSpaceBacking === "db"` 时调用，调一次。
   *  - 把 `LegacyDoc.path` 映射到 vault 内文件路径（详见下方 §5.5 path 映射）
   *  - 跳过 `alreadyMigrated: true` 或 `docs.length === 0`
   *  - 与本地 FolderStorage 内容冲突时按 design doc §3 的 aggregate merge 规则合并（仅对 4 个 aggregate file 适用，普通 markdown 直接落盘）
   *  返回值：实际写入的文件数（用于构造 commit message "[jolli-mb] migrate: N items from legacy space"）。 */
  async applyLegacyContent(response: LegacyContentResponse): Promise<{ filesWritten: number }>;
}
```

**`mirrorFolderToVault` 算法**：

1. 列 `folderRoot` 下所有文件（递归，跳过 `.jolli/` 隐藏子目录 —— 那是 0.99.x FolderStorage 自己的 hidden JSON 层，不进 vault）
2. 过 `AllowList.isAllowedPath`（`.md` / `.json` 进；`.transcripts/*.txt` 视 `syncTranscripts`；symlink reject；任何 `.`-prefix reject）
3. 对每个允许文件，计算目标路径：`<vaultRoot>/<repoFolderName>/<branchFolderName>/<rel-from-folderRoot>`
4. `lstat` 比较：目标不存在或 size/mtime 不同 → 读源 + 写目标（atomic tmp+rename）；否则跳过
5. 反向扫一遍 target：vault 里有、folder 里没了的文件 → `fs.unlink` (允许 FolderStorage 删除文件后 mirror 也删)
6. 返回统计

**`ensureVaultBootstrap`**（vault clone 根 - 不在任何 `<repoFolderName>/` 下）：

```
<vaultRoot>/                            ← git working tree 根
├── .git/
├── .gitignore                          ← VaultMirror 维护
├── README.md                           ← VaultMirror 维护
├── .transcripts/<id>.txt               ← (opt-in only, 见下) 仅源 plan §2.2 指定的根级位置
├── a3f2c1-jolliai/<branch>/...         ← repoFolderName 1
├── 9be481-other-project/<branch>/...   ← repoFolderName 2
```

`.gitignore` 严格按源 plan §2.4 内容写入：

```gitignore
# Personal Memory Bank — auto-managed allow-list
*
!.gitignore
!README.md
!*/
!*.md
!*.json

# transcripts only if syncTranscripts is on
.transcripts/
```

`syncTranscripts: true` 时把最后一行 `.transcripts/` 注释掉再写。每次 `ensureVaultBootstrap` 读现有 `.gitignore` → 比较 → 不一致时 overwrite。

**`.transcripts/` 位置严格按源 plan**：在 **vault 根** (`<vaultRoot>/.transcripts/<id>.txt`)，**不嵌**在某个 `<repoFolderName>/` 子目录下。`VaultMirror` 看见 source 的 `<folderRoot>/.transcripts/` 时，目标路径直接写到 vault 根，跳过 `<repoFolderName>/<branchFolderName>/` 层。

**`SyncEngine.runRound` 调用顺序**：在 `pullRebase`（可能含 Tier 2/3 冲突处理）成功后、`stageAll` 之前调 `ensureVaultBootstrap()` + `mirrorFolderToVault()`，然后 stage + commit + push。这样 git 自然 diff 出真正的"自上次 round 以来 FolderStorage 写的东西"。

**Aggregate file 写入路径**：`.jolli/manifest.json` / `.jolli/index.json` / `.jolli/branches.json` / `.jolli/catalog.json` / `.jolli/summaries/<hash>.json` 落在 **vault 根**（不在 `<repoFolderName>/` 下；同 `.transcripts/`），这是 design doc §1 的强约定。`VaultMirror.mirrorFolderToVault` 看见 source 的 `<folderRoot>/.jolli/<aggregate>.json` 时，目标路径写到 `<vaultRoot>/.jolli/<aggregate>.json`。`<folderRoot>/.jolli/config.json` 跳过（per-device prefs，design doc §1 注明 IGNORED）。

**LegacyDoc path 映射**（applyLegacyContent 用）：

| LegacyDoc 字段 | 映射规则 |
|---|---|
| `path` (hierarchical) + `slug` | vault 内相对路径：`<sanitized-path>/<slug>.<ext>` |
| `contentType` | `text/markdown` → `.md`；`application/json` → `.json`；其它走 `.md` fallback |
| `content` | 直接写文件正文 |
| `docType === "folder"` | 跳过（vault 里靠目录隐式表达，folder 不需要 placeholder） |
| `deletedAt !== null` | backend 已过滤（`aliveDocs`），client 不应再看到，遇到当 bug 处理 |

映射后的 vault 路径走 AllowList 复核（不应该被拒，但兜底 reject 时记 warn 并跳过，避免单条坏 doc 阻塞整批迁移）。

### `cli/src/sync/AggregateMerge.ts` （new — JOLLI-1316 §3）

Memory Bank 的 4 个 aggregate JSON 文件在 `pullRebase` 出冲突时需要 client 端 deterministic merge。Backend 只做 well-formed 校验，不参与 merge。

```ts
import type { ManifestEntry, IndexEntry, BranchEntry, CatalogEntry } from "./AggregateTypes.js";

/** Dedupe by fileId, newer `source.generatedAt` wins. (design doc §3.1) */
export function mergeManifest(local: ManifestEntry[], remote: ManifestEntry[]): ManifestEntry[];

/** Dedupe by commitHash, 2×2 tiebreak (design doc §3.2):
 *  - both have parentCommitHash → newer generatedAt
 *  - both null parentCommitHash → newer generatedAt
 *  - mixed → side with non-null parentCommitHash wins. */
export function mergeIndex(local: IndexEntry[], remote: IndexEntry[]): IndexEntry[];

/** Dedupe by branch, no tiebreak (design doc §3.3). Invariant
 *  `folder === canonical(branch)` is the writer's responsibility, not merge's.
 *  Merge assumes both inputs already pass backend validation; doesn't recompute folder. */
export function mergeBranches(local: BranchEntry[], remote: BranchEntry[]): BranchEntry[];

/** Dedupe by commitHash, no tiebreak (design doc §3.4). */
export function mergeCatalog(local: CatalogEntry[], remote: CatalogEntry[]): CatalogEntry[];

/** Canonicalize a branch name to its folder form. Must match backend's
 *  implementation (design doc §9 O1 outstanding — confirm during impl). */
export function canonicalBranchFolder(branch: string): string;
```

**Tier 1.5 hook 点**：`pullRebase` 出冲突时，`ConflictResolver` 先检查 `git status --porcelain --unmerged` 列出来的 path：

1. 如果是 `.jolli/manifest.json` / `index.json` / `branches.json` / `catalog.json` 之一 → 读 stage 2 (ours) + stage 3 (theirs) → JSON parse → 调对应 `merge*` 函数 → 写回 + `git add` → 继续下一个冲突路径
2. 否则走原 Tier 2 (AI merge) → Tier 3 (binary pick) 流程

`summaries/<commitHash>.json` 是 content-addressed，git default merge 就够（同一 hash 文件内容一定一致）；理论上不会出现 stage 2 ≠ stage 3 的情况，真出现就视为 backend 校验过的 commit 序列被破坏，记 warn 并 reject 整轮 push。

**Aggregate types module** `cli/src/sync/AggregateTypes.ts` — 纯 type 模块，对齐 design doc §2 schema：

```ts
export interface ManifestEnvelope { readonly version: 1; readonly files: ReadonlyArray<ManifestEntry>; }
export interface ManifestEntry {
  readonly path: string;
  readonly fileId: string;
  readonly type: "commit";
  readonly fingerprint: string;
  readonly title: string;
  readonly source: { readonly commitHash: string; readonly branch: string; readonly generatedAt: string };
}
export interface IndexEnvelope { readonly version: 3; readonly entries: ReadonlyArray<IndexEntry>; }
export interface IndexEntry {
  readonly commitHash: string;
  readonly parentCommitHash: string | null;
  readonly treeHash: string;
  readonly commitType: "commit" | "amend";
  readonly commitMessage: string;
  readonly commitDate: string;
  readonly branch: string;
  readonly generatedAt: string;
  readonly topicCount?: number;
  readonly diffStats?: { readonly filesChanged: number; readonly insertions: number; readonly deletions: number };
}
export interface BranchesEnvelope { readonly version: 1; readonly mappings: ReadonlyArray<BranchEntry>; }
export interface BranchEntry { readonly folder: string; readonly branch: string; readonly createdAt: string; }
export interface CatalogEnvelope { readonly version: 1; readonly entries: ReadonlyArray<CatalogEntry>; }
export interface CatalogEntry {
  readonly commitHash: string; readonly recap: string; readonly ticketId: string;
  readonly topics: ReadonlyArray<{
    readonly title: string; readonly decisions: string; readonly category: string;
    readonly importance: string; readonly filesAffected: ReadonlyArray<string>;
  }>;
}
```

这些 type 跟 backend `JolliMemoryAggregateValidator`（design doc §5）一致 — 同一个 schema 在 client / backend 各自再写一份是故意的（design doc §6 强调三家独立实现 + 共同 spec），加 type-only 模块不引入运行时依赖。

### `cli/src/sync/AllowList.ts`

```ts
export const ALLOWED_EXTENSIONS: ReadonlySet<string>;   // {".md", ".json"}
export const ALLOWED_AGGREGATE_FILES: ReadonlySet<string>;  // .jolli/{manifest,index,branches,catalog}.json
export function isAllowedPath(relPath: string, opts: { syncTranscripts: boolean }): boolean;
```

- `.md` / `.json` ✓
- `.transcripts/<id>.txt` 只在 `syncTranscripts: true` 时 ✓
- **`.jolli/manifest.json` / `.jolli/index.json` / `.jolli/branches.json` / `.jolli/catalog.json` ✓**（JOLLI-1316 aggregate files；显式 allow，不被 `.`-prefix 规则拒）
- **`.jolli/summaries/<commitHash>.json` ✓**（content-addressed summaries；`<commitHash>` ∈ `[0-9a-f]{7,64}`，过严格 regex）
- **`.jolli/config.json` ✗**（per-device prefs，design doc §1 明确 IGNORED）
- 其它 `.`-prefix 文件/目录 ✗
- symlink ✗（`lstat().isSymbolicLink()`）

### `cli/src/sync/SyncEngine.ts` — 核心 orchestrator

```ts
export class SyncEngine {
  constructor(deps: {
    backend: BackendClient;
    askpass: typeof prepareAskpass;
    makeClient: (creds: GitCredentials, vaultRoot: string) => GitVaultClient;
    resolver: (client: GitVaultClient) => ConflictResolver;
    onStateChange?: (s: SyncState, ctx: SyncRoundResult) => void;
  });
  async runRound(opts: SyncRoundOptions): Promise<SyncRoundResult>;
}
```

`runRound` 流程（更新后；对应 design doc §8 first-bind + steady-state 合并）：

```
1. acquireSyncLock({ timeoutMs: 10_000 })            ← 源 plan flock 10s timeout
   失败 → emit "lock-contended"、return { newState: 当前状态 }
2. checkGitInstalled() — 失败 → emit "offline"、return
3. **每 round 都 mint** — backend.mintGitCredentials() 起手必调一次（§0.6）
   网络错/401 → emit "offline"、lastError={code:"mint_failed",...}、return
   - response 含 personalSpaceBacking + repoCloneUrl + defaultBranch → 存到 round 局部 creds
4. prepareAskpass(creds.token) → askpassHandle
5. client.fetch() (clone-on-first-fetch — 仓库不存在时 fall back 到 git clone repoCloneUrl)
6. ★★ If creds.personalSpaceBacking === "db"：进入 first-bind migration 路径
   6a. backend.getLegacyContent()
       alreadyMigrated === true (race condition: 别的设备已经 flip 了) → 跳到 6e
   6b. vaultMirror.applyLegacyContent(response)
   6c. stageAll + commit("[jolli-mb] migrate: N items from legacy space") + push
       nonFastForward → 回 5，最多 3 次
   6d. backend.completeMigration() — 失败 → 记 error 但**继续**（idempotent，下轮重试）
   6e. 进入正常 round 后续步骤 (7→9)
   Else (creds.personalSpaceBacking === "git")：跳过 6，直接到 7
7. client.pullRebase()
   有 conflict → resolver.resolveAll(paths)
     - aggregate file conflicts (.jolli/{manifest,index,branches,catalog}.json) → 走 Tier 1.5 AggregateMerge 自动合并
     - 其它 conflicts → Tier 2 (LocalAiMergeProvider) → Tier 3 (binary pick)
     全 skip → 状态 = "conflicts"、return
8. vaultMirror.ensureVaultBootstrap() + vaultMirror.mirrorFolderToVault()
   （写入 .gitignore / README.md / 各 source-repo 内容 / .transcripts/ / .jolli/ aggregate files）
9. 若 git status 不干净：
   stageAll + commit("[jolli-mb] <op>: ...") + push
   **步级 3 次重试**（§0.6 修订）：
   - `nonFastForward` → pullRebase + 继续
   - `unauthorized` (401) / `repoMissing` (404) → tryRemint（同 round ≤1 次）+ rebuild client + 继续
   - 其他 → 立即终止
   3 次耗尽 → emit "offline"、lastError={code:"sync_failed_after_retries",...}、return
10. backend.notifyPush({ commitSha: HEAD, branch: creds.defaultBranch })（fire-and-forget，错误吞掉）
11. releaseSyncLock、emit "synced"
```

**`firstBind` 已合并进 `runRound`**：原 plan 把 `firstBind` 设计成独立 method (`SyncEngine.firstBind`)，由 Settings UI 在 `syncEnabled: false → true` 时显式触发。新 design doc §8 把判断条件下放到 backend response 的 `personalSpaceBacking` 字段，单一 entry point (`runRound`) 内部分支，更不容易遗漏（漏调 `firstBind` 不会 silently 走 steady-state；如果 backend 还是 db-backed，下一轮 round 自然进入 step 6）。`SyncRoundOptions.reason` 仍保留 `"first-bind"` 值，仅用作 log 标识。

包一个 `setInterval(refreshSyncLockMtime, 60_000)` 守住长 round（Tier 2 调 LLM 可能慢）；finally 里 `clearInterval`。

**注意 sync.lock 超时**：源 plan 是 **10 s flock timeout**（行为：CLI hook 拿不到锁就 warn 退出、plugin watcher defer 到下次 tick）。我用同一个 timeout 给 CLI 和 plugin（plugin 也只用 10 s 不 fail-fast），简化语义。如果实践中发现 plugin watcher 10 s 阻塞影响 UI 响应，再切 plugin 端 `timeoutMs: 0` fail-fast。

### `cli/src/sync/SyncBootstrap.ts` — DI 工厂

把上述模块拼装好交给 hook / plugin 用：

```ts
export async function buildSyncEngine(opts: { cwd: string; clientInfo: string }): Promise<SyncEngine | null>;
```

返回 `null` 表示当前 config 不满足 sync 前提（`syncEnabled !== true` 或缺 `authToken` / `provisioning` 未跑过）。CLI hook + plugin 都靠这个函数判断"该不该跑 sync"。

### `cli/src/sync/CommitMessage.ts`

源 plan §3 + §5.1 + §2.3 D16 要求所有 vault commit 用统一前缀，backend mirror 解析后给 UI 提供 per-file flags 信息（如 lastMergeSummary）。**这是产品契约，不是可选的**。

```ts
export type SyncOp =
  | "add"          // mirror 检测到新增 / 修改文件
  | "delete"       // mirror 检测到删除
  | "merge"        // Tier 2 AI merge 结果
  | "pick"         // Tier 3 用户 binary pick
  | "migrate"      // 首次 bootstrap
  | "bootstrap";   // .gitignore / README.md 维护

export interface CommitMetadata {
  readonly op: SyncOp;
  readonly summary: string;        // human-readable 主体
  readonly perFileFlags?: {        // 仅 merge / pick 用
    readonly path: string;
    readonly model?: string;       // Tier 2 用的 LLM 模型名
    readonly mergeSummary?: string;
  };
}

export function buildCommitMessage(meta: CommitMetadata): string;
export function parseCommitMessage(message: string): CommitMetadata | null;
```

**格式（严格按源 plan）**：

```
[jolli-mb] add: 12 summaries from migrate
[jolli-mb] add: post-commit write (3 files)
[jolli-mb] delete: cleanup stale (1 file)
[jolli-mb] merge: 2 files via AI
[jolli-mb] merge(notes/foo.md): preserved both branches [model=claude-sonnet-4-6]
[jolli-mb] pick(notes/foo.md): theirs
[jolli-mb] migrate: 47 items from <localFolder>/<repoName>
[jolli-mb] bootstrap: write .gitignore
```

`parseCommitMessage` 用稳健 regex（前缀 `[jolli-mb] `、op 一直到 `:` 或 `(`），让 backend mirror 也能用同一份解析逻辑（如果决定共享代码到 backend 的话）。

**消费方**：

- `VaultMirror.mirrorFolderToVault` → `add` / `delete`
- `VaultMirror.ensureVaultBootstrap` → `bootstrap`（仅 .gitignore / README 变更时 commit）
- `VaultMirror.applyLegacyContent`（db→git first-bind）→ `migrate`，summary 形如 `"N items from legacy space"`
- `ConflictResolver` Tier 1.5（aggregate merge）→ 新增 op `aggregate-merge`，summary 形如 `"3 files via AggregateMerge"`（mergeManifest/Index/Branches/Catalog 各 commit 一次，或一次 batch commit — 实现时定）
- `ConflictResolver` Tier 2 路径 → `merge`，带 `perFileFlags.model`
- `ConflictResolver` Tier 3 路径 → `pick`

**`SyncOp` 扩展**：新增 `"aggregate-merge"`：

```ts
export type SyncOp =
  | "add" | "delete" | "merge" | "pick" | "migrate" | "bootstrap"
  | "aggregate-merge";       // Tier 1.5 — JOLLI-1316 §3 deterministic merge
```

Commit message 形式：`[jolli-mb] aggregate-merge: <file basename>(<entries count>)` 或多文件 batch `[jolli-mb] aggregate-merge: 3 files (manifest, index, catalog)`。

`GitVaultClient.commit(message, author)` 接收的就是 `buildCommitMessage(meta)` 的结果，不感知 op 类型。

### `cli/src/util/Backoff.ts`

```ts
export interface BackoffOpts { baseMs: number; maxMs: number; factor: number; jitter: boolean; }
export async function retry<T>(
  fn: () => Promise<T>,
  opts: { attempts: number; backoff: BackoffOpts; shouldRetry: (e: unknown) => boolean }
): Promise<T>;
```

供 `BackendClient` / `GitVaultClient.push` 重试。

### VS Code-only 胶水

- `vscode/src/sync/VsCodeConflictUi.ts` — 实现 `ConflictUi`，`viewDiff` 走 `vscode.commands.executeCommand("vscode.diff", oursUri, theirsUri, "<path> — Ours vs Theirs")`。
- `vscode/src/sync/StatusOrchestrator.ts` — 4-state 状态机 + watcher + polling，订阅 `SyncEngine.onStateChange`，驱动 `StatusBarManager`。
- `vscode/src/sync/SyncCommands.ts` — 注册 `jollimemory.syncNow`、`jollimemory.viewSyncConflicts`、`jollimemory.signOutSync`。

### CLI-only 胶水

- `cli/src/sync/CliConflictUi.ts` — TTY 实现 `ConflictUi`，`viewDiff` 走 `git diff --no-index --color=always`。非 TTY（CI / 自动化）→ 直接返回 `skip`，记录到 `pending`。

---

## 2. Hook 集成

修改 [cli/src/hooks/QueueWorker.ts:204](cli/src/hooks/QueueWorker.ts#L204) `runWorker()`：

```ts
// 现状 (line 274 finally)
} finally {
  clearInterval(refreshTimer);
  await releaseWorkerLock(cwd);
  log.info("=== Queue worker finished ===");
}

// 之后追加（在 line 285 之后，所有 worker.lock 已释放）：
await maybeRunSync(cwd, "post-commit");
```

`maybeRunSync` 在 `cli/src/sync/QueueWorkerSyncBridge.ts`：

```ts
export async function maybeRunSync(cwd: string, reason: SyncRoundOptions["reason"]): Promise<void> {
  const engine = await buildSyncEngine({ cwd, clientInfo: `cli/${VERSION}` });
  if (!engine) return;
  try {
    await engine.runRound({ cwd, reason, transcripts: !!config.syncTranscripts });
  } catch (e) {
    log.error("Sync round failed (silenced): %s", (e as Error).message);
  }
}
```

**关键不变量**：

- `worker.lock` 在调 `maybeRunSync` **之前**已经释放（在 line 274 的 finally）。`sync.lock` 与 `worker.lock` 永不同时持有。
- `maybeRunSync` 内部所有错误吞掉 → 即使 backend 挂了，post-commit hook 不会失败（用户提交不被阻塞）。
- 全程 attached 在 `runWorker` 主进程里，**不**起新 detached 子进程：避免 200-500 ms 冷启动，日志单一。（§0.6 后 `TokenCache` 已删；每 round 都 mint，无所谓"复用 cache"，但 attached 仍是首选模式。）
- chain-spawn（line 281-284）在 `maybeRunSync` 之前判断 — 队列还有积压时优先让下一个 worker 跑队列，sync round 跟在第一个 worker 后面跑就够了。

---

## 3. 锁顺序与死锁分析

| 锁 | 作用域 | 路径 | 持有方 |
|---|---|---|---|
| `worker.lock` | per-worktree | `<cwd>/.jolli/jollimemory/worker.lock` | `QueueWorker.runWorker` |
| `orphan-write.lock` | per-repo（跨 worktree） | `<git-common-dir>/jollimemory/orphan-write.lock` | `SummaryStore.storeSummary`（毫秒级） |
| `sync.lock` | global per user | `~/.jolli/jollimemory/sync.lock` | `SyncEngine.runRound` |

**获取顺序规则**（永远自上而下）：

1. Worker 内：先 `worker.lock` → `orphan-write.lock`（短）→ 释 `orphan-write.lock` → 完成 → 释 `worker.lock`
2. **释完 `worker.lock` 才能去 acquire `sync.lock`**（由 `maybeRunSync` 在 finally 之后调用强制保证）

**反例死锁推演**：

- 两个不同 worktree A/B 的 CLI hook 并发：A 持 `worker.lock(A)`、B 持 `worker.lock(B)`，路径不同；都竞 `orphan-write.lock`，按 poll 顺序拿。无环。
- A worker 跑完进 sync 阶段，B worker 同时启动：A 持 `sync.lock`，B 等 `worker.lock(B)` 拿到了开始干活，B 干完释 worker → 等 `sync.lock`。A 释 sync → B 进 sync。无环。
- Plugin watcher tick 在 CLI 正 sync 时触发：watcher 用 `acquireSyncLock({ timeoutMs: 0 })` **fail-fast**（不阻塞），下一个 polling tick 5-60 s 后自动重试。CLI hook 用 30 s budget 阻塞（一次性机会需要等）。

CLI fail-on-budget vs Plugin fail-fast 的不对称是故意的。

---

## 4. UI 状态机

扩展 [vscode/src/util/StatusBarManager.ts](vscode/src/util/StatusBarManager.ts)：把 `update(enabled: boolean)` 重构成 `update(state: SyncState, detail?)`。**保留 `legacy` 状态用于 syncEnabled=false 时回退到现有 enabled/disabled 显示**，存量用户视觉无变化。

```
                  ┌──────────────────────────────────────────────┐
                  ▼                                              │
              ┌────────┐  postWriteCompleted | pollTick           │
   start ───▶ │ Synced │ ─────────────────────────────────────▶ ┌─────────┐
              └────────┘                                          │ Syncing │
                  ▲                                              └─────────┘
                  │ syncRoundSucceeded                                 │
                  │              conflictDetected                      │
                  │     ┌──────────────────────────────────────────────┤
                  │     ▼                                              │
                  │ ┌───────────┐                                      │
                  │ │ Conflicts │ ◀── user opens viewSyncConflicts     │
                  │ └───────────┘                                      │
                  │     │ allConflictsResolved                         │
                  │     ▼                                              │
                  └────────────────────── back to Syncing or Synced    │
                                                                       │
              networkErrored | gitMissing | mintFailed                 │
            ┌─────────┐ ◀───────────────────────────────────────────── ┘
            │ Offline │
            └─────────┘
                  │ nextPollTick (probe 成功)
                  └──▶ Syncing
```

| State | text | bgColor |
|---|---|---|
| `synced` | `$(check) Jolli Memory` | none |
| `syncing` | `$(sync~spin) Syncing…` | none |
| `conflicts` | `$(warning) N conflicts` | warningBackground |
| `offline` | `$(circle-slash) Offline` | warningBackground |
| `legacy` | 现有 `Jolli Memory` / `$(circle-outline) Jolli Memory (disabled)` | 现有 |

`lockContended` 不切状态（保留当前），下个 polling tick 再试。

---

## 5. Settings UI

修改 [vscode/src/views/SettingsHtmlBuilder.ts](vscode/src/views/SettingsHtmlBuilder.ts) 现有 "Memory Bank" tab（line ~163-180），追加 sync 段。

**UI 文案不暴露 git / GitHub 字样**（严格遵守源 plan §11 第 1 条"用户运行时零感知 git"原则）：

```html
<div class="settings-row column">
  <label class="settings-toggle">
    <input type="checkbox" id="syncEnabled" />
    Enable Memory Bank cloud sync
  </label>
  <span class="hint">Sync your Memory Bank to Jolli so it's available across devices.</span>
</div>

<div class="settings-row column" id="syncOptions"><!-- 仅 syncEnabled=true 时显示 -->
  <label class="settings-toggle">
    <input type="checkbox" id="syncTranscripts" />
    Include transcripts (raw AI conversation logs)
  </label>
  <span class="hint">Default off. Transcripts can contain pasted code, tokens, or sensitive snippets.</span>

  <button id="syncNow">Sync now</button>

  <div class="warning-banner" role="note">
    ⚠ 如果 <code>localFolder</code> 同时被 iCloud / Dropbox / Syncthing 同步，请关掉 Jolli sync —— 每台设备只挑一个同步通道。
  </div>
</div>
```

**砍掉 scope selector**：源 plan D11-D14 没定义 "Selected folders" 的语义（哪些子目录可选、跟 allow-list 怎么交互、persist 后 mirror 怎么过滤）。v1 只支持 "Everything"，scope selector 留到 v1.x（产品确认后再加）。

`SettingsScriptBuilder.ts` postMessage → `SettingsWebviewPanel.ts` → `saveConfig({ syncEnabled, syncTranscripts })`。

新字段加到 [cli/src/Types.ts](cli/src/Types.ts) 的 `JolliMemoryConfig`：

```ts
readonly syncEnabled?: boolean;
readonly syncTranscripts?: boolean;
readonly syncPollIntervalSec?: number;
// 现有 localFolder 不动
// syncScope / syncSelectedFolders 砍掉，v1 不实现
```

**保留**：[vscode/src/views/SettingsHtmlBuilder.ts](vscode/src/views/SettingsHtmlBuilder.ts) 现有 "Sync to Jolli"（manual push via `JolliPushService`）+ Memory Bank tab 的 "Migrate to Memory Bank" 按钮。两条路径独立。

---

## 6. 分期交付（5 个 phase，每个 phase 独立 revertible）

### Day-0 前提

- 所有新 config 字段在 [cli/src/Types.ts](cli/src/Types.ts) `JolliMemoryConfig` 中都是 optional，`undefined` 等价于 v1 前的旧行为
- 无 `~/.jolli/jollimemory/config.json` 迁移代码（新字段缺失就走默认）
- `vscode/package.json` 不加 `contributes.configuration`，沿用 config.json 单一存储约定
- CI 全绿门槛：`npm run all`（CLAUDE.md critical rule）
- 单 feature flag = `config.syncEnabled`，所有新代码路径以它为入口
- 每个 PR 单独 revertible（feature 关掉时行为与 0.99.x 完全一致）
- 新增 `cli/src/sync/**` 满足 [cli/vite.config.ts](cli/vite.config.ts) 的 97/96/97/97 coverage

### Phase 1 — 基建（用户零感知）

**目的**：把所有"不需要 backend、不需要真 GitHub repo"的基础设施一次性 ship。

| PR | 内容 |
|---|---|
| 1.1 | `cli/src/core/Locks.ts` 加 `SYNC_LOCK_FILE` 常量预留；`cli/src/Types.ts` 加 5 个 optional 字段。无消费者。 |
| 1.2 | `cli/src/sync/SyncLock.ts` + test。复用 `Locks.ts` 内部 helper（提取 `releaseIfOwned` / `tryAcquireOnce` 到 `cli/src/core/LockPrimitives.ts` 共享）。 |
| 1.3 | `cli/src/sync/SyncStateStore.ts` + `cli/src/sync/RepoIdentity.ts` + `cli/src/sync/AllowList.ts` + `cli/src/util/Backoff.ts` + tests。纯数据结构 + 工具函数，零外部依赖。（`TokenCache.ts` 已被 §0.6 删除） |
| 1.4 | `cli/src/sync/GitAskpass.ts` + test。把脚本固化在源码常量里、首用时写盘。Windows + POSIX 两个变体。 |
| 1.5 | `vscode/src/util/StatusBarManager.ts` 重构成 5-state（`legacy` 默认），与现有调用点 100% 兼容。 |

**Phase 1 后**：codebase 多了 ~1500 行新代码，单测全过，产品行为 0 变化。Revert 任一 PR 不影响其他人。

### Phase 2 — 引擎核心（用 file:// 本地 repo 测）

| PR | 内容 |
|---|---|
| 2.1 | `cli/src/sync/BackendClient.ts` + test。`mintGitCredentials` / `notifyPush` / `getProvisioning` 走 mocked `fetch`。线上 endpoint 缺失时所有方法返回 typed error，调用方据此降级到 `offline` 状态。 |
| 2.2 | `cli/src/sync/GitVaultClient.ts` + test。所有方法基于 `cli/src/core/GitOps.ts` 的 `execGit`，新加注入 askpass env 的版本。Vitest 用 `git init --bare` + 第二个 `git clone` 的 tmpdir fixture 跑通 clone / fetch / pullRebase / push / readIndexStage。 |
| 2.3 | `cli/src/sync/ConflictResolver.ts` + `cli/src/sync/LocalAiMergeProvider.ts` + tests。Tier 2 happy path + 4 个 guard 失败分支 + Tier 3 四选一 + skip path。`ai === null` 直接 Tier 3。 |
| 2.4 | `cli/src/sync/VaultMirror.ts` + `cli/src/sync/CommitMessage.ts` + tests。`mirrorFolderToVault` 增量 copy、`ensureVaultBootstrap` 维护 `.gitignore` / README / `.transcripts/`、AllowList 过滤、symlink reject、幂等 re-mirror、`buildCommitMessage`/`parseCommitMessage` 双向。 |
| 2.5 | `cli/src/sync/SyncEngine.ts` + `cli/src/sync/SyncBootstrap.ts` + tests。端到端拼装；外部依赖全 mock。 |

**Phase 2 后**：本地用 file:// 远端把整条 sync round 跑通；CLI/Plugin 都没接入。

### Phase 3 — Wiring（仍然 opt-in，默认 off）

| PR | 内容 |
|---|---|
| 3.1 | `cli/src/sync/QueueWorkerSyncBridge.ts` + 修改 [cli/src/hooks/QueueWorker.ts:285](cli/src/hooks/QueueWorker.ts#L285) 调 `maybeRunSync`。新增 test 覆盖 `syncEnabled` on/off 两个分支。 |
| 3.2 | `cli/src/sync/CliConflictUi.ts` + 注册到 `SyncBootstrap`（CLI 路径用 TTY UI）。 |
| 3.3 | `vscode/src/sync/VsCodeConflictUi.ts` + `vscode/src/sync/StatusOrchestrator.ts` + `vscode/src/sync/SyncCommands.ts` + tests。`Extension.activate` 里挂上 orchestrator，订阅 `SyncEngine` 状态事件，喂 `StatusBarManager`。**Watcher 目标**：当前 VS Code workspace 对应的 `<localFolder>/<repoName>/` 一个子树（由 `KBPathResolver.resolveKBPath(cwd)` 解出），用 `vscode.workspace.createFileSystemWatcher` glob `**/*.{md,json}`，**忽略 `.jolli/` 子目录**（hidden JSON 层，不是 mirror 源）。Workspace 切换时 dispose 旧 watcher 重建新的。Polling = `syncPollIntervalSec ?? 60`。 |
| 3.4 | [vscode/src/views/SettingsHtmlBuilder.ts](vscode/src/views/SettingsHtmlBuilder.ts) 加 sync 段（§5）；`SettingsScriptBuilder.ts` 处理 toggle 消息；CLI `jolli configure --sync-enable / --sync-disable` 命令。 |

**Phase 3 后**：手动开 `syncEnabled` + 配 backend URL（dogfood 阶段可以让用户手填 `syncRepoUrl` 跳过 backend mint），整条路径可用。

### Phase 4 — Backend 真接入（auth + endpoint shape — 已完成）

| PR | 内容 | 状态 |
|---|---|---|
| 4.1 | `BackendClient` 实际接 `/api/mb-sync/*`。失败分类（401 / 404 / network）走 §0.6 的 step-level 重试 + at-most-one re-mint 路径。 | ✅ |
| 4.2 | `BackendClient` 改用 `jolliApiKey` (sk-jol-) + tenant 子域 + `x-tenant-slug`/`x-org-slug` headers（跟 `JolliPushService.buildJolliApiHeaders` 同形）。`SyncBootstrap` dormant 判定从 `authToken` 改成 `jolliApiKey`。 | ✅ 2026-05-18 |
| 4.3 | Tier 2 在用户配了 `config.apiKey` 时自动启用（`SyncBootstrap` 把 `LocalAiMergeProvider` 注入 `ConflictResolver`）；没配则 `null`、跳过。 | ✅ |

**Phase 4 实际结果（2026-05-18 验证）**：401 → 200 路径打通，但 backend 返回的是新 JOLLI-1316 contract（response 含 `personalSpaceBacking`，跟原 plan `{gitUrl, token, expiresAt}` 不一致），所以后续遇到 409/503 业务错误。Phase 5/6 承接这部分。

### Phase 5 — JOLLI-1316 端点契约 refresh + db → git 首次迁移 — ✅ 2026-05-19

承接 §0.5.A + §0.5.C；解 backend 实际返回的新 response shape + 加 legacy-content / complete-migration 两个端点。

| PR | 内容 | 状态 |
|---|---|---|
| 5.1 | `SyncTypes.ts` 扩展 `GitCredentials`：加 `repoFullName` / `defaultBranch` / `githubRepoCreated` / `personalSpaceBacking`。新增 `LegacyDoc` + `LegacyContentResponse`。 | ✅ |
| 5.2 | `BackendClient.ts`：`mintGitCredentials` 映射新 response（`repoCloneUrl` → `gitUrl`）；`notifyPush({commitSha, branch})`；新增 `getLegacyContent` + `completeMigration`。28 个测试。 | ✅ |
| 5.3 | `VaultMirror.applyLegacyContent` + `mapLegacyDocToVaultPath`，写到 `<vaultRoot>/legacy/<path>/<slug>.<ext>`。idempotent re-apply。 | ✅ |
| 5.4 | `SyncEngine.runRound` 在 step 3b 插入 first-bind 分支；新加 `runFirstBindMigration` + `tryCompleteMigration`。`notifyPush` 调用形态切到 `{commitSha, branch}`。 | ✅ |
| 5.5 | `CommitMessage.SyncOp` 加 `aggregate-merge`；regex 扩展支持 hyphen op。 | ✅ |
| 5.6 | `AllowList` 显式 allow 4 aggregate + `summaries/<hex>.json`，显式 deny `.jolli/config.json`。 | ✅ |
| 5.7 | 源 plan docs 加 "已过时" banner 指向 design doc。 | ✅ |
| — | **额外**：`fetchOrClone` 改成基于 `<vaultRoot>/.git` 存在性的 detect-before-act（不再解析 git stderr）；`run` 错误兜底从 `??` 改 `\|\|` 让空 stderr fall through 到 `error.message`；`GitVaultClient.clone` 注入 `x-access-token@` username 让 GitHub App 走 Installation Token auth path。 | ✅ |
| — | **额外**：Mint 错误日志附 `body=...`（backend 的 `{error: "..."}`）方便诊断 5xx。 | ✅ |

**Phase 5 实测结果（2026-05-19）**：完整链路打通 — mint → clone (with `x-access-token@`) → getLegacyContent → applyLegacyContent → migrate commit → push → completeMigration → 下轮 backing=git 走 steady-state。

### Phase 6 — Aggregate file 合并 (Tier 1.5) — ✅ 2026-05-19

承接 §0.5.B；接住 4 个 `.jolli/<aggregate>.json` 在 multi-device 场景下的 rebase 冲突。

| PR | 内容 | 状态 |
|---|---|---|
| 6.1 | `AggregateTypes.ts` — 5 个 envelope/entry interface 对齐 design doc §2。 | ✅ |
| 6.2 | `AggregateMerge.ts` — 4 pure merge functions + `canonicalBranchFolder`；26 单测。 | ✅ |
| 6.3 | `ConflictResolver` 插入 Tier 1.5：aggregate 文件冲突 → JSON parse → `merge*` → write + add，不进 Tier 2/3。 | ✅ |
| 6.4 | `VaultMirror.writeAggregate` — 写 aggregate file 时与 target 现有内容 merge，防止覆盖 `pullRebase` 拉下来的 remote-only 条目。首次写也走 canonicalize 路径 → idempotent。 | ✅ |
| 6.5 | Acceptance test（移到 Phase 7） — 两 vault 改同一 `manifest.json` 不同条目 → rebase → Tier 1.5 合并 → push 成功。 | 见 Phase 7 |

**Phase 6 实测**：3918/3918 unit tests + Tier 1.5 verify by acceptance §12. `canonicalBranchFolder` 写为 NFKD + lowercase + 非 `[a-z0-9-]` → `-` + collapse + trim — 跟 backend 实现待对齐 (design doc §9 O1)，目前 client 自给自足。

### Phase 7 — 验证 + 文档 — ✅ 2026-05-19（核心场景 + docs；剩余场景留给后续）

| PR | 内容 | 状态 |
|---|---|---|
| 7.1a | Scaffolding：`vitest.acceptance.config.ts` + `npm run test:acceptance` + `test/sync-acceptance/_helpers.ts` (real `git init --bare` + stub backend + peer-device push helper)。 | ✅ |
| 7.1b | §8 scenario 1：First opt-in (backing=git) — clone → mirror → push → synced；idempotent 二跑无 commit。 | ✅ |
| 7.1c | §8 scenario 11：db→git first-bind — getLegacyContent → applyLegacyContent → migrate commit → push → completeMigration；`alreadyMigrated:true` race；`completeMigration` 失败非 fatal。 | ✅ |
| 7.1d | §8 scenario 12：Aggregate Tier 1.5 merge — peer push manifest entry B → 本地有 entry A → Tier 1.5 deterministic merge → 最终 manifest 含 [A, B]，Tier 2/3 不调用。 | ✅ |
| 7.1e | §8 scenario 8：Cross-device race — peer push 抢先 → 本地 push 非 FF → `pushWithRetry` 内部 rebase + retry → success；两文件都在 main。 | ✅ |
| 7.1f-n | 剩余 acceptance 场景 (§8 #2/#3/#4/#5/#6/#7/#9/#10/#13/#14)。 | TODO — unit-level 已覆盖 |
| 7.2 | `vscode/README.md` + `cli/README.md` 加 "Memory Bank cloud sync" 章节（user-facing：toggle + Sync now button + 4-state status + iCloud/Dropbox 互斥 warning + 私有 vault 描述）。 | ✅ |
| 7.3 | CHANGELOG。 | TODO（待统一 release 时编写） |

**Phase 7 取舍**：14 个 acceptance scenarios 中先实现了 **覆盖 Phase 5/6 新增路径** 的 4 个（1, 8, 11, 12），剩余场景的核心断言已经在 unit tests 里（VaultMirror / ConflictResolver / SyncEngine / AllowList 各自的 `.test.ts`）。把全部 14 个搬到 acceptance 层是收益递减的工作，留给后续 PR 按需补。Acceptance suite 入口：`npm run test:acceptance -w @jolli.ai/cli`，1.3 秒跑完，不依赖真 GitHub。

**syncEnabled 默认是否翻成 on**：留给产品 / 体验决策；本 plan 不强推。如果决定翻，新开一个 PR 改 `EnableCommand` 与 onboarding 默认即可，与 Phase 1-6 解耦。

### Phase 8 — Vault 目录命名跟本地 Memory Bank 一一对应 — ✅ 2026-05-19

**背景**：Phase 1 把 vault 内的 source-repo 子目录命名定为 `<sha256(repoIdentity)[:8]>-<slug>` 用来防碰撞，结果 vault 上的 `34e015a9-jolliai/` 和本地的 `<localFolder>/jolliai/` 视觉对不上，用户在 GitHub 上看私有 vault 没法直观对应到本地。Phase 8 改成 **vault dir 默认就是 slug**（跟本地一致），靠一份 `<vaultRoot>/.jolli/repos.json` 元数据文件做碰撞消解。90% 单 repo / 单 owner 用户：vault 跟 local 视觉完美 1:1；rare 同名跨 host 用户：第二个 repo 自动拿 `<slug>-<hash6>` 后缀，不撕扯。

| PR | 内容 | 状态 |
|---|---|---|
| 8.1 | `RepoIdentity.computeRepoFolderName` 改成裸 slug；新增 `computeFallbackHashSuffix` 给 mapping 用。 | ✅ |
| 8.2 | 新模块 `RepoMapping.ts` — `RepoMappingFile` envelope + `loadRepoMapping` / `saveRepoMapping` / `resolveOrAssignFolder` / `mergeRepoMapping`。18 个单测。 | ✅ |
| 8.3 | `RoundContext` 加 `repoIdentity` 字段（mapping 查询用）。`SyncEngine.runRound` 在 pullRebase 后 / mirror 前调 `loadRepoMapping` + `resolveOrAssignFolder` + 写回（如有变更）。下游 mirror 用解析出来的 `effectiveCtx.repoFolderName`。 | ✅ |
| 8.4 | `AllowList.ALLOWED_AGGREGATE_FILES` 加 `repos.json`；`ConflictResolver.isAggregatePath` + `tryAggregateMerge` 把 `repos.json` 接入 Tier 1.5 deterministic merge（`mergeRepoMapping` 处理 cross-device race）。 | ✅ |
| 8.5 | 修复 RepoIdentity / SyncBootstrap / SyncEngine / 锁定的测试 fixtures + acceptance helpers 用新 `repoFolderName` 形态。3936 unit + 7 acceptance 全绿。 | ✅ |

**迁移**：现有 vault 里 `34e015a9-jolliai/` 这种 hash-prefix 目录会留在 git history 里（pruneDir 只扫当前 `<repoFolderName>`），新 round 写到 `jolliai/`。用户在 GitHub 上看会同时看见新旧两个目录一段时间；如果需要彻底清理，可以手动 `git rm -r <old-dir>` push 一次。Phase 1-7 留下的`<hash>-<slug>` 目录视为 cold storage，新 round 不再写。

**实现笔记**：
- `repos.json` 是**vault-owned 元数据**，没有 source（`<folderRoot>` 不会有这个文件），所以 mirror 的 `pruneDir` 需要把它当作"永远保护"项 — 走 AllowList 的 aggregate file 通道（已经在 expected set 里）。
- Cross-device race（两台同时 bootstrap、各自 claim 同 slug）的 tiebreak：lex-smaller `repoIdentity` 保留 bare 名字，其它 entry 改 `<slug>-<hash6>`。Loser 设备已 push 的内容滞留在 bare-name dir（git history 留着），下一轮 mirror 写到新 dir；vault 上能看见两个目录但内容不撕扯。
- `repoIdentity` 必须跨设备稳定 — 当前从 `normalizeGitUrl(remote)` 派生，没 remote 的 repo 用 basename。后者跨设备不稳定，但没 remote 的 repo 在跨设备 sync 场景本来就少见。

| 模块 | 处置 | 备注 |
|---|---|---|
| [vscode/src/services/JolliPushService.ts](vscode/src/services/JolliPushService.ts) | **保留** | 手动 push to Jolli Space，跟 GitHub vault sync 是两条不同产品功能。`buildJolliApiHeaders` 是 `/api/mb-sync/*` auth pattern 的参照实现 |
| [vscode/src/services/JolliMemoryApiService.ts](vscode/src/services/JolliMemoryApiService.ts) | **保留** | 为 BindingChooser 提供 spaces/bindings API |
| [vscode/src/views/BindingChooserHtmlBuilder.ts](vscode/src/views/BindingChooserHtmlBuilder.ts) + 同名 Css/Script/Panel | **保留** | 跟 JolliPushService 配套 |
| [cli/src/core/StorageProvider.ts](cli/src/core/StorageProvider.ts) / `OrphanBranchStorage.ts` / `FolderStorage.ts` / `DualWriteStorage.ts` / `StorageFactory.ts` | **0 改动** | sync 是独立层，不污染存储 |
| [cli/src/hooks/QueueWorker.ts](cli/src/hooks/QueueWorker.ts) | **0 改动**（post-commit auto-trigger 已移除） | sync 只由 plugin polling + manual button 触发；CLI hook 不再驱动 |
| [vscode/src/util/StatusBarManager.ts](vscode/src/util/StatusBarManager.ts) | **重构** | `update(enabled)` → `update(state, detail?)`，新增 4 个 sync state + 1 个 `legacy` 兼容态 |
| [vscode/src/views/SettingsHtmlBuilder.ts](vscode/src/views/SettingsHtmlBuilder.ts) | **追加** | Memory Bank tab 加 sync 段 + "Sync to Personal Space Now" 按钮 |
| [cli/src/Types.ts](cli/src/Types.ts) | **追加** | 3 个 optional 字段：`syncEnabled` / `syncTranscripts` / `syncPollIntervalSec` |
| [cli/src/Logger.ts](cli/src/Logger.ts) | **0 改动** | 全局 / 项目目录解析复用 |
| [cli/src/core/SessionTracker.ts](cli/src/core/SessionTracker.ts) | **0 改动** | `loadConfig` / `saveConfig` 原样用 |
| [cli/src/core/ClientHeader.ts](cli/src/core/ClientHeader.ts) | **新增** | `JOLLI_CLIENT_HEADER` 单一来源；`LlmClient` 和 `BackendClient` 都导这一个常量（避免漂移） |
| [cli/src/sync/AggregateTypes.ts](cli/src/sync/AggregateTypes.ts) | **新增 (Phase 6)** | `manifest`/`index`/`branches`/`catalog` envelope 类型，对齐 design doc §2 schema |
| [cli/src/sync/AggregateMerge.ts](cli/src/sync/AggregateMerge.ts) | **新增 (Phase 6)** | 4 个 pure merge function — Tier 1.5 自动合并 aggregate files |

---

## 8. 测试策略

### Unit (vitest, 97/96/97/97 cov)

每个 `cli/src/sync/*.ts` 配 `*.test.ts`，参照已有同级模块的 fixture 模式：

- `RepoIdentity.test.ts` — Unicode、Windows-illegal chars、8-hex 确定性、branch encode round-trip
- `SyncStateStore.test.ts` — atomic write、损坏 JSON → null、`chmod 0600` (POSIX)
- `SyncLock.test.ts` — 复制 [Locks.test.ts](cli/src/core/Locks.test.ts) 的 fail-fast / blocking / 抢占 / PID-checked release
- ~~`TokenCache.test.ts`~~ — 模块已删（§0.6），测试一并移除
- `BackendClient.test.ts` — mock `fetch`，覆盖 200/401/5xx/network-error；mint response 含 `personalSpaceBacking`；`notifyPush` 用 `{commitSha, branch}` body；`getLegacyContent` 返回 `alreadyMigrated: true` 时 docs[] 为空；`completeMigration` idempotent (200 二次调用) — auth header 走 `jolliApiKey` + tenant 子域
- `GitAskpass.test.ts` — 脚本首次写盘 + 幂等、`chmod 0700`、`argv` 不含 token、env 含 `JOLLI_SYNC_GIT_TOKEN`+`GIT_ASKPASS`
- `GitVaultClient.test.ts` — `git init --bare` fixture，跑通所有 method
- `ConflictResolver.test.ts` — Tier 1.5 (aggregate auto-merge) 不下到 Tier 2/3、Tier 2 happy path、4 个 guard 各自失败 → 升 Tier 3、`ai === null` 跳 Tier 2、`skip` 留 pending
- `AggregateMerge.test.ts` (Phase 6) — 每个 merge function：empty/empty、dedupe by primary key、tiebreak 各分支（特别是 `mergeIndex` 的 2×2）；spec 提供的 sample fixture round-trip
- `LocalAiMergeProvider.test.ts` — mock Anthropic SDK，验证 prompt 结构 + response 解析
- `VaultMirror.test.ts` — 幂等 re-mirror（第二次 git status 空）、symlink reject、allow-list 过滤（包括 4 个 aggregate files）、`.gitignore` 内容正确生成、transcripts toggle 时 `.gitignore` 末行注释 / 还原、`applyLegacyContent` 写文件正确（path 映射、markdown/json/folder 分支、idempotent re-apply）
- `CommitMessage.test.ts` — `buildCommitMessage(meta)` → `parseCommitMessage(msg)` 双向闭合、所有 8 个 op 类型（含 `aggregate-merge`）、`perFileFlags.model` 串行化、unknown op → null
- `SyncEngine.test.ts` — round happy path、non-FF retry、lock contended、offline transition；**新增**：mint returns `personalSpaceBacking="db"` → 走 firstBind 分支（call getLegacyContent + applyLegacyContent + completeMigration）；`alreadyMigrated: true` race-condition 路径；`completeMigration` 失败时 round 仍 success；**§0.6**：每 round 都 mint（断言 `mintGitCredentials` 调用次数）、`push` 返回 `repoMissing` → re-mint 后重试成功、`fetch` 404 → re-mint 后 fetch 成功、3 次都 404 → state offline + lastError.code=`sync_failed_after_retries`、同 round 二次 re-mint 被守门拦截
- `AllowList.test.ts` — `.md` / `.json` / `.txt` / hidden / transcript gating；4 个 aggregate file 显式 allow；`.jolli/config.json` 显式 deny；`.jolli/summaries/<hex>.json` 接受 7-64 hex
- `VsCodeConflictUi.test.ts` — mock `vscode.window` Quick Pick
- `StatusOrchestrator.test.ts` — 每条 transition 被 mocked engine event 触发

### Integration / Acceptance (本地 fixture, 真 git)

跑在 `cli/test/sync-acceptance/` 下，用 `git init --bare` + 多 worktree clone 模拟"真世界"：

| # | 场景 | 需要 backend? | 需要真 GitHub? |
|---|---|---|---|
| 1 | First opt-in (backing="git")：clone → mirror → push → status=synced | mocked | ✗ |
| 2 | 多设备：Device A push, Device B polling tick 内拉到 | mocked | ✗ |
| 3 | Tier-2 AI merge happy path（mock Anthropic） | mocked | ✗ |
| 4 | Tier-3 binary pick (Use theirs) | mocked | ✗ |
| 5 | Re-mirror 幂等 — 第二次跑 `git status` 空、不 push | mocked | ✗ |
| 6 | Allow-list — `.exe` 永远不进 git；4 个 aggregate file 进 git；`.jolli/config.json` 不进 git | mocked | ✗ |
| 7 | Offline → reconnect — `mintGitCredentials` 失败时 status=offline、恢复时自动 push | mocked | ✗ |
| 8 | 跨设备 race — 两端同时 push、非 FF → rebase → push 成功 | mocked | ✗ |
| 9 | Hidden / symlink — `.DS_Store` / symlink 都过 `.gitignore` 兜底 | mocked | ✗ |
| 10 | CLI without plugin — headless shell 触发 sync round | mocked | ✗ |
| 11 | **db → git 首次迁移** (backing="db")：clone empty → getLegacyContent → applyLegacyContent → commit `[jolli-mb] migrate: N items from legacy space` → push → completeMigration → 下轮 round 拿到 `backing="git"` 走 steady-state | mocked | ✗ |
| 12 | **Aggregate Tier 1.5 merge** — 两个 vault 各自改同一个 `manifest.json` 不同条目 → 一边先 push → 另一边 rebase → Tier 1.5 deterministic merge → 不走 Tier 2/3 → 最终 manifest 含两边 entries | mocked | ✗ |
| 13 | **db→git race condition** — Device A 完成迁移、Device B 同时也进 firstBind 分支 → B 看到 `alreadyMigrated: true` → 不重复 push → 走 steady-state | mocked | ✗ |
| 14 | **completeMigration 失败重试** — push 成功、`POST /complete-migration` 5xx → round 仍标 success → 下一轮 round 看到 `backing="db"` (mock 后端没 flip)、重新 GET legacy-content → idempotent (alreadyMigrated 兜底) → 再次 POST complete-migration | mocked | ✗ |

整个 acceptance suite **不依赖真 GitHub**，CI 可以 1-2 分钟内跑完。Provisioning（真创建 GitHub repo）+ 真 db→git flip 只在每个 phase 收尾时手动 QA 验证一次（dev tenant 上）。

---

## 9. 风险与缓解

继承 sync-flow §13 全部风险表。客户端侧新增 3 条：

| 风险 | 概率 | 影响 | Mitigation |
|---|---|---|---|
| `git --version` 缺失（极少数 Windows 用户） | 低 | 中（sync 不可用） | `checkGitInstalled` 启动检测；状态 = `offline` + tooltip 含安装指引；本地 commit 继续走 orphan branch + FolderStorage（旧路径），sync 队列等到 git 装好就 drain |
| 用户的 `<localFolder>` 同时被 iCloud / Dropbox / Syncthing 同步 → 双 sync 撕扯 | 中 | 中 | Settings 静态 warning banner（§5）；不做主动检测（误报代价高） |
| Plugin 长驻 + CLI hook 并发触发 sync round | 中 | 低 | `sync.lock` fail-fast 对 plugin、30 s budget 对 CLI；不会丢 commit |

---

## 10. 验证（end-to-end）

实施完成后跑：

```bash
# Phase 1-2 单测
cd /home/foste/jolli/jolliai
npm run all                              # 97/96/97/97 cov + lint + build + test

# Phase 3-4 手测
node cli/dist/Cli.js configure --sync-enable  # 写入 config.syncEnabled=true
node cli/dist/Cli.js sync                # 手动跑一次 round（新增 command）

# Plugin
cd vscode && npm run package && npm run install:vsix
# VS Code: Developer: Reload Window → Settings → Memory Bank tab → toggle on
# 期望：status bar 显示 ↻ Syncing… 然后 ✓ Synced
# 期望：~/.jolli/vaults/<user-slug>/ 出现一个 git working tree

# Acceptance suite (Phase 5 CI)
npm run test:acceptance -w @jolli.ai/cli
```

人工 QA 触发 Tier 3：在两台机器分别改同一个 `.md` 文件、各自 commit，先后 push；后 push 那台触发 rebase → conflict → Tier 2 失败（或没配 key）→ Quick Pick / TTY prompt 弹出。

---

## 11. 参考

- **当前权威 backend 契约**：[`jolli-1316-aggregate-merge-design.md`](jolli-1316-aggregate-merge-design.md) (2026-05-18) — §3 aggregate merge spec、§5 backend validation、§8 db→git 首次迁移流程。**Client 端 Phase 5/6 实现以此为准**，主干设计与时序细节文档里的旧 endpoint shape 已被本文档覆盖。
- 主干设计（部分已过时，参考 §0.5）：[`vscode-plugin-memory-bank-final-plan.md`](vscode-plugin-memory-bank-final-plan.md)
- 时序细节（部分已过时，参考 §0.5）：[`vscode-plugin-memory-bank-sync-flow-en.md`](vscode-plugin-memory-bank-sync-flow-en.md)
- Backend 实际实现：[`jolli-338/backend/src/router/MemoryBankSyncRouter.ts`](../../jolli-338/backend/src/router/MemoryBankSyncRouter.ts) — 5 个路由（credentials / notify-push / ai-merge / legacy-content / complete-migration），auth + tenant 中间件全部跟 `/api/push/jollimemory` 一致
- 项目结构：[CLAUDE.md](CLAUDE.md)
- 关键现有代码：
  - [cli/src/core/StorageProvider.ts](cli/src/core/StorageProvider.ts) — 不修改
  - [cli/src/core/Locks.ts](cli/src/core/Locks.ts) — 提取 helper 到 LockPrimitives
  - [cli/src/core/GitOps.ts](cli/src/core/GitOps.ts) — `execGit` 复用
  - [vscode/src/util/StatusBarManager.ts](vscode/src/util/StatusBarManager.ts) — 重构 5-state
  - [vscode/src/views/SettingsHtmlBuilder.ts](vscode/src/views/SettingsHtmlBuilder.ts) — 追加 sync 段
  - [vscode/src/services/JolliPushService.ts](vscode/src/services/JolliPushService.ts) — `buildJolliApiHeaders` 是 `/api/mb-sync/*` auth 形状的权威参照