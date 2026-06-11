---
commitHash: 53a899697fec6e64cc9e3760625ff74daae606c5
branch: release-personal-space-write-lock-on-sync
author: foster.han
date: 2026-05-27T08:26:06.000Z
type: commit
commitType: amend
---
# Fix stageVault data-loss: replace unstagePaths with resetPathsToHead for unowned paths

- **Commit:** `53a899697fec6e64cc9e3760625ff74daae606c5`
- **Branch:** `release-personal-space-write-lock-on-sync`
- **Author:** foster.han
- **Date:** May 29, 2026 at 7:52 PM
- **Duration:** 1 day
- **Changes:** 31 files changed, +2460 insertions, −119 deletions
- **Conversations:** 48 turns

---

## Plans & Notes (2)

- JOLLI-1577 — Release Personal Space write-lock on every sync round outcome
- Sync — Bootstrap Merge：本地全新 vault + 远端已有仓库

## Quick recap

Two compounding bugs were fixed that together caused sync to become permanently stuck on vaults where the local folder was new but the remote repository already had data from another device. The bootstrap merge path now handles this scenario end-to-end: local files are safely stashed, the remote state is adopted, and local additions are restored — all before the normal sync round continues. Conflicting files are preserved in a stash directory the user can inspect, and a canary report surfaces them in the UI. The path is guarded by five strict trigger conditions and a second in-function race check, so a vault with any real local git history never enters the destructive checkout step.

Separately, a long-standing lock leak was closed: every sync round that minted a backend write-lock but then failed before completing a push now explicitly releases that lock before the round finishes. Previously, any failure between lock acquisition and a successful push left other devices unable to sync for up to nine minutes. The release call is placed before the local sync lock is freed, closing a secondary race that would have caused the next round to immediately collide with its own in-flight release and wait another minute before retrying.

This commit addressed two distinct reliability gaps in the sync engine. First, it introduced handling for a new backend signal — a 503 response indicating that pending web-session edits have not yet been flushed to GitHub — so the sync engine now waits and retries cooperatively rather than failing immediately, mirroring the existing behavior for vault-locked conditions. Second, it fixed a data-safety issue in the bootstrap merge path: when the initial checkout step fails partway through, files that had been temporarily relocated to a hidden staging directory are now moved back to their original locations, making the failure truly side-effect-free. Prior to this fix, a failed bootstrap would leave user files stranded in a hidden directory until a future successful run recovered them, which could cause confusion if the process exited in the interim.

This commit introduced a W3C Trace Context system across the CLI, VS Code extension, and IntelliJ plugin, allowing every log line and outbound backend request belonging to one logical operation to share a single correlation identifier. The developer worked through several design questions during the session: whether ambient context machinery was justified on each platform, which layer should own trace identifier generation, and whether identifiers should ever leave the local environment and reach external services like GitHub. A key decision was removing a field that had been persisting trace identifiers into git history via the orphan branch, since those identifiers could never be used for analysis once stored there. The session also resolved a layering inconsistency where a generic session utility had been given responsibility for stamping trace identifiers onto queue entries — that responsibility was moved back to the hook layer where it belongs. The final design gives the CLI full ambient scoping across multi-step operations, while the VS Code extension and IntelliJ plugin each generate a fresh identifier per standalone request.

---

## Summaries (9)

### 01 · Backend write-lock released on every sync round failure, not just success `bugfix`

**⚡ Why This Change**

When a sync round minted a backend lock but then failed before completing a push (due to a rejected push, network error, or any exception), the lock stayed held for up to 5-9 minutes. During that window, every other device owned by the same user saw "Personal Space is being synced by another device" with no way to proceed.

**💡 Decisions Behind the Code**

