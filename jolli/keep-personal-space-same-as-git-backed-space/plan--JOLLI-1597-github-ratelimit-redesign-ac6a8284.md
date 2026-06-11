---
type: plan
slug: JOLLI-1597-github-ratelimit-redesign-ac6a8284
---

# GitHub 限速子系统重构方案 (JOLLI-1597)

## 0. 参考的成熟实现（每个决策都对标业界做法）

| 来源 | 借鉴点 |
|:--|:--|
| **Octokit `@octokit/plugin-throttling`**（GitHub 官方推荐） | 主限速/二级限速分开回调；写请求最小间隔；按 installation 分桶 |
| **Bottleneck**（Octokit throttling 底层，Node 集群限速事实标准） | `reservoir`=配额镜像、`maxConcurrent`=并发、`minTime`=请求间隔、`priority`=优先级、Redis+Lua 集群后端 |
| **GCRA**（`throttled`、`go-redis/redis_rate`） | 单值滑动窗口，原子且无固定窗口的 2× 边界突发 |
| **GitHub REST best-practices 文档** | 写请求间隔≥1s、勿并发写、先看 `retry-after` 再看 `x-ratelimit-reset`、**条件请求(ETag) 的 304 不计配额** |
| **Circuit breaker**（resilience4j / opossum） | 反复被限速的 installation 开断路器，停止打 GitHub |

**主线判断**：GitHub 已在每个响应头里免费给出主配额真相（`remaining`/`reset`）和二级限制的 `retry-after`。当前实现把这些都丢了，用本地小时固定窗口去近似——这正是 Bottleneck `reservoir` 早就解决的问题。**重构主线 = 以服务端响应头为真相源，本地只做预防性平滑 + 防踩踏。**

---

## 1. 目标 / 非目标

**目标**：① 主配额用响应头精确镜像，淘汰本地小时窗口近似；② 识别全部限速信号（429 / 403+`remaining:0` / 二级 / `retry-after`）；③ 滑动令牌桶取代固定窗口，消除边界突发；④ 限速器返回结构化「决策」，wait/fail-fast 调度上提为唯一一份循环；⑤ 交互流量优先于后台任务；⑥ 读路径引 ETag，304 不计配额；⑦ 消除两个限速器文件的重复逻辑。

**非目标**：不改 A/B/C 分类、不改 ZSET 租约核心思路、不改 token provider、不引第三方限速库（复用现有 Redis+Lua，避免增加体积/运维面）。

---

## 2. 架构总览

```
 run(cmd) → GitHubGateway
              classify A/B/C → 组装 Gate pipeline
              Scheduler(mode: wait | fail-fast):
                loop: d = pipeline.checkAll(ctx)
                      allow → exec → pipeline.onResponse(headers)
                      deny  → wait(d.retryAfterMs) | throw 429

 A: [LocalConc]
 B: [LocalConc, InstallLease, InstallBucket, RepoBucket, WriteSpacing, Breaker]
 C: [GlobalLease, InstallLease, QuotaMirror, EndpointPoints, WriteSpacing, Breaker]
        每个 Gate = 统一接口，单段 Lua 原子
```

> **注**：`WriteSpacing` 和 `EndpointPoints` 同时作用于 C 类——GitHub 的二级限制不仅针对 git，REST 也有「内容生成类请求 ~80/min、~500/h」「按端点的点数预算」「写请求需串行、间隔≥1s」的明确约束。因此 `isWrite`/`cost` 必须对 `ApiCall` 也按 HTTP method 推导（POST/PATCH/PUT/DELETE = 写、cost 更高），不能像现在只对 B 类 git 计算、C 类硬编码 `false`（见 `GitHubGateway.ts:194`、`GitHubGatewayClassifier.isWriteCall`）。

---

## 3. 核心抽象

**决策接口**（取代「抛异常 / 返回 null + Gate 内部 sleep」）。**每个会消耗资源的 Gate 必须返回可逆的预留句柄**——并发门、令牌桶、配额镜像统统如此，否则就会重演当前「B 类 install 桶已扣、repo 桶失败却不回滚」的泄漏（`GitHubGitRateLimiter.ts:162`）。采用显式两阶段：`check` 做**试预留**并返回带 `rollback()`/`release()` 的句柄，`checkAll` 任一门 deny 即对已得句柄逐个 `rollback()`。

