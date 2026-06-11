---
type: plan
slug: vscode-plugin-memory-bank-sync-flow-d60fa902
---

# Personal Memory Bank Sync 完整流程

## 0. 文档范围

本文档把 v1 选型（GitHub Private Repo under `jolli-vaults` org）的**端到端执行流程**写完整，覆盖：

- 一次性团队准备
- 用户首次登录 + repo provisioning
- 日常 sync round
- 多设备登录
- 设备撤销
- Token 续期
- S3 冷备
- 灾难恢复 / v2 切换路径

**不在范围内**：

- 是否选 git（见主方案）
- GitHub vs 自托管对比（见 git-backend-comparison）
- 多 tenant 隔离方案细节（见 §10）

## 1. 关键概念澄清

### 1.1 两种 "org" 的命名冲突

| 概念 | 在哪里 | 谁拥有 | 数量 |
|---|---|---|---|
| **GitHub org** `jolli-vaults` | github.com | Jolli Inc.（公司） | **1 个，全局共享** |
| **Jolli tenant/org** | Jolli backend DB | Jolli 客户公司 | N 个（每个客户一个） |

```
                 GitHub.com
                      │
                      └── jolli-vaults (一个 GitHub org, Jolli 公司持有)
                              │
                              ├── my-notes-a3b7k9     (Alice 的 personal space repo)
                              ├── writing-vault-x9q2lm (Bob 的 personal space repo)
                              ├── space-k4m7nz        (Carol 的 personal space repo, 名字纯中文被 fallback)
                              └── work-log-p8r3vt     (Dave 的 personal space repo)


                 Jolli Backend DB
                      │
                      ├── tenant-A.jolli.app
                      │     ├── user Alice → personalSpace.gitRepoSlug = "my-notes-a3b7k9"
                      │     └── user Bob   → personalSpace.gitRepoSlug = "writing-vault-x9q2lm"
                      ├── tenant-B.jolli.app
                      │     └── user Carol → personalSpace.gitRepoSlug = "space-k4m7nz"
                      └── ...
```

### 1.2 关键术语

下面这些术语按**调用链顺序**排列。读完整段后你应该能在脑子里串起：
`App 私钥 → 签 App JWT → 用 App JWT 调 installation → 换 Installation Token → 用 token 跑 git`。

---

**GitHub App**

- **是什么**：GitHub 提供的一种"机器人身份"，由我们注册（一次性）并持有一份 RSA 私钥
- **跟 OAuth App 区别**：OAuth App 代表的是某个**用户**；GitHub App 是一个**独立身份**，不绑用户
- **能做什么**：用自己的私钥签 JWT，进而代表它的 installation 操作 GitHub 资源
- **在我们方案里**：注册一个叫 "Jolli Vault Sync" 的 App，私钥存 SSM Parameter Store (SecureString, KMS 加密 at rest)

---

**Installation**

- **是什么**：「某个 GitHub App **被安装到**某个 org/账号」这件事的具体实例
- **类比**：App 是「软件」，Installation 是「软件在某台机器上的安装记录」
- **标识**：每个 installation 有个数字 `installation_id`（比如 `12345678`）
- **作用范围**：installation 决定 App 能看到哪些 repo（安装时选 "All repositories" 或某些 repo）
- **在我们方案里**：把 App 安装到 `jolli-vaults` org，拿到一个 `installation_id`，**所有用户共用这一个**

---

**App JWT**（短期、仅用于换 token）

- **是什么**：一个 RS256 JWT，用 App 的 RSA 私钥签的
- **TTL**：最多 10 分钟（GitHub 硬限）
- **用途**：**只能**调 `/app/...` 系列管理 endpoint，比如：
  - `POST /app/installations/<id>/access_tokens`（换 Installation Token）
  - `GET /app/installations`（列出 installation）
- **不能**：直接用来调 git push / pull——git 协议不接 JWT，只接 Installation Token
- **签发方**：Backend 在内存里实时签，**不存盘**
- **生命周期**：签出 → 立刻换 Installation Token → 丢弃

---

**Installation Token**（短期、用于实际 git 操作）

- **是什么**：一个不透明字符串，形如 `ghs_aBcDeF123...`（GitHub-prefixed scoped token）
- **怎么换**：用 App JWT 调 `POST /app/installations/<id>/access_tokens`，body 里可以**收紧权限**：
  ```json
  {
    "repositories": ["my-writing-notes-a3b7k9"],
    "permissions": { "contents": "write" }
  }
  ```
- **TTL**：固定 1 小时（GitHub 硬限，**不可缩短**）
- **权限范围**：mint 时声明的 `repositories` ∩ `permissions` 的交集
- **怎么用**：作为 HTTPS Basic Auth 的 password（username 填 `x-access-token`），git 命令认这个
- **在我们方案里**：Backend mint 后发给 plugin；plugin 通过 `GIT_ASKPASS` 喂给 `git` 命令

---

**Device key**

- **是什么**：JOLLI-1519 引入的、**Jolli 自己签发**的 per-device API key
- **跟 GitHub 无关**：这是 Jolli backend 跟 plugin 之间认证用的，**不进 GitHub**
- **格式**：Jolli 内部定义（不透明字符串 + DB record）
- **生命周期**：用户在某台设备登录时签发；可单独吊销（删 DB row）
- **作用**：plugin 调 `POST /api/mb-sync/credentials` 时带 `Authorization: Bearer <devKey>`，backend 据此知道是哪个用户的哪台设备
- **跟 Installation Token 的关系**：plugin 拿 devKey 找 backend 要 Installation Token；backend 校验 devKey 通过后才 mint

---

**Repo slug**

- **是什么**：用户 personal space 对应的 GitHub repo 的名字
- **格式**：`<sanitized-space-name>-<6 位 base36 随机>`
  - `sanitized-space-name` 最长 93 字符
  - 总长度 ≤ 100（GitHub repo name 硬限）
- **生成规则**（首次 sync 时计算一次，**永久不变**）：
  ```
  slug = (sanitize(space.name).slice(0, 93) || 'space')
       + '-'
       + randomBase36(6)

  sanitize 步骤:
    1. NFKD normalize
    2. 转小写
    3. 把非 [a-z0-9-] 替换成 -
    4. 折叠连续 -
    5. 去掉首尾 -
  ```
- **例子**：
  - `My Writing Notes` → `my-writing-notes-a3b7k9`
  - `工作日志` → 纯中文 sanitize 后为空 → fallback → `space-a3b7k9`
  - `Foster's Personal!` → `foster-s-personal-a3b7k9`
- **完整路径**：`github.com/jolli-vaults/<slug>`
- **Rename 行为**：space 改名后 slug **不变**（创建时确定，避免改名带来的 URL 失效 / cache 失效问题）
- **碰撞处理**：6 位 base36 ≈ 21 亿组合；建 repo 时若 GitHub 返回 422 (name taken) 则重试一次
- **一对一**：每个 Jolli 用户 = 一个 personal space = **一个** repo
- **PII 注意**：slug 里可能含用户输入的 space 名片段，**不是完全 opaque**——见 §13 风险矩阵

