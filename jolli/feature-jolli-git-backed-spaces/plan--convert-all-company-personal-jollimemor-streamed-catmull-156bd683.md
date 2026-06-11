---
type: plan
slug: convert-all-company-personal-jollimemor-streamed-catmull-156bd683
---

# 设计方案：Company / JolliMemory 空间改造为 git-backed 存储

> **参照**：[Linear 项目 Git-based Spaces](https://linear.app/jolliai/project/git-based-spaces-3bff2971417a/overview) 为权威 spec，本 plan 以其为准。
> **已决/已对齐**：A1（本期**仅 Company/JM**，spec 的"全空间一律 git"为终态、本期不做）、A2（判别器 `ownershipClass`）、A3（transient `doc_edits` draft buffer、git 唯一事实来源）、A4（mirror eager 预建、不做 LRU）、A6（§6.1 鉴权）、B4-B5（**对齐 zoom**：复用 `docs` 表存身份、brain 进 `content_metadata`，评论 FK/URL **零改**、不建新表——§5.2）、B8（rename/move **立即提交** + commit 后更映射；外部靠 detection 兜底，zoom Round2#2）、B7（历史/diff 从 mirror 按 commit hash 算，git 原生·零 REST·无 DB 版本表，spec §5.2）、C1/#4（回收站 **软删 `docs.deleted_at`**，对齐 zoom、不建表、复用 DocDao）、C2（**本期** git grep + DB FTS 混合，RAG 留后续）、B3（Changeset `sync_*` + merge queue 废除 → 变更=commit/PR，审查面=B7 commit-history）、B2（Agent/E2B 再生成：sandbox 浅 clone → push → reconcile `docs`，§3.4）；A5 判为非冲突。
> **对齐 Zoom 文档（2026-06-02 权威版，Round1/2 决策日志）**：#1 身份/brain（复用 `docs`）、#2 草稿表（`doc_edits`/`docs.id` 键 + `updated_user_ids`）、#3 commit 作者（co-authors）、#4 回收站（软删 `docs.deleted_at`，blobSha 冻结 + `deleted_commit_sha` 双保险）、#5 读目录树（mirror `git ls-tree`、无 DB 树）、#6 rename 立即提交 —— **全部已按文档对齐**。customer/PR 路径（§4.3.1 同步循环 / §4.4 auto-merge / §7.4 customer-repo App）随 A1 扩范围时再做。
>
> **核心模型（A3，spec §4.3）**：git 是**唯一事实来源**；Postgres 只保留 **transient live-edit draft buffer**（`doc_edits`：`(doc_id, content, updated_user_ids)`，落盘即清），**绝不**长期存内容、不是变更日志、无 Redis pending 队列。一次 flush = 一次 commit = 一个版本，**30 分钟编辑空闲**后触发。

## 0. 模型与事实来源

- **git = 唯一事实来源**（spec §4.3）：所有 committed 内容只在 git；`git log` = 版本历史 / 审计 / 备份。Postgres **不**长期存文章内容。
- **DB 只是 transient live-edit draft buffer**（#2，zoom Round1#2）：表 `doc_edits` `(doc_id→docs.id, content, updated_user_ids)`，autosave、刷新不丢；**flush 后即清行**。它是编辑工作副本，既不是事实来源、也不是 changeset、不是变更日志。**无 Redis pending 队列**。
- **读 = EFS bare mirror 按 commit hash**；仅当某文档正被编辑时，把 draft buffer 叠加在 mirror 内容之上让编辑器看到在途状态（读自己写）。flush 后该文档真值回到 mirror。
- **写 = 30 分钟编辑空闲后 flush**：每次编辑重置计时器；**一次 flush = 一次 commit = 一个版本**。计时器到点必定提交（即使用户已离开），draft 永不丢弃。commit 作者 = 窗口内**所有编辑者**（co-authors，#3，`doc_edits.updated_user_ids`）。
- **判别器（A2）**：`ownershipClass: 'customer' | 'jolli'` + binding `(ownershipClass, repoFullName, rootPath)`，删 `backingType`/`metadata.vault`。**provider 路由是两级 `ownershipClass` + `isPersonal`**：personal-vault 与 Company/JM 同为 `jolli`，靠 `isPersonal` 分流到不同 provider（§1）。`jolli`→push `main`；`customer`→分支 + PR。
- **并发**：整文件 last-writer-wins（不引入 blob-SHA CAS）。
- **DB vs git 分层**：稳定身份 / brain / `doc_path` 映射 → DB（§5.2，仅作 URL/评论锚点）；**目录树 + 内容 + 历史 → git mirror**（`git ls-tree` 逐级 / 按 commit hash）。git 是内容与结构真相；**DB 不维护目录树、不存内容**。**`.md` 文件不记录任何 article id**——身份纯在 `docs.id`，由 diff reconcile 维持。
- **全局原则：绝不产生无内容变动的 commit**。每个 commit 必有真实内容改动；纯元数据（id / 排序 / brain）一律走 DB，不写进文件、不提交。这是"排序纯 DB""brain 不 commit""`.md` 不存 id"等一连串决策的共同根据。

> **范围（A1 已决）**：本期**仅 Company / JolliMemory**（均 Jolli 托管 → 本期只产生 `ownershipClass='jolli'`）。spec §3.1 的"所有 Space 一律 git"是**终态**、本期不做；**Personal vault 仅做小幅兼容改动**（接入 `ownershipClass`、由 `metadata.vault` 迁 binding，**保留现有 vault provider、不迁 `doc_edits`/30min-flush**，详见 §1）；customer/PR 那条尾巴（B1）随之落到后续。

---

## 1. Context（现状）

空间内容三条存储路径，路由集中在 [SpaceContentProviderFactory.forSpace()](backend/src/services/space-content/SpaceContentProviderFactory.ts#L16)：

- **DB-backed**（Company / JM / 未绑定 Personal）→ [DbSpaceContentProvider](backend/src/services/space-content/DbSpaceContentProvider.ts)：`docs` 表，TEXT 列存内容，Postgres FTS，功能完整。
- **Personal vault**（当前 `metadata.vault != null`）→ [VaultWriteAwareContentProvider](backend/src/services/space-content/VaultWriteAwareContentProvider.ts)：git 事实来源，bare mirror 读 + **Redis pending 覆盖** + 防抖 commit。其读/覆盖/防抖结构是本方案的蓝本。**本期只做小幅兼容改动，不重写这条路径**：
  - **判别器兼容（两级：`ownershipClass` + `isPersonal`）**：Personal vault 与 Company/JM **都是 `ownershipClass='jolli'`**（仓库都托管在 Jolli org 下），单凭 ownershipClass 分不开，**必须叠加 `isPersonal`**：`isPersonal` 且有 git binding → 现有 `VaultWriteAwareContentProvider`；非 personal 的 `jolli` → 新 `doc_edits`/flush provider（§3）。`isPersonal` 列本就存在，零新增。
  - **数据迁移（轻）**：把现有 `metadata.vault.repo` 平移到新 binding `(jolli, repoFullName, rootPath)`；Personal vault 内容已是 git，**无需内容迁移、不建 `doc_edits`**。
  - **provider 行为不变，但取 repo 源改 binding**：仍走 `VaultWriteAwareContentProvider`（Redis pending + 防抖 + 423），**本期不迁 `doc_edits`/30min-flush**。**唯一改动**：它内部取仓库从 `space.metadata.vault.repo` 改读新 binding（因 `metadata.vault` 已删）——行为零变化，只换了 repo 来源与判别字段（解决"provider 不变 vs 删 metadata.vault"的矛盾）。
  - 这样删 `backingType`/`metadata.vault` 是安全的——所有读这两字段的消费者（SpaceRouter/SiteRouter/DocRouter/权限服务等）一并改读 `ownershipClass`（+ 需要时 `isPersonal`），是**机械式判别器替换**，非行为变更。
- **Article git**（`backing_type='git'`）→ [GitSpaceContentProvider](backend/src/services/space-content/GitSpaceContentProvider.ts)：客户仓库只读。

**目标**：让 Company/JM 空间以 git 为内容存储引擎（版本历史 + 耐久备份），draft buffer耐久化以防丢编辑，且不引入额外并发复杂度。

---

## 2. 总体架构：git 唯一真相 + EFS mirror 读 + draft buffer

```
            写路径                                      读路径
   Web 编辑 / JM 推送                          列目录 / 读文档 / 历史 / diff
        │                                              │
        ▼                                              ▼
  autosave → doc_edits        ┌──── EFS bare mirror（按 commit hash：ls-tree/cat-file）
  （transient buffer，落盘即清）      │        └─ Redis 树缓存 key=slug:commitSha
        │  重置 30min 编辑空闲计时器    │
        ▼                            └──── 编辑中文档：叠加 doc_edits（读自己写）
  flush（30min 空闲后）：
   经 git plumbing 把 buffer 内容直接提交（hash-object→write-tree→commit-tree，bare mirror 无 worktree）
        │   └─ jolli repo：commit & push main（本期唯一路径）
        │      〔customer repo：分支 + 开 PR —— 终态 B1，本期外〕
        ▼ push webhook 刷新 mirror，清 buffer 行
   GitHub 仓库（Jolli docs org / 客户 repo）  ← 唯一事实来源 + git log 历史
```

- **读（A4，spec §4.2）**：mirror 在 **Space 绑定 repo 时 eager 预建**（冷 mirror 被设计消除，首读不等 clone）；push webhook 后台 `git fetch`；**serve-stale-while-revalidate**——读永远立即返回当前 mirror、刷新走后台；周期性 `git fetch` 兜底漏掉的 webhook。读零 GitHub API。
- **列目录**走 mirror `git ls-tree`（逐级懒加载，§4）；**读内容 / 历史 / diff** 也走 mirror。**DB 不参与读、不维护树**。
- **写（两源）**：① web 交互编辑 → `doc_edits` → 30min flush（§3.1）；② Agent/E2B 再生成 → 独立 job 直接 push + reconcile `docs`（§3.4）。
- **git 写者**：flush 调度器 + Agent/E2B job（B2，§3.4）；本期无 customer/外部 push，写源可控。
- **判别器（A2）**：`ownershipClass` 分流（见 §0）。

---

## 3. Flush 调度器（30min 编辑空闲 → 一次 commit）

### 3.1 生命周期

```
编辑 → autosave 写 doc_edits（doc_id, content, updated_user_ids, updated_at）
   │  重置该 Space 的 30min 编辑空闲计时器（每次编辑都重置）
   ▼ 触发：空闲 ≥ 30min（窗口内再编辑则重置计时器）
flush(space)：
   1. 取该 Space 全部 draft 行
   2. 经 git plumbing 把 buffer 内容写成 commit（`hash-object`→`update-index --index-info`→`write-tree`→`commit-tree`，**bare mirror 无 worktree**，复用 [buildAndPushCommit](backend/src/util/JolliVaultGitMirror.ts)）；仅 content；rename/move **不在此**——已即时提交，§5.2；删除走 C1
   3. 提交：jolli→commit & push main（本期唯一；customer→分支+PR 属终态 B1、本期外）
   4. push webhook 刷新 mirror；**按快照精确清行**（#6）——只删 `(doc_id, updated_at)` 与第 1 步快照一致的行。flush 期间到达的新编辑会让 `updated_at` 前进 → 不删、留待下次 flush；**绝不按 space 一刀切删**，否则无锁编辑（⑤⑥）在 flush 进行中的写会被静默丢弃
```

> **一次 flush = 一次 commit = 一个版本**：按整个编辑会话空闲防抖（非每次保存/失焦），避免持续编辑刷出大量版本。计时器到点**必定提交**（即使用户已离开），draft 永不丢弃（spec §4.3 / §9.2-2）。

### 3.2 重启恢复（便宜且必须）
draft buffer 在 Postgres 耐久，重启不丢编辑。启动扫 draft 行：`now - updated_at ≥ 30min` 立即 flush，否则按剩余时间重排计时器。

### 3.3 最长滞留封顶（本期不实现）
理论缺口：**持续编辑的热文档**空闲计时器一直被重置 → 迟迟不 flush → 内容暂时只在 Postgres `doc_edits` buffer（仍耐久、不丢，只是没进 git）。本期**不处理**，保持 flush 触发逻辑单一（纯 30min 空闲）。需要时再加一条 `OR now - oldest_draft_at ≥ N 小时` 封顶即可（`doc_edits.created_at` 已为此预留）。

### 3.4 另一条写源：Agent / E2B 再生成（B2，spec §4.3 Origin A）

source 变更触发的批量多文件再生成，**不走 draft buffer / flush**，而是独立 job：

```
source 变更 → webhook → job：
   ├─ 起 E2B sandbox
   ├─ git clone --depth=1 --single-branch <repo>   ← 浅 clone 默认分支，不复用 EFS mirror（git 协议，0 REST）
   ├─ 在 sandbox FS 改文件（create/update/delete article；复用 tools/jolliagent）
   ├─ commit & push main（jolli；customer→PR 随 B1 本期外）
   ├─ push webhook 刷新 EFS mirror
   └─ reconcile `docs`：push webhook 刷新 mirror 后跑 **diff reconcile**（`git diff --name-status -M`，A→insert/mint、R→更 path、D→软删、M→不动）——**权威定义见 §3.6**
```

- **为何浅 clone 而非 mirror**：mirror 是读/历史/diff 缓存；写 job 只需默认分支 tip 来改+推，浅 clone 最省，两份 git 副本清晰分离（spec §4.3）。
- **reconcile 是硬性义务**：否则 rename（B8）/ 身份映射漂移；新增 article 需 `docs` 行来挂 URL/评论（目录树本身从 mirror 现算，不受影响）。
- **与 web flush 互斥**：同 Space 的 job push 与 flush 共用 §6 的 `space_id` 串行锁，避免并发 push 撞 non-fast-forward。

### 3.5 所有 commit / PR 产生流程（changeset 的 git 原生替代全集）

git 模型里**一切变更都最终化为一个 commit 或一个 PR**——这就是 changeset 的完整替代。下表罗列**全部产生来源**；两条底层落地路径（直推 commit / PR）的完整步骤见表后。

| # | 变更来源 | 缓冲方式 | 触发时机 | **jolli 产物** | **customer 产物**（B1 本期外） | reconcile `docs` |
|:--|:--|:--|:--|:--|:--|:--|
| A | **人工内容编辑（web）** | `doc_edits` 缓冲 | 30min 编辑空闲 flush（§3.1） | commit → push main（co-authors） | PR | 否（id 已知） |
| B | **JM 自动推送** | `doc_edits` 缓冲 | flush（§3.1，[PushRouter](backend/src/router/PushRouter.ts)） | commit → push main | —（JM 恒 jolli） | 否 |
| C | **rename / 跨层级 move（结构）** | **不缓冲，立即** | 操作即时（§4.1 ⑦⑧） | `git mv`(或 rm+add) + commit → push main，commit 后更 `docs.path` | PR | 是（更 path） |
| D | **删除 / 回收站** | 走 flush | flush（§4 / C1） | `git rm` commit + 软删 `docs.deleted_at` | PR | 是（软删行） |
| E | **Agent / E2B 再生成**（source 变更批量） | **不走 `doc_edits`**，独立 job sandbox | source webhook（§3.4） | commit → push main | PR | **是**（新增插行/删软删/改名更 path） |
| F | **brain 编辑 / reorder / 同级 move**（纯展示·配置） | — | — | **不产生 commit/PR**（只改 `docs`：`content_metadata` 或 `sort_order`） | 同 | — |
| G | **customer repo 外部推送**（人/CI 直接改库） | — | merge/push webhook | — | **非我方产生**：webhook → reconcile（B1 本期外） | 是 |

**PR vs commit 决策规则（已定，按 repo 归属一刀切）**：
- **customer repo → 一律 PR**——Jolli 无直推权，变更经客户审查 + auto-merge（spec §4.3.1 / §4.4）。本期外（B1）。
- **jolli repo → 一律直接 commit → push main**——Jolli 自管、无审查门、**不开 PR**。本期 jolli-only，所以**本期所有变更都是直推 commit**。

**底层路径一：直推 commit（jolli）**
```
变更（doc_edits flush / 即时 git mv / job 改文件）
  → buildAndPushCommit（plumbing：hash-object→update-index→write-tree→commit-tree，bare mirror 无 worktree）
  → push main（stale-parent 则刷新 parent 重试一次，§6）
  → push webhook 刷新 EFS mirror
  → 清已提交 `doc_edits` 行 / 更 `docs.path` / 写回收站索引（按来源）
```

**底层路径二：PR（customer，B1 本期外，列出以备终态）**
```
变更 → 提交到 per-Space 工作同步分支（spec §4.3.1）
  → 开 / 更新 PR（REST）
  → 客户审查 → auto-merge（spec §4.4）
  → merge webhook 刷新 mirror → reconcile `docs`
```

### 3.6 文件 ID 与 docs reconcile（git → DB 的唯一权威同步）

`docs.id` 是稳定身份（URL / 评论锚点），git 树是结构真相，两者由 reconcile 保持一致。按变更**来源**分两个入口——**web 操作我们自己发起、当场知道 id 与动作，直接维护 docs（无需检测）**；**外部/Agent push 进来的才需 diff 检测**。

**入口一：web 界面操作（已知 `docs.id`，直接维护 `docs`，无检测、无二次提交）**
- **新增 add**：`INSERT docs` 当场拿 `docs.id`（⑤）→ 内容进 `doc_edits` → flush 提交新文件。id 即刻可用、URL/评论即通。
- **重命名 rename**：已知 id → `git mv` 立即 commit + **直接更该行 `docs.path`**（无需 rename 检测，因为是我们发起的）；仅改标题则改 frontmatter `title`（⑦）。
- **移动 move（两种）**：① 同级换位置 → **不碰 git**，等同 reorder（只改 `docs.sort_order`，⑩）；② 跨层级 → git 路径变化（旧路径删 + 新路径增，一次 commit）+ 更 `docs.path`，**保留同一 `docs.id`**（⑧，URL/评论不断）。
- **删除 delete**：**当场软删 `docs.deleted_at`**（树即时隐去，overlay 反映）+ `git rm` 搭下次 flush 提交（⑪）。
这些**全程无 diff 检测、无回写、无二次提交**——id 与动作在请求里就是已知的。

**入口二：mirror 收到外部/Agent 新 commit 后的 diff reconcile（backstop 权威）**
凡 mirror fetch 到**非 web-flush 来源**的新 commit（Agent/E2B job、customer 外部 push），跑
`git diff <旧HEAD> <新HEAD> --name-status -M`（开 rename 检测），逐条同步 `docs`：

| git 变更 | docs 动作 |
|:--|:--|
| **A 新增** | 该 path 无对应行 → `INSERT docs` 行、mint `docs.id` |
| **R 改名**（git -M 配对 old→new） | 更对应行 `path`，**`docs.id` 不变** → URL/评论不断 |
| **D 删除** | 软删对应行（`deleted_at`） |
| **M 修改** | 内容在 git，docs 不动 |

- **幂等**：已存在 path 不重复 insert；reconcile 是 git→docs 的**单一权威**，无论谁 push 都把 docs 拉回与树一致。
- **无二次提交**：reconcile 纯 DB 写，**不把 id 写回文件、不再 commit**（这正是 review-C 担心的环节——本模型不存在）。
- **身份只在 DB，`.md` 文件不记录任何 article id（已定）**：identity = `docs.id`，由 diff reconcile（入口二）维持与 git 树一致；文件本体保持干净、不含 id。理由之一：把 id 写回文件会产生一次**无内容变动的 commit**（只改一行元数据、无真实内容）——**本设计严格禁止无内容 commit**。
- **rename 漏检的代价（接受）**：`git -M` 在"改名 + 大改"时可能误判 D+A → 旧 id 软删、新 id 重 mint → 旧 URL 断链。本期入口二只有**可控的 E2B**（无 customer 外部 push，B1 本期外），漏检面小、可经孤儿重链补救，故接受。

---

## 4. 读路径与功能等价（含必须点名的两个后果）

读 = EFS mirror（按 commit hash）；编辑中的文档叠加 `doc_edits`。沿用现有 vault provider 的「mirror 读 + 草稿叠加」机制（[VaultMirrorContentSource](backend/src/services/space-content/VaultMirrorContentSource.ts)），叠加源从 Redis pending 换为 `doc_edits`。

| 功能 | 实现机制 | 说明 |
|:--|:--|:--|
| 读目录树 | mirror `git ls-tree HEAD`（顶层，子目录为 `tree` 条目**不展开**）；下钻用 `git ls-tree HEAD <path>/` 或 `HEAD:<path>` **逐级懒加载**；Redis 缓存 `space:tree:<slug>:<sha>`；新建未 flush 的 doc 由 draft 叠加补上（读自己写） | **已对齐 zoom §4.2**：树从 mirror 合成、**无 DB 树行**（删 `git_space_docs`） |
| 读文档 | `git show <sha>:<path>`，编辑中则 draft 优先 | 读自己写 |
| 二进制 / 图片等非 markdown | **只在目录树列出，不展示、不编辑**（仅 `.md` 文档可读可编辑）；迁移/reconcile 把它们当**不透明 blob**——`docs` 行只挂身份+path，不进 `doc_edits`、不参与内容读/写 | #4 已定：本期不做图片预览/编辑；如需可后续加只读预览 |
| 创建/更新 | 写 draft 行 | 即时可见；最长 30min 后落 git |
| 删除/回收站/恢复 | 删除=**软删 `docs.deleted_at`** + `git rm`（内容留 git 历史）；列表=`WHERE deleted_at IS NOT NULL`；恢复=`git cat-file blob <blobSha>` 重建 + 清 `deleted_at`（同 id，评论/URL 还魂） | **#4 已定（zoom 软删）**：不建 trash 表，复用 DocDao 软删/恢复（§5.1） |
| 重命名/跨层级移动/文件夹 | **立即提交**（git mv / rm+add + 本地 commit，**绝不缓冲**），commit 后更 `docs.path`；jolli→即 push main。外部改名靠 git rename detection 兜底（§3.6） | **B8 已定（zoom Round2#2）**：web 已知 id 直接更映射（§3.6 入口一）；移动拆两种见 ⑧ |
| 同级位置移动 | **不碰 git**：等同 reorder，只改 `docs.sort_order`（⑩） | 同 brain，纯 DB 展示操作 |
| 排序（reorder） | **纯 DB，不进 git**：沿用现有 `docs.sort_order` + DocDao reorder；读目录树 join sort_order | 高频纯展示操作，进 git 会污染历史（同 brain） |
| 评论 | `comment.doc_id → docs(id)` FK **一字不改** | **#1 对齐 zoom**：复用 `docs`，评论零改（§5.2） |
| docid / URL 解析 | `?doc=<id>` → `docs.id` → `path` → mirror 读内容 | URL **零改** |
| 草稿 | 旧 `doc_drafts` 表**废弃删除**（#f）；"草稿/在途编辑"的角色由新 `doc_edits` live-edit buffer 承担 | 见 §5 / §7 |
| 站点构建 | site 只读方法读自 mirror + draft | — |
| JM 推送 | [PushRouter](backend/src/router/PushRouter.ts) 按 `ownershipClass` → 写 draft buffer | — |
| 历史 / diff 🎁 | 全部从 EFS mirror 按 commit hash 算：`git log` / `git diff-tree --name-status <sha>` / `git diff <sha>^ <sha> -- <path>` | **B7 已定**（spec §5.2）：git 原生，**零 REST、无 DB 版本表**；本期 jolli-only 无 PR 视图（B1 本期外） |

### 4.1 各操作完整流程（逐操作步骤）

**全操作通用前置**：① 先过 `resolveSpaceRepoAccess`（§6.1）鉴权拿 `{repoFullName, credential, mirrorPath}`；② 写操作分**三类**：
- **内容写**（create/update）→ `doc_edits` 缓冲（**纯 DB upsert，无锁、永不 423**——编辑要持久且永不被 git 操作阻塞，这正是 buffer 取代 Redis pending 的意义）+ 30min/封顶 flush 成 commit（§3.1），靠叠加反映（读自己写）。
- **结构写**（rename/move/folder）→ **立即**在本地 bare mirror 上 git plumbing 成 commit 再 push，持 §6 per-`space_id` **push 锁**与 flush 互斥；本地 mirror 先含新 commit → 读即刻反映。
- **DB 元数据写**（reorder/brain）→ **只改 `docs` 行、绝不产生 commit/PR、不碰 git**。这类是高频纯展示/配置操作，进 git 会污染历史。

> **锁模型只在 git push 这一层**：Company/JM 的内容缓冲、reorder/brain 都是 DB 写、**不取 git 锁**；只有 flush 与结构写的**实际 push** 取 §6 per-`space_id` 串行锁。**423 是 Personal vault 专属**（设备插件 sync ↔ web 编辑争同一 repo，必须互斥；保留其现有 [VaultSyncLockStore](backend/src/services/space-content/VaultSyncLockStore.ts) 行为，§1）——Company/JM **没有设备插件、内容写绝不 423**。

#### 读操作

**① 读目录树**
1. 解析当前 commit `sha = resolveMirrorRef(HEAD)`。
2. 查 Redis 缓存 `space:tree:<slug>:<sha>`；命中即返回。
3. 未命中：`git ls-tree -c core.quotePath=false <sha> [<path>/]`（顶层或下钻一级，**懒加载**，子目录为 `tree` 条目不展开）取**结构**；写缓存。
4. **顺序来自 DB**：join `docs.sort_order`（按 `docid`/path 对应），同父级内 `ORDER BY sort_order ASC` 排列——git 给结构，DB 给顺序（reorder 不进 git，见 ⑩）。
5. 叠加 `doc_edits`：本 Space 中尚未 flush 的**新建**文档补进树、被删的隐去（读自己写）。

**② 读文档**
1. `?doc=<id>` → `docs.id` 行 → 取当前 `path`。
2. 若该 doc 在 `doc_edits` 有在途行 → 直接返回 buffer `content`（读自己写）。
3. 否则 `git show <sha>:<path>`（单文件快路径）返回内容（`.md` 不含 id，内容即正文）。

**③ 搜索** → 见 §后果①（`git grep` over mirror + `doc_edits` FTS 合并）。

**④ 历史 / diff**
1. 文档历史：`git log --follow -- <path>`（`--follow` 跨 rename）。
2. 版本 diff：`git diff <sha>^ <sha> -- <path>` / 整 commit `git diff-tree --name-status <sha>`。全部 mirror 本地算，**零 REST、无 DB 版本表**（B7）。

#### 内容写（经 `doc_edits` 缓冲 → flush）

**⑤ 创建文档**（**无锁、不 423**）
1. 鉴权（`resolveSpaceRepoAccess`，§6.1）。
2. 在 `docs` 插入新行，分配 `docs.id`（= 稳定 `docid`）；`path` = 目标路径 + `.md`。
3. 写 `doc_edits`（`doc_id`、初始 `content`、`updated_user_ids=[me]`、`created_at`）。（本期①不写 frontmatter docid，§3.6。）
4. 即时可见（叠加）；重置 30min 计时器；最长封顶后 flush 成 commit（§3.1）。flush 时才取 push 锁。

**⑥ 编辑 / 更新（含 autosave）**（**无锁、不 423**）
1. 鉴权。
2. upsert `doc_edits`（按 `doc_id`）：覆盖 `content`、把当前用户并入 `updated_user_ids`、刷新 `updated_at`。
3. 重置计时器；读自己写经叠加生效；flush 时合并为一次 commit（取 push 锁），作者 = 窗口内 co-authors（#3）。

#### 结构写（立即提交，不缓冲；持 per-Space 锁）

**⑦ 重命名**
- 仅改标题（不改文件名）：改 frontmatter `title` → 立即 commit。
- 改 slug/文件名：`git mv <old>.md <new>.md` → 立即 commit → push → 更该行 `docs.path`。`docs.id` 不变（web 已知是同一文档），URL/评论不断。

**⑧ 移动（move，两种，区别在于改不改 git）**
- **(1) 同级位置变化**（同一父目录内换顺序）→ **不碰 git**，本质就是 reorder：只改 `docs.sort_order`（⑩），git 路径/树不变。
- **(2) 跨层级移动**（换父目录 / 改路径）→ git 路径变化，**git 机制 = 旧路径删 + 新路径增**（git rm old + add new，一次 commit → push）。**但 web 已知是同一文档 → 保留同一 `docs.id`、只更 `docs.path`**（已定）；移动后旧 URL（`?doc=<id>`）/评论照常有效，与 rename 一致。

**⑨ 创建文件夹**（占位标记 = `.jolli-folder`，**仅"否则会空"的文件夹才需要**）
git 无目录原语，目录由文件 path 隐含。不变式：**`.jolli-folder` 存在 ⟺ 该文件夹当前无文章**。
1. **建文件夹 → 随即加文章**（最常见）：文章 path 自动产生该目录，**不写占位**。
2. **空文件夹**（建了暂不放文章）：提交 `.jolli-folder`（可顺带存文件夹标题等元数据），让空目录在 git 树里存在。
3. **空 → 加入首个文章**：目录已由文章 path 维持 → **移除 `.jolli-folder`**。
4. **删到空**（删掉夹内最后一个文章但保留文件夹）：补回 `.jolli-folder`。

（占位的增/删都是**真实树变更**，不违反"无内容 commit"原则。`.jolli-folder` 优于 `.gitkeep`：可承载文件夹元数据。）

#### DB 元数据写（只改 `docs` 行，**不产生 commit/PR、不碰 git**）

**⑩ 排序（reorder）**
**完全沿用现状、git 化不动它**：仍用现有 `docs.sort_order` 列 + 现有 DocDao reorder（[`reorderAt`](backend/src/dao/DocDao.ts#L2284)/[`reorderDoc`](backend/src/dao/DocDao.ts#L1772)），**不产生 commit、不碰 git**。唯一新增：读目录树时按 `docs.sort_order` 排（① 第 4 步）。

**brain 编辑** 同属此类（仅改 `docs.content_metadata`，不产生 commit）——详见 ⑯。

#### 删除 / 恢复

**⑪ 删除**
1. 软删 `docs.deleted_at`（复用 DocDao `softDelete`；文件夹走 `restoreDescendants` 反向级联软删子孙）。
2. 软删即时把文档从树隐去（overlay 反映，用户当场看到删除）。
3. `git rm <path>` **搭下一次 flush 提交**（无需为每次删除单独 commit）；提交时冻结 `content_metadata.blobSha` + `deleted_commit_sha`（§5.1）。文件离开 HEAD、内容永留 git 历史。

**⑫ 恢复** → 见 §后果② / §5.1（`git cat-file blob <blobSha>` 取回 → 写 `doc_edits` → flush → 清 `deleted_at`，同 `docs.id` 评论/URL/brain 还魂）。

**⑬ 永久清除 / 到期** → retention job 物理删 `docs` 行；内容成 git 历史孤儿、产品侧不可达，**无需 history rewrite**（§5.1）。

#### 系统写

**⑭ JM 推送**
1. [PushRouter](backend/src/router/PushRouter.ts) 收推送 → 按 `ownershipClass` 路由（JM 恒 jolli）。
2. 落 `doc_edits` 缓冲（与人工编辑同路）→ flush 成 commit → push main。
3. **repo→folder 直接映射为 git 目录结构**：每个绑定 source repo = git 里一个**目录**，该 repo 的 JM 文档作 `.md` 落在该目录下——与普通文件夹层级无异、目录树从 `git ls-tree` 现算（§4 ①），**不需要额外的树/folder 表**。[JolliMemoryRepoBinding](backend/src/model/JolliMemoryRepoBinding.ts) 仅保留 `repoUrl → 目录路径` 的路由映射（决定推送落到哪个目录），不再承载目录结构本身。

**⑮ Agent / E2B 再生成** → 见 §3.4（独立 job：浅 clone → 改文件 → push → **diff reconcile `docs`**，§3.6 入口二）。

**⑯ brain 编辑**（attention globs / `on:` triggers）
1. 仅改 `docs.content_metadata` JSONB。
2. **不产生 commit/PR、不进 git、不进 `doc_edits`**——brain 是 DB 侧元数据，与内容版本解耦。

**⑰ flush（调度触发，非用户操作）** → 见 §3.1（取全 Space draft 行 → plumbing 成一次 commit → push → 刷 mirror → 清行）。

> **机制均已定**：**排序** = `docs.sort_order` 纯 DB 不进 git（⑩）；**空文件夹标记** = `.jolli-folder`、仅空文件夹需要（⑨）；**结构写粒度** = rename/move/folder **一操作一 commit**（jolli 一律直推 commit、结构写立即提交，无批处理）；**PR/commit** = customer→PR、jolli→commit（§3.5）；**身份** = `docs.id`、`.md` 不存 id（§3.6）。

> ✅ **后果①（C2）已定：本期用 git grep + DB FTS 混合检索；RAG 留作后续升级。**
> - **已提交语料** → 在 EFS mirror 上 `git grep <query> <commitSha>`：零 REST、**无需独立索引**、支持关键词/正则，直接搜 git 全量。
> - **在途草稿** → Postgres FTS / LIKE 扫 `doc_edits.content`，让"刚编辑未提交"的内容也搜得到（搜索层的读自己写）。
> - 两路结果按 **`docid`** 合并去重（draft 覆盖已提交）——用 id 不用 path，因 `docs.path` 可能短暂滞后。
> - **接受的局限（interim）**：git grep 无相关度排序、无分词/词干；CJK 仅按字节子串匹配（`-i` 仅 ASCII 折叠）；大 repo grep 延迟随语料增长。
> - **后续升级**：质量/规模不够时切 **RAG / 向量检索**（flush 后增量重算 embedding、语义检索），git grep 退为兜底。已弃"全量 FTS 投影表"（无谓把语料复制回 Postgres）。

> ✅ **后果②（#4）已定：回收站 = 软删 `docs.deleted_at`（对齐 zoom，不建 trash 表，见 §5.1）。**
> - **列回收站** = `WHERE deleted_at IS NOT NULL`（索引化，复用 DocDao `getTrashContent`），外加 `doc_edits` 中尚未 flush 的删除（读自己写）；
> - **恢复** = `git cat-file blob <content_metadata.blobSha>` 取回内容 → 写 `doc_edits` 草稿 → flush 重提交 → 清 `deleted_at`；**同一 `docs.id`，评论 / URL / brain 原样还魂**；
> - **永久清除 / 到期** = retention job 物理删行——内容成 git 历史孤儿、产品侧不可达，**无需 history rewrite**。
>
> 注：blobSha 删除时**冻结** + `deleted_commit_sha` 双保险（§5.1）；GDPR 级彻底擦除才需 history rewrite，另案。

---

## 5. 数据模型：`doc_edits`（transient live-edit draft buffer，#2 zoom Round1#2）

git 是唯一事实来源；本表只装**在途未提交编辑**，flush 后即清行。**命名 `doc_edits`**（旧 `doc_drafts` 表 / `DocDraft.ts` 已废弃删除，见 §7；新名避免混淆）。

| 列 | 说明 |
|:--|:--|
| `doc_id` | PK，FK → `docs(id)`；**按稳定 docid 键**（非 path） |
| `content` | 在途正文（编辑中叠加在 mirror 之上） |
| `updated_user_ids` | JSONB，改过本缓冲的**所有用户** → flush 时作 commit **co-authors**（#3） |
| `created_at` | 首次缓冲时间（**预留**：滞留封顶若日后启用则取 `MIN(created_at)`；本期不驱动任何逻辑，§3.3） |
| `updated_at` | 最后编辑时间（驱动 30min 空闲防抖；也是 flush 精确清行的快照键，见 §3.1） |

- **transient**：flush 成功即删行；不是变更日志、不长期存内容。
- **按 `docs.id` 键（非 path）**：rename 立即提交并更 `docs.path`；未 flush 的 content 待 flush 时解析 id→当前 path 写入——延迟 flush 总落到正确路径（#6 rename 安全的前提）。
- **commit 作者 = co-authors（#3）**：`updated_user_ids` 收集窗口内所有编辑者、flush 时全部作 commit co-author，不把协作编辑塌缩成单人。
- **结构性操作**不进 `content`：rename/move **立即提交**（非 flush，§5.2 / B8）；删除走 C1。
- **实现复用**：复用现有 vault provider 的 pending 叠加代码，仅把数据源从 Redis 换为 `doc_edits`。

### 5.1 回收站 = 软删 `docs.deleted_at`（#4，对齐 zoom §6.1，不建表）

删除**不建 trash 表**——直接软删 `docs` 行，复用 DocDao 现有 `softDelete` / `restore` / `getTrashContent` / `hasDeletedDocs` / `restoreDescendants`。恢复所需信息全在该 `docs` 行上：

| 来源（`docs` 行） | 用途 |
|:--|:--|
| `deleted_at` | 回收站列表（`WHERE deleted_at IS NOT NULL`，索引化）+ 保留期判定 |
| `path` | 恢复目标路径 |
| `content_metadata.blobSha` | **删除时冻结**；恢复 = `git cat-file blob <blobSha>`（O(1)、不依赖 path、不扫历史） |
| `content_metadata.deleted_commit_sha` | **双保险**：记 `git rm` 提交 SHA；blobSha 缺失时回退 `git show <sha>^:<path>` |

- **删除流程（硬前提）**：`git rm` 提交时确保 `content_metadata.blobSha` 是被删文件的最新 blob（每次 flush 更新即可），并写入 `deleted_commit_sha`；同时软删 `docs.deleted_at`。
- **恢复**：`git cat-file blob <blobSha>` 取回内容 → 写 `doc_edits` 草稿（path = `docs.path`）→ flush 重新提交 → 清 `deleted_at`。**同一 `docs.id` → 评论 / URL / brain 原样还魂**（软删方案最大收益，无需重映射）。
- **文件夹删除 / 恢复**：复用 DocDao `restoreDescendants` 级联（与今天一致）。
- **永久清除 / 到期**：retention job 物理删行（内容成 git 历史孤儿、产品侧不可达，**无需 history rewrite**；GDPR 级彻底擦除才需 rewrite，另案）。

### 5.2 复用 `docs` 表（稳定身份 + Article Brain）—— #1，zoom Round1#1/#3、§6

git 无内建稳定文件身份（blob SHA 是内容哈希、rename 靠 diff 启发式），但分享出的 doc URL / 评论锚点必须挺过 rename/move、绝不 404。本方案把**稳定身份放 DB `docs.id`**，由 **diff reconcile（§3.6）维持它与 git 树一致**：web 创建当场分配 id；外部/Agent push 进来的增/改名/删由 `git diff --name-status -M` 同步到 docs（改名只更 path、id 不变）。
> `.md` 文件**不记录任何 id**（保持干净、避免无内容 commit）；外部 push 的 rename 漏检靠孤儿重链补救（§3.6）。

复用现有 `docs` 表，不建 `space_doc`/`space_brain`、**不加列**：

| `docs` 现有列 | 复用方式 |
|:--|:--|
| `id` (SERIAL) | **稳定身份**：URL 锚点 + join 键；rename/move 永不变 |
| `space_id` | 不变 |
| `path` | 降级为**可变 URL slug / 展示路径**；身份在 `docs.id`（由 diff reconcile 维持与 git 树一致，§3.6），`path` 仅作展示与 mirror 读取定位；rename/move commit 后更新 |
| `jrn` | 不变（本就一列） |
| `content_metadata` (JSONB) | **brain**（attention globs、`on:` triggers）存这里——**零新列** |
| `deleted_at` | 软删（git 文件移除时软删行，保住 id + brain + 评论锚点）；恢复靠 `content_metadata.blobSha`（删除时冻结）+ `deleted_commit_sha` 双保险，见 §5.1 |
| `content` (TEXT) | **删除**——内容归 git，docs 不存内容字节 |

- **评论一字不改（#1 主要收益）**：`comment.doc_id → docs(id)` FK 原封不动；查询照旧。
- **URL 零改**：`?doc=1117864424` → `docs.id` → `path` → mirror 读。
- **brain 零新列**：进 `content_metadata` JSONB（本就装 gitPath/blobSha/status 等）。
- **承重不变式**：`docs` 行**一个内容字节都不存**（仅身份 + path + brain），双真相来源问题不复活。
- **rename/move（B8 / #6）**：**web 发起**时已知 id → git mv 立即 commit + 直接更 `docs.path`（§3.6 入口一，无需检测）；**外部 push** 的改名由 diff reconcile 的 `git -M` 配对、更同一行 path（§3.6 入口二）。`docs.id` 始终不变 → URL/评论不断。外部 rename 漏检靠孤儿重链补救（`.md` 不存 id，§3.6）。
- **目录树不靠本表**：树由 `git ls-tree` 现算（#5，§4）；`docs.path` 短暂滞后只影响个别旧 URL 解析、可重链修复。
- **brain 解耦内容**：编辑 brain 只改 `docs` 行、不产生 commit/PR。

---

## 6. 并发、一致性、性能与鉴权

- **并发（锁只在 push 层）**：
  - Company/JM **内容写 / reorder / brain 全程无锁**（DB 写，不碰 git，**永不 423**）。
  - 只有**实际 push**（flush + 结构写立即提交）取 `space_id` 的 Redis SETNX **push 串行锁**，复用 `buildAndPushCommit` 的 stale-parent 刷新重试兜底，避免同空间并发 push 撞 non-fast-forward。
  - 文档级冲突 = 整文件 LWW（`doc_edits` upsert 覆盖 content、并集 `updated_user_ids`）。
  - ⚠️ **已知限制（本期接受，后续再考虑）**：并发编辑**同一文档**时后写覆盖先写、无冲突检测——这是相对现状（`version` + `updateDocIfVersion` 乐观并发）的回退。本期不引入 CAS；实时协同/冲突检测留作后续。
  - **Personal vault 例外**：保留现有 [VaultSyncLockStore](backend/src/services/space-content/VaultSyncLockStore.ts) 的 web↔plugin 互斥 + 423（设备插件 sync 与 web 争同一 repo，必须互斥）——这条**只属 Personal vault**，Company/JM 不适用（§1 / §4.1 通用前置）。
- **一致性**：最终一致——编辑中 draft 叠加保证读自己写；落 git 有最长 30min 防抖延迟。
- **耐久性**：draft 在 Postgres 耐久，重启/Redis 故障不丢。
- **读零 GitHub API**：读走本地 mirror；只有 flush push / 后台 fetch 才触达 GitHub。
- **CJK 路径**：mirror 的 `git ls-tree` 须 `-c core.quotePath=false`（已知坑）；ls-tree 结果以 commit SHA 为键缓存。
- **mirror 磁盘（A4，spec §9.1）**：**不做 LRU 驱逐**——mirror 是长期存储、冷的也留盘；按 repo/用量增长**挂载额外 EFS 卷**、把不同租户/org 分区到不同存储路径（同时在文件系统层强化跨租户隔离）；大 repo 用 `--filter=blob:none` 部分克隆；读路径自愈式 re-clone。
- **⚠️ EFS + git 性能（前置验证项，#6）**：git 是海量小文件元数据操作，EFS 单 op 延迟远高于本地盘，`ls-tree`/`git grep`/冷 `clone` 在 EFS 上**可能显著变慢**；而现有 [JolliVaultGitMirror](backend/src/util/JolliVaultGitMirror.ts) 跑在**本地盘**。把 mirror 迁到 EFS 是**未验证假设**，须在动工前补**基准测试**（EFS vs 本地盘上 `ls-tree`/`grep`/冷 clone 的 p50/p99 延迟）。若 EFS 不达标，回退方案：**本地盘 mirror + 现有 Redis 跨副本锁**（牺牲跨副本共享、各副本各自 re-clone），或 EFS 只存冷备、热路径用本地盘缓存。

### 6.1 鉴权 / 限流 / 安全（A6，对齐 spec §7）

- **限流预算**：GitHub REST 5000 req/h/installation。per-Space REST 用量保持 O(1)——clone/fetch/push 全走 **git 协议（不计 REST）**；读/历史/diff 走 **EFS mirror（0 REST）**；只有 PR 列表/开 PR/approve+merge 走 REST，按写批次 O(1)。
- **凭据按 `ownershipClass` 分**：
  - `customer` → **每租户-org GitHub App installation token**，scope 到该 org 的 repo；一个 org 的预算与爆炸半径完全隔离。
  - `jolli` → **GitHub App installation token（短时、缓存复用）**，scope 到 Jolli docs org。> 📝 **修订 spec §7（#7，待与 spec 复核）**：spec 原定单个 1 年 org-wide fine-grained PAT，理由是"省 minting 的 REST"。但 ① minting 已被 [JolliVaultTokenUtil](backend/src/util/JolliVaultTokenUtil.ts) 缓存（~90% 命中，REST 成本本就低）；② 长期 org-wide 写 PAT 一旦泄露，整个 docs org 沦陷，**爆炸半径远大于短时 token**。权衡下倾向短时 installation token：安全性显著更好、REST 节省微乎其微。两者都存 secrets manager、不入库、不回传客户端。
- **单一访问闸口** `resolveSpaceRepoAccess(user, tenant, org, spaceId) → {repoFullName, credential, mirrorPath} | DENY`：断言 `Space.orgId===org`、成员读写权、binding repo ∈ 本 org installation、jolli 凭据只 scope 到 Jolli docs org、`mirrorPath` 由校验过的 `repoFullName` 派生（非请求输入）。所有 git 工具只从此取 repo handle，杜绝跨租户 / 路径穿越。

---

## 7. 复用 vs 新建

**复用**：[JolliVaultGitMirror](backend/src/util/JolliVaultGitMirror.ts)、[VaultMirrorContentSource](backend/src/services/space-content/VaultMirrorContentSource.ts)（mirror 读 + draft 叠加框架）、`buildAndPushCommit`/[VaultWriteFlusher](backend/src/services/space-content/VaultWriteFlusher.ts)、`VaultFlushScheduler`（防抖蓝本）、[JolliVaultTokenUtil](backend/src/util/JolliVaultTokenUtil.ts)、[JolliVaultProvisioningService](backend/src/services/JolliVaultProvisioningService.ts)。

**新建**：`model/DocEdits.ts` + DAO（live-edit buffer，§5）；`DocEditsOverlaySource.ts`（叠加源从 Redis 抽象到 `doc_edits`）；**`GitBackedSpaceContentProvider.ts`**（Company/JM 专用内容 provider：mirror 读 + `doc_edits` 叠加 + 结构写立即提交 + site 只读方法 + customer PR 写尾巴 B1；与 personal 的 `VaultWriteAwareContentProvider` 并列，由 factory 按 `isPersonal` 分流）；`SpaceFlushScheduler.ts`（30min 空闲 + 重启恢复 + flush + 清行 + co-author 归属）；`resolveSpaceRepoAccess`（§6.1 访问闸口）；`SpaceSearchService`（git grep over mirror + `doc_edits` FTS 合并；RAG 留后续，§4 后果①）；`SpaceRegenerationJob`（B2：E2B sandbox 浅 clone → 改文件 → push → reconcile `docs`；复用 [tools/jolliagent](tools/jolliagent)，§3.4）；迁移 + 全量转换 job。（**#1 不建身份表**——复用现有 `docs`；**#4 回收站**——软删 `docs.deleted_at`，复用 DocDao 软删/恢复，仅 retention job 做到期物理删行；**不建 `space_git_trash`**。）

**改**：[SpaceContentProviderFactory.ts](backend/src/services/space-content/SpaceContentProviderFactory.ts)（按 **`ownershipClass` + `isPersonal` 两级**路由：personal-vault→`VaultWriteAwareContentProvider`、非 personal 的 jolli→新 doc_edits provider、customer→B1）、[VaultWriteAwareContentProvider.ts](backend/src/services/space-content/VaultWriteAwareContentProvider.ts)（**仅 Personal vault 用**，唯一改动 = 取 repo 源从 `metadata.vault` 改 binding；不参数化为 doc_edits）、[model/Doc.ts](backend/src/model/Doc.ts)（删 `content` 列、`path` 作可变映射、brain 进 `content_metadata`，#1）、[PushRouter.ts](backend/src/router/PushRouter.ts)、[common/src/types/Space.ts](common/src/types/Space.ts)（加 `ownershipClass` + binding，删 `backingType`）、[Config.ts](backend/src/config/Config.ts)。

**删除/废弃**：`git_space_docs` 表**及其全部读写代码**——它是本次 git-backed 设计中途引入的 DB 树投影（**非已发布功能**，可直接删，不影响存量），现被「`docs` 表存身份 + mirror `git ls-tree` 现算目录树」取代（§4，与 #1 复用 docs 一致）。删表须连带把 [GitSpaceIndexer](backend/src/services/GitSpaceIndexer.ts) 的投影逻辑、以及 [GitSpaceContentProvider](backend/src/services/space-content/GitSpaceContentProvider.ts) / [SiteConfigBuildIntegration](backend/src/sites/SiteConfigBuildIntegration.ts) / [DocRouter](backend/src/router/DocRouter.ts) / [GitBackedSpaceJobs](backend/src/jobs/GitBackedSpaceJobs.ts) 对它的依赖**一并改到统一 git 读路径（mirror + docs）**，不留悬空引用。此外：Redis pending 队列（被 `doc_edits` 取代）；`docs.content` 列（内容归 git，`docs` 行保留作身份）；**旧 `doc_drafts` 表 + `DocDraft.ts`（#f 废弃删除——草稿角色由 `doc_edits` 承担；先确认无其它消费者）**。

---

## 8. 迁移与回滚

- **先备份 `docs` 表（迁移前置安全步骤）**：删 `content` 列 / 改语义前，对 `docs`（含 `content`）做全量快照（`pg_dump` 或表副本 `docs_backup_pre_git`），**逐租户 schema** 进行；迁移失败或回滚时可由此还原，不依赖 git 重建。
- **Changeset → git 原生变更单元（B3，对齐 spec §1/§8.1）**：Changeset **不是删进真空，而是语义迁移到 git**——内部的 `sync_commits` / `sync_commit_files` / `sync_commit_file_reviews` + merge queue 由 git 的 PR/commit 取代：
  - **customer repo**（`ownershipClass='customer'`）：**PR 代替 changeset**——提案/审查/合并 = PR 的 diff / review / merge。
  - **jolli repo**（`ownershipClass='jolli'`）：**commit 代替 changeset**——一律直接 commit（不开 PR）；审查/历史面 = **commit-history 视图（B7）**，[GapAnalysis.tsx](frontend/src/ui/changesets/GapAnalysis.tsx) 由其取代。
  - 因此变更追踪/审计/历史全部落到 git。消费者（AgentChangeset / CollabSync / MergeQueue / DocMove / KnowledgeGraph 等）须**重指向 git 原生流**（PR 或 commit，**全部产生来源与流程见 §3.5**）——是语义映射、非开放式删除，但仍是独立成块的改造，单独排期。
  - **本期 jolli-only**：jolli 走 PR/commit；customer 的 PR 形态随 B1 本期外。迁移前确认无 Space 外消费者仍写 `sync_commits`（spec §9.2-6）。
- **删除其他表/列**：`git_space_docs` 表 + 其读写代码（详见 §7「删除/废弃」——连带改造 GitSpaceIndexer/GitSpaceContentProvider 等依赖）；`docs.content` 列（内容归 git；**`docs` 行保留作身份**，#1，评论 FK 不动）。
- **供给**：[JolliVaultProvisioningService](backend/src/services/JolliVaultProvisioningService.ts) 抽 `ensureRepoForSpace(space)`，repo 置于 Jolli docs org；binding `(ownershipClass='jolli', repoFullName, rootPath)` 存 `Space` 行（不再用 `metadata.vault.repo`）。
- **建立 git 基线**：`migrateSpaceToGit(space)`：导出存活 `docs` 行内容为 `.md`（本期①不写 docid，§3.6）→ 单 commit push 建立 git 全量语料 → `resolveMirrorRef` 验证落 mirror → 翻转 binding 为 `ownershipClass='jolli'`、删 `docs.content` 列（**`docs` 行保留作身份、评论 FK 不动**，#1）。`doc_edits` 初始为空。幂等。
- **迁移期写冻结**：泛化 [PersonalDbMigrationGuardedProvider](backend/src/services/space-content/PersonalDbMigrationGuardedProvider.ts) 为 `DbMigrationGuardedProvider`，转换中冻结写（423），避免 snapshot→stamp 间隙丢写。
- **Personal vault 轻量兼容迁移（§1）**：仅数据迁移——为现有 vault 空间写 `ownershipClass='jolli'`、把 `metadata.vault.repo` 平移到 binding `(jolli, repoFullName, rootPath)`，随后删 `metadata.vault`/`backingType` 字段。**无内容迁移、不建 `doc_edits`、provider 不变**（仍走 `VaultWriteAwareContentProvider`）。与 Company/JM 的内容基线迁移相互独立、可先行。
- **多租户**：逐租户 schema 迭代；GitHub 调用在事务外、后台 job、分批限速、可断点续跑。
- **回滚（A5，与 spec §8.3 兼容）**：git 是 canonical，`docs` 行迁移后逐渐过时。回滚 = ① 关 kill-switch ② 强制 flush 清空 draft buffer（编辑全落 git）③ 从 git HEAD 同步回 `docs` ④ 路由回 `DbSpaceContentProvider`。git 始终是备份，不丢内容。
- **kill-switch**：[Config.ts](backend/src/config/Config.ts) 新增 `GIT_BACKED_SPACES_ENABLED`（默认 false），复用 `JM_VAULT_SYNC_ENABLED` 主开关。

---

## 9. 验证方案

1. **功能等价**：已转换空间逐项验证 §4 功能与 DB-backed 一致（读经 git + draft 叠加）。
2. **draft buffer 耐久**：写若干编辑后立即重启进程，断言 draft 行仍在、计时器重建、最终 flush 落 git，无丢失。
3. **flush 正确性**：等 30min 空闲触发，断言 git 出现合并 commit（author=**co-authors**，窗口内所有编辑者，#3）、mirror 刷新后读到新基线、已提交 draft 行被清。
3.1 **回收站（#4，zoom 软删）**：删除 → 软删 `docs.deleted_at` + `git rm`，断言 `content_metadata.blobSha`/`deleted_commit_sha` 已冻结；列表 = `WHERE deleted_at IS NOT NULL` + `doc_edits` 中 pending 删除；恢复 → `git cat-file blob <blobSha>` 重建、清 `deleted_at`、**同 id 评论/URL 还魂**；永久清除 → 物理删行，git 历史不被 rewrite。
4. **搜索（C2 interim）**：`git grep`（mirror）+ `doc_edits` FTS 合并，断言已提交内容与在途草稿都搜得到、按 `docid` 去重、CJK 子串命中。
5. **回滚**：清空 draft buffer → 从 git 同步回 docs → 路由回退，内容与 git HEAD 一致。
6. **并发**：并发写同路径收敛为 LWW；同空间并发 flush 被串行，无 non-fast-forward 丢写。
7. **鉴权（A6）**：`resolveSpaceRepoAccess` 拒绝跨 org/越权请求；customer 与 jolli 均用 scope 隔离的短时 installation token（#7），断言越权 org 被拒、凭据不越界。
8. **单测/集成**：`SpaceContentProviderFactory.test.ts`、`DocEditsOverlaySource.test.ts`、`SpaceFlushScheduler.test.ts`（防抖/重启恢复/flush/清行/co-author）、`PushRouter.test.ts`、迁移测试。

> 按项目规则，实施期不跑 lint/build/test；统一留到最后由你执行 `npm run all`。