```ts
export type GateDecision =
  | { allow: true; handle: GateHandle }                      // 每个消耗型 Gate 都返回
  | { allow: false; retryAfterMs: number; reason: GateReason };

export interface GateHandle {
  /** 整体准入失败时撤销本门的预留（桶补回 token、配额 INCR 回、租约 ZREM）。 */
  rollback(): Promise<void>;
  /** op 结束后调用：并发门释放槽位；速率/配额门为 no-op（消耗本就该保留）。 */
  release(): Promise<void>;
}

export interface Gate {
  readonly name: string;
  check(ctx: AcquireInput): Promise<GateDecision>;          // 不阻塞/不抛/不 sleep；试预留
  onResponse?(ctx: AcquireInput, outcome: ResponseOutcome): Promise<void>;
}

export interface ResponseOutcome {
  status: number; rateLimited: boolean; retryAfterMs?: number;
  limit?: number; used?: number; remaining?: number;         // x-ratelimit-*
  resetAtMs?: number; resource?: string; secondary?: boolean;
  fromCache?: boolean;                                       // 304 命中：配额门据此退还预扣
}
export interface Clock { nowMs(): number; }                   // 注入，测试可控
```

两条退还路径分清楚：① **rollback**——准入阶段下游门拒绝，撤销本次试预留；② **onResponse + `fromCache`/304**——op 真的跑了但 GitHub 没扣配额（条件请求 304），配额门据此 `INCR remaining` 退回乐观预扣。`Clock` 注入解决项目中 `Date.now()/Math.random()` 在脚本/测试环境受限的问题。

---

## 4. 各 Gate 设计

**4.1 `ServerQuotaMirror`（REST 主配额镜像，借鉴 Bottleneck reservoir）★最核心**

存的不止 `{remaining, reset}`——`reserveFloor=10%` 需要 `x-ratelimit-limit`，且 GitHub 把配额拆成多个 **resource**（core / search / graphql / integration_manifest…），用 `x-ratelimit-resource` 标识。因此：

- **Redis 状态**：`{limit, remaining, used, resetAtMs, resource}`，**键 = `(appId, installationId, resource)`**，不能只按 installation，否则 core 与 search 桶互相污染。
- `check`：`now≥resetAtMs` → 视为新窗口、配额=limit → allow；`remaining > floor` → 乐观 `DECR` 并返回可 `rollback` 的句柄 → allow；否则 deny、`retryAfterMs = resetAtMs - now`。`floor = priority==="interactive" ? 0 : ceil(limit * reserveFloorRatio)`。
- **冷启动**（尚无快照，常见于进程刚起/key 过期）：放行**首个**探测请求（allow，limit 取配置兜底值），由它的 `onResponse` 落地真实头；其余并发请求短暂走兜底窗口，避免「无快照=无限放行」。
- **窗口时序**：`onResponse` 对账——若 `header.resetAtMs > 本地 resetAtMs` 视为进入新窗口、整体采纳头值；同窗口内 `remaining = min(local, header.remaining)`（防多节点乱序高估）。
- **取代 `GH_API_RATE_PER_HOUR` 前先并行观测**（见阶段 3），确认镜像与真实头吻合再切决策。

**一举解决上轮 #1（403 漏检，判据是 remaining，与 status 是 403/429 无关）和 #3（响应头不用）。**

**4.2 `SlidingTokenBucket`（GCRA，修边界突发）**
用于 B 类 install req/min、repo read/s、push/min。单段 Lua，`redis.call('TIME')` 统一时钟（**修跨节点时钟偏移**）。带 `cost` 参数支持点数制——写操作 cost 更高，比二元 `isWrite` 更贴近 GitHub 二级限制计费。

