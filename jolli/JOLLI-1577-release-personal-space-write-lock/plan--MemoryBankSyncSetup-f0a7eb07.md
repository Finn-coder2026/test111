---
type: plan
slug: MemoryBankSyncSetup-f0a7eb07
---

# Personal Memory Bank — 跨设备同步配置指南

本文档说明如何为 **JOLLI-1316（Personal Memory Bank 跨设备同步）** 配置后端所需的 GitHub Org、GitHub App，以及如何生成 `JM_VAULT_GITHUB_APP_INFO` 环境变量。

> 仅运维 / 后端部署者需要做这件事，每个环境（dev / staging / prod）各一份独立 App + 独立 Org。终端开发者通过 plugin / CLI 拿短期 Installation Token，不接触这些凭证。
>
> 命名说明：代码里的 `JM_VAULT_*` env vars、`getVaultGithubApp()`、`JolliVaultTokenUtil.ts` 等符号沿用了旧的 "Vault" 命名（重构成本另算）。本文档散文部分统一用 **Memory Bank** 描述这件事，**代码标识符 / 文件路径 / 路由保持原名**。

---

## 1. 架构与同步流程

下面两张图先建立整体心智模型，再看后续章节的环境变量与 GitHub 配置。

### 1.1 架构图

```mermaid
flowchart LR
  subgraph Dev["开发者设备"]
    Plugin["VSCode plugin /<br/>jolli CLI"]
    LocalRepo[".jolli/ 本地 git 仓库"]
  end

  subgraph GH["GitHub（JM_VAULT_ORG）"]
    AppGH["Memory Bank Sync<br/>GitHub App"]
    VaultRepo["per-user private repo<br/>（vault repo）"]
  end

  subgraph BE["Jolli Backend（多副本）"]
    APIKey["apiKeyMiddleware<br/>+ MEMORY_BANK_SYNC scope"]
    MBSync["/api/mb-sync/*<br/>MemoryBankSyncRouter"]
    Webhook["GitHub Webhook<br/>handler"]
    Mirror["JolliVaultGitMirror<br/>(本地裸仓 mirror)"]
    Ingest["JolliVaultIngestService"]
    Provision["JolliVaultProvisioningService"]
    LockBus["VaultLockEventBus<br/>(Mercure 跨副本广播)"]
    Cache[("Redis / MemoryDB<br/>共享缓存：lock / pending")]
    DB[("PostgreSQL<br/>SpaceContentBacking<br/>Personal Space")]
    FS[("EFS: JM_VAULT_MIRROR_DIR")]
  end

  Plugin -- "device API key" --> APIKey --> MBSync
  MBSync -- "mint installation token" --> AppGH
  Plugin -- "git push (token)" --> VaultRepo
  AppGH -. "App 私钥" .- VaultRepo

  VaultRepo -- "push event" --> Webhook
  MBSync -- "/notify-push" --> Mirror
  Webhook --> Mirror
  Mirror -- "git fetch --mirror" --> VaultRepo
  Mirror --> FS
  Mirror --> Ingest --> DB
  MBSync --> Provision --> VaultRepo
  Provision --> DB

  MBSync <--> Cache
  MBSync <--> LockBus
  LockBus -. "SSE 跨副本" .- LockBus
```

### 1.2 推送同步时序图

```mermaid
sequenceDiagram
  autonumber
  participant P as Plugin/CLI
  participant BE as Backend<br/>/api/mb-sync
  participant GH as GitHub vault repo
  participant M as GitMirror (EFS)
  participant I as IngestService
  participant DB as Personal Space<br/>(SpaceContentBacking)
  participant R as Redis (lock)

  P->>BE: POST /credentials (device API key)
  BE->>BE: ensure repo + space backing
  BE->>GH: mint installation token
  BE-->>P: { token, repoFullName, branch }

  P->>R: acquire write lock (via BE)
  P->>GH: git push origin <branch>
  GH-->>P: 200 OK

  par 即时通知
    P->>BE: POST /notify-push { branch, sha }
    BE->>M: refreshMirror(repo)
    M->>GH: git fetch --mirror
    M-->>BE: new SHA
    BE->>I: ingest(newSHA)
    I->>DB: upsert Personal Space 内容
  and 兜底
    GH-->>BE: webhook push event
    BE->>M: refreshMirror(repo)
    M->>I: ingest(newSHA)
    I->>DB: upsert（幂等）
  end

  P->>BE: POST /release-lock
  BE->>R: release lock
  BE-->>P: SSE lock event (跨副本经 Mercure 广播)
```

