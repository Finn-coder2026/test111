---
type: plan
slug: plan-1-github-app-cozy-waffle-b6d4479a
---

# Plan: Git-Backing GitHub App — Harden install→storage flow & split webhook

## Context

We are wiring up the **git-backing GitHub App** (`GIT_BACKING_GITHUB_APP_INFO`) so customers can install it on their own
repos, bind a repo to a Space, and have Jolli read the repo + open PRs. JOLLI-1597 already shipped most of this, and the
deployment runs **multi-tenant gateway mode** (`USE_GATEWAY=true`, `BASE_DOMAIN=jolli-local.me`), so installs call back to
the **connect gateway** (`connect.<domain>/api/connect/github/callback`) — *not* the dead-code `/api/github/installation/callback`.

Three gaps remain (confirmed scope with the user):

1. **Req 1 — Harden install→storage routing.** Keep the connect gateway; make a git-backing install reliably land on the
   Space→Settings→Storage page (routed by `appKind`). `docsSource` keeps its current behavior (→ `/settings/sources`).
2. **Req 2 — Reliable repo list.** Keep the existing `Select` dropdown, but make it reliably populate the installation's
   repos right after a fresh install (today a transient error leaves a silent empty dropdown).
3. **Req 3 — Separate webhook endpoint.** Add `/api/webhooks/github-git-backing` (mirroring `/api/webhooks/github-vault`),
   verifying **only** the git-backing App's secret, so git-backing webhooks stop sharing the docs-source `/api/webhooks/github`
   endpoint. **Scope: endpoint isolation + `push`→reindex.** PR-closed publish-status is deferred.

Back-compat rule for the whole change: we are in a migration window where an already-installed git-backing App may still
point its webhook at the old `/github` URL, so we **keep** the git-backing secret in `webhookSignatureMatchesAnyApp` and
**keep** the defensive git-backing early-returns in `GithubIntegrationTypeBehavior` until a follow-up retires them.

### Acknowledged trade-off (endpoint split)
The only *functional* new behavior in Req 3 is `push`→reindex, and that is **independent of the endpoint split** — it could be
added to the existing `/github` handler with zero migration cost. The endpoint split is chosen deliberately (user decision) for
organizational isolation; its cost is the migration window below (manual webhook repoint in prod, retained dual-secret +
early-returns). We accept that cost. Note: in **production** `SMEE_API_URL` is empty, so the manifest sets
`hook_attributes.active=false` and the webhook URL is configured **manually on the App** — therefore the manifest + second-SMEE
code changes only affect **dev and newly-created apps**. **Separating prod traffic for the existing git-backing App is an
operator step (repoint its webhook URL), not something this code change accomplishes on its own.**

---

## Req 1 — Harden install→storage routing

### `backend/src/connect/providers/GitHubConnectProvider.ts` — `handleCallback` (lines 119–239)
The gitBacking fast-path (lines 161–178) only triggers when `statePayload.afterCompletePath` is present; otherwise gitBacking
falls through to the docsSource `/complete` path, which is org-gated (`integrations.edit`) and 403s a space-owner-only user.

- Change the guard so **`appKind === "gitBacking"` always takes the space-scoped fast-path**. The FE always sends
  `afterCompletePath` (it renders `GitHubIntegrationFlow` with `afterCompletePath={window.location.pathname}`), so a missing
  value indicates a malformed/forged state — treat it as a **hard error redirect** (`${returnTo}/?error=git_backing_no_target`),
  never silently enter the org-gated docs path.
- Keep the `findInstallationInGithubApp` verification (lines 162–174). On failure, redirect back to **`afterCompletePath`**
  (the storage page) with an `&gitBackingError=installation_not_found` query param when `afterCompletePath` is present, instead
  of dumping the user on the tenant root with an opaque error.
- Leave the entire `docsSource` branch (179–239) and `handleComplete` (245+) untouched. Note: `handleComplete` *does* handle
  gitBacking today (line 260 `resolveAppByKind`, writes the `github_installations` row + registry mapping via
  `upsertInstallationContainer`). Forcing gitBacking to always take the fast-path makes that gitBacking-via-`/complete` branch
  **unreachable from the callback** — which is fine: no FE flow drives gitBacking without `afterCompletePath` (verified: the only
  `appKind="gitBacking"` render site is the storage page, always with a space + path). Keep the branch (harmless back-compat); do
  not remove it. If an org-level git-backing connect is ever added, it must supply `afterCompletePath` or use a distinct entry.

### `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx` — query-param effect (lines 264–301)
- Extend the effect to also read a `gitBackingError` param alongside `gitBackingInstallationId`, strip it from the URL via
  the existing `window.history.replaceState` call, and `toast.error` a mapped message so a callback-side failure is visible on
  the storage page instead of vanishing.

---

## Req 2 — Reliable repo list (keep the `Select` UI)

