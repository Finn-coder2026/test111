---
type: plan
slug: vscode-plugin-git-backend-comparison-2aa8f1b8
---

# Git Backend 选型对比：候选评估

> 配套文档：[`vscode-plugin-transient-shamir.md`](vscode-plugin-transient-shamir.md)（Personal Memory Bank 跨设备 sync 主方案）

## 0. 背景与范围

主方案选用「git private repo」作为 Personal Space 的存储与同步后端（替代原 plan 设计的 8-capability 自研协议）。剩下的关键决策是：**用哪一家 git server？**

本文档把 7 个现实候选放到同一张表上评估：

- **GitHub Private Repo**（managed）—— v1 首选
- **Forgejo / Gitea / GitLab CE / Gitness / Pagure / OneDev**（自托管）—— v2 候选

另有 **Gogs / Soft Serve / gitolite** 三家因明显不契合在 §2.1 解释后排除，详见附录 C。

**不在范围内**：
- 是否真的要用 git（已 align，见主方案）
- Bring-your-own git server 这条用户逃生通道的实现细节

## 1. 需求清单

按优先级排序。P0 = 必须满足；P1 = 强需求；P2 = 加分项。

| # | 需求 | 优先级 | 说明 |
|---|------|--------|------|
| R1 | 用户对 git 完全无感知 | P0 | 不输入凭证、不见凭证、不知道底下是 git、不需要装 git CLI |
| R2 | per-device 凭证隔离 | P0 | 跟 [JOLLI-1519](https://linear.app/jolli/issue/JOLLI-1519) device-scoped API key 对齐；撤销单个设备不影响其他 |
| R3 | private + 仅 backend 可达 | P0 | 用户数据 = personal KB，绝不能 public 或被其他用户访问 |
| R4 | 短命 token（≤1h） | P0 | 即使泄漏窗口也极短 |
| R5 | 跟现有 Jolli auth 体系无缝衔接 | P0 | 用户登录 Jolli 即可，不需要第二次授权 |
| R6 | Per-user repo 自动 provisioning | P0 | 用户 sign-in 后第一次 sync 自动建 repo，**用户不点任何按钮** |
| R7 | Sync 频率支持：每用户 ~10 round/h 峰值 | P0 | 多设备 + 文件变化触发，token mint 不能成为瓶颈 |
| R8 | Webhook 通知 backend（用于 catalog 同步） | P1 | git push 后 backend 需要更新 catalog 表的 `latestCommitSha` |
| R9 | 数据冷备到 Jolli 自有 S3 | P1 | 即使 backend provider 失效也能完整恢复 |
| R10 | 99.9%+ 可用性 | P1 | Sync 是产品核心体验，停机影响大 |
| R11 | v1 到 v2 平滑切换 git provider | P1 | 不能因为选了 v1 backend 把未来锁死 |
| R12 | 数据归属符合隐私 policy | P1 | 用户数据存哪里、谁能访问、需要法务可披露 |
| R13 | 运维负担可控 | P2 | 团队规模有限，越少 on-call 越好 |
| R14 | 短期成本可控 | P2 | v1 用户数 < 1w 时不应有显著基础设施 cost |
| R15 | 长期可扩展（10w+ 用户） | P2 | 跨过 v1 不应触底 |

## 2. 候选 × 需求 总览对比

### 2.1 候选范围说明

7 个候选都满足「有可编程 admin API + 支持代签 token + token 可按 repo/permission 范围缩减」这三条**入围条件**——这是我们的 backend-mediated mint 模型的硬性前提。

排除的 3 家（详见附录 C）：
- **Gogs**：维护放缓，社区动能基本转移到 Gitea/Forgejo
- **Soft Serve**：SSH-first，HTTP API 弱，不契合 token mint 模型
- **gitolite + bare git**：无 HTTP admin API，无 token 概念，根本套不上

### 2.2 总览对比表

> Legend：✅ = 满足且优秀  ⚠ = 满足但有 caveat  ❌ = 不满足或显著劣势

#### A. 需求契合度（R1–R15）

| 维度 | GitHub | Forgejo | Gitea | GitLab CE | Gitness | Pagure | OneDev |
|---|---|---|---|---|---|---|---|
| **R1** 零感知 | ✅ App + isomorphic-git | ✅ admin API + isomorphic-git | ✅ 同 Forgejo | ✅ admin API | ✅ | ✅ | ✅ |
| **R2** per-device 隔离 | ✅ token per mint，可标 `device:<label>` | ✅ 命名 token，可吊销 | ✅ 同 | ✅ project access token | ✅ | ✅ | ✅ |
| **R3** private only | ✅ Org private repo | ✅ 私有 instance + 网络层锁 | ✅ 同 | ✅ | ✅ | ✅ | ✅ |
| **R4** 短命 token | ⚠ **固定 1h**（GitHub 硬性） | ✅ 任意 TTL（建议 10min） | ✅ 同 | ✅ 任意 | ✅ | ✅ | ✅ |
| **R5** 衔接 Jolli auth | ✅ Backend JWT 即可 | ✅ admin API 即可 | ✅ 同 | ✅ | ✅ | ✅ | ✅ |
| **R6** 自动 provision | ✅ `/orgs/{org}/repos` | ✅ Admin API 创建 | ✅ 同 | ✅ | ✅ | ✅ | ✅ |
| **R7** Mint 配额 | ✅ 5000 req/h per installation | ✅ 自定义无限 | ✅ 同 | ✅ 自定义 | ✅ | ✅ | ✅ |
| **R8** Webhook | ✅ 原生 | ✅ 原生 | ✅ 同 | ✅ 原生 | ✅ | ✅ | ✅ |
| **R9** S3 冷备 | ⚠ 需 cron `git clone --mirror` | ⚠ 同（自机器更易 streaming backup） | ⚠ 同 | ⚠ 同 | ⚠ 同 | ⚠ 同 | ⚠ 同 |
| **R10** 可用性 | ✅ ~99.95%（GitHub 兜底，**outage 不可控**） | ⚠ 自维，目标 99.9% 需 multi-region | ⚠ 同 | ⚠ 自维 | ⚠ 自维 | ⚠ 自维 | ⚠ 自维 |
| **R11** 切换灵活性 | ✅ Repo URL 是 schema column | ✅ 同 | ✅ 同 | ✅ 同 | ✅ 同 | ✅ 同 | ✅ 同 |
| **R12** 数据归属 | ⚠ **GitHub Inc. (US 主权)** | ✅ 完全自主 | ✅ 同 | ✅ | ✅ | ✅ | ✅ |
| **R13** 运维负担 | ✅ **零运维** | ⚠ 中（单 VM + Postgres） | ⚠ 中 | ❌ 高（多组件 + HA） | ⚠ 中 | ⚠ 中 | ⚠ 中（JVM 运维） |
| **R14** v1 成本 | ✅ **Free org plan** | ⚠ ~$30/mo (VM+DB) | ⚠ 同 | ❌ ~$100+/mo | ⚠ ~$30/mo | ⚠ ~$50/mo | ⚠ ~$50/mo |
| **R15** 长期扩展 | ✅ GitHub 替我们扛百万 repo | ⚠ vertical first，水平需做 | ⚠ 同 | ✅ 官方 HA 方案成熟 | ⚠ HA 未成熟 | ⚠ 文档不足 | ❌ 主要 vertical |

#### B. 稳定性

| 维度 | GitHub | Forgejo | Gitea | GitLab CE | Gitness | Pagure | OneDev |
|---|---|---|---|---|---|---|---|
| 代码成熟度（年） | 极高（15+ yr） | 中（fork 自 2022；继承 Gitea 7+ yr） | 高（7+ yr） | 极高（13+ yr） | 低（~2 yr） | 高（8+ yr，Fedora 实战） | 中（~5 yr） |
| Bug-fix cadence | 持续滚动 | 月度 release | 月度 release | 月度 release | 高速演进（API 仍变） | 季度 release | 季度 release |
| API 稳定性 | ✅ versioned + 多年向后兼容 | ✅ 跟 Gitea API 几乎 100% 兼容 | ✅ 跟 Forgejo 兼容 | ✅ versioned REST + GraphQL | ⚠ 仍在演进 | ✅ 稳定 | ✅ 稳定 |
| 生产部署量级 | 全球巨型 | 中（Codeberg + 部分企业） | 高（数千公司） | 巨大（企业主流） | 小（早期 adopter） | 中（Fedora 28k+ 用户实例） | 小（< 千实例） |
| 已知致命 CVE 频率 | 低（GitHub 修复极快） | 低 | 低 | 低 | 待观察 | 低 | 低 |

#### C. 单实例负载能力

> 数据来源：官方文档 + 社区公开 benchmark + 大型公开实例实战数据。Single-node baseline：4 vCPU / 16GB RAM / SSD。

| 维度 | GitHub | Forgejo | Gitea | GitLab CE | Gitness | Pagure | OneDev |
|---|---|---|---|---|---|---|---|
| 单实例 repo 容量上限 | N/A（无限） | ~10w 验证过 | ~10w 验证过 | ~1w 用户后建议 HA | 小范围验证 | ~3w（Fedora 实战） | < 1w |
| 单实例并发 git ops/sec | N/A | 数百（4 核可达 200-400） | 同 | 单节点 ~10-50（瓶颈在 Rails） | 待第三方 benchmark | 数百 | 待 benchmark |
| 推荐用户上限/实例 | N/A | ~5w | ~5w | ~1w（再多上 HA） | 待 stress test | ~3w | < 5k |
| RAM 最低需求 | N/A | 256MB | 256MB | **4GB**（包括 Sidekiq+Redis+Postgres） | 512MB | 1GB | 1GB+（JVM） |
| 启动到 ready 时间 | N/A | <5s | <5s | 30-60s | ~10s | ~10s | 20-40s |

> ⚠ "单实例并发 git ops/sec" 是 git push/clone/fetch 的近似处理能力。catalog 查询、webhook 投递走 HTTP API 上限通常更高。

#### D. 可扩展能力（水平 / HA）

| 维度 | GitHub | Forgejo | Gitea | GitLab CE | Gitness | Pagure | OneDev |
|---|---|---|---|---|---|---|---|
| 内置 HA 方案 | ✅ 全自动 | ⚠ 1.20+ 支持「共享存储 + 多 frontend + Redis cache」 | ✅ 同 Forgejo（1.20+） | ✅ 官方 reference architecture，支持 Geo replication | ⚠ HA 文档不足 | ⚠ 文档不足，需自行实践 | ❌ 主要 vertical |
| 共享存储依赖 | N/A | NFS/CIFS/S3-FUSE/GCS-FUSE | 同 | NFS + 多组件 | 同 Gitea | 同 | N/A |
| 读写分离 | ✅ 自动 | ⚠ Postgres replica + Redis cache 半实现 | ⚠ 同 | ✅ Geo + read replicas | ❌ | ❌ | ❌ |
| Sharding | ✅ 透明 | ❌ 无原生 | ❌ 同 | ⚠ Geo 部分支持 | ❌ | ❌ | ❌ |
| 已知最大公开部署 | github.com 本身 | Codeberg.org（~10w 用户） | Multiple 大型企业（未公开数据） | gitlab.com（数百万用户） | 无公开大型 | pagure.io（Fedora） | 无 |

#### E. 外部属性（治理 / License / 生态）

| 维度 | GitHub | Forgejo | Gitea | GitLab CE | Gitness | Pagure | OneDev |
|---|---|---|---|---|---|---|---|
| License | proprietary（SaaS） | AGPL-3 | MIT | MIT (CE) | Apache-2 | GPL-2 | MIT |
| 治理结构 | GitHub Inc.（私有） | **Codeberg e.V.**（非营利、欧盟） | Gitea Ltd.（商业，2022 公司化） | GitLab Inc.（上市） | Harness（商业） | Fedora 社区（Red Hat） | 个人维护 |
| 安全增值能力 | ✅ Audit Log + Secret Scanning + Dependabot | ❌ 需自建 | ❌ 同 | ⚠ EE 部分包含（CE 无） | ❌ | ⚠ 集成 Fedora 安全工具 | ❌ |
| 集成生态（Ansible/Helm/Terraform） | N/A | ✅ 完备 | ✅ 完备 | ✅ 巨大 | ⚠ 早期 | ⚠ 较少 | ⚠ 较少 |
| 社区活跃度（GitHub stars 数量级） | N/A | 5k+（增长中） | 45k+ | 24k+ | 32k+（话题热度高） | 0.7k | 11k+ |
| 文档完备度 | ✅ 极完备 | ✅ 完备 | ✅ 完备 | ✅ 极完备 | ⚠ 演进中 | ⚠ 中等 | ⚠ 中等 |

### 2.3 速读结论

**v1 的现实候选只有两个**：GitHub 跟 Forgejo/Gitea。其他 4 家（GitLab CE、Gitness、Pagure、OneDev）都有显著短板：

- **GitLab CE**：R13/R14 重资产（4GB+ RAM、需要 Postgres+Redis+Sidekiq+nginx）——为存 markdown 上 GitLab 是杀鸡用牛刀
- **Gitness**：代码成熟度低（~2 年），API 仍在演进，生产部署量级不足以让我们放心 bet v1
- **Pagure**：成熟度 OK，但社区动能弱、Ansible/Helm 生态差、运维资料少
- **OneDev**：JVM 运维负担 + 单维护者 + 缺乏 HA 方案

**GitHub vs Forgejo/Gitea 的核心 trade-off**：
| 维度 | GitHub | Forgejo/Gitea |
|---|---|---|
| 强项 | R10/R13/R14/R15（可用性 + 零运维 + 零成本 + 无限扩展）+ 安全工具链 | R4/R12（自定义 TTL + 数据自主） |
| 弱项 | R4/R12（1h 固定 TTL + US 主权） | R10/R13/R14（自维可用性 + 中等运维 + ~$30/mo） |

v1 选 GitHub 13/15 项同等或更优；自托管 Forgejo/Gitea 在「数据归属 + outage 自主可控 + token TTL 自由度」上占优——这三点都不是 v1 阻塞因素。

## 3. 维度深入

> §3.1-§3.10 主要在 v1 finalist（GitHub）和 v2 finalist（Forgejo/Gitea）之间深入对比。§3.11-§3.13 跨全部 7 个候选展开稳定性/负载/扩展性的具体数据。

### 3.1 凭证获取链路

#### GitHub 方案

```
Plugin/CLI ──POST /api/mb-sync/credentials──▶ Jolli backend
                                                 │
                                                 │ ① 校验 device-scoped Jolli API key
                                                 │ ② 查 user.githubRepoSlug，缺则创建
                                                 │ ③ App JWT 签名 →
                                                 │    POST /app/installations/<id>/access_tokens
                                                 │    body: {
                                                 │      repositories: ["<repo-slug>"],
                                                 │      permissions: { contents: "write" }
                                                 │    }
                                                 ▼
              ◀── { gitUrl, token (ghs_xxx), expiresAt (now+1h) }
```

- **Backend 持有的秘密**：单一 App private key + installation_id
- **Token 形式**：`ghs_xxx`（GitHub-prefixed scoped token）
- **认证方式**：HTTPS basic auth，`x-access-token` 当 username，token 当 password
- **TTL**：固定 1 小时，**GitHub 不允许更短**

#### Forgejo / Gitea 方案

```
Plugin/CLI ──POST /api/mb-sync/credentials──▶ Jolli backend
                                                 │
                                                 │ ① 校验 device-scoped Jolli API key
                                                 │ ② 查 user.gitRepoSlug，缺则创建
                                                 │ ③ Admin API →
                                                 │    POST /admin/users/<user>/tokens
                                                 │    body: {
                                                 │      name: "device:<label>:<ts>",
                                                 │      scopes: ["write:repository"],
                                                 │      restricted_to: ["<owner>/<repo>"]
                                                 │    }
                                                 ▼
              ◀── { gitUrl, token, expiresAt (自定义 TTL) }
```

- **Backend 持有的秘密**：Admin API key
- **Token 形式**：不透明字符串
- **认证方式**：同上 HTTPS basic auth
- **TTL**：**任意可选**——可以 10 min token，泄漏窗口更短

**差异点**：GitHub TTL 锁定 1h 是其唯一明显劣势。Mitigation：token 不存盘、不出进程内存、日志 redact 后，1h TTL 在实际威胁模型下已足够。

### 3.2 权限隔离与爆炸半径

| 维度 | GitHub | Forgejo / Gitea |
|---|---|---|
| Token 可访问范围 | App mint 时声明 `repositories` 数组 → token 只能动这些 repo | Token `restricted_to` 限定 repo 列表 |
| Token 可执行操作 | App permission 在 mint 时声明 | Token scope 选择 |
| 私钥泄漏后果 | **整个 App 失守 → 所有 user repo 可读写** | Admin key 失守 → 同样所有 user 可访问 |
| 私钥保护手段 | KMS-managed signing / Secrets Manager / Workload Identity | 同上 |
| 单设备撤销 | 删除 Jolli device API key → 已签出的 1h token 自然过期 | 同上；可主动 `DELETE` 立即吊销 |
| 批量审计 | GitHub Audit Log API + Secret Scanning | 需单独配置 audit 模块 |

**关键观察**：两套都有同等的「私钥 = 全局爆炸半径」风险，差别在 mitigation 工具链——GitHub 可以蹭其 Audit Log 跟 Secret Scanner（`ghs_` 前缀让 GitHub 自动扫泄漏代码），自托管要自建。**GitHub 在 audit/scanning 上占优**。

### 3.3 配额与限流

#### GitHub 限流

| 限制 | 数值 | 影响 |
|---|---|---|
| Installation token mint | 5000 req/h per installation | Token 缓存到 expiry-5min；可支撑 ~5000 用户/h 峰值 |
| Git operation（push/clone） | App-auth 走专用通道，限制较宽 | 实际很少触及 |
| Repo creation | secondary rate limit（未文档化，实测 ~80/h） | 新用户涌入需要限速 |
| Per-repo size | 软 1GB / 硬 5GB | personal KB 永远不会到 |
| Per-org repo 数量 | 无硬限 | 我们 10w 用户 = 10w repo 中等规模 |
| Webhook delivery | at-least-once，失败重试 ~24h | 必须 idempotent handler |

#### Forgejo / Gitea 限流

完全自己设。但要注意：
- 单实例 SQLite 在 ~1w 用户/10w repo 量级开始 IO 瓶颈，**需要切 Postgres**
- 创建 repo 没有速率上限，但磁盘 IO 是物理瓶颈

**结论**：v1 量级（< 1w 用户）两边都不是问题。GitHub 在「不需要自己想 scaling」上明显省心。

### 3.4 可用性与故障应对

#### GitHub

- **历史 SLA**：约 99.95%（GitHub Status 公开数据）
- **典型 outage**：每年 4-8 次显著事件，每次 30 分钟到几小时
- **我们能做的**：什么都做不了——只能等修复
- **用户表现**：sync 失败 → plugin 进入 offline queue → 恢复后自动重试
- **关键 mitigation**：UI 不能写 "GitHub is down"，应写 "Sync paused — will retry"

#### 自托管 Forgejo / Gitea

- **目标 SLA**：99.9%（行业标准单实例可达）
- **典型 outage**：取决于我们的运维水平
- **我们能做的**：multi-region active-passive、自动 failover、scheduled maintenance
- **风险**：v1 团队人力可能扛不住「半夜挂了」的 on-call

**结论**：GitHub 的可用性"现成且较高"，自托管"理论上可控但实际要投入"。v1 选 GitHub 是 strictly safer。

### 3.5 数据归属与隐私合规

这是 GitHub 唯一明显劣势：

| 维度 | GitHub | Forgejo / Gitea |
|---|---|---|
| 数据物理位置 | GitHub US 数据中心 | 我们选 |
| 谁有理论访问 | GitHub 员工（受其内控限制）+ 我们 | 仅我们 |
| GDPR delete | 删除 repo 即可，但 GitHub 备份保留期未公开 | 我们自己决定 |
| 国家级监管请求 | 受 US 司法管辖 | 受我们 hosting 所在地管辖 |
| 用户披露 | **必须**在 privacy policy 写明「数据存 GitHub」 | 可说「数据存 Jolli」 |

**风险评估**：
- 大多数用户对此不敏感（已在 GitHub 存代码）
- 高敏感用户（律所、医疗、政府承包）会拒绝——v1 不在目标群体
- 中国大陆用户可能因 GitHub 偶发不可达而体验差——v1 也不主推

**结论**：v1 用 GitHub 在隐私合规上**够用但不优秀**。建议 Privacy policy 显式披露；不主动追求 SOC2/HIPAA 认证；v2 中加自托管作为高级用户付费选项。

### 3.6 运维负担拆解

| 工作项 | GitHub | Forgejo / Gitea | GitLab CE |
|---|---|---|---|
| 初始部署 | 注册 App + 创建 org（半天） | VM + 反代 + 监控（3-5 天） | 多组件部署 + tuning（1-2 周） |
| Secrets 管理 | App private key 入 secrets manager（1 天） | 同 + admin key | 同 + Postgres + Redis 凭证 |
| 监控 + 告警 | GitHub Status + 自己监 mint endpoint（1 天） | 监 Gitea + 主机 + DB（2-3 天） | 监多个 component（1 周） |
| 备份 | Cron `git clone --mirror` → S3（1 天） | DB dump + repo rsync → S3（1-2 天） | 内置 backup 但需调优（3 天） |
| 升级 | GitHub 自己升级 | 季度跟 release（半天/次） | 月度跟 release（1-2 天/次） |
| On-call | GitHub Status 自己显示 | 我们 on-call rotation | 同 + 高复杂度 troubleshoot |
| 灾备演练 | 演练「从 S3 mirror 重建到另一 provider」（1 天） | 同 | 同 + 复杂多组件协调 |
| 故障响应 | 等 GitHub 修复（不可控） | 自己处理 | 自己处理 |

**总计**：
- GitHub ~5 工作日
- Forgejo/Gitea ~10-15 工作日 + 持续 on-call
- GitLab CE ~25-40 工作日 + 较高 on-call

**结论**：GitHub 在 v1 工程经济性上压倒性占优。GitLab CE 仅当我们要把 CI/issue/wiki 一并整合时才值得这个 cost。

### 3.7 成本估算

| 后端 | v1 基础设施 ($/mo) | 工程师时间（hr/mo） | 备注 |
|---|---|---|---|
| GitHub Free org | $0 | < 2 hr | 几乎零成本 |
| Forgejo/Gitea | $30-50（VM + managed Postgres + S3） | 4-8 hr | 单维护者可负担 |
| GitLab CE | $100-200（4GB VM + Postgres + Redis + backup） | 16-32 hr | 需专人 |
| Gitness | $30-50 | 8-16 hr（早期 adoption + 演进中 API） | 风险较高 |
| Pagure / OneDev | $50-80 | 8-16 hr | 文档/工具链不如 Gitea |

### 3.8 长期演进路径

#### GitHub → 自托管 迁移成本

整个迁移设计上预留接口：

```typescript
// backend schema
User {
  gitBackend: "github" | "forgejo" | "gitea" | "gitlab" | "byo"
  gitRepoUrl: string                  // 完整 URL
  gitRepoIdentifier: string           // backend-specific
}
```

迁移 job（per-user atomic）：
1. 锁定 `user.sync_lock = "migrating"`
2. `git clone --mirror github.com/jolli-vaults/<old-slug>` 到 backend 本地
3. 目标 backend Admin API 创建 `<gitea>/<user>/personal-space`
4. `git push --mirror` 到新 repo
5. 更新 `user.gitBackend` + `user.gitRepoUrl`
6. 解锁
7. Plugin 下次 mint 拿新 URL，用户完全透明

**适配层成本**：
- Forgejo/Gitea 之间互转：~0（API 完全兼容）
- GitHub ↔ Forgejo/Gitea：mint 适配代码改写
- 切到 GitLab：API 不同，需单独实现
- 切到其他：同样单独实现

**结论**：选 GitHub 不锁死任何选项；Forgejo 跟 Gitea 之间也不需要 v1 阶段最终选择。

### 3.9 用户数据 portability

v1 必须能让用户"取走自己的数据"——隐私 policy 的常规要求。

#### 所有候选都满足

- 用户在 settings 里点 "Export my memory bank"
- Backend 签一个**短期 read-only**的 token
- 提供下载链接：`git clone https://x-access-token:<readonly-token>@<host>/<repo>.git ./jolli-memory`
- 用户拿到完整 git repo，可推到自己账户、自托管、或别的工具继续用

**附加价值**：git-as-backend 这个选择已天然解决了 portability，跟具体哪家 git server 无关。

### 3.10 GitHub 独占优势：Audit + Secret Scanning

GitHub 提供了几个**所有自托管短期内做不到**的工具：

1. **Secret Scanning**：device API key / GitHub token 不小心 commit 进 public repo，GitHub 自动通知我们立即吊销
2. **Dependabot / Security Advisories**：backend 依赖出现 CVE，自动 PR 升级
3. **Audit Log API**：所有 App 操作可查、可导出、可触发自动响应
4. **Compliance certifications**：GitHub Enterprise Cloud 自带 SOC2 Type II（即使我们用 Free，基础设施认证已在）

这些是 GitHub "免费" cover 的安全基线，自托管追上需单独投入。

### 3.11 稳定性深入

#### 代码成熟度与生产验证

**GitHub** 不用多说——支撑全球开源生态 15+ 年，每秒处理数千 git 操作的 mature platform。

**Forgejo / Gitea**：
- Gitea 自 2016 年从 Gogs 分叉，7+ 年活跃开发；数千公司部署
- Forgejo 自 2022 年 11 月从 Gitea 硬分叉，由 Codeberg e.V. 维护
- 两者 codebase 99%+ 共享，bug 修复双向 cherry-pick
- 已知最大公开部署：Codeberg.org（约 10w 用户），运行稳定多年
- 风险点：Forgejo 作为 fork **还没经历过 5+ 年的独立演进**，长期分歧累积如何不明

**GitLab CE**：13+ 年，gitlab.com 自身就是其压力测试场（数百万用户、数千万 repo）。Enterprise 客户众多。代码 base 较 heavy 但极其稳定。

**Gitness**：2023 年发布，~2 年。Harness（商业公司）背景，但作为 git server 的独立生产验证不足。**v1 阶段不建议押注**。

**Pagure**：2014 年起，主要由 Red Hat 维护，承载 Fedora 项目整个 dist-git 基础设施。稳定性可信，但开发节奏慢（季度 release），feature 演进迟缓。

**OneDev**：2019 年起，单维护者驱动，社区较小。

#### Bug-fix cadence 实测

| 后端 | 平均 critical bug TTR | release 频率 |
|---|---|---|
| GitHub | 小时-天级别（不公开） | 持续滚动 |
| Forgejo | 1-3 天（社区报） | 月度 |
| Gitea | 1-3 天 | 月度 |
| GitLab CE | 1-7 天 | 月度 + emergency patch |
| Gitness | 数天到周（开发节奏快但优先 feature） | 高速演进 |
| Pagure | 周-月（开发节奏慢） | 季度 |
| OneDev | 周-月 | 季度 |

#### API 稳定性

- **GitHub**：versioned（`X-GitHub-Api-Version` header），向后兼容承诺多年
- **Forgejo / Gitea**：稳定 v1，跨 minor 版本几乎从不破坏
- **GitLab**：versioned REST + GraphQL，破坏性变更通过 deprecation 流程预告
- **Gitness**：API 仍在演进，**v1 阶段不建议押注**
- **Pagure / OneDev**：稳定但 schema 演进慢

**结论**：稳定性维度 GitHub > Forgejo/Gitea ≈ GitLab CE > Pagure ≈ OneDev > Gitness。这跟代码成熟度排序一致。

### 3.12 单实例负载能力深入

#### 影响 sync 性能的瓶颈

我们的负载特征：
- 单个 sync round 平均 1-3 个 git ops（fetch + maybe push）
- 用户数 N 时，峰值 sync 频率 ~N × 10 / hour（每用户每小时最多 10 round）
- KB 体量小（O(MB)/user），git pack 高效

按此估算各候选的 break-even 用户数：

| 后端 | 单实例承载（推荐） | break-even（开始 HA） | 主要瓶颈 |
|---|---|---|---|
| GitHub | N/A | N/A | 无 |
| Forgejo | ~5w 用户 | ~5w | Postgres write IO + git 仓库目录的 inode 数 |
| Gitea | ~5w 用户 | ~5w | 同 |
| GitLab CE | ~1w 用户 | ~1w | Rails + Sidekiq 调度，重 |
| Gitness | 待 stress test | 不明 | 不明（API 不稳） |
| Pagure | ~3w 用户（Fedora 数据） | ~3w | Python 单线程 worker |
| OneDev | < 5k 用户 | 5k | JVM heap + vertical only |

> 这些数字是估算 + 公开数据，实际需要我们的真实 benchmark 验证。**真要 bet 自托管 v2，应当先做一轮 1w/5w/10w 用户模拟**。

#### 负载敏感的具体操作

| 操作 | 频率 | 瓶颈 | Mitigation |
|---|---|---|---|
| Token mint | 每 sync round 1 次 | DB write + crypto sign | 缓存 token 到 expiry-5min |
| `git fetch` | 每 sync round 1 次 | git pack-objects | 多数情况 fetch 是空，便宜 |
| `git push` | 每 sync round 0-1 次 | git receive-pack + hooks | webhook handler 异步化 |
| Repo provisioning | 每新用户 1 次 | mkdir + git init + DB insert | 慢 path，async/可排队 |
| Webhook fanout | 每 push 1 次 | HTTP call to our backend | retry queue（webhook receiver 故障容忍） |

### 3.13 横向扩展能力深入

#### HA / 多节点支持

**GitHub** 是 SaaS，扩展对我们透明。

**Forgejo / Gitea**（1.20+ 支持 HA）：
- 部署模式：N 个 frontend node + 共享 git 仓库存储（NFS/CIFS/S3-FUSE）+ 共享 Postgres + 共享 Redis（cache + queue）
- Frontend 无状态，可横向扩展
- **瓶颈**：共享存储的 IOPS；Postgres write 性能
- **真实极限**：Codeberg.org 跑 4 个 frontend + 共享存储扛 10w 用户
- **痛点**：1.20 引入的 HA 还不算 turnkey，需要自己摸 NFS 配置、Redis cluster、负载均衡

**Gitea**：跟 Forgejo 完全一样。

**GitLab CE**（HA 最成熟）：
- 官方 reference architecture，分 1k/2k/3k/5k/10k/25k/50k 用户档
- Geo replication（CE 部分支持，EE 完整）
- Reference 部署文档详尽
- **痛点**：reference architecture 5k 档要 ~20+ 节点，运维 burden 极高

**Gitness**：HA 故事仍在写，**目前不推荐生产 HA 部署**。

**Pagure**：理论上 multi-node 可行（Fedora 实际跑 multi-frontend），但官方文档薄。

**OneDev**：**主要单节点**，HA 未官方支持。

#### Sharding（按用户分片到不同 cluster）

所有自托管候选**都不原生支持 sharding**。要做也是在 Jolli backend 这层做：
- User → assigned shard ID（hash mod N）
- 不同 shard 部署独立的 Forgejo/Gitea instance
- Mint endpoint 按 user 路由到对应 shard

这条路 Forgejo/Gitea 实现起来最简单（每个 shard 是独立的轻量实例）。GitLab CE 几乎不可能这样玩（每个 shard 都太重）。

#### 横向扩展 vs 我们 v1/v2 量级

| 阶段 | 用户量级 | 推荐部署 |
|---|---|---|
| v1（GitHub） | < 1w | 全托管 GitHub |
| v2 早期（自托管） | < 5w | 单 Forgejo 实例 + managed Postgres + S3 backup |
| v2 中期 | 5w-50w | Forgejo HA（4-8 frontend + 共享存储），或开始 sharding |
| v2 后期 | 50w+ | Sharding by user; 每 shard 是独立 Forgejo 实例 |

**结论**：Forgejo/Gitea 的"vertical first, horizontal possible"模式实际上足够支撑 50w 用户。50w+ 才需要 sharding，但那时业务规模也足够大可以投入工程资源。

## 4. 推荐

**v1 用 GitHub Private Repo + GitHub App，理由：**

1. **R1-R8 都满足**，无明显短板
2. **R13/R14 GitHub 大幅胜出**，让 v1 工程团队聚焦在 AI merge + plugin UX 这些真正独特的事情上
3. **R10/R15 GitHub 兜底**，团队规模到位前不必为基础设施操心
4. **R12 数据归属是已知劣势**，但通过 privacy policy 披露 + 限制目标用户群可接受
5. **R11 不锁死**，未来切换路径已设计好
6. 稳定性维度（§3.11）GitHub 最高；其他自托管候选都需要团队投入 benchmark 工作

**v2 启动条件**（任意一条触发即评估切换自托管）：
- 用户量 > 5w，GitHub Free org 出现配额压力
- 大型客户要求数据自托管
- GitHub 持续性不稳定影响产品口碑
- 法务确认需 SOC2 / HIPAA / GDPR Article 28 强合规
- 产品演进出现 GitHub 不支持的能力需求

**v2 候选短名单**（按优先级）：

1. **首选 Forgejo**：API 跟 Gitea 兼容（迁移最便宜）、治理结构对企业更友好（Codeberg 基金会）、license 风险低（AGPL-3）
2. **备选 Gitea**：如果 Forgejo 在我们决策时社区动能减弱、Gitea 商业化未影响 OSS 版本
3. **特殊场景 GitLab CE**：仅当产品演进决定把 CI/issue/wiki 也整合到 Jolli 平台
4. **不考虑**：
   - Gitness（成熟度不足）
   - Pagure（社区动能弱、运维生态差）
   - OneDev（HA 不支持、单维护者风险）

**v1 阶段不需要在 Forgejo 和 Gitea 之间最终选择**：两者 API 兼容，backend 适配代码可复用。

## 5. 决策点 / 待 align

下面这些是把方案推进到立项前**必须确认**的事项：

| # | 决策点 | 建议默认 | 谁来定 |
|---|--------|----------|--------|
| D1 | GitHub org 用现有的还是新建 | **新建** `jolli-vaults`，跟产品代码隔离 | Tech Lead |
| D2 | App private key 存哪 | AWS Secrets Manager + Workload Identity | Security |
| D3 | Repo 命名 schema | `v-<uuid4>`（不暴露 PII） | Tech Lead |
| D4 | Backup 频率 | 每日全量 mirror 到 S3 | Ops |
| D5 | Privacy policy 改稿 | 显式提到"managed GitHub organization" | Legal |
| D6 | Token TTL 内部 cache 策略 | mint 后缓存到 `expiresAt - 5min` | Tech Lead |
| D7 | 首次 provisioning 失败重试 policy | 指数退避，最多 5 次 | Tech Lead |
| D8 | User-facing 文案 review 流程 | PR checklist 加一行"无 git/repo/branch/commit/token 词汇" | Tech Lead |
| D9 | 量化的迁移演练计划 | v1 上线 30 天内做一次"假装 GitHub 不可用，从 S3 mirror 切到 Forgejo"的 dry run | Ops |

## 6. 风险与 mitigation 矩阵

| 风险 | 概率 | 影响 | Mitigation |
|---|---|---|---|
| GitHub App private key 泄漏 | 低 | **极高**（全用户数据失守） | KMS-managed signing，私钥不出 KMS；监控异常 mint 频率 |
| GitHub Free org TOS 变动 | 低-中 | 中（要付费或迁移） | 关注 GitHub policy；备好 Forgejo 迁移 runbook |
| GitHub 长期 outage（>4h） | 低 | 中（sync 停） | offline queue + 用户 UI 文案；事后自动重试 |
| Mint endpoint 被滥用 | 中 | 中（rate limit 触发） | 按 device key 限流；exponential backoff |
| 用户 commit binary / 大文件 | 中 | 低（repo 膨胀） | sync 客户端 enforce allow-list（.md / .json） |
| GitHub 误判 abuse 封号 | 低 | 高（org 被锁） | 跟 GitHub 提前沟通用法；保持冷备 |
| 用户发现 repo URL 并尝试访问 | 低 | 低（private 仍 403） | repo 命名 opaque UUID；不在任何 client 端展示 URL |
| Webhook 投递失败 | 中 | 低（catalog 短暂落后） | webhook handler idempotent；定期 reconciler 兜底 |
| v2 时 Forgejo 跟 Gitea 出现严重分歧 | 中 | 中 | v1 阶段不锁定二选一，迁移代码两边都跑测试 |

## 7. 接下来的小工作

如果方向确认（v1 用 GitHub），建议先把这两件事跑掉再正式立项：

1. **端到端 dry run（0.5 天）**
   - 手动注册一个 GitHub App + org
   - 写 ~50 行 backend code 跑通 mint flow
   - 在本地 plugin 项目里用 `isomorphic-git` 跑 clone/commit/push
   - 验证：(a) GitHub HTTPS + isomorphic-git 兼容性；(b) installation token 边界确实只能动指定 repo；(c) 1h TTL 在长 sync round 里的 refresh 策略

2. **API 契约草稿（0.5 天）**
   - `POST /api/mb-sync/credentials` 的 request/response/错误码
   - `POST /v1/webhooks/github` 的 payload 校验
   - Plugin 端 isomorphic-git wrapper 的接口 shape

跑完这两步如果没意外，可以进入正式 spec + 任务拆分。

## 附录 A：术语

- **Installation Token**: GitHub App 安装在某 org/account 上后，App 可用自己的私钥签 JWT 换出来的短期 token。token 的权限是 App declared permissions ∩ installation 授予的子集 ∩ mint 时指定的 `repositories` / `permissions`
- **JWT (for GitHub App)**: 用 App 私钥签的 10-分钟 token，仅用来调 `/app/...` 系列 endpoint，**不能**用来调 git
- **isomorphic-git**: 纯 JS 实现的 git client，不依赖系统 `git` CLI，可在 plugin 进程内 in-memory 跑
- **Device-scoped API key**: JOLLI-1519 引入的概念——同一用户的每台设备拿独立 API key，可单独吊销
- **Catalog**: backend DB 里保留的元信息表（Doc/MemoryBankMeta），git 接管 body 后 catalog 只存 `latestCommitSha + 索引字段`
- **HA (High Availability)**: 多节点部署 + 共享存储 + 健康检查 + 自动 failover，目标 99.9%+ uptime

## 附录 B：参考链接

- [GitHub Apps documentation](https://docs.github.com/en/apps)
- [Installation access tokens](https://docs.github.com/en/rest/apps/apps#create-an-installation-access-token-for-an-app)
- [Forgejo](https://forgejo.org/) — Gitea 硬分叉，Codeberg e.V. 维护
- [Gitea](https://docs.gitea.io/) — 含 HA 部署指南
- [GitLab CE Reference Architectures](https://docs.gitlab.com/ee/administration/reference_architectures/)
- [Gitness](https://gitness.com/)
- [Pagure](https://pagure.io/pagure)
- [OneDev](https://onedev.io/)
- [isomorphic-git](https://isomorphic-git.org/)
- 主方案：[`vscode-plugin-transient-shamir.md`](vscode-plugin-transient-shamir.md)
- 父任务：[JOLLI-1519 — VSCode plugin device-scoped API keys](https://linear.app/jolli/issue/JOLLI-1519)

## 附录 C：被排除的候选

下面三家在初步评估就被排除，未进入主对比表：

### Gogs

- **类型**：Go 单二进制 git server
- **历史**：Gitea/Forgejo 的前身（2014 年起）
- **排除原因**：
  - 主维护者负担过重，开发节奏大幅放缓
  - 社区动能基本转移到 Gitea/Forgejo
  - Token / scope 控制比 Gitea 弱
- **何时重新评估**：基本不会——选 Gogs 不如选 Forgejo

### Soft Serve

- **类型**：Charm 开发的 Go 实现，SSH-first git server
- **特色**：TUI（你 SSH 进去能看到漂亮的 terminal UI），简洁
- **排除原因**：
  - 设计目标是「小团队、SSH-key 认证」，跟我们「backend mint short-lived token」模型相反
  - HTTP REST API 较弱
  - 多租户模型不成熟
- **何时重新评估**：基本不会——使用场景不匹配

### gitolite + bare git

- **类型**：Perl 写的 access control layer + 原生 git over SSH
- **特色**：最小依赖，配置文件即权限
- **排除原因**：
  - **无 HTTP admin API**——不能编程式 provision repo
  - **无 token 概念**——SSH key 是唯一认证方式
  - 多租户要自己造 gitolite-admin 流程，复杂
- **何时重新评估**：基本不会——根本不在同一个抽象层级