---

### 关系速查图

```
                    ┌─────────────────┐
                    │ App RSA 私钥    │  (一次性下载, 存 SSM SecureString)
                    └────────┬────────┘
                             │ 签
                             ▼
                    ┌─────────────────┐
                    │ App JWT (10min) │  (内存里临时生成)
                    └────────┬────────┘
                             │ 调 /app/installations/<id>/access_tokens
                             │ 指定 repositories + permissions
                             ▼
                    ┌─────────────────┐
                    │ Installation    │  (TTL 1h, ghs_xxx)
                    │   Token         │  (mint 时收紧到单一 repo)
                    └────────┬────────┘
                             │ HTTPS Basic Auth
                             ▼
                    ┌─────────────────┐
                    │ git clone/push  │  → github.com/jolli-vaults/<slug>
                    └─────────────────┘


  另一条独立的链 (Jolli 自己的认证):
                    ┌─────────────────┐
                    │ Device Key      │  (plugin 持有)
                    └────────┬────────┘
                             │ Authorization: Bearer
                             ▼
                    ┌─────────────────┐
                    │ Jolli backend   │  → 校验通过后才走上面的链
                    └─────────────────┘
```

### 1.3 单 GitHub App + 单 Installation = 覆盖所有用户

**用户不需要装任何 App，不需要 GitHub 账号，全程不见 GitHub。**

```
GitHub App "Jolli Vault Sync"  ←─── 团队注册一次
        │
        │ install (只装这一次)
        ▼
jolli-vaults (org, Jolli 持有)
        │
        └── 所有用户的 repo 都在这个 org 下
```

Backend 持有的秘密有三样（都在 SSM Parameter Store, SecureString/String 按需）：
1. App private key（PEM, 启动时加载到内存）
2. `installation_id`（一个数字）
3. Webhook secret（用于 HMAC 校验 GitHub 发来的 webhook）

每次给设备签 token：用这两个签 App JWT → 调 `/app/installations/<id>/access_tokens` → 拿到 scoped 短期 token。

### 1.4 Plugin 端 git 实现：系统 `git` CLI

**选择**：插件通过 `child_process` 调用系统 `git` 命令完成 clone / fetch / commit / push。

**为什么**：

- **协议兼容性最强**——所有 git 服务端都按 git CLI 行为测试，odd corner case 最少
- **维护成本低**——升级、CVE 修复跟着 OS 包管理走，不用 plugin 自己跟库
- **大文件 / 复杂 merge 性能最好**——native binary，无需在 JS 内做 pack/unpack
- **避免引入额外 native 依赖**（`nodegit` 需要编译 libgit2，跨平台分发麻烦）

**前置条件**：

- Jolli Memory 的目标用户是开发者，**默认都已安装 git CLI**——git 本来就是他们日常工具链的一部分（写代码、跑 CI、用 GitHub/GitLab 都离不开）
- 插件启动时**显式检测** `git --version`；极少数缺失场景弹友好提示，引导安装
- 这是从需求 R1 的「不需要装 git CLI」的**有意识放宽**——基于目标用户画像合理

**Wrapper 形态**：

```typescript
// 插件内 GitClient interface
interface GitClient {
  clone(url, dir, auth): Promise<void>
  fetch(dir, auth): Promise<void>
  commit(dir, files, msg): Promise<string>  // returns sha
  push(dir, auth): Promise<void>
  status(dir): Promise<{ ahead, behind, modified, ... }>
}

// 实现走 child_process.spawn('git', [...])
// 凭证传递走 GIT_ASKPASS 环境变量或 credential helper script，避免 token 进命令行参数
```

**凭证传递安全要点**：

- **绝不**把 token 拼进 URL 后传给 `git` 命令（会进 `ps` 和 shell history）
- 用 `GIT_ASKPASS` 指向插件内的一次性脚本，脚本从环境变量读 token
- 或用 `git -c credential.helper='!f() { ...; }; f'` inline helper
- Token 仅活在子进程环境变量里，不写文件、不写 `~/.git-credentials`

## 2. 阶段 0：一次性团队准备

```
[Tech Lead + Security]
   │
   ├── ① 在 GitHub 上创建 org: jolli-vaults
   │       Free plan，无限 private repo
   │       (D1 决策点：是否需要专属 org)
   │
   ├── ② 创建 GitHub App "Jolli Vault Sync"
   │       Permissions:
   │         - contents: read/write
   │         - metadata: read
   │         - administration: write (用于建 repo)
   │       Webhook URL: https://backend.jolli.ai/v1/webhooks/github
   │       Webhook secret: <random 32 bytes>
   │       下载 .pem 私钥
   │
   ├── ③ 把 App 安装到 jolli-vaults org
   │       → 拿到 installation_id (例如 12345678)
   │
   ├── ④ 私钥 + installation_id + webhook secret 进 AWS Parameter Store
   │       (SecureString 类型, KMS 加密)
   │       Backend pod 通过 IAM Role 拿
   │
   ├── ⑤ Backend schema 加列 (挂在 personal_spaces 上, 1 user = 1 space = 1 repo):
   │       personal_spaces.gitBackend       ENUM('github','gitea','byo')
   │       personal_spaces.gitRepoSlug      VARCHAR(100) (nullable)
   │       personal_spaces.gitRepoUrl       VARCHAR (computed or stored)
   │       personal_spaces.latestCommitSha  VARCHAR (nullable)
   │
   └── ⑥ Backend 上线，准备好两个 endpoint:
           POST /api/mb-sync/credentials
           POST /v1/webhooks/github
```

**注意**：这一步**只做一次**，所有用户共享同一个 App + installation。

## 3. 阶段 1：用户首次登录 + Repo Provisioning

