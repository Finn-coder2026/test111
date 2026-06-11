---
type: plan
slug: vscode-plugin-memory-bank-final-plan-a4aa3718
---

# Personal Memory Bank — 落地执行 Plan(GitHub-Backed)

> **⚠ 2026-05-18 backend 契约更新**：本文件原列的端点 schema（如 `POST /api/mb-sync/credentials` 返回 `{ gitUrl, token, expiresAt }`、`notify-push` 用 `{ sha }`）**已过时**。当前权威定义在 [`jolli-1316-aggregate-merge-design.md`](jolli-1316-aggregate-merge-design.md):
>
> - `credentials` 响应增加 `alreadyVaultBound`(原 `personalSpaceBacking`,b7070569 重命名为 boolean) / `repoFullName` / `repoCloneUrl` / `defaultBranch` / `githubRepoCreated`
> - `notify-push` body 改为 `{ commitSha, branch }`
> - 新增 `GET /api/mb-sync/legacy-content` 和 `POST /api/mb-sync/complete-migration`（db→git 首次迁移用）
> - `/api/mb-sync/ai-merge` 后端返回 501，plugin 走本地 Anthropic key
>
> Client 端 implementation plan 见 [`plan-personal-memory-bank-jolly-breeze.md §0.5`](plan-personal-memory-bank-jolly-breeze.md)。
>
> 本文档保留作为**架构层面**参考（StorageProvider 决策、锁顺序分析、UI 文案约束、phase 划分），endpoint 字段 / db→git 流程以 design doc + jolly-breeze 为准。

## 0. 文档定位与决策基线

本文档把两个 source plan 合并为**一份可立刻按 phase 派活的落地方案**:

- **主干**:[`vscode-plugin-memory-bank-sync-flow.md`](vscode-plugin-memory-bank-sync-flow.md) ——
  GitHub Private Repo under `jolli-vaults` org 作为 sync backend,
  Backend 退化为 token broker + provisioner + webhook receiver + local mirror。
- **吸收**:[`vscode-plugin-transient-shamir.md`](vscode-plugin-transient-shamir.md) ——
  客户端磁盘 layout、conflict pyramid、`migrate` 操作、allow-list、
  transcripts opt-in、plugin/CLI 角色分工、UI 状态、phasing 思路、验证场景。

**关键架构决策(已 align)**:

| # | 决策 | 取值 | 替代理由 |
|---|------|------|---------|
| A1 | Repo 拓扑 | **1 用户 = 1 GitHub repo**;source repo 在 repo 内做子目录分区 | provisioning 简单(O(1) per user)、token mint 一次到位、backend mirror 一份;repo 内子目录隔离已经够用 |
| A2 | 源头 of truth | **GitHub repo**;backend 只读 mirror 给 Web UI / agent | GitHub 自带 CDN + 备份 + 审计;backend mirror 只是读路径优化 |
| A3 | 客户端 git 实现 | **系统 `git` CLI**(child_process) | 协议兼容性最强;Jolli 目标用户已装 git CLI(见 [project_jolli_memory_target_audience.md](project_jolli_memory_target_audience.md)) |
| A4 | Backend 凭证存储 | **AWS Parameter Store SecureString** | 与 [feedback_aws_parameter_store.md](feedback_aws_parameter_store.md) 一致 |
| A5 | 同步元数据存哪 | 大部分**走 git**(commits 内容 + branches);仅 `lock` / `sync-state.json` / token cache 留设备本地 | 让 GitHub 做幂等性源头;客户端不再维护跨设备同步元数据表 |
| A6 | 多 tenant 隔离 | v1 共用 `jolli-vaults` org;schema 预留 per-tenant org 切换 | 见 sync-flow §10 |

---

## 1. 系统总图

```
┌─────────────────────┐   git push/pull       ┌──────────────────────────────┐
│ VS Code Plugin      │ ◀─────────────────▶  │ github.com/jolli-vaults/     │
│ (~/jolli/jolliai/   │   x-access-token      │   <user-slug>                │
│  vscode/)           │                        │   (1 个 repo / 用户)          │
└────────┬────────────┘                        └──────────────┬───────────────┘
         │                                                    │
         │ POST /api/mb-sync/credentials                       │ webhook
         │ (Bearer <devKey>)                                   │ push
         ▼                                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Jolli Backend                                                                │
│  ├─ Token broker      (mint installation token, TTL ≤ 1h, scoped to 1 repo) │
│  ├─ Provisioner       (建 repo + upsert spaces + space_content_backings)     │
│  ├─ Webhook receiver  (POST /v1/webhooks/github, HMAC-SHA256 验签)           │
│  ├─ Notify-push       (POST /api/mb-sync/notify-push, plugin 主动通知)           │
│  ├─ Reconciler        (cron, 1h, SHA 对账)                                   │
│  └─ Local mirror      (/var/lib/jolli/vaults/<slug>/.git, 读路径源)          │
└─────────────────────────────────────────────────────────────────────────────┘
         ▲                                                    ▲
         │ Web UI / agent 读                                  │
         │                                                    │
┌────────┴─────────────┐                          ┌──────────┴──────────────┐
│ Frontend (Web UI)    │                          │ AI / Search / Index     │
└──────────────────────┘                          └─────────────────────────┘

辅助链:
  - 私钥 → Parameter Store SecureString
  - Device API key(JOLLI-1519) → Plugin↔Backend 认证
  - GitHub App JWT → 内存里临时签 → 换 Installation Token → 喂 git CLI
```

**两条独立信任链**(细节见 sync-flow §1.2):

1. **Jolli 自有**:Plugin 拿 `device key` 调 backend mint endpoint
2. **GitHub 系**:Backend 用 App 私钥签 App JWT,换出 Installation Token,
   通过 backend 返给 plugin;plugin 用 `GIT_ASKPASS` 喂 git 命令

---

## 2. 数据模型与磁盘 layout

### 2.1 Schema(backend)

**复用现有 git-backed space 基础设施**。Personal Memory Bank repo 本质上就是一个
`backingType='git'` 的 Personal Space —— `spaces` + `space_content_backings` 已经覆盖
所有需要的字段(详见 [Space.ts](backend/src/model/Space.ts) / [SpaceContentBacking.ts](backend/src/model/SpaceContentBacking.ts))。

**provisioning 时新建的两条 row**:

