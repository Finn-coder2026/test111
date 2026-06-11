---
type: plan
slug: convert-spaces-git-implementation-plan-156bd683
---

# 实施计划：Company / JolliMemory 空间转 git-backed

> 配套设计：[convert-all-company-personal-jollimemor-streamed-catmull.md](convert-all-company-personal-jollimemor-streamed-catmull.md)（下称"设计"）。本文件只讲**怎么落地**：分阶段、每阶段含任务 / 涉及文件 / 完成判据（DoD）/ 依赖。

## 落地总则

- **全程 kill-switch 门控**：`Config.GIT_BACKED_SPACES_ENABLED`（默认 false）。flag 关时 prod 行为零变化；只有迁移 job + 路由在 flag 开后才对 Company/JM 生效。
- **增量优先**：先**并存**加 `ownershipClass`/`doc_edits` 等新结构，**删字段/删表放到最后 cutover**（Phase 8）。每个 phase 可独立合并、独立测试。
- **顺序原则**：读路径先于写路径；provider 先于 factory 接线；迁移最后。
- **复用既有**（勿重造）：[JolliVaultGitMirror](backend/src/util/JolliVaultGitMirror.ts)、[VaultMirrorContentSource](backend/src/services/space-content/VaultMirrorContentSource.ts)、`buildAndPushCommit`、[VaultFlushScheduler](backend/src/services/space-content/VaultFlushScheduler.ts)、[JolliVaultTokenUtil](backend/src/util/JolliVaultTokenUtil.ts)、[JolliVaultProvisioningService](backend/src/services/JolliVaultProvisioningService.ts)。
- **测试**：每 phase 配单测/集成；实施期不跑 `npm run all`，最后统一由你执行。
- **"flag 关"= prod 无变化**；dev/test 中会**对测试空间临时开 flag** 跑端到端（各 phase DoD 里的"flag 开"均指此测试语境，非 prod 开通）。

---

## Phase 0 — 前置去风险（gating，先做）

| 任务 | 说明 | DoD |
|:--|:--|:--|
| **EFS + git 基准测试**（设计 §6 #6） | 在 EFS 实测 `ls-tree`/`git grep`/冷 `clone` 的 p50/p99，对比本地盘 | 出报告；EFS 不达标则改"本地盘 mirror + Redis 跨副本锁"方案，回灌设计 §6 |
| **删表前清依赖盘点** | 盘点 `git_space_docs`、`doc_drafts`、`sync_commits*` 全部消费者；**确认无线上 article 空间**（`git_space_docs` 删除以"其未发布"为前提，J） | 消费者清单 + article 空间存量确认，定 Phase 8 删除范围 |

**依赖**：无。**产出**：mirror 存储位置定论 + 删除清单。

---

## Phase 1 — Schema & 模型地基（flag 关，零行为变化）

| 任务 | 文件 | DoD |
|:--|:--|:--|
| Space 加 `ownershipClass` + binding`(ownershipClass,repoFullName,rootPath)`，**增量、保留** `backingType`/`metadata.vault` | [common/src/types/Space.ts](common/src/types/Space.ts)、[backend/src/model/Space.ts](backend/src/model/Space.ts) + migration | 字段可读写；旧字段不动 |
| 新建 `doc_edits` 表（`doc_id` PK FK→docs、`content`、`updated_user_ids` JSONB、`created_at`、`updated_at`） | `backend/src/model/DocEdits.ts` + `dao/DocEditsDao.ts` + migration | CRUD + upsert(按 doc_id) 单测过 |
| Config 加 `GIT_BACKED_SPACES_ENABLED`（默认 false） | [backend/src/config/Config.ts](backend/src/config/Config.ts) | boot 校验通过 |
| `docs` 备份工具（`pg_dump`/`docs_backup_pre_git`，逐租户） | 迁移脚本骨架 | 能对单租户 schema 生成可还原快照 |
| **`ensureRepoForSpace(space)`**（G）：泛化 [JolliVaultProvisioningService](backend/src/services/JolliVaultProvisioningService.ts)，按空间在 Jolli docs org 建/绑 repo、写 binding | 该 service | 任意空间可幂等建 repo + 落 binding（写/迁移的前置） |
| **凭据/token 供给**（F）：jolli org 的短时 installation token（设计 §6.1），复用 [JolliVaultTokenUtil](backend/src/util/JolliVaultTokenUtil.ts) 缓存 | token util 接线 | `resolveSpaceRepoAccess` 能拿到 scope 到 Jolli org 的有效 token |
| **Personal vault `ownershipClass`+binding 回填**（🔴，前移自 Phase 8）：为现有 vault 空间写 `ownershipClass='jolli'`、`metadata.vault.repo`→binding。**纯数据回填、factory 仍按旧判别器，行为不变**——但必须在 Phase 4 路由切换前完成，否则 Phase 4 会把 personal vault 误判为"未转换"→错路由 | 回填脚本 | 所有 personal vault 空间 `ownershipClass`/binding 就绪 |