```
[User]                [VSCode Plugin]              [Jolli Backend]              [GitHub]
  │                          │                            │                          │
  │ 1. 登录 Jolli            │                            │                          │
  ├─────────────────────────▶│                            │                          │
  │                          │ 2. OAuth, 拿到             │                          │
  │                          │    device-scoped API key   │                          │
  │                          │    (JOLLI-1519)            │                          │
  │                          │                            │                          │
  │ 3. 用户开始用 KB         │                            │                          │
  ├─────────────────────────▶│                            │                          │
  │                          │ 4. 首次 sync 触发           │                          │
  │                          │    POST /api/mb-sync/      │                          │
  │                          │    credentials             │                          │
  │                          │    Header: Bearer <devKey> │                          │
  │                          ├───────────────────────────▶│                          │
  │                          │                            │                          │
  │                          │                            │ 5. 校验 devKey           │
  │                          │                            │ 6. 查 space.gitRepoSlug  │
  │                          │                            │    → null (首次)         │
  │                          │                            │                          │
  │                          │                            │ 7. 生成 slug:            │
  │                          │                            │    sanitize(space.name)  │
  │                          │                            │    .slice(0,93)          │
  │                          │                            │    + '-' + rand36(6)     │
  │                          │                            │    (碰撞则重试一次)     │
  │                          │                            │                          │
  │                          │                            │ 8. 签 App JWT (10min)    │
  │                          │                            │    (内存里, RS256)       │
  │                          │                            │                          │
  │                          │                            │ 9. Mint admin token      │
  │                          │                            │    (不指定 repositories) │
  │                          │                            │    POST /app/install-    │
  │                          │                            │    ations/<id>/access_   │
  │                          │                            │    tokens                │
  │                          │                            │    Auth: Bearer <JWT>    │
  │                          │                            │    { permissions:        │
  │                          │                            │       {administration:   │
  │                          │                            │        write} }          │
  │                          │                            ├─────────────────────────▶│
  │                          │                            │◀── admin token ──────────┤
  │                          │                            │                          │
  │                          │                            │ 10. 建 repo              │
  │                          │                            │     POST /orgs/jolli-    │
  │                          │                            │     vaults/repos         │
  │                          │                            │     Auth: token          │
  │                          │                            │       <admin>            │
  │                          │                            │     { name: "<slug>",    │
  │                          │                            │       private: true,     │
  │                          │                            │       auto_init: true }  │
  │                          │                            ├─────────────────────────▶│
  │                          │                            │◀─── 201 Created ─────────┤
  │                          │                            │                          │
  │                          │                            │ 11. 写 DB:               │
  │                          │                            │     space.gitRepoSlug =  │
  │                          │                            │     "<slug>"             │
  │                          │                            │     space.gitBackend =   │
  │                          │                            │     "github"             │
  │                          │                            │                          │
  │                          │                            │ 12. Mint scoped token    │
  │                          │                            │     (只能动这一个 repo)  │
  │                          │                            │     POST /app/install-   │
  │                          │                            │     ations/<id>/access_  │
  │                          │                            │     tokens               │
  │                          │                            │     Auth: Bearer <JWT>   │
  │                          │                            │     { repositories:      │
  │                          │                            │         ["<slug>"],      │
  │                          │                            │       permissions:       │
  │                          │                            │         {contents:write} │
  │                          │                            │     }                    │
  │                          │                            ├─────────────────────────▶│
  │                          │                            │◀─── { token: "ghs_..."   │
  │                          │                            │     expires_at: +1h }    │
  │                          │                            │                          │
  │                          │◀── 200 OK ────────────────│                          │
  │                          │    { gitUrl: "https://     │                          │
  │                          │       github.com/jolli-    │                          │
  │                          │       vaults/<slug>.git",  │                          │
  │                          │      token: "ghs_...",     │                          │
  │                          │      expiresAt: ... }      │                          │
  │                          │                            │                          │
  │                          │ 13. 内存 cache token       │                          │
  │                          │     until expiresAt - 5min │                          │
  │                          │                            │                          │
  │                          │ 14. git clone              │                          │
  │                          │     auth: { username:      │                          │
  │                          │       "x-access-token",    │                          │
  │                          │       password: token }    │                          │
  │                          ├──────────────────────────────────────────────────────▶│
  │                          │                                                       │
  │                          │◀──── empty repo (just README) ────────────────────────┤
  │                          │                                                       │
  │                          │ 15. 把本地 KB 文件加入工作区                          │
  │                          │     git add + commit + push                           │
  │                          ├──────────────────────────────────────────────────────▶│
  │                          │                                                       │
  │                          │ 16. POST /api/mb-sync/notify-push                         │
  │                          │     { sha: <pushed-sha> }                             │
  │                          ├───────────────────────────▶│                          │
  │                          │                                                       │
  │                          │                                          [GitHub 也触发 webhook]
  │                          │                            ◀────── POST /v1/webhooks/github
  │                          │                                                       │
  │                          │                            │ 双触发, 同一 idempotent
  │                          │                            │ handler (详细见 §4 / §4.2):
  │                          │                            │  - 校验
  │                          │                            │  - 若 sha != space.latest
  │                          │                            │    CommitSha → fetch 到
  │                          │                            │    本地 mirror
  │                          │                            │  - 更新 space.latest
  │                          │                            │    CommitSha = sha
  │                          │                            │
  ▼                          ▼                            ▼                          ▼
```

**关键不变量**：
- 用户全程**不看见**任何 git/repo/token
- Slug 是 `<sanitized-space-name>-<6 位随机>`（可能含用户输入片段，见 §13 PII 风险行）
- Token 仅活在 plugin 进程内存

## 4. 阶段 2：日常 Sync Round

```
[Plugin]                              [Backend]                         [GitHub]
   │                                      │                                 │
   │ 1. 检测到 KB 文件变化 (debounce 2s)  │                                 │
   │                                      │                                 │
   │ 2. 查内存 cache:                     │                                 │
   │    token 还有效? (now < expiresAt-5m)│                                 │
   │                                      │                                 │
   │  ├─ Yes ─▶ 跳到 step 5               │                                 │
   │  └─ No  ─▶                           │                                 │
   │                                      │                                 │
   │ 3. POST /api/mb-sync/credentials     │                                 │
   ├─────────────────────────────────────▶│                                 │
   │                                      │ a. 校验 devKey                  │
   │                                      │ b. 查 space.gitRepoSlug 已存在  │
   │                                      │ c. Mint token (skip provision)  │
   │                                      ├────────────────────────────────▶│
   │                                      │◀──── token, expiresAt ──────────┤
   │                                      │                                 │
   │◀── { gitUrl, token, expiresAt } ─────┤                                 │
   │                                      │                                 │
   │ 4. 更新内存 cache                    │                                 │
   │                                      │                                 │
   │ 5. git fetch                          │                                 │
   ├──────────────────────────────────────────────────────────────────────▶│
   │◀──── 远端没变 / 有新 commit ─────────────────────────────────────────│
   │                                      │                                 │
   │ 6. (有冲突时) 本地 merge / 调 AI     │                                 │
   │                                      │                                 │
   │ 7. commit + push                     │                                 │
   ├──────────────────────────────────────────────────────────────────────▶│
   │◀──── 200 ─────────────────────────────────────────────────────────────│
   │                                                                       │
   │ 8. POST /api/mb-sync/notify-push         │                                 │
   │    Header: Bearer <devKey>           │                                 │
   │    { sha: <pushed-sha> }             │                                 │
   ├─────────────────────────────────────▶│                                 │
   │◀──── 200 (fire-and-forget) ──────────│                                 │
   │                                      │                                 │
   │                                              [Also: GitHub webhook]
   │                                      ◀──── POST /v1/webhooks/github ──┤
   │                                      │   (可能先于 step 8 到达, 或丢失) │
   │                                      │                                 │
   │                                      │  ── 双触发, 同一 idempotent 处理 ──
   │                                      │                                 │
   │                                      │ 9. 校验 (HMAC for webhook /     │
   │                                      │    devKey for notify-push)      │
   │                                      │                                 │
   │                                      │ 10. 若 <sha> != space.latest    │
   │                                      │     CommitSha 才继续            │
   │                                      │     (SHA 无序, 用 ≠ 去重)       │
   │                                      │                                 │
   │                                      │ 11. Mint 内部 read-only token   │
   │                                      │     permissions:                │
   │                                      │       contents:read             │
   │                                      ├────────────────────────────────▶│
   │                                      │◀──── token ─────────────────────┤
   │                                      │                                 │
   │                                      │ 12. git fetch 到 backend 本地   │
   │                                      │     mirror:                     │
   │                                      │     /var/lib/jolli/vaults/      │
   │                                      │       <slug>/.git               │
   │                                      ├────────────────────────────────▶│
   │                                      │◀──── pack data ─────────────────┤
   │                                      │                                 │
   │                                      │ 13. UPDATE space.latest         │
   │                                      │     CommitSha = <new-sha>       │
   │                                      │                                 │
   │                                      │ 14. (可选) 触发下游索引/缓存    │
   │                                      │     - 重建 personal space       │
   │                                      │       内容索引                  │
   │                                      │     - 失效相关 API cache        │
   ▼                                      ▼                                 ▼
```

