---
commitHash: 94ca91ce5dec2552d4227f4fb6a644098e36d744
branch: device-to-device-sync
author: foster.han
date: 2026-05-22T17:51:48+08:00
type: commit
commitType: squash
---
# Closes JOLLI-1563: Overhaul sync engine with security hardening, conflict recovery, and space binding support

- **Commit:** `94ca91ce5dec2552d4227f4fb6a644098e36d744`
- **Branch:** `device-to-device-sync`
- **Author:** foster.han
- **Date:** May 22, 2026 at 5:55 PM
- **Duration:** 4 days (May 19, 2026 — May 22, 2026)
- **Changes:** 109 files changed, +21655 insertions, −285 deletions
- **Conversations:** 323 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2386](https://jolli.ai/very/articles?doc=2386)

---

## Plans & Notes (5)

- Personal Memory Bank — CLI / VSCode Plugin 端实施 Plan
- Personal Memory Bank — 落地执行 Plan(GitHub-Backed)
- Personal Memory Bank Sync — Complete Flow
- [Personal Memory Bank — CLI / VSCode Plugin 端实施 Plan](https://jolli.ai/very/articles?doc=2384)
- [Personal Memory Bank Sync — Complete Flow](https://jolli.ai/very/articles?doc=2385)

## E2E Test (6)

### 1. Manual sync from the terminal using the new CLI command

**Preconditions:** Have the Jolli CLI installed and a Memory Bank set up for a repository. Have the terminal open in that repository's folder.

**Steps:**
1. Open a terminal and navigate to your repository folder.
2. Type `jolli sync-memory-bank` and press Enter.
3. Wait a few seconds for the command to finish.
4. Check the output printed in the terminal.
5. Repeat the test while your internet connection is disabled to verify the offline case.

**Expected Results:**
- When sync completes successfully, the terminal prints a confirmation message and returns to the prompt with no error.
- If there are unresolved conflicts, the terminal prints a message directing you to resolve them in the IDE panel and exits without an error code.
- When offline or when authentication fails, the terminal prints an error message describing the problem and exits with a failure code (the shell's `echo $?` or `echo %ERRORLEVEL%` shows a non-zero value).

### 2. Vault identity guard prevents sync from running on an unrelated git repository

**Preconditions:** Have an existing source-code repository on your machine that is NOT a Jolli Memory Bank. Have Jolli Memory installed and running.

**Steps:**
1. Open Jolli Memory settings and set the Memory Bank folder path to point at the existing source-code repository folder.
2. Trigger a manual sync (either from the sidebar button or by running `jolli sync-memory-bank` in the terminal).
3. Check the status bar in the IDE and any terminal output for an error message.

**Expected Results:**
- Sync does not proceed and no files in the source-code repository are modified or pushed.
- A clear error is shown (in the status bar or terminal) indicating the folder is not a valid Memory Bank — no silent failure or indefinite spinner.

### 3. Vault-locked "Personal Space busy" status during concurrent sync from another device

**Preconditions:** Have two devices signed in to the same Jolli account, both with the Memory Bank configured. Alternatively, ask a teammate to start a sync on their device at the same time.

**Steps:**
1. Start a sync on the first device so it holds the sync lock.
2. Immediately trigger a manual sync on the second device (click the Sync button in the Memory Bank sidebar or run the CLI command).
3. Watch the status bar on the second device for the next minute or so.

**Expected Results:**
- The status bar on the second device shows "Personal Space busy" (with a warning-style background, not a red error background) while it waits for the first device to finish.
- The status bar does NOT show "Sync failed" or "Offline" during the wait.
- Once the first device's sync finishes, the second device eventually completes its own sync and the status bar returns to its normal neutral state.

### 4. Auto-sync toggle and interval input are independent of the manual Sync button

**Steps:**
1. Open the Jolli Memory Settings panel.
2. Find the "Auto-sync to Personal Space" toggle and turn it OFF.
3. Check whether the manual "Sync to Personal Space Now" button is still visible and clickable.
4. Click the manual Sync button and wait for it to complete.
5. Turn the auto-sync toggle back ON and look for a numeric interval input field next to it.
6. Try typing a number below 90 in the interval field, then a number above 1440 (24 hours), and note what happens.

**Expected Results:**
- Turning off auto-sync does NOT disable or hide the manual Sync button — it remains fully clickable.
- Clicking the manual Sync button while auto-sync is off still triggers a sync and shows normal progress feedback.
- When auto-sync is on, a numeric interval input is visible and active; when auto-sync is off, that input appears greyed out.
- Values below 90 minutes or above 1440 minutes are rejected or automatically corrected to the nearest allowed value.

### 5. Sync button in the Memory Bank sidebar toolbar

**Steps:**
1. Open the Memory Bank sidebar panel in the IDE.
2. Look at the toolbar at the top of the sidebar for a Sync button (it may appear as an icon).
3. Click the Sync button.
4. Watch the status bar for feedback while the sync runs.

**Expected Results:**
- A Sync button is visible in the Memory Bank sidebar toolbar without needing to open the Settings panel.
- Clicking it triggers a sync round — the status bar shows syncing activity and then returns to its normal state when done.

### 6. Transient network errors no longer show a red "Sync failed" indicator

**Preconditions:** You will need to simulate a brief network interruption — for example, by disabling Wi-Fi for a few seconds while a sync is in progress, then re-enabling it.

**Steps:**
1. Trigger a manual sync from the sidebar button or Settings panel.
2. While the sync is running, briefly disable your network connection (turn off Wi-Fi or unplug ethernet) for about five seconds, then re-enable it.
3. Watch the status bar throughout and after the sync attempt.

**Expected Results:**
- During the network interruption the status bar does NOT flash a red "Sync failed" message.
- The status bar either shows nothing special (returning to the neutral "Jolli Memory" label) or retries automatically.
- A red error indicator only appears if the sync ultimately fails for a non-network reason after retries are exhausted.

---

## Source Commits (7)
- `a4aa3718` Add self-locked 423 detection, tighten retry schedule, and expand test coverage  _(+961 −14 · 12 turns · May 22, 2026)_
- `64a71f58` Add `jolli sync-memory-bank` command for manual Memory Bank sync  _(+326 −7 · 8 turns · May 21, 2026)_
- `f16b8f7b` Fix phantom -N path spiral by making resolveKBPath claim identity atomically  _(+340 −54 · 25 turns · May 21, 2026)_
- `256c71df` Filter listBranches by index.json heads and prune empty branch mappings after stale-child cleanup  _(+353 −7 · 5 turns · May 21, 2026)_
- `3a2cca60` Refactor sync to use GitClient, MemoryBankBootstrap, and LegacyMigration replacing GitVaultClient and VaultMirror  _(+1074 −1346 · 7 turns · May 20, 2026)_
- `3fc373e7` Add network error classification, auto-reconcile dirty vault, and onLockedWait UI feedback to sync engine  _(+454 −46 · 12 turns · May 20, 2026)_
- `d60fa902` Add device-to-device sync engine with vault mirror, conflict resolver, and VS Code orchestrator  _(+12299 −228 · 111 turns · May 19, 2026)_

---

## Summaries (17)

### 01 · Persistent self-locked 423 detection with reduced maximum wait time `feature`

**⚡ Why This Change**

When a sync attempt failed partway through, the lock it had acquired was never released, causing the next attempt to show a misleading "another device is syncing" message and force a wait of up to nine minutes. In-memory detection of this condition disappeared on reload or crash, so a device that crashed mid-sync would still misidentify its own dangling lock as belonging to a different device.

**💡 Decisions Behind the Code**

- **Separate file over extending the existing state store**: The existing sync state file is keyed by a user slug that the engine does not know until after a successful credential mint — the exact moment that is too late for diagnosing a 423. A dedicated tiny file keyed by an API key hash is readable before any mint attempt, keeping the hot retry path fast and avoiding a read-modify-write on the larger state file every round.
- **TTL grace window over requiring a backend token echo**: Requiring the backend to echo the lock holder's token in the 423 response would be a breaking API change with a deployment window risk. The client instead treats any persisted entry older than the full retry schedule duration as expired, so a worst-case crashed-mid-push entry stays self-attributed through exactly one full backoff cycle and then auto-expires, preventing a stale record from mislabeling an unrelated peer-held lock hours later.
- **Self-release ruled out as unsafe**: The backend lock has no per-token epoch, so a release call cannot distinguish the current device's lock from one that has since expired and been claimed by a different device on the same account. Releasing blindly could interrupt an active sync on another machine and cause data loss. The shorter wait and accurate messaging carry zero risk of cross-device interference.
- **Capture self-lock state once per retry loop, not per attempt**: Reading the persisted state once at the start of the loop and holding it for all retries prevents a concurrent process's write from flipping the classification mid-flight. A concurrent mint on the same machine during the backoff window will not update the label, which is acceptable given that concurrent same-machine syncs are already prevented by the local process lock.
- **Backoff schedule of 1m / 3m / 5m over fixed short intervals**: The original implementation used six retries at five-second intervals. This was changed to three retries with increasing delays after recognizing that a sync round on another device typically takes longer than 30 seconds. The longer, escalating schedule avoids hammering the backend while giving the other device enough time to complete.

**✅ What Was Implemented**

- Added `PendingLockStore.ts`, a new persistence layer that writes the lock token from a successful credential request to a small JSON file on disk. The file is scoped by a hash of the user's API key so switching accounts automatically invalidates stale entries. Writes use an atomic temp-file-then-rename pattern and restrict file permissions to owner-read-only on POSIX systems.
- Updated `SyncEngine.ts` to read self-lock state once at the top of the retry loop before any new mint could overwrite the file, persist the token immediately after every successful mint, and clear the file after confirmed lock releases. The `selfLocked` flag flows through the wait callback and the terminal error result so both the status bar and CLI output show the correct message.
- Tightened the retry backoff schedule so the maximum wait in the self-locked state is six minutes instead of nine (down from the original nine-minute budget introduced in the first commit).
- Extended `SyncTypes.ts` to make `selfLocked` a required field on the locked-wait callback info and an optional field on the terminal error shape so the VS Code status bar can render the correct tooltip variant.

**📋 Future Enhancements**

- The backend team needs to add a lock-release endpoint that accepts a per-mint token so the client can safely release its own dangling lock without risking releasing another device's active lock. Explicitly deferred pending that backend work.

**📁 FILES**
- `cli/src/sync/PendingLockStore.ts`
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/SyncTypes.ts`
- `cli/src/sync/BackendClient.ts`

### 02 · Server push rejection surfaces as a permanent sync failure instead of silent retry `bugfix`

**⚡ Why This Change**

When a server refused a push due to branch protection rules, a pre-receive hook, or a payload size limit, users had no indication the server had actively refused their content — the engine silently retried indefinitely as if the failure were a temporary network blip.

**💡 Decisions Behind the Code**

- **Detection order — rejection before network**: Server rejection patterns are tested before network patterns. Server-side refusals frequently close the connection mid-stream, producing socket-hangup messages that are indistinguishable from a dropped network at the string level. Checking rejection first ensures these cases are never silently retried.
- **Terminal rather than retryable classification**: A server that has declined content due to policy will decline it again on the next round. Retrying wastes cycles and hides the real problem; the user must act — fix permissions, reduce payload, or contact an admin — before any retry can succeed.

**✅ What Was Implemented**

- Added `isServerRejectionMessage` in `GitClient.ts` with a dedicated pattern set covering pre-receive hook declines, protected-branch policies, permission denials, and oversized payloads. The function is checked before the network classifier because server-side refusals often close the socket in ways that resemble network errors at the string level.
- Wired the new classifier into both push-failure branches in `SyncEngine.ts`, producing a new `push_rejected` error code that routes to the terminal red "Sync failed" path rather than the silent transient retry path.
- Added `push_rejected` to `SyncTypes.ts` as a `TerminalSyncErrorCode` and gave it a dedicated status-bar visual ("Push rejected — see Memory Bank log for details") in `StatusBarManager.ts`'s exhaustive switch.

**📁 FILES**
- `cli/src/sync/GitClient.ts`
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/SyncTypes.ts`
- `vscode/src/util/StatusBarManager.ts`

### 03 · Status bar failure display rebuilt as exhaustive per-error-code visual mapping `refactor`

**⚡ Why This Change**

Adding a new sync error code required manually updating an if/else chain in the status bar, and any omission silently fell back to a generic "Sync failed" label with no compile-time warning.

**💡 Decisions Behind the Code**

- **Compile-time exhaustiveness over runtime fallback**: Encoding the visual mapping as a typed switch means adding a new terminal error code is a build error until a UI treatment is chosen. The previous if/else chain accepted new codes silently and displayed a generic label, making omissions invisible until a user reported a confusing status bar message.
- **Splitting the union type**: Separating transient from terminal codes in the type system lets call sites express intent precisely. Replacing scattered inequality checks with a named predicate makes the classifier boundary explicit, and a future split of the transient category becomes a single-file change rather than a grep-and-replace.

**✅ What Was Implemented**

- Replaced the if/else chain in `StatusBarManager.ts` with a `terminalCodeVisual` function containing an exhaustive switch over `TerminalSyncErrorCode`. Each code gets its own text, headline, and background color. A `default` branch with an `assertNever`-style pattern catches any future unhandled code at compile time and falls back gracefully at runtime.
- Split `SyncTypes.ts` into `TransientSyncErrorCode` (just `"network"`) and `TerminalSyncErrorCode` (everything else), with `SyncErrorCode` as their union. An `isTerminalSyncError` predicate replaces all scattered inequality comparisons throughout the codebase.

**📁 FILES**
- `vscode/src/util/StatusBarManager.ts`
- `cli/src/sync/SyncTypes.ts`
- `vscode/src/sync/StatusOrchestrator.ts`

### 04 · Sync engine refuses to initialize an unrelated folder as a Memory Bank `security`

**⚡ Why This Change**

If a user pointed the Memory Bank setting at a folder that already contained unrelated files, the engine would silently run a git initialization, commit everything in that folder, and push it to the user's personal-space remote — potentially leaking documents they never intended to share.

**💡 Decisions Behind the Code**

- **Guard on first-bind path only**: The check runs only when no `.git/` directory is present yet, leaving existing repositories unaffected. This keeps the scope minimal and avoids disrupting users who have already set up a valid Memory Bank.
- **Error rather than confirmation prompt**: Returning an error rather than asking "use anyway?" keeps the engine stateless and pushes the confirmation UX to the UI layer, which can implement it without coupling the engine to a specific interaction model.

**✅ What Was Implemented**

- Added a `dirLooksLikeMemoryBank` helper in `SyncEngine.ts` that reads the directory listing and returns true only for empty directories or directories containing a `.jolli/` marker.
- The first-bind initialization path now calls this helper before running `git init`. A non-Memory-Bank folder returns a new terminal error (`not_memory_bank_folder`) with a message directing the user to choose an empty folder or an existing Memory Bank location.

**📁 FILES**
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/SyncTypes.ts`

### 05 · Vault marker URL case mismatch fixed to restore sync after upgrade `bugfix`

**⚡ Why This Change**

After installing the latest plugin update, syncing stopped working entirely for existing users. The vault identity check compared stored repository addresses against live ones, but the upgrade changed how addresses were formatted — existing stored addresses used mixed-case owner names while the new code produced all-lowercase names, causing a mismatch on every sync attempt.

**💡 Decisions Behind the Code**

- **Silent in-place migration over requiring user action**: Deleting or prompting the user to reset the marker file would have been simpler to implement but would interrupt every existing user on upgrade. Rewriting the file transparently on the first successful post-upgrade sync means users never see an error and the legacy format disappears naturally after one round.
- **Normalize on read rather than on write only**: Applying normalization at comparison time handles markers written by any past version without needing to enumerate all historical formats. The rewrite-on-match step then collapses the legacy form so the normalization branch does not run indefinitely.

**✅ What Was Implemented**

- Updated `verifyVaultMarker` in `VaultMarker.ts` to normalize the stored URL through the same case-folding logic applied to the live credential URL before comparing, so old mixed-case markers pass verification instead of being rejected.
- Added a one-time rewrite path in `SyncEngine.ts`: when a marker passes only after normalization, the engine immediately overwrites it in canonical lowercase form so subsequent rounds take the fast byte-equality path and the migration branch is never triggered again.

**📁 FILES**
- `cli/src/sync/VaultMarker.ts`
- `cli/src/sync/SyncEngine.ts`

### 06 · Lock ownership token forwarded with every push notification `feature`

**⚡ Why This Change**

The server had no way to verify that the client sending a push notification was the same one that acquired the write lock during credential fetch, meaning any caller could release another session's lock.

**💡 Decisions Behind the Code**

- **Thread existing field rather than introduce a new type**: Rather than creating a new session wrapper type or changing the credential storage shape, the fix threads the already-present token from the existing credentials object through to the one function that calls the notify endpoint. This kept the change minimal and avoided ripple effects across the VS Code and IntelliJ surfaces that bundle the same sync engine.
- **400 treated as a client bug, not a retry trigger**: A missing or malformed token is rejected by the server with a 400 status. Retry logic was explicitly not added for this case — if it occurs it means the token was never threaded correctly, which is a programming error that should surface loudly in logs rather than be silently retried.

**✅ What Was Implemented**

- `BackendClient.ts` `notifyPush` now accepts and forwards `lockOwnerToken` as a required field in the request body. The docstring was updated to clarify that a 400 response signals a client-side programming error rather than a recoverable runtime condition.
- `SyncEngine.ts` was updated at both call sites — the steady-state push path and the first-bind migration push path — to pass `state.creds.lockOwnerToken` into `notifyPush`. The `GitCredentials` type already carried this field; it was simply not being forwarded.
- `BackendClient.test.ts` was updated to assert that `lockOwnerToken` is included in the push notification request body, and a new test case confirms that a 400 `invalid_request` response surfaces as a typed error rather than being swallowed.

**📁 FILES**
- `cli/src/sync/BackendClient.ts`
- `cli/src/sync/SyncEngine.ts`

### 07 · Detect and surface invalid Memory Bank folder path as a named error `feature`

**⚡ Why This Change**

When a user configured a relative or path-traversal-containing folder path in Settings, the sync engine silently fell back to the default folder location. Content appeared to vanish while the Settings panel continued to show the user's chosen path.

**💡 Decisions Behind the Code**

- **Strict on write, lenient on read**: The decision to throw only on the sync write path — and keep the warn-and-fallback on read paths — was deliberate. Read-only callers like the UI folder picker and migration preview can tolerate a fallback gracefully; the sync engine cannot, because silently using a different folder than the one shown in Settings is a data-integrity hazard.
- **Named error code over generic failure**: Mapping the invalid-path condition to its own error code rather than the catch-all allows the UI to show a targeted message pointing the user at the Settings input. A generic failure gives no actionable direction and makes the condition harder to diagnose in production.

**✅ What Was Implemented**

- `KBPathResolver.ts` gained two new exports: `isValidLocalFolder` (a pure predicate) and `assertValidLocalFolder` (a throwing variant that raises `InvalidLocalFolderError` when the path is present but not absolute or contains `..`). `InvalidLocalFolderError` carries the offending value and a human-readable message.
- `SyncBootstrap.deriveMemoryBankRoot` now calls `assertValidLocalFolder` before delegating to `resolveKbParent`, converting the sync write path from a warn-and-fallback to a hard throw. The lenient fallback behavior in `resolveKbParent` is preserved for read-only callers such as UI discovery and migration preview.
- `SyncEngine.runRound`'s outer catch block was extended to detect `InvalidLocalFolderError` and map it to the new `SyncErrorCode` value `"localfolder_invalid"`, so the status bar renders a specific "Memory Bank folder invalid" message rather than a generic offline indicator.

**📁 FILES**
- `cli/src/core/KBPathResolver.ts`
- `cli/src/sync/SyncBootstrap.ts`
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/SyncTypes.ts`

### 08 · Status orchestrator logs and classifies unexpected engine exceptions `bugfix`

**⚡ Why This Change**

When the sync engine threw an unexpected exception, the orchestrator caught it silently, set the status to "Offline" with no log output, and fired a round-finished event with no error detail — making failures completely invisible and indistinguishable from a dropped network connection.

**💡 Decisions Behind the Code**

Routing unexpected exceptions through the same result path as classified failures ensures the status bar, round-outcome recorder, and round-finished listeners all receive consistent data. The previous bare offline state-set bypassed the detail-building path entirely, so even if a listener tried to inspect the error it would find nothing. Reusing the existing rendering path avoided introducing new branching logic.

**✅ What Was Implemented**

- Updated the catch block in `StatusOrchestrator.ts` to log the exception message and full stack trace, then construct a result with a `sync_failed_after_retries` code and pass it through the normal state, outcome-recording, and round-finished paths — the same path a classified failed round takes.
- Added tests covering the `InvalidLocalFolderError` mapping and the generic uncaught-error path that now attaches error detail.

**📁 FILES**
- `vscode/src/sync/StatusOrchestrator.ts`
- `cli/src/sync/SyncEngine.ts`

### 09 · Migration completion failure now surfaces as a visible sync error `bugfix`

**⚡ Why This Change**

When the final step of a legacy migration failed to notify the backend, the sync engine swallowed the error and reported a successful sync. The backend's migration flag never flipped, so the next round re-ran the entire migration from scratch while the user saw a green "Synced" indicator throughout.

**💡 Decisions Behind the Code**

Surfacing the error as terminal rather than swallowing it trades a misleading green indicator for a visible red one. The backend's completion endpoint is idempotent, so the next round retries cleanly once the backend recovers — the user sees red until recovery, then green, rather than a permanently misleading green with silent repeated re-migration.

**✅ What Was Implemented**

Changed `tryCompleteMigration` in `SyncEngine.ts` from a fire-and-forget call to a discriminated union result type. On failure it now returns a structured failure result with a `migration_failed` code instead of logging and returning silently. Both call sites now propagate the failure result immediately, so the round exits with a terminal error that the status bar renders as red "Sync failed" until the backend recovers.

**📁 FILES**
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/SyncTypes.ts`

### 10 · Intermediate symlink check added to Memory Bank directory scan `security`

**⚡ Why This Change**

The bootstrap scan that locates per-repo summary directories only checked whether the final directory entry was a symlink. A race condition could swap a parent directory for a symlink between the earlier symlink-sweep step and the scan, causing a quarantine rename to move files into an attacker-controlled location.

**💡 Decisions Behind the Code**

- **Walk intermediate segments with `lstat`**: The standard `lstat` call follows symlinks on all intermediate segments and only reports symlink status for the final component, so checking only the leaf left parent segments unguarded. Walking each intermediate segment closes the time-of-check/time-of-use window entirely.
- **Missing intermediate treated as safe**: The helper bails early on a missing intermediate segment rather than treating it as suspicious, preserving existing behavior for repos whose directories have not been created yet.

**✅ What Was Implemented**

- Added an `intermediateContainsSymlink` helper in `MemoryBankBootstrap.ts` that walks each path segment above the leaf using `lstat` and returns true on the first symlink found.
- The summaries scan now calls this helper before `lstat`-ing the leaf directory, skipping any repo whose intermediate path contains a symlink and logging a warning.

**📁 FILES**
- `cli/src/sync/MemoryBankBootstrap.ts`

### 11 · Git URL comparison now case-insensitive for GitHub, GitLab, and Bitbucket `bugfix`

**⚡ Why This Change**

GitHub and similar forges treat repository owner and name as case-insensitive — a rename changes the canonical casing but old URLs still resolve. When the backend returned a URL with different casing than what was stored locally, the engine reported a permanent vault-mismatch error with no automatic recovery.

**💡 Decisions Behind the Code**

- **Opt-in lowercasing per host over universal lowercasing**: Applying lowercase universally would break self-hosted Gitea or Gogs instances on case-sensitive filesystems where two differently-cased repository names are genuinely distinct. Maintaining an explicit allowlist of known case-insensitive forges is the safe default — a false negative on an unlisted forge is recoverable by the user; a false positive that merges two distinct repositories is not.
- **Path only, not host**: The host component is always lowercased regardless of forge, since DNS is universally case-insensitive. Separating host and path normalization keeps the rules aligned with actual protocol semantics.

**✅ What Was Implemented**

Added a `CASE_INSENSITIVE_PATH_HOSTS` set in `VaultMarker.ts` containing GitHub, GitLab, and Bitbucket. The `normalizeGitUrl` function now lowercases the URL path only when the host is in this set, leaving self-hosted servers unchanged.

**📁 FILES**
- `cli/src/sync/VaultMarker.ts`

### 12 · Conflict resolution loop no longer silently drops unresolved conflicts `bugfix`

**⚡ Why This Change**

When a user viewed the diff between conflicting file versions more than eight times before making a decision, the conflict was silently treated as "skip" and disappeared without any record. Users who needed to compare both sides multiple times before deciding lost their conflict entirely after the eighth view.

**💡 Decisions Behind the Code**

Removing the cap is safe because every loop iteration awaits a real user interaction — the loop cannot spin without a human click. The original cap was intended to guard against a runaway UI autoclicking the diff button, but that scenario is the UI's responsibility to prevent. Encoding a safety bound in the sync engine caused data loss for legitimate users and obscured the real problem rather than surfacing it.

**✅ What Was Implemented**

Replaced the capped loop in `ConflictResolver.ts` with an unbounded loop that exits only when the user makes an explicit pick. Repeated diff views loop indefinitely until a real choice is made. The previous silent skip fallback and its comment were removed.

**📁 FILES**
- `cli/src/sync/ConflictResolver.ts`

### 13 · Replace misleading IDE panel conflict guidance with actionable file list in CLI `ux`

**⚡ Why This Change**

When a sync round ended with unresolved conflicts, the CLI printed a message directing users to open the IDE's Conflicts panel — a feature that was not yet wired up end-to-end, leaving users with no actionable recovery path.

**💡 Decisions Behind the Code**

Printing the file list and a concrete re-run instruction was chosen over retaining the IDE panel reference because the panel integration does not exist yet. Showing a non-functional UI destination would leave users stuck with no recovery path, while the file list gives them something they can act on immediately in any editor.

**✅ What Was Implemented**

`SyncCommand.ts` was updated to print the actual conflicting file paths and instruct the user to edit them manually and re-run the sync command. The module-level comment was corrected to note that the conflicts store is not yet persisted. The corresponding test description and assertions were updated to match the new output.

**📋 Future Enhancements**

- The conflicts store is not yet persisted across sessions. Once persistence is added, the CLI output and the IDE panel integration should be revisited together.

**📁 FILES**
- `cli/src/commands/SyncCommand.ts`

### 14 · Fix missing committer identity when continuing a rebase in CI `bugfix`

**⚡ Why This Change**

Sync rounds that hit a merge conflict and needed to continue a rebase were failing in CI with an "empty ident name" error, because CI runners have no global git identity configured.

**💡 Decisions Behind the Code**

- **Per-invocation flags over environment variables or config files**: Injecting identity via per-invocation flags keeps the override scoped to a single git call with no side effects on the process environment, and matches the pattern already established by the `commit()` function. Consistency with the existing approach reduces the number of identity-sourcing paths that could diverge over time.
- **Author threaded from round context rather than looked up independently**: Passing the author down from the round context through `ConflictResolver` keeps identity sourcing in one place. A second independent config-lookup path inside `rebaseContinue` could diverge from what `commit()` uses, producing inconsistent committer fields across different git operations in the same sync round.

**✅ What Was Implemented**

- `GitClient.rebaseContinue()` now accepts an optional author parameter and injects per-invocation identity flags into the git call, mirroring the approach already used by `commit()`.
- `ConflictResolver` was updated to accept and store an `author` field in its options, passing it through to `rebaseContinue()` when advancing the rebase after conflict resolution.
- `SyncEngine.buildResolver` now threads `ctx.author` into the resolver at construction time via both the default and injected factory paths.
- Two integration tests in `GitClient.test.ts` that called `rebaseContinue()` without arguments were updated to pass a synthetic identity.

**📁 FILES**
- `cli/src/sync/GitClient.ts`
- `cli/src/sync/ConflictResolver.ts`
- `cli/src/sync/SyncEngine.ts`

### 15 · Vault locking protocol with real-time status feedback for concurrent multi-device sync `feature`

**⚡ Why This Change**

Two devices syncing simultaneously could corrupt the vault or create conflicting repository state. When the backend locked the vault and returned a busy signal, the client would silently spin in "Syncing…" for up to nine minutes with no feedback.

**💡 Decisions Behind the Code**

- **"Personal Space busy" distinct from "Sync failed"**: Vault locking is a recoverable, expected condition when multiple devices are active. Showing the same red error indicator as a terminal failure would cause unnecessary alarm and prompt users to investigate a problem that resolves itself. A yellow warning indicator communicates "wait and retry" rather than "something is broken."
- **Lock ownership entirely server-side, no token passed to client for release**: An earlier design included a `lockOwnerToken` field in the credentials response and required the client to send it back to release the lock. This was removed because the backend can identify the lock owner from the API key alone, making the client-visible token unnecessary complexity with no security benefit.
- **Callback errors must not abort retries**: The retry loop is the load-bearing mechanism for vault lock recovery; a UI handler throwing (e.g. due to a disposed VS Code extension context) must never prevent the engine from completing its retry schedule. Wrapping the callback in try/catch with a warn log keeps the UI integration decoupled from the engine's correctness guarantees.

**✅ What Was Implemented**

- Added handling for HTTP 423 responses from the credentials endpoint, introducing a `VaultLockedError` type in `BackendClient`. When the backend signals that another device holds the sync lock, the client waits and retries using a fixed backoff schedule of one minute, three minutes, and five minutes (four total attempts).
- Added `vault_locked` to the `SyncErrorCode` union type. After exhausting all retries, the engine reports this code to the status bar, which renders it as "Personal Space busy" with a warning background rather than the red "Sync failed" used for terminal errors.
- Added a `VaultLockedWaitInfo` interface to `SyncTypes.ts` and an `onLockedWait` optional callback to `SyncEngineOpts`. The engine fires this callback before each backoff sleep, passing the current attempt number, total attempts, next retry delay, and a human-readable message. Errors thrown by the callback are caught and logged so a misbehaving UI handler cannot abort the retry loop.
- Threaded the callback through `BootstrapOpts` and wired it in the VS Code orchestrator, where the closure captures the status bar reference and flips the status bar to "Personal Space busy" immediately on each lock response without waiting for the round to end.

**📁 FILES**
- `cli/src/sync/BackendClient.ts`
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/SyncTypes.ts`
- `vscode/src/sync/StatusOrchestrator.ts`

### 16 · Replace cached sync tokens with fresh credentials every round and add step-level retry logic `bugfix`

**⚡ Why This Change**

After manually deleting a Personal Space repository and changing its backing type, triggering a new sync did not recreate the repository. The plugin was reusing a cached installation token from a previous session and never asked the backend to provision a new repo.

**💡 Decisions Behind the Code**

- **Per-round mint over cache invalidation on 404**: The alternative was to keep the cache and add detection logic that clears it when a 404 is received. The per-round approach eliminates the entire category of stale-credential bugs with far less code, and the performance cost is negligible since the default poll interval is 90 minutes. The cache-invalidation approach would have required matching multiple GitHub error message variants and handling edge cases like concurrent failures within a single round.
- **Step-level retries rather than whole-round retries**: Retrying the entire round on failure would re-run the vault mirror operation on every attempt, which is expensive for large workspaces even though mirroring is idempotent. Retrying only the failing step keeps the recovery cost proportional to the failure and avoids redundant work.
- **Single recovery mint per round as a hard invariant**: Allowing multiple forced re-mints within one round would risk triggering the backend's repository-creation logic more than once, potentially creating duplicate repositories. The one-recovery-mint cap ensures the backend sees at most two credential requests per round regardless of how many steps fail.

**✅ What Was Implemented**

- Removed the cross-round token cache entirely. `SyncEngine` now calls `mintGitCredentials` at the start of every sync round, passing credentials as a local variable rather than reading from a module-level cache. `TokenCache.ts` and its test file were deleted.
- Added step-level retry logic inside `SyncEngine` for clone, fetch, and push operations, each capped at three attempts. A `tryRemint` guard allows at most one additional credential refresh per round (beyond the mandatory initial mint), preventing runaway backend calls while still recovering from the narrow window where a repo is deleted between mint and push.
- Added `isRepoMissingMessage` to `GitClient` to classify GitHub 404 "Repository not found" errors as a distinct `repoMissing` failure code, separate from 401 unauthorized and non-fast-forward failures. This classification drives the recovery path in `SyncEngine` and surfaces accurate error codes to the status bar.

**📋 Future Enhancements**

- Coverage gap of ~0.34% in CLI branch threshold (96% floor) remains in sync files not touched by this refactor. Deferred to branch-wide coverage convergence pass.

**📁 FILES**
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/GitClient.ts`
- `cli/src/sync/SyncTypes.ts`
- `cli/src/sync/BackendClient.ts`

### 17 · Prevent sync engine from corrupting unrelated git repositories `security`

**⚡ Why This Change**

The sync engine would treat any folder containing a git repository as a valid memory bank, with no verification that the folder was actually set up for syncing. A user who accidentally pointed the memory bank root at an existing source code repository would have that repository silently rewritten and pushed to its own remote.

**💡 Decisions Behind the Code**

- **Marker inside the git metadata directory rather than the working tree**: Placing the marker inside the git metadata directory means it is never staged, committed, or pushed, and is invisible to the allow-list and symlink-sweep machinery. A working-tree marker file would need to be explicitly excluded from every sync path and could confuse users browsing their vault contents.
- **Backfill on URL match rather than hard-fail on missing marker**: Vaults created before this change have no marker. Requiring one unconditionally would break every existing user on first sync. Silently writing the marker when the origin URL already matches is the safe upgrade path — it only trusts the URL check, which was the only guard available before.
- **Terminal failure with no retry**: A vault mismatch is not a transient network condition. Retrying would repeatedly attempt to write to a repository the user did not intend to use as a vault. Surfacing a clear error and halting is the only safe response; the user must explicitly reconfigure their memory bank root to recover.

**✅ What Was Implemented**

- Added `VaultMarker.ts`, a new module that writes a marker file inside the `.git/` directory (never committed or pushed) containing the vault's declared remote URL. Before any fetch or write operation, `SyncEngine` calls `guardVaultIdentity`, which reads the marker and cross-checks it against the live remote URL; a mismatch or missing marker on a pre-existing repository surfaces a terminal `vault_mismatch` error with no retry and no file writes.
- Added `getOriginUrl()` to `GitClient` to retrieve the configured remote URL without throwing, returning `null` when no remote is present so the guard treats "no remote" and "wrong remote" identically.
- Added `normalizeGitUrl` to strip authentication tokens, trailing `.git`, trailing slashes, and fold the host to lowercase before comparison, preventing superficial URL formatting differences from producing false mismatches.
- Pre-existing vaults that predate the marker are silently upgraded on first match, so existing users are not broken on their first sync after the update.

**📁 FILES**
- `cli/src/sync/VaultMarker.ts`
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/GitClient.ts`
- `cli/src/sync/SyncTypes.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:29 PM*