**依赖**：Phase 0。**产出**：新结构 + repo 供给 + token + personal vault 回填就位、prod 无感。

---

## Phase 2 — 读路径（mirror + overlay，flag 关）

| 任务 | 文件 | DoD |
|:--|:--|:--|
| `resolveSpaceRepoAccess` 鉴权闸口（设计 §6.1） | `backend/src/services/space-content/SpaceRepoAccess.ts` | 跨 org/越权被拒；mirrorPath 由校验后 repoFullName 派生 |
| `DocEditsOverlaySource`：把 [VaultMirrorContentSource](backend/src/services/space-content/VaultMirrorContentSource.ts) 的叠加源从 Redis 抽象到 `doc_edits` | `backend/src/services/space-content/DocEditsOverlaySource.ts` | 叠加新建/编辑/删除的"读自己写"单测过 |
| 读目录树：`git ls-tree` 取结构（懒加载）+ join `docs.sort_order` 排序 + doc_edits 叠加 + Redis 树缓存 `space:tree:<slug>:<sha>`（`core.quotePath=false`） | 上面 + 缓存层 | 树正确、顺序来自 DB、CJK 路径不丢 |
| 读文档（`git show <sha>:<path>`，buffer 优先）；历史/diff（`git log --follow`/`git diff`） | provider 读方法 | 读自己写 + 历史正确、零 REST |
| **历史/diff 端点**（C，B7）：暴露 git 历史/diff 的 API，**与既有 [DocHistoryRouter](backend/src/router/DocHistoryRouter.ts) 对账**（复用/改造、勿重复造） | DocHistoryRouter | 前端历史视图可取数；无重复实现 |
| 二进制/图片：只列树、不展示不编辑 | 读方法分支 | 非 `.md` 仅出现在树、不可编辑 |
| **git→docs reconcile 核心原语**（🟠A，前移至此）：`git diff --name-status -M`→docs 同步（A/R/D/M）的**纯函数核心**，被**读路径富集、迁移基线、Phase 5 push 钩子**共用。读路径要靠它产出 `docs` 行才有 `sort_order`/`docid` 可 join | reconcile 核心模块 | 给定两个 sha 能正确算出 docs 增/改名/删 |

**依赖**：Phase 1。**产出**：能从 mirror 渲染空间（只读）；docs 富集（顺序/URL）依赖 reconcile 核心产出的 `docs` 行（测试时先 seed/迁移）。

---

## Phase 3 — 写路径（doc_edits 缓冲 + flush，flag 关）