**频率**：每用户峰值约 10 round/h，远低于 GitHub 5000 req/h installation 限额。

### 4.1 Backend 为什么要拉一份到本地

Plugin push 到 GitHub 后，**GitHub 是 source of truth**，但 backend 需要能直接读到内容，否则：

- 用户在 Jolli **Web UI 里打开 personal space** 看不到最新内容（Web UI 不能直接拉 GitHub，否则就把 git 暴露给前端了）
- 后端的 **AI / 索引 / 检索**功能无法基于最新 KB 数据工作
- 跨用户分析、平台级运营都缺数据源

所以 **backend 维护一份每个 space 的本地 mirror**：

| 维度 | 说明 |
|---|---|
| 存储位置 | `/var/lib/jolli/vaults/<slug>/.git`（bare repo 或带 worktree） |
| 文件系统 | 单 backend 节点用本地 SSD；多节点用 EFS / 共享卷 |
| Auth | 每次 fetch 时 backend 自己 mint 一个短期 read token（不复用发给 plugin 的 token） |
| 大小估算 | 单用户 KB 普遍 <10MB；10w 用户约 1TB，可接受 |

**关键不变量**：Web UI / 内部 API **绝不**直接调 GitHub——它们只读 backend 本地 mirror。这样 GitHub 的可用性波动不会影响读路径，且不需要给前端发 GitHub token。

### 4.2 三层 fetch 触发：防 webhook 丢失

GitHub webhook 不是 100% 可靠的：
- GitHub 自身 rate limit / 偶发 outage 会丢消息
- Backend 临时 503 / 部署窗口收不到（虽然 GitHub 会重试 24h，但重试期间用户已经在等更新了）
- Webhook secret 配错时的静默失败

因此 backend 的 fetch 触发**走三层兜底**，**全部走同一个 idempotent handler**（凭 `sha != space.latestCommitSha` 去重——SHA 是 hex 字符串、没有序关系，所以用 `≠` 而不是 `>`）：

| 层级 | 触发源 | 延迟 | 可靠性 | 角色 |
|---|---|---|---|---|
| **1. Plugin 主动通知** | Plugin push 成功后立即 `POST /api/mb-sync/notify-push` | ~100ms | 高（plugin 端可重试） | **主路径**，保证用户 push 后 Web UI 立刻能看到 |
| **2. GitHub webhook** | GitHub 自动 POST 到 `/v1/webhooks/github` | ~1-3s | 中（受 GitHub 限速、可能丢） | **备份路径**，捕捉 plugin 没通知到的场景（如 plugin 崩溃、网络中断） |
| **3. Reconciler 兜底** | 每小时 cron 对 SHA | ≤1h | 极高 | **最后兜底**，捕捉 1+2 都失败的极端情况 |

**Plugin 主动通知 endpoint 设计**：

```
POST /api/mb-sync/notify-push
Header: Authorization: Bearer <devKey>
Body: { sha: "abc123..." }
Response: 200 (fire-and-forget; backend 异步处理 fetch)
```

- Plugin 端：push 200 后立即调，调用失败**不阻塞用户**——webhook + reconciler 还会兜底
- Backend 端：handler 跟 webhook handler 共用代码路径；若 `sha == space.latestCommitSha` 立刻返回 200（已经处理过）
- 安全：用 devKey 认证，跟 mint token endpoint 同一套；不需要新的认证机制

**乱序到达的处理**（webhook 和 notify-push 可能 race）：

考虑场景：plugin 连续 push A→B，notify(B) 比 notify(A) 先到 backend。
1. notify(B) 来 → fetch GitHub → HEAD=B → UPDATE latest=B ✓
2. notify(A) 来 → `A != latest(B)` → fetch GitHub → HEAD 还是 B → 如果朴素 `UPDATE latest = request.sha` 就**回退**到 A

**修法**：UPDATE 时**不信任 request 的 sha**，fetch 完读本地 mirror 的实际 HEAD 写回：

```
on (sha from webhook/notify-push):
  if sha == space.latestCommitSha: return 200 (no-op)
  git fetch into local mirror
  actualHead = git rev-parse HEAD@{upstream}     // 当前实际 HEAD
  UPDATE space.latestCommitSha = actualHead       // 用实际值, 不用 request 里的 sha
```

这样无论乱序怎么来，latest 永远是 git 当前的真值，不会倒退。

`sha != latest` 这个简单判定**只用于"要不要做 fetch"**，不直接写库。更严谨的"`sha reachable from latest`"判定（避免老 sha 再触发 fetch）在我们场景下没必要——重复 fetch 是廉价幂等操作，多 fetch 一次的代价远低于实现复杂度。

## 5. 阶段 3：多设备登录

```
[User on Device B]    [Plugin B]              [Backend]                  [GitHub]
   │                     │                        │                          │
   │ 1. 登录 Jolli       │                        │                          │
   ├────────────────────▶│                        │                          │
   │                     │ 2. 拿到 device key B   │                          │
   │                     │    (跟 A 不同)         │                          │
   │                     │                        │                          │
   │                     │ 3. POST /api/mb-sync/  │                          │
   │                     │    credentials         │                          │
   │                     ├───────────────────────▶│                          │
   │                     │                        │ 4. 校验 devKey B         │
   │                     │                        │ 5. space.gitRepoSlug 已有│
   │                     │                        │    → 直接 mint           │
   │                     │                        ├─────────────────────────▶│
   │                     │                        │◀── token (不同的) ───────┤
   │                     │                        │                          │
   │                     │◀── { gitUrl: 同一 URL  │                          │
   │                     │     token: 新的 }      │                          │
   │                     │                        │                          │
   │                     │ 6. clone 同一个 repo   │                          │
   │                     │    pull, push as usual │                          │
   ▼                     ▼                        ▼                          ▼
```