### `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx` — `refreshRepos` (lines 165–191)
Today any error sets `repoOptions=[]; reposLoaded=true` → empty dropdown, no retry, no feedback (lines 185–189). The documented
failure is GitHub propagation lag / installation-token mint right after a fresh install.

- Add a `reposError` state (or `"idle"|"loading"|"loaded"|"error"` enum); keep `repoOptions`/`reposLoaded` for the existing Select.
- Give `refreshRepos` a **bounded internal retry** (up to 3 attempts, backoff ~500ms/1500ms), each guarded by `isMountedRef.current`.
- **Guard against concurrent runs:** the initial load, the post-connect path, and the `visibilitychange` handler can all call
  `refreshRepos` — with retries+backoff their windows widen. Add an in-flight ref so a second call is a no-op (or cancels the
  prior) instead of two interleaved runs double-setting state / double-toasting.
- Add a `{ surfaceError?: boolean }` option. Only the explicit **post-connect/initial** call surfaces a `toast.error`; the routine
  `visibilitychange`-driven refresh (lines 305–309) stays silent to avoid noise.
- On final failure render a lightweight **"Retry"** text button next to the Select that calls `refreshRepos({ surfaceError: true })`.
- Ensure the post-connect effect (lines 280–301), which already calls `loadDataRef.current()` after
  `connectGitBackingInstallation`, drives `refreshRepos` with `surfaceError:true`.
- Consider extracting the retry loop into a small testable helper.

### `frontend/src/ui/spaces/settings/SpaceStorageSettings.content.ts` (intlayer, en + es)
Add: `reposLoadFailed` ("Couldn't load repositories. Retry."), `reposRetry` ("Retry"), and `connectCallbackFailed`
("GitHub connection failed. Please try connecting again."). Map internal error codes (e.g. `installation_not_found`) to the
generic `connectCallbackFailed` message — do not leak codes.

---

## Req 3 — Separate webhook endpoint `/api/webhooks/github-git-backing` (+ push→reindex)

### `backend/src/router/WebhookRouter.ts` — new `POST /github-git-backing`
Mirror the `/github-vault` handler (lines 232–310):
- Verify signature against **only** `getGitBackingGithubApp()?.webhookSecret` via existing `verifyWebhookSignature`. Undefined app
  → 503 `git_backing_disabled`; missing `rawBody` → 400; bad signature → 401. Do **not** call `webhookSignatureMatchesAnyApp`.
- Hoist `deliveryId` out of the `try`; reuse `isDuplicateWebhookDelivery`/`releaseWebhookDelivery` (shared store is fine —
  delivery ids are globally unique).
- **The dispatcher has NO clean tenant DB context** — it only resolves the tenant via the registry and emits onto the tenant
  emitter; all DB work (the `listBackingsByRepoBranch` call) happens in the **job consumer**, which runs in tenant context
  (`context.database`). This mirrors the docs-source path exactly (`dispatchWebhook` emits the raw payload → a `triggerEvents`
  job does the work). **Reuse, don't duplicate:** parameterize the existing `dispatchWebhook` (pass the event-name set +
  an event-name mapper) rather than copy-pasting its ~45 lines. The git-backing dispatcher differs from docs-source only in
  (a) single-secret verification and (b) which event names it emits.
- Event routing (what the **dispatcher emits**, raw payload, gated by `GIT_BACKING_WEBHOOK_EVENT_NAMES`):
  - `installation` / `installation_repositories`: **log + ACK only**, do not emit (no git-backing consumer today; per-space state
    lives in `space_content_backings`).
  - `push`: de-dup (see below), then resolve tenant via registry and **emit `github:git-backing:push`** with the raw payload,
    then ACK 200. **All push parsing + reindex happens in the consumer**, not here.
  - `pull_request`: ACK/log only (publish-status handling deferred).
- **De-dup ordering / vault contrast:** unlike `/github-vault` (which does not de-dup), this endpoint de-dups via
  `isDuplicateWebhookDelivery` **before emitting**, because the consumer enqueues real reindex work and we must not double-reindex
  on a duplicate delivery. Run the de-dup check → emit → ACK; on a 5xx before ACK, `releaseWebhookDelivery` so GitHub's retry is
  reprocessed (same pattern as `/github` lines 201–203).

### Events — `backend/src/events/GithubEvents.ts`
Add the git-backing-namespaced push event `github:git-backing:push` (emitted by the dispatcher, consumed by the new thin
consumer) and a **new set** `GIT_BACKING_WEBHOOK_EVENT_NAMES`. Do **not** add it to `GITHUB_WEBHOOK_EVENT_NAMES` — that gates the
shared `/github` endpoint and the docs-source workflow trigger (`GitHubEventsTrigger` consumes the un-namespaced `github:push`).
Keeping it separate prevents re-coupling the two apps.