```lua
-- KEYS[1]=bucket; ARGV: ratePerSec, burst, cost
local t=redis.call('TIME'); local now=t[1]+t[2]/1e6
local h=redis.call('HMGET',KEYS[1],'tk','ts')
local tk=tonumber(h[1]) or tonumber(ARGV[2]); local last=tonumber(h[2]) or now
tk=math.min(tonumber(ARGV[2]), tk+(now-last)*tonumber(ARGV[1]))
if tk<tonumber(ARGV[3]) then
  return math.ceil((tonumber(ARGV[3])-tk)/tonumber(ARGV[1])*1000)  -- >0 = deny, retryAfterMs
end
redis.call('HMSET',KEYS[1],'tk',tk-tonumber(ARGV[3]),'ts',now)
redis.call('PEXPIRE',KEYS[1],60000)
return 0  -- allow
```

**4.3 `ConcurrencyLease`（保留现有 ZSET，小改）**
clock 改 `redis.call('TIME')`；TTL 仍按 op 时长定（现有做法正确）；deny 时返回小轮询间隔（~200ms）交由上层循环，而非 Gate 内 sleep。

**4.4 `CircuitBreaker`（形式化现有 cooldown，替掉两处重复的 `waitOutCooldown`）**
三态 CLOSED→OPEN→HALF-OPEN。OPEN 的 `retryAfterMs` 用 GitHub 权威 `retry-after`，**不再被固定 30s 覆盖（修 #2）**。连续限速指数延长 OPEN（复用 `util/Retry.ts` 退避+jitter）。

**4.5 `WriteSpacing`（写请求间隔≥1s，GitHub 官方建议）—— B 类 git push + C 类 REST 写**
一个 `rate=1/s, burst=1` 的 `SlidingTokenBucket` 实例，无需新原语。C 类的「写」由 HTTP method 推导（POST/PATCH/PUT/DELETE），keyed by installation，串行化 mutation。

**4.6 `EndpointPoints`（C 类二级点数限制）**
GitHub REST 二级限制含「内容生成类 ~80/min、~500/h」与按端点的点数预算。用 `SlidingTokenBucket` 的 `cost` 参数表达：读 cost=1、写/内容生成 cost 更高，桶速率/容量按 GitHub 文档配置，keyed by installation。这是 C 类**预防**二级限制的主力（Breaker 只是撞墙后的事后退避）。

---

## 5. wait/fail-fast 统一调度（修 #5 的 120s 截断）

```ts
async function admit(pipeline, ctx, mode) {
  const deadline = clock.nowMs() + WAIT_BUDGET_MS;
  while (true) {
    const d = await checkAll(pipeline, ctx);        // 任一 deny 即对已得 handle 逐个 rollback()
    if (d.allow) return d.handle;                    // 复合句柄，op 结束统一 release()
    if (mode === "fail-fast") throw new RateLimitedError(d.reason, d.retryAfterMs);
    // 冷却长于等待预算：不空等，带上 retryAfterMs 让队列精确改期（见下）
    if (clock.nowMs() + d.retryAfterMs > deadline)
      throw new RateLimitTimeoutError(d.reason, d.retryAfterMs);
    await sleep(d.retryAfterMs, ctx.signal);         // 否则等真实 retryAfterMs，不再 min(…,120s)
  }
}
```

**措辞澄清（修 Medium 4）**：并非「无条件等到冷却结束」。预算内的冷却**完整等待**（不再像现有代码 `min(…,120s)` 截断）；**超出 `WAIT_BUDGET_MS` 的长冷却**对 worker 而言抛 `RateLimitTimeoutError`，并**把 `retryAfterMs` 一并带出**，由 `KeyedJobQueueService` 据此精确改期（取代现有固定 `GH_GATEWAY_RATE_LIMIT_RETRY_AFTER_MS`，且修复现有 `RateLimitTimeoutError` 丢失 retryAfter 的问题，见 `GitHubGateway.ts:227`）。fail-fast 把 `retryAfterMs` 透传到 HTTP 429 的 `Retry-After`。`checkAll` 顺序短路 + 失败 `rollback()`——**顺带修 #4（fail-fast 泄漏 install-rate 槽）**。

---