- **Release before local sync lock, not after**: Releasing the backend lock first means the next sync round cannot start until the HTTP release call settles. This adds roughly 100-500ms to round teardown but eliminates a race where the next round's mint arrives at the backend before the release completes, causing a spurious "vault locked by another device" error and a long retry wait. The extra latency was judged a much cheaper trade than the user-visible stall.
- **Mutate the holder inside the mint wrapper, not at call sites**: Centralizing the mutation in the single function that calls the backend mint API means any future call site added anywhere in the round automatically updates the holder correctly. The alternative — mutating at each call site — would require every future developer to remember the pattern and would silently break the guarantee if a new call site was missed.
- **Deferred migration completion clears the release flag immediately**: When a first-bind migration completion is deferred to a later round, the holder's release flag is cleared at the exact moment deferral is established, not at the retry branch. This prevents the finally block from releasing a lock that the deferred retry in the same round (or the next round's completion attempt) still needs. Releasing early would force a re-mint cycle and lose the idempotency benefit of the completion flow.

**✅ What Was Implemented**

- Added `releaseLock()` to `BackendClient.ts`, posting to the existing `/api/mb-sync/release-lock` endpoint. The method is documented as best-effort: callers must swallow errors and rely on the backend TTL as a backstop for cases where the call cannot run (hard crash, power loss).
- Introduced a `RoundLockHolder` object in `SyncEngine.runRound` that tracks the latest minted token and a `releaseInFinally` flag. The holder is mutated inside the central mint wrapper immediately after `mintGitCredentials` resolves — before any local disk persistence — so even a disk-write failure after mint still results in the lock being released in the finally block.
- The finally block releases the backend lock before releasing the local sync lock, eliminating a self-423 race where the next round's mint could collide with an in-flight release call and trigger a 60-second retry delay.

**📋 Future Enhancements**

Graceful signal handling (SIGINT, SIGTERM) is explicitly out of scope — hard termination still leaks the lock to TTL. A follow-up is needed to install process-level handlers in both the CLI entry point and the VS Code extension activation lifecycle.

**📁 FILES**
- `cli/src/sync/BackendClient.ts`
- `cli/src/sync/SyncEngine.ts`

### 02 · Bootstrap merge for fresh local vault colliding with populated remote `bugfix`

**⚡ Why This Change**

When a user's local Memory Bank folder was brand new but the remote Personal Space repository already had data from another device, every sync attempt hard-failed with a git error about untracked files being overwritten. The failure was sticky — every subsequent round hit the same wall with no way out through the UI.

**💡 Decisions Behind the Code**

- **Strict trigger conditions over broad heuristics**: The bootstrap path performs a destructive `git checkout -B` that would wipe real local history if misfired. The five conditions (unborn HEAD, remote branch fetched, dirty working tree, no local branch refs, no git stash) are designed so that any signal of real local history causes the path to abort and fall back to offline. The plan explicitly states "better to miss-trigger and let the user intervene than to wrong-trigger and destroy data."
- **Remote wins on conflict, local preserved in stash**: A union merge of aggregate JSON files is the ideal outcome for known structured types, but implementing correct per-kind merge logic for every aggregate type adds significant complexity and test surface. The v1 policy — remote wins in the working tree, local byte-for-byte preserved in the stash directory — is already zero-data-loss and unblocks the sticky failure immediately. The union merge improvement is deferred to a follow-up.
- **Pre-flight race reassertion inside the merge function**: Even after the trigger check passes, another process could commit or create a branch before the destructive checkout runs. A second check of the two most dangerous conditions (HEAD born, local branches present) inside the merge function itself means the worst outcome of a race is one offline round, not data loss. The redundant I/O cost is negligible compared to the safety guarantee.

**✅ What Was Implemented**

- Created `BootstrapMerge.ts` with `shouldRunBootstrapMerge` (five strict trigger conditions that must all hold before any destructive operation runs) and `runBootstrapMerge` (the merge procedure itself: stash local files, adopt remote via checkout, walk the stash to restore pure additions and flag conflicts, then stage and commit the result).
- The merge walk applies per-path dispositions: pure local additions are restored to the working tree, byte-identical paths are silently discarded from the stash, aggregate JSON paths are union-merged via the existing conflict resolver, and genuinely conflicting paths leave the remote version in place while the local version stays in the stash directory for the user to inspect. A canary report surfaces surviving stash entries.
- Added `BootstrapMerge.test.ts` with end-to-end tests against a real bare git repository, covering the happy path (mixed additions, no-ops, and conflicts coexisting), the empty-merge case, race detection (HEAD born between trigger check and checkout), and stash directory cleanup when all conflicts resolve.