### push→reindex consumer — new `triggerEvents` job (runs in tenant context)
Add a new job (alongside the docs-source git-push job in `JobsToJrnAdapter.ts` / `KnowledgeGraphJobs.ts`) with
`triggerEvents([GITHUB_GIT_BACKING_PUSH])`. The handler receives `(params, context)` where `params` is the raw push payload and
`context.database` is the **tenant DAO set** (confirmed pattern: `handleGitPush` in `JobsToJrnAdapter.ts:692`). In the handler:
1. **Guard the ref:** only proceed when `params.ref` starts with `refs/heads/` (strip to get the branch); **ignore tag pushes**
   (`refs/tags/...`) and branch-deletes (`params.deleted === true`).
2. `repoFullName = params.repository.full_name`; call `context.database.spaceContentBackingDao.listBackingsByRepoBranch(repoFullName, branch)`
   (exists ~line 136, currently uncalled).
3. For each affected backing, enqueue `SPACE_GIT_BACKING_UPDATE_JOB` (`"space:git-backing-update"`,
   `backend/src/jobs/SpaceGitBackingUpdateJobs.ts`) with `singletonKey: git-backing-update-<spaceId>` (matches `SpaceRouter.ts:1086–1093`).

**Job `kind` — likely NET-NEW work, not a clean reuse.** Existing kinds are only `["clone","switch"]`
(`common/src/types/Space.ts:289`), and both re-establish/reset the work branch. A source-branch push must re-pull + re-index
**without clobbering staged edits on the work branch**, which the existing kinds probably do not do safely. Plan for a **new
`"refresh"` (re-pull source + rebase work branch + re-index) kind** added to `GIT_BACKING_UPDATE_KINDS`
(`common/src/types/Space.ts`), the validator in `model/Space.ts:86–88`, and the job handler in `SpaceGitBackingUpdateJobs.ts`.
Only fall back to reusing `clone`/`switch` verbatim if review confirms one of them already does a non-destructive re-pull.
Estimate this as real job work, not a one-line enqueue.