**两台设备共享同一个 repo**，token 完全独立。同 branch 并发 push 由 git 本身处理（后者要 pull/rebase）。

## 6. 阶段 4：撤销某台设备

```
[User]              [Jolli Settings UI]         [Backend]                  [GitHub]
   │                       │                        │                          │
   │ 1. 点 "Revoke         │                        │                          │
   │    Device B"          │                        │                          │
   ├──────────────────────▶│                        │                          │
   │                       │ 2. DELETE /v1/devices/B│                          │
   │                       ├───────────────────────▶│                          │
   │                       │                        │ 3. UPDATE devices SET    │
   │                       │                        │      revokedAt = now()   │
   │                       │                        │    WHERE id = B          │
   │                       │                        │                          │
   │                       │◀── 200 ────────────────│                          │
   ▼                       ▼                        ▼                          ▼
```

### Device B 上还活着的 1h token 怎么办？

- **默认（Option A）**：自然过期（≤1h 后失效），Device B 拿不到新 token（devKey 已失效）
- **紧急（Option B：丢手机这种场景）**：GitHub 没有"作废 installation 下所有 token"的 API——`DELETE /installation/token` 只作废 Authorization header 里那一个 token，无法批量。要立即全局作废只能**卸载 App → 重新走 §14.4 安装**（拿到新 `installation_id`，旧 token 全失效），代价是**所有其他设备都得重新走流程**。一般不用——1h 自然过期已经是足够小的暴露窗口

## 7. 阶段 5：Token 续期（长 sync 跨 1h 边界）

```
[Plugin]                                                                [GitHub]
   │                                                                       │
   │ 1. 大 sync 开始 (T=0)                                                 │
   │    cache token: expires at T+55min (= T+1h - 5min)                    │
   │                                                                       │
   │ 2. clone / fetch                                                      │
   ├──────────────────────────────────────────────────────────────────────▶│
   │                                                                       │
   │ 3. 本地做 AI merge / conflict resolution... 50min                     │
   │                                                                       │
   │ 4. push (T=53min)  ← 还在 cache 有效期内                              │
   ├──────────────────────────────────────────────────────────────────────▶│
   │◀── 200 ───────────────────────────────────────────────────────────────│
   │                                                                       │
   │ [另一种情况: T=58min 想 push, cache 已过期]                          │
   │                                                                       │
   │ 5. cache miss → 重新调 backend mint                                   │
   │ 6. 拿到新 token → push                                                │
   │ 7. 增加 ~200ms 延迟, 用户无感                                         │
   ▼                                                                       ▼
```

**Cache 策略**（决策点 D6）：缓存到 `expiresAt - 5min`，留 5 分钟时钟漂移 buffer。

## 8. 阶段 6：S3 冷备（每日 cron）

```
[Cron, daily 03:00]              [Backend Worker]             [GitHub]            [S3]
        │                              │                          │                 │
        ├─────── 触发 ────────────────▶│                          │                 │
        │                              │                          │                 │
        │                              │ 1. 列出所有 user repo    │                 │
        │                              │    (从 DB)               │                 │
        │                              │                          │                 │
        │                              │ 2. 对每个 user repo:     │                 │
        │                              │                          │                 │
        │                              │    a. Mint app JWT       │                 │
        │                              │    b. mint read token    │                 │
        │                              │       for this repo      │                 │
        │                              ├─────────────────────────▶│                 │
        │                              │◀── token ────────────────│                 │
        │                              │                          │                 │
        │                              │    c. git clone --mirror │                 │
        │                              ├─────────────────────────▶│                 │
        │                              │◀── bare repo ────────────│                 │
        │                              │                          │                 │
        │                              │    d. tar.gz + 加密      │                 │
        │                              │    e. 上传到 S3          │                 │
        │                              ├──────────────────────────────────────────▶│
        │                              │                          │                 │
        │                              │ 3. 写入 backup_log 表    │                 │
        ▼                              ▼                          ▼                 ▼
```

**保留策略**：每日全量 + 30 天滚动 + 月度永久归档。

## 9. 阶段 7：灾难恢复（切到自托管 Gitea）

```
[Ops] 决定切换
   │
   ├── 1. 在自托管 Gitea 上准备 admin API key (存 SSM Parameter Store)
   │
   ├── 2. 写 migration job (per-space atomic):
   │      a. 锁定 space.sync_lock = "migrating"
   │      b. 从 S3 拉最新 mirror (或从 GitHub 拉, 如果可达)
   │      c. Gitea admin API 创建 <gitea>/jolli-vault/<slug>
   │      d. git push --mirror 到 Gitea
   │      e. UPDATE personal_spaces SET
   │           gitBackend = 'gitea',
   │           gitRepoUrl = '<gitea>/jolli-vault/<slug>'
   │         WHERE id = ?
   │      f. 解锁
   │
   ├── 3. Backend mint endpoint 根据 space.gitBackend 路由:
   │      if (space.gitBackend === 'github')  → GitHub installation token
   │      if (space.gitBackend === 'gitea')   → Gitea admin API token
   │
   └── 4. 下次 plugin 调 /api/mb-sync/credentials, 返回 Gitea URL
         插件无感切换 (git 协议本身不区分服务端是 GitHub 还是 Gitea)
```

### 9.1 为什么选 Gitea 作为自托管候选

- **Go 单二进制 + SQLite/Postgres**：部署一台机器即可起步，运维门槛低
- **API 兼容 GitHub 风格**：迁移层适配代码量小（mint endpoint 主要替换 admin token 换发的 endpoint URL）
- **资源占用极低**：~500MB 内存即可跑起，10w 用户 1 台中等 VM 撑得住
- **社区活跃 + 商业支持**：2022 年 Gitea Ltd. 成立后有正式企业版可选；同时 Forgejo（社区 fork）保持代码兼容，如果将来 Gitea 商业化偏离 OSS 路线，**切 Forgejo 几乎是零成本（API 一致）**

### 9.2 Gitea 扩展性 / 并发性 / 稳定性

