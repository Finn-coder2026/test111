---
type: plan
slug: problem-the-backend-personal-eventual-willow-2333ad76
---

# JOLLI-1577 — Release Personal Space write-lock on every round termination

## Context

The backend acquires the Personal Space write-lock inside `POST /api/mb-sync/credentials` and stores it in Redis as `plugin:<sessionToken>` with a 5-minute TTL (`PLUGIN_LOCK_TTL_SECONDS`, see [MemoryBankSyncRouter.ts:36](backend/src/router/MemoryBankSyncRouter.ts#L36), [MemoryBankSyncRouter.ts:325-340](backend/src/router/MemoryBankSyncRouter.ts#L325-L340)).

Today only two paths release that lock:

- `POST /api/mb-sync/notify-push` — post-binding branch, [MemoryBankSyncRouter.ts:462](backend/src/router/MemoryBankSyncRouter.ts#L462)
- `POST /api/mb-sync/complete-migration` — [MemoryBankSyncRouter.ts:716](backend/src/router/MemoryBankSyncRouter.ts#L716)

Every other terminal path of a sync round (push rejected, pull --rebase aborted, Tier 3 conflict abandoned, mint succeeded but a later step threw, OS signal mid-round, network drop after mint, …) leaves the lock held until TTL expires. All other devices owned by the same user therefore display "Personal Space is being synced by another device" for ~5–9 min with no recourse.

The existing `pending-lock.json` / `selfLocked` evidence only relabels the status bar on retry; it does not free the server-side lock. We need an explicit release call wired into the plugin/CLI round teardown and a backend endpoint to serve it.

## Split of responsibilities

This repo only hosts the **backend** half. The Memory Bank plugin/CLI source lives in a separate repo (treat `tools/jollimemory*` here as read-only mirrors). The plan therefore separates:

### Backend (this repo — JOLLI-1577 work)

Add a new owner-checked, idempotent release endpoint and tests. Nothing else changes server-side — `/credentials`, `/notify-push`, `/complete-migration` retain today's semantics.

### Plugin / CLI (separate repo — contract spec only)

Call the new endpoint from the round teardown whenever a `lockOwnerToken` was minted but neither `/notify-push` (post-binding) nor `/complete-migration` consumed it. We will publish the request/response contract here; the plugin team implements the call in their repo against that contract.

---

## Backend changes (this repo)

### 1. New endpoint: `POST /api/mb-sync/release-lock`

File: [backend/src/router/MemoryBankSyncRouter.ts](backend/src/router/MemoryBankSyncRouter.ts)

- Mounted on the same router with the same middleware chain as the other mb-sync endpoints: `apiKeyMiddleware`, `requireApiKeyScope(API_KEY_SCOPES.MEMORY_BANK_SYNC)`, shared-cache guard, and a new rate-limit bucket `vault_release_lock` mirroring `NOTIFY_PUSH_RATE_LIMIT`.
- Request schema (strict, no back-compat fallback per [feedback_no_old_plugins](../memory/feedback_no_old_plugins.md)):
  ```ts
  const ReleaseLockSchema = z.object({
    lockOwnerToken: z.string().regex(/^[0-9a-f]{32}$/),
  });
  ```
  Missing/malformed body → 400 `invalid_request` (same shape as `/notify-push`).
- Behaviour:
  1. Resolve the caller's personal space via `database.spaceDao.getPersonalSpace(userId)` (matches `/complete-migration`'s path, not `/notify-push`'s). By the time the plugin calls `/release-lock` it has already completed `/credentials`, which provisioned the space — there's nothing to create. The cheap DAO lookup gives us the `space.slug` we need to address the lock key. If the space is missing, return 404 `personal_space_not_found`.
  2. Construct `pluginOwner = ${PLUGIN_LOCK_OWNER_PREFIX}${parsed.data.lockOwnerToken}`.
  3. Call `releaseVaultLock({ spaceSlug: space.slug, owner: pluginOwner })` ([VaultSyncLockStore.ts:178](backend/src/services/space-content/VaultSyncLockStore.ts#L178)). This is already exact-equality via `releaseIfEqual`, so a stale/expired/wrong-owner token is a safe no-op — gives us idempotency for free.
  4. Respond `202 { released: true }`. We do **not** report whether the lock was actually held: the plugin should not branch on this (it's racing TTL and other devices), and reporting it would leak info about other sessions.
- Logging: `log.info({ userId, slug }, "vault release-lock: plugin requested release on round teardown")`. **Do NOT log the `lockOwnerToken` value** — it's a session-binding capability and anyone with log-read access could replay it. Same reason `/complete-migration` redacts it on schema-failure logs ([MemoryBankSyncRouter.ts:617-632](backend/src/router/MemoryBankSyncRouter.ts#L617-L632)). Unexpected throws go through `handleVaultError(error, req.apiKeyId, res)`.
- Telemetry: clear any `recordHandoffStart` entry for this token (best-effort; ignore failure) so the handoff bucket doesn't leak.

### 2. Tests

File: `backend/src/router/MemoryBankSyncRouter.test.ts` (existing suite — extend, don't fork).

Cover:
- Owner-checked release: `/release-lock` with the matching token calls `releaseVaultLock` with `{ spaceSlug, owner: "plugin:<token>" }` and returns 202.
- Idempotency: a wrong/expired/free-key token still returns 202 with the same `{ released: true }` body (the underlying `releaseIfEqual` is a safe no-op; the endpoint must NOT branch on actual-held-ness so it can't be used to probe other sessions).
- Telemetry cleanup: 202 also clears `vault:handoff-start:<token>` so a failed round's token doesn't linger.
- Schema: missing `lockOwnerToken` → 400; non-hex → 400; neither calls `releaseVaultLock`.
- Auth: missing user context → 401.
- 404 when the user has no personal space; 500 on an unexpected DAO throw.

**Not covered here (by design, not omission):**
- Scope enforcement (403) — handled by the `requireApiKeyScope` middleware, which has its own tests; not asserted per-endpoint anywhere else in this suite.
- Rate limiting (429) — the test suite stubs `RateLimitService` to always-allow ([MemoryBankSyncRouter.test.ts:140-146](backend/src/router/MemoryBankSyncRouter.test.ts#L140-L146)); rate-limit semantics are covered in `RateLimitService`'s own tests. We confirm wiring by reading the call into `enforceRateLimit("vault_release_lock", ...)` in code review.

No tests against the plugin side (separate repo).

---

## Plugin / CLI contract (separate repo — spec only)

The plugin must call `POST /api/mb-sync/release-lock` whenever a sync round terminates **without** having already invoked `/notify-push` (post-binding) or `/complete-migration` for the held token. Concretely, in the round driver (`runRound`):

- After `/credentials` succeeds, store the minted `lockOwnerToken` on a round-local context with a `lockReleasedByServer = false` flag.
- The two existing success paths set `lockReleasedByServer = true`:
  - `notifyPush()` for an already-vault-bound (post-binding) space.
  - `completeMigration()` for the migration push.
- An outer `try { … } finally { … }` around the round body. The `finally` checks:
  ```
  if (lockOwnerToken && !lockReleasedByServer) {
    await mbSyncClient.releaseLock({ lockOwnerToken }).catch(swallow);
  }
  ```
  Best-effort, fire-and-forget (network errors logged but not re-thrown — the round is already terminating). TTL remains the ultimate fail-safe.
- All listed failure modes flow through this `finally`: rejected push, aborted rebase, abandoned Tier 3 conflict, post-mint throw, signal handler (`SIGINT`/`SIGTERM` should `await` the release before exit), network drop after mint.
- Keep the existing `pending-lock.json` / `selfLocked` evidence untouched — it remains useful for retry UX even after the server lock is freed.

The contract is strict: the plugin always sends `lockOwnerToken`; there is no back-compat path. The plugin repo bumps in lockstep with the backend.

---

## Critical files

- [backend/src/router/MemoryBankSyncRouter.ts](backend/src/router/MemoryBankSyncRouter.ts) — add `/release-lock` handler + schema next to `/notify-push`.
- [backend/src/services/space-content/VaultSyncLockStore.ts](backend/src/services/space-content/VaultSyncLockStore.ts) — reuse `releaseVaultLock` as-is; no changes.
- `backend/src/router/MemoryBankSyncRouter.test.ts` — extend.
- Rate-limit constants block near [MemoryBankSyncRouter.ts:36](backend/src/router/MemoryBankSyncRouter.ts#L36) — add `RELEASE_LOCK_RATE_LIMIT`.

## Verification

1. `npm run test -- MemoryBankSyncRouter` covers the new tests.
2. Manual end-to-end (run by user, not Claude per [feedback_no_npm_run_all](../memory/feedback_no_npm_run_all.md)):
   - Start backend; on Device A force a push rejection mid-round (e.g. unreachable GitHub host after `/credentials`). Confirm via `redis-cli GET vault:lock:<slug>` that the key is gone within a second of round teardown rather than after 5 min.
   - On Device B, observe the status bar transitions from "synced by another device" to ready immediately after Device A's round ends.
   - Repeat with a clean post-binding success: `/notify-push` still releases (no double-release errors in logs).
   - Repeat with migration push: `/complete-migration` still releases, and any subsequent `/release-lock` from the plugin's `finally` is a 202 no-op.
3. User handles `npm run all` themselves.

## Rollout order

The new endpoint is **purely additive**: old plugins that never call `/release-lock` keep working exactly as today (lock release on success paths, 5-min TTL fail-safe on failure paths). The user-visible improvement only kicks in when the plugin starts calling the new endpoint.

Suggested order:

1. **Ship the backend first.** Safe — no existing client behaviour changes. Confirm with logs that the new route handles no real traffic yet.
2. **Plugin ships next.** Plugin team picks up the contract from the "Plugin / CLI contract" section above, releases a plugin version that calls `/release-lock` in its `runRound` finally. Lockstep from this version onward (per [feedback_no_old_plugins](../memory/feedback_no_old_plugins.md)) — strict required field, no back-compat fallback in the plugin.
3. **No DB migration**, no env-var changes, no feature flag. If the new endpoint causes any regression, revert the backend deploy — old plugins still work.

## Terminology

- **Tier 3 conflict** = a `git merge` conflict that survives both the automatic merge driver (Tier 1) and the plugin's structured-content merge heuristics (Tier 2), landing at the user as a manual-resolution prompt. Defined in the plugin repo's conflict-tiering doc; mentioned here only because it's one of the failure paths where neither `/notify-push` nor `/complete-migration` is reached.

---

# 中文版

## 背景

Personal Space 的写锁目前在 `POST /api/mb-sync/credentials` 里获取，存到 Redis 里，值是 `plugin:<sessionToken>`，TTL 5 分钟（见 [MemoryBankSyncRouter.ts:36](backend/src/router/MemoryBankSyncRouter.ts#L36)、[MemoryBankSyncRouter.ts:325-340](backend/src/router/MemoryBankSyncRouter.ts#L325-L340)）。

释放锁只有两条路径：

- `POST /api/mb-sync/notify-push`（已完成 vault binding 的分支），[MemoryBankSyncRouter.ts:462](backend/src/router/MemoryBankSyncRouter.ts#L462)
- `POST /api/mb-sync/complete-migration`，[MemoryBankSyncRouter.ts:716](backend/src/router/MemoryBankSyncRouter.ts#L716)

只要一轮同步走的不是这两条成功路径——push 被拒、`pull --rebase` 被中止、Tier 3 冲突放弃、mint 之后报错、进程被信号杀掉、mint 之后断网……——锁就会一直被持着，直到 TTL 到期。这段时间用户的其它设备只能看到「Personal Space 正在被另一台设备同步」的提示，没有任何可操作的入口，要等 5 到 9 分钟。

`pending-lock.json` / `selfLocked` 这套机制只是在重试时把状态栏文案换得友好一点，并不会真正释放服务端的锁。所以需要在 plugin / CLI 这轮同步收尾时显式调一次释放接口，后端也要提供这个接口。

## 职责划分

这个仓库只放后端的部分。Memory Bank 的 plugin / CLI 源码在另一个仓库里（这里的 `tools/jollimemory*` 只是镜像，按只读处理）。所以方案拆成两半：

### 后端（本仓库 — JOLLI-1577 实际改动）

加一个 owner-checked、幂等的释放接口，加上测试。其它接口（`/credentials`、`/notify-push`、`/complete-migration`）语义完全不动。

### Plugin / CLI（另一个仓库 — 只定契约）

每一轮同步收尾时，如果 `lockOwnerToken` 已经 mint 出来、但是既没走 `/notify-push`（post-binding）也没走 `/complete-migration`，就调一下新接口。这里只写接口契约，plugin 那边按契约去实现。

---

## 后端改动（本仓库）

### 1. 新接口：`POST /api/mb-sync/release-lock`

文件：[backend/src/router/MemoryBankSyncRouter.ts](backend/src/router/MemoryBankSyncRouter.ts)

- 挂在同一个 router 上，中间件链跟其它 mb-sync 接口完全一致：`apiKeyMiddleware`、`requireApiKeyScope(API_KEY_SCOPES.MEMORY_BANK_SYNC)`、shared-cache 检查，再加一个新的限流桶 `vault_release_lock`，参数参考 `NOTIFY_PUSH_RATE_LIMIT`。
- 请求 schema（严格，不做 back-compat 兜底，遵守 [feedback_no_old_plugins](../memory/feedback_no_old_plugins.md)）：
  ```ts
  const ReleaseLockSchema = z.object({
    lockOwnerToken: z.string().regex(/^[0-9a-f]{32}$/),
  });
  ```
  字段缺失或格式不对 → 400 `invalid_request`，跟 `/notify-push` 的错误结构保持一致。
- 行为：
  1. 用 `database.spaceDao.getPersonalSpace(userId)` 拿当前用户的 personal space（跟 `/complete-migration` 一样，不是 `/notify-push`）。`/release-lock` 被调到的时候 `/credentials` 早就 provision 完了，这里没东西可创建——廉价 DAO 查出 `space.slug` 用来定位锁 key 就够了。空间不存在返回 404 `personal_space_not_found`。
  2. 组装 `pluginOwner = ${PLUGIN_LOCK_OWNER_PREFIX}${parsed.data.lockOwnerToken}`。
  3. 调 `releaseVaultLock({ spaceSlug: space.slug, owner: pluginOwner })`（[VaultSyncLockStore.ts:178](backend/src/services/space-content/VaultSyncLockStore.ts#L178)）。底层是 `releaseIfEqual`，token 过期、不匹配、或者锁已经不在了，都会安全地 no-op，幂等性天然就有。
  4. 返回 `202 { released: true }`。**不**告诉 plugin 锁是不是真的被它持有过——plugin 不应该根据这个分支处理（它本来就在跟 TTL 和其它设备抢），返回这个信息也会泄露其它会话的状态。
- 日志：`log.info({ userId, slug }, "vault release-lock: plugin requested release on round teardown")`。**不要 log `lockOwnerToken` 的值**——它是 session-binding 的能力凭证，任何有 log 读权限的人都能拿去重放。`/complete-migration` 在 schema 失败时也是这么 redact 的（[MemoryBankSyncRouter.ts:617-632](backend/src/router/MemoryBankSyncRouter.ts#L617-L632)）。异常统一走 `handleVaultError(error, req.apiKeyId, res)`。
- Telemetry：尽力清掉这个 token 在 handoff bucket 里的记录（best-effort，失败忽略），避免泄漏。

### 2. 测试

文件：`backend/src/router/MemoryBankSyncRouter.test.ts`（在现有 suite 里扩展，不要新开文件）。

要覆盖：

- Owner-checked release：传匹配的 token，断言 `releaseVaultLock` 被以 `{ spaceSlug, owner: "plugin:<token>" }` 调到，返回 202。
- 幂等：token 不匹配 / 已过期 / 锁本来就没人持，都返回同一份 202 `{ released: true }`（底层 `releaseIfEqual` 是安全 no-op；endpoint **绝对不能**根据「锁是否真的被持有」分支，否则会被拿来探测其它 session 的状态）。
- Telemetry 清理：202 同时清掉 `vault:handoff-start:<token>`，避免失败 round 的 token 残留。
- Schema：缺 `lockOwnerToken` → 400；非 hex → 400；两种情况都不调 `releaseVaultLock`。
- 鉴权：缺 userId → 401。
- 用户没有 personal space → 404；DAO 意外抛错 → 500。

**不覆盖（按设计，不是遗漏）：**
- Scope 校验（403）—— 由 `requireApiKeyScope` 中间件负责，它自己有测试，这个 suite 里其它 endpoint 也不做 per-endpoint 的 403 测试。
- 限流（429）—— 测试 suite 把 `RateLimitService` stub 成永远 allow（[MemoryBankSyncRouter.test.ts:140-146](backend/src/router/MemoryBankSyncRouter.test.ts#L140-L146)），限流语义在 `RateLimitService` 自己的测试里覆盖。这条接口接进限流的接线靠 code review 看 `enforceRateLimit("vault_release_lock", ...)` 这一行确认。

不写 plugin 那边的测试（在另一个仓库）。

---

## Plugin / CLI 契约（另一个仓库 — 只是规范）

`runRound` 收尾时，只要这一轮 mint 出来的 `lockOwnerToken` 没被 `/notify-push`（post-binding）或 `/complete-migration` 消费掉，就要调一次 `POST /api/mb-sync/release-lock`。具体来说：

- `/credentials` 成功之后，把 `lockOwnerToken` 存到这一轮的上下文里，再加一个 `lockReleasedByServer = false` 标志。
- 两条现有成功路径把 `lockReleasedByServer` 改成 `true`：
  - 已 vault-bound（post-binding）的空间走 `notifyPush()`。
  - migration push 走 `completeMigration()`。
- 整个 round body 外面包一层 `try { … } finally { … }`，`finally` 里：
  ```
  if (lockOwnerToken && !lockReleasedByServer) {
    await mbSyncClient.releaseLock({ lockOwnerToken }).catch(swallow);
  }
  ```
  Best-effort，网络错误打日志但不重新抛（这一轮反正已经结束了）。TTL 兜底依然在。
- 所有列出的失败场景都走这个 `finally`：push 被拒、rebase 被中止、Tier 3 冲突放弃、mint 之后报错、信号处理（`SIGINT` / `SIGTERM` 在退出前要 `await` 释放，最多等 ~1.5s 超时）、mint 之后断网。
- 现有的 `pending-lock.json` / `selfLocked` 机制保留不动——服务端锁释放掉之后，本地这套对重试 UX 依然有用。

契约是严格的：plugin 永远要带 `lockOwnerToken`，没有 back-compat 路径。plugin 仓库跟后端同步升级。

---

## 关键文件

- [backend/src/router/MemoryBankSyncRouter.ts](backend/src/router/MemoryBankSyncRouter.ts) — 在 `/notify-push` 旁边加 `/release-lock` handler 和 schema。
- [backend/src/services/space-content/VaultSyncLockStore.ts](backend/src/services/space-content/VaultSyncLockStore.ts) — 直接复用 `releaseVaultLock`，不动。
- `backend/src/router/MemoryBankSyncRouter.test.ts` — 扩展测试。
- [MemoryBankSyncRouter.ts:36](backend/src/router/MemoryBankSyncRouter.ts#L36) 附近的限流常量块 — 加 `RELEASE_LOCK_RATE_LIMIT`。

## 验证

1. `npm run test -- MemoryBankSyncRouter` 跑新加的测试。
2. 端到端手测（按 [feedback_no_npm_run_all](../memory/feedback_no_npm_run_all.md)，由用户自己跑，Claude 不动）：
   - 启动后端；在设备 A 上人为制造一次 push 失败（比如 `/credentials` 之后把 GitHub 主机封掉）。用 `redis-cli GET vault:lock:<slug>` 确认 round 收尾后 key 几乎立刻消失，而不是等满 5 分钟。
   - 设备 B 上观察状态栏从「另一台设备正在同步」立刻切回 ready。
   - 重复一次 post-binding 正常成功的流程：`/notify-push` 依然释放锁，日志里不会有 double-release 错误。
   - 重复 migration push：`/complete-migration` 依然释放锁，plugin 在 `finally` 里再调一次 `/release-lock` 是 202 no-op。
3. `npm run all` 由用户自己跑。

## 发布顺序

新接口是**纯加法**：老 plugin 不调 `/release-lock` 也照常工作（成功路径走 `/notify-push` / `/complete-migration` 释放；失败路径靠 5 分钟 TTL 兜底）。用户感知到的提升只有在 plugin 开始调新接口之后才出现。

建议顺序：

1. **后端先发。** 安全——现有客户端行为完全不变。看日志确认新路由暂时没真实流量。
2. **Plugin 接着发。** Plugin 组从上面「Plugin / CLI 契约」章节拿契约，发一个会在 `runRound` finally 里调 `/release-lock` 的版本。从这个版本开始严格同步（按 [feedback_no_old_plugins](../memory/feedback_no_old_plugins.md)）——严格必填字段，plugin 不做 back-compat 兜底。
3. **不需要 DB migration**、不需要改环境变量、不需要 feature flag。新接口出回归直接 revert 后端 deploy，老 plugin 依然能跑。

## 术语

- **Tier 3 冲突** = `git merge` 冲突在自动 merge driver（Tier 1）和 plugin 的结构化内容 merge 启发（Tier 2）都解不开的情况下，落到用户手里要求手动解决的最后一档。术语定义在 plugin 仓库的 conflict-tiering 文档里；这里提到它只是因为它属于「既没调 `/notify-push` 也没调 `/complete-migration`」的失败路径之一。

---

## Follow-ups (out of JOLLI-1577 scope — track as separate tickets)

These are adjacent items that surfaced during the JOLLI-1316 / JOLLI-1577 work. Each gets a separate ticket; none is required to ship JOLLI-1577. The designs below are concrete enough to scope into work, not exhaustive specs — file paths point at the relevant code so a future implementer doesn't have to re-explore.

### Implementation status (2026-05-26)

User requested "依次实现所有 F1–F5". Status after the implementation pass on the same branch:

| | Backend | Frontend | Tests | Notes |
|---|---|---|---|---|
| **F1** Skip changeset | ✅ 5 gate points + DocHistory skip | ✅ `AgentChangesetPanel` defensive guard (other audit-list components are unmounted dead code or already gated by `isPersonalVaultSpace` in `HistoryPanel`) | ⏳ deferred | — |
| **F2** Mirror read-path | ✅ TTL 30min→6h + warm-up after `/notify-push` & `/complete-migration` | ⏳ verify-before-implementing render-gating still pending | ⏳ deferred | — |
| **F3** Git-log history | ✅ `listMirrorCommits` + `readMirrorFileAtCommit` in `JolliVaultGitMirror.ts`; **unified into existing `/api/doc-histories` endpoint** (accepts `?jrn=&path=` for vault, falls through to `?docId=` for DB) per design refinement during impl | ⏳ HistoryPanel rewiring deferred — large rework, listed below | ⏳ deferred | Original plan had a new `/vault-history` endpoint; that was scrapped in favor of unifying through DocHistoryRouter so the frontend never has to switch endpoint. |
| **F4** Comments | ✅ Ghost-row endpoint `POST /api/spaces/:id/vault-docs/ensure-row` | ✅ `CommentsRailPanel` calls ensure-row on vault, passes real `docs.id` to `<Comments>` | ⏳ deferred | Known trade-off: vault rename mints a new synthetic JRN → new ghost row → comments on the pre-rename article become orphans. Acceptable for single-user vaults. If rename-preservation is needed later, switch to path-keyed comments (web rename = same-transaction migrate; plugin rename = detect via `git diff --find-renames`). |
| **F5** SSE lock state | ✅ `VaultLockEventBus.ts` (in-process bus) + `/api/spaces/:id/vault-lock-events` SSE endpoint + 5 publish call sites (`/credentials` acquire, `/notify-push` post-binding release, `/notify-push` pre-binding extend, `/complete-migration` release, `/release-lock`) | ⏳ `UseVaultLockState` SSE subscription deferred | ⏳ deferred | Gaps: (1) `VaultWriteFlusher` does NOT publish (would need tenant-context threading); web-edit busy states still rely on the 30 s poll. (2) No Mercure integration — events stay in-process. Both are real gaps worth a follow-up. |

**Deferred to follow-up tickets:**
- F1/F2/F3/F5 tests (backend + frontend).
- F2 frontend render-gating audit + skeleton-first render.
- F3 frontend HistoryPanel wiring to call unified endpoint for vault, and detail-endpoint vault handling (vault detail not yet implemented — list works, detail still int-only).
- F4 redesign — proper docId scheme for vault docs.
- F5 frontend `UseVaultLockState` SSE subscription.
- F5 backend gap: publish from `VaultWriteFlusher` (web flush acquire/release).
- F5 backend gap: Mercure layer for multi-instance deployments.

The designs below are kept as the **as-designed spec** the implementation worked from; treat them as historical except where noted otherwise.

---

### F1 — Skip changeset for vault-backed Personal Spaces

**Why.** Vault-backed Personal Spaces are single-user, single-source-of-truth (the GitHub vault repo). The cross-user changeset / file-review pipeline ([DocMoveService.ts:43-100](backend/src/services/DocMoveService.ts#L43-L100) `createPublishedChangeset`) exists for collaborative doc sites where multiple authors propose and accept changes; it adds no value here, just write amplification and latency on every save. Every vault save is already a git commit with full audit history — `git log` is the audit trail.

**Where the branching already exists (reuse).**

- Discriminator: `isPersonalVaultSpace(space)` from `jolli-common` — `metadata.vault != null`, **not** `backing_type`. Already used at [SpaceContentProviderFactory.ts:49-63](backend/src/services/space-content/SpaceContentProviderFactory.ts#L49-L63) to pick `VaultWriteAwareContentProvider` over `DbSpaceContentProvider`.
- The factory layer is the right gating point: by the time a write reaches a router, the provider has already been chosen based on this flag.

**Design.** Three call sites currently create / mutate changeset rows; each needs a vault skip:

1. `updateDocWithVersionBump` ([DocRouter.ts:873-950](backend/src/router/DocRouter.ts#L873-L950)) — calls `createPublishedChangeset` inside the write transaction. Gate at the **start** of the function: if the resolved provider is vault-backed, skip the changeset block and proceed to a direct provider write (the provider already writes through to git).
2. `syncDocHistoryAndChangeset` ([DocRouter.ts:1006-1068](backend/src/router/DocRouter.ts#L1006-L1068)) — updates the last published changeset's file row via raw SQL. Same gate; vault writes never produced a changeset row to update.
3. `updateDocWithContentSync` ([DocRouter.ts:1232](backend/src/router/DocRouter.ts#L1232)) — already no-changeset path, but confirm it doesn't transitively call into changeset writes for vault spaces.

Implementation shape: use the **existing** `isPersonalVaultSpace(space)` predicate directly at each call site — don't introduce a new `shouldSkipChangeset` helper. It's the same boolean and adding a synonymous name buys nothing (YAGNI; per CLAUDE.md "Don't add features, refactor, or introduce abstractions beyond what the task requires"). Document the contract once at the call site: *"changeset rows are guaranteed not to exist for any (space, doc) where `isPersonalVaultSpace(space)` returns true; downstream readers must not assume they exist."* If a future ticket adds git-backed doc sites and the gate broadens, **then** rename — not before.

**Frontend.** Same `isPersonalVaultSpace(space)` predicate must gate every changeset entry-point in the UI — otherwise users see review queues / accept-reject buttons / "publish changeset" affordances that map to no-op or 404 backend calls. Two layers:

- **UI hiding (visible affordances).** Audit and gate these on `isPersonalVaultSpace(currentSpace)`:
  - [frontend/src/ui/spaces/ChangesetSidebarTab.tsx](frontend/src/ui/spaces/ChangesetSidebarTab.tsx) — hide the entire tab
  - [frontend/src/ui/spaces/ChangesetReviewWorkbench.tsx](frontend/src/ui/spaces/ChangesetReviewWorkbench.tsx) — don't mount
  - [frontend/src/ui/changesets/ChangesetDetail.tsx](frontend/src/ui/changesets/ChangesetDetail.tsx), [ChangesetFileItem.tsx](frontend/src/ui/changesets/ChangesetFileItem.tsx), [ChangesetFilterMenu.tsx](frontend/src/ui/changesets/ChangesetFilterMenu.tsx), [GapAnalysis.tsx](frontend/src/ui/changesets/GapAnalysis.tsx) — unreachable once the parent tab is gated, but confirm no other entry points
  - [frontend/src/ui/spaces/EditorRightSidebar.tsx](frontend/src/ui/spaces/EditorRightSidebar.tsx) — drop the changeset section
  - [frontend/src/ui/rail/HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx) — if it currently surfaces changeset entries alongside doc history, hide them (F3 covers the vault history alternative)
  - [frontend/src/ui/agent/AgentChangesetPanel.tsx](frontend/src/ui/agent/AgentChangesetPanel.tsx) — **audit first**: confirm what the agent actually does for a vault space (does it bypass changesets and write directly via the vault provider, or does it still go through changeset infra?). The right treatment — hide the panel vs. replace with a "vault-backed direct write" affordance vs. leave it as-is — depends on that finding. Don't pick one without checking.
  - [frontend/src/components/ChangesetDiffPanel.tsx](frontend/src/components/ChangesetDiffPanel.tsx) — only invoke for non-vault spaces
- **API call suppression (defense in depth).** `SyncChangesetClient` ([common/src/core/SyncChangesetClient.ts](common/src/core/SyncChangesetClient.ts)) is the HTTP wrapper for every changeset endpoint (`create`, `amend`, `review`, `publish`, `discard`, merge-queue). UI hiding is the primary control, but to catch any stray call site we missed:
  - Either: thread `isPersonalVaultSpace(space)` into every hook that constructs a `SyncChangesetClient` action (e.g. [UseChangesetEditor.ts](frontend/src/ui/spaces/hooks/UseChangesetEditor.ts)) and short-circuit with a no-op.
  - Or: add a top-level guard in the client itself that throws (or logs + no-ops) when called against a vault-backed space. Requires the client to know the current space context — feasible if it's already in a hook scope.

  Prefer the first option: keep `SyncChangesetClient` dumb, push the gate up to the call sites. The audit is finite (the grep above lists every consumer in `frontend/src/` and `common/src/core/`).
- **Agent / context hooks.** Audit [AgentContextUtils.ts](frontend/src/ui/agent/AgentContextUtils.ts), [AgentContextChangeBadge.content.ts](frontend/src/ui/agent/AgentContextChangeBadge.content.ts), [ChangesetApplyEvents.ts](frontend/src/util/ChangesetApplyEvents.ts), [ChangesetEvents.ts](frontend/src/util/ChangesetEvents.ts) — events / badges fired by the agent workflow should not fire for vault spaces.
- **Notifications.** [frontend/src/contexts/NotificationContext.tsx](frontend/src/contexts/NotificationContext.tsx) currently surfaces changeset-related notifications. **Audit first**: confirm whether notifications carry a `spaceId` (or anything else that lets us filter per-space). If they're typed per-event without space context, filtering may require adding the space-id field upstream — not a "filter one-liner". Either way: a "your changeset was accepted" toast on a space that never had changesets is just noise and needs to be suppressed; the audit determines how.

The grep that anchors this audit:
```
grep -rEn "changeset|Changeset|SyncCommit|publishedChangeset" frontend/src/ common/src/core/
```
(`-E` for ERE so the same command works on BSD grep too.) Re-run during implementation to catch anything that's drifted in since this plan was written.

**Migration risk.** Pre-binding personal spaces and doc-site spaces are unaffected. Existing vault spaces that already accrued changeset rows from before this change: leave them in place (they're inert and not read by the vault provider or the gated UI). A one-shot cleanup job is optional and not required for correctness — listed in this ticket's deferred section.

**Tests.**
- Backend: extend `DocRouter.test.ts` — vault-backed space write → assert no row inserted into `sync_commit_files`; DB-backed space write → assert the existing row is still written. Snapshot the SQL trace through a transaction spy.
- Frontend: snapshot/render tests for each gated component, asserting nothing renders / no API call is fired when `space.metadata.vault` is set. At minimum `ChangesetSidebarTab` and `ChangesetReviewWorkbench`.

**Tracking.** New ticket. Dependencies: none (gate runs against `metadata.vault`, which is already populated by `/complete-migration`).

---

### F2 — Performance: vault mirror read-path warm-up & frontend gating

**Why.** Web reads for vault-backed spaces go through `VaultMirrorContentSource.listVaultMirrorDocs` ([VaultMirrorContentSource.ts:140-190](backend/src/services/space-content/VaultMirrorContentSource.ts#L140-L190)), which caches per-`(spaceSlug, commitSha)` in Redis with a 30-min TTL today (`ROWS_CACHE_TTL_SECONDS = 1800`, [VaultMirrorContentSource.ts:127](backend/src/services/space-content/VaultMirrorContentSource.ts#L127)). Cache invalidation is implicit — a new commit means a new SHA means a new key, so the old entry just expires.

**Sub-task: bump the TTL from 30 min → 6 h.** The current 30 min is too short. The cache key is `(spaceSlug, commitSha)`, so a stale entry is impossible by construction — a new commit produces a new key, the old key is just orphaned data sitting in Redis until TTL. Short TTL buys no safety; it only forces the next read after a quiet window to re-pay the full `git ls-tree` cost (the exact jank this ticket exists to remove). 6 hours covers normal "I closed the tab and came back after lunch" usage without growing Redis memory meaningfully (each entry is a doc-list JSON for one space; bounded by user count, not request count, since the SHA is the active HEAD). Apply the same bump to `vault:handoff-start:*` only if it shows up in eviction churn — that one is per-session, not per-space.

Two costs on the floor:

- **Cold-cache stall.** Right after `/notify-push` / `/complete-migration` lands a new commit, the **first** web read on any device pays the full `git ls-tree` traversal cost ([JolliVaultGitMirror.ts:337-343](backend/src/util/JolliVaultGitMirror.ts#L337-L343)), which scales with vault size and is the perceptible jank when switching back to the browser tab after a desktop sync.
- **Render gating (verify before implementing).** Suspected that the frontend waits for the entire tree before rendering the article list, which combined with the cold-cache stall is felt as a multi-second freeze. Verify the actual rendering sequence in [frontend/src/ui/spaces/](frontend/src/ui/spaces/) (and wherever the article tree is hydrated for vault spaces) before committing to the streaming-render work below — if the frontend already shows stale data while fetching, only the cold-cache warm-up is needed.

**Design.**

1. **Background warm-up after vault commits.** In `MemoryBankSyncRouter.ts`:
   - `/notify-push` post-binding success ([MemoryBankSyncRouter.ts:462](backend/src/router/MemoryBankSyncRouter.ts#L462)) — after `releaseVaultLock` returns, kick off `listVaultMirrorDocs(space)` with `void` and a `.catch(log.warn)`. Cache writes happen in `listVaultMirrorDocs` itself ([VaultMirrorContentSource.ts:177-189](backend/src/services/space-content/VaultMirrorContentSource.ts#L177-L189)), so this populates the cache with the new commit's SHA before the first read arrives.
   - `/complete-migration` success ([MemoryBankSyncRouter.ts:716](backend/src/router/MemoryBankSyncRouter.ts#L716)) — same.

   Fire-and-forget is acceptable: the warm-up never blocks the response, never throws into the request path. If it fails, the next read pays the cost (current behavior).

2. **Streaming render on the frontend.** `VaultMirrorContentSource.listVaultMirrorDocs` returns a flat array today. Two cheap upgrades:
   - **Skeleton-first**: frontend renders the article tree from the previous render's cached payload while the new fetch is in flight (stale-while-revalidate pattern). Already a common idiom in the codebase.
   - **Read-vs-write split**: gate write-affecting UI elements (the editor's edit mode, save buttons, "New article") on the lock-status probe. **Reads must keep working while the lock is held.** Today [ArticleDraft.tsx:248](frontend/src/ui/ArticleDraft.tsx#L248) already does this for the editor (`canEdit = canEditPermission && !isExternalGitDoc && !lockedByPlugin`); audit the rest of the space UI for the same pattern.

3. **Optional**: pre-resolve `defaultBranch`'s commit SHA at warm-up time so the next probe doesn't pay the `resolveMirrorRef` round-trip either.

**Tests.**
- Backend: `MemoryBankSyncRouter.test.ts` — assert `/notify-push` post-binding calls into `VaultMirrorContentSource` warm-up; assert it does NOT block the response (mock the source with a slow `setTimeout`).
- Frontend: smoke test that the article tree renders from cached data during an in-flight fetch.

**Tracking.** New ticket. Independent of JOLLI-1577 functionally — warm-up fires after `releaseVaultLock` returns in both `/notify-push` and `/complete-migration`, so it never races the lock. The only soft coupling is that F2 edits the same handlers JOLLI-1577 just touched; sequencing F2 after JOLLI-1577 lands avoids merge conflicts.

---

### F3 — Version history powered by `git log` for vault spaces

**Why.** Today doc history lives in the [DocHistory model](backend/src/model/DocHistory.ts) (gzip-compressed `docSnapshot` blobs, paginated via [DocHistoryRouter.ts:168](backend/src/router/DocHistoryRouter.ts#L168)). Frontend consumes it via [HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx) / [VersionHistoryDialog.tsx](frontend/src/ui/components/VersionHistoryDialog.tsx). For vault-backed spaces, every save is already a git commit, so we're paying for two parallel history stores. Switch vault spaces to read history from the mirror and stop writing to `DocHistory` for them.

**Design.**

1. **New backend endpoint**: `GET /api/spaces/:id/vault-history?jrn=<doc-jrn>&limit=<n>&before=<sha>`. Returns a paginated list of `{ sha, authorName, authorEmail, committedAt, message }`. Implementation calls into a new wrapper in [JolliVaultGitMirror.ts](backend/src/util/JolliVaultGitMirror.ts):
   ```ts
   export async function listMirrorCommits(repoFullName: string, path: string, opts: { limit: number; before?: string }): Promise<MirrorCommit[]>
   ```
   Backed by `git log --follow --format=<...> -n <limit> [before] -- <path>`. Use `core.quotePath=false` (already idiomatic in [JolliVaultGitMirror.ts:337-343](backend/src/util/JolliVaultGitMirror.ts#L337-L343)) for CJK-safe paths.

2. **Single-revision endpoint**: `GET /api/spaces/:id/vault-history/:sha?jrn=<doc-jrn>`. Returns the doc body at that commit. Backed by a new `readMirrorFileAtCommit(repoFullName, sha, path)` wrapper (`git show <sha>:<path>`).

3. **Path mapping.** Vault paths are derived from `doc.path` + `.md`. Reuse the same path derivation `VaultMirrorContentSource` already does — extract into a helper if it's currently inline so both code paths share one source of truth.

4. **Redis caching.** Per-`(spaceSlug, sha, path)`. `git show` is cheap but the cache makes flipping between revisions feel instant. Match the (post-F2-bump) 6-hour TTL of `vault:tree:*` — same reasoning, same key-stability properties.

5. **Stop double-writing `DocHistory` for vault spaces.** Gate `DocHistoryService` writes on `isPersonalVaultSpace(space)` — same predicate F1 uses for the changeset gate. Same migration treatment: leave legacy rows in place; the vault history endpoint never reads from `DocHistory`.

6. **Frontend wiring.** [HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx) branches on `space.metadata?.vault`:
   - Vault: call new endpoint, render `sha` + commit message instead of version number.
   - DB: existing path.

   [VersionHistoryDialog.tsx](frontend/src/ui/components/VersionHistoryDialog.tsx) similarly: for vault sources, render commit metadata + diff against current; for DB sources, current behavior.

7. **Diff rendering.** Out of scope for the initial cut — first ship "list + view at revision". Diff (e.g. `git diff <sha>^..<sha> -- <path>`) is a follow-up *to this follow-up*.

**Tests.**
- Backend: new unit tests in `JolliVaultGitMirror.test.ts` exercising `listMirrorCommits` and `readMirrorFileAtCommit` against a small fixture repo.
- Backend: new route tests in a new `SpaceVaultHistoryRouter.test.ts` (or extend `SpaceRouter.test.ts` if that's where the endpoint lands).
- Frontend: snapshot the vault branch of `HistoryPanel.tsx`.

**Tracking.** New ticket. Independent of F1, F2, F4, F5 — F1 and F3 both gate on `isPersonalVaultSpace` but share no code. Sequencing tip: if F1 lands first, it has already hidden the changeset entries from [HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx), so F3's frontend wiring just slots in the vault history view in the same place. Doable in either order, but this direction is slightly less code churn.

---

### F4 — Article comments for vault Personal Spaces (**BLOCKED — needs redesign**)

**Status update (pre-flight audit, 2026-05-26).** The "reuse existing DB-backed `CommentRouter`" idea is **not viable as currently written**. Audit found that vault-backed docs are NOT rows in the `docs` table — they're synthesized on demand from the git mirror in [VaultMirrorContentSource.ts:323-325](backend/src/services/space-content/VaultMirrorContentSource.ts#L323-L325) (`id: syntheticRowId(space.id, mutation.path)`, `jrn: syntheticGitSpaceJrn(...)`). The provider's own header comment is explicit: *"Postgres is over-engineering — and instead synthesize rows on demand"* ([VaultMirrorContentSource.ts:104-116](backend/src/services/space-content/VaultMirrorContentSource.ts#L104-L116)). The existing `CommentRouter` keys comments on `docs.id` integer PKs, which vault docs do not possess.

**What this means.** F4 cannot proceed without a redesign of either (a) the vault-doc storage model (give vault docs stable DB rows — significant change, undoes the "synthesize on demand" decision) or (b) the comment-keying scheme (re-key comments by `{spaceSlug, docPath}` or by JRN for vault spaces — requires schema + router changes on the comment side). Both are larger than the "small confirmation ticket" the previous F4 design assumed.

**Action.** Defer F4 until someone designs this properly. Track as a separate scoping ticket. Do not implement against the current plan.

**Original (now obsolete) design preserved below for context:**

**Why.** Personal Memory Bank is single-user; comments here aren't collaboration artifacts but notes-to-self / annotations. Cross-device sync for them does **not** require the vault — every device the user owns authenticates to the same backend, so the existing DB-backed comment infrastructure ([CommentSSERouter.ts](backend/src/router/CommentSSERouter.ts), `CommentRouter`) already gives us cross-device consistency for free. The earlier proposal to store comments as `.jolli/comments/<jrn>.json` aggregate files is wrong on two counts:

- `.jolli/` is for vault structural metadata (manifest / index / branches / catalog), not user content. Comments don't belong there conceptually.
- Every new aggregate type forces a custom plugin-side merge implementation. Comments via vault would need tombstones, nested-list merge for `replies`, anchor-rebasing across body edits — significant complexity solved for free by single-writer DB semantics.

So: **F4 is about wiring existing DB-backed comments into vault-backed Personal Spaces** with minimal new infrastructure.

**Design.**

1. **Reuse `CommentRouter` + `CommentSSERouter` end-to-end.** Existing tables, existing CRUD, existing SSE channel per-doc. No vault involvement.

2. **Pre-flight audit — `docId` stability for vault-backed docs.** Comments are keyed on `docId`. After `/complete-migration` flips a space to vault-backed, the doc rows in the `docs` table must still exist (only `content` stops being source of truth — see `VaultMirrorContentSource` for the new read path). **Run this audit before scheduling F4**, because if vault-binding actually deletes doc rows, the entire F4 premise collapses and the design has to change. Audit is cheap: grep for `Doc.destroy` / `docDao.delete` / SQL `DELETE FROM docs` and confirm none fire during `/complete-migration` or any vault-binding path. If they do, the fix is to keep the rows; if they don't, F4 is the small confirmation ticket described below.

3. **Frontend gating today (only change needed).** Hidden-by-default in vault-backed spaces? Audit [ArticleDraft.tsx](frontend/src/ui/ArticleDraft.tsx) and the comment widget for an `isExternalGitDoc` or `metadata.vault` guard that disables comments. If such a guard exists, drop it — there's no reason to disable comments just because the article content lives in git. If there's no guard, F4 is essentially a no-op confirmation ticket: take screenshots, verify comments work on a vault space, close.

4. **Anchor stability is a pre-existing problem, not F4's problem.** Today's comment system already has whatever anchor drift behavior it has on DB-backed spaces. Vault-backed spaces don't make it worse — the article body is still rendered the same way; only the byte source changed.

**What we explicitly do NOT do:**
- No `.jolli/comments/*.json` aggregate files.
- No new plugin-side merge rule.
- No new backend validator.
- No vault read/write endpoints for comments.
- No CRDT or ULID-keyed union merge.

**Known trade-offs to accept:**
- Comments are **not** in git history. If you want "show me the comments as they existed at commit X", you can't — comments evolve independently of content. Acceptable: comments are ephemeral annotations, not source-of-truth content.
- Comments require online connectivity to write (backend is the only writer). A truly offline-first user would lose the ability to comment while disconnected. If this matters later, a small client-side IndexedDB queue + replay-on-reconnect is far simpler than ULID/tombstone merge — but defer until there's a real complaint.

**Tests.**
- One frontend test asserting the comment widget renders and accepts input on a vault-backed space. No backend test changes (existing `CommentRouter` tests already cover the CRUD).

**Tracking.** New ticket — likely a small one. **No dependencies on F1–F5.** Plugin team doesn't need to do anything.

---

### F5 — Stream vault sync-lock state to web via SSE

**Why.** [UseVaultLockState.ts:21](frontend/src/hooks/UseVaultLockState.ts#L21) polls `getCurrentVaultLockOwner` ([VaultSyncLockStore.ts:202](backend/src/services/space-content/VaultSyncLockStore.ts#L202)) every 30s via [SpaceRouter.ts:979-1003](backend/src/router/SpaceRouter.ts#L979-L1003) (`GET /spaces/:id/vault-lock-status`). With JOLLI-1577 ensuring near-instant release on the holder, **the 30s poll interval is now the dominant source of perceived busy-time on sibling devices** — release happens within ~1s but other devices don't notice until their next poll.

The optimistic `markLocked` fast-path ([ArticleDraft.tsx:205-207](frontend/src/ui/ArticleDraft.tsx#L205-L207), [UseVaultLockState.ts:115-119](frontend/src/hooks/UseVaultLockState.ts#L115-L119)) handles "I just hit 423"; this ticket handles "I'm idle and waiting for someone else to release".

**Design.**

1. **New SSE endpoint**: `GET /api/spaces/:id/vault-lock-events`. Follow the shape of [CommentSSERouter.ts](backend/src/router/CommentSSERouter.ts): per-tenant + per-space connection key, `connected` initial event, named events thereafter.

   Events:
   - `lock_acquired` `{ owner: "web" | "plugin", at: <iso> }`
   - `lock_extended` `{ owner: "web" | "plugin", at: <iso> }` — coalesced; clients may treat as a heartbeat
   - `lock_released` `{ at: <iso> }`

   **Never include the full `lockOwnerToken` / nonce** — only the kind tag, matching today's `getCurrentVaultLockOwner` contract.

2. **Publish hooks inside the four lock primitives** in [VaultSyncLockStore.ts](backend/src/services/space-content/VaultSyncLockStore.ts):
   - `acquireOrExtendVaultLock` (web; 5 call sites) — on successful return, publish `lock_acquired` if previously free, else `lock_extended`. We don't currently know "previously free" cheaply; simplest is publish `lock_acquired` always and let clients debounce.
   - `acquireExclusiveVaultLock` (plugin; 3 call sites) — same, with `owner: "plugin"`.
   - `extendVaultLockIfOwner` (4 call sites) — on `true` return, publish `lock_extended`.
   - `releaseVaultLock` (9+ call sites) — publish `lock_released`. Because release is exact-equality (no-op on mismatch), publishing on every call is fine: subscribers see at-most-one terminal `lock_released` per round; spurious extras are idempotent on the client side.

   Implementation: a new tiny `publishVaultLockEvent(spaceSlug, event)` helper in a new `VaultLockEventBus.ts`, called from each primitive. The bus exports `broadcastVaultLockEvent` (consumed by the SSE router) and `publishVaultLockEvent` (consumed by the primitives). Mirrors `broadcastCommentEvent` exactly.

   **Publish-site trade-off to decide during impl.** Two options:
   - **A. Publish inside the four primitives** (as above). Simple, no missed events even if a new call site is added later. Downside: every primitive call publishes, including transient web-mutation churn → relies entirely on coalescing.
   - **B. Publish at the caller layer** (`/credentials`, `/release-lock`, `/notify-push`, `/complete-migration`, `VaultWriteFlusher` finally, etc.). Coarser, semantically aligned with "round boundaries" — fewer spurious events. Downside: any new call site that forgets to publish silently degrades the UX.

   Recommend **B**, since the caller layer is exactly the set of places JOLLI-1577 already touches. Rephrase the design accordingly if B is chosen.

3. **Frontend hook.** [UseVaultLockState.ts](frontend/src/hooks/UseVaultLockState.ts) gets a new mode:
   - On mount, open SSE via `createSseSubscription` ([SseSubscription.ts](frontend/src/util/SseSubscription.ts)).
   - **Keep the existing 30s poll as a fallback heartbeat** — SSE drops happen; the poll catches state drift.
   - SSE event updates `lockedByPlugin` immediately; the existing `markLocked` callback continues to work for the optimistic 423 path.

4. **Cross-tenant safety.** Keep the connection-key shape from `CommentSSERouter` — namespace by `schemaName` so a Mercure misconfig can't leak a sibling tenant's lock events.

5. **Backpressure (only relevant for option A).** Lock churn during a fast multi-mutation web edit could fire dozens of `lock_extended` per second. Coalesce at publish time (debounce 250ms per `spaceSlug`) so SSE subscribers don't get spammed.

   Caveat: the lock primitives in [VaultSyncLockStore.ts](backend/src/services/space-content/VaultSyncLockStore.ts) are stateless module-level functions. A per-`spaceSlug` debounce timer would have to live on a module-level `Map<spaceSlug, NodeJS.Timeout>` inside `VaultLockEventBus.ts`. **That map is per-process**, so in a multi-instance deployment each backend pod debounces independently and clients can still see N copies of the same event (one per pod that handled a primitive call). Acceptable — events are idempotent on the client — but worth knowing before tuning the debounce window. Choosing option B sidesteps this entirely.

**Tests.**
- Backend: `VaultLockEventBus.test.ts` — primitives publish the right event kind; coalescing works.
- Backend: `VaultLockSSERouter.test.ts` — subscriber gets `connected` + targeted events, doesn't get sibling tenants' events.
- Frontend: `UseVaultLockState.test.tsx` — SSE event flips `lockedByPlugin` faster than poll cadence; SSE drop falls back to polling.

**Tracking.** New ticket. **Depends on JOLLI-1577 landing first** (otherwise the poll interval isn't yet the bottleneck — the 5-min TTL is). Independent of F1–F4.

---

## Follow-ups（中文）

以下 5 条是 JOLLI-1316 / JOLLI-1577 期间冒出来、但**不属于 JOLLI-1577 范围**的事项，每条单开 ticket。不影响 JOLLI-1577 落地。下面是落地到可拆 ticket 粒度的设计，文件路径都给到位，实现者不用再翻代码。

---

### F1 — Vault-backed Personal Space 跳过 changeset 流程

**动机。** Vault-backed Personal Space 是「单用户 + 唯一 source of truth（GitHub vault repo）」的模型。跨用户的 changeset / file-review 管线（[DocMoveService.ts:43-100](backend/src/services/DocMoveService.ts#L43-L100) `createPublishedChangeset`）是给多人 doc site 用的，对个人 vault 没价值——每次保存都多写一份，纯粹拖延迟。Vault 下每次保存本来就是一个 git commit，审计走 `git log` 就够了。

**分支判断点（直接复用）。**

- 鉴别器：`isPersonalVaultSpace(space)`（来自 `jolli-common`），判 `metadata.vault != null`，**不是** `backing_type`。已经在 [SpaceContentProviderFactory.ts:49-63](backend/src/services/space-content/SpaceContentProviderFactory.ts#L49-L63) 里用来在 `VaultWriteAwareContentProvider` 和 `DbSpaceContentProvider` 之间切换。
- Factory 层就是 gating 点：写请求到 router 时 provider 已经选好了。

**设计。** 目前有三个地方会写或改 changeset 行，每处都需要 vault 跳过：

1. `updateDocWithVersionBump`（[DocRouter.ts:873-950](backend/src/router/DocRouter.ts#L873-L950)）——在写事务里调 `createPublishedChangeset`。在函数**开头**加 gate：如果解析出的 provider 是 vault 类型，直接跳过 changeset 块走 provider 写（provider 自己会写到 git）。
2. `syncDocHistoryAndChangeset`（[DocRouter.ts:1006-1068](backend/src/router/DocRouter.ts#L1006-L1068)）——用 raw SQL 更新最后一次 published changeset 的文件行。同样 gate；vault 写从来没产生过 changeset 行可改。
3. `updateDocWithContentSync`（[DocRouter.ts:1232](backend/src/router/DocRouter.ts#L1232)）——本来就是 no-changeset 路径，确认它不会传递到 changeset 写。

实现形态：**直接复用现成的 `isPersonalVaultSpace(space)`**，不要新加 `shouldSkipChangeset` helper。本来就是同一个 boolean，加一个同义名字没用（YAGNI；CLAUDE.md 写了「不要为任务之外的事引入抽象」）。契约在调用点注释里写一次：*「`isPersonalVaultSpace(space)` 为 true 的 (space, doc) 保证没有 changeset 行；下游读端不能假设存在」*。等以后真的有 git-backed doc-site 这种新情况、gate 需要扩大时**再**改名——不是现在。

**前端。** 同一个 `isPersonalVaultSpace(space)` 谓词必须 gate 住前端每一个 changeset 入口——否则用户看到的 review 队列 / accept-reject 按钮 / 「发布 changeset」之类的入口背后都是无意义的 no-op 或者 404 后端调用。两层：

- **UI 隐藏（可见入口）。** 审计下列文件，全部按 `isPersonalVaultSpace(currentSpace)` gate：
  - [frontend/src/ui/spaces/ChangesetSidebarTab.tsx](frontend/src/ui/spaces/ChangesetSidebarTab.tsx) —— 整个 tab 隐藏
  - [frontend/src/ui/spaces/ChangesetReviewWorkbench.tsx](frontend/src/ui/spaces/ChangesetReviewWorkbench.tsx) —— 不挂载
  - [frontend/src/ui/changesets/ChangesetDetail.tsx](frontend/src/ui/changesets/ChangesetDetail.tsx)、[ChangesetFileItem.tsx](frontend/src/ui/changesets/ChangesetFileItem.tsx)、[ChangesetFilterMenu.tsx](frontend/src/ui/changesets/ChangesetFilterMenu.tsx)、[GapAnalysis.tsx](frontend/src/ui/changesets/GapAnalysis.tsx) —— 父 tab 隐藏后理论上不可达，但确认没有别的入口
  - [frontend/src/ui/spaces/EditorRightSidebar.tsx](frontend/src/ui/spaces/EditorRightSidebar.tsx) —— 去掉 changeset 块
  - [frontend/src/ui/rail/HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx) —— 如果现在跟 doc 历史混在一起也显示 changeset，把它们藏掉（F3 替代）
  - [frontend/src/ui/agent/AgentChangesetPanel.tsx](frontend/src/ui/agent/AgentChangesetPanel.tsx) —— **先审计**：确认 agent 对 vault 空间实际是怎么写的（绕过 changeset 直接走 vault provider？还是仍然走 changeset？）。正确的处理方式——隐藏 panel / 换成「vault-backed 直写」提示 / 维持现状——取决于审计结果。不要不审就拍。
  - [frontend/src/components/ChangesetDiffPanel.tsx](frontend/src/components/ChangesetDiffPanel.tsx) —— 只在非 vault 空间触发
- **API 调用拦截（防御性）。** `SyncChangesetClient`（[common/src/core/SyncChangesetClient.ts](common/src/core/SyncChangesetClient.ts)）是所有 changeset 接口（`create`、`amend`、`review`、`publish`、`discard`、merge-queue）的 HTTP wrapper。UI 隐藏是主控；但为了兜住漏掉的入口：
  - 方案 A：在每一个构造 `SyncChangesetClient` 调用的 hook 里（例如 [UseChangesetEditor.ts](frontend/src/ui/spaces/hooks/UseChangesetEditor.ts)）把 `isPersonalVaultSpace(space)` 传进来，命中就 no-op。
  - 方案 B：在 client 本身加个顶层 guard，对 vault-backed 空间 throw（或 log + no-op）。需要 client 知道当前 space 上下文——hook 里能拿到的话可行。

  推荐方案 A：保持 `SyncChangesetClient` 简单，gate 推到调用方。审计范围有限（上面那个 grep 已经列出 `frontend/src/` 和 `common/src/core/` 全部消费者）。
- **Agent / context hook。** 审计 [AgentContextUtils.ts](frontend/src/ui/agent/AgentContextUtils.ts)、[AgentContextChangeBadge.content.ts](frontend/src/ui/agent/AgentContextChangeBadge.content.ts)、[ChangesetApplyEvents.ts](frontend/src/util/ChangesetApplyEvents.ts)、[ChangesetEvents.ts](frontend/src/util/ChangesetEvents.ts)——agent 工作流触发的事件 / badge 对 vault 空间不应该发出。
- **通知。** [frontend/src/contexts/NotificationContext.tsx](frontend/src/contexts/NotificationContext.tsx) 现在会冒 changeset 相关通知。**先审计**：确认 notification 上面带不带 `spaceId`（或者别的能用来按 space 过滤的字段）。如果是按事件类型打包、没有 space 上下文，过滤可能需要先在上游加 space-id 字段——不是「一行 filter」搞定的。结论一致：一个从来没产生过 changeset 的空间收到「你的 changeset 被接受了」toast 就是噪音，必须压掉；审计决定怎么压。

锚定审计的 grep：
```
grep -rEn "changeset|Changeset|SyncCommit|publishedChangeset" frontend/src/ common/src/core/
```
（用 `-E` 走 ERE，BSD grep 也能跑。）实现时重跑一遍，捕捉这份 plan 写下之后漂进来的新引用。

**迁移风险。** Pre-binding 个人空间和 doc-site 空间完全不动。改之前已经存在的 vault 空间里的旧 changeset 行：留着不管（vault provider 不读，被 gate 的 UI 也不读）。一次性清理 job 是可选项，不影响正确性。

**测试。**
- 后端：扩展 `DocRouter.test.ts`——vault-backed 空间写 → 断言没插入 `sync_commit_files`；DB-backed 空间写 → 断言依然写入。用事务 spy 抓 SQL trace。
- 前端：每一个被 gate 的组件加 snapshot/render 测试，断言 `space.metadata.vault` 有值时不渲染 / 不发 API 调用。最少覆盖 `ChangesetSidebarTab` 和 `ChangesetReviewWorkbench`。

**Ticket 关系。** 新 ticket。无依赖（gate 跑在 `metadata.vault` 上，`/complete-migration` 已经写好了）。

---

### F2 — 性能：vault mirror 读路径预热 + 前端 gating

**动机。** Vault-backed 空间的 Web 读走 `VaultMirrorContentSource.listVaultMirrorDocs`（[VaultMirrorContentSource.ts:140-190](backend/src/services/space-content/VaultMirrorContentSource.ts#L140-L190)），当前按 `(spaceSlug, commitSha)` 缓存在 Redis 里，TTL 30 分钟（`ROWS_CACHE_TTL_SECONDS = 1800`，[VaultMirrorContentSource.ts:127](backend/src/services/space-content/VaultMirrorContentSource.ts#L127)）。缓存失效是隐式的——新 commit 意味着新 SHA、新 key，老条目自然过期。

**子任务：把 TTL 从 30 分钟改成 6 小时。** 现在 30 分钟太短了。缓存 key 是 `(spaceSlug, commitSha)`，结构上不可能出现「脏读」——新 commit 自然产生新 key，老 key 只是 orphan 数据躺在 Redis 里等 TTL 过期。短 TTL 没有任何正确性收益，唯一的效果就是让用户在一段空闲之后回来时再付一次完整的 `git ls-tree` 代价（这条 ticket 想干掉的就是这个卡顿）。6 小时能 cover 正常的「关了 tab 吃完饭回来」这种用法，Redis 内存代价可忽略（每条都是一个空间的 doc 列表 JSON，上限是「用户数」而不是「请求数」，因为 SHA 就是当前 HEAD）。`vault:handoff-start:*` 如果不出现 eviction 抖动就不一起改——那个是 per-session 不是 per-space。

两个明显的开销：

- **冷缓存卡顿。** `/notify-push` / `/complete-migration` 提交新 commit 之后，**任意设备的第一次**读都要付完整的 `git ls-tree`（[JolliVaultGitMirror.ts:337-343](backend/src/util/JolliVaultGitMirror.ts#L337-L343)），开销随 vault 大小线性增长。这就是用户从桌面同步完切回浏览器 tab 时感受到的几秒卡顿。
- **渲染 gating（实现前先验证）。** 怀疑前端要等整棵树读完才渲染 article 列表，叠加冷缓存就是好几秒冻结。动手前先在 [frontend/src/ui/spaces/](frontend/src/ui/spaces/)（以及 vault 空间 article 树 hydrate 的入口）里确认实际渲染时序——如果前端本来就在 fetch 时显示旧数据，那只要做后端冷缓存预热就够了。

**设计。**

1. **vault commit 之后后台预热。** 在 `MemoryBankSyncRouter.ts` 里：
   - `/notify-push` post-binding 成功后（[MemoryBankSyncRouter.ts:462](backend/src/router/MemoryBankSyncRouter.ts#L462)）——`releaseVaultLock` 返回之后，用 `void` 启动 `listVaultMirrorDocs(space)`，再挂一个 `.catch(log.warn)`。`listVaultMirrorDocs` 自己会写缓存（[VaultMirrorContentSource.ts:177-189](backend/src/services/space-content/VaultMirrorContentSource.ts#L177-L189)），所以第一次读到达之前缓存已经是热的。
   - `/complete-migration` 成功后（[MemoryBankSyncRouter.ts:716](backend/src/router/MemoryBankSyncRouter.ts#L716)）——同上。

   Fire-and-forget 没问题：预热永远不阻塞响应、永远不把异常抛进请求路径。失败的话下一次读付旧的代价（当前行为）。

2. **前端 streaming 渲染。** `VaultMirrorContentSource.listVaultMirrorDocs` 当前返回一个扁平数组。两处便宜的改进：
   - **Skeleton-first**：前端在新 fetch 进行中用上一次渲染的缓存数据先渲染（stale-while-revalidate），代码库里已经有这套套路。
   - **读 vs 写分离**：写相关的 UI（编辑模式、保存按钮、「新建文章」）用 lock-status 探针 gate。**锁忙时读必须照常工作。** 目前 [ArticleDraft.tsx:248](frontend/src/ui/ArticleDraft.tsx#L248) 已经对编辑器做了（`canEdit = canEditPermission && !isExternalGitDoc && !lockedByPlugin`），审计空间里其它 UI 走一遍。

3. **可选**：预热时一并解析 `defaultBranch` 的 commit SHA，下次探针连 `resolveMirrorRef` 这一跳都省了。

**测试。**
- 后端：`MemoryBankSyncRouter.test.ts` 断言 `/notify-push` post-binding 触发 `VaultMirrorContentSource` 预热；断言**不阻塞**响应（mock 一个慢 `setTimeout` 的 source）。
- 前端：smoke test，缓存数据在 fetch 飞行期间能渲染出来。

**Ticket 关系。** 新 ticket。功能上跟 JOLLI-1577 独立——预热永远在 `/notify-push` 和 `/complete-migration` 里 `releaseVaultLock` 返回之后才 fire，本来就不会跟锁持有期重叠。唯一的弱耦合：F2 改的是 JOLLI-1577 刚动过的两个 handler，所以先后做能避免 merge conflict。

---

### F3 — 用 `git log` 给 vault 空间做版本历史

**动机。** 现在 doc 历史在 [DocHistory model](backend/src/model/DocHistory.ts) 里（gzip 压缩的 `docSnapshot` blob，分页通过 [DocHistoryRouter.ts:168](backend/src/router/DocHistoryRouter.ts#L168)）。前端用 [HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx) / [VersionHistoryDialog.tsx](frontend/src/ui/components/VersionHistoryDialog.tsx) 消费。Vault-backed 空间下，每次保存本身就是 git commit——同一份历史维护两份。切到 mirror 读，vault 空间不再写 `DocHistory`。

**设计。**

1. **新后端接口**：`GET /api/spaces/:id/vault-history?jrn=<doc-jrn>&limit=<n>&before=<sha>`。返回分页 `{ sha, authorName, authorEmail, committedAt, message }`。实现走 [JolliVaultGitMirror.ts](backend/src/util/JolliVaultGitMirror.ts) 新加的 wrapper：
   ```ts
   export async function listMirrorCommits(repoFullName: string, path: string, opts: { limit: number; before?: string }): Promise<MirrorCommit[]>
   ```
   底层 `git log --follow --format=<...> -n <limit> [before] -- <path>`。`core.quotePath=false` 跟 [JolliVaultGitMirror.ts:337-343](backend/src/util/JolliVaultGitMirror.ts#L337-L343) 一致，CJK 路径安全。

2. **单 revision 接口**：`GET /api/spaces/:id/vault-history/:sha?jrn=<doc-jrn>`。返回该 commit 的 doc 内容。底层新加 `readMirrorFileAtCommit(repoFullName, sha, path)`（`git show <sha>:<path>`）。

3. **路径映射。** Vault 路径由 `doc.path` + `.md` 推导。复用 `VaultMirrorContentSource` 已有的路径推导逻辑——如果当前是 inline 的就抽 helper，两边共用一份。

4. **Redis 缓存。** 按 `(spaceSlug, sha, path)` 缓存。`git show` 本身便宜，但缓存能让翻历史的切换体感是即时的。TTL 用 F2 改完之后的 6 小时，跟 `vault:tree:*` 一致——key 稳定性同理。

5. **Vault 空间停止双写 `DocHistory`。** 在 `DocHistoryService` 上 gate `isPersonalVaultSpace(space)`——跟 F1 changeset gate 用同一个谓词。迁移处理也一样：旧行留着不管；vault history 接口不读 `DocHistory`。

6. **前端接线。** [HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx) 根据 `space.metadata?.vault` 分支：
   - Vault：调新接口，渲染 `sha` + commit message 替代版本号。
   - DB：现有路径。

   [VersionHistoryDialog.tsx](frontend/src/ui/components/VersionHistoryDialog.tsx) 同样：vault 源渲染 commit 元数据 + 跟当前的 diff；DB 源保持现状。

7. **Diff 渲染。** 第一版不做——先发「列表 + 查看指定版本」。Diff（`git diff <sha>^..<sha> -- <path>`）是 *this follow-up 的 follow-up*。

**测试。**
- 后端：`JolliVaultGitMirror.test.ts` 新加 `listMirrorCommits` / `readMirrorFileAtCommit` 单元测试，跑一个小 fixture repo。
- 后端：新 `SpaceVaultHistoryRouter.test.ts`（或扩展 `SpaceRouter.test.ts`，看接口落哪儿）。
- 前端：snapshot vault 分支的 `HistoryPanel.tsx`。

**Ticket 关系。** 新 ticket。跟 F1、F2、F4、F5 互相独立——F1 和 F3 都用 `isPersonalVaultSpace` 谓词，但没有共享代码。排序建议：F1 先落地的话，它已经把 [HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx) 里的 changeset 入口藏掉了，F3 的前端接线就只是在同一个位置塞 vault history 视图。哪个先做都行，这个方向 churn 略少。

---

### F4 — Vault Personal Space 的文章评论（**已阻断 — 需重新设计**）

**状态更新（预检审计，2026-05-26）。** 「复用现有 DB `CommentRouter`」的方案**按当前写法不可行**。审计发现 vault-backed doc **不是** `docs` 表里的真实行——是从 git mirror 现合成的，见 [VaultMirrorContentSource.ts:323-325](backend/src/services/space-content/VaultMirrorContentSource.ts#L323-L325)（`id: syntheticRowId(space.id, mutation.path)`、`jrn: syntheticGitSpaceJrn(...)`）。Provider 自己的头注释写得很明确：*「Postgres 是过度设计——按需合成行」*（[VaultMirrorContentSource.ts:104-116](backend/src/services/space-content/VaultMirrorContentSource.ts#L104-L116)）。现有 `CommentRouter` 按 `docs.id` 整数 PK keyed，vault doc 根本没这种 PK。

**含义。** F4 必须重新设计，从下面两条里选一条：(a) 改 vault-doc 存储模型，给 vault doc 建稳定的 DB 行——动作大，等于推翻「按需合成」的决策；(b) 改评论的 key 方案，vault 空间下评论按 `{spaceSlug, docPath}` 或 JRN keyed——评论这边的 schema 和 router 都要改。两条都比之前 F4 设想的「小确认 ticket」大得多。

**处理。** F4 暂时 defer，单开一个 scoping ticket 重做。**不按现有 plan 实现**。

**下面是已作废的原始设计，保留作上下文：**

**动机。** Personal Memory Bank 是单用户产品；这里的「评论」不是协作产物，是给自己的批注 / annotation。跨设备同步**不需要**走 vault——同一个用户的所有设备本来就登录同一个后端，现有的 DB 评论基础设施（[CommentSSERouter.ts](backend/src/router/CommentSSERouter.ts)、`CommentRouter`）已经天然给我们跨设备一致性。前面把评论塞进 `.jolli/comments/<jrn>.json` 的方案有两个根本问题：

- `.jolli/` 是 vault 结构元数据（manifest / index / branches / catalog），不是用户内容。评论概念上根本不属于这里。
- 每加一种 aggregate 文件就要在 plugin 侧写一份定制 merge。评论走 vault 还得处理 tombstone、嵌套 `replies` 的合并、body 编辑之后 anchor 漂移——这些复杂度在单写者 DB 语义下全是免费解决的。

所以：**F4 的实质是把现有 DB 评论接到 vault-backed Personal Space 上**，几乎不引入新基础设施。

**设计。**

1. **端到端复用 `CommentRouter` + `CommentSSERouter`。** 现有表、现有 CRUD、现有 per-doc SSE 通道。完全不沾 vault。

2. **预检审计——vault-backed doc 的 `docId` 稳定性。** 评论按 `docId` keyed。`/complete-migration` 把空间翻成 vault-backed 之后，`docs` 表里的 doc 行**必须**还在（只是 `content` 列不再是 source of truth——参 `VaultMirrorContentSource` 的新读路径）。**这个审计要在 F4 排期之前先做**，因为 vault-binding 如果真的会删 doc 行，整个 F4 的前提就崩了，设计要重做。审计成本很低：grep `Doc.destroy` / `docDao.delete` / SQL `DELETE FROM docs`，确认 `/complete-migration` 和任何 vault-binding 路径里都没有触发。如果有，修法是保留行；如果没有，F4 就是下面写的那个小确认 ticket。

3. **前端 gating 审计（唯一可能要改的地方）。** vault-backed 空间下评论是不是默认隐藏？审计 [ArticleDraft.tsx](frontend/src/ui/ArticleDraft.tsx) 以及评论组件，看有没有 `isExternalGitDoc` 或 `metadata.vault` 之类的 guard 把评论 disable 掉。有的话拿掉——文章内容在 git 不是禁用评论的理由。如果本来就没有这种 guard，F4 基本是一个确认性 ticket：上个 vault 空间截图、确认评论能用、关单。

4. **Anchor 漂移是历史问题，不是 F4 的问题。** 现在的评论系统在 DB-backed 空间上是什么 anchor 漂移行为，在 vault-backed 上就还是什么行为——文章 body 的渲染方式没变，只是字节来源变了。

**明确不做：**
- 不搞 `.jolli/comments/*.json` aggregate 文件。
- 不加 plugin 侧合并规则。
- 不加后端 validator。
- 不加 vault 读 / 写接口。
- 不搞 CRDT / ULID-keyed union merge。

**已知取舍：**
- 评论**不**进 git 历史。想看「commit X 时刻的评论」做不到——评论独立于内容演化。可以接受：评论是临时批注，不是 source-of-truth 内容。
- 评论需要在线写（后端是唯一写入方）。真正 offline-first 的用户离线就没法评论。哪天真有用户反馈，加个客户端 IndexedDB 队列 + 重连重放就够了，比 ULID/tombstone 合并简单太多——但先不做。

**测试。**
- 一个前端测试：vault-backed 空间下评论组件能渲染、能输入。后端不动（现有 `CommentRouter` 测试已经覆盖 CRUD）。

**Ticket 关系。** 新 ticket——大概率是个小 ticket。**不依赖 F1–F5。** Plugin 组什么都不用做。

---

### F5 — 通过 SSE 把 vault 同步锁状态推到 Web

**动机。** [UseVaultLockState.ts:21](frontend/src/hooks/UseVaultLockState.ts#L21) 现在每 30 秒轮询一次 `getCurrentVaultLockOwner`（[VaultSyncLockStore.ts:202](backend/src/services/space-content/VaultSyncLockStore.ts#L202)）通过 [SpaceRouter.ts:979-1003](backend/src/router/SpaceRouter.ts#L979-L1003)（`GET /spaces/:id/vault-lock-status`）。JOLLI-1577 让持有方释放变得近乎即时之后，**30 秒轮询间隔本身就成了隔壁设备感知 busy 时长的主导因素**——释放在 1 秒内完成，但其它设备要等到下一轮轮询才知道。

乐观的 `markLocked` fast-path（[ArticleDraft.tsx:205-207](frontend/src/ui/ArticleDraft.tsx#L205-L207)、[UseVaultLockState.ts:115-119](frontend/src/hooks/UseVaultLockState.ts#L115-L119)）处理「我刚刚撞到 423」；这条 ticket 处理「我现在 idle，等着别人释放」。

**设计。**

1. **新 SSE 接口**：`GET /api/spaces/:id/vault-lock-events`。形态照 [CommentSSERouter.ts](backend/src/router/CommentSSERouter.ts)：连接 key 按 tenant + space 命名，先发 `connected` 初始事件，之后发命名事件。

   事件：
   - `lock_acquired` `{ owner: "web" | "plugin", at: <iso> }`
   - `lock_extended` `{ owner: "web" | "plugin", at: <iso> }`——合并过的；客户端可以当心跳处理
   - `lock_released` `{ at: <iso> }`

   **永远不带完整的 `lockOwnerToken` / nonce**——只带 kind tag，跟今天 `getCurrentVaultLockOwner` 的契约一致。

2. **四个 lock 原语里的 publish hook**（[VaultSyncLockStore.ts](backend/src/services/space-content/VaultSyncLockStore.ts)）：
   - `acquireOrExtendVaultLock`（web；5 处调用）——成功返回时，原本空闲就发 `lock_acquired`，否则 `lock_extended`。「原本空闲」目前没有便宜的方式知道；最简单是一律发 `lock_acquired`，让客户端去 debounce。
   - `acquireExclusiveVaultLock`（plugin；3 处调用）——同上，`owner: "plugin"`。
   - `extendVaultLockIfOwner`（4 处调用）——返回 `true` 时发 `lock_extended`。
   - `releaseVaultLock`（9+ 处调用）——发 `lock_released`。因为底层是 exact-equality（不匹配是 no-op），每次调用都发也行：订阅者每轮最多看到一次有效 `lock_released`，多余的对客户端是幂等的。

   实现：新加一个 `VaultLockEventBus.ts`，里面只有一个 `publishVaultLockEvent(spaceSlug, event)` helper，每个原语调它。bus 导出 `broadcastVaultLockEvent`（SSE router 消费）和 `publishVaultLockEvent`（原语消费）。完全照搬 `broadcastCommentEvent`。

   **Publish 位置 trade-off（实现时再定）：**
   - **A. 在四个 primitive 里 publish**（同上）。简单，新加 call site 也不会漏。代价：每次 primitive 调用都发，包括 web mutation 一秒几十次的 churn，完全靠 coalesce 抗。
   - **B. 在调用方 publish**（`/credentials`、`/release-lock`、`/notify-push`、`/complete-migration`、`VaultWriteFlusher` 的 finally 等）。粒度更粗，跟「round 边界」语义对齐——虚假事件少很多。代价：新加 call site 忘了 publish 就静默降级 UX。

   推荐 **B**。调用方刚好就是 JOLLI-1577 触及到的那一堆地方。要选 B 的话把上面文案按 B 重写。

3. **前端 hook。** [UseVaultLockState.ts](frontend/src/hooks/UseVaultLockState.ts) 加个新模式：
   - mount 时通过 `createSseSubscription`（[SseSubscription.ts](frontend/src/util/SseSubscription.ts)）开 SSE。
   - **现有的 30s 轮询作为 fallback 心跳保留**——SSE 会断；轮询纠正状态漂移。
   - SSE 事件立即更新 `lockedByPlugin`；现有 `markLocked` callback 继续处理乐观 423 路径。

4. **跨 tenant 安全。** 连接 key 形态照搬 `CommentSSERouter`——按 `schemaName` 隔离，Mercure 配错也不会把隔壁 tenant 的锁事件漏过来。

5. **背压（只在选 A 时是问题）。** Web 端快速多次 mutation 时锁会一秒内 churn 几十次 `lock_extended`。在 publish 处按 `spaceSlug` debounce 250ms 合并，避免 SSE 订阅者被刷屏。

   注意：[VaultSyncLockStore.ts](backend/src/services/space-content/VaultSyncLockStore.ts) 里的四个 primitive 是无状态的 module-level 函数。要做 per-`spaceSlug` debounce，timer 得挂在 `VaultLockEventBus.ts` 模块级的 `Map<spaceSlug, NodeJS.Timeout>` 上。**这个 map 是 per-process 的**，所以多实例部署下每个 backend pod 各自 debounce，客户端仍然可能收到 N 份同一个事件（每个处理过 primitive 调用的 pod 各发一份）。可以接受——事件对客户端幂等——但调 debounce 窗口前要知道这一点。选 B 直接绕过这个问题。

**测试。**
- 后端：`VaultLockEventBus.test.ts`——原语发出正确的事件 kind；合并能工作。
- 后端：`VaultLockSSERouter.test.ts`——订阅者收到 `connected` + 目标事件，收不到隔壁 tenant 的事件。
- 前端：`UseVaultLockState.test.tsx`——SSE 事件翻转 `lockedByPlugin` 比轮询节奏快；SSE 断了能退回轮询。

**Ticket 关系。** 新 ticket。**依赖 JOLLI-1577 先落地**（否则瓶颈还在 5 分钟 TTL，不在轮询间隔）。跟 F1–F4 独立。