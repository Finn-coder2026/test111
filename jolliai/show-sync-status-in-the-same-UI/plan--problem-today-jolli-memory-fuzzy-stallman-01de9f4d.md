---
type: plan
slug: problem-today-jolli-memory-fuzzy-stallman-01de9f4d
---

# Unify "Jolli Memory is busy" UI into the Branch-tab toolbar

## Context

Jolli Memory currently has **three** "busy" surfaces:

- **Bottom-right toast** (`vscode.window.withProgress`, `ProgressLocation.Notification`) for manual LLM calls: commit message, squash message, regenerate.
- **Bottom-left status bar** (`StatusBarManager.setSyncState`) for the Personal Space sync round.
- **Top-left, inside the Jolli Memory sidebar's Branch-tab toolbar** — `"AI summary in progress…"` with a spinner, driven by [`StatusStore.setWorkerBusy`](vscode/src/stores/StatusStore.ts#L94) → `worker:busy` webview message ([`SidebarWebviewProvider.ts:810-815`](vscode/src/views/SidebarWebviewProvider.ts#L810-L815)) → render in [`SidebarScriptBuilder.ts:407-409`](vscode/src/views/SidebarScriptBuilder.ts#L407-L409). This fires when the post-commit `QueueWorker` holds `.jolli/jollimemory/worker.lock`.

The user has to check three places. The sidebar's Branch-tab toolbar is the natural home for *all* "Jolli is doing something" signals: it lives inside the product's own view, already shows the canonical background activity, and supports a richer label than the status bar.

Goal: one indicator on the Branch-tab toolbar that surfaces every in-flight activity (post-commit worker, manual commit/squash LLM calls, regenerate, sync rounds).

## Approach

Promote the existing `workerBusy` boolean on [`StatusStore`](vscode/src/stores/StatusStore.ts) to an **activity registry** with labels. Keep the existing `setWorkerBusy(busy)` shape for back-compat (it becomes sugar for `pushActivity("worker", "AI summary in progress…")` / pop). Route the three `withProgress(Notification)` sites and the sync orchestrator through the same registry. The Branch-tab toolbar renders the most-recently-pushed label; if none, idle.

### State model

```ts
// in StatusStore
type ActivityKind = "worker" | "commit" | "squash" | "regenerate" | "sync";
interface Activity { readonly kind: ActivityKind; readonly label: string }

pushActivity(kind: ActivityKind, label: string): vscode.Disposable
runActivity<T>(kind, label, fn: () => Thenable<T>): Thenable<T>
```

Snapshot grows `activities: readonly Activity[]` (ordered by push). `workerBusy` stays on the snapshot as a derived `activities.some(a => a.kind === "worker")` so existing consumers (sidebar `worker:busy` channel, tests) do not break.

### Webview wire