| 任务 | 文件 | DoD |
|:--|:--|:--|
| `SpaceFlushScheduler`：30min 空闲防抖（窗口重置）、重启恢复、**按 `(doc_id,updated_at)` 快照精确清行**、co-author 归属 | `backend/src/services/space-content/SpaceFlushScheduler.ts`（蓝本 [VaultFlushScheduler](backend/src/services/space-content/VaultFlushScheduler.ts)） | 防抖/重启恢复/精确清行/co-author 单测过 |
| `GitBackedSpaceContentProvider`：内容写(create/update→doc_edits，**无锁不 423**)、结构写(rename/跨层级 move/folder→**立即 commit**)、delete(软删 deleted_at 即时 + git rm 搭 flush，**删除时冻结 `blobSha`+`deleted_commit_sha`**，K/§5.1)、reorder/brain(**纯 DB 不 commit**) | `backend/src/services/space-content/GitBackedSpaceContentProvider.ts` | 写/结构/DB-元数据各操作（设计 §4.1 ⑤–⑪ 写侧）逐一单测过；删除恢复信息已冻结（读 ⑤ Phase 2、搜索 Phase 6） |
| **move API 区分同级 vs 跨层级**（C）：确认/改 move 端点带够信息——同级→reorder(纯 DB)、跨层级→git path 变更 | move 端点 + provider | 两类 move 走对路径 |
| push 串行锁：per-`space_id` Redis SETNX；复用 `buildAndPushCommit` 的 stale-parent 重试 | provider/flusher | 同空间并发 push 不撞 non-fast-forward |
| `.jolli-folder` 占位逻辑（仅空文件夹；不变式：占位⟺夹内无文章） | provider folder 分支 | 空文件夹持久、加首篇即移除、删到空补回 |

**依赖**：Phase 2。**产出**：一个 jolli repo 能经 web 完成增删改名移序、定时 flush 成 commit。

---

## Phase 4 — Factory 路由接线（flag 关）

| 任务 | 文件 | DoD |
|:--|:--|:--|
| `forSpace()` 改**双判别器过渡路由**（🔴）：① `ownershipClass` **有值** → 两级 `ownershipClass`+`isPersonal`：personal→`VaultWriteAwareContentProvider`、非 personal jolli→`GitBackedSpaceContentProvider`、customer→B1；② `ownershipClass` **为空（未迁移的 DB/article 空间）→ 回退旧判别器** `metadata.vault`/`backingType`（沿用 Phase 1 保留的旧字段）。直到 Phase 8 删旧字段后才移除回退分支 | [SpaceContentProviderFactory.ts](backend/src/services/space-content/SpaceContentProviderFactory.ts) | 路由单测覆盖：新值四类 + 旧字段回退（personal vault 未误路由、DB 空间仍 Db） |
| `VaultWriteAwareContentProvider` 取 repo 源从 `metadata.vault` 改读 binding（行为不变） | [VaultWriteAwareContentProvider.ts](backend/src/services/space-content/VaultWriteAwareContentProvider.ts) | personal vault 回归测试过 |

**依赖**：Phase 3。**产出**：路由就绪；flag 开即可对单个测试空间端到端跑通（人工绑定 binding）。

---

## Phase 5 — reconcile + 第二写源（flag 关）

| 任务 | 文件 | DoD |
|:--|:--|:--|
| diff reconcile push 钩子：mirror 收到 commit 后调 **Phase 2 的 reconcile 核心**同步 docs，幂等。需 **per-space `last_reconciled_sha`**（🟠B）定 diff 区间（首次基线=迁移 commit）；"A 新增"按 path 查行须**正确处理软删行**、并确保 `docs(space_id, path)` 有索引（🟡E） | reconcile 服务（挂 mirror 刷新钩子）+ `last_reconciled_sha` 存储 | E2B push 后 docs 与树一致；rename 跟随；重复 webhook 不重复同步 |
| **跳过自推 push**（E）：记下本服务刚 flush/结构写 push 的 commit sha，webhook 命中即**跳过 reconcile**（那些变更 docs 已同步）；只对外部/E2B commit 跑 reconcile | reconcile 服务 + push 记录 | 自推不触发多余 reconcile、不误判 |
| `SpaceRegenerationJob`（B2）：E2B 浅 clone → 改文件 → push → reconcile；与 flush 共用 space_id 锁 | `backend/src/jobs/SpaceRegenerationJob.ts`（复用 [tools/jolliagent](tools/jolliagent)） | source 变更触发、docs 正确 reconcile |
| PushRouter：JM push → 按 ownershipClass → `doc_edits` → flush；**repo→folder = git 目录**（JolliMemoryRepoBinding 仅留路由映射） | [PushRouter.ts](backend/src/router/PushRouter.ts)、[JolliMemoryRepoBinding](backend/src/model/JolliMemoryRepoBinding.ts) | JM 文档落对应目录、commit 正确 |

