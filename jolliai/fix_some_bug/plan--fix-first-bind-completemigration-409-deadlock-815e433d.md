---
type: plan
slug: fix-first-bind-completemigration-409-deadlock-815e433d
---

# Plan: Fix first-bind `completeMigration` 409 deadlock (bootstrap-merge regression)

## Context

A fresh Memory Bank folder (`/home/foste/mbank2`, bound to a new Personal Space
private repo `personal-space-rv6xq7q`) never gets any content pushed. The first
sync showed **"Synced ✓"** in the UI, yet the private repo was empty; the second
sync surfaced an **HTTP 409** and the round went `offline`.

Observed in the debug log (post log-rotation, the surfacing rounds):

```
first-bind init at /home/foste/mbank2 (1 top-level entry, pre-init)
Unborn HEAD on 'main' with local content — running bootstrap merge
bootstrap-merge: done commit=47d8ebd reports=172 stashedSurvivors=0   ← 172 files committed LOCALLY
Legacy migration: alreadyMigrated=false docs=0 — skipping import
completeMigration: Sync backend returned 409 (will retry next round)
Legacy migration failed: completeMigration: Sync backend returned 409 — going offline
runRound end state=offline pushed=false pulled=false                  ← never reached push
```

Git state confirms it: `git -C /home/foste/mbank2 rev-list origin/main...HEAD` =
`0  1` — the 172-file bootstrap commit `47d8ebd` is **local-only**; `origin/main`
still holds just the GitHub auto-init commits.

The "first sync green, then 409" pattern is the two halves of the documented I10
failure mode: an earlier build **swallowed** the `completeMigration` failure and
reported a false "Synced ✓"; the I10-fixed build now surfaces the same failure as
a loud 409. The underlying failure is identical in both — the round never binds
and never pushes.

## Why this round never pushes (proximate cause)

`doRound`'s step order gates push behind the first-bind migration:

```
3b. ensureOnDefaultBranch (bootstrap merge — commits LOCALLY, does NOT push)
3c. first-bind migration        ← gate; failure does `return reportOffline(...)`
4.  pullRebase
7.  stageVault + commit + PUSH   ← the only place vault files reach the remote
```

With `docs=0` (empty legacy space), `runFirstBindMigration` takes the shortcut
that calls `tryCompleteMigration` directly (no push first). That call 409s, the
gate returns offline, and steps 4/7 never run. So **zero files are pushed** —
not because there was nothing to push, but because the round exited before the
push step.

## Root cause (why the 409, and why it's a deadlock)

`tryCompleteMigration`'s defer guard was:

```ts
if (!(await state.client.hasHead())) { /* defer until step 7 push creates HEAD */ }
const commitSha = await state.client.currentHead();
await backend.completeMigration({ commitSha, lockOwnerToken });
```

The real precondition for `completeMigration` is **"the `commitSha` I send is
already on the remote"** (the backend binds `metadata.vault` to it and must find
it in the Personal Space repo). The guard tested `!hasHead()` as a **proxy** for
that. The proxy was only ever correct because of a hidden temporal invariant:

> In the first-bind path, no commit is created before step 7's push — so
> "HEAD unborn" reliably meant "nothing on the remote yet."

**Bootstrap merge (a newer feature on this sync rework) broke that invariant.**
It commits the fresh-local vault in **step 3b** without pushing, producing a
state that never existed before: **HEAD born locally, but not on the remote.**
Now `hasHead()===true`, the guard skips the defer, and `completeMigration` is
called with the un-pushed `47d8ebd` → backend can't find it → **409**.

Because that 409 is fatal in this path, the round goes offline before step 7 —
and since the backend never flips `alreadyVaultBound`, **every** subsequent round
re-enters the same path with the same un-pushed HEAD and 409s again. A circular
wait → **deadlock**:

```
push (step 7)  ──needs──▶  migration gate passes
      ▲                              │
      └── commit on remote ◀──needs── completeMigration succeeds ──needs── commit on remote
                  └────────────────── needs push ───────────────────────────────┘
```

The escape hatch that was *supposed* to break this — defer when there's no
pushable HEAD, let step 7 push, then complete on the 7a retry — failed to trigger
because its trigger (`!hasHead()`) only recognized an unborn HEAD, not a
born-but-unpushed one.

## Fix