```text
spaces:
  id, slug, jrn, name='Memory Bank',
  backing_type='git',             ← 已存在,枚举 'db' | 'git'
  is_personal=true,
  owner_id=<userId>,
  ...

space_content_backings:
  space_id=<above>, type='git',   ← 已存在,unique(space_id, type)
  repo='jolli-vaults/foster-personal-a3b7k9',  ← <owner>/<repo> 形式,跟现有约定一致
  branch='main',
  root_path='',
  include=['**/*.md', '**/*.json'],            ← 内容区 allow-list 天然在这里
  exclude=null,
  last_indexed_commit_sha=null,    ← 已存在,等价于早期草案的 latest_commit_sha
  last_indexed_at=null,
  source_id=null, integration_id=null,         ← Jolli-provisioned vault 两者都 null
                                                  (区分于用户连接的 Source/Integration 来源 repo)
```

**v1 不加任何新列**。GitHub org 名和 installation_id 是**全局唯一**的
(所有 tenant 都装在同一个 `jolli-vaults` org 下,共用一个 `installation_id`),
v1 没有任何 per-tenant 分支逻辑要读 —— 放进 `tenants` 表只会做 dead column。

v1 把这两个值**只**走 `Config.ts`(启动时从 SSM 拉,进程内存常驻,见 §8.2):

```
githubAppOrgName        = 'jolli-vaults'      ← SSM /jolli/github-app/.../org-name
githubAppInstallationId = <数字>              ← SSM /jolli/github-app/.../installation-id
```

**v2 真要 per-tenant 隔离时怎么办**:再起一个关联表(比如
`tenant_git_overrides { tenant_id PK FK, github_org_name, github_installation_id }`)。
默认走 `Config` 全局值,该表有 row 时覆盖。
**不要**回头给 `tenants` 加列 —— 关联表能让 99% 不覆盖的 tenant 不背一个 NULL 字段。

**为什么不该再加 `personal_spaces.git_backend` / `git_repo_slug` / `git_repo_url` / `latest_commit_sha`**:

| 我们一度想加的列 | 实际去处 | 备注 |
|---|---|---|
| `git_backend` ('github'/'gitea'/'byo') | `spaces.backing_type` ('db'/'git') | `'git'` 已涵盖 GitHub/Gitea/BYO(都走 git 协议);GitHub vs Gitea 的 provider 区分**不该**存 per-space,从全局 `Config` + repo URL 派生即可 |
| `git_repo_slug` | `space_content_backings.repo` | 已是 `<owner>/<repo>` 形式;slug 是它的 `<repo>` 部分 |
| `git_repo_url` | 派生:`https://github.com/<repo>.git`(GitHub)或 `https://<gitea-host>/<repo>.git`(Gitea) | 不存,读时计算 |
| `latest_commit_sha` | `space_content_backings.last_indexed_commit_sha` | 一一对应 |

**区分 Jolli-provisioned vault vs 用户外部 source repo**:目前的 `SpaceContentBacking`
里 `source_id` / `integration_id` 都为 null 即视为 "Jolli vault";如果觉得太隐式,
可加一个 `provisionedBy enum('jolli','user') NOT NULL DEFAULT 'user'` —— 留到实现 review 时定(决策点 D15)。

**注意**:对照 [feedback_jm_push_contract.md](feedback_jm_push_contract.md),旧 JM push API 路由完全不动,
new sync API 走独立 router(`backend/src/router/SyncRouter.ts` 之类),零回归。

### 2.2 GitHub repo 内布局(单 user 单 repo)

```
github.com/jolli-vaults/<user-slug>/      ← 1 repo / 用户
├── README.md                              ← 仅 placeholder,backend 初始 push
├── .gitignore                             ← 内置 allow-list 反向规则
├── a3f2c1-owner-repoA/                    ← <repoFolderName>:source repo 1
│   ├── main/                              ← <branchFolderName>
│   │   ├── summaries/<commit>.md
│   │   ├── plans/<id>.md
│   │   └── notes/<id>.md
│   └── feature^JOLLI-1336/                ← raw branch 是 'feature/JOLLI-1336'
│       └── summaries/<commit>.md
├── 9be481-owner-repoB/                    ← source repo 2
│   └── main/
│       └── summaries/<commit>.md
├── 271fdc-my-notes/                       ← 无 git remote → folder basename
│   └── ...
└── .transcripts/<id>.txt                  ← opt-in,默认 .gitignore 排除
```

**Slug / 编码规则**:

