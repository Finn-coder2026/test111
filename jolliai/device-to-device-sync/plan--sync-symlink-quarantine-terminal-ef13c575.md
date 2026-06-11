---
type: plan
slug: sync-symlink-quarantine-terminal-ef13c575
---

# Plan: I6 — promote symlink-sweep failures to terminal `symlink_quarantine_failed`

Branch: `device-to-device-sync`. Repo: `jolliai`.

## Goal

`SyncEngine.runSteadyState` calls `sweepSymlinks` at two points
([SyncEngine.ts:400-411](../jolli/jolliai/cli/src/sync/SyncEngine.ts#L400-L411),
[SyncEngine.ts:607-620](../jolli/jolliai/cli/src/sync/SyncEngine.ts#L607-L620)).
Today both sites log `WARN` and continue when `sweep.failed > 0`. A failed
quarantine means a hostile symlink is still on disk and the *next* line
(`stageAll` + commit + push, or `MemoryBankBootstrap.writeFile(.gitignore)`)
walks straight into the §P2 attack surface.

Upgrade behaviour: when `sweep.failed > 0`, terminate the round with a new
terminal code `symlink_quarantine_failed`, surface a "Sync paused" status-bar
visual + one-shot `showErrorMessage`. Quarantine-success path (`failed === 0,
quarantined > 0`) stays informational.

## Why terminal + popup is the right shape (settled in conversation)

- WARN alone = silent §P2 bypass. The sweep was added precisely to keep
  symlinks out of `git add --all` and out of `writeFile`'s follow-link path.
  If quarantine fails, continuing defeats the purpose.
- Terminal alone (no popup) = silent stall, because the status bar tooltip
  is hidden until the user hovers. So:
  - Status bar visual: `terminalCodeVisual` case → "Sync paused: symlink quarantine failed".
  - First-time-this-session popup: `showErrorMessage("Memory Bank sync paused — failed to quarantine N symlinks", "Open Memory Bank Folder", "Open Log")`.
- "Once-per-session" suffices (no on-disk state). Edge-triggered state
  machine: `failed=0 → failed>0` pops once; subsequent `failed>0` rounds
  do **not** re-pop; a single `failed=0` round resets the flag so a later
  recurrence can pop again. EBUSY/AV transient cases self-resolve in the
  next round → flag resets → no spam.

## What ships

### 1. `cli/src/sync/SyncTypes.ts`
Add `"symlink_quarantine_failed"` to `TerminalSyncErrorCode`. The doc comment
on the union already mandates this triggers compile errors elsewhere.

### 2. `cli/src/sync/SyncEngine.ts`
Both sweep call sites change from:

```ts
try {
    const sweep = await sweepSymlinks(root);
    if (sweep.quarantined > 0 || sweep.failed > 0) log.warn(...);
} catch (e) { log.warn(...); }
```

to:

```ts
const sweep = await sweepSymlinks(root).catch((e) => /* synthesize {failed:-1} */);
if (sweep.failed !== 0) {
    return this.reportOffline(
        { fetched: true, pulled: <stage-specific>, pushed: false, conflicts: [] },
        { code: "symlink_quarantine_failed", message: formatSweepError(sweep) },
    );
}
if (sweep.quarantined > 0) log.info(...);
```

`formatSweepError` returns: `pre-round sweep: failed=N (paths: a, b, c)` — caps
path list at e.g. 3 entries with "…" suffix to keep the tooltip readable.
Paths are already relative to `memoryBankRoot` so no absolute-path leakage.

Site 3a (pre-round) returns with `pulled: false`. Site 6 (pre-stage) returns
with `pulled: true` because pullRebase already ran in this round.

### 3. `vscode/src/util/StatusBarManager.ts`
Add `case "symlink_quarantine_failed"` to `terminalCodeVisual`:

```ts
case "symlink_quarantine_failed":
    return {
        text: "$(error) Sync paused",
        headline: "Symlink quarantine failed — open Memory Bank folder to inspect",
        backgroundThemeKey: "statusBarItem.errorBackground",
    };
```

The trailing `assertNever` is satisfied by the new case.

### 4. Session-edge popup
Cleanest hook point: `Extension.ts` `setOnRoundFinished` callback already
exists ([Extension.ts:839](../jolli/jolliai/vscode/src/Extension.ts#L839)).
Compose a second behaviour into the existing callback rather than refactor
the orchestrator to multi-listener.

Add a tiny module `vscode/src/sync/SymlinkPopupGate.ts`:

```ts
export class SymlinkPopupGate {
    private armed = true;
    onRoundFinished(result: SyncRoundResult, show: (msg: string, ...actions: string[]) => Thenable<string | undefined>): void {
        const failed = result.lastError?.code === "symlink_quarantine_failed";
        if (!failed) { this.armed = true; return; }
        if (!this.armed) return;
        this.armed = false;
        show("Memory Bank sync paused — could not quarantine symlinks. Inspect the Memory Bank folder.", "Open Memory Bank Folder", "Open Log").then(/* dispatch */);
    }
}
```

Inject from `Extension.ts` next to the existing callback; gate the action
buttons to the existing commands (`jollimemory.openMemoryBankFolder` if it
exists, else fall back to revealing the folder via `vscode.env.openExternal`
on the `file://` URL; `Output: Show Channel` for the log button).

Unit-tested through the gate, no `vscode` dependency in the gate itself —
`show` is passed in.

### 5. Tests

- **`SymlinkSweep` failure classification (already mostly covered)** — quick
  scan to confirm `failed > 0` only fires on `rename`/`ensureQuarantineDir`
  errors, not on benign `lstat` misses. No code change expected; if a benign
  case slips through, file a follow-up — out of scope for this PR.
- **`SyncEngine.test.ts`**:
  - First sweep (3a) failed → result `state==="offline"`,
    `lastError.code==="symlink_quarantine_failed"`, no commit/push.
  - Second sweep (6) failed → result still `offline` with same code,
    `pulled===true` (pullRebase already ran in fixture).
  - Quarantined>0, failed===0 → round proceeds, no lastError.
- **`StatusOrchestrator.test.ts`**: terminal code maps to `failed:true` +
  `failedCode:"symlink_quarantine_failed"`.
- **`StatusBarManager.test.ts`**: terminal code renders the "Sync paused" text + headline.
- **`SymlinkPopupGate.test.ts`**: armed→fired→disarmed→reset on clean round.
  Pure unit, no `vscode` mock needed.
- **Coverage gate**: CLI is 97/96/97/97. Re-run `npm run test:cli`; if the
  new terminal branch dips us below, add a fast-path test.

## What we are explicitly NOT doing in this PR

- Per-project on-disk popup state. In-memory session flag is sufficient
  (settled — see rationale above).
- Plan C (best-effort sweep + degraded sync). Future work if popup turns out
  to be too noisy in the wild.
- Independent `lstat`-before-write defence in `MemoryBankBootstrap.writeFile`.
  Worth doing but out of scope here; tracked separately.
- IntelliJ plugin parity. Out of scope; only the CLI types change, IntelliJ's
  Kotlin port doesn't see `TerminalSyncErrorCode`. File follow-up if needed.
- **Releasing the backend lock on sweep abort.** When `symlink_quarantine_failed`
  terminates the round, `notifyPush` is skipped, so the backend-side write
  lock sits idle until its TTL expires (a few minutes). During that window
  any retry hits 423 vault_locked with `selfLocked=true` — the status bar
  correctly relabels this as "your previous sync's lock is still releasing",
  not "another device". Considered and rejected calling `notifyPush` with the
  pre-sweep HEAD SHA as a release hack: backend's
  [BackendClient.ts:232-234](../jolli/jolliai/cli/src/sync/BackendClient.ts#L232-L234)
  docstring explicitly designates TTL as the abort-path fallback, and
  re-notifying a stale SHA risks polluting the per-user rate-limit signal
  ([SyncEngine.ts:650 comment](../jolli/jolliai/cli/src/sync/SyncEngine.ts#L650))
  and any downstream push-event counter / webhook the backend may have. A
  proper fix is a dedicated `/release-lock` endpoint, tracked as a separate
  follow-up.

## Risk register

| Risk | Mitigation |
| --- | --- |
| EBUSY (Windows AV) triggers terminal | Edge-triggered popup self-resolves; next round sweeps clean, flag resets, no spam. Doc this in the changelog. |
| Migration-blocked first-bind | Acceptable. Error message tells user to inspect Memory Bank folder. Pre-fix, migration would push the hostile symlinks. |
| Status bar `assertNever` compile break | This is the design (forces conscious UI choice). Caught at `npm run typecheck`. |
| Pre-existing tests that mock `sweep.failed > 0` and expect `synced` | Will fail loudly. Update them to expect terminal. |

## Definition of done

1. `npm run all` green (clean → build → lint → test, both workspaces).
2. CLI coverage gate (97/96/97/97) still satisfied.
3. Manual smoke: drop a symlink into a test vault, sync round goes red
   with the popup; remove the symlink, next round goes green.
4. Commit: DCO sign-off, no Claude trailers, no JOLLI-* closers
   (per [memory: feedback_commit_no_closes](file:///home/foste/.claude/projects/-home-foste-jolli-jolliai/memory/feedback_commit_no_closes.md)).