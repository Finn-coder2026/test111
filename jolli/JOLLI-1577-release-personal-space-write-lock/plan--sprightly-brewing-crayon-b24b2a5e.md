---
type: plan
slug: sprightly-brewing-crayon-b24b2a5e
---

# 重构 VaultWriteFlusher：用本地 git plumbing 替代 GitHub Contents API

## Context

`VaultWriteFlusher` 是 Personal Space (memory-bank vault) Web 端写入的唯一出口。当前实现对每个待写文件调用 GitHub Contents API：
- `GET  /repos/:o/:r/contents/:path?ref=...` 取当前 blob SHA
- `PUT` 或 `DELETE /repos/:o/:r/contents/:path` 提交

因此一次 N 文件的 flush 会消耗约 **2N 次 REST 调用**，撞上 GitHub 5000/hr 的速率上限只是时间问题。同时每个文件产生一个独立 commit，仓库 history 噪声大。

后端已经为每个用户 vault 维护了 `--mirror` 裸克隆 ([`JolliVaultGitMirror.ts`](backend/src/util/JolliVaultGitMirror.ts))，通过 `execFileAsync("git", …)` 调用本地 `git`，并用 `-c http.extraHeader=` 注入 installation token。本次重构把写入路径迁移到本地 git plumbing + 单次 `git push`，目标如下：
- 一次 flush 不论多少文件 = **1 次 git push**（git 协议带宽，不占用 REST 速率）
- 多文件聚合成 **1 个 commit**，history 干净
- 仅 provisioning 仍保留 REST 调用（一次性，无速率风险）

## Approach

### 写入方案：plumbing
在裸 mirror 上用 `hash-object → read-tree → update-index → write-tree → commit-tree → update-ref` 构造 commit，无需 worktree。`GIT_INDEX_FILE` 指向临时文件，操作互不污染。