### 1.3 几个关键约束

- **唯一 writer**：vault repo 只接受 GitHub App installation token 推送，终端用户不直接以 GitHub 身份访问 —— 详见 §3.1。
- **双触发拉取**：`/notify-push`（即时） + webhook（兜底），都走同一条 `refreshMirror` → `ingest` 路径；`ingest` 以 commit SHA 为准做 upsert，保证幂等。
- **跨副本一致性**：write lock 状态写 Redis，lock 事件经 Mercure 广播。`vaultEnabledGuard` 里的 `isSharedCacheAvailable()` 会硬拒退化到 in-process cache 的副本，避免两台机器各自记一份锁、永不收敛。

---

## 2. 涉及的环境变量

定义见 [backend/src/config/Config.ts](../../backend/src/config/Config.ts#L311-L330)。

| 变量 | 必填 | 说明 |
|---|---|---|
| `JM_VAULT_SYNC_ENABLED` | 是 | 总开关。`false` 时所有 `/api/mb-sync/*` 端点拒绝调用，webhook 忽略 `.jolli/` 改动。先 dark-ship，确认 App 装好再翻 `true`。 |
| `JM_VAULT_ORG` | 是 | 承载所有用户 Memory Bank repo 的 GitHub 组织 slug。默认 `jolli-vaults`，每个环境应该用不同的 org（例如 `jolli-mb-sync-staging`）。 |
| `JM_VAULT_GITHUB_APP_INFO` | 是 | 序列化为 JSON 字符串的 App 凭证。形状见 §5。生产环境存 SSM Parameter Store SecureString。 |
| `JM_VAULT_INSTALLATION_ID` | 是 | App 安装到 `JM_VAULT_ORG` 后拿到的 installation id（整数）。用来 mint installation token。 |
| `JM_VAULT_MIRROR_DIR` | 否 | 本地 git mirror 目录，默认 `/var/lib/jolli/vaults`。**部署前手动创建并赋好属主权限**，backend 进程要可读写。 |

---

## 3. 准备 GitHub Org

每个用户的 Memory Bank 在 GitHub 侧落成一个 **per-user private repo**，由后端动态创建（见 [JolliVaultProvisioningService.ts:139](../../backend/src/services/JolliVaultProvisioningService.ts#L139) 调用的 `POST /orgs/:org/repos`），所以承载方必须是一个 **Org**，不能用个人账号。

### 3.1 访问模型（先理解，再做配置）

Memory Bank repo 的访问路径只有一条：

```
plugin / CLI ──device API key──▶ Jolli backend ──App 私钥 mint installation token──▶ GitHub Memory Bank repo
```

- **唯一 writer** 是 Memory Bank Sync GitHub App，通过 repo-scoped installation token 推送
- **终端用户从不**以 GitHub 身份访问那个 repo——他们只跟 Jolli backend 打交道，凭 device API key 鉴权
- 所以**不需要**把用户加为 Org member，**不需要** Outside collaborator，**不需要**配 SSO / SAML
- Org 里真正的人类成员只有 1~2 个运维 admin，用来维护这只 App 和应急处理

这同时意味着 Org 不会因「真人 collaborator 数」触发付费门槛——免费 Org 就够了。

### 3.2 操作步骤

1. 新建 GitHub Organization（例如 `jolli-mb-sync-prod`）。免费版即可。
2. **关闭** Org 的「Member privileges → Repository creation」给普通成员的权限——只有 App 应该能创建仓库。
3. **在 Org 级别禁用 GitHub Actions**——Memory Bank repo 只存 `.jolli/` 下的文件，没有任何 CI 需求。开着 Actions 反而是攻击面：一旦哪天 App 权限误配或 token 泄漏，攻击者推一个 `.github/workflows/*.yml` 就能在 GitHub 的 runner 上跑任意代码，并继承 `GITHUB_TOKEN` 的 repo 写权限。配置路径：
   - **Settings → Actions → General → Actions permissions** → 选 **Disable actions**
   - 这同时关掉所有子仓库的 Actions，App 后续 `POST /orgs/:org/repos` 创建出来的新 repo 默认继承「禁用」
   - 「Workflow permissions / Fork pull request workflows / Artifact and log retention」这几项在 Actions 被禁的前提下都不生效，不用管
4. **关掉 Org 级别的 Packages / Pages / Discussions**（Settings → 各对应小节），同样是减少攻击面——Memory Bank repo 不需要这些 surface。
5. **Base permissions = No permission**（Settings → Member privileges → Base permissions）。默认值通常已经是 No permission；显式确认一下，防止有人手动加了 Org member 后自动拿到所有 Memory Bank repo 的 read 权限。
6. 记下 org slug，作为 `JM_VAULT_ORG`。

---

## 4. 创建并配置 Memory Bank Sync GitHub App

GitHub App 必须独立于「Jolli core」那只 App（后者由 `GITHUB_APPS_INFO` 提供，对应 [getCoreJolliGithubApp()](../../backend/src/model/GitHubApp.ts#L16)）。

### 4.1 创建

进入 **Org → Settings → Developer settings → GitHub Apps → New GitHub App**（**注意**：必须从 Org 设置里创建，不要从个人账号创建——这样它默认属于这个 Org 而不是某个人）。

- **GitHub App name**：例如 `Jolli Memory Bank Sync (prod)`。
- **Homepage URL**：你的环境 origin，例如 `https://jolli.app`。
- **Webhook**：
  - **Webhook URL**：`https://<backend-host>/webhooks/github-vault`（处理器见 [WebhookRouter.ts:169](../../backend/src/router/WebhookRouter.ts#L169)，路由名沿用旧名）。
  - **Webhook secret**：用 `openssl rand -hex 32` 生成（32 字节熵 / 64 个 hex 字符），后面会塞进 `webhook_secret` 字段。这串只在创建/轮换时显示一次，先存到密码管理器或临时文件，等下要写进 SSM。
  - **Active**：勾选。
- **Repository permissions**：
  - `Administration` — **Read & write**（创建/删除仓库需要）
  - `Contents` — **Read & write**（plugin push 用的 installation token 会被 scope 到 `contents: write, metadata: read`，见 [JolliVaultTokenUtil.ts:88](../../backend/src/util/JolliVaultTokenUtil.ts#L88)）
  - `Metadata` — **Read**（强制）
- **Organization permissions**：全部 No access。
- **Account permissions**：全部 No access。
- **Subscribe to events**：勾 `Push`（其它不需要）。
- **Where can this GitHub App be installed?**：选 **Only on this account**——这只 App 只装在 `JM_VAULT_ORG` 上，没必要公开。

点 Create。

### 4.2 拿凭证

App 创建好后，在 App 设置页面收集：

| App 字段 | 对应 JSON key |
|---|---|
| App ID（顶部数字） | `app_id` |
| Slug（URL 里的，例如 `jolli-mb-sync-prod`） | `slug` |
| Client ID | `client_id` |
| 「Generate a new client secret」生成后的值（**只显示一次**） | `client_secret` |
| 创建时填的 webhook secret | `webhook_secret` |
| 「Private keys → Generate a private key」下载到的 `.pem` 全文 | `private_key` |
| App 显示名 | `name` |
| App 公开页 URL，例如 `https://github.com/apps/jolli-mb-sync-prod` | `html_url` |

私钥 `.pem` 是 PEM 格式（`-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----\n`），整段塞进 JSON 时把换行写成字面量 `\n`。

### 4.3 安装到 Org

App 设置左侧 **Install App** → 选 `JM_VAULT_ORG` → **All repositories**（Memory Bank repo 是 App 自己建的，必须授权 All 否则新建出来的 repo 不在权限范围内）→ Install。

装完跳转到的 URL 类似 `https://github.com/organizations/<org>/settings/installations/12345678`，结尾那串数字就是 `JM_VAULT_INSTALLATION_ID`。

---

## 5. 组装 `JM_VAULT_GITHUB_APP_INFO`

JSON shape 由 `GithubAppInfoSchema` 校验，序列化成单行字符串后作为环境变量值。

```json
{
  "app_id": 1234567,
  "slug": "jolli-mb-sync-prod",
  "client_id": "Iv23liXXXXXXXXXXXXXX",
  "client_secret": "<rotate-me>",
  "webhook_secret": "<rotate-me>",
  "private_key": "-----BEGIN RSA PRIVATE KEY-----\n<...>\n-----END RSA PRIVATE KEY-----\n",
  "name": "Jolli Memory Bank Sync (prod)",
  "html_url": "https://github.com/apps/jolli-mb-sync-prod"
}
```

打成一行的快捷办法（手头有 `app.json` 文件时），用 [`jq`](https://jqlang.org/)——命令行 JSON 处理工具，`-c` = compact，把多行 JSON 压成单行：

```bash
jq -c . app.json
```

Ubuntu / WSL 装 `jq`：

```bash
sudo apt install jq
```

没有 `jq` 也行，用 Python 标准库即可：

```bash
python3 -c 'import json,sys; print(json.dumps(json.load(sys.stdin)))' < app.json
```

任一命令的输出直接作为变量值。

### 5.1 本地 / dev

写到 `backend/.env.local`：

```bash
JM_VAULT_SYNC_ENABLED=true
JM_VAULT_ORG=jolli-mb-sync-dev
JM_VAULT_INSTALLATION_ID=12345678
JM_VAULT_GITHUB_APP_INFO={"app_id":1234567,"slug":"jolli-mb-sync-dev",...}
```

注意：`.env.local` 里 JSON 值**不要加引号**——`dotenv` 把整行剩余部分当字符串。如果 JSON 里需要包含 `#`，用单引号包住整段。

### 5.2 staging / prod（SSM Parameter Store）

按 [feedback_aws_parameter_store](../../../../home/foste/.claude/projects/-home-foste-jolli-jolli-338/memory/feedback_aws_parameter_store.md) 的约定，secrets 存 SSM SecureString，**不**用 Secrets Manager：

```bash
aws ssm put-parameter \
  --name "/jolli/<env>/JM_VAULT_GITHUB_APP_INFO" \
  --type SecureString \
  --value "$(jq -c . app.json)" \
  --overwrite

aws ssm put-parameter \
  --name "/jolli/<env>/JM_VAULT_INSTALLATION_ID" \
  --type String \
  --value "12345678" \
  --overwrite
```

部署管线（参考其它 `*_INFO` 类变量的现有装配逻辑）会在容器启动前把 SSM 值注入到进程环境。

---

## 6. 预创建 mirror 目录

backend 进程要写 `JM_VAULT_MIRROR_DIR`（默认 `/var/lib/jolli/vaults`）：

```bash
sudo mkdir -p /var/lib/jolli/vaults
sudo chown -R <backend-user>:<backend-user> /var/lib/jolli/vaults
sudo chmod 700 /var/lib/jolli/vaults
```

不预创建会在首次同步时报权限错误，且 webhook redelivery 会持续打 5xx。

---

## 7. 验证

部署后用一只测试设备 API key 跑一次 plugin push，或者直接：

```bash
# 1. backend 应该能 mint installation token
curl -X POST https://<backend-host>/api/mb-sync/credentials \
  -H "Authorization: Bearer <device-api-key>" \
  -H "Content-Type: application/json"
# 期望：200 + 一个短期 GitHub token

# 2. webhook 联通（GitHub App 设置 → Advanced → Recent Deliveries）
# 看到 200 OK 即握手正确
```

如果 `/credentials` 返回 503 `vault_sync_disabled`（错误码沿用旧名），按 [JolliVaultTokenUtil.ts:31](../../backend/src/util/JolliVaultTokenUtil.ts#L31) 的逻辑逐条检查：
- `JM_VAULT_SYNC_ENABLED` 是否真为 `true`
- `JM_VAULT_GITHUB_APP_INFO` 是否解析成功（启动日志里 zod schema 出错会显式打出）
- `JM_VAULT_INSTALLATION_ID` 是否非空且 > 0

---

## 8. 凭证轮换

- **Client secret / webhook secret**：在 App 设置页直接 Regenerate，把新值写回 SSM，重启 backend。两值都支持「同时存在两个」的过渡期，但本系统目前只读一个，**轮换需要短暂中断 webhook**，安排在低峰窗口。
- **Private key**：App 支持挂多把私钥，先在 GitHub 上 Generate 新私钥 → 写入 SSM → 重启 backend → 在 GitHub 删除旧私钥。
- **泄漏处理**：private_key + client_secret 任一泄漏，立即 Generate 新私钥、Regenerate client secret，旧值在 GitHub 上 Revoke 后所有用旧 key 签发的 JWT 立即失效。