Extend [`SidebarMessages.ts`](vscode/src/views/SidebarMessages.ts#L587) with `{ type: "activity:state"; activities: { kind; label }[] }`. Keep emitting `worker:busy` for the old code path until the script switches over.

[`SidebarWebviewProvider.ts`](vscode/src/views/SidebarWebviewProvider.ts#L810) pushes both messages when the StatusStore snapshot changes.

[`SidebarScriptBuilder.ts:397-414`](vscode/src/views/SidebarScriptBuilder.ts#L397-L414): rename the existing `toolbar-worker-status` div to `toolbar-activity-status`, drive its visibility off the activities array, and use the most-recently-pushed activity's `label` as the text. CSS class names in [`SidebarCssBuilder.ts:295`](vscode/src/views/SidebarCssBuilder.ts#L295) updated to match.

### LLM call sites

Inject `statusStore` into `CommitCommand`, `SquashCommand`, `SummaryWebviewPanel` (the StatusStore is already constructed in [`Extension.ts`](vscode/src/Extension.ts)).

- **[`CommitCommand.ts:144-151`](vscode/src/commands/CommitCommand.ts#L144-L151)** — drop `withProgress`; wrap with `statusStore.runActivity("commit", "Generating commit message…", () => bridge.generateCommitMessage())`.
- **[`SquashCommand.ts:107-114`](vscode/src/commands/SquashCommand.ts#L107-L114)** — same with `"squash"` / `"Generating squash message…"`.
- **[`SummaryWebviewPanel.ts:1872-1921`](vscode/src/views/SummaryWebviewPanel.ts#L1872-L1921)** — keep `withProgress(Notification, cancellable: true)` (the cancel button is the whole point of this UX), but additionally `const d = statusStore.pushActivity("regenerate", "Regenerating summary…")` at the top and `d.dispose()` in a `finally` so the sidebar reflects it too.

### Sync surface — granular step labels

The sidebar toolbar shows **per-phase** sync progress (the status bar stays coarse — `$(sync~spin) Syncing…` / `Synced` / failure). The engine already runs in well-defined phases ([`SyncEngine.ts:339-…`](cli/src/sync/SyncEngine.ts#L339)) but doesn't expose them; today the only mid-round signal is `onMintRetry` for `vault_locked` waits.

Add an `onPhase?: (phase: SyncPhase) => void` callback to `SyncEngineOpts` ([`cli/src/sync/SyncTypes.ts`](cli/src/sync/SyncTypes.ts)). Only include phases that are **slow** (user-perceived wait) or **failure-prone** (the user benefits from knowing where it broke). Fast and reliable steps — credential mint, `git --version`, symlink sweep, `git add`, `git commit` — are not in the union; the previous label stays visible while they run. Quick passes through a slow phase (e.g. an empty fetch) are fine: the label flashes and moves on.

```ts
type SyncPhase =
  | "downloading"      // first-bind clone OR incremental fetch — both feel the same to the user
  | "merging"          // autoReconcile + pullRebase
  | "resolving"        // ConflictResolver only (rarely fires; surfaced when it does)
  | "uploading"        // notify-push (first-bind migration push collapses into this label too)
  | "waiting";         // vault_locked backoff (the existing onMintRetry signal)
```

`SyncEngine.doRound` calls `opts.onPhase?.("…")` once at the entry of each of these phases. Multiple distinct engine steps may map to the same phase (`autoReconcile` and `pullRebase` both → `"merging"`; first-bind migration push and steady-state push both → `"uploading"`). Best-effort: errors thrown by the callback are swallowed, matching `onStateChange`'s existing pattern at [SyncEngine.ts:1519](cli/src/sync/SyncEngine.ts#L1519).

`StatusOrchestrator` ([vscode/src/services/sync/StatusOrchestrator.ts](vscode/src/services/sync/StatusOrchestrator.ts)) maps each phase to a conversational label and relabels the sync activity. Labels stay short, avoid git jargon, and read like product copy rather than ops:

```ts
const PHASE_LABELS: Record<SyncPhase, string> = {
  downloading: "Getting latest memories…",
  merging:     "Bringing it together…",
  resolving:   "Sorting out conflicts…",
  uploading:   "Sharing your changes…",
  waiting:     "Another device is syncing — waiting…",
};
```

Initial activity label (between `pushActivity` at round start and the first `onPhase`) is the plain `"Syncing memory bank…"`. `vault_locked` `selfLocked: true` swaps `waiting` for `"Finishing previous sync…"` (avoids the misleading "another device" copy when the orchestrator knows it's our own lock).

#### On failure: stick the phase that broke

The orchestrator remembers the **most recent phase** the engine emitted during the round. When `engine.runRound` returns a terminal failure (or throws), it does **not** simply dispose the sync activity — instead it relabels to a sticky error message naming that phase and switches the toolbar widget into an error visual (red leading icon, `codicon-error`, retry affordance):

```ts
const FAILURE_LABELS: Record<SyncPhase | "starting", string> = {
  starting:    "Couldn't start sync",
  downloading: "Couldn't fetch latest memories",
  merging:     "Couldn't merge changes",
  resolving:   "Couldn't resolve conflicts",
  uploading:   "Couldn't share your changes",
  waiting:     "Personal Space is still locked",
};
```

Activity entries gain a `severity: "info" | "error"` field; the sidebar renderer ([`SidebarScriptBuilder.ts`](vscode/src/views/SidebarScriptBuilder.ts)) picks `codicon-loading codicon-modifier-spin` vs `codicon-error` (no spin, error color from `--vscode-errorForeground`) accordingly. Tooltip carries the engine's `lastError.message` for diagnosis. The error activity is **dispose-on-next-success**: it survives across the orchestrator's idle period so the user sees "Couldn't share your changes" until either (a) the user clicks the toolbar's `sync-now` action and the next round succeeds, or (b) the next scheduled round succeeds.

This is symmetric with the status bar's terminal-failure visual (which already names broad categories like "Sync failed" / "Personal Space busy" / "Memory Bank folder invalid"), but more specific — the toolbar tells the user **which phase** broke, not just that something did.

The same model covers `vault_locked` with a non-empty `nextRetryInMs`: while the engine is in the retry loop the toolbar shows `waiting` (info, spinner). Only when retries exhaust and the orchestrator marks the round failed do we flip to the `error` severity with `"Personal Space is still locked"`.

Implementation: at round start, `pushActivity("sync", "Starting sync…")` returns a disposer + a relabel handle. `StatusStore.pushActivity` returns `{ dispose, relabel(newLabel) }` so the orchestrator can call `relabel(PHASE_LABELS[phase])` from `onPhase` without churning the activity stack. `vault_locked` `onMintRetry` events also relabel (`Personal Space busy — retrying in 30s…`). The status bar continues to receive the coarse `setSyncState` call exactly as today.

Net: idle → empty; in-flight → the toolbar reads like a transcript ("Fetching memory bank… → Reconciling with remote… → Pushing to Personal Space…"); terminal failures still show on both surfaces.

### Why not move sync entirely into the sidebar and delete `StatusBarManager`?

The status bar is the only surface visible when the sidebar is collapsed (which is the default for users not actively triaging Jolli). Removing it would regress error visibility for `Sync failed` / `Personal Space busy`. Keeping the status bar for *terminal* states while the sidebar owns *in-flight* states is the minimal change that meets the goal.

### Out of scope

- No removal or restyling of `StatusBarManager`.
- No cancellation from the toolbar (regenerate keeps its toast for cancel).
- No queueing/priority logic beyond "most recently pushed wins" — concurrent triggers are rare and that rule is fine.

## Critical files

- [vscode/src/stores/StatusStore.ts](vscode/src/stores/StatusStore.ts) — add `activities` + `pushActivity` / `runActivity`; keep `setWorkerBusy` as sugar
- [vscode/src/views/SidebarMessages.ts](vscode/src/views/SidebarMessages.ts) — new `activity:state` message
- [vscode/src/views/SidebarWebviewProvider.ts](vscode/src/views/SidebarWebviewProvider.ts) — push `activity:state` on snapshot change
- [vscode/src/views/SidebarScriptBuilder.ts](vscode/src/views/SidebarScriptBuilder.ts) — render most-recent activity label; rename class to `toolbar-activity-status`
- [vscode/src/views/SidebarCssBuilder.ts](vscode/src/views/SidebarCssBuilder.ts) — rename class
- [vscode/src/commands/CommitCommand.ts](vscode/src/commands/CommitCommand.ts), [SquashCommand.ts](vscode/src/commands/SquashCommand.ts) — `runActivity` replacement
- [vscode/src/views/SummaryWebviewPanel.ts](vscode/src/views/SummaryWebviewPanel.ts) — `pushActivity` alongside the existing toast
- [vscode/src/services/sync/StatusOrchestrator.ts](vscode/src/services/sync/StatusOrchestrator.ts) — `pushActivity("sync", …)` around the round
- [vscode/src/Extension.ts](vscode/src/Extension.ts) — wire `statusStore` into the new constructors
- Tests: [`StatusStore.test.ts`](vscode/src/stores/StatusStore.test.ts), [`CommitCommand.test.ts`](vscode/src/commands/CommitCommand.test.ts), [`SquashCommand.test.ts`](vscode/src/commands/SquashCommand.test.ts), [`SummaryWebviewPanel.test.ts`](vscode/src/views/SummaryWebviewPanel.test.ts), [`SidebarScriptBuilder.test.ts`](vscode/src/views/SidebarScriptBuilder.test.ts) — coverage for stack ordering, dispose-on-throw, label rendering

## Verification

1. `npm run all` — green, vscode tests cover the new branches; CLI floor (97%) is unaffected (no CLI changes).
2. `cd vscode && npm run deploy` → reload window. Sidebar open on Branch tab:
   - Run `Jolli Memory: Commit` → Branch toolbar shows spinner + `Generating commit message…`; no bottom-right toast; idle returns after QuickPick opens.
   - Squash → same with squash label.
   - Make a real `git commit` from the terminal → after a moment the toolbar shows `AI summary in progress…` (post-commit worker), then clears.
   - Force a sync round via `Jolli Memory: Sync Now` → toolbar shows `Syncing memory bank…`; status bar still ticks through `Syncing…` → `Jolli Memory`.
3. Overlap: trigger a commit while a sync round is mid-flight → toolbar shows the most recent label (commit); when commit resolves and sync is still running, toolbar reverts to the sync label; final idle when both clear.
4. Regenerate from the summary webview → both the bottom-right toast (with cancel) AND the toolbar reflect `Regenerating summary…`; both clear together.
5. Failure / cancel paths drain the activity in `finally` so the toolbar does not stick.

---

# 中文版

## 背景

Jolli Memory 当前有**三个**"忙碌中"提示位置：

- **右下角 Toast**（`vscode.window.withProgress`，`ProgressLocation.Notification`），用于手动触发的 LLM 调用：commit 消息、squash 消息、regenerate。
- **左下角状态栏**（`StatusBarManager.setSyncState`），用于 Personal Space 同步轮次。
- **左上角，Jolli Memory 侧边栏 Branch 标签页工具栏内** —— `"AI summary in progress…"` + spinner，由 [`StatusStore.setWorkerBusy`](vscode/src/stores/StatusStore.ts#L94) → `worker:busy` webview 消息（[`SidebarWebviewProvider.ts:810-815`](vscode/src/views/SidebarWebviewProvider.ts#L810-L815)） → 渲染于 [`SidebarScriptBuilder.ts:407-409`](vscode/src/views/SidebarScriptBuilder.ts#L407-L409)。当 post-commit `QueueWorker` 持有 `.jolli/jollimemory/worker.lock` 时触发。

用户需要看三个地方。侧边栏 Branch 工具栏天然适合作为"所有 Jolli 活动"的统一入口：它就在产品自家视图里、已展示规范的后台活动、并能容纳比状态栏更长的 label。

目标：Branch 工具栏上的一个指示器，覆盖所有进行中活动（post-commit worker、手动 commit/squash 的 LLM 调用、regenerate、sync 轮次）。

## 方案

把 [`StatusStore`](vscode/src/stores/StatusStore.ts) 上现有的 `workerBusy` 布尔位升级为**活动注册表**（带 label）。保留现有 `setWorkerBusy(busy)` 形态以兼容旧代码（内部变成 `pushActivity("worker", "AI summary in progress…")` / pop 的语法糖）。三个 `withProgress(Notification)` 调用点与同步编排器都通过同一注册表上报。Branch 工具栏渲染最近 push 的 label；为空则空闲。

### 状态模型

```ts
// StatusStore 中
type ActivityKind = "worker" | "commit" | "squash" | "regenerate" | "sync";
interface Activity { readonly kind: ActivityKind; readonly label: string }

pushActivity(kind: ActivityKind, label: string): vscode.Disposable
runActivity<T>(kind, label, fn: () => Thenable<T>): Thenable<T>
```

Snapshot 增加 `activities: readonly Activity[]`（按 push 顺序）。`workerBusy` 仍在 snapshot 上，但派生自 `activities.some(a => a.kind === "worker")`，现有消费者（侧边栏 `worker:busy` 通道、测试）不需要改。

### Webview 通道

[`SidebarMessages.ts`](vscode/src/views/SidebarMessages.ts#L587) 增加 `{ type: "activity:state"; activities: { kind; label }[] }`。在 script 完全切过去前，旧的 `worker:busy` 继续发送。

[`SidebarWebviewProvider.ts`](vscode/src/views/SidebarWebviewProvider.ts#L810) 在 StatusStore snapshot 变化时同时推送这两个消息。

[`SidebarScriptBuilder.ts:397-414`](vscode/src/views/SidebarScriptBuilder.ts#L397-L414)：将 `toolbar-worker-status` 重命名为 `toolbar-activity-status`，可见性以活动数组为准，文本取最近 push 的 activity 的 `label`。[`SidebarCssBuilder.ts:295`](vscode/src/views/SidebarCssBuilder.ts#L295) 中的 CSS 类名同步重命名。

### LLM 调用点

把 `statusStore` 注入 `CommitCommand`、`SquashCommand`、`SummaryWebviewPanel`（[`Extension.ts`](vscode/src/Extension.ts) 已构造 StatusStore）。

- **[`CommitCommand.ts:144-151`](vscode/src/commands/CommitCommand.ts#L144-L151)** —— 去掉 `withProgress`，改为 `statusStore.runActivity("commit", "Generating commit message…", () => bridge.generateCommitMessage())`。
- **[`SquashCommand.ts:107-114`](vscode/src/commands/SquashCommand.ts#L107-L114)** —— 同上，换 `"squash"` / `"Generating squash message…"`。
- **[`SummaryWebviewPanel.ts:1872-1921`](vscode/src/views/SummaryWebviewPanel.ts#L1872-L1921)** —— 保留 `withProgress(Notification, cancellable: true)`（取消按钮是这个 UX 的核心），但额外 `const d = statusStore.pushActivity("regenerate", "Regenerating summary…")` 并在 `finally` 中 `d.dispose()`，让侧边栏同步反映。

### 同步指示 —— 分阶段 label

侧边栏工具栏显示**每个阶段**的 sync 进度（状态栏保持粗粒度：`$(sync~spin) Syncing…` / `Synced` / 失败）。引擎已经按清晰的阶段运行（[`SyncEngine.ts:339-…`](cli/src/sync/SyncEngine.ts#L339)），但目前不对外暴露；当前唯一的轮次中间信号是 `vault_locked` 等待时的 `onMintRetry`。

在 `SyncEngineOpts`（[`cli/src/sync/SyncTypes.ts`](cli/src/sync/SyncTypes.ts)）增加 `onPhase?: (phase: SyncPhase) => void` 回调。只纳入**慢**（用户感知到等待）或**易失败**（用户需要知道卡在哪一步）的阶段。**快且可靠**的步骤 —— 凭证 mint、`git --version`、软链接扫描、`git add`、`git commit` —— 不在联合内；它们运行期间保留上一个 label。快速穿过一个慢阶段（例如空 fetch）也没关系：label 一闪而过。

```ts
type SyncPhase =
  | "downloading"      // 首次绑定 clone 或增量 fetch —— 用户体感一样
  | "merging"          // autoReconcile + pullRebase
  | "resolving"        // 仅 ConflictResolver（很少触发；触发就要让用户看到）
  | "uploading"        // notify-push（首次绑定迁移 push 也并入这个 label）
  | "waiting";         // vault_locked 退避（已有的 onMintRetry 信号）
```

`SyncEngine.doRound` 在以上每个阶段入口调用一次 `opts.onPhase?.("…")`。引擎内多个步骤可以映射到同一阶段（`autoReconcile` 与 `pullRebase` 都 → `"merging"`；首次绑定迁移 push 与稳态 push 都 → `"uploading"`）。回调是 best-effort（抛错吞掉，沿用 [`SyncEngine.ts:1519`](cli/src/sync/SyncEngine.ts#L1519) `onStateChange` 现有模式）。

`StatusOrchestrator`（[vscode/src/services/sync/StatusOrchestrator.ts](vscode/src/services/sync/StatusOrchestrator.ts)）把每个阶段映射成口语化 label，并 relabel sync activity。Label 简短、避免 git 术语、读起来像产品文案而不是运维日志：

```ts
const PHASE_LABELS: Record<SyncPhase, string> = {
  downloading: "Getting latest memories…",
  merging:     "Bringing it together…",
  resolving:   "Sorting out conflicts…",
  uploading:   "Sharing your changes…",
  waiting:     "Another device is syncing — waiting…",
};
```

轮次开始 `pushActivity` 到第一次 `onPhase` 之间的初始 label 是朴素的 `"Syncing memory bank…"`。`vault_locked` 的 `selfLocked: true` 把 `waiting` 换成 `"Finishing previous sync…"`（编排器明确知道是自家锁时，避免误导的"另一台设备"文案）。

#### 失败时：把失败的阶段钉住显示

编排器记住引擎在本轮**最近一次**发出的 phase。当 `engine.runRound` 返回终态失败（或抛错）时，**不**简单 dispose 掉 sync activity —— 而是 relabel 为一条带阶段名的"粘性"错误消息，并把工具栏挂件切到错误视觉（红色前导图标 `codicon-error`、可重试 affordance）：

```ts
const FAILURE_LABELS: Record<SyncPhase | "starting", string> = {
  starting:    "Couldn't start sync",
  downloading: "Couldn't fetch latest memories",
  merging:     "Couldn't merge changes",
  resolving:   "Couldn't resolve conflicts",
  uploading:   "Couldn't share your changes",
  waiting:     "Personal Space is still locked",
};
```

Activity 条目增加 `severity: "info" | "error"` 字段；侧边栏渲染（[`SidebarScriptBuilder.ts`](vscode/src/views/SidebarScriptBuilder.ts)）按此挑选 `codicon-loading codicon-modifier-spin` 或 `codicon-error`（不旋转，颜色取 `--vscode-errorForeground`）。Tooltip 携带引擎的 `lastError.message` 供排查。错误 activity 是 **dispose-on-next-success**：跨越编排器的空闲期持续存在，直到 (a) 用户点工具栏 `sync-now` 且下一轮成功，或 (b) 下一次定时轮次成功。

这与状态栏现有的终态失败视觉（已经显示宽泛类别如 "Sync failed" / "Personal Space busy" / "Memory Bank folder invalid"）对称，但更具体 —— 工具栏告诉用户**哪一阶段**断了，而不仅是出问题了。

同一模型覆盖 `vault_locked` 且 `nextRetryInMs` 非零：引擎处于重试循环时工具栏显示 `waiting`（info，spinner）。只有重试耗尽、编排器把轮次标记为失败时，才翻到 `error` 严重度并显示 `"Personal Space is still locked"`。

实现细节：轮次开始 `pushActivity("sync", "Starting sync…")` 返回 disposer + 一个 relabel 句柄。`StatusStore.pushActivity` 返回 `{ dispose, relabel(newLabel) }`，编排器在 `onPhase` 里调用 `relabel(PHASE_LABELS[phase])` —— 不需要进/出栈搅动。`vault_locked` 的 `onMintRetry` 同样走 relabel（`Personal Space busy — retrying in 30s…`）。状态栏继续接收今天一样的粗粒度 `setSyncState` 调用。

净效果：空闲 → 空；进行中 → 工具栏读起来像一段轨迹（"Fetching memory bank… → Reconciling with remote… → Pushing to Personal Space…"）；终态失败仍在两个 surface 都显示。

### 为什么不彻底把 sync 搬到侧边栏并删 `StatusBarManager`？

状态栏是侧边栏折叠时唯一可见的入口（不在主动排查 Jolli 的用户默认就是折叠的）。删它会回归 `Sync failed` / `Personal Space busy` 的可见性。状态栏保留**终态**、侧边栏掌管**进行中** —— 是达成目标的最小改动。

### 不在范围内

- 不动 `StatusBarManager` 的删减或重构。
- 工具栏 v1 不支持取消（regenerate 仍用 Toast 取消）。
- 不做超出"最近 push 取胜"的排队/优先级逻辑 —— 并发罕见，规则够用。

## 关键文件

- [vscode/src/stores/StatusStore.ts](vscode/src/stores/StatusStore.ts) —— 新增 `activities` + `pushActivity` / `runActivity`；保留 `setWorkerBusy` 作为语法糖
- [vscode/src/views/SidebarMessages.ts](vscode/src/views/SidebarMessages.ts) —— 新增 `activity:state` 消息
- [vscode/src/views/SidebarWebviewProvider.ts](vscode/src/views/SidebarWebviewProvider.ts) —— 在 snapshot 变化时推送 `activity:state`
- [vscode/src/views/SidebarScriptBuilder.ts](vscode/src/views/SidebarScriptBuilder.ts) —— 渲染最近 activity 的 label；类重命名为 `toolbar-activity-status`
- [vscode/src/views/SidebarCssBuilder.ts](vscode/src/views/SidebarCssBuilder.ts) —— 类名同步重命名
- [vscode/src/commands/CommitCommand.ts](vscode/src/commands/CommitCommand.ts)、[SquashCommand.ts](vscode/src/commands/SquashCommand.ts) —— 替换为 `runActivity`
- [vscode/src/views/SummaryWebviewPanel.ts](vscode/src/views/SummaryWebviewPanel.ts) —— 在现有 Toast 旁加 `pushActivity`
- [vscode/src/services/sync/StatusOrchestrator.ts](vscode/src/services/sync/StatusOrchestrator.ts) —— 轮次外包 `pushActivity("sync", …)`
- [vscode/src/Extension.ts](vscode/src/Extension.ts) —— 把 `statusStore` 接进新构造器
- 测试：[`StatusStore.test.ts`](vscode/src/stores/StatusStore.test.ts)、[`CommitCommand.test.ts`](vscode/src/commands/CommitCommand.test.ts)、[`SquashCommand.test.ts`](vscode/src/commands/SquashCommand.test.ts)、[`SummaryWebviewPanel.test.ts`](vscode/src/views/SummaryWebviewPanel.test.ts)、[`SidebarScriptBuilder.test.ts`](vscode/src/views/SidebarScriptBuilder.test.ts) —— 覆盖栈顺序、抛错时 dispose、label 渲染

## 验证

1. `npm run all` —— 全绿；vscode 测试覆盖新分支；CLI 97% 覆盖率门槛不受影响（无 CLI 变更）。
2. `cd vscode && npm run deploy` → reload window。打开侧边栏 Branch 标签页：
   - 运行 `Jolli Memory: Commit` → Branch 工具栏显示 spinner + `Generating commit message…`；右下角无 Toast；QuickPick 打开后回到空闲。
   - Squash → 同上，label 换 squash。
   - 在终端真实 `git commit` → 稍后工具栏显示 `AI summary in progress…`（post-commit worker），随后清空。
   - 通过 `Jolli Memory: Sync Now` 触发 sync → 工具栏显示 `Syncing memory bank…`；状态栏继续走 `Syncing…` → `Jolli Memory`。
3. 并发：sync 轮次进行中触发 commit → 工具栏显示最近 label（commit）；commit 完成而 sync 仍在跑，工具栏回到 sync label；两者都结束时回到空闲。
4. 从摘要 webview 触发 regenerate → 右下角 Toast（含取消）与工具栏同时显示 `Regenerating summary…`；两者一起清空。
5. 失败 / 取消路径在 `finally` 排空 activity，工具栏不会卡住。