## 6. 优先级 / 配额分区
`AcquireInput` 加 `priority: "interactive" | "background"`。前门客户端→interactive(`reserveFloor=0`)；后台 job→background(`reserveFloor=10% limit`)。配额紧张时后台先被切断、等 reset，把最后配额留给用户操作——当前架构表达不出的新能力。

## 7. ETag 条件请求（读路径降配额）—— 边界需收紧（Medium 5）
新增 `EtagCache`（Redis）。`GitHubApiTransport` 的 GET 注入 `If-None-Match`，命中 **304 返回缓存 body**。注意四个易错点：

- **缓存键必须完备**：`appId:installationId:method:path:canonicalQuery` + 影响响应的 **媒体类型/`accept`、`x-github-api-version`、auth 身份与 scope**；并缓存响应头（含 `etag`、相关 `vary`）。键不含这些会串读不同身份/版本的内容。
- **配额退还走 onResponse**：准入仍在 transport 之前发生，304「不预扣」并非真的不扣，而是乐观预扣后由 `onResponse({fromCache:true})` 让 `ServerQuotaMirror` `INCR remaining` 退回（见 §3 两条退还路径）。
- **Octokit 304 需归一化**：Octokit 对非 2xx（含 304）抛 `RequestError`，须在 `normalizeError`/transport 里专门捕获 304 → 取缓存 body、标 `fromCache`，而非当错误。
- **仅正确授权的幂等 GET**：GitHub 只对授权正确的条件请求承诺 304 不计主配额；按 path 白名单灰度，`GH_ETAG_CACHE_ENABLED` 默认关。

对 read-heavy 路径（如构建仓库列表）收益大，但属最后阶段、可砍。

## 8. 可观测性与降级
新增 `GitHubGatewayMetrics`：每 Gate `admitted/denied/cooldown` 计数、每 installation `remaining` gauge、断路器状态（现状只有 `log.warn`）。降级：Redis 挂掉时 API 侧保留进程内兜底（本地并发+令牌桶），degrade-open 不等于无限制。

## 9. 配置项（沿用 `Config.ts` 的 configSchema/server）
新增 `GH_API_RESERVE_FLOOR_RATIO`(0.10)、`GH_ETAG_CACHE_ENABLED`(false)、`GH_WRITE_MIN_SPACING_MS`(1000)、`GH_API_POINTS_PER_MIN`(GitHub 内容生成类约 80)、`GH_API_POINTS_WRITE_COST`、`GH_BREAKER_MAX_OPEN_MS`(300000)、`GH_API_LOCAL_FALLBACK_CONCURRENCY`(10)；`GH_API_RATE_PER_HOUR` 降级为 QuotaMirror 冷启动/Redis 兜底窗口，不再是主决策。

---

## 10. 文件级清单
**新增**：`gates/Gate.ts`、`gates/ConcurrencyLeaseGate.ts`、`gates/SlidingTokenBucketGate.ts`（WriteSpacing/EndpointPoints/RepoBucket 都是它的实例）、`gates/ServerQuotaMirrorGate.ts`、`gates/CircuitBreakerGate.ts`、`GatePipeline.ts`、`EtagCache.ts`、`GitHubGatewayMetrics.ts` + 各自 `.test.ts`。
**修改**：`GitHubGateway.ts`（acquirePermit→admit、feedbackOnFailure→onResponse 广播）、`GitHubApiTransport.ts`（识别 403+remaining:0、解析 `x-ratelimit-limit/remaining/used/reset/resource`、捕获并归一化 304、Retry-After 支持 HTTP-date）、`GitHubGatewayClassifier.ts`（`isWriteCall`/`cost` 对 `ApiCall` 按 method 推导，不再只对 git）、`GitHubGatewayErrors.ts`（`RateLimitTimeoutError` 携带 `retryAfterMs`）、`GitHubGatewayTypes.ts`、`GitHubGatewayFactory.ts`（装配 pipeline）、`KeyedJobQueueService`（用带出的 `retryAfterMs` 精确改期）、`Config.ts`、`GitHubFrontDoorGateway.ts`/`GitBackingGateway.ts`（传 priority）。
**删除（确认无引用后）**：`GitHubApiRateLimiter.ts`、`GitHubGitRateLimiter.ts`、`GitHubGatewaySupport.ts` 中被取代的固定窗口函数。