| 维度 | 评估 | 说明 |
|---|---|---|
| **单机性能** | ✅ 强 | 16C/32G 单机撑 ~5000 活跃用户 / 10w repo 没问题；Go 的并发模型抗 HTTP API 高峰能力强 |
| **数据库瓶颈** | ⚠ 早期换 Postgres | SQLite 在 ~1w 用户/10w repo 量级开始 IO 瓶颈；超过 5k 用户应切 Postgres + 连接池调优 |
| **Git 操作并发** | ⚠ 仓库级写锁 | 同一 repo 并发 push 会排队；我们场景下单用户 = 单 repo，concurrency 由用户多设备数决定，**实际 <10 并发/repo**，不构成瓶颈 |
| **HTTP API 并发** | ✅ 强 | 几万 QPS 不是问题；mint token 是廉价操作，远低于物理 I/O |
| **水平扩展** | ⚠ 需自己拼 | Gitea 本身**没有原生 HA / multi-node**；扩展路径：仓库放共享存储（NFS/Ceph/MinIO）+ Postgres 主从 + 多 Gitea 实例 + LB；但要小心 git push 的仓库级锁跨节点协调 |
| **存储扩展** | ✅ 线性 | personal KB markdown 单 repo <10MB，10w 用户约 1TB；用 EFS / Ceph 横向扩 |
| **可用性** | ⚠ 取决于运维 | 单节点容易达 99.5%；99.9%+ 要做 active-passive failover；99.99% 几乎不现实（不像 GitHub 那种规模的运维投入） |
| **CI/CD（如果需要）** | ⚠ Gitea Actions 较新 | 1.20+ 加了 Actions，兼容 GH Actions 语法但生态浅；我们 v2 暂不依赖 |
| **审计 / Secret Scanning** | ❌ 弱 | 自己加 logging；没有 GitHub 那种 Secret Scanning / Dependabot |
| **运维成本** | ⚠ 中 | 小 VM ~$50-80/月 + 工程师每月 4-8 小时维护 + on-call rotation |

**对我们 v2 场景的契合度**：
- 我们用 Gitea 只做 git 存储（不用 issue / wiki / CI），所以**只会用到它最稳定的核心**
- Personal KB 操作模式是「单 repo + 偶发 push + 多人读」，跟 Gitea 的 sweet spot（中小团队 / 单用户单 repo）完美匹配
- 长期 10w+ 用户时考虑：仓库分片到多个 Gitea 实例（按 hash(slug) 路由），每个实例独立 Postgres，水平扩展无瓶颈

### 9.3 v2 切换的触发条件（任意一条命中再评估）

- 用户量 > 5w 且 GitHub Free org 出现 secondary rate limit 压力
- 大客户合规要求数据完全自托管（不能在 GitHub）
- GitHub 持续不稳定影响 sync 体验
- 法务确认需要 SOC2 / HIPAA / GDPR Article 28 强合规
- 出现 GitHub 不支持的产品能力需求（细粒度 ACL / 自定义 hook 等）

## 10. 多 Tenant 隔离策略（待 align）

**问题**：所有 Jolli tenant 的用户 repo 都放在同一个 `jolli-vaults` GitHub org 下，是否合理？

### 方案对比

| 方案 | 描述 | 优点 | 缺点 |
|---|---|---|---|
| **A. 单 org（v1 默认）** | 所有 tenant 共享 `jolli-vaults` | 最简单；一个 App + 一次 install | 爆炸半径全平台；GitHub Audit Log 混在一起 |
| **B. Per-tenant org** | `jolli-vaults-acme`, `jolli-vaults-globex`... | 物理隔离；爆炸半径限定单 tenant；可单独迁移/导出 | 同一 GitHub App 要 install N 次；管理 N 个 installation_id；create org 不开放 API |
| **C. 按规模分片** | 普通用户共享 shared-N，企业客户单独开 org | 平衡复杂度和隔离 | 实现复杂；迁移成本高 |
| **D. GitHub Team 软隔离** | 单 org 内每 tenant 一个 Team | 多一层审计 | 还是同 org，硬隔离弱 |

### 建议

**v1 默认走方案 A**，因为：
- 单 org 撑到 10w+ 用户没问题
- 简化运维

**但在 schema 上预留 per-tenant 拆分能力**：

```typescript
Tenant {
  id: string
  githubOrgName: string   // 默认 'jolli-vaults', 将来可改
  githubInstallationId: number  // 对应 installation_id
}
```

Mint endpoint 优先从 `tenant.githubOrgName` 读，没有则回落到 `jolli-vaults`。这样 v1 不动逻辑，v2 想切到方案 B/C 不用迁数据库。

## 11. 全流程关键不变量

| 不变量 | 保证手段 |
|---|---|
| 用户运行时零感知 git | UI 文案不含 git/repo/commit；token 不出 plugin 进程内存（前置条件：用户已装 git CLI，启动时检测） |
| Token 不进命令行 / 不写盘 | `GIT_ASKPASS` 传 token 走环境变量；不用 `~/.git-credentials` |
| Token TTL ≤ 1h | GitHub 硬性 + cache 到 expiresAt - 5min |
| 单 token 只能动单 repo | mint 时声明 `repositories: ["<slug>"]` |
| Device 撤销 ≤ 1h 内生效 | 删 devKey → 旧 token 自然过期 |
| 私钥仅活在 backend 进程内存 | 启动从 SSM SecureString 加载（KMS 加密 at rest）；用 Node `crypto.sign` 本地签 App JWT；不写本地文件；进程退出即清除 |
| Webhook 必须验签 | HMAC SHA-256 校验 `X-Hub-Signature-256` |
| 任何写操作可恢复 | S3 mirror + 每日全量备份 |
| 多 tenant 隔离靠 backend | `user → personalSpace → gitRepoSlug` 映射唯一可信源 |
| Web UI / 内部读路径不直连 GitHub | 所有读走 backend 本地 mirror (见 §4.1)；GitHub 只是 sync 通道，不是读源 |
| Backend mirror 一致性最终保证 | 三层触发兜底（plugin notify-push + webhook + reconciler，见 §4.2）；handler 全 idempotent |

## 12. 待 align 决策点

| # | 决策 | 建议默认 | 谁定 |
|---|------|----------|------|
| D1 | GitHub org 用现有还是新建 | 新建 `jolli-vaults` | Tech Lead |
| D2 | App private key 存哪 | AWS Parameter Store (SecureString) + IAM Role | Security |
| D3 | Repo 命名 schema | `<sanitized-space-name>-<6 位 base36>`, 总长 ≤100, slug 不随 space 改名变 | Tech Lead |
| D4 | Backup 频率 | 每日全量 mirror 到 S3 | Ops |
| D5 | Privacy policy 改稿 | 显式提到数据存 GitHub | Legal |
| D6 | Token TTL cache 策略 | mint 后缓存到 `expiresAt - 5min` | Tech Lead |
| D7 | Provisioning 失败重试 | 指数退避，最多 5 次 | Tech Lead |
| D8 | UI 文案 review 流程 | PR 加 checklist "无 git/repo 词汇" | Tech Lead |
| D9 | 迁移演练 | v1 上线 30 天内一次 dry run | Ops |
| **D10** | **多 tenant 隔离** | **方案 A + schema 预留 B 切换** | **Tech Lead** |

## 13. 风险与 mitigation 矩阵

