---
type: plan
slug: personal-space-vault-git-gleaming-planet-ac6a8284
---

# 后续统一（2026-06-11 追加）：git-source 行构造 + marker 刷新

## Context

docId 统一、jrn 对齐（#3）、mirror 读层统一（#5 → `GitMirrorRead.ts`）落地后，剩余差异盘点出两个低成本高价值项，本计划覆盖：

- **#6 行构造统一**：`source:{type:"git"}` 扁平行的构造逻辑存在 4 份近似实现，行契约改动时容易漏改。
- **#7 reconciler marker 刷新**：vault reconciler 不刷新既有行的 blobSha/commitSha 标记（backing 的 `applyGitBackingDocTreeDiff` 有 `refreshDocMarker`），行数据会渐渐失真；这也是将来读路径统一（#4）和 lost-update 检测的地基。

**明确推迟**（不在本计划内）：history reader 工厂合并（DocHistoryRouter.test 的 mock 成本）、vault 批量读取换 `cat-file --batch`（动 VaultMirrorContentSource 及测试）、#4 读路径统一（标题语义分叉待产品拍板）。

## #6 行构造统一

新建 `backend/src/services/space-content/GitSourceDocRow.ts`，导出两个纯函数：

```ts
export interface GitSourceDocRowArgs {
	readonly spaceId: number;
	readonly path: string;            // 完整 git 路径
	readonly repo: string;
	readonly branch: string;
	readonly commitSha?: string;      // backing reindex / vault reconcile 传；web 建档不传（flush 前无 commit）
	readonly workBranch?: string;     // 仅 backing reindex 传
	readonly blobSha?: string;
	readonly title?: string;          // 覆盖默认 titleFromPath(path)（vault web 建档传用户标题）
	readonly contentType?: string;    // 默认 contentTypeFromExtension(path)
	readonly contentMetadata?: DocContentMetadata; // 额外字段，title/blobSha/gitCommitSha 标记后并入
	readonly parentId?: number;       // 仅 GitBackedTreeStructureWriter 透传 template.parentId
	readonly createdBy?: string;
	readonly updatedBy?: string;
}
export function buildGitSourceDocRow(args: GitSourceDocRowArgs): NewDoc;
export function refreshGitSourceDocMarker(existing: Doc, args: { commitSha: string; path: string; blobSha?: string }): Doc;
```

行 shape 规则（与现状逐字段一致）：
- `sourceMetadata = { repo, branch, ...(commitSha && {commitSha}), ...(workBranch && {workBranch}), path }`
- `contentMetadata = { ...(args.contentMetadata ?? {}), title: args.title ?? titleFromPath(path), ...(blobSha && {blobSha}), ...(commitSha && {gitCommitSha: commitSha}) }`
- `content: ""`、`docType: "document"`、`source: {type:"git"}`、jrn 不传（DAO 生成）

四个调用方变薄（**各自现有输出逐字段不变**，现有测试断言即守护）：
1. [GitBackingDocTree.ts](backend/src/services/GitBackingDocTree.ts) `buildDocumentDoc` → 传 commitSha+workBranch+blobSha；`refreshDocMarker` → 换用共享 `refreshGitSourceDocMarker`。
2. [GitBackedTreeStructureWriter.ts](backend/src/services/space-content/GitBackedTreeStructureWriter.ts) `buildDocumentRow` → 传 template 的 parentId/contentType/contentMetadata，不传 commitSha/workBranch/blobSha。
3. [VaultDocTreeReconciler.ts](backend/src/services/space-content/VaultDocTreeReconciler.ts) `buildVaultDocRow` → 传 commitSha+blobSha，createdBy/updatedBy = String(space.ownerId)。
4. [VaultWriteAwareContentProvider.ts](backend/src/services/space-content/VaultWriteAwareContentProvider.ts) `buildCreateRow` → 传用户 title/contentType/contentMetadata，不传 commitSha。

`adoptLegacyRow` 不并入（UPDATE 既有行、保 id/jrn/title，语义不同）。

## #7 reconciler marker 刷新