---

## 11. 分阶段落地（每阶段独立可发布、可回滚）
- **阶段 0｜止血（先做，独立小 PR）**：`normalizeError` 识别 403+remaining:0；class C feedback 用 `err.retryAfterMs ?? 固定值`；修 fail-fast 槽泄漏。零架构改动，立即修 #1/#2/#4。
- **阶段 1｜引 Gate 抽象 + 调度上提**：现有两个限速器**先包装成 Gate**（行为不变）跑通回归。
- **阶段 2｜算法升级**：ZSET→ConcurrencyLeaseGate(redis TIME)、固定窗口→SlidingTokenBucketGate，删旧 support。
- **阶段 3｜配额镜像 + 优先级**：ServerQuotaMirrorGate **先并行观测**（只记录、不决策，比对镜像 vs 真实头）→ 校验吻合后再切决策、替小时窗口 + priority/reserveFloor。
- **阶段 4｜C 类二级预防 + ETag + 指标 + 本地兜底**：EndpointPoints/WriteSpacing 加入 C 类（点数先观测校准）、ETag、指标、Redis 兜底。均带灰度开关，最后上。

## 12. 测试策略
每 Gate 单测注入假 Clock + mock Redis：断言 allow/deny 边界、retryAfterMs、回滚不泄漏；GCRA 断言不超 burst；QuotaMirror 断言乱序取 min、reset 跨窗、reserveFloor 按 priority；Breaker 断言三态切换。遵守 `vite.config.ts` 覆盖率阈值，按 CLAUDE.md 只在最后 `npm run all`。

## 13. 风险与回滚
| 风险 | 缓解 |
|:--|:--|
| 配额镜像跨节点乱序高估 | onResponse 取 `min`；预扣乐观、对账权威 |
| ETag 缓存返回过期内容 | 仅幂等 GET；304 即最新；灰度开关默认关 |
| GCRA Lua 行为回归 | 阶段 2 前先用 Gate 包装旧逻辑跑通再切算法 |
| 一次性大改难 review | 严格按阶段 0→4 拆 PR，每个独立可回滚 |
| Redis 抖动 | 本地兜底并发上限，degrade-open 不等于无限制 |
| 配额镜像漏掉 resource 维度 | 键含 `x-ratelimit-resource`，core/search/graphql 分桶 |
| 冷启动无快照=无限放行 | 仅放行首个探测，其余走兜底窗口，由探测响应落地真实头 |
| EndpointPoints 点数与 GitHub 实际不符 | 阶段 4 先观测后决策；点数/写 cost 走配置，可空跑校准 |
| 句柄回滚遗漏致泄漏 | 两阶段 check→rollback/release，单测断言任意门拒绝后无残留 |

**回滚**：每阶段独立 PR + 配置开关（`*_ENABLED`），可单独关闭新 Gate 退回旧路径。

---

## 待确认取舍
1. **阶段 0 是否先单独落地**——零架构改动即修最严重的 #1/#2/#4，建议无论大重构做不做都先合。
2. **配额镜像 vs 保留小时窗口**——收益最大但改动最实，倾向激进替换还是先并行观测再切？
3. **ETag** 属锦上添花，GitHub 调用量不大可砍掉该阶段。

---

## 14. 灰度联调发现 + 可观测性/告警增量（实现后补记）

本地灰度联调（backend+worker 真连 GitHub 跑 git-backing publish）跑通后，发现两个**设计缺陷**并已修复，另按需求新增**运维告警**机制。

### 14.1 已修复的两个设计缺陷