### Stop git-backing webhooks reaching `/github` (+ back-compat)
- **Manifest** `backend/src/router/DevToolsRouter.ts` (lines 273–283): give `gitBackingManifest` its **own** `hook_attributes`
  (override, don't inherit `baseManifestFields`) pointing at the git-backing webhook endpoint, using the **separate dev SMEE
  channel**. ⚠️ This only affects **newly-created apps** (and dev). In prod `SMEE_API_URL` is empty → `hook_attributes.active=false`
  → the webhook URL is set manually on the App; the manifest change does **not** repoint an existing prod App. See the operator
  runbook below — that manual repoint is the real prod separation step.
- **Config** `backend/src/config/Config.ts`: add `SMEE_GIT_BACKING_API_URL: z.string().url().optional()` (parallel to
  `SMEE_API_URL`). Hard-code the `/api/webhooks/github-git-backing` path (consistent with the hard-coded vault path).
- **AppFactory** `backend/src/AppFactory.ts`: start a **second** SMEE client → `http://localhost:${backendPort}/api/webhooks/github-git-backing`
  when `SMEE_GIT_BACKING_API_URL` is set (extend `startSmeeClientIfConfigured`, ~lines 422–438 / call site ~874). No mount change
  (`/api/webhooks` already covers the sub-route).
- **Keep** the git-backing secret in `webhookSignatureMatchesAnyApp` (WebhookRouter.ts:99–114) and **keep** the defensive
  git-backing early-returns in `GithubIntegrationTypeBehavior.ts` (lines 377–391, 478–482) during the migration window — add
  comments cross-referencing the new endpoint + a follow-up ticket to remove them once installs are repointed.

### Operator runbook (migration) — REQUIRED for prod separation
This is the step that actually separates prod traffic (the code change does not, per the trade-off note above). The existing
git-backing App's webhook URL must be **manually repointed** to `https://<host>/api/webhooks/github-git-backing` in its GitHub
App settings. Until then deliveries keep hitting `/github` and are handled harmlessly by the retained git-backing secret +
early-returns. After repointing and confirming deliveries land on the new endpoint, a follow-up ticket can drop the retained
secret + early-returns.

---

## Creating the git-backing GitHub App (one-time setup / prerequisite)

This is the manual GitHub-side + env wiring the feature depends on. The code maps to `GIT_BACKING_GITHUB_APP_INFO`
([model/GitHubApp.ts:80](backend/src/model/GitHubApp.ts#L80)). Do this once per deployment.

**1. Create the App** — `https://github.com/organizations/<org>/settings/apps/new` (or `…/settings/apps/new` for a user).
"Where can this app be installed?" → **Any account** (customers install it on their own repos).

**2. Permissions (Repository):** must match what the writeback code calls.
| Permission | Level | Why |
|:--|:--|:--|
| Contents | Read and write | clone/read the repo + push the `jolli-<hex>` work branch |
| Pull requests | Read and write | open/update the PR (and the `jolli-managed` label) |
| Metadata | Read-only | required; list repos |

**3. Setup URL (post-installation):** `https://connect.<BASE_DOMAIN>/api/connect/github/callback`
- This is the **connect gateway** (gateway mode). The `state` carried on the install URL round-trips `appKind=gitBacking`, so the
  callback routes git-backing installs to the storage page (this plan's Req 1).
- "Redirect on update" → **on**. Leave OAuth "Callback URL" empty (the flow reads only `installation_id`, no OAuth `code`).

**4. Webhook URL:** `https://<host>/api/webhooks/github-git-backing` — the **new dedicated endpoint** from Req 3 (NOT the shared
`/api/webhooks/github`). Set a strong **Webhook secret**. Subscribe to events: **Push**, **Installation**,
**Installation repositories**, **Pull request**.
- Local dev: route this through the **separate SMEE channel** (`SMEE_GIT_BACKING_API_URL`) added in Req 3.

**5. Generate credentials & wire env:** from the App settings collect App ID, Client ID/secret, the Webhook secret, a generated
private key (`.pem`), slug, name, `html_url`. Set (via AWS SSM Parameter Store SecureString):
```bash
GIT_BACKING_GITHUB_APP_INFO='{"app_id":<id>,"slug":"…","client_id":"…","client_secret":"…","webhook_secret":"…","private_key":"-----BEGIN…\n…\n-----END…\n","name":"…","html_url":"https://github.com/apps/…"}'
GITHUB_CONNECT_ENCRYPTION_KEY=<base64 32-byte AES-256-GCM>   # connect state crypto
GITHUB_CONNECT_SIGNING_KEY=<HMAC-SHA256>
GITHUB_BACKED_SPACES_ENABLED=true
SMEE_GIT_BACKING_API_URL=<dev only: separate smee channel>
```
Schema is `GithubAppInfoJsonSchema` ([Config.ts:50](backend/src/config/Config.ts#L50)); every field is required and `private_key`
newlines must be `\n`-escaped in the JSON.

**6. Dev-tools manifest shortcut:** [DevToolsRouter.ts:273](backend/src/router/DevToolsRouter.ts#L273) already emits a
`<app>-writeback` manifest with the right permissions/events. After this plan it will also point `hook_attributes.url` at the
git-backing webhook endpoint, so newly-created apps via the manifest are pre-wired. Existing apps still need the manual webhook
repoint (see the migration runbook above).

---

## Critical files
- `backend/src/router/WebhookRouter.ts` — new endpoint + dispatcher (largest change)
- `backend/src/connect/providers/GitHubConnectProvider.ts` — gitBacking callback routing
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.tsx` — repo-list retry + callback-error toast
- `backend/src/router/DevToolsRouter.ts` — per-app `hook_attributes`
- `backend/src/AppFactory.ts` + `backend/src/config/Config.ts` — second SMEE channel
- `backend/src/events/GithubEvents.ts` — namespaced push event + new name-set
- `frontend/src/ui/spaces/settings/SpaceStorageSettings.content.ts` — i18n strings
- Reuse: `SpaceContentBackingDao.listBackingsByRepoBranch`, `SPACE_GIT_BACKING_UPDATE_JOB`, `verifyWebhookSignature`,
  `isDuplicateWebhookDelivery`/`releaseWebhookDelivery`, the registry→scheduler dispatch pattern.

## Out of scope (deferred to follow-up)
- `pull_request:closed` → `gitBackingPublish` status writeback.
- Removing the git-backing secret from `webhookSignatureMatchesAnyApp` and the early-returns (after migration completes).

---

## Verification
1. **Build/lint/tests:** the user runs `npm run all` themselves (do not run it). Follow `vite.config.ts` coverage thresholds.
2. **Webhook unit tests** (`backend/src/router/WebhookRouter.test.ts`): add a `describe("POST /github-git-backing")` — bad
   signature → 401; 503 when `getGitBackingGithubApp()` undefined (mock the model getter, as vault tests do); 400 on missing
   body; valid `push` → 200 and asserts `listBackingsByRepoBranch` called with derived repo+branch and the update job enqueued;
   duplicate delivery id → `duplicate`; unmapped installation → `installation_not_mapped`. Assert existing `/github` tests still
   pass with the git-backing secret retained.
3. **DevToolsRouter test:** assert `gitBackingManifest.hook_attributes.url !== docsSourceManifest.hook_attributes.url`.
4. **Connect provider test** (`ConnectRouter.test.ts` / provider tests): gitBacking + missing `afterCompletePath` → error redirect
   (not org-gated `/complete`); gitBacking + bogus installation → redirect to storage page with `gitBackingError`.
5. **FE test** (SpaceStorageSettings): `getGitBackingRepoOptions` rejects twice then resolves → dropdown eventually populates
   (fake timers); rejects all → `reposError` + Retry button; clicking re-invokes.
6. **Manual E2E** (gateway mode, real git-backing App): install on a test repo → lands on storage page → dropdown lists repos →
   bind a repo. Then push to the source branch → confirm the git-backing webhook hits `/api/webhooks/github-git-backing` (check
   the separate SMEE channel) and a `space:git-backing-update` job runs and re-indexes. Confirm a docs-source push still flows
   through `/api/webhooks/github` unaffected.

---

# 中文翻译

## 背景
我们要把 **git-backing GitHub App**（`GIT_BACKING_GITHUB_APP_INFO`）接通：客户在自己的 repo 上安装它，把某个 repo 绑定到 Space，
Jolli 就能读该 repo 并给它开 PR。JOLLI-1597 已经实现了大部分；部署跑在**多租户 gateway 模式**（`USE_GATEWAY=true`、
`BASE_DOMAIN=jolli-local.me`），所以安装回调走的是 **connect gateway**（`connect.<域名>/api/connect/github/callback`），
**不是**死代码 `/api/github/installation/callback`。

还剩三个缺口（范围已与用户确认）：
1. **需求1 — 加固安装→storage 路由。** 保留 connect gateway；让 git-backing 安装后稳定落到 Space→设置→Storage 页（按 `appKind` 路由）。
   docsSource 保持现有行为（→ `/settings/sources`）。
2. **需求2 — repo 列表可靠。** 保留现有 `Select` 下拉框，但要保证装完 app 后能可靠列出该 installation 的 repo（现在一遇瞬时错误就静默清空）。
3. **需求3 — 拆分 webhook 端点。** 新增 `/api/webhooks/github-git-backing`（仿 `/api/webhooks/github-vault`），**只验** git-backing
   app 的密钥，让 git-backing webhook 不再和 docs-source 的 `/api/webhooks/github` 共用端点。**范围：端点隔离 + `push`→重新索引。**
   PR-closed 发布状态暂缓。

**全程向后兼容规则**：处于迁移窗口期，已安装的 git-backing App 的 webhook 可能还指向老的 `/github` URL，所以**保留**
`webhookSignatureMatchesAnyApp` 里的 git-backing 密钥，并**保留** `GithubIntegrationTypeBehavior` 里防御性的 git-backing early-return，
等后续 ticket 再清理。

### 已明示的取舍（端点拆分）
需求3 里唯一**真正新增的功能**是 `push`→重新索引，而它**和端点拆分无关** —— 完全可以加在现有 `/github` 上，零迁移成本。端点拆分是
**用户主动选择**的（为了组织上的隔离），代价是下面的迁移窗口（生产环境手动改 webhook URL、保留双密钥 + early-return）。我们接受这个代价。
注意：**生产环境** `SMEE_API_URL` 为空，manifest 会把 `hook_attributes.active=false`，webhook URL 是在 App 上**手动配置**的 ——
所以 manifest + 第二个 SMEE 的代码改动只影响**开发环境和新建的 app**。**给已存在的生产 git-backing App 分流，是一个运维步骤（手动改它的
webhook URL），不是这次代码改动本身能完成的。**

## 需求1 — 加固安装→storage 路由
**`GitHubConnectProvider.ts` 的 `handleCallback`（119–239 行）**：gitBacking 快路径（161–178 行）只在 `afterCompletePath` 存在时触发；
否则 gitBacking 会掉进 docsSource 的 `/complete` 路径，而那条路是 org 权限门（`integrations.edit`），只有 space 权限的用户会 403。
- 改判断条件，让 **`appKind === "gitBacking"` 始终走 space 级快路径**。FE 永远会带 `afterCompletePath`，所以缺失即意味着畸形/伪造态 ——
  作**硬报错重定向**（`${returnTo}/?error=git_backing_no_target`），绝不再静默掉进 org 权限门路径。
- 保留 `findInstallationInGithubApp` 校验（162–174 行）。失败时若有 `afterCompletePath`，重定向回 **storage 页**并带
  `&gitBackingError=installation_not_found`，而不是把用户丢到租户根页配一个看不懂的错误。
- docsSource 分支（179–239 行）和 `handleComplete`（245 行起）完全不动。说明：`handleComplete` 今天**确实**会处理 gitBacking（260 行
  `resolveAppByKind`，通过 `upsertInstallationContainer` 写 `github_installations` 行 + registry 映射）。强制 gitBacking 始终走快路径后，
  这条 gitBacking 经 `/complete` 的分支会**从回调侧变得不可达** —— 这没问题：没有任何 FE 流程会让 gitBacking 不带 `afterCompletePath`
  （已核实：唯一 `appKind="gitBacking"` 的渲染点是 storage 页，始终带 space + path）。保留该分支（无害的向后兼容），**不要删**。若将来新增
  org 级 git-backing 连接，它必须带 `afterCompletePath` 或走另一个入口。

**`SpaceStorageSettings.tsx` 的 query 参数 effect（264–301 行）**：扩展它，在读 `gitBackingInstallationId` 的同时也读
`gitBackingError`，用现有的 `window.history.replaceState` 把它从 URL 里抹掉，并 `toast.error` 一个映射后的提示，让回调侧失败在 storage 页可见。

## 需求2 — repo 列表可靠（保留 `Select` UI）
**`SpaceStorageSettings.tsx` 的 `refreshRepos`（165–191 行）**：现在任何错误都会 `repoOptions=[]; reposLoaded=true` → 空下拉框、无重试、无反馈。
- 加一个 `reposError` 状态（或 `"idle"|"loading"|"loaded"|"error"` 枚举）；现有 `repoOptions`/`reposLoaded` 仍给 Select 用。
- 给 `refreshRepos` 加**有界重试**（最多 3 次，退避约 500ms/1500ms），每次都用 `isMountedRef.current` 守卫。
- **防并发**：初次加载、装完后路径、`visibilitychange` 都会调 `refreshRepos`，加上重试退避后窗口更宽。加一个 in-flight ref，让第二次调用变成
  no-op（或取消前一次），避免两次交错运行互相覆盖状态/重复弹 toast。
- 加 `{ surfaceError?: boolean }` 选项。只有显式的**装完后/初次加载**调用才弹 `toast.error`；`visibilitychange` 触发的常规刷新保持安静。
- 最终失败时在 Select 旁渲染一个轻量的 **"Retry"** 文字按钮，调用 `refreshRepos({ surfaceError: true })`。
- 装完后的 effect（280–301 行）在 `connectGitBackingInstallation` 之后已经调 `loadDataRef.current()`，确保这条路用 `surfaceError:true` 触发刷新。
- 可把重试循环抽成一个易测的小 helper。

**`SpaceStorageSettings.content.ts`（intlayer，中英对照）**：新增 `reposLoadFailed`、`reposRetry`、`connectCallbackFailed`。把内部错误码
（如 `installation_not_found`）映射到通用的 `connectCallbackFailed` 文案 —— 不要暴露错误码。

## 需求3 — 拆分 webhook 端点 `/api/webhooks/github-git-backing`（+ push→重新索引）
**`WebhookRouter.ts` 新增 `POST /github-git-backing`**，仿 `/github-vault`（232–310 行）：
- **只**用 `getGitBackingGithubApp()?.webhookSecret` 通过现有 `verifyWebhookSignature` 验签。app 未配置 → 503 `git_backing_disabled`；
  无 `rawBody` → 400；验签失败 → 401。**不要**调 `webhookSignatureMatchesAnyApp`。
- 把 `deliveryId` 提到 `try` 外；复用 `isDuplicateWebhookDelivery`/`releaseWebhookDelivery`（共享存储没问题 —— delivery id 全局唯一）。
- **dispatcher 没有干净的租户 DB 上下文** —— 它只通过 registry resolve 租户、往租户 emitter 上 emit；所有 DB 工作（`listBackingsByRepoBranch`）
  发生在**job 消费方**里，消费方跑在租户上下文（`context.database`）。这与 docs-source 完全一致（`dispatchWebhook` emit 原始 payload →
  一个 `triggerEvents` job 干活）。**复用，别复制**：参数化现有 `dispatchWebhook`（传入事件名集合 + 事件名映射器），别把它那 ~45 行抄一遍。
  git-backing 的 dispatcher 与 docs-source 只差两点：(a) 单密钥验签、(b) emit 哪些事件名。
- 事件路由（**dispatcher emit 什么**，原始 payload，由 `GIT_BACKING_WEBHOOK_EVENT_NAMES` 把关）：
  - `installation` / `installation_repositories`：**仅记日志 + ACK**，不 emit（目前没有 git-backing 消费方；per-space 状态存在 `space_content_backings`）。
  - `push`：先去重（见下），再通过 registry resolve 租户并 **emit `github:git-backing:push`**（带原始 payload），然后 ACK 200。
    **所有 push 解析 + 重新索引都在消费方里做**，不在这里。
  - `pull_request`：仅 ACK/记日志（发布状态暂缓）。
- **去重顺序 / 与 vault 的区别**：不同于 `/github-vault`（它不去重），本端点在 **emit 前**用 `isDuplicateWebhookDelivery` 去重，因为消费方会入队
  真实的重新索引工作，绝不能因重复投递而重复 reindex。顺序：去重检查 → emit → ACK；ACK 前若 5xx，`releaseWebhookDelivery` 让 GitHub 重投被重新处理
  （同 `/github` 201–203 行）。

**事件 — `GithubEvents.ts`**：新增 `github:git-backing:push`（dispatcher 发出、新消费方消费）和**新集合** `GIT_BACKING_WEBHOOK_EVENT_NAMES`。
**不要**把它加进 `GITHUB_WEBHOOK_EVENT_NAMES`（那个集合管控共享的 `/github` 端点和 docs-source 工作流触发器；`GitHubEventsTrigger` 消费的是
未命名空间的 `github:push`）。隔离开能防止两个 app 重新耦合。

**push→重新索引消费方 —— 新建 `triggerEvents` job（跑在租户上下文）**：在 docs-source git-push job 旁（`JobsToJrnAdapter.ts` /
`KnowledgeGraphJobs.ts`）新增一个 `triggerEvents([GITHUB_GIT_BACKING_PUSH])` 的 job。handler 收到 `(params, context)`，`params` 是原始 push
payload，`context.database` 是**租户 DAO 集合**（已核实模式：`handleGitPush`，`JobsToJrnAdapter.ts:692`）。handler 里：
1. **守卫 ref**：仅当 `params.ref` 以 `refs/heads/` 开头才继续（去前缀得分支）；**忽略 tag push**（`refs/tags/...`）和删分支（`params.deleted === true`）。
2. `repoFullName = params.repository.full_name`；调 `context.database.spaceContentBackingDao.listBackingsByRepoBranch(repoFullName, branch)`（~136 行，目前无调用方）。
3. 对每个受影响的 backing，入队 `SPACE_GIT_BACKING_UPDATE_JOB`（`"space:git-backing-update"`），`singletonKey: git-backing-update-<spaceId>`。

**job 的 `kind` —— 很可能是净新工作，不是干净的复用。** 现有 kind 只有 `["clone","switch"]`，两者都会重建/重置 work branch。
源分支的 push 必须**重新拉取 + 重新索引，且不冲掉 work branch 上的暂存编辑**，现有 kind 大概做不到。计划新增一个 **`"refresh"` kind**
（重新拉源 + rebase work branch + 重新索引），改 `GIT_BACKING_UPDATE_KINDS`（`common/src/types/Space.ts`）、`model/Space.ts:86–88` 的校验、
以及 `SpaceGitBackingUpdateJobs.ts` 的 handler。只有 review 确认 `clone`/`switch` 之一本就做非破坏性重拉时，才退回直接复用。按真实 job 工作量估算。

**阻止 git-backing webhook 到达 `/github`（+ 向后兼容）**：
- **Manifest** `DevToolsRouter.ts`（273–283 行）：给 `gitBackingManifest` **自己的** `hook_attributes`（覆盖，不继承 `baseManifestFields`），
  指向 git-backing webhook 端点，用**独立的开发 SMEE 通道**。⚠️ 这只影响**新建 app**（和开发环境）。生产环境 `SMEE_API_URL` 为空 →
  `hook_attributes.active=false` → webhook URL 在 App 上手动配，manifest 改动**不会**给已存在的生产 App 改向。见下方运维手册 —— 那个手动改向才是真正的生产分流步骤。
- **Config** `Config.ts`：新增 `SMEE_GIT_BACKING_API_URL: z.string().url().optional()`（与 `SMEE_API_URL` 并列）。`/api/webhooks/github-git-backing`
  路径硬编码（和硬编码的 vault 路径保持一致）。
- **AppFactory** `AppFactory.ts`：当 `SMEE_GIT_BACKING_API_URL` 配置时，启动**第二个** SMEE client →
  `http://localhost:${backendPort}/api/webhooks/github-git-backing`（扩展 `startSmeeClientIfConfigured`，约 422–438 行 / 调用点约 874 行）。
  挂载点不用改（`/api/webhooks` 已覆盖子路由）。
- **保留** `webhookSignatureMatchesAnyApp`（99–114 行）里的 git-backing 密钥，**保留** `GithubIntegrationTypeBehavior.ts`（377–391、478–482 行）
  防御性 early-return，迁移窗口期用 —— 加注释交叉引用新端点 + 后续清理 ticket。

**运维手册（迁移）—— 生产分流必需**：这一步才真正分流生产流量（代码改动本身做不到，见上方取舍）。已存在的 git-backing App 的 webhook URL 必须
**手动改向** `https://<host>/api/webhooks/github-git-backing`。在此之前，投递继续打到 `/github`，由保留的密钥 + early-return 无害处理。改向并确认
新端点收到投递后，后续 ticket 可删掉保留的密钥 + early-return。

## 关键文件
- `WebhookRouter.ts` —— 新端点 + dispatcher（改动最大）
- `GitHubConnectProvider.ts` —— gitBacking 回调路由
- `SpaceStorageSettings.tsx` —— repo 列表重试 + 回调错误 toast
- `DevToolsRouter.ts` —— 每个 app 独立的 `hook_attributes`
- `AppFactory.ts` + `Config.ts` —— 第二个 SMEE 通道
- `GithubEvents.ts` —— 命名空间化 push 事件 + 新集合
- `SpaceStorageSettings.content.ts` —— i18n 文案
- 复用：`SpaceContentBackingDao.listBackingsByRepoBranch`、`SPACE_GIT_BACKING_UPDATE_JOB`、`verifyWebhookSignature`、
  `isDuplicateWebhookDelivery`/`releaseWebhookDelivery`、registry→scheduler 分发模式

## 不在本次范围（后续 ticket）
- `pull_request:closed` → `gitBackingPublish` 状态回写。
- 迁移完成后，删除 `webhookSignatureMatchesAnyApp` 里的 git-backing 密钥和 early-return。

## 验证
1. **构建/lint/测试**：由用户自己跑 `npm run all`（我不跑）。遵守 `vite.config.ts` 覆盖率阈值。
2. **Webhook 单测**（`WebhookRouter.test.ts`）：新增 `describe("POST /github-git-backing")` —— 错误签名 → 401；`getGitBackingGithubApp()`
   未配置 → 503（像 vault 测试那样 mock model getter）；无 body → 400；合法 `push` → 200 且断言 `listBackingsByRepoBranch` 用正确的
   repo+branch 调用、且 update job 入队；重复 delivery id → `duplicate`；未映射 installation → `installation_not_mapped`。同时断言现有
   `/github` 测试在保留 git-backing 密钥后仍通过。
3. **DevToolsRouter 测试**：断言 `gitBackingManifest.hook_attributes.url !== docsSourceManifest.hook_attributes.url`。
4. **Connect provider 测试**：gitBacking 缺 `afterCompletePath` → 报错重定向（不进 org 权限门 `/complete`）；gitBacking + 伪造 installation
   → 带 `gitBackingError` 重定向回 storage 页。
5. **FE 测试**（SpaceStorageSettings）：`getGitBackingRepoOptions` 连拒两次再成功 → 下拉框最终填充（fake timers）；全部拒绝 → 渲染
   `reposError` + Retry 按钮；点击会重新调用。
6. **手动 E2E**（gateway 模式、真实 git-backing App）：在测试 repo 上安装 → 落到 storage 页 → 下拉框列出 repo → 绑定一个 repo。然后向源分支 push
   → 确认 git-backing webhook 打到 `/api/webhooks/github-git-backing`（查独立 SMEE 通道）、且 `space:git-backing-update` job 运行并重新索引。
   确认 docs-source 的 push 仍走 `/api/webhooks/github` 不受影响。

## 创建 git-backing GitHub App（一次性配置 / 前置条件）
这是该功能依赖的 GitHub 侧手动操作 + 环境变量接线，对应代码里的 `GIT_BACKING_GITHUB_APP_INFO`（[model/GitHubApp.ts:80](backend/src/model/GitHubApp.ts#L80)）。每个部署做一次。

**1. 创建 App** —— `https://github.com/organizations/<org>/settings/apps/new`（或用户级 `…/settings/apps/new`）。
"Where can this app be installed?" → **Any account**（客户在自己的 repo 上安装）。

**2. 权限（Repository）**：必须和写回代码调用的一致。
| 权限 | 级别 | 用途 |
|:--|:--|:--|
| Contents | Read and write | clone/读 repo + push `jolli-<hex>` work branch |
| Pull requests | Read and write | 开/更新 PR（含 `jolli-managed` label） |
| Metadata | Read-only | 必需；列 repo |

**3. Setup URL（安装后）**：`https://connect.<BASE_DOMAIN>/api/connect/github/callback`
- 这是 **connect gateway**（gateway 模式）。安装 URL 上带的 `state` 会回传 `appKind=gitBacking`，所以回调会把 git-backing 安装路由到 storage 页（本计划需求1）。
- "Redirect on update" → **开**。OAuth 的 "Callback URL" 留空（流程只读 `installation_id`，不用 OAuth `code`）。

**4. Webhook URL**：`https://<host>/api/webhooks/github-git-backing` —— 需求3 新增的**独立端点**（**不是**共享的 `/api/webhooks/github`）。
设一个强 **Webhook secret**。订阅事件：**Push**、**Installation**、**Installation repositories**、**Pull request**。
- 本地开发：通过需求3 新增的**独立 SMEE 通道**（`SMEE_GIT_BACKING_API_URL`）转发。

**5. 生成凭证并接环境变量**：从 App 设置页收集 App ID、Client ID/secret、Webhook secret、生成的私钥（`.pem`）、slug、name、`html_url`。
通过 AWS SSM Parameter Store SecureString 配置：
```bash
GIT_BACKING_GITHUB_APP_INFO='{"app_id":<id>,"slug":"…","client_id":"…","client_secret":"…","webhook_secret":"…","private_key":"-----BEGIN…\n…\n-----END…\n","name":"…","html_url":"https://github.com/apps/…"}'
GITHUB_CONNECT_ENCRYPTION_KEY=<base64 32 字节 AES-256-GCM>   # connect state 加密
GITHUB_CONNECT_SIGNING_KEY=<HMAC-SHA256>
GITHUB_BACKED_SPACES_ENABLED=true
SMEE_GIT_BACKING_API_URL=<仅开发：独立 smee 通道>
```
schema 是 `GithubAppInfoJsonSchema`（[Config.ts:50](backend/src/config/Config.ts#L50)）；每个字段都必填，JSON 里 `private_key` 的换行要 `\n` 转义。

**6. Dev-tools manifest 捷径**：[DevToolsRouter.ts:273](backend/src/router/DevToolsRouter.ts#L273) 已经会输出一个权限/事件正确的 `<app>-writeback` manifest。
本计划后它的 `hook_attributes.url` 也会指向 git-backing webhook 端点，所以通过 manifest 新建的 app 是预接好的。已存在的 app 仍需手动改向 webhook（见上方迁移手册）。