**📋 Future Enhancements**

Union merge for aggregate JSON types (manifest, index, branches, catalog, repos) is deferred — the current "remote wins" policy is safe but loses local aggregate entries on conflict. A follow-up ticket should implement per-kind union merge using the existing conflict resolver infrastructure.

**📁 FILES**
- `cli/src/sync/BootstrapMerge.ts`
- `cli/src/sync/SyncEngine.ts`
- `cli/src/sync/VaultPathClassifier.ts`

### 03 · Cooperative retry when backend signals web edits not yet flushed `feature`

**⚡ Why This Change**

The backend can return a specific 503 response when web-session edits haven't been uploaded to GitHub yet, meaning a sync attempt at that moment could overwrite pending changes. Previously this response was treated as a generic network failure, forcing the user to manually retry after waiting.

**💡 Decisions Behind the Code**

- **Reuse the vault-locked retry path rather than a separate mechanism**: The 503 back-off is semantically identical to the 423 vault-locked case — both are cooperative signals asking the client to wait and retry. Sharing the same retry budget and callback means no new configuration surface and consistent observable behavior for callers, at the cost of slightly conflating two distinct backend conditions under one retry budget.
- **Enforce a 1-second minimum sleep regardless of server suggestion**: The server-suggested delay is used directly, but floored at one second. This prevents a zero or near-zero `retryAfterSeconds` value from turning the retry loop into a tight spin, which would waste resources and could mask a misbehaving backend. The trade-off is occasionally waiting slightly longer than the server intended.

**✅ What Was Implemented**

- A new typed error class was added in `BackendClient.ts` to represent the 503 "pending flush" signal, carrying the server-suggested retry delay. A parser function distinguishes this specific 503 from unrelated backend availability failures so only the cooperative back-off case is handled specially; other 503s still surface as generic errors.
- The sync engine in `SyncEngine.ts` was updated to catch this new error type during credential minting and route it through the same waiting-and-retry loop already used for vault-locked conditions, sleeping the server-suggested duration before each retry attempt and emitting a "waiting" phase event. On exhausting the retry budget it falls back to a network-error result.

**📁 FILES**
- `cli/src/sync/BackendClient.ts`
- `cli/src/sync/SyncEngine.ts`

### 04 · Bootstrap failure now leaves working directory completely unchanged `bugfix`

**⚡ Why This Change**

During the bootstrap merge process, user files are temporarily moved to a hidden directory to allow a git operation to proceed. If that git operation then fails, the files were previously left stranded in the hidden directory rather than being restored, creating a confusing state where the user's vault appeared empty until a future sync run recovered them.

**💡 Decisions Behind the Code**

- **Restore only what the current run moved, not the entire stash directory**: A prior aborted run may have left its own files in the hidden stash directory. Restoring everything indiscriminately could interfere with that run's recovery logic, which is designed to re-consume its own stash on the next successful attempt. Scoping the rollback to the current run's file list keeps the two recovery paths independent.
- **Use move semantics rather than copy for the restore**: Moving a file atomically removes it from the hidden directory and places it back at the canonical path in one operation. A copy-then-delete approach would leave a window where both copies exist, and if the process exited mid-copy the hidden directory would not be pruned cleanly. The move-with-copy-fallback pattern handles the rare cross-device case while keeping the common path atomic.
- **Make failure idempotent rather than preventing failure**: The underlying reason a checkout fails — a lock held by another process, a transient IO error — is outside the sync engine's control. Rather than trying to prevent or retry the failure here, the fix ensures the failure leaves no lasting side effects, so the next sync round can attempt bootstrap again from a clean state without any special recovery logic.

**✅ What Was Implemented**