**依赖**：Phase 3/4。**产出**：两条写源（web + E2B/JM）都进 git、docs 自动跟随。

---

## Phase 6 — 搜索（flag 关）

| 任务 | 文件 | DoD |
|:--|:--|:--|
| `SpaceSearchService`：`git grep`(mirror) + `doc_edits` FTS 合并、**按 docid 去重** | `backend/src/services/SpaceSearchService.ts` | 已提交 + 在途都搜得到、CJK 子串命中 |
| 搜索端点接线（C）：现有搜索 API 改走 `SpaceSearchService`（git-backed 空间） | 搜索 router | 前端搜索 UI 取数正常 |

**依赖**：Phase 2。**产出**：git-backed 空间可搜索（interim 方案）。

---

## Phase 7 — 站点构建只读方法（flag 关）

| 任务 | 文件 | DoD |
|:--|:--|:--|
| `GitBackedSpaceContentProvider` 实现 site 只读方法（listSiteArticles/getArticlesForSite/getSiteGenerationContent/getChangedArticles/checkIfNeedsUpdate），读自 mirror + draft | provider | Company 空间能发站点、changeset 用 commit sha 比对 |

**依赖**：Phase 2/3。**产出**：Company 空间转 git 后仍可发站点。

---

## Phase 8 — 迁移与 cutover（flag 开，分租户**分批执行**）

> **flag 是全局开关**（开=对所有租户的 Company/JM 生效）。若要真正"逐租户灰度"，需加 **per-tenant 允许名单**门控（D）；否则就是 A1 的"全量一次性"，下面的"分批"指**执行节流的批**、非 flag 灰度。

| 任务 | 文件 | DoD |
|:--|:--|:--|
| **per-tenant 灰度门控（D，可选）**：在全局 flag 之上加租户允许名单，控制开通节奏 | Config / 灰度表 | 能按租户分批开通；不开则全量 |
| `migrateSpaceToGit(space)`：导出存活 `docs`→`.md`（**不写 id**）→ 单 commit push → `resolveMirrorRef` 验证 → 翻 binding `jolli` → **把该空间 `docs.content` 置 NULL**（**不是删列**，B）；幂等 | `backend/src/services/SpaceGitMigrationService.ts` | 单空间迁移正确、可重跑、content 置空 |
| **迁移后一致性审计（H）**：核对该空间 git 树 vs `docs`（path/计数/无孤儿） | 审计脚本 | 树与 docs 一致才标完成 |
| `DbMigrationGuardedProvider`（泛化 [PersonalDbMigrationGuardedProvider](backend/src/services/space-content/PersonalDbMigrationGuardedProvider.ts)）：转换中冻结写(423) | provider | snapshot→stamp 间隙不丢写 |
| Personal vault：`ownershipClass`+binding 回填**已在 Phase 1 完成**（🔴）；此处仅在终态删字段步骤随大流删 `metadata.vault` | — | （回填见 Phase 1） |
| 多租户批量 job：逐租户 schema、事务外、**分批限速、断点续跑** | `backend/src/jobs/SpaceGitConversionJob.ts` | 全量转换可控、可恢复 |
| **最后一次性删字段/表（B：晚于回滚窗口）**：`docs.content` **列 DROP**（须在全租户迁完 + 回滚窗口关闭后；此前只置 NULL，保住"从 git 同步回 docs"的回滚能力）、`backingType`/`metadata.vault`（消费者改读 ownershipClass+isPersonal）、`git_space_docs`+其代码（连带改 GitSpaceIndexer/GitSpaceContentProvider/SiteConfigBuildIntegration/DocRouter/GitBackedSpaceJobs）、`doc_drafts`+`DocDraft.ts`、Redis pending 队列 | 多文件 + 终态 schema 迁移 | 编译通过、无悬空引用 |

**依赖**：Phase 1–7 全绿 + B3 消费者迁完。**产出**：Company/JM/Personal 全量 git-backed；**回滚**（列 DROP 前）= 关 flag + 强制 flush + 从 git 同步回 `docs`（content 列尚在）+ 路由回退（设计 §8）。

---