[VaultDocTreeReconciler.ts](backend/src/services/space-content/VaultDocTreeReconciler.ts) `runReconcile` 集合差加第三类动作：既有 git 行且 mirror blobSha ≠ 行的 `contentMetadata.blobSha` → `updateDoc(refreshGitSourceDocMarker(row, { commitSha: head, path, blobSha }))`。
- `VaultReconcileResult` 加 `refreshed` 计数；pendingPaths 照旧跳过；blobSha 相等不写（保幂等，二跑零写）。
- mb-sync/devtools/读路径触发点无需改动（result 透传）。

## 测试与验证

- 新增 `GitSourceDocRow.test.ts`（轻量：option 组合 → shape 断言，覆盖 4 种调用方参数形态 + marker 刷新）。
- [VaultDocTreeReconciler.test.ts](backend/src/services/space-content/VaultDocTreeReconciler.test.ts) 加 2 用例：blobSha 变化 → 行 marker 刷新且 `refreshed: 1`；未变化 → 零写。
- 4 个调用方的现有测试（GitBackingDocTree.test、provider 测试等）作为输出不变的回归守护，应全部原样通过。
- lint/build/test 由用户执行。

---

# Vault personal space 改用 docs 表真实 docId

## Context

Personal space 迁移到 vault 后，文档不进 `docs` 表：docId 是 `sha1(spaceId:path)` 合成的 31 位整数（[VaultMirrorContentSource.ts:475](backend/src/services/space-content/VaultMirrorContentSource.ts#L475) `syntheticRowId`），jrn 是合成的 `git_<12hex>` JRN，history 要靠 `(jrn, path)` 双参数寻址。而 git-backed space（JOLLI-1693 之后）的 docId 就是真实 docs 行 ID。本改动让 vault space 和 git-backing 在**身份层**对齐：docId/jrn = 真实 docs 行，history 走 `?docId=`。

**已确认的方向（用户拍板）：**
1. **只统一 docId** —— 不动 vault 的写模型（Redis 待写队列 + debounce 直接 push main + plugin/web 互斥锁），不引入 `space_content_backings` 行，不翻 `backingType`。mb-sync 插件契约零变化，无需 lockstep 发版。
2. **认领旧行** —— 迁移完成后旧 DB docs 行没被删（[MemoryBankSyncRouter.ts](backend/src/router/MemoryBankSyncRouter.ts) 的 complete-migration 只盖 `metadata.vault` 戳），首次建行时按路径匹配把旧行原地升级为 git-source 行，保留迁移前的 id/jrn；匹配不上的软删。
3. **懒回填 + 一次性脚本** —— 读路径发现 mirror HEAD 变化就 reconcile，另加一个 admin 脚本部署后批量跑一遍。

**行结构对齐 git-backing 的现有模式**（[GitBackingDocTree.ts:188](backend/src/services/GitBackingDocTree.ts#L188) `buildDocumentDoc`）：`source:{type:"git"}`、`sourceMetadata:{repo: metadata.vault.repo, branch:"main", path}`（无 workBranch）、`content:""`、`parentId:null`（扁平，文件夹仍合成）、树形仍来自 mirror。

**jrn 策略（review 后确定）**：`buildDocumentDoc` 不传 jrn 时 [DocDao.ts:704](backend/src/dao/DocDao.ts#L704) 会生成 slug 型 jrn——那会让所有 vault 文档的 jrn 一夜全变（前端按 jrn 寻址，运行中客户端会 404，持久化引用断裂）。`createDoc` 支持显式 jrn（`doc.jrn ??`），所以 **reconciler 建行时透传现行合成 `git_<12hex>` jrn**：只有 docId 从合成变真实，jrn 完全稳定。认领的旧行保留 legacy jrn（jrn 是 opaque 标识，两种形态混用无妨；删掉 `SYNTHETIC_GIT_SPACE_JRN_RE` 后没人再解析它的结构）。

## 改动项（按实施顺序）

### 1. 新建 `backend/src/services/space-content/VaultDocTreeReconciler.ts`（~300 行）
仿 [GitBackingDocTree.ts](backend/src/services/GitBackingDocTree.ts)，但用**无状态集合差**（按 path 对比 mirror blob 列表 vs 存活 git-source 行），不需要 SHA 对 diff、不需要新列：
- 输入：space、mirror HEAD、blob 列表（复用 [VaultMirrorContentSource.ts:409](backend/src/services/space-content/VaultMirrorContentSource.ts#L409) 的 `isHiddenVaultPath`/md 过滤）、存活行、Redis pending overlay（pending 覆盖的 path 跳过，防御性）。
- 单事务内：缺行 → `docDao.createDoc`（行构造克隆 `buildDocumentDoc` 的 vault 版）；多行 → `softDeleteWithTransaction`（与 git-backing reconcile 语义一致，rename = 旧行软删 + 新行，git-backing 本来也不跨 rename 保 id）。
- **认领 pass**（仅首次/有 source==null 存活行时）：mirror path（去 `.md`）匹配旧行 `path` 或 `slug`，命中则 UPDATE 原行（set source/sourceMetadata、清 content，id/jrn 不动）；未命中旧行软删。**实现时拿一个真实迁移过的 vault 验证插件的文件命名规则**（插件源码不在本仓库；`/legacy-content` 给了 slug+path 两个候选）。
- 幂等；Redis `vault:reconciled:{slug}` 存上次 reconcile 的 HEAD 作廉价 no-op 检查 + per-space in-flight 防抖（GET 路径触发 DB 写必须有这个守卫）。

### 2. 改 `VaultWriteAwareContentProvider.ts`（+150/-50）
- factory（[SpaceContentProviderFactory.ts:66](backend/src/services/space-content/SpaceContentProviderFactory.ts#L66)）注入 `docDao`。
- `createDoc`：原子入队后写真实 docs 行，返回真实行（删掉 [synthesizeDoc:481](backend/src/services/space-content/VaultWriteAwareContentProvider.ts#L481)）。
- `updateDoc`/`deleteDoc`：按真实 id/jrn 读行解析 path 再入队；delete 同时软删行。
- `readDocument`：行优先（行 → `sourceMetadata.path` → 现有 `repoReader.readFile`），合成 id 仅留给文件夹。
- `getTreeContent`/`search`：保留 mirror 合成树，但按 path 换入真实 id/jrn（移植 GitBackingWriteAwareContentProvider 的 `loadRealDocIdentitiesByFullPath` 模式）；树读取时若 HEAD ≠ Redis 标记则先 reconcile（懒回填入口）。
- Redis 与 Postgres 无法跨事务，crash 间隙由 reconciler 自愈。

### 2b. 改 `DocRouter.ts`（+5，review 新增——遗漏会直接回归）
[materializeGitBackedBodyIfNeeded:300](backend/src/router/DocRouter.ts#L300) 的 gate `isDocsTableGitBacking(space)` 加上 `|| isPersonalVaultSpace(space)`。vault 行落表后 `source.type==="git"` 且 content 为空，不放行的话按 id/jrn 直读（line 635/660 两处调用）会返回空 content。该函数注释明说 space-type-agnostic by design，改法符合原意；放行后 body 经 provider.readDocument（即步骤 2 的行优先读）物化。

### 3. 改 `MemoryBankSyncRouter.ts`（+30）
- `complete-migration`：盖戳后 await reconcile（初始建行 + 认领）。
- `notify-push`：ingest 后 await reconcile（vault 体量小，在 plugin lock TTL 内）。
- 端点请求/响应 schema 零变化。

### 4. 改 `DocHistoryRouter.ts`（+80/-150）
- [resolveGitBackingHistoryTarget:420](backend/src/router/DocHistoryRouter.ts#L420) 的 gate 现在是 `!isDocsTableGitBacking(space) || isPersonalVaultSpace(space)`——vault space（backingType="db"）本来就过不了第一个条件，所以是改成 `!(isDocsTableGitBacking(space) || isPersonalVaultSpace(space))`，而非仅删排除项。
- reader 分流：target 解析后按 space 类型选 `createVaultHistoryReader`（line 317）或 `createGitBackingHistoryReader`（line 446），`rowPath = sourceMetadata.path`。[line 443 注释](backend/src/router/DocHistoryRouter.ts#L443)明说 `rowPath` 参数就是为 vault reader 预留的——抽象层现成。
- detail 端点：`vault-<sha>` 前缀（line 1007）从 `?jrn=&path=` 改为 `?docId=`，复用 `resolveGitBackingHistoryTarget`（镜像 line 998 的 `git-backing-<sha>` 处理）。
- 删除 `(jrn, path)` 全套机制：`resolveGitSpaceForHistory`、`SYNTHETIC_GIT_SPACE_JRN_RE`、`dispatchGitSpaceHistoryList`、`resolveVaultReader`、parseListQuery 的 jrn 分支。前后端同发，无兼容窗口。

### 5. 前端（净 -100 行）
- [HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx)：vault 分支并入 git-backing 路径，`isSyntheticIdSpace` 门和 `(jrn,path)` 查询删掉，统一 `?docId=`。
- [Spaces.tsx:79-90](frontend/src/ui/Spaces.tsx#L79-L90)：删 `isLikelySyntheticVaultDocId` 启发式及 `checkAndSwitchSpace` 的 vault 跳过。
- [useSpaceTree.ts](frontend/src/hooks/useSpaceTree.ts)：`handleDocCreated` 不变（本来就缓存服务端返回值）；~762 行 vault 删除分支可顺手简化。
- 旧书签里的合成 docId 失效 → 走现有 first-doc fallback，发布说明里提一句。

### 6. 一次性回填脚本
admin/devtools 脚本：遍历所有 `isPersonalVaultSpace` 的 space，逐个跑 reconciler（懒回填同一入口，只是主动触发）。

### 7. git-source 行消费方审计（review 新增）
vault 行落表后，所有摸 `source.type === "git"` 的代码都可能看到它们。已确认安全的：三个 GitBacking* job（CommitScan/PublishScan/PushReindex）按 `isDocsTableGitBacking` 在 space 层过滤，vault space 不会被卷入；`getTrashContent`/`hasDeletedDocs` 返回空。需逐点过一遍的：SiteRouter、NextraGenerationUtil、SourceRouter、SpaceRouter、WorkflowSourceResolver、LinkSourceToSpaceTool、DocDao（多数因 personal space 不进 site/source 流程而无影响，但要验证；全文搜索看到 content:"" 行的行为与 git-backing 现状一致，不算回归）。

### 8. 清理
删 `synthesizeDoc`；`syntheticRowId` 降级为仅文件夹/overlay 用途并改注释；删 `Spaces.tsx` 相关注释。

## 不变的东西（明确不动）
- Redis 待写队列、VaultFlushScheduler/VaultWriteFlusher、plugin/web 互斥锁、`drainWebMutationsBeforeHandoff`。
- mb-sync 五个端点的契约。
- `JolliVaultGitMirror`、vault 不建 `space_content_backings` 行、`backingType` 仍是 "db"。
- 无 schema migration。

## 规模与风险
- **~15 个文件，净 +900–1200 行（含测试），约 1.5–2 人周。**
- 测试大头：`VaultWriteAwareContentProvider.test`（现在通篇断言合成 id）、`DocHistoryRouter.test` vault 分支、`MemoryBankSyncRouter.test` 加 reconcile 断言、新增 reconciler 测试（~400 行）、前端 HistoryPanel/Spaces 测试。
- 风险点：① reconcile 与 pending overlay 竞争（靠锁 + skip-pending 缓解）；② GET 触发 DB 写（in-flight 守卫）；③ create 时 Redis/PG 非原子（reconciler 自愈）；④ 认领的文件名映射规则需拿真实 vault 验证，验证不过就退化为新行（id 不保留，影响范围仅限外部引用）；⑤ git-source 行消费方审计（步骤 7）遗漏会出隐性回归——DocRouter 空 content 那类问题（步骤 2b）就是这一类，已在 review 中抓出一个，其余逐点核。

## 验证
1. 单测：reconciler（建行/软删/认领/幂等/skip-pending）、provider 行优先读写、history docId 路由。
2. 手动（用户自己的终端起服务，不从工具里起）：
   - 已迁移 vault space 首次打开 → docs 行自动建出、id 稳定、树正常。
   - web 建/改/删 doc → 行同步变化，flush 后 GitHub main 上内容一致。
   - 插件 push（notify-push）→ 新增/删除文件反映为行增删。
   - history 面板：vault doc 走 `?docId=`，列表/diff/rename 跟踪正常。
   - 认领验证：找一个迁移前后都有数据的 space，确认 id 没变。