### 并发模型：复用 per-space Redis 锁
保持现状：`flushPendingWrites` 已在 per-space Redis 互斥锁内运行（[VaultWriteFlusher.ts:110–158](backend/src/services/space-content/VaultWriteFlusher.ts#L110-L158)），同一 space 的 flush 天然串行，plumbing 临时 index 文件不会互相覆盖。

### 冲突处理：fetch + 重建 commit + 重试 1 次
以下三种情况都视为 "stale parent"，走同一条重试路径：
- `git push` 退出码非 0 且 stderr 含 `non-fast-forward` / `rejected` / `fetch first`
- 本地三参数 `git update-ref` CAS 失败（mirror 在我们 resolve parent 之后被另一路径推进）
- 提交前再次 `getBlobShaAtRef(parent, ...)` 复核时发现 parent 已动

处理：
1. `refreshMirrorBranch(branch)` 强制 fast-forward 本地 ref（见 §1 契约）
2. 用刷新后的 parent 重新跑一遍 plumbing 流程（**保留 §3 步骤 3 的 source-mutation 映射**，重新从 `VaultMutation[]` 构造 `changes`，因为新 parent 下 blob SHA / 存在性可能变化，旧 `changes` 可能已失效）
3. 再 push 一次
4. 仍失败 → 抛 `VaultPushRejectedError`，**原 `VaultMutation[]`**（不是 `VaultBlobChange[]`）回到 `failedMutations` 队列，等下个 flush 周期

> 备注：由于是裸仓库无 working tree，所谓 "rebase" 等价于"用新 parent 重新构造同一 commit"。两次冲突极少见——同一 space 服务端 flush 已被 Redis 锁串行化，唯一能造成 non-fast-forward 的是 plugin 端推送，重试一次足以覆盖正常场景。

## 关键文件

- [backend/src/util/JolliVaultGitMirror.ts](backend/src/util/JolliVaultGitMirror.ts) — 新增写侧 helpers
- [backend/src/services/space-content/VaultWriteFlusher.ts](backend/src/services/space-content/VaultWriteFlusher.ts) — 改造主循环
- [backend/src/services/space-content/VaultWriteFlusher.test.ts](backend/src/services/space-content/VaultWriteFlusher.test.ts) — 改 mock 边界
- [backend/src/util/JolliVaultGitHubApi.ts](backend/src/util/JolliVaultGitHubApi.ts) — 保留（provisioning 仍用）
- [backend/src/config/Config.ts](backend/src/config/Config.ts) — 增加 `VAULT_COMMIT_AUTHOR_NAME` / `VAULT_COMMIT_AUTHOR_EMAIL` / `VAULT_MAX_FILE_BYTES` / `VAULT_MAX_PUSH_BYTES`（uppercase env-style，匹配 [Config.ts:185](backend/src/config/Config.ts#L185) `configSchema.server` 现有约定）

## 实施步骤

### 1. `JolliVaultGitMirror.ts` 新增导出

所有 helper 都在已有的 `withRepoLock` 之内执行，复用现有的 `runGitInMirror`（如不存在则抽出一个统一封装 `cwd`、`timeout`、`maxBuffer`、`stdin` 的内部函数）：

```ts
export interface VaultBlobChange {
  readonly path: string;
  readonly op: "create" | "update" | "delete";
  readonly content?: string; // utf-8 文本，required for create/update
}

// 不变量：Space Web 端只有文本编辑入口（无图片/PDF 等二进制上传/编辑 UI），
//        所以 VaultWriteFlusher 永远不会收到二进制 mutation。
//        二进制资产只通过 plugin push 直接进入 vault，不经此路径。

export interface VaultCommitIdentity {
  readonly name: string;
  readonly email: string;
}

export interface PushResult {
  readonly newSha: string;
  readonly priorSha: string | undefined;
}

// 读：替代 fetchFileSha
export function getBlobShaAtRef(
  repoFullName: string,
  ref: string,
  path: string,
): Promise<string | undefined>;

// 单分支刷新（push 失败后用）
// 契约：使用显式 refspec `+refs/heads/${branch}:refs/heads/${branch}`
// 强制把本地裸 mirror 的分支 ref fast-forward 到远端最新。
// 默认 `git fetch origin <branch>` 只动 FETCH_HEAD，对裸 mirror 不更新
// `refs/heads/<branch>`，因此后续 `resolveMirrorRef(branch)` 拿到的还是旧值。
// 必须用 `+refs/heads/<branch>:refs/heads/<branch>` 的强制 refspec，
// 并在单测里断言 fetch 之后 `resolveMirrorRef(branch)` 反映远端 HEAD。
export function refreshMirrorBranch(
  repoFullName: string,
  branch: string,
  installationToken: string,
): Promise<void>;

// 核心：构造 commit 并推送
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

### 2. plumbing 实现细节

`buildAndPushCommit` 内部按以下顺序执行（全部在 mirror 目录、`GIT_DIR=.`）：

```sh
INDEX=$(mktemp -p "$TMPDIR" vault-index.XXXXXX)
export GIT_INDEX_FILE="$INDEX"
trap 'rm -f "$INDEX"' EXIT

# 1. 用 parent tree 填充 index；parent 不存在则空 index
if [ -n "$parent" ]; then git read-tree "$parent"; else git read-tree --empty; fi

# 2a. 对每个 create/update：git hash-object -w --stdin（content 以 utf-8 写入 stdin），收集 BLOB SHA
# 2b. 单次 git update-index --index-info，从 stdin 喂入聚合后的索引变更：
#       upsert  -> "100644 <BLOB>\t<path>\n"
#       delete  -> "0 0000000000000000000000000000000000000000\t<path>\n"
#     —— 关键性能优化：N 个路径只产生 1 次 fork/exec，不要每路径单独调 update-index

# 3. 构造 tree
TREE=$(git write-tree)

# 3a. 空提交守卫：如果 parent 存在且新 tree 与 parent tree 一致 → 直接返回，不 push
if [ -n "$parent" ] && [ "$TREE" = "$(git rev-parse "$parent^{tree}")" ]; then
  exit 0  # caller treats as no-op success
fi

# 3b. commit
COMMIT=$(GIT_AUTHOR_NAME=… GIT_AUTHOR_EMAIL=… GIT_AUTHOR_DATE=… \
         GIT_COMMITTER_NAME=… GIT_COMMITTER_EMAIL=… GIT_COMMITTER_DATE=… \
         git commit-tree "$TREE" ${parent:+-p "$parent"} -m "$message")

# 4. 先 push，远端 ACK 后再前进本地 ref（避免本地 mirror 跑在远端前面）
#    push 指定 commit 对象到远端分支；远端按 fast-forward 策略校验 parent。
git -c "$authHeaderArg" push origin "$COMMIT:refs/heads/$branch"

# 5. push 成功后本地 CAS：三参数 update-ref，parent 不匹配（mirror 在我们读到 parent
#    之后被另一路径推进）按 stale-parent 重试（见 §冲突处理）。
git update-ref refs/heads/"$branch" "$COMMIT" ${parent:-}
```

> **顺序很关键**：push 之前不要前进本地 ref。push 在 auth / network / branch
> protection / signed-commit 策略下都会失败，如果先 `update-ref`，
> [VaultWriteFlusher.ts:268](backend/src/services/space-content/VaultWriteFlusher.ts#L268)
> 之后的读路径会从 mirror 拿到一个**远端尚未接受的** commit，违反 flusher 不变量。
> push 失败时本地 ref 仍指向旧 parent，自然回到 stale-parent 重试路径。
>
> 失败分类：
> - push 非 0 + stderr 含 `non-fast-forward`/`rejected`/`fetch first` → stale parent，重试
> - push 非 0 + 其他 stderr（401/403/protected branch / signed commits）→ 立即抛 `VaultPushRejectedError`，**不**前进本地 ref
> - `update-ref` CAS 失败 → stale parent，重试（与 push reject 共用同一 handler）

**预估耗时（N=10 文件，单文件 ~50KB）**：本地 plumbing ~235 ms（read-tree ~10 + hash-object ×10 ~150 + update-index --index-info ~30 + write-tree ~30 + commit-tree ~10 + update-ref ~5）+ git push ~400 ms ≈ **~640 ms 总耗时**，对比当前 Contents API 路径 ~4000 ms（2N × 200ms HTTPS 往返），加速 5-6 倍。瓶颈在 push 的网络段。

幂等（调用方负责把所有 no-op 在 hash-object 之前剔除）：
- **create/update**：`getBlobShaAtRef(parent, path) === gitBlobSha1(content)` → 跳过
- **delete**：`getBlobShaAtRef(parent, path) === undefined`（路径在 parent 里就不存在）→ 跳过
- `changes.length === 0` 时直接返回，不进 plumbing。
- 兜底：§2 步骤 3a 的 "新 tree == parent tree" 守卫吸收任何边角无 op 情况（例如调用方漏判删除），避免产出空 commit。

### 3. `VaultWriteFlusher.ts` 改造

替换的代码块：
- 内部辅助：`fetchFileSha` ([424–437](backend/src/services/space-content/VaultWriteFlusher.ts#L424-L437))、`githubPutContents` ([439–464](backend/src/services/space-content/VaultWriteFlusher.ts#L439-L464))、`githubDeleteContents` ([466–476](backend/src/services/space-content/VaultWriteFlusher.ts#L466-L476))、`throwGithubApiError` ([513–524](backend/src/services/space-content/VaultWriteFlusher.ts#L513-L524))、`encodeRepoPath` ([538–543](backend/src/services/space-content/VaultWriteFlusher.ts#L538-L543))、`refreshMirrorWithRetry` ([478–501](backend/src/services/space-content/VaultWriteFlusher.ts#L478-L501))、`applyMutation` ([355–393](backend/src/services/space-content/VaultWriteFlusher.ts#L355-L393)) → **删除**
- 主循环 [219–266](backend/src/services/space-content/VaultWriteFlusher.ts#L219-L266) → **重写**

新主循环（在 `mintVaultRepoScopedToken` 之后约 line 202 位置）：

1. `await refreshMirrorBranch(repoFullName, branch, token)` — 取得最新 parent。
2. `parent = await resolveMirrorRef(repoFullName, branch)`。
3. 遍历 `mutations` 构造 `changes: VaultBlobChange[]` **并维护 `changeToMutation: Map<VaultBlobChange, VaultMutation>` 反向索引**（仅文本，详见 §1 不变量）；retry 与失败回灌都必须经由这张表回到原 `VaultMutation`，因为 `VaultBlobChange` 丢弃了 create 的 title、mutation 元数据等字段，而 `failedMutations` 队列存的是 `VaultMutation`（见 [VaultPendingWritesStore.ts:28](backend/src/services/space-content/VaultPendingWritesStore.ts#L28)）：
   - delete → `existingSha = await getBlobShaAtRef(parent, path)`
     - `existingSha === undefined` → 跳过（幂等：parent 里就没有该路径）
     - 否则 → `{ op: "delete", path }`
   - create / update → `content = encodeFileBody(mutation)`；`existingSha = await getBlobShaAtRef(parent, path)`
     - `existingSha === gitBlobSha1(content)` → 跳过（幂等）
     - `mutation.op === "create" && existingSha` → `failedMutations.push(mutation)`，沿用 `VaultCreatePathCollisionError` 语义
     - 其余 → `{ op: mutation.op, path, content }`，记入 `changeToMutation`
4. 若 `changes.length === 0` → 不 push，照常 `consumeAndRequeue`。
5. `commitMessage`：单文件沿用现有 `"Create/Edit/Delete <path>"` 文案；多文件用 `"Update <N> files"` + body 列出 paths。
6. `identity` 从 Config 读取（见步骤 5）。
7. 在 `options.refreshLock()` 之后调用 `buildAndPushCommit(...)`。stale-parent 时：
   - `refreshMirrorBranch` → `resolveMirrorRef` 取新 parent
   - **重新从原 `VaultMutation[]` 构造 `changes` 与 `changeToMutation`**（新 parent 下幂等判断结果可能变）
   - 二次 push 仍失败 → `changeToMutation.values()` 收集到的 `VaultMutation[]` 全部回灌 `failedMutations`，**不要**把 `VaultBlobChange[]` 入队。
8. 移除原 `refreshMirrorWithRetry` 调用——push 成功之后才前进本地 ref（§2 步骤 4–5），分支已经反映远端最新值，无需再 fetch。在 flush 末尾保留**一次** `refreshMirrorBranch` 做防御性同步，吸收 flush 过程中 plugin 端可能产生的推送。

### 4. 删除/保留清单

- **VaultWriteFlusher.ts 内** 上文列出的所有 GitHub REST helper、`encodeRepoPath`、`refreshMirrorWithRetry`：删除
- **`JolliVaultGitHubApi.ts`**：保留（[`JolliVaultProvisioningService.ts`](backend/src/services/JolliVaultProvisioningService.ts) 仍依赖它做一次性的 repo create / README cleanup）
- **`gitBlobSha1`**：保留（幂等比对依然要用）
- import 调整：移除 `GITHUB_API_BASE`、`githubHeaders` 引用

### 5. 大小限制防御

GitHub 仓库 / 文件硬限（与写入通道无关，但 push 比 Contents API 上限更宽，仍需主动拦截以免推坏远端）：

- **单文件 ≤ 100 MB**：在构造 `changes` 时检查 `Buffer.byteLength(content, "utf8")`，超出阈值的 mutation 直接进 `failedMutations`，抛 `VaultFileTooLargeError`（新错误类型，沿用 collision 的失败语义）。阈值通过 Config 暴露：`VAULT_MAX_FILE_BYTES`，默认 `95 * 1024 * 1024`（留 GitHub 100 MB 硬限的余量）。
- **单次 push 总字节**：累加 `changes` content 大小，超阈值则按顺序切分成多个连续 `buildAndPushCommit` 调用（每次仍是 1 个 commit）；切分以保留每个 mutation 原子性为前提（绝不拆开单文件）。阈值走 Config：`VAULT_MAX_PUSH_BYTES`，**默认 `256 * 1024 * 1024`（256 MiB）**。
  - 选这个值是因为 web 端写入路径只有文本编辑入口，正常 flush 远小于此；同时 `JolliVaultGitMirror` 当前 `GIT_TIMEOUT_MS = 120_000` ([JolliVaultGitMirror.ts:14](backend/src/util/JolliVaultGitMirror.ts#L14))、Redis 锁 TTL = 240s ([JolliVaultGitMirror.ts:68](backend/src/util/JolliVaultGitMirror.ts#L68))，单次 push 跑到 GB 级会直接超时 / 锁过期。
  - 如果未来真有大 push 场景，必须同步调整：(a) 调高 `GIT_TIMEOUT_MS`，(b) 在 push 进行中周期性 `options.refreshLock()` 续 Redis 锁。本次重构不实现这两条，因此阈值压低到 256 MiB 而非 1.8 GB。
- 入口校验放在 §3 步骤 3 构造 `changes` 之后，hash-object 之前，避免无效 blob 进入 mirror 对象库。

### 6. Config 新增

`backend/src/config/Config.ts` 的 `configSchema.server` 增加（uppercase env keys，与该文件 [line 185](backend/src/config/Config.ts#L185) 现有约定一致）：
- `VAULT_COMMIT_AUTHOR_NAME`（默认 `"Jolli App"`）
- `VAULT_COMMIT_AUTHOR_EMAIL`（默认 `"jolli-app[bot]@users.noreply.github.com"`）
- `VAULT_MAX_FILE_BYTES`（默认 `95 * 1024 * 1024`，单文件硬限防御）
- `VAULT_MAX_PUSH_BYTES`（默认 `256 * 1024 * 1024`，单次 push 拆分阈值；见 §5 取值理由）

通过 `vaultCommitIdentity()` 在 VaultWriteFlusher 内读出，传给 `buildAndPushCommit`。

## Verification

1. **单测** — 扩展 [`VaultWriteFlusher.test.ts`](backend/src/services/space-content/VaultWriteFlusher.test.ts)：把 `fetch` mock 换成 `JolliVaultGitMirror` 新导出的 mock。覆盖：
   - N 个 mutation → `buildAndPushCommit` 恰好被调用 **1 次**，传入的 `changes.length === N`
   - 幂等：所有 blob SHA 都命中 → `buildAndPushCommit` 完全不被调用
   - create-collision：`VaultCreatePathCollisionError` 仍按今天的方式抛出，队列保留
   - push 被拒一次后重试成功 / 被拒两次后整批进 `failedMutations`
2. **新增** `JolliVaultGitMirror.write.test.ts`：在 tmpdir 起一个真 `git init --bare` 仓库，验证 `buildAndPushCommit` 真的能写 blob/构造 commit/推到远端裸仓 (`file://` remote)，再用现有 `listMirrorFiles` / `readMirrorFile` 读回。覆盖 UTF-8 含 CJK 字符的文本 fixture，确保非 ASCII 路径与内容均无损。
3. **本地 e2e**：起后端，连续 `curl -X POST` 创建 + 编辑 + 删除三个文件，等 debounce flush；`git -C $JM_VAULT_MIRROR_DIR/<owner>/<repo>.git log --oneline <branch>` 应只见 **1 个新 commit**；GitHub 仓库 UI 的对应 commit 应包含多文件 diff。
4. **速率回归**：在 flush 路径打 metric/log，确认每次 flush 的 GitHub REST 请求计数 = 0（仅 git 协议流量）。

## Open Questions / Risks

- **Commit 身份**：默认 `Jolli App <jolli-app[bot]@users.noreply.github.com>`，但 GitHub 不会给未签名 commit 加 "Verified" 徽章。若需要 Verified，须做 GPG 签名（超出本次范围）。
- **Token scope**：现 `mintVaultRepoScopedToken` 已颁发 `contents: write`，git push over HTTPS 同样依赖 `contents: write`，无需调整 GitHub App 权限。
- **分支保护**：若用户 vault repo 启用了 "Require signed commits"，push 会被拒。Provisioning 流程默认不开启分支保护，但建议加一行注释提醒。
- **首次 push 边界**：新仓库 provisioning 时会产生一个含 README 的 initial commit，因此 `parent` 永远存在；若未来 provisioning 改为创建空仓，`buildAndPushCommit` 需走 `--empty` 分支。