| 名字 | 怎么算 | 谁算 | 用途 |
|------|--------|------|------|
| `<user-slug>` | **直接复用 `spaces.slug`** —— 该列已由 [`generateUniqueSlug`](common/src/util/SlugUtils.ts#L63) 在 [`SpaceDao.createPersonalSpaceIfNeeded`](backend/src/dao/SpaceDao.ts#L593) 里生成,格式 `<slugify(name)>-<7位 nanoid lowercase+digit>`,长度 ≤ 88,跨 tenant 碰撞概率 ~1/36^7 ≈ 1/780 亿 | **现有代码已生成**;`JolliVaultProvisioningService` 直接读 `space.slug` 当 GitHub repo 名 | GitHub repo 名 |
| `repoIdentity` | `(1)` git remote URL(归一化)`(2)` workspace folder basename | **Plugin**,fallback 链 | source repo 区分 |
| `repoFolderName` | `<sha256(repoIdentity)[:8]>-<slug>` | **Plugin**,确定性 | repo 内子目录名 |
| `branchFolderName` | `/` → `^`(`^` 在 git 分支名里被 `git check-ref-format` 禁用,文件系统合法) | **Plugin** | branch 子目录名 |

**跟 sync-flow §1.2 的差异**:那里写的公式 `sanitize(space.name)[:93] + '-' + base36(6)`
是在不知道项目已经有 `SlugUtils.generateUniqueSlug` 的前提下设计的。
本 plan 修正成**直接复用现有 slug**:无需再过一遍 sanitize、无需再 mint 随机后缀、
DB 已经有这列、生成时机已经覆盖(personal space 创建即生成)。
`SpaceDao.createPersonalSpaceIfNeeded` 不动一个字。
唯一新加的就是**把已有 `space.slug` 拿去 GitHub 建 repo** 这一步。

**碰撞处理**:GitHub `POST /orgs/jolli-vaults/repos` 返 422 (name taken) 时,
让 backend 重新 mint 一次 `generateUniqueSlug` + UPDATE `spaces.slug` + retry 一次。
780 亿组合下这一步几乎不会触发。

**为什么 `^`**:transient-shamir §2.2 论证过 —— 用 git 分支名永远不会含的字符做替身,
**编码绝不撞车**;`__` 方案会跟字面叫 `foo__bar` 的分支冲突。

### 2.3 设备本地 layout

```
<localFolder>/                                        ← VS Code 用户级设置;就是 git 工作树根
├── README.md
├── .git/                                             ← 标准 git working tree
├── a3f2c1-owner-repoA/<branchFolderName>/...         ← 同上;由 plugin 维护内容
├── 9be481-owner-repoB/...
└── 271fdc-my-notes/...

~/.jolli/jollimemory/                                 ← 现有 Jolli Memory CLI home,本身就是 OS 隐藏目录
├── config.json                                       ← 现有 device key 等(no change)
├── sync-state.json                                   ← 新增,本机 lastSyncAt / scope settings
└── sync.lock                                         ← 新增,flock(),同机 plugin/CLI 互斥
                                                       ← token cache **只在进程内存**,不落盘
```

**关键差异点 vs transient-shamir**:

transient-shamir 的 `manifest.json` / `branches.json` / `index.json` / `flags.json` 不是
"sync 协议的产物" —— 它们是 **Memory Bank 自己的产品级 bookkeeping 文件**,
存的是 Memory Bank 这个 feature 想维护的 inventory(有哪些文件 / 哪些分支 / 哪些 commit /
每个文件什么状态)。transient-shamir 把它们扔进 `MemoryBankMeta` 表跨设备同步,
是因为那个架构下 Memory Bank 没有别的地方存这些信息。

**新架构下,GitHub repo 本身就是 Memory Bank 的存储**,这些 bookkeeping 抽象**整体消失**:

| Memory Bank 想知道的事情 | transient-shamir 怎么答 | 我们怎么答 |
|---|---|---|
| 我有哪些文件,每个什么版本 | `manifest.json` | **GitHub repo 内容 + git 的 content-addressed hash** —— `git ls-files` / `git cat-file` 就是答案 |
| source repo 有哪些分支 | `branches.json` | **`<repoFolderName>/` 下的目录列表** —— `branchFolderName` 一个子目录 |
| 哪些 commit 被 summarize 过 | `index.json` | **`summaries/<commitHash>.md` 文件名本身就是索引** |
| 哪些文件最近 AI 合并过 / 被并发删除过 | `flags.json` | **commit message convention**(`[jolli-mb] merge(<file>): <summary> [model=<name>]`),backend mirror 解析后 serve 给 UI(详见 D16) |

**关键差异不是"git 替代了 sync 协议",而是"GitHub repo 替代了 Memory Bank 的自我簿记"** ——
plugin / CLI 不再持有任何 Memory Bank 域 inventory,该读什么就直接读 git 工作树 / GitHub mirror。

**留下的真 device-local 文件只有 2 个**(`sync-state.json` + `sync.lock`),
直接放 `~/.jolli/jollimemory/` 跟 `config.json` 平级 —— 不再套 `.memory-bank/<user-slug>/`
子目录(transient-shamir 原设计是为了容纳 N 个 per-repo Memory Bank 的多份元数据集合;
我们 1 用户 = 1 repo,N=1,子目录纯仪式感)。

`~/.jolli/jollimemory/` 自己已经是 OS 隐藏目录(点开头),外部同步工具看不见,
跟 `<localFolder>` 物理解耦的目标自动满足。

Token cache 只在进程内存(`expiresAt - 5min`),不落盘 —— 短期凭证写盘只会增加泄漏面。

**待 align 决策点 D16**(新):flags 类信息(lastMergeSummary 等)走 commit message 解析
vs 走 backend 维护的独立表。建议 commit message —— 它跟 commit 一起 atomic、跨 mirror
自动同步、Web UI 解析便宜。但如果将来 flag 数量爆,得考虑独立表。

### 2.4 Allow-list 与排除规则

复用 transient-shamir §1.4 + Decision 18:

- 内容区(`<repoFolderName>/<branchFolderName>/...`):**只**同步 `.md` 和 `.json`
- `.transcripts/`:`.txt` 文件,且 `syncTranscripts: true` 才进 git
- 一切 `.`-prefixed 文件 / 目录(除 `.transcripts/` 在 opt-in 时):**不**进 git
- 任何 symlink:**不**追踪
- Repo 根的 `.gitignore` 由 plugin 写入,作为**第二道防线**:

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

(如果 `syncTranscripts: true`,plugin 把 `.transcripts/` 这一行注释掉再 commit。)

---

## 3. 八阶段端到端流程

直接复用 sync-flow §2-§9 的阶段编号(改动在每阶段的"客户端动作"小节里)。

### 阶段 0 —— 一次性团队准备

完全照搬 sync-flow §2 + §14。**no change**。

产出:GitHub App "Jolli Vault Sync" + 安装到 `jolli-vaults` + 4 个 Parameter Store 参数 +
backend 上线 mint endpoint + webhook endpoint。

### 阶段 1 —— 用户首次登录 + Repo Provisioning

照搬 sync-flow §3 step 1-16。**几处客户端动作精化**:

- step 14 git clone 完成后,plugin **不要**直接 push 整个 `<localFolder>` 内容,
  而是先 `migrate`(见 §4)生成内容文件,再 add + commit + push。
- step 15 commit message 用固定 prefix(便于后续 webhook 区分客户端 push vs 别的写入):
  `[jolli-mb] <op>: <human-readable>` — 例如 `[jolli-mb] add: 12 summaries from migrate`。
- step 16 plugin **必须**调 `POST /api/mb-sync/notify-push`,不要只指望 webhook
  (三层 fetch 触发的"主路径",见 sync-flow §4.2)。

### 阶段 2 —— 日常 Sync Round

替代 sync-flow §4 step 1-14 的客户端段落,**改用 git pull --rebase + push 流水线**:

```
[Plugin watcher fires (file change / poll tick)]
   │
   ▼
1. Same-device lock(`~/.jolli/jollimemory/sync.lock`,flock 10s timeout)
   contention → CLI exits warn / plugin defers tick
   │
   ▼
2. 检查 token cache(内存优先,落盘 fallback)
   过期或缺失 → POST /api/mb-sync/credentials → 拿新 token → cache 到 expiresAt-5min
   │
   ▼
3. git fetch (origin main)
   远端无新 commit → skip pull,跳到 step 6
   │
   ▼
4. git pull --rebase
   ├─ clean rebase → 继续
   └─ conflict → 进入 §5 冲突金字塔
   │
   ▼
5. 把本地未 staged 变更(watcher 跑期间用户写的)做 conflict pyramid
   Tier 1 = `git add` + commit(其实 rebase 已经 merge 过了)
   │
   ▼
6. 若有本地新 commit(此 round 内 plugin/CLI 写入的内容文件)
   git add → git commit -m "[jolli-mb] <op>: ..." → git push
   ├─ 200 → 继续
   ├─ rejected (non-fast-forward) → 跳回 step 3 重新 pull → 再 push;最多 3 次
   └─ 一直失败 → UI 提示 ⚠ network/git error,wait for next tick
   │
   ▼
7. POST /api/mb-sync/notify-push { sha: <newHead> }(fire-and-forget)
   │
   ▼
8. 释放 lock,UI → ✓ Synced
```

**为什么 pull --rebase 不用 merge**:
- 避免脏的 merge commit
- transient-shamir §2.6 Tier 1 = diff-match-patch 在这里**变成** git 内置的 3-way merge,
  非重叠 hunk 直接静默通过

**频率上限**:每 plugin 每用户峰值 ~10 round/h,远低于 GitHub 5000 req/h installation 限额。

### 阶段 3 —— 多设备登录

照搬 sync-flow §5,**额外补一句**:Device B clone 时拿到的是 Device A migrate 后的 KB。
B 想 regen 走 `migrate`(plugin webview 按钮);默认不自动 regen。

### 阶段 4 —— 撤销设备

照搬 sync-flow §6。Device key 删除即可(Jolli 自有 layer);GitHub installation token ≤1h 自动过期。
丢手机紧急场景按 sync-flow §6 Option B 处理。

### 阶段 5 —— Token 续期

照搬 sync-flow §7。**cache 边界 = `expiresAt - 5min`**(决策点 D6)。

### 阶段 6 —— S3 冷备

照搬 sync-flow §8。每日 03:00 cron,`git clone --mirror` + tar.gz + 加密上传 S3。
保留 30 天滚动 + 月度永久。

### 阶段 7 —— 灾难恢复 / Gitea 切换

照搬 sync-flow §9。切自托管路径:

- **整 tenant 一起切**(v1 → v2 整体迁移):只改 `Config.ts` 全局值 →
  把每个 space 的 `space_content_backings.repo` 改 owner 部分(`'jolli-vaults/<slug>'`
  → `'<gitea-org>/<slug>'`)→ 一次性数据迁移即可,无 schema 改动。
- **部分 tenant 单独切**(v1 期间不发生,v2 才考虑):新建关联表
  `tenant_git_overrides`(见 §2.1),不回头给 `tenants` 加列。

---

## 4. `migrate` 操作(从 transient-shamir §2.5.5 借,改造)

### 4.1 触发时机

- **First setup**:用户开 sync 时本地 `<localFolder>/<repoFolderName>/` 不存在 → prompt
  "Rebuild Memory Bank from git history?"。
- **User-triggered**:plugin webview "Regenerate Memory Bank" 按钮(适用于
  source repo 做了 heavy rebase / squash 后)。
- **Recovery**:plugin 启动检测到 `<localFolder>/<repoFolderName>/` 存在但
  git working tree 不干净(检测不出来 git 操作过的人写过其他东西) → 提示用户。

### 4.2 做什么

1. 遍历**目标 source repo**的 `git log`(不是 Memory Bank repo 自己),
   对每个 commit 决定是否生成 summary(可能调 LLM)。
2. 写到 `<localFolder>/<repoFolderName>/<branchFolderName>/summaries/<commit>.md`(原子写)。
3. 扫其他本地源(plans / notes 等)写对应文件。
4. **不**调任何 sync API —— 只读本地源 + 写本地 git 工作树。
5. 完成后由 §3 阶段 2 的 sync round 把变更 push 上去。

### 4.3 Re-migrate 保护

复用 transient-shamir Decision 22 的核心思想,**但实现完全交给 git**:

- 用户跑 migrate 后,所有文件 mtime 变新,但**内容如果一样**,
  `git status` 不会列它们(git 比内容,不比 mtime)。
- 所以 re-migrate 不会产生 commits → 不会触发 push → re-migrate 是廉价幂等操作。
- transient-shamir 的 `manifest.syncedHash` 在这里被 git index 替代,**无需手写**。

---

## 5. 冲突金字塔(改造版,git 当 Tier 1)

| Tier | 触发 | 行为 | 用户视角 |
|------|------|------|---------|
| **Tier 1 — 机械合并** | `git pull --rebase` / `git push` 期间 git 自己能合 | git 直接合 | 无感,`✓ Synced` |
| **Tier 2 — AI 合并** | rebase 出 conflict marker 的文件 | Plugin 读 conflict marker → 拼 base/local/remote(`git show :1:` / `:2:` / `:3:`)→ 调 LLM(直连用户 API key 或 backend Cap-7-equivalent)→ 写回合并 body → `git add` → `git rebase --continue` | 通常无感;side bar 显示 "recently auto-merged (N)" |
| **Tier 3 — 二选一** | LLM 调失败 / output guard 报垃圾 / 无网络 | UI `⚠ N conflicts` + 单 prompt `[Use mine] / [Use theirs] / [View diff]` | 唯一需要用户动作;**永远不让用户改文本** |

### 5.1 Tier 2 详细

跟 transient-shamir §3.3 Tier 2 一致,**实现绑定 git rebase**:

```
git pull --rebase 后 git status 报 UU notes/foo.md
   │
   ▼
plugin 读 conflict marker
  base   = git show :1:notes/foo.md
  local  = git show :2:notes/foo.md   (HEAD)
  remote = git show :3:notes/foo.md   (origin/main)
   │
   ▼
调 LLM:
  - 用户配置了 personal LLM key → plugin 直连
  - 否则 → POST /api/mb-sync/ai-merge(backend proxy,等价 transient-shamir Cap 7)
   │
   ▼
guard 检查 LLM 输出:
  - 非空、不以 refusal token 开头、长度 ≥ 10% 较短输入、JSON 解析通过(若 .json)
  - 任一不过 → 退到 Tier 3
   │
   ▼
原子写 notes/foo.md ← LLM mergedBody
git add notes/foo.md
git rebase --continue
   │
   ▼
推 commit 时 message 带 `[jolli-mb] merge: <mergeSummary>`(便于 audit)
```

### 5.2 Tier 3 详细

- Plugin UI:非模态 prompt,4 个按钮 `[Use mine] [Use theirs] [View diff] [Skip]`。
- `View diff` 开 VS Code `vscode.diff` 命令(read-only side-by-side)。
- `Use mine`:写 local body → `git add` → `git rebase --continue`(然后 push)。
- `Use theirs`:写 remote body → `git add` → `git rebase --continue`(然后 push)。
- `Skip`:`git rebase --abort` + flag 文件留到下次 round。
- CLI 模式:照搬 transient-shamir §2.8 Tier 3 CLI 段(TTY 分两条路)。

### 5.3 Per-type 策略

| 类型 | 冲突走哪 |
|------|---------|
| `.md` 内容 | 完整 Tier 1→2→3 |
| `.json` 内容 | **结构化合并优先**(transient-shamir §2.5.2 的 `JolliMetaMergeUtil` 思路) → 失败再回退 Tier 2 |
| 二进制 | 不在 allow-list,根本到不了这里 |

---

## 6. UI / Plugin 状态

完全沿用 transient-shamir §2.7 的四态:

| 状态 | 含义 |
|------|------|
| `✓ Synced` | 本地 git 工作树干净 + 跟 origin 一致 |
| `↻ Syncing…` | git pull/push 进行中,或 Tier 2 LLM 调用进行中 |
| `⚠ N conflicts` | 有 N 个 Tier 3 待裁决文件 |
| `○ Offline` | 网络不可达,本地 commits 已生成等待 push |

**Settings 面板**:
- `localFolder` 路径
- `syncTranscripts` 开关(默认 off,见 transient-shamir §2.5.3)
- Scope selector("Everything" / "Selected folders")
- 静态警告 banner:*"如果 `localFolder` 也被 iCloud / Dropbox / Syncthing 同步,
  请关掉 Jolli sync —— 每台设备只挑一个 backend。"*

---

## 7. Plugin / CLI 角色分工

照搬 transient-shamir §2.8 思路,**git 替换 sync API**:

| | VS Code plugin | CLI |
|---|---|---|
| 生命周期 | 长驻 | 短命 |
| Filesystem watcher | ✅ | ✗ |
| Periodic git fetch | ✅(每 N 分钟,N TBD) | ✗ |
| 一次 sync round(`git fetch` + `pull --rebase` + 本地变更 commit + `push`) | ✅ | ✅ |
| Tier 1 / 2 / 3 | ✅ / ✅ / ✅ | ✅ / ✅ / ✅(TTY)或 ✅ / ✅ / **跳过**(非 TTY) |
| 写内容文件 | ✅ | ✅(post-commit hook) |
| 维护 `~/.jolli/jollimemory/sync-state.json` | ✅ | ✅ |

**共享 sync core**:抽一个 npm 包(由客户端团队维护,not in this repo)
封装 git child_process 调用 + token cache + 三层 fetch 通知 + 冲突金字塔。

---

## 8. Backend modules / changes

**前提**:大量基础设施已存在 —— [SpaceContentBacking.ts](backend/src/model/SpaceContentBacking.ts)、
[SpaceContentBackingDao.ts](backend/src/dao/SpaceContentBackingDao.ts)、
[GitSpaceContentProvider.ts](backend/src/services/space-content/GitSpaceContentProvider.ts)、
[GitSpaceIndexer.ts](backend/src/services/GitSpaceIndexer.ts)、
[GitBackedSpaceJobs.ts](backend/src/jobs/GitBackedSpaceJobs.ts)、
[WebhookRouter.ts](backend/src/router/WebhookRouter.ts) —— 都是 git-backed space 通用能力,
Personal Memory Bank 是这套能力的一个 specific 用例。改动量比早期草案小一大截。

### 8.1 新增

| 文件 | 用途 |
|------|------|
| `backend/src/router/SyncRouter.ts` | `POST /api/mb-sync/credentials`(mint token) + `POST /api/mb-sync/notify-push` + `POST /api/mb-sync/ai-merge`(Tier 2 proxy) |
| `backend/src/util/GitHubAppTokenUtil.ts` | 签 App JWT + 调 `POST /app/installations/<id>/access_tokens` mint scoped Installation Token |
| `backend/src/services/JolliVaultProvisioningService.ts` | Idempotent `ensurePersonalRepoForUser(userId)`:GitHub repo create + `spaces` upsert(`isPersonal=true`、`backingType='git'`)+ `space_content_backings` upsert(`type='git'`、`repo='<org>/<slug>'`、`include=['**/*.md','**/*.json']`)。复用 `SpaceContentBackingDao.createBacking` / `upsertBackingByRepoBranch`。 |
| `backend/src/util/MirrorFetchUtil.ts` | 给 mirror 用的短期 read-only token mint + `git fetch` 到 `/var/lib/jolli/vaults/<repo>/.git`(若 `GitSpaceIndexer` 已经维护 mirror,可直接复用;**实现 review 时确认**) |
| `backend/src/jobs/S3BackupJob.ts` | 每日 03:00 全量 `git clone --mirror` + 加密上传 S3(`GitBackedSpaceJobs` 之外的新 job) |

### 8.2 改动

| 文件 | 改动 |
|------|------|
| `backend/src/config/Config.ts` | 加 `githubAppPrivateKey` / `githubAppId` / `githubAppInstallationId` / `githubAppWebhookSecret` / `githubAppOrgName`(默认 `jolli-vaults`)。启动时从 SSM `GetParametersByPath` 拉一次,缓存在进程内存(对照 [feedback_aws_parameter_store.md](feedback_aws_parameter_store.md))。 |
| [`backend/src/dao/SpaceDao.ts`](backend/src/dao/SpaceDao.ts) | `createPersonalSpaceIfNeeded` 已存在,无需改;`JolliVaultProvisioningService` 直接调用它。 |
| [`backend/src/router/WebhookRouter.ts`](backend/src/router/WebhookRouter.ts) | 接 GitHub App 的 webhook(`POST /v1/webhooks/github`)—— HMAC-SHA256 验签、解 `push` event → 找 `space_content_backings` by `(repo, branch)`(`SpaceContentBackingDao.listBackingsByRepoBranch` 已存在,L19)→ 触发 mirror fetch + 更新 `last_indexed_commit_sha`。**先看现有 webhook 处理代码是不是已经覆盖 push event**;若已覆盖只需补 HMAC 验签 + 新签发的 `Jolli Vault Sync` App secret 走 multi-secret 路径。 |
| [`backend/src/dao/SpaceContentBackingDao.ts`](backend/src/dao/SpaceContentBackingDao.ts) | 如果决定加 `provisionedBy enum('jolli','user')` 列(决策点 D15),在这里加;否则零改动。 |

### 8.3 完全不动

- [`backend/src/router/PushRouter.ts`](backend/src/router/PushRouter.ts) 旧 JM push 路由 ——
  见 [feedback_jm_push_contract.md](feedback_jm_push_contract.md),老 plugin 版本继续走老路。
- 旧 `Doc` / `Docsite` / `Job` 系列 DAO —— 个人 KB 内容**不**进 Doc 表,
  只进 GitHub + backend mirror(后者由 `GitSpaceIndexer` / `GitSpaceContentProvider` 已有路径覆盖)。
- 也**不**新建 `MemoryBankMeta` 表(跟 transient-shamir 的关键差异):
  GitHub 自己就是这张表。
- **也不在 `personal_spaces` 上加任何列** —— 现有 `spaces.backing_type` +
  `space_content_backings` 已经覆盖(见 §2.1 的对照表)。

---

## 9. 客户端文件(plugin team owns,not in this repo)

按 transient-shamir §5.3 思路,**改动锚点**:

- CLI([`~/jolli/jolliai/cli/`](~/jolli/jolliai/cli/)):
  - 把 post-commit hook 从"调 backend JM push"改成"写文件到
    `<localFolder>/<repoFolderName>/<branchFolderName>/summaries/<commit>.md`
    + 跑一次 sync round"。
- Plugin([`~/jolli/jolliai/vscode/`](~/jolli/jolliai/vscode/)):
  - 新增 `MemoryBankSyncService`(git child_process 封装 + watcher + 冲突金字塔)
  - 新增 `GitCredentialsService`(token cache + GIT_ASKPASS 桥)
  - 新增 `MigrateService`(§4)
  - 删除旧 `BindingChooserWebviewPanel`(dead code)
  - 旧 `JolliPushService` 保留若干版本周期,deletable after upgrade saturation

---

## 10. 安全 / 不变量

继承 sync-flow §11 全部 + transient-shamir 关键三条:

| 不变量 | 保证手段 |
|--------|---------|
| 用户运行时零感知 git | UI 文案不含 git/repo/commit;前置 `git --version` 检测;启动缺失 git CLI 时友好提示 |
| Token 不进 argv / 不写盘 | `GIT_ASKPASS` 一次性脚本,token 仅在子进程环境变量 |
| Token TTL ≤ 1h | GitHub 硬性 + cache 到 `expiresAt - 5min` |
| 单 token 只能动 1 repo | mint 时声明 `repositories: [<slug>]` |
| Device 撤销 ≤ 1h 内生效 | 删 devKey → 已发 token 自然过期(<1h) |
| App 私钥仅活在 backend 进程内存 | 启动时从 SSM SecureString 解密加载;不写本地;进程退出即清 |
| Webhook 必须验签 | HMAC SHA-256 校验 `X-Hub-Signature-256` |
| 任何写操作可恢复 | S3 daily mirror + GitHub 自身归档 |
| Token 不进 shell history / `ps` | `GIT_ASKPASS` 路径,绝不用 `https://<token>@github.com/...` |
| 内容区文件类型受限 | client allow-list `.md`+`.json` + repo 内 `.gitignore` 兜底 |
| 用户永不手工合并文本 | Tier 1 git 自动合 + Tier 2 AI + Tier 3 binary side-pick |
| 隐藏文件 / symlinks 不参与 sync | `.gitignore` + watcher 客户端排除 |
| Web UI / agent 不直连 GitHub | 只读 backend 本地 mirror(sync-flow §4.1) |
| Backend mirror 最终一致 | 三层触发兜底(notify-push + webhook + reconciler,sync-flow §4.2) |

---

## 11. 待 align 决策点

| # | 决策 | 建议默认 | 谁定 | 引用 |
|---|------|---------|------|------|
| D1 | GitHub org 用现有还是新建 | 新建 `jolli-vaults` | Tech Lead | sync-flow D1 |
| D2 | App 私钥存哪 | AWS Parameter Store SecureString + IAM Role | Security | sync-flow D2 + [feedback_aws_parameter_store.md](feedback_aws_parameter_store.md) |
| D3 | Repo slug schema | **直接复用 `spaces.slug`**(`generateUniqueSlug`:`<slugify(name)>-<7位 nanoid>`,长度 ≤ 88,远低于 GitHub 100 限);创建后**不**随 space 改名变 | Tech Lead | §2.2 + [SlugUtils.ts](common/src/util/SlugUtils.ts) |
| D4 | Backup 频率 | 每日全量 mirror 到 S3 | Ops | sync-flow D4 |
| D5 | Privacy policy 改稿 | 显式提到数据存 GitHub `jolli-vaults` org | Legal | sync-flow D5 |
| D6 | Token cache 策略 | mint 后缓存到 `expiresAt - 5min`(内存优先,落盘 fallback) | Tech Lead | sync-flow D6 |
| D7 | Provisioning 失败重试 | 指数退避,最多 5 次 | Tech Lead | sync-flow D7 |
| D8 | UI 文案 review | PR checklist "无 git/repo/commit 词汇" | Tech Lead | sync-flow D8 |
| D9 | 上线 30 天内 v2 切 Gitea 演练 | 1 次 dry run | Ops | sync-flow D9 |
| D10 | 多 tenant 隔离 | v1 单 org;schema 预留 per-tenant org | Tech Lead | sync-flow D10 |
| **D11** | **Transcripts 默认行为** | **默认 off**,plugin settings 开关;on 时进 git working tree(`<localFolder>/.transcripts/`),off 时只在 `~/.jolli/jollimemory/transcripts/` 留本地 | Tech Lead + Privacy | transient-shamir Decision 20 |
| **D12** | **Branch model**:source repo 每分支一个 `branchFolderName` vs 全压到 `main/` | **每分支一个**(`feature^x/...`);raw branch 不进入 Memory Bank repo 的 git branch | Tech Lead | transient-shamir §2.3 |
| **D13** | **fetch 轮询节奏**(plugin 长驻时) | 60-120 s 一次 `git fetch`,plus filesystem watcher 立即触发 | Plugin team | (新) |
| **D14** | **`git --version` 不足时行为** | 弹友好提示 + offline queue 保留改动 | Plugin team | sync-flow §1.4 + transient-shamir §13 |
| **D15** | **Jolli-provisioned vault vs 外部 source repo 的判别**:加 `space_content_backings.provisioned_by enum('jolli','user')` 列 vs 用 `(source_id IS NULL AND integration_id IS NULL)` 隐式区分 | 建议**加显式列**(避免隐式约定随时间漂),但留实现 review 时定 | Tech Lead | (新,§2.1 / §8.2) |
| **D16** | **per-file flags 信息存哪**(`lastMergeSummary` 等):commit message convention vs 独立表 | **commit message convention**(`[jolli-mb] merge(<file>): <summary> [model=<name>]`,backend mirror 解析后 serve 给 UI);保持 client 端无状态 | Tech Lead | (新,§2.3) |

---

## 12. 风险与 mitigation

完全继承 sync-flow §13 全部行 + 新增 git-specific:

| 风险 | 概率 | 影响 | Mitigation |
|------|------|------|-----------|
| 用户用别的 git 工具直接操作 `<localFolder>` 仓库 | 中 | 中(脏的 commit history / 推到 origin 失败) | UI 静态警告 + `.gitattributes` 标 read-only;脏 commit 不撤销,plugin 把它当用户意图,正常 push |
| GitHub repo 名撞名(slug 碰撞) | 极低(7 位 nanoid ≈ 780 亿) | 低 | 422 → backend 重 mint `generateUniqueSlug` + UPDATE `spaces.slug` + retry |
| 用户磁盘满 → `git push` 之前 commit 失败 | 中 | 低 | offline queue 保留改动;UI `○ Offline` |
| Tier-2 AI 合并产生 hallucination 写到 git history | 低 | 中(history 里有错内容) | Commit message 带 `[jolli-mb] merge:` 标记便于审计;用户可后续手 fix + commit 推回 |
| 跨设备同时 push 同分支(罕见,plugin/CLI 两设备各跑了 round) | 低 | 低 | 非 FF reject → plugin 自动 rebase + retry 最多 3 次;一直失败上抛 Tier 3 |
| Plugin 不知道 source repo 实际 `repoIdentity`(用户工作树没 remote) | 中 | 低 | fallback 到 workspace 文件夹 basename(transient-shamir §2.2);用户负责命名 |

---

## 13. Phasing(完全可独立 ship)

继承 transient-shamir 的 3 阶段思路,**重映射到这套架构**:

### Phase 1 —— Backend 凭证基础设施(本 repo)

**Scope**:

- **v1 无 schema 改动** —— GitHub org / installation_id 只放 `Config.ts`(SSM);
  现有 `spaces.backing_type='git'` + `space_content_backings` 已覆盖所有需要的列
- `GitHubAppTokenUtil` + `Config.ts` 新增字段 + 启动 SSM 加载
- `SyncRouter.ts` 的 `POST /api/mb-sync/credentials`(mint endpoint)
- `WebhookRouter.ts` 加 GitHub App push webhook handler(HMAC 验签 + 解 push event;
  复用现有 `SpaceContentBackingDao.listBackingsByRepoBranch`)
- `JolliVaultProvisioningService.ensurePersonalRepoForUser`(GitHub repo create +
  `SpaceDao.createPersonalSpaceIfNeeded` + `SpaceContentBackingDao.createBacking`)
- 一次性团队准备 runbook(sync-flow §14)实操跑过 / verify mint flow 出 `ghs_...` token

**Acceptance**:

- 单测覆盖 `GitHubAppTokenUtil`(签 JWT + mint + scope 收紧)
- curl 手测 mint endpoint 拿到 scoped token,scope 收紧到 1 repo,TTL ≤ 1h
- Webhook endpoint 验签通过,handler 仅 log 不动 git
- 旧 JM push API 完全不变(回归测试)

**为什么先**:不依赖任何客户端;backend 自己可以 verify 端到端 mint 链。

### Phase 2 —— Backend mirror + reconciler + AI merge proxy(本 repo)

**Scope**:

- `MirrorFetchUtil` + `MirrorReconcilerJob`(每小时对账)
- Webhook handler 真正调 `MirrorFetchUtil`(三层 fetch 触发的"备份路径")
- `POST /api/mb-sync/notify-push` 端点("主路径")
- `POST /api/mb-sync/ai-merge` 端点(Tier 2 proxy,复用 `JolliAgentHandler` 单 shot 模式)
- `S3BackupJob`(每日全量)

**Acceptance**:

- 手 push 一次到 `jolli-vaults/<test-slug>` repo → webhook 触发 → mirror fetch →
  `space_content_backings.last_indexed_commit_sha` 更新
- 同 push 走 `notify-push` 也能触发(测幂等 dedup)
- Reconciler 在故意 skip webhook 时 1h 内自愈
- S3 备份能成功上传 + 解密恢复

**为什么这阶段**:验证完整 backend 后端链路,客户端可以晚一步接入。

### Phase 3 —— 客户端 sync engine(客户端 repo,依赖 Phase 1-2)

**Scope**:

- `MemoryBankSyncService` + `GitCredentialsService` + `MigrateService`(plugin)
- CLI post-commit hook 改成"写文件 + 跑 sync round"
- 4 状态 UI + Settings 面板 + Tier 3 prompt
- `git --version` 启动检测 + offline queue
- `syncTranscripts` opt-in 开关
- Allow-list 客户端 enforce + repo `.gitignore` 自动写入

**Acceptance**(改造自 transient-shamir §5.5 关键场景):

1. **首次 opt-in**:user toggle on → backend provision → plugin clone → migrate prompt → 选 yes → commits → push → backend mirror 更新
2. **多设备一致性**:Device A push → notify-push + webhook 双触发 → backend mirror 同步 → Device B git pull 拿到
3. **Tier-2 AI 合并**:两机改同段 → 后 push 触发非 FF reject → rebase 出 conflict → LLM merge → commit + push 成功
4. **Tier-3 side-pick**:LLM 配的 API key 故意写错 → AI 失败 → UI `⚠ 1 conflict` → 用户点 Use mine → push 成功
5. **Re-migrate 安全**:跑 migrate 两次 → 第二次 git status 空 → 不 push,`✓ Synced`
6. **Allow-list 拒绝**:用户拖 `screenshot.png` 进 `<localFolder>/<repoFolderName>/main/` → watcher 跳过 + `.gitignore` 兜底 → 永远不 commit
7. **Offline + reconnect**:断网做 3 次本地 commit → `○ Offline — 3 changes queued` → 联网 → 自动 push → `✓ Synced`
8. **跨设备 race**:Device A push 完释放 → Device B 同 round push → 非 FF → rebase → push 成功
9. **Hidden files / symlinks**:`.DS_Store` 永远不 commit;symlink 不追踪
10. **CLI without plugin**:plugin 关闭情况下 CLI `git commit` 钩子 → CLI 自跑 sync round → backend mirror 同步

**为什么最后**:依赖 Phase 1-2 的 mint + mirror;客户端是用户可见行为,改动量最大。

### Cross-phase 守则

- **Phase 1-3 都不动旧 JM push API**;删除老路是 saturation 后的独立 PR(out of this plan)
- **不做数据 backfill**:所有 schema 改动用 `startupMaintenance` + `IF NOT EXISTS`,
  对照 CLAUDE.md "DaoPostSyncHook" 段
- **Phase 可跨周分批 ship**;每阶段独立 revertible

---

## 14. 跟 source plans 的差异 cheat sheet

| Topic | sync-flow 立场 | transient-shamir 立场 | **本 plan 取舍** |
|-------|---------------|---------------------|-----------------|
| Backend 形态 | GitHub repo + token broker | Jolli 自有 sync API(Cap 0-7) | **GitHub**(主干) |
| 用户单元 | 1 user = 1 repo | 1 user = N Memory Banks(per repoIdentity) | **1 user = 1 repo;repo 内 subdirs 分 source repo** |
| 同步元数据存储 | git 自己 + 新建 `personal_spaces.latest_commit_sha` 列 | `MemoryBankMeta` 表 + manifest.json | **git 自己 + 复用 `space_content_backings.last_indexed_commit_sha`** —— 现有 git-backed space 基础设施已覆盖,无需新表无需新列 |
| Manifest | 不需要 | clientManifest 是 Cap 1 baseline | **不引入**(git index 自带) |
| Conflict resolution | git rebase | Tier 1/2/3 pyramid | **Tier 1=git auto-merge;Tier 2=AI on conflict marker;Tier 3=binary pick**(吸收 transient-shamir 概念,绑定到 git) |
| Allow-list | 未明 | `.md` + `.json` only | **吸收 transient-shamir** |
| Migrate 操作 | 未提 | 完整规范 | **吸收 transient-shamir,作为 §4** |
| Single-active-sync | 未提 | Redis presence beacon(写硬读软) | **不引入**(git rebase + 单一 plugin 实例 + 同机 flock 已足够;跨设备 race 概率低,失败 retry 即可) |
| Transcripts opt-in | 未提 | 默认 off,per-device 开关 | **吸收 transient-shamir** |
| Plugin + CLI 分工 | 未细化 | sync peer,同核 | **吸收 transient-shamir,git 替换 sync API** |
| `localFolder` 全局设置 | 未提 | VS Code user-level setting | **吸收 transient-shamir** |
| 同步元数据物理位置 | 未提 | `~/.jolli/jollimemory/.memory-bank/<repo>/` 套子目录 | **完全打平到 `~/.jolli/jollimemory/`**:只剩 `sync-state.json` + `sync.lock` 两个文件,跟 `config.json` 平级,不再套 `.memory-bank/<user-slug>/`(1 用户 = 1 repo,N 已经为 1,子目录无意义) |
| AI merge proxy | 未提 | Cap 7 | **吸收,作为 `POST /api/mb-sync/ai-merge`** |
| 三层 fetch 触发 | 完整规范 | 不适用 | **完全吸收 sync-flow §4.2** |
| 灾难恢复 / Gitea | 完整规范 | 不适用 | **完全吸收 sync-flow §9** |

---

## 15. 附录:Linear ticket / PR 切分建议

| Phase | Linear ticket | PR 数量(估算) |
|-------|--------------|---------------|
| 1 | JOLLI-???? "Backend: GitHub App token broker + provisioning" | 3-5(schema + Config + Util + Router + WebhookRouter 框架) |
| 2 | JOLLI-???? "Backend: Mirror reconciler + AI merge proxy + S3 backup" | 3-4 |
| 3 | JOLLI-???? "Plugin + CLI: git-backed Memory Bank sync engine"(客户端 repo) | 5-7 |

每个 PR 标题严格按 [CLAUDE.md "Git Commit Rules"](CLAUDE.md),
magic word + JOLLI-xxx 必带。

---

## 16. 参考

- 主干:[`vscode-plugin-memory-bank-sync-flow.md`](vscode-plugin-memory-bank-sync-flow.md)
- 吸收来源:[`vscode-plugin-transient-shamir.md`](vscode-plugin-transient-shamir.md)
- Backend 选型对比:[`vscode-plugin-git-backend-comparison.md`](vscode-plugin-git-backend-comparison.md)
- 父任务:[JOLLI-1519](https://linear.app/jolli/issue/JOLLI-1519)
- 相关 memory:
  - [project_jolli_memory_target_audience.md](project_jolli_memory_target_audience.md)
  - [feedback_aws_parameter_store.md](feedback_aws_parameter_store.md)
  - [feedback_jm_push_contract.md](feedback_jm_push_contract.md)
  - [feedback_no_jollimemory_edits.md](feedback_no_jollimemory_edits.md)
  - [feedback_no_jollimemory_vscode_edits.md](feedback_no_jollimemory_vscode_edits.md)