| 缺陷 | 问题 | 修复 |
|:--|:--|:--|
| **本地并发跑满完全无声** | `GH_GIT_GLOBAL_MAX_LOCAL` / `GH_API_LOCAL_FALLBACK_CONCURRENCY` 满载时 `GitConcurrencyLimiter` 只是静默排队，无日志、无指标，运维无法把"变慢/超时"归因到这个上限 | `GitConcurrencyLimiter` 加 `stats()`（active/max/queued）；网关 `acquireLocalSlot` 在即将排队时 `recordLocalConcurrencyQueued()` + 限频 `log.warn`（默认 5s 一条）。指标加 `localConcurrencyQueued` |
| **已准入未发送的请求漏配额令牌** | admit 在外、本地槽在内：通过准入（已扣令牌/配额）的请求若卡在满载本地槽上直到 120s 超时被 abort，走的是 `release`（消耗保留）而非退还，白白漏掉从未发出的 GitHub 配额 | 网关 `run` 跟踪 `execState.executed`（在 `coreExec` 真正调 `transport.exec` 前置位）；finally 里**未执行→`rollback()`（退还令牌/配额/租约），已执行→`release()`（消耗保留）**。abort-mid-flight 保守按已执行处理（宁可多扣不可少扣） |

> 注：未反转"admit 外、并发内"的顺序——反转会重新引入 class A 被 B/C 饿死的问题（见 §2 注）。保留排队语义，只补可观测性 + 退还正确性。

### 14.2 运维告警机制（`GitHubGatewayAlerts.ts`）

需求：限速触发时通知运维。决策：**结构化告警日志 sink**（零新依赖，AWS CloudWatch 日志告警可直接匹配 `alert` 字段），**仅严重事件**。

- `GatewayAlertNotifier.alert(kind, ctx)`，按 `(kind, app, installation)` **限频去重**（`GH_ALERT_THROTTLE_MS`，默认 5min），打 `error` 级日志带稳定 `alert:<kind>` 标记字段。
- 三类严重事件，全部**从网关层触发**（不耦合各 gate）：
  - `github-rate-limited`：GitHub 真实限速命中（429 / 403+remaining:0 / 二级）—— `execAndReport` 错误路径。
  - `circuit-open`：admit 收到 `reason==="breaker"` 的拒绝（断路器正断闸）。
  - `wait-timeout`：admit 等待预算耗尽抛 `RateLimitTimeoutError` 前。
- sink 可插拔：默认日志；后续要 Slack/webhook/email/Sentry 只需换 `createLogAlertNotifier` 为对应实现，触发点与限频逻辑不变。

### 14.3 配置 / 文件增量

- 新增 `GH_ALERT_THROTTLE_MS`(300000)。
- 删除 `GH_API_SECONDARY_COOLDOWN_MS`（旧固定冷却，已被断路器取代；本次重构唯一废弃配置）。
- 新文件：`GitHubGatewayAlerts.ts`(+test)。改动：`GitConcurrencyLimiter`(stats/tryAcquire)、`GitHubGateway`(saturation 观测 + rollback/release 语义 + 告警触发)、`GitHubGatewayMetrics`(localConcurrencyQueued)、`GitHubGatewayFactory`(装配 notifier)、`Config.ts`。
- 配套中文说明：`backend/src/services/github-gateway/RateLimitConfig.zh.md`（通俗版）。

### 14.4 验证

单测 + 真实 Redis 集成测试（gate Lua、网关端到端、优先级 floor、回滚不泄漏、断路器单探针）全绿；backend `tsc` 0；覆盖率达标。真实联调：配额镜像快照从 GitHub 响应头落地（limit=5000/remaining 实时对账）、两类 GCRA 桶 + 租约 + 断路器在真实 git-backing 流量下生效、网关零错误。

### 14.5 仍待办（follow-up，未做）

- `KeyedJobQueueService` 用 `RateLimitTimeoutError.retryAfterMs` 精确改期（目前仅泛化失败重试）。
- `GitHubGatewayMetrics` 只读查询端点（灰度对账用，目前只能进程内 snapshot / 看日志）。
- 两个遗留 0 引用配置 `GH_GATEWAY_ACTIVE_ENTRY_STALE_TIMEOUT_MS` / `GH_GATEWAY_UNBLOCKABLE_AFTER_MS`（非本次重构产生，另议）。