- A new restore helper was added to `BootstrapMerge.ts` that moves each temporarily relocated file back to its original path, then removes the now-empty hidden directory. It mirrors the same move-with-copy-fallback pattern used when stashing files in the first place, ensuring symmetric behavior on both the forward and rollback paths.
- The checkout failure branch in `BootstrapMerge.ts` now calls this restore helper before returning the failure result, so a failed bootstrap is a true no-op from the working directory's perspective. Only files moved by the current run are restored; any remnants from a prior aborted run are left for their own recovery cycle.

**📁 FILES**
- `cli/src/sync/BootstrapMerge.ts`

### 05 · Trace identifier scoping strategy differs across CLI, VS Code, and IntelliJ `feature`

**⚡ Why This Change**

The developer questioned whether the ambient context machinery (originally written for the CLI) was justified in the VS Code extension and IntelliJ plugin, which only make single standalone backend requests rather than multi-step operations.

**💡 Decisions Behind the Code**

- **Ambient scope only where it earns its keep**: The VS Code extension fires three independent push calls (summary, plans, notes) from separate handlers, so wrapping each in its own scope produced a different identifier per call anyway — identical behavior to inline generation but with extra ceremony. Removing the wrappers eliminated complexity with no behavioral change.
- **IntelliJ gets no ambient machinery at all**: IntelliJ's plugin makes synchronous, standalone requests with no multi-call operation, no trace-aware logging, and no child-process spawn. A thread-local save/restore pattern would have been pure overhead and introduced a hygiene bug on pooled threads (setting null instead of removing the entry). The right-sized mechanism is a single function call per request.
- **One shared TypeScript module, two entry points**: Rather than duplicating the module or splitting it by platform, the developer added `newTraceparent()` as a second entry point to the existing shared module. This keeps the wire format identical across all surfaces while letting each caller use the mechanism appropriate to its context.

**✅ What Was Implemented**

- The shared trace module gained a `newTraceparent()` function for standalone one-shot callers, alongside the existing `currentTraceparent()` for code running inside an ambient scope. VS Code push and API services were simplified to call `newTraceparent()` directly in the header builder, removing four wrapper functions and their implementation-split pattern.
- The IntelliJ plugin received a new `TraceContext.kt` object with only the W3C id generation primitives and `newTraceparent()` — no thread-local, no ambient scope machinery, no save/restore pattern. Each outbound call mints its own identifier inline.
- The CLI retained full ambient scoping via `AsyncLocalStorage`: the CLI entry point, both git hooks, the queue worker, and the sync engine each establish a scope so that all log lines and backend calls within one operation share one identifier across process boundaries.

**📁 FILES**
- `cli/src/core/TraceContext.ts`
- `intellij/src/main/kotlin/ai/jolli/jollimemory/core/TraceContext.kt`
- `cli/src/Cli.ts`

### 06 · Trace identifiers must not be persisted to shared git history `bugfix`

**⚡ Why This Change**

The developer identified that trace identifiers were being stored as a field on commit summary objects, which then rode the orphan branch into GitHub and synced to every device — where the identifiers are stale and can never be used for analysis.

**💡 Decisions Behind the Code**

- **Ephemeral diagnostic data does not belong in permanent shared content**: A trace identifier is meaningful only to the operator who generated it and only while the operation is recent. Storing it in a field that gets committed to git history and synced across devices turns a useful ephemeral signal into permanent noise that can never be acted on. Removing it entirely was cleaner than trying to strip it at sync time.
- **Audit before assuming the leak is elsewhere**: The developer verified every injection point before concluding where the leak was. The hooks and sync engine were not the problem — the leak was in a data field, not a header, and it reached GitHub via the summary storage path rather than via any HTTP call.

**✅ What Was Implemented**

- The `summaryErrorTraceId` field was removed from the commit summary type and all four call sites that stamped it. The queue worker's error path, the summary regeneration flow, and the webview error banner lost the trace identifier display entirely; the banner retains its failure message and regenerate action.
- The governing principle was codified: a trace identifier is only worth sending where it can be analyzed (the Jolli backend). The audit confirmed that every `traceparent` header in the codebase targets Jolli backend endpoints only — the direct Anthropic SDK path and all git push/fetch operations to GitHub carry no header.