| 风险 | 概率 | 影响 | Mitigation |
|---|---|---|---|
| GitHub App private key 泄漏 | 低 | **极高** | 私钥仅存 SSM SecureString + 启动加载到 pod 内存（不写盘）；监控异常 mint 频率；轮换流程见 §14.9 |
| GitHub Free org TOS 变动 | 低-中 | 中 | 关注 policy；备好 Gitea 迁移 runbook (见 §9) |
| GitHub 长期 outage (>4h) | 低 | 中 | offline queue + 友好 UI 文案；自动重试 |
| Mint endpoint 被滥用 | 中 | 中 | 按 device key 限流；exponential backoff |
| 用户 commit binary / 大文件 | 中 | 低 | sync 客户端 enforce allow-list |
| GitHub 误判 abuse 封号 | 低 | 高（全 tenant） | 提前沟通；保持冷备；考虑方案 B 缩小爆炸半径 |
| 用户尝试访问 repo URL | 低 | 低 | 不在 client 端展示 URL；slug 含随机后缀，单凭 space 名猜不到 |
| Slug 含用户输入的 space 名片段 (PII 风险) | 中 | 低-中 | privacy policy 显式披露 "space name appears in our internal storage identifiers"；内部日志中对 slug 做 redact；用户敏感 space 名属于 acceptable risk |
| Webhook 投递失败 | 中 | 低 | 三层触发（见 §4.2）：plugin 主动 notify-push（主）+ webhook（备）+ reconciler（兜底）；handler 全局 idempotent |
| Backend 本地 mirror 损坏/丢失 | 低 | 中（Web UI 读路径中断） | `git fetch --prune` 自愈；最坏情况从 GitHub 重新 `clone --mirror`；多节点共享存储有冗余 |
| 用户未安装 git CLI | 低-中 | 中（无法 sync） | 启动时 `git --version` 检测；缺失时引导安装，offline queue 保留改动 |
| Token 经 `git` 命令泄漏到 `ps` / shell history | 低 | 高 | 走 `GIT_ASKPASS`，token 仅进子进程环境变量，不进 argv |

## 14. GitHub App 申请与安装 Runbook

本章是 §2 阶段 0 的**逐步操作手册**，给 Tech Lead / Ops 在真要起一套环境时照做。约 30 分钟可走完一遍。

**前置要求**：
- 一个有权限创建 GitHub Org 的 GitHub 账号（建议用 Jolli 公司专用账号，不是个人）
- AWS CLI 已配 + 有写 Parameter Store 权限
- 本机有 `openssl`、`curl`、`jq`

---

### 14.1 创建 `jolli-vaults` GitHub Org

1. 登录 [github.com](https://github.com) 用 Jolli 公司 admin 账号
2. 右上角头像旁的 ➕ → **New organization**
3. 选 **Free** plan
4. 填表：
   - Organization account name: `jolli-vaults`
   - Contact email: 用一个 Jolli 团队邮箱（不要私人邮箱）
   - This organization belongs to: My personal account（或选公司 Enterprise，如果有的话）
5. 点 **Next** → 跳过 invite members
6. **关键设置**：进入 org → Settings → Member privileges
   - Base permissions: **No permission**（默认只有 owner / App 可以做事）
   - Repository creation: **Disabled for members**（防止人为污染）

记一下 org 名字：`jolli-vaults`（本文后续都用这个）。

---

### 14.2 注册 GitHub App "Jolli Vault Sync"

1. 进入：`https://github.com/organizations/jolli-vaults/settings/apps`
2. 点 **New GitHub App**
3. 填表：

   | 字段 | 值 | 说明 |
   |---|---|---|
   | GitHub App name | `Jolli Vault Sync` | 全局唯一，撞名会被拒 |
   | Description | `Backend integration for personal memory bank sync` | |
   | Homepage URL | `https://jolli.ai` | 必填 |
   | **Webhook → Active** | ✅ 勾上 | |
   | **Webhook URL** | `https://backend.jolli.ai/v1/webhooks/github` | 替换成实际 backend 域名 |
   | **Webhook secret** | `$(openssl rand -hex 32)` 生成的值 | **先在本地生成、记好**，等下要写两次：填这里 + 进 Parameter Store |

4. **Permissions**（按 §1.4 的最小化原则）：

   | 类别 | 权限 | 级别 |
   |---|---|---|
   | Repository permissions → Contents | Read and write | 必需 |
   | Repository permissions → Metadata | Read-only | 自动给 |
   | Repository permissions → Administration | Read and write | 用于建 repo |
   | Repository permissions → Webhooks | No access | 不需要（webhook 在 App 级别） |
   | Organization permissions → Administration | Read-only | 用于查 org info |
   | 其它所有项 | **No access** | 严格最小化 |

5. **Subscribe to events**：
   - ✅ Push
   - ✅ Repository（建 repo 后能收到确认）
   - 其它**不勾**

6. **Where can this GitHub App be installed?**
   - 选 **Only on this account**（不允许其他 org 安装我们的 App）

7. 点 **Create GitHub App**

创建后跳到 App 设置页。**记下顶部的 App ID**（一个数字，如 `1234567`）。

---

### 14.3 下载并保存私钥

1. 在 App 设置页**滚到最下面**，找 **"Private keys"** 区
2. 点 **Generate a private key**
3. 浏览器自动下载一个 `.pem` 文件，类似：
   ```
   jolli-vault-sync.2026-05-15.private-key.pem
   ```
4. **重要**：
   - 这个文件**只能下载一次**（之后只能再生成新的，旧的作废）
   - 不要 commit 进任何 git repo
   - 不要发邮件 / Slack
   - 下面立刻走 §14.5 进 Parameter Store，进完就**删本地文件**

---

### 14.4 安装 App 到 `jolli-vaults` Org

1. 在 App 设置页**左侧栏**点 **Install App**
2. 找到 `jolli-vaults` → 点右边的 **Install**
3. 选 **All repositories**（因为我们会动态创建 repo，每个用户一个）
4. 点 **Install**
5. 安装完成后浏览器 URL 会变成类似：
   ```
   https://github.com/organizations/jolli-vaults/settings/installations/87654321
   ```
   末尾那个数字就是 **`installation_id`**（如 `87654321`），**记下来**。

---

### 14.5 把凭证写入 AWS Parameter Store

```bash
# 假设私钥 .pem 在当前目录
PEM_FILE="jolli-vault-sync.2026-05-15.private-key.pem"

# 1. 私钥 (SecureString, KMS 加密; 私钥 ~1.7KB, 标准 tier 4KB 上限够用)
aws ssm put-parameter \
  --name "/jolli/github-app/jolli-vault-sync/private-key" \
  --description "RS256 private key for Jolli Vault Sync GitHub App" \
  --type "SecureString" \
  --value "$(cat "$PEM_FILE")"

# 2. App ID（用 §14.2 步骤 7 记的数字; String 即可）
aws ssm put-parameter \
  --name "/jolli/github-app/jolli-vault-sync/app-id" \
  --type "String" \
  --value "1234567"

# 3. Installation ID（用 §14.4 记的数字）
aws ssm put-parameter \
  --name "/jolli/github-app/jolli-vault-sync/installation-id" \
  --type "String" \
  --value "87654321"

# 4. Webhook secret（用 §14.2 步骤 3 生成的那个 hex 值; SecureString）
aws ssm put-parameter \
  --name "/jolli/github-app/jolli-vault-sync/webhook-secret" \
  --type "SecureString" \
  --value "<hex string>"

# 5. 立刻删本地私钥
shred -u "$PEM_FILE"   # Linux
# 或: rm -P "$PEM_FILE"  # macOS
```

**权限 IAM policy 模板**（给 backend pod 的 IAM role）：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ssm:GetParameter", "ssm:GetParameters", "ssm:GetParametersByPath"],
      "Resource": [
        "arn:aws:ssm:*:*:parameter/jolli/github-app/jolli-vault-sync/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["kms:Decrypt"],
      "Resource": "arn:aws:kms:*:*:key/<aws-managed-ssm-key-id>"
    }
  ]
}
```

---

### 14.6 Backend 环境变量

Backend 启动时通过 IAM Role 拉 Parameter Store 中的值。`Config.ts` 加这几个字段：

```typescript
// backend/src/config/Config.ts (configSchema/server)
{
  githubAppPrivateKey: z.string().describe(
    'PEM-encoded RS256 private key for the GitHub App; load from Parameter Store at boot'
  ),
  githubAppId: z.string().regex(/^\d+$/),
  githubAppInstallationId: z.string().regex(/^\d+$/),
  githubAppWebhookSecret: z.string().min(32),
  githubAppOrgName: z.string().default('jolli-vaults'),
}
```

启动时通过 `aws-sdk` (`@aws-sdk/client-ssm`) 用一次 `GetParametersByPath`（前缀 `/jolli/github-app/jolli-vault-sync/`, `WithDecryption: true`）把 4 个参数加载到 `Config`，然后**不再读 Parameter Store**（避免每次 mint 都走外部调用）。

---

### 14.7 验证：手动跑一次 mint flow

把下面这段 Node.js 脚本放到 `tools/verify-github-app/index.ts`，本地跑一遍：

```typescript
import { createPrivateKey, sign } from 'crypto';
import fetch from 'node-fetch';