Test the **real** condition, not the proxy: defer whenever the current HEAD is
not yet reachable from `origin/<defaultBranch>` (covers both "unborn" and
"born-but-unpushed"). `GitClient.isAncestor` already exists for exactly this.

In `tryCompleteMigration` (`cli/src/sync/SyncEngine.ts`):

```ts
const defaultBranch = state.creds.defaultBranch;
const headBorn = await state.client.hasHead();
const headOnRemote =
    headBorn && (await state.client.isAncestor("HEAD", `refs/remotes/origin/${defaultBranch}`));
if (!headOnRemote) {
    // defer — HEAD unborn OR not yet pushed; doRound retries after step 7 push
    lockHolder.releaseInFinally = false;
    lockHolder.deferredCompletion = true;
    return { ok: true, deferred: true };
}
const commitSha = await state.client.currentHead();
await backend.completeMigration({ commitSha, lockOwnerToken });
```

This reuses the **existing** defer → step 7 push → step 7a retry machinery, so no
new push path is introduced:

1. defer → `runFirstBindMigration` returns `completionDeferred: true` → `doRound`
   does **not** early-return.
2. step 7 `stageVault + commit + push` uploads `47d8ebd` (push updates the local
   `origin/main` tracking ref).
3. step 7a retry → now `isAncestor("HEAD", "origin/main") === true` →
   `completeMigration(pushed sha)` → backend finds it → backing flips → `synced`.

No-regression reasoning for the other paths:
- **docs>0**: migration already pushes before completing → `headOnRemote` true →
  proceeds (no extra defer).
- **alreadyMigrated race (cloned)**: HEAD is the cloned head, already on remote →
  proceeds.
- **truly-empty remote (unborn / `origin/<default>` absent)**: `isAncestor`
  returns false (safe-refuse) → defer, same as before.

Also: removed the stale `/* v8 ignore */` around the old guard (the defer block
is now genuinely reachable and tested) and documented the bootstrap→migration
coupling invariant inline so the next editor sees it.

## Tests

`cli/src/sync/SyncEngine.test.ts`:

- **New regression test** — "defers completeMigration when HEAD is born but not
  yet pushed (bootstrap-merge 409 deadlock fix)": `docs=0`, `hasHead: () => true`,
  `isAncestor` returns `false` on the gate call then `true` on the 7a retry.
  Asserts the round is `synced` (no 409 offline), `completeMigration` called
  exactly once (on the retry), and `isAncestor` was consulted.
- **Updated 8 existing tests** that relied on the unrealistic mock default
  (`hasHead:true` + `isAncestor:false`) while asserting `completeMigration` was
  called. In each scenario the HEAD genuinely *is* on the remote (post
  migration-push, or freshly cloned), so they now set `isAncestor: () => true`.
  These tests had been encoding the *pre-fix* behavior as "expected" — the
  failures on apply are what exposed that.

## Verification

- `npm run lint -w @jolli.ai/cli` — clean.
- `npm run typecheck -w @jolli.ai/cli` — clean.
- `src/sync/` suite: 834/834 pass (the lone `GitClient` failure is the
  environmental `safe.bareRepository='explicit'` machine config, reproduced on a
  clean checkout; passes with `GIT_CONFIG … safe.bareRepository=all`).
- Full `--coverage` gate to confirm 97%/96% thresholds before commit.

## Immediate recovery for the stuck `/home/foste/mbank2`

The deadlock can't self-heal on the old build. To unstick it (and to validate the
fix end-to-end on the rebuilt extension), push the local commit so the backend can
find it:

```
git -C /home/foste/mbank2 push origin main
```

Then the next sync's `completeMigration(47d8ebd)` resolves against the now-pushed
commit → backing flips → steady state. With the fix installed, a fresh first-bind
no longer needs this manual step.

## Lessons (carry into future sync work)

- **Test the real condition, not a local proxy for a remote state.** `!hasHead()`
  stood in for "commit is on the remote"; the moment a new path created a local
  commit without pushing, the proxy lied.
- **Make cross-step invariants explicit.** "Nothing commits before step 7's push"
  was an unwritten assumption coupling bootstrap merge (step 3b) to the migration
  guard (step 3c, ~150 lines away). Now documented inline.
- **Cover integration seams, not just units.** Bootstrap merge and first-bind
  migration were each tested in isolation; the seam where bootstrap creates a HEAD
  that migration consumes — with an *unpushed* HEAD — had no end-to-end test. The
  new regression test closes that gap.