**📁 FILES**
- `cli/src/Types.ts`
- `cli/src/hooks/QueueWorker.ts`

### 07 · Vault path classifier extended to recognize migration metadata files `bugfix`

**⚡ Why This Change**

The sync engine's path classifier did not recognize the migration metadata file written by the storage engine during initialization. This caused the file to be treated as unowned, excluded from staging, and left as an untracked file that would collide with remote content during pull operations.

**💡 Decisions Behind the Code**

Fixing the classifier as a standalone change rather than working around the gap in each individual sync path keeps the fix precise and prevents the same file from being misclassified in future sync paths added later. A workaround at the staging call site would have left the classifier inconsistent and required every new path that touches staging to repeat the workaround.

**✅ What Was Implemented**

Added `"repo-migration"` as a recognized path kind in `VaultPathClassifier.ts`, with a corresponding case in the classifier's switch statement for `<repo>/.jolli/migration.json`. This single change propagates to all sync paths that use the classifier — staging, dirty-path detection, and the bootstrap merge walk — without any additional call-site changes.

**📁 FILES**
- `cli/src/sync/VaultPathClassifier.ts`

### 08 · Trace identifier stamping moved from generic utility to hook layer `refactor`

**⚡ Why This Change**

The developer noticed that the generic session/queue utility had been given responsibility for reading the ambient trace identifier and stamping it onto queue entries — a layering violation inconsistent with how the post-commit hook handled the same task inline.

**💡 Decisions Behind the Code**

- **Generic utilities should not know about domain-specific ambient state**: Baking a read of the ambient trace identifier into a queue helper couples an infrastructure utility to a cross-cutting concern, making it harder to test in isolation and surprising to future readers. The hook layer is the right owner because it is already the trace scope entry point — the identifier is available there by construction.
- **Consistency between the two hooks matters more than brevity**: The post-commit hook had always stamped inline; having the rewrite hook delegate to the utility created an invisible asymmetry. Making both hooks identical in their stamping pattern removes a source of confusion when reading or modifying either hook.

**✅ What Was Implemented**

- `SessionTracker.enqueueGitOperation` was reverted to be trace-agnostic: the trace identifier read and the conditional spread were removed, along with the import. The function is now a pure queue utility with no knowledge of trace concepts.
- Both git hooks now stamp the trace identifier inline at the point of constructing the queue entry object, matching the pattern already used by the post-commit hook. The rewrite hook stamps the identifier in both its amend path and its rebase loop.

**📁 FILES**
- `cli/src/core/SessionTracker.ts`
- `cli/src/hooks/PostRewriteHook.ts`
- `cli/src/hooks/PostCommitHook.ts`

### 09 · Log formatter updated to include trace identifier tag in output lines `feature`

**⚡ Why This Change**

With trace identifiers now flowing through the ambient context system, local debug log lines needed to carry the identifier so operators can correlate log output with backend records of the same operation.

**💡 Decisions Behind the Code**

- **Keep the formatter pure rather than reading ambient state internally**: Making the formatter read the ambient identifier directly would have coupled a general-purpose string-formatting function to the trace context system, breaking its testability and violating the single-responsibility principle. Passing the identifier as an explicit optional parameter preserves the existing test contract (all seven existing tests required no changes) while enabling the new behavior.

**✅ What Was Implemented**

- `formatLogMessage` received an optional fifth parameter for the trace identifier. When present, a `[trace=<id>]` tag is inserted after the module tag in the formatted line. The function remains pure and testable — the caller reads the ambient identifier and passes it explicitly rather than the function reading ambient state itself.
- The logger's internal dispatch function was updated to pass the current ambient trace identifier into `formatLogMessage` on every log call, so all log lines emitted inside a trace scope are automatically tagged without any change to call sites.

**📁 FILES**
- `cli/src/Logger.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:29 PM*