const APP_ID = process.env.GITHUB_APP_ID!;
const INSTALLATION_ID = process.env.GITHUB_APP_INSTALLATION_ID!;
const PRIVATE_KEY_PEM = process.env.GITHUB_APP_PRIVATE_KEY!;

// 1. 签 App JWT (10 分钟有效)
function makeAppJwt(): string {
  const now = Math.floor(Date.now() / 1000);
  const header = Buffer.from(JSON.stringify({ alg: 'RS256', typ: 'JWT' })).toString('base64url');
  const payload = Buffer.from(JSON.stringify({
    iat: now - 60,
    exp: now + 600,
    iss: APP_ID,
  })).toString('base64url');
  const signingInput = `${header}.${payload}`;
  const key = createPrivateKey(PRIVATE_KEY_PEM);
  const signature = sign('RSA-SHA256', Buffer.from(signingInput), key).toString('base64url');
  return `${signingInput}.${signature}`;
}

async function main() {
  const jwt = makeAppJwt();

  // 2. Mint installation token
  const r = await fetch(
    `https://api.github.com/app/installations/${INSTALLATION_ID}/access_tokens`,
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${jwt}`,
        'Accept': 'application/vnd.github+json',
      },
      body: JSON.stringify({
        permissions: { contents: 'write', administration: 'write' },
      }),
    }
  );
  const body = await r.json();
  console.log('Installation token:', body);
  // 期望: { token: 'ghs_...', expires_at: '...', permissions: {...} }
}

main().catch(console.error);
```

跑：
```bash
GITHUB_APP_ID=1234567 \
GITHUB_APP_INSTALLATION_ID=87654321 \
GITHUB_APP_PRIVATE_KEY="$(aws ssm get-parameter \
  --name /jolli/github-app/jolli-vault-sync/private-key \
  --with-decryption \
  --query 'Parameter.Value' --output text)" \
ts-node tools/verify-github-app/index.ts
```

✅ 看到 `ghs_xxx` 形式的 token 输出，说明 App + Installation + 私钥三者拼装正确。

---

### 14.8 故障排查

| 错误 | 含义 | 处理 |
|---|---|---|
| `401 Bad credentials` | App JWT 签错（私钥不匹配、时钟漂移、exp 太长） | 检查私钥完整、`exp - iat ≤ 600`、机器时钟同步 NTP |
| `404 Not Found` | installation_id 错，或这个 installation 不存在 | 重新核对 §14.4 记的数字；或回 GitHub App 设置页看 Install App |
| `403 Resource not accessible by integration` | App permission 没勾够 | 回 §14.2 步骤 4 检查 permissions；改后**用户要 accept 新权限**（GitHub 会通知 org owner） |
| `422 Validation Failed` on create repo | repo 名 conflict / 字符非法 | sanitize 出来的 slug 不合规；retry 随机后缀 |
| Webhook 收不到 | `Active` 没勾、URL 写错、secret 不一致 | App 设置页 → Advanced → Recent Deliveries 看 GitHub 实际发了什么 |
| `401` 但 token 是新的 | token 已超过 1h | 检查 cache 边界，确认 `expiresAt - 5min` 逻辑 |

---

### 14.9 Rotation / 应急

**私钥轮换**：
1. App 设置 → Private keys → Generate a new private key
2. 用 `aws ssm put-parameter --overwrite` 把新私钥写回同一个 parameter name（Parameter Store 自动保留 version history）
3. Backend 切到新 secret 后，在 GitHub App 设置里 **delete old private key**
4. 关键：**两个私钥可同时活着**（GitHub 允许多个），先切再删，零停机

**Installation 失效（被 org owner 误卸载）**：
1. 重新走 §14.4 装回去 → 拿到**新的** `installation_id`
2. 更新 Parameter Store 的 `installation-id`
3. Backend 重启或 hot-reload config
4. **不影响 repo 数据**（repo 仍在 org 下）

**整个 org 失守 / 被封**：
1. 走 §9 灾难恢复 → 切自托管 Gitea
2. S3 mirror 是兜底数据源

## 附录：参考链接

- [GitHub Apps documentation](https://docs.github.com/en/apps)
- [Installation access tokens](https://docs.github.com/en/rest/apps/apps#create-an-installation-access-token-for-an-app)
- 主方案：[`vscode-plugin-transient-shamir.md`](vscode-plugin-transient-shamir.md)
- 选型对比：[`vscode-plugin-git-backend-comparison.md`](vscode-plugin-git-backend-comparison.md)
- 父任务：[JOLLI-1519](https://linear.app/jolli/issue/JOLLI-1519)