---
type: plan
slug: vault-single-doc-read-perf-f411eb1d
---

# Vault 单文档读取性能优化（方案 A）

## 背景
`VaultWriteAwareContentProvider.readDocument` 读 1 篇 vault 文档时，会通过 `repoReader.read()` → `readMirrorMarkdownFiles` 把整个 vault 中所有 `.md/.mdx` 文件用 `git show` 拉一遍（并发 8），然后只用 `.find(f => f.path === row.path)` 取 1 个。复杂度 O(N) per single-doc read，500 文件 vault 直接到秒/分钟级（实测 59 s ~ 3.2 min）。

## 目标
单文档读取从 O(N) 降到 O(1)：只 `git show <sha>:<path>` 1 次。
不动 `search`（确需全量），不动 `read()` 现有契约（其他调用方继续用）。

## 改动清单

### 1. `backend/src/services/space-content/VaultMirrorContentSource.ts`
- 给 `VaultMirrorRepoReader` 接口增加可选方法：
  ```ts
  readFile(
    path: string,
    pendingOverride?: ReadonlyArray<VaultMutation>,
  ): Promise<{ content: string; commitSha?: string } | undefined>;
  ```
- 在 `createVaultMirrorRepoReader` 中实现：
  - `ensureMirrorExists` + `resolveMirrorRef`
  - 先看 pending overlay（`collapseMutations`）：
    - delete → 返回 undefined
    - create/update → 返回该 mutation content（带 commitSha 若有）
  - 否则 `readMirrorFile(repo, sha, path)` 1 次，失败（路径不存在/git 错误）→ 返回 undefined 并 `log.warn`
- 不改 `read()` —— `search` 仍走全量。

### 2. `backend/src/services/space-content/VaultWriteAwareContentProvider.ts`
- `readDocument` 改为：
  - 拿 `pending` 与 `rows` 同前；
  - 文件夹分支不变；
  - 文档分支用 `repoReader.readFile(row.path, pending)` 替换 `repoReader.read(pending) + .find(...)`；
  - `blobSha` 不再依赖 file（单文件读无 blobSha），回退 `row.blobSha ?? undefined` —— 与现有代码 `file?.blobSha ?? row.blobSha ?? undefined` 行为等价（committed 行 `row.blobSha` 已在 `buildGitSpaceDocRows` 阶段填入）。

### 3. 测试
- `VaultMirrorContentSource.test.ts`：新增 `readFile` 用例
  - 直接读 git（mock `readMirrorFile` 被调一次）
  - pending update overlay 命中（不调 `readMirrorFile`）
  - pending delete overlay → undefined
  - 无 commit 仓库 → undefined（除非 pending create）
- `VaultWriteAwareContentProvider.test.ts`：`readDocument` 的 stub `repoReader` 增加 `readFile` 方法，断言 readDocument 调用的是 readFile 而不是 read。

## 非目标（留待后续）
- 方案 B：`repoReader.read()` 内容缓存（search 第二次起也快）
- 方案 C：`ensureMirrorExists` 的 fast-path 移出 Redis 锁

## 风险
- 极低：新方法、不动既有调用方。
- 测试桩需要补 `readFile`，但 `VaultWriteAwareContentProvider.test.ts` 已存在 stub 模式。