## 并行轨 FE：前端（A，与后端 phase 对齐）

后端 provider 沿用同一 `SpaceContentProvider` 接口，**多数现有 UI 调用免改**；但下列前端改动必须随对应后端 phase 落地：

| FE 任务 | 依赖后端 phase | 说明 |
|:--|:--|:--|
| 编辑器 **autosave → `doc_edits`**（高频自动保存，替代 save-on-blur 语义） | Phase 3 | 写入即时叠加可见；最长 30min 后落 git |
| **历史/diff 视图**（取代 [GapAnalysis.tsx](frontend/src/ui/changesets/GapAnalysis.tsx)，B7） | Phase 2（历史端点） | 走 git commit-history，非 changeset |
| 目录树渲染改走新 API（懒加载、顺序来自 DB） | Phase 2 | 与 ls-tree+sort_order 对齐 |
| **423 提示仅保留 personal vault**：Company/JM 编辑不再 423，去掉/调整相应提示 | Phase 4 | 避免对永不 423 的空间显示锁提示 |
| 回收站 UI（软删语义，复用现有） | Phase 3/§5.1 | 列表/恢复/永久清除 |
| 搜索 UI 接新端点 | Phase 6 | interim：git grep + FTS |

**单独前端 ticket，与后端 phase 并行推进、按依赖收口。**

## 并行轨：Changeset → git（B3，独立排期）

`sync_commits`/`sync_commit_files`/`sync_commit_file_reviews` + merge queue 的废除是**独立大工程**（消费者多：AgentChangeset/CollabSync/MergeQueue/DocMove/KnowledgeGraph…）。变更=jolli commit / customer PR；审查面=commit-history（B7，取代 [GapAnalysis.tsx](frontend/src/ui/changesets/GapAnalysis.tsx)）。**单独立 ticket 拆解**，不阻塞 Phase 1–8 主线，但需在 Phase 8 删表前完成对这些表的消费者迁移。

## 并行轨：可观测性（I）

随主线接入：**flush 延迟 / push 锁竞争 / GitHub REST 额度 / EFS 磁盘水位**（设计 §6）的指标与告警；迁移 job 进度与失败率。建议在 Phase 3（flush）、Phase 5（reconcile）、Phase 8（迁移）各埋点。

---

## 依赖与并行总览

```
Phase 0（去风险/盘点）
  └─ Phase 1（schema+模型）
       ├─ Phase 2（读）──────────┬─ Phase 6（搜索）
       │                          └─ Phase 7（站点只读）
       └─ Phase 3（写）─ Phase 4（路由）─ Phase 5（reconcile+E2B/JM）
                                              └─ Phase 8（迁移+cutover）← 需 1–7 全绿 + B3 消费者迁移
并行轨：FE（前端，按各 phase 收口）｜B3（Changeset→git，Phase 8 删表前收口）｜可观测性（埋点贯穿 3/5/8）
```

## 风险闸

- **Phase 0 EFS 不达标** → 切本地盘 mirror 方案（回灌设计 §6），不阻塞但改实现。
- **Phase 8 删表前** → 必须确认 `git_space_docs`/`doc_drafts`/`sync_commits*` 无遗漏消费者（Phase 0 清单）。
- **回滚窗口（🟡D）**：`docs.content` 列 DROP 前的观察期，建议 **1–2 个发布周期**；窗口内 content 仅置 NULL、列仍在，保住"从 git 同步回 docs"的回滚路径。窗口关闭后才执行列 DROP。
- **回滚随时可用**：cutover 前 flag 关即恢复；cutover 后（列 DROP 前）保留 `docs` 行 + git canonical，按设计 §8 回滚。

## 验证（每 phase + 总）

逐 phase DoD 见上；端到端按设计 §9：功能等价、draft 耐久、flush 正确（co-author/精确清行）、回收站、搜索、回滚、并发、鉴权 + 单测/集成（`SpaceContentProviderFactory.test.ts`、`DocEditsOverlaySource.test.ts`、`SpaceFlushScheduler.test.ts`、`PushRouter.test.ts`、迁移测试）。

> 实施期不跑 lint/build/test；统一最后由你执行 `npm run all`。
