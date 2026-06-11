---
type: plan
slug: vscode-plugin-transient-shamir-cffadea0
---

# Personal Memory Bank — Cross-Device Sync for the VS Code Plugin

---

# Part 1 — Requirements

## 1.1 We're trying to solve

Two devices, same user. Today the Jolli VS Code plugin ([`~/jolli/jolliai/vscode/`](~/jolli/jolliai/vscode/)) writes to a **team-shared** JM Space, and the CLI ([`~/jolli/jolliai/cli/`](~/jolli/jolliai/cli/)) writes commit summaries locally. A developer working on a laptop and a desktop has no friendly way to keep a personal KB (commit summaries, plans, notes) in sync — pushing to the team space leaks to teammates; not pushing means the desktop machine never sees what the laptop produced.

## 1.2 Success criteria

1. **Cross-device sync works without leaking to teammates.** Each user's KB stays private to them.
2. **The user never merges text by hand.** No `.conflict.md` companion files, no inline `<<<<<<<` markers in any file the user is asked to edit, no three-button "Accept AI / Use mine / Use theirs" merge dialogs. The hardest action the user is ever asked to perform is a **binary** "Use mine / Use theirs" pick — optionally after viewing a read-only diff to inform the choice — and only rarely.
3. **External sync tools (iCloud / Dropbox / OneDrive / Syncthing) remain a first-class fallback.** Users without a Jolli account, or users who prefer their own backend, can disable Jolli sync and point the same folder at an external tool with **zero client changes**.
4. **The legacy JM push API keeps working** for older plugin versions. No server-side data migration; no breaking the existing flow.
5. **Personal-scale only.** This plan does not target enterprise vault sizes, real-time co-editing, or multi-writer-per-device scenarios.

## 1.3 Out of scope for v1

- **End-to-end encryption.** Inherits Personal Space's at-rest protection only.
- **Per-file version history with rollback UI.** Server keeps a monotonic version; future UI can expose it.
- **Realtime sync over websocket / SSE.** v1 is **polling-only**.
- **Block-level delta uploads.** All uploads transfer the whole body. v2 may add chunked upload for documents only; binary files always whole-file PUT.
- **Deletion-recovery UI.** Server-side soft delete is in v1; web UI for "recently deleted KB files" is v2.
- **"File in use" detection.** A VS Code plugin can't reliably observe whether other applications hold a file open.
- **Concurrent multi-device sync.** v1 assumes the user is primarily active on one device at a time. Conflicts arising from offline-then-online ("I edited at home, now I'm syncing from the office") are the design's target — these the pyramid resolves. But v1 does **not** promise a smooth experience when both devices are sync-active at the same moment (both watchers running, both push queues draining). Concurrent pushes serialize naturally via 409s; the pyramid handles whatever falls through. No `.jolli/lock` between devices, no real-time presence signal, no "Device A is currently editing" awareness. If the user really runs two devices simultaneously, the system stays correct (eventual consistency, no data loss) but the experience is not tuned for it.

## 1.4 Hard constraints (not negotiable in v1)

- **No new schema column.** Reuse the existing Personal Space (`isPersonal: true`).
- **The client repos are off-limits.** Per [`feedback_no_jollimemory_edits.md`](feedback_no_jollimemory_edits.md), this repo ([`~/jolli/jolli-338/`](~/jolli/jolli-338/)) does not modify `~/jolli/jolliai/vscode/` or `~/jolli/jolliai/cli/`. The plan describes a contract the client team owns.
- **Plain files on disk.** No SQLite, no opaque containers. Atomic writes (write-temp + rename). Portable JSON — no device-local absolute paths in any synced file.

---

# Part 2 — Concepts

## 2.1 The model

```
Device A (laptop)  ──sync──  Personal Space (Jolli cloud)  ──sync──  Device B (desktop)
```

Personal Space (`isPersonal: true`, already in the schema) **is** the cloud-side KB store. Both devices sync against it independently; there is no device-to-device replication. The server arbitrates writes; the client owns merge.

## 2.2 Vocabulary

| Term | Definition | Who derives it |
|---|---|---|
| **Memory Bank** | The folder containing one user's KB content. One per user in Personal Space; one per user on disk under `localFolder`. | Auto-created on first push. |
| **`repoIdentity`** | Opaque string identifying a repo. For git: typically `https://github.com/owner/repo`, normalized by reusing the existing JM repo-binding logic in [`backend/src/model/JolliMemoryRepoBinding.ts`](backend/src/model/JolliMemoryRepoBinding.ts). For non-git workspaces: a UUID generated at first init and stored in `.jolli/`. | Client. Server treats as passthrough — never parses. |
| **`repoFolderName`** | Filesystem-safe encoding of `repoIdentity`. Used as folder name on disk and in cloud. Recommended: `<sha256-prefix-8>-<slug>` → e.g. `a3f2c1-owner-repo`. Cannot equal `repoIdentity` directly because `/` and `:` are illegal as folder names. | Client. Deterministic — every device computes the same name from the same identity. |
| **`branchFolderName`** | Filesystem-safe encoding of raw branch name. Recommended: `/` → `^`. E.g. `feature/JOLLI-1336` → `feature^JOLLI-1336`. **Why `^`:** per `git check-ref-format`, `^` is **forbidden** in git branch names; it's legal in filenames on Unix and Windows. Using a character that can't appear in the original makes the encoding **collision-free** — no two distinct branches can map to the same folder name. (`__` was an earlier option but a branch literally named `foo__bar` would collide with `foo/bar`.) | Client. Server sees branch as just a path segment. |
| **`baseVersion`** | The row version the client believes is current when issuing a write. Server compares against actual current version; mismatch returns 409. | Client tracks it from the last successful read. |
| **`cursor`** | Composite `(updatedAt, id)` tuple from the `Doc` table. Marks how far the client has consumed the change feed. **Scope: one cursor per `(userId, orgId, repoIdentity)`** — i.e., one cursor per per-repo Memory Bank. Not per file (too granular, too many entries) and not per user (different repos sync at different cadences and shouldn't share progress). A user with N repos has N independent cursors, each persisted in that repo's own `.jolli/sync-state.json`. | Server emits via Cap 1 `nextCursor`; client persists per-repo. |

## 2.3 Cloud-side layout

```
Personal Space (the user's)
└─ Memory Bank/                          ← stable root folder, one per user
   ├─ a3f2c1-owner-repo/                 ← repoFolderName; row keyed server-side by repoIdentity
   │  ├─ main/                           ← branchFolderName
   │  │  └─ summaries/<commit>.md
   │  └─ feature^JOLLI-1336/             ← raw branch was `feature/JOLLI-1336`
   │     └─ summaries/<commit>.md
   ├─ 9be481-some-other-project/
   └─ 271fdc-non-git-workspace/          ← no remote → repoIdentity is a UUID
```

All folders identified by **stable ID, not by name**. A user manually creating a folder named "Memory Bank" cannot collide with the plugin's folder. User-authored docs in Personal Space sit alongside, unaffected.

## 2.4 Disk-side layout

```
<localFolder>/                                ← VS Code user-level setting; one per user
├── a3f2c1-owner-repo/                        ← <repoFolderName>, auto-created on first push
│   ├── .jolli/                               ← per-repo metadata (NOT per branch)
│   ├── main/                                 ← <branchFolderName>
│   │  ├── summaries/<commit>.md              ⇅ uploaded
│   │  ├── plans/<id>.md                      ⇅ uploaded
│   │  └── notes/<id>.md                      ⇅ uploaded
│   └── feature^JOLLI-1336/
│      └── summaries/<commit>.md
└── 271fdc-non-git-workspace/
    └── ...
```

`localFolder` is **a VS Code user-level (global) setting**, not workspace-level — every workspace points at the same root. This is what makes the "default pull everything" flow coherent (see §3.1). The user can point it at any path: inside a workspace, under iCloud Drive / Dropbox / Syncthing (external-sync backend), or a user-level directory.

`.jolli/` is **per-repo, not per-branch.** The branch list is one field inside `manifest.json`.

## 2.5 The `.jolli/` split

| File | Lifecycle | Why this side |
|---|---|---|
| `manifest.json` | **Server-coupled** but **not uploaded as a file body.** Client regenerates it from on-disk inventory after each sync round. It's a cache; if deleted, next sync rebuilds it. Fields: `syncedHash` per file, `size`, `contentType`, `repoIdentity`, branch list. | Inventory is purely derivable from on-disk content; uploading it would be redundant. |
| `flags.json` | **Server-coupled.** Hydrated from per-file flag metadata that rides on every capability 1 change-feed entry. Client never invents flags locally. Fields: `lastMergeSummary`, `lastMergeModel`, `concurrentlyDeletedElsewhere`, `orphaned`. | Flags are server events the client wouldn't generate without server input. |
| `sync-state.json` | Device-local. `cursor`, last-sync timestamp, scope settings. | Per-device bookkeeping; meaningless on another device. |
| `index.json`, `transcripts/`, `lock` | Device-local. Search cache, raw AI session text, sync mutex. | Single-device by nature. |

The contract is the **server-coupled vs device-local split**. Exact JSON shapes are implementation detail.

## 2.6 The conflict pyramid (concept)

Three tiers. Higher tiers only fire when lower tiers fail:

1. **Mechanical merge.** Client runs 3-way diff-match-patch on `(base → local)` and `(base → server)`. Non-overlapping hunks → silent merged write.
2. **AI merge.** Overlapping hunks → LLM call (direct or proxied through capability 7) returns merged body + plain-language merge summary. Body written to disk silently; summary stored as metadata.
3. **Side-pick.** AI unreachable or output flagged as garbage → user sees a single `[Use mine] / [Use theirs]` prompt. Never a text-merge task.

The user only sees UI in Tier 3, and even then it's binary. Details and per-type policy are in §3.3.

## 2.7 Four sync states

The plugin's status indicator always shows exactly one. No modals or progress bars in the common path.

| State | Meaning |
|---|---|
| `✓ Synced` | Local and server agree; no pending writes. Includes silent Tier-2 AI merges. |
| `↻ Syncing…` | Push or pull in flight, including in-flight AI merges. |
| `⚠ N conflicts` | N files reached Tier 3 and need one-tap resolution. |
| `○ Offline` | Network unreachable; changes queued locally. |

## 2.8 Role split: plugin and CLI are sync peers

Plugin and CLI have **equal sync capability**. They differ in **lifecycle**, not in **what they can do**:

| | VS Code plugin | CLI |
|---|---|---|
| Lifecycle | Long-running while VS Code is open | Short-lived per invocation |
| Filesystem watcher | ✅ | ✗ (not needed for short-lived process) |
| Periodic polling | ✅ | ✗ (one-shot per invocation) |
| Sync round (pull → merge → push, capabilities 1–6) | ✅ | ✅ |
| Conflict pyramid Tier 1 (diff-match-patch) | ✅ | ✅ |
| Conflict pyramid Tier 2 (AI merge, direct or capability 7) | ✅ | ✅ |
| Conflict pyramid Tier 3 (side-pick — needs UI) | ✅ | ✅ when stdin is a TTY (interactive terminal prompt); ✗ otherwise — flags file, defers to next interactive run or plugin (see below) |
| Writes content files (`summaries/`, `plans/`, `notes/`) | ✅ | ✅ |
| Writes `.jolli/manifest.json`, `.jolli/flags.json`, `.jolli/sync-state.json` | ✅ | ✅ |
| UI (settings, status, sidebar, Tier-3 prompts) | ✅ | ✗ (terminal output only) |

**Shared sync core.** Both consume a common library — change detection, three-state hash bookkeeping, the conflict pyramid (Tier 1 + Tier 2), push/pull primitives against the seven capabilities, `.jolli/` reader/writer with lock acquisition. The plugin wraps it in a long-running service with a watcher and polling. The CLI wraps it in a one-shot "do one round, exit" driver.

**Coordination via `.jolli/lock`.** Because both write to `.jolli/manifest.json` / `flags.json` / `sync-state.json`, each sync round acquires an advisory file lock (POSIX `flock`, Windows equivalent). On contention: CLI waits up to 10 seconds then exits with a warning ("sync in progress on another process — will retry on next invocation"); plugin reschedules its next poll tick. Lock scope is **narrow** — only the sync round, not content-file writes. Content files (`summaries/<commit>.md` etc.) are handled by atomic writes; if CLI and plugin happen to write the same path with the same content, no harm done.

**Tier 3 in CLI.** Two modes depending on whether stdin is a TTY (`process.stdin.isTTY`):

**Interactive mode** (TTY — typically `jolli sync` run manually, or post-commit hook from an interactive shell). CLI prompts in the terminal:

```
⚠ notes/foo.md was edited on another device since last sync.
   local:   modified just now, 12 lines, hash a3f2…
   server:  modified 18 hours ago, 8 lines, hash 9c1e…
   (Tier 1 + Tier 2 both failed; AI merge unavailable or produced garbage)

Resolve: [m] use mine  [t] use theirs  [v] view diff  [s] skip and resolve later
> _
```

User input feeds back into the sync round just like the plugin's UI:
- `m` → Cap 3 upload with `baseVersion = 409.currentVersion`
- `t` → write server body to local disk
- `v` → display unified diff (`git diff`-style, mine vs theirs) through `$PAGER` (defaults to `less`); on exit, re-display the prompt. **For binary files**, `v` is hidden — terminal can't show binary diff usefully; user sees only `[m] / [t] / [s]`.
- `s` → set `pendingTier3: true`, continue with next file

The `[v] view diff` option is **inspection-only** — it shows what differs between the two sides so the user can pick informedly. It does **not** open the file with inline conflict markers, and the user is never asked to edit a merged text. The "users never read diff markers to merge" principle (see §3.3) is unbroken: this is a read-only view to inform a binary side-pick.

**Non-interactive mode** (no TTY — post-commit hook in a script, CI pipeline, headless agent). CLI cannot prompt, so it falls back to the safe path:
1. CLI leaves the local file in pre-merge state on disk (does **not** overwrite).
2. CLI sets `pendingTier3: true` (with the conflicting server body cached) on that file's entry in `flags.json`.
3. CLI continues processing other files; exits with non-zero status indicating "manual resolution pending."

Pending Tier-3 flags are resolved at the next opportunity: either the plugin's next run (preferred when VS Code is in use), or the next `jolli sync` invocation in an interactive terminal (the user can run this explicitly to clear backlog).

This makes CLI a **fully independent sync peer**. Users who never open VS Code can sync entirely via CLI — they just need to occasionally run `jolli sync` from an interactive terminal to drain any Tier-3 backlog accumulated by non-interactive invocations.

---

# Part 3 — Flows

## 3.1 First-time setup

After the user opts in for the first time on a new device:

1. Plugin discovers cloud state via capability 6 (manifest snapshot).
2. **Defaults to pulling everything.** Single prompt:
   > *"Sync your Personal Space knowledge base? (N files across M workspaces)"*
   > *[Sync Now] [Skip]*
3. All per-repo Memory Banks pull into `<localFolder>/<repoFolderName>/`, **including workspaces the user hasn't opened in VS Code yet** — those sit ready for when the user opens them later.
4. If the user has set a selective sync scope in settings, only the in-scope subset pulls.

Workspaces the user creates locally with no matching cloud Memory Bank simply start fresh; the first push (capability 3) auto-provisions a new per-repo Memory Bank subfolder server-side. Provisioning is owned by three idempotent helpers — see §4.3.

## 3.2 The sync cycle

Push/pull loop: pull changes since the last seen cursor, apply them (merging where needed), then push anything local-only, then advance the cursor. Failures fail-soft — local writes always succeed and queue; sync auto-resumes on reconnect.

```mermaid
flowchart TD
    Start([Sync tick<br/>poll timer OR local change OR reconnect]) --> Pull["Cap 1: list changes<br/>since cursor"]
    Pull --> HasRemote{Remote<br/>changes?}
    HasRemote -- no --> PushPhase
    HasRemote -- yes --> Iterate[For each entry]
    Iterate --> EntryType{Entry type}
    EntryType -- "create / update" --> FetchBody["Cap 2: fetch body"]
    EntryType -- move --> LocalRename[Rename local in place<br/>preserve hash + flags]
    EntryType -- tombstone --> LocalDelete[Delete local file]
    FetchBody --> LocalState{Local edited<br/>since last sync?}
    LocalState -- no --> Apply[Write server body to disk<br/>atomic temp+rename]
    LocalState -- yes --> Tier1{Tier 1<br/>diff-match-patch}
    Tier1 -- "clean hunks" --> Apply
    Tier1 -- overlapping --> Tier2{Tier 2 AI merge<br/>direct key OR Cap 7}
    Tier2 -- "success + guards" --> Apply
    Tier2 -- "fail / garbage" --> Tier3["⚠ Tier 3<br/>side-pick"]
    Tier3 -- "Use theirs" --> Apply
    Tier3 -- "Use mine" --> UploadMine["Cap 3 with<br/>baseVersion = 409.currentVersion"]
    Apply --> UpdateFlags[Update flags.json<br/>from entry metadata]
    LocalRename --> UpdateFlags
    LocalDelete --> UpdateFlags
    UploadMine --> UpdateFlags
    UpdateFlags --> Iterate
    Iterate -- done --> PushPhase[Push phase]
    PushPhase --> LocalQueue{Local-only<br/>changes queued?}
    LocalQueue -- no --> Advance[Advance cursor]
    LocalQueue -- yes --> PickOp{Op type}
    PickOp -- "create / edit" --> Cap3["Cap 3: upload"]
    PickOp -- delete --> Cap4["Cap 4: delete"]
    PickOp -- "rename (coalesced)" --> Cap5["Cap 5: move"]
    Cap3 --> Resp{Server<br/>response}
    Cap4 --> Resp
    Cap5 --> Resp
    Resp -- "200 OK" --> NextQueued[Next op]
    Resp -- "409 stale" --> Tier1
    Resp -- "404 movedTo" --> Retarget[Retarget at new path]
    Retarget --> Tier1
    NextQueued --> LocalQueue
    Advance --> Status["✓ Synced"]
    Status --> End([Wait for next tick])
    Pull -. "network down" .-> Offline["○ Offline"]
    Cap3 -. "network down" .-> Offline
    Cap4 -. "network down" .-> Offline
    Cap5 -. "network down" .-> Offline
    Offline -. reconnect .-> Start
```

Reading guide: top half is **pull-then-merge**; bottom half is **push-with-409-feedback**. Tier 1 is the pivot — both pull and push-409 paths funnel into it. Only Tier 3 ever produces a `⚠`.

## 3.3 Conflict resolution

**Users never merge text by hand.** The pyramid never asks the user to read inline `<<<<<<<` markers in their file, or to edit a 3-way merged body, or to copy hunks between versions. Tier-3 may show a **read-only** diff view to help the user pick a side — but the user's action is always a **binary choice** (Use mine / Use theirs), never a merge. The pyramid expanded:

| Tier | Trigger | Behavior | User sees |
|---|---|---|---|
| **1. Mechanical merge** | Both sides edited since the common base | Client runs 3-way diff-match-patch. Non-overlapping hunks → merged body written through. | Nothing. `✓ Synced` stays. Majority of real-world conflicts. |
| **2. AI merge** | Mechanical merge fails (overlapping hunks) | Two routes: (a) personal LLM key configured → client calls LLM directly; (b) no key → calls capability 7. Either returns `{ mergedBody, mergeSummary }`. Body written to disk normally; if the file is open and dirty, VS Code's native "file changed externally" dialog handles it (plugin adds no parallel UI). | Nothing in the common case. Optionally a "recently auto-merged (N)" sidebar entry lists Tier-2 resolutions with their plain-language merge summaries. **No diff view, no historical bodies.** If unhappy, user edits the file by hand — next sync uploads the correction. |
| **3. Side-pick** | (a) AI call fails (network/HTTP/timeout), **or** (b) output guards flag obvious garbage: empty body, starts with refusal token (`"I cannot"`, `"I'm sorry"`), length <10% of shorter input, or JSON content that doesn't parse. No semantic quality checks. | Non-modal prompt with **four options**: `[Use mine]` / `[Use theirs]` / `[View diff]` / `[Skip]`. `View diff` opens a **read-only** side-by-side view of mine vs theirs (plugin: VS Code's `vscode.diff` command; CLI: unified diff through `$PAGER`). After viewing, the user returns to the prompt and picks a side. **No editing in the diff view, no inline conflict markers in the file body.** | `⚠ N conflicts`. The only path that requires user action — the action is **binary pick** (optionally informed by viewing the diff), never text-merging. |

**Per-type policy:**

| Type | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Markdown / text-like | diff-match-patch 3-way | LLM merge | Side-pick |
| `manifest.json` (plugin-owned) | Regenerate from current file set on disk | — | — |
| `flags.json` (plugin-owned) | Never regenerate locally; only write what change feed delivers | — | — |
| Binary / other | Last-modified-wins by server timestamp | — | — |

**Tier-3 mechanics:**

- **"Use theirs"** does not upload. The client already has the server body (it arrived in the 409 response that triggered the pyramid). Write to disk; advance synced-hash to match server.
- **"Use mine"** uploads local body via capability 3 with `baseVersion` set to the **currentVersion returned by the 409** (not the stale base that triggered the conflict). Upload now matches and writes through.
- If two devices race their "Use mine" picks, second pick gets 409 and re-enters the pyramid. Converges; no special-casing.

**Trade-off vs Obsidian:** Obsidian leaves a `.conflict.md` companion file you can audit. We don't. The cost is LLM cost per Tier-2 conflict (bounded by overlapping-edit rate; Tier 1 absorbs most), AI hallucination risk (mitigated by the plain-language merge summary + the merged file being editable on disk — bad merges fixed by hand-editing), and more conflict-prone offline operation (acceptable — user always has a clear pick-a-side path).

## 3.4 Structural edge cases

| Conflict | Rule | Why |
|---|---|---|
| Two devices generate the same summary for the same `(repoIdentity, commitHash)` | First-writer-wins. Partial unique index on `(memoryBankFolderId, repoIdentity, commitHash)` where `commitHash IS NOT NULL` — second push 200 no-op. | LLM input is identical; second push is wasted work, not a conflict. |
| Two devices race to provision the per-repo Memory Bank subfolder | `ensureMemoryBankRoot` and `ensureMemoryBankForRepo` are idempotent (partial unique indexes); both converge to the same folder id. | Removes the bootstrap race without locks. |
| Edit on one device + delete on another | Decided by `baseVersion` causality. **Delete-after-edit** → delete wins. **Edit-after-delete** → edit wins. **Truly concurrent** → edit wins; `concurrentlyDeletedElsewhere: true` propagates cross-device; clients render a small badge but **do not** show the deleted version. User can re-delete with one click or keep editing (flag clears on next sync). | Wall-clock timestamps aren't enough — causal order is. The flag is metadata, not a ghost file. |
| Rebase / force-push orphans a commit's summary | Memory stays in the KB as "unattached." Nightly reconciler tags `orphaned: true` after 7 days; sidebar shows "Orphaned memories (N)" on every device. | Memories are valuable independent of the commit they attached to; silent rebase deletion is the worst outcome. |
| Rename A→B + edit A (concurrent) | **Rename-first:** Device 2's edit at A returns 404 + `movedTo: B`; client retargets at B and re-enters pyramid (usually Tier-1 clean). **Edit-first:** Device 1's rename returns 409 with A's current body; client drops the rename or retries. | Path change isn't content discard; redirect the edit. |
| Rename A→B + delete A | **Delete-first** → rename returns 404; client cancels. **Rename-first** → delete returns 404 + `movedTo: B`; client surfaces Tier-3 "renamed to B — delete B / keep B." | Delete-after-rename is ambiguous. |
| Two devices rename A to different targets (A→B vs A→C) | First-writer-wins. Loser gets 409 + current state. Client surfaces Tier-3 "moved to B on another device — move to C / keep at B." | Both intents reasonable; user picks. |

## 3.5 CLI write + sync flow

CLI writes its content file, then runs a one-shot sync round before exiting. It is a full sync peer; it does not wait for the plugin.

```
git commit
  │
  ▼
CLI post-commit hook
  │
  ├──► reads ~/.jolli/jollimemory/config.json (auth, unchanged)
  ├──► generates commit summary
  ├──► writes <localFolder>/<repoFolderName>/<branchFolderName>/summaries/<commit>.md (atomic)
  │
  ▼
CLI sync round
  │
  ├──► acquire .jolli/lock   (timeout 10s; on contention → exit with warning, file stays on disk)
  │
  ├──► PULL:  Cap 1 (list changes since cursor)
  │           for each remote entry:
  │             - tombstone   → delete local file, update flags.json
  │             - move        → rename local in place, update flags.json
  │             - create/update → Cap 2 fetch body, apply per §3.3 pyramid:
  │                                Tier 1 / Tier 2 succeed → write to disk
  │                                Tier 3 needed          → set pendingTier3 flag, skip file
  │
  ├──► PUSH:  scan local-only changes (the summary just written, plus any
  │           drift from §3.6); for each:
  │             - new/edit → Cap 3
  │             - delete   → Cap 4
  │             - rename   → Cap 5
  │           on 409 → pyramid (same Tier rules as PULL)
  │
  ├──► advance cursor; update .jolli/manifest.json + .jolli/flags.json + .jolli/sync-state.json
  └──► release .jolli/lock
  │
  ▼
CLI exits  (exit code 0 = clean; non-zero if Tier-3 pending or network failed)
```

**Auth missing** → CLI logs "sync skipped (no Jolli auth configured)" and exits 0; file stays on disk. Next CLI run, or plugin startup, will retry once auth is in place.

**Network unreachable** → CLI logs warning, exits 0; file stays on disk; §3.6 startup discovery scan (or the next CLI / plugin invocation) reaches the cloud later.

**Plugin is the bigger consumer of the pull path.** CLI's typical workload is "one new commit summary"; pulling all unseen remote changes from another device is incidental work CLI happens to do while it's connected. Plugin still runs continuously and remains the primary mover of cloud-to-disk state.

## 3.6 Startup discovery scan

On plugin launch, before the live watcher takes over, reconcile against `manifest.json`:

```
For each file under <localFolder>:
  - File on disk, not in manifest         → enqueue Cap 3 upload
    (typical: CLI wrote a summary while plugin wasn't running)
  - Manifest entry, no file on disk       → enqueue Cap 4 delete
    (typical: user deleted from outside VS Code while plugin was off)
    (only if never observed in this session — else it's already handled)
```

This completes the CLI-without-plugin handoff: files written between sessions reach the cloud on the next plugin launch.

---

# Part 4 — Implementation plan

## 4.1 The seven sync capabilities (API contract)

Names and one-liners. Exact endpoint paths and verbs are implementation choice (RESTful `PUT /files/{path}` or RPC `POST /upload`, either is fine).

| # | Name | Direction | Carries |
|---|---|---|---|
| **1** | List changes since a cursor | Pull | `cursor` → metadata for create/update/move/tombstone since cursor; per-entry flags; `nextCursor` |
| **2** | Fetch one file's body | Pull | `path` → `{ body, version, hash }` |
| **3** | Upload one file | Push | `{ path, body, baseVersion, contentType }` |
| **4** | Delete one file | Push | `{ path, baseVersion }` → tombstone |
| **5** | Move/rename one file | Push | `{ fromPath, toPath, baseVersion, body?, contentType? }` |
| **6** | Manifest snapshot | Pull (bulk) | full path→metadata map; equivalent to "list since cursor=0" |
| **7** | AI merge (proxy) | Push-time | `{ base, mine, theirs, contentType }` → `{ mergedBody, mergeSummary, model, qualitySignal }` |

**Common rules:**

- Every capability is **scoped to `(userId, orgId, repoIdentity)`**. `orgId` is injected by tenant middleware; `repoIdentity` selects the per-repo Memory Bank; branch is just a path segment within.
- Capabilities 3, 4, 5 are writes; all take `baseVersion`; stale → 409 + current state.
- Path-traversal validation: every path argument (`path`, `fromPath`, `toPath`) constrained to inside the caller's Memory Bank.
- Owner check on every endpoint: `apiKeyCreatedById === space.ownerId`, reusing `isInaccessiblePersonalSpace` at [`backend/src/dao/SpaceDao.ts:287-289`](backend/src/dao/SpaceDao.ts#L287-L289). No new API-key scope.

### 4.1.1 Capability 1 — List changes since a cursor

Server returns metadata only (bodies fetched separately via Cap 2). Each entry carries server-authoritative flags (`lastMergeSummary`, `lastMergeModel`, `concurrentlyDeletedElsewhere`, `orphaned`) so the client updates `flags.json` without an extra round trip. Move entries carry `{ fromPath, toPath, newVersion }`.

**Cursor implementation (v1):** the cursor is `(updatedAt, id)`, **scoped per per-repo Memory Bank** (see §2.2). The cursor is not global to a user — each `repoIdentity` has its own. Cap 1 takes the caller's `repoIdentity` (in the URL or header) plus the cursor for that repo and returns only changes within that scope. Query:

```sql
SELECT FROM docs
WHERE space_id = <personalSpaceId> AND repo_folder = <repoFolderName>
  AND (updated_at, id) > cursor
ORDER BY updated_at ASC, id ASC LIMIT N
```

Soft-deleted rows surface as tombstones; renamed rows surface as moves (path column changed, row id stable). No new audit/event table — `Doc`'s monotonic fields suffice for personal-scale sync.

**Invariant:** any server-side process that modifies a row's flags without changing the body **must bump `updatedAt`**, or flag-only updates (e.g., the nightly orphan reconciler) won't propagate. Enforce via the DAO method that writes flags.

### 4.1.2 Capability 2 — Fetch one file's body

Trivial: `path` → `{ body, version, hash }`.

### 4.1.3 Capability 3 — Upload one file

For **text-like** content: matching `baseVersion` → write through; stale → 409 + `{ currentVersion, currentBody }`.

For **binary** content: unconditional write with server-clock last-modified-wins; `baseVersion` ignored.

**Server-side sanity check:** if `path` ends in a known text extension (`.md`, `.txt`, `.json`, `.py`, `.ts`, `.tsx`, `.js`, `.jsx`, `.yml`, `.yaml`, `.toml`, `.html`, `.css`, `.sh`, `.sql` — implementation maintains the list), the server rejects `contentType: binary` with 400. Defends against a client bug accidentally marking markdown as binary and triggering silent overwrites.

**Brand-new files:** client omits `baseVersion` (or sends `null`); server creates iff no row exists at `path`, else 409.

### 4.1.4 Capability 4 — Delete one file

Matching `baseVersion` → soft delete + tombstone, return new tombstone version. Stale → 409 + `{ currentVersion, currentBody, deletedAt }`. If the row was renamed since the deleter's last pull → 404 + `{ movedTo, currentVersion }`.

### 4.1.5 Capability 5 — Move/rename one file

Server looks up `fromPath`; missing → 404 (or 404 + `movedTo` if previously renamed). Validates `baseVersion`; stale → 409 + current state at `fromPath`. Validates `toPath` is unoccupied; occupied → 409 + current state at `toPath`.

On success: atomically updates path to `toPath`, bumps version, **preserves row id, version chain, and all server-authoritative flags**. Optional `body` field supports rename-with-edit in one call. Emits a `move` entry in the change feed (not delete+create). Cross-branch moves work naturally; branch is just a path segment.

### 4.1.6 Capability 6 — Manifest snapshot

Full path → metadata map. Used by §3.1 (first-time setup) and drift detection. May be equivalent to "list since cursor=0".

### 4.1.7 Capability 7 — AI merge (proxy only)

Only invoked when the user has no personal LLM key. Server runs a **single-shot LLM call** (not a full agent loop) with a fixed prompt:

> *"Merge these two `<contentType>` texts faithfully. Preserve both sides' content where they don't conflict. For true conflicts, prefer the more specific or more recent-seeming wording. Produce two outputs — the merged body, and a short plain-language merge summary describing what differed between the two sides and why the merge resolved each difference the way it did."*

Returns `{ mergedBody, mergeSummary, model, qualitySignal }`. Merge summary persists as metadata via the subsequent Cap 3 upload and surfaces cross-device in Cap 1 entries.

Reuses [`backend/src/agents/JolliAgentHandler.ts`](backend/src/agents/JolliAgentHandler.ts) and the `AgentHubTools` family. Billing/metering of proxy invocations is out of scope.

## 4.2 Client-side modules (plugin)

A new `MemoryBankSyncService` owns the full sync engine:

- **Filesystem watcher** on `localFolder`, with self-trigger suppression: before every sync-engine write, push `(absolutePath, sha256(body))` onto an in-memory recent-writes set with 5 s TTL. When a watcher event fires, hash file content and check the set — `(path, hash)` match → drop event. Delete events have no hash to match and pass through.
- **Rename detection.** Watcher coalesces `delete A + create B` into a single move event when **both**: (a) create lands within 500 ms of delete, and (b) B's content hash equals A's last-known synced hash. Otherwise degrades to delete + create.
- **Change-detection bookkeeping.** Three states per file: local hash / synced hash / server hash. `synced_hash` in `manifest.json`, `cursor` in `sync-state.json`.
- **Push queue** with retry/backoff. Survives network being down.
- **Push reads live from disk; never sends a buffered snapshot.** When a queued push item is about to send, the engine re-reads the file from disk and uses that as the body. `baseVersion` is the last server version this engine acknowledged for the file (recorded in `manifest.json` alongside `syncedHash`, populated by the most recent successful pull or push for this file). Two consequences:
  1. A queue entry isn't "push body B" — it's "consider pushing whatever's currently at path P." If the user saves more edits between queue time and send time, those edits go up in this round (no stale push).
  2. If at send time the live hash equals `syncedHash` (the file is back to the synced state — e.g., user undid their changes, or a concurrent pull already wrote the same body), the push is skipped entirely.

  Combined with the server-side `baseVersion` check on Cap 3, this gives the full "version unchanged" invariant the protocol depends on: a push only writes through when **(a) local file content is stable from queue → send → server-receive** (the live re-read at send time catches any concurrent local edit, which then becomes the new body to send) **and (b) the server version hasn't moved since the pull that established the current `syncedVersion`** (otherwise Cap 3 returns 409 → conflict pyramid). Put another way: the only way a push lands cleanly is if **nothing changed on either side** between the pull that grounded `syncedVersion` and the moment the server applies the write. Any change on either side surfaces through the existing mechanisms (a fresh disk read on the client, a 409 from the server).
- **Type-dispatched conflict resolver** implementing §3.3's pyramid.
- **Dirty-file handling on Tier-2 merges.** Apply merged body to disk normally; rely on VS Code's native "file changed externally" dialog. **No parallel Jolli notification on top** — when VS Code is backgrounded the Jolli UI wouldn't reach the user anyway, and stacking two dialogs is worse than the one the user already knows.
- **Startup discovery scan** per §3.6.

**Settings panel.** Minimum: account state, sync on/off toggle, sync-scope selector ("Everything" / "Selected folders"). Fine-grained controls (`.jolliignore` patterns, right-click exclude) at the plugin team's discretion. Include a static notice next to `localFolder`: *"If this folder is also synced by an external tool (iCloud / Dropbox / OneDrive / Syncthing / git), do not enable Jolli sync — pick one backend per device."*

**Hidden files and symlinks excluded unconditionally.** Anything starting with `.` (except `.jolli/`) — `.DS_Store`, `.idea/`, `.vscode/` — is never watched, uploaded, or pulled. Symlinks under the synced root are not followed.

## 4.3 Backend modules

**Provisioning — three idempotent helpers** (all using the `DaoPostSyncHook` pattern from CLAUDE.md):

1. **`createPersonalSpaceIfNeeded(userId)`** — already exists at [`backend/src/dao/SpaceDao.ts:611-646`](backend/src/dao/SpaceDao.ts#L611-L646). No change. Org context is injected by tenant middleware, not a function argument.
2. **`ensureMemoryBankRoot(personalSpaceId)`** — new. Creates the `Memory Bank/` root folder.
3. **`ensureMemoryBankForRepo(memoryBankRootId, repoIdentity)`** — new. Creates a per-repo subfolder.

Branch subfolders are created **lazily** on first Cap 3 or Cap 5 call into that branch's path; the row is allocated a stable id at creation time. No `ensureBranchFolder` helper needed. All three helpers fire on the first sync capability call from a `(userId, orgId, repoIdentity)` that doesn't yet have rows. No separate provisioning endpoint.

**Server-side enforcement:**

- Version checking on Cap 3, 4, 5 (matching `baseVersion` → write; stale → 409 + current state). Cap 5 additionally validates `toPath` unoccupied. Symmetric treatment is what makes the edit/delete/rename causal rules in §3.4 enforceable.
- Idempotency via partial unique indexes: provisioning helpers + `(memoryBankFolderId, repoIdentity, commitHash)` where `commitHash IS NOT NULL` for summary deduplication.
- Path-traversal validation on every path argument.
- Monotonic per-file version chain for write ordering / `baseVersion` checks. Not for body-level history retrieval — pre-merge bodies are not retained.

**Separation from legacy JM push API:** the new sync capabilities live on a **physically separate router** from `POST /api/push/jollimemory`. Dedicated `backend/src/router/SyncRouter.ts` under its own URL prefix (e.g., `/api/sync/jollimemory/*` — **not** nested under `/api/push/*`). Dedicated DAO `backend/src/dao/MemoryBankSyncDao.ts`. No shared mutation paths. Legacy clients keep using the legacy path; no server-side data migration. Cost (small middleware duplication) is worth it to let the sync engine evolve without regressing legacy.

## 4.4 Alternative backends

Personal Space is the **default and recommended** backend. The on-disk format keeps alternatives viable:

1. **External sync tool** (iCloud / Dropbox / OneDrive / Syncthing). User disables Jolli sync, points `localFolder` at the external tool. Plain-files + atomic-writes + portable-JSON works there with zero client changes. Conflict resolution falls back to the external tool's rules.
2. **Git remote** (future, out of scope). On-disk layout doesn't preclude it.

**One backend per device. Backends are not mixed concurrently.**

## 4.5 Design references

| Product | What we borrow |
|---|---|
| **Obsidian Sync** | Local-first file layout; folder-level selective sync; vault = cloud-side container. (`.conflict.md` companion files: **not** borrowed.) |
| **Logseq Sync** | Background watcher + push queue; per-device sync state alongside synced files. |
| **Git** | Base/local/remote change detection; type-aware merge; no silent data loss. |
| **diff-match-patch** (Neil Fraser) | Concrete 3-way merge — same library Google Docs uses. First line of defense only. |
| **iCloud / Dropbox / Syncthing** | "External sync as fallback" — the on-disk format works under any of them. |

**Most significant divergence:** Obsidian writes `<filename>.conflict.md` and asks the user to read the diff. We don't. The plugin has access to AI; conflict resolution is the kind of judgment task LLMs do well. The user's role shrinks to a binary side-pick — only when AI itself fails.

---

# Part 5 — Implementation steps

## 5.1 Backend files

- **New:** `backend/src/router/SyncRouter.ts` — seven capability handlers.
- **Edit:** [`backend/src/dao/SpaceDao.ts`](backend/src/dao/SpaceDao.ts) — add `ensureMemoryBankRoot` and `ensureMemoryBankForRepo` paralleling `createPersonalSpaceIfNeeded` at lines 611-646. Reuse `isInaccessiblePersonalSpace` at lines 287-289 for the owner guard.
- **Edit:** [`backend/src/dao/DocDao.ts`](backend/src/dao/DocDao.ts) — verify Personal Space inserts don't carry JM-flag assumptions; add the `(memoryBankFolderId, repoIdentity, commitHash) WHERE commitHash IS NOT NULL` partial unique index via `startupMaintenance` (not a migration file).
- **New:** `backend/src/dao/MemoryBankSyncDao.ts` — cursor logic (including move events), path-keyed file CRUD, version-aware writes, hash bookkeeping, identity-preserving rename.
- **Unchanged:** [`backend/src/router/PushRouter.ts`](backend/src/router/PushRouter.ts) (legacy path continues serving older clients).
- **Verify:** [`backend/src/util/JolliMemoryBindings.ts`](backend/src/util/JolliMemoryBindings.ts) doesn't filter Personal Space out of the agent search path (Decision 2).

## 5.2 Backend tests

- **One test per capability:** cursor advances correctly; matching `baseVersion` writes through; stale → 409 with current body; non-text bypasses version check; delete tombstones; **move/rename**: preserves row id + version chain + flags, stale → 409 at `fromPath`, occupied → 409 at `toPath`, missing → 404 (with `movedTo` if previously renamed), change feed surfaces `move` (not delete+create), cross-branch moves work, path-traversal blocked on both paths; manifest auto-provisions on first call; all seven reject non-owner with 403.
- **AI-merge handler:** returns `{ mergedBody, mergeSummary, model, qualitySignal }`; persisted summary visible in next change-feed response.
- **`DocDao.test.ts`:** partial unique index makes second identical summary push a no-op; multiple `NULL`-commitHash rows coexist for the same `repoIdentity`.
- **`SpaceDao.test.ts`:** `ensureMemoryBankRoot` and `ensureMemoryBankForRepo` idempotent under concurrent calls.
- **Integration:** legacy `POST /api/push/jollimemory` continues to work (no regression).

## 5.3 Client files (plugin team owns — not edited from this repo)

- **CLI** ([`~/jolli/jolliai/cli/`](~/jolli/jolliai/cli/)): repoint post-commit pipeline to **write summary files to `<localFolder>/<repoFolderName>/<branchFolderName>/summaries/<commit>.md`** instead of pushing to backend. CLI does not call the sync API.
- `~/jolli/jolliai/vscode/src/services/JolliMemoryApiService.ts` — replace `listJolliMemorySpaces` + chooser with the seven sync calls.
- **New:** `~/jolli/jolliai/vscode/src/services/MemoryBankSyncService.ts` — sync engine per §4.2.
- `~/jolli/jolliai/vscode/src/services/JolliPushService.ts:165-254` — legacy push retained for older versions; deletable after upgrade saturation.
- `~/jolli/jolliai/vscode/src/views/SidebarHtmlBuilder.ts:128-145` — render four states; `kb` tab reads local FS; "recently auto-merged (N)" entry; Tier-3 conflicts as one-tap side-pick.
- `~/jolli/jolliai/vscode/src/views/BindingChooserWebviewPanel.ts` — dead code in the new flow; deletable.

## 5.4 Client tests

- Sync service: change detection distinguishes "local only" / "server only" / "both"; push queue retries; Tier-1 clean merge; Tier-2 calls AI; Tier-3 surfaces when AI unreachable.
- Rename detection: 500 ms window + content-hash match → move; otherwise → delete+create.
- Editor integration: Tier-2 result on dirty buffer relies on VS Code's external-change dialog.
- Filesystem watcher: own writes don't re-trigger push; CLI-written summaries are picked up; startup discovery scan reconciles orphaned files.
- CLI: post-commit hook writes to the correct path; CLI makes no network call.

## 5.5 Verification scenarios (end-to-end)

1. **First-time opt-in.** User toggles sync on (Device 1). Backend auto-provisions Personal Space + Memory Bank root + per-repo subfolder. Local KB empty; commits generate summaries; sync uploads. Opening a second repo on the same device provisions a second per-repo Memory Bank.
2. **First-time on second device (pull-everything default).** Device 2 sees the one prompt → Sync Now. All per-repo Memory Banks pull. Workspaces not yet opened in VS Code still land on disk.
3. **Tier-2 AI merge with file open and dirty.** Both devices edit the same paragraph; file is open and dirty on Device 1. AI merges; VS Code's native external-change dialog appears. User picks Reload (or keeps their changes). `✓ Synced`.
4. **Tier-1 silent merge.** Device 1 edits top, Device 2 edits bottom; both push. Loser's 409 → clean merge → re-upload. No user-visible artifact.
5. **Tier-2 AI merge (file not open).** Overlapping edit; LLM merges; "recently auto-merged" sidebar entry appears.
6. **Tier-3 side-pick.** Repeat (5) with AI unreachable. `⚠ 1 conflict` → user picks → `✓ Synced`.
7. **Last-modified-wins for binary.** Both devices upload different `screenshot.png` to same path; later wins.
8. **Same-commit double-summarize.** Two devices generate same `(repoIdentity, commitHash)` summary; partial unique index makes the second a 200 no-op.
9. **Cross-user isolation.** User B in the same org has their own Personal Space; all seven capabilities 403 against User A's paths.
10. **Offline + reconnect.** Device disconnects; user creates 3 memories; `○ Offline — 3 changes queued`; reconnect → drains → `✓ Synced`.
11. **External sync alternative.** No Jolli account; disable Jolli sync; point `localFolder` at iCloud Drive; second machine sees KB; no server traffic.
12. **Concurrent edit + delete.** Edit wins; `concurrentlyDeletedElsewhere: true` badge on both devices.
13. **Rebase orphan handling.** Force-push rewrites branch; orphaned summaries stay 7 days then surface in "Orphaned memories".
14. **CLI / plugin handoff (both running).** `git commit` → CLI writes → plugin watcher uploads. No CLI network call.
15. **Rename preserves identity.** Device 1 renames `notes/foo.md` → `notes/daily.md`. Watcher coalesces into move; Cap 5 preserves row id, version chain, `lastMergeSummary`. Device 2 renames local file in place from change-feed `move` entry — no body re-download.
16. **Hidden files not synced.** `.DS_Store`, `.idea/`, etc. never uploaded. Symlinks under the synced root ignored.
17. **CLI-without-plugin orphan discovery.** User commits with plugin not running. Plugin launches later; startup discovery scan finds the file and enqueues Cap 3.

---

# Decisions (resolved during planning)

1. **Quota threshold.** v1 soft cap per user with a status-tab warning; uploads not rejected. Exact threshold left to implementation. Server records total bytes per (user, org) for observability.
2. **Agent search scope.** `SearchJolliMemorySourceTool` (JOLLI-1336) can query the caller's own Memory Bank only — never another user's, never via team-space binding. Enforced by `apiKeyCreatedById === space.ownerId`.
3. **AI-merge routing.** (a) Personal LLM key → client calls LLM directly, server never sees it; (b) no key → client calls Cap 7. Billing/metering of proxy path out of scope here.
4. **Tier-2-to-Tier-3 escalation.** Fires on (a) AI call failure, or (b) cheap output guards: empty body, refusal-token prefix, length <10% of shorter input, JSON that doesn't parse. No semantic checks. Investment goes into prompt quality.
5. **Merge-summary persistence.** Stored as metadata on the file (`lastMergeSummary`), not a separate table. Retention tied to file lifetime — delete the file, summary disappears. No retention timers. Sidebar's "recently auto-merged" list = manifest scan within a chosen window (e.g., 30 days). Pre-merge bodies not retained.
6. **AI-merge model choice.** Direct-key path: whatever the user configured in plugin LLM settings. Proxy path: the existing agent infra's default model. Model name recorded alongside the merge summary.
7. **CLI / plugin concurrent KB access.** CLI writes only content files; plugin owns `.jolli/`. They never write the same path. Atomic writes handle same-content-file races. No lock file needed.
8. **External sync + Jolli sync collision.** No runtime detection; plugin shows a static warning next to `localFolder`. Detection heuristics are unreliable.
9. **Rename detection heuristic.** 500 ms window + content-hash match → move; otherwise → delete+create. Editor-driven renames emit paired events well within the window on common platforms.
10. **Hidden files and symlinks excluded unconditionally.** Any `.`-prefixed file/dir (except `.jolli/`) and any symlink under the synced root. No `.jolliignore` rule needed.
11. **Block-level delta out of scope for v1.** All uploads transfer whole body. Future v2 may add chunked upload **for documents only**. **Binary always whole-file PUT** — no delta path planned for binary.
12. **Deletion-recovery UI deferred.** Server-side soft delete is in v1; web UI is v2. Data preserved server-side; future UI requires no backend change.
13. **No "file in use" detection.** A VS Code plugin can't reliably observe other applications' file handles. Inside VS Code, the editor's external-change dialog handles dirty buffers. For external editors: v1 accepts small overwrite risk; atomic writes guarantee no partial-file corruption.
14. **No concurrent-multi-device tuning.** v1 design target is sequential use across devices, not simultaneous use. Two devices online at the same time still works (409s serialize pushes; pyramid resolves conflicts), but we don't add presence signals, locks, or real-time push channels to make it feel native. Implementation impact: nothing extra — we already use polling and optimistic concurrency. The reason to call it out: it cuts off speculative requests like "should the cursor poll faster when another device is online?" — answer is no.

---

# Open questions

1. **`.jolli/` schema enumeration.** Two server-coupled files with distinct rules:
   - `manifest.json` (client regenerates from disk): `syncedHash`, `size`, `contentType`, `repoIdentity`, branch list.
   - `flags.json` (client only writes what the change feed delivers): `lastMergeSummary` + timestamp, `lastMergeModel`, `concurrentlyDeletedElsewhere`, `orphaned`.

   Are there other fields worth enumerating up front (mime hint, custom tags)? Recommend enumerating during implementation; keep both schemas open-set so new fields don't require migration. Convention: on-disk-derivable → `manifest.json`; server-driven → `flags.json`.

---

## 中文版

# 第一部分 — 需求

## 1.1 要解决什么

两台设备、同一用户。今天 Jolli VS Code 插件 ([`~/jolli/jolliai/vscode/`](~/jolli/jolliai/vscode/)) 把内容推到**团队共享**的 JM Space，CLI ([`~/jolli/jolliai/cli/`](~/jolli/jolliai/cli/)) 在 commit 后产生 summary 文件落在本地。开发者一台笔记本一台台式机的时候，没有友好的办法把个人 KB（commit summary / plans / notes）跨设备同步 —— 推到团队 space 会泄漏给队友，不推则另一台机器看不到自己在另一台上写的东西。

## 1.2 成功标准

1. **跨设备同步不泄漏给队友。** 每个用户的 KB 对自己私有。
2. **用户永远不手工合并文本。** 没有 `.conflict.md` 同伴文件、用户要编辑的文件里没有内联 `<<<<<<<` 标记、没有三按钮 "Accept AI / Use mine / Use theirs" 合并对话框。用户被要求做的最严苛动作是**二选一**的 "Use mine / Use theirs"（可选先看一眼只读 diff 视图辅助决策），而且只在少数场景出现。
3. **外部同步工具（iCloud / Dropbox / OneDrive / Syncthing）保留为一等降级 backend。** 没 Jolli 账号、或想用自己 backend 的用户，可以关掉 Jolli sync 把同一文件夹指给外部工具，**零客户端改动**。
4. **旧 JM push API 完整兼容**老版本插件。服务端不做数据迁移，不破坏现有流程。
5. **只针对个人规模。** 本方案不针对企业级 vault、实时协作编辑、同一设备上多写者的场景。

## 1.3 v1 不做的事

- **端到端加密。** 继承 Personal Space 的 at-rest 保护即可。
- **单文件版本历史 + 回滚 UI。** 服务端保留 monotonic version，未来 UI 可以暴露出来。
- **realtime 同步（websocket / SSE）。** v1 **只轮询**。
- **block-level delta 上传。** 所有上传走整文件。v2 可能给文档加 chunked upload；二进制永远整文件 PUT。
- **删除恢复 UI。** 服务端 soft delete 在 v1，"最近删除的 KB 文件" web UI 留给 v2。
- **"文件正在使用"感知。** VS Code 插件无法可靠观察其他应用是否打开了某文件。

## 1.4 硬约束（v1 不可让步）

- **不加 schema 字段。** 复用现有 Personal Space (`isPersonal: true`)。
- **客户端仓库不动。** 按 [`feedback_no_jollimemory_edits.md`](feedback_no_jollimemory_edits.md)，本 repo ([`~/jolli/jolli-338/`](~/jolli/jolli-338/)) 不改 `~/jolli/jolliai/vscode/` 或 `~/jolli/jolliai/cli/`。本 plan 描述客户端团队拥有的契约。
- **磁盘上是普通文件。** 不用 SQLite、不用任何不透明容器。原子写（写到 temp + rename）。可移植 JSON —— 同步文件里**不含**设备本地的绝对路径。
- **不调优多设备并发同步。** v1 假设用户一次主用一台。两台同时活跃也能跑（409 自然串行化 + 金字塔兜底），但不加 presence 信号、不加锁、不加实时推送。

---

# 第二部分 — 概念

## 2.1 模型

```
设备 A (笔记本)  ──sync──  Personal Space (Jolli 云端)  ──sync──  设备 B (台式机)
```

Personal Space (`isPersonal: true`，已在 schema 中) **就是**云端 KB 存储。两台设备各自跟它单向同步；**没有设备到设备的复制**。服务端仲裁写入，客户端负责合并。

## 2.2 词汇表

| 术语 | 定义 | 谁派生 |
|---|---|---|
| **Memory Bank** | 一个用户 KB 内容的容器文件夹。Personal Space 下一个、磁盘 `localFolder` 下一个。首次推送时自动创建。 | 自动 |
| **`repoIdentity`** | 标识一个 repo 的不透明字符串。git 仓库：通常是 `https://github.com/owner/repo`，复用现有 JM repo-binding URL 归一化逻辑 ([`backend/src/model/JolliMemoryRepoBinding.ts`](backend/src/model/JolliMemoryRepoBinding.ts))。非 git workspace：客户端首次初始化生成的 UUID，存在 `.jolli/`。 | 客户端。服务端当作 passthrough，**从不解析**。 |
| **`repoFolderName`** | `repoIdentity` 的文件系统安全编码，磁盘和云端都用它作文件夹名。推荐 `<sha256-prefix-8>-<slug>` → 比如 `a3f2c1-owner-repo`。**不能**直接用 `repoIdentity` 作文件夹名 —— `/` 和 `:` 在文件夹名里不合法（特别是 Windows）。 | 客户端。算法确定性，每台设备从同一 identity 算出同一 name。 |
| **`branchFolderName`** | 原始分支名的文件系统安全编码。推荐 `/` → `^`。比如 `feature/JOLLI-1336` → `feature^JOLLI-1336`。**为什么用 `^`：** 按 `git check-ref-format`，`^` 在 git 分支名里是**禁用字符**；同时它在 Unix 和 Windows 文件名里都合法。用一个原始分支名永远不会含的字符做替身，编码**绝不撞车** —— 两个不同的分支不可能映射到同一个文件夹名。（早期方案是 `/` → `__`，但分支字面叫 `foo__bar` 会跟 `foo/bar` 撞。）| 客户端。服务端把 branch 视为纯 path 片段，不解析。 |
| **`baseVersion`** | 客户端发起写时认为服务器当前的 row 版本号。服务端比对实际当前版本，不匹配返回 409。 | 客户端从最后一次成功读取里拿。 |
| **`cursor`** | 服务端 change feed 的进度位，复合 `(updatedAt, id)` 元组（取自 `Doc` 表）。**作用范围：每个 `(userId, orgId, repoIdentity)` 一个 cursor** —— 即每个 per-repo Memory Bank 一个。不是 per-file（太细、entry 太多），也不是 per-user（不同 repo 同步节奏不同，不应共享进度）。一个用户有 N 个 repo 就有 N 个独立 cursor，分别存在各自 repo 的 `.jolli/sync-state.json` 里。 | 服务端通过 Cap 1 的 `nextCursor` 返回；客户端 per-repo 持久化。 |

## 2.3 云端 layout

```
Personal Space (用户的)
└─ Memory Bank/                          ← 稳定根文件夹，每用户一个
   ├─ a3f2c1-owner-repo/                 ← repoFolderName；服务端按 repoIdentity 索 row
   │  ├─ main/                           ← branchFolderName
   │  │  └─ summaries/<commit>.md
   │  └─ feature^JOLLI-1336/             ← 原始 branch 是 `feature/JOLLI-1336`
   │     └─ summaries/<commit>.md
   ├─ 9be481-some-other-project/
   └─ 271fdc-non-git-workspace/          ← 无 remote → repoIdentity 是 UUID
```

所有文件夹**按稳定 ID 识别，不按名字**。用户手动建一个叫 "Memory Bank" 的文件夹也不会撞车。用户自己在 Personal Space 写的文档跟 Memory Bank 平级共存，不受 sync 影响。

## 2.4 磁盘 layout

```
<localFolder>/                                ← VS Code 用户级设置；每用户一个
├── a3f2c1-owner-repo/                        ← <repoFolderName>，首次 push 自动创建
│   ├── .jolli/                               ← per-repo 元数据（不是 per-branch）
│   ├── main/                                 ← <branchFolderName>
│   │  ├── summaries/<commit>.md              ⇅ uploaded
│   │  ├── plans/<id>.md                      ⇅ uploaded
│   │  └── notes/<id>.md                      ⇅ uploaded
│   └── feature^JOLLI-1336/
│      └── summaries/<commit>.md
└── 271fdc-non-git-workspace/
    └── ...
```

`localFolder` 是 **VS Code 用户级（global）设置**，不是 workspace 级 —— 用户打开的每个 workspace 都指向同一根目录。这是"默认拉全部"行为能自洽的前提：所有 per-repo Memory Bank 都在那个根下，不管用户当前打开的是哪个 workspace 都能看到。用户可以把 `localFolder` 指向任意路径：某个 workspace 内、iCloud Drive / Dropbox / Syncthing 下（外部同步 backend）、或纯用户目录。

`.jolli/` 是 **per-repo，不是 per-branch。** branch 列表是 `manifest.json` 里的一个字段。

## 2.5 `.jolli/` 拆分

| 文件 | 生命周期 | 为什么这样划 |
|---|---|---|
| `manifest.json` | **server-coupled** 但**不作为文件 body 上传**。客户端每次 sync round 后从磁盘 inventory 本地重建。是缓存；删了下次 sync 自己重建。 | inventory 是纯磁盘内容可推导的；上传它只会是冗余噪声。 |
| `flags.json` | **server-coupled**。从每条 capability 1 change-feed entry 里带的 per-file flag 元数据喂入（`lastMergeSummary`、`lastMergeModel`、`concurrentlyDeletedElsewhere`、`orphaned`）。客户端**从不本地发明** flag。 | flag 是服务端事件，客户端没服务端输入是产生不出来的。 |
| `sync-state.json` | 设备本地。`cursor`、上次 sync 时间戳、scope 设置。 | 每台设备自己的簿记，换台机器无意义。 |
| `index.json`、`transcripts/`、`lock` | 设备本地。搜索缓存、原始 AI session 文本、sync 互斥锁。 | 都是单设备性质的东西。 |

契约是 **server-coupled 和 device-local 的二分**。具体 JSON shape 是实现细节。

## 2.6 冲突金字塔（概念）

三层。上层只在下层失败时才触发：

1. **机械合并。** 客户端用 diff-match-patch 跑三方合并 `(base → local)` 和 `(base → server)`。hunk 不重叠 → 静默合并落盘。
2. **AI 合并。** hunk 重叠 → 调用 LLM（直连或走 capability 7 代理），返回合并 body + 自然语言合并摘要。body 静默落盘；摘要存元数据。
3. **二选一边裁决。** AI 不可用或输出被判为垃圾 → 用户看到一次 `[Use mine] / [Use theirs]` 提示。绝不是文本合并任务。

用户只在 Tier 3 看到 UI，而且是二选一。详细行为和 per-type 策略在第三部分。

## 2.7 四个 sync 状态

插件的状态指示器始终只显示其中一个。日常无模态框、无进度条。

| 状态 | 含义 |
|---|---|
| `✓ Synced` | 本地和服务端一致，无待写入。**包含**静默 Tier-2 AI 合并完成的情况。 |
| `↻ Syncing…` | push 或 pull 进行中，包含进行中的 AI 合并。 |
| `⚠ N conflicts` | N 个文件进了 Tier 3，需要用户一键裁决。 |
| `○ Offline` | 网络不可达，本地改动入队等待。 |

## 2.8 角色分工：plugin 和 CLI 都是 sync peer

plugin 和 CLI 拥有**同等的 sync 能力**。区别只在**生命周期**，不在**能做什么**：

| | VS Code 插件 | CLI |
|---|---|---|
| 生命周期 | 长驻（VS Code 开着时） | 短命（每次调用一次） |
| 文件系统 watcher | ✅ | ✗（短命进程不需要） |
| 周期性轮询 | ✅ | ✗（每次调用做一次 sync round） |
| Sync round（pull → merge → push，capabilities 1-6） | ✅ | ✅ |
| 冲突金字塔 Tier 1（diff-match-patch） | ✅ | ✅ |
| 冲突金字塔 Tier 2（AI 合并，直连或 capability 7） | ✅ | ✅ |
| 冲突金字塔 Tier 3（二选一 —— 需要 UI） | ✅ | ✅ 当 stdin 是 TTY 时（终端交互 prompt）；✗ 否则 —— 打 flag、留给下次交互式调用或 plugin（见下） |
| 写内容文件（`summaries/`、`plans/`、`notes/`） | ✅ | ✅ |
| 写 `.jolli/manifest.json`、`.jolli/flags.json`、`.jolli/sync-state.json` | ✅ | ✅ |
| UI（设置、状态、sidebar、Tier-3 弹窗） | ✅ | ✗（仅终端输出） |

**共享 sync core。** 两者依赖同一个底层库 —— 变更检测、三状态 hash 簿记、冲突金字塔（Tier 1 + Tier 2）、七个 capability 的 push/pull 原语、带锁获取的 `.jolli/` 读写器。plugin 把这个库包成长驻服务（带 watcher + 轮询）；CLI 把它包成"跑一轮就退出"的一次性 driver。

**用 `.jolli/lock` 协调。** 因为两者都会写 `.jolli/manifest.json` / `flags.json` / `sync-state.json`，每个 sync round 之前都获取一个 advisory 文件锁（POSIX `flock`，Windows 等价物）。撞锁时：CLI 等 10 秒，仍拿不到就退出并打 warning（"sync in progress on another process — will retry on next invocation"）；plugin 推迟下一次轮询 tick。锁的作用范围**很窄** —— 只覆盖 sync round，不覆盖内容文件的写。内容文件（`summaries/<commit>.md` 等）靠原子写处理；CLI 和 plugin 即使碰巧写同一 path 同一内容也不会出问题。

**CLI 的 Tier 3 处理。** 按 stdin 是不是 TTY (`process.stdin.isTTY`) 分两条路：

**交互模式**（TTY —— 典型场景：用户手动跑 `jolli sync`，或交互式 shell 里触发的 post-commit hook）。CLI 在终端里弹 prompt：

```
⚠ notes/foo.md was edited on another device since last sync.
   local:   modified just now, 12 lines, hash a3f2…
   server:  modified 18 hours ago, 8 lines, hash 9c1e…
   (Tier 1 + Tier 2 都失败；AI 合并不可达或输出被判垃圾)

Resolve: [m] use mine  [t] use theirs  [v] view diff  [s] skip and resolve later
> _
```

用户的输入跟 plugin UI 走同样路径喂回 sync round：
- `m` → Cap 3 上传（`baseVersion` 用 409 返回的 currentVersion）
- `t` → 把 server body 写到本地磁盘
- `v` → 用 `$PAGER`（默认 `less`）显示 unified diff（`git diff` 风格，mine vs theirs）；退出后重新展示 prompt。**二进制文件**：隐藏 `v` 选项 —— 终端没法有效展示二进制 diff，只看到 `[m] / [t] / [s]`。
- `s` → 设 `pendingTier3: true`，继续处理下一个

`[v] view diff` 是**只看不动**的辅助 —— 让用户看清两边差异以便有信息地选边。它**不会**打开带内联 conflict marker 的文件，**不会**让用户编辑合并后的文本。"用户永远不手工合并文本"原则（见 §3.3）没被破：这是只读的、为二选一提供信息的视图。

**非交互模式**（无 TTY —— 典型场景：脚本里的 post-commit hook、CI pipeline、无人值守 agent）。CLI 弹不出 prompt，退化到安全路径：
1. 本地文件保留 pre-merge 状态在磁盘上（**不**覆盖）。
2. 把该文件在 `flags.json` 里的 entry 设 `pendingTier3: true`（同时缓存有冲突的 server body）。
3. 继续处理其他文件；exit code 非 0 表示"有待人工解决的冲突"。

pending Tier-3 flag 之后会在下一次合适时机解决：plugin 下次启动（用户开 VS Code 时优先这条路），或者用户在交互终端里跑 `jolli sync` 手动清掉 backlog。

这让 CLI 成为**真正独立的 sync peer**。从不开 VS Code 的用户可以全靠 CLI 同步 —— 偶尔在交互式终端跑一次 `jolli sync` 把非交互调用累积的 Tier-3 backlog 清掉就行。

---

# 第三部分 — 流程

## 3.1 首次 setup 流程

新设备首次 opt-in：

1. 插件用 capability 6 (manifest snapshot) 探查云端状态。
2. **默认拉全部。** 只弹一次提示：
   > *"Sync your Personal Space knowledge base? (N files across M workspaces)"*
   > *[Sync Now] [Skip]*
3. 所有 per-repo Memory Bank 拉到 `<localFolder>/<repoFolderName>/`，**包括用户在 VS Code 里还没打开过的 workspace** —— 那些先躺在磁盘上等用户后续打开。
4. 用户在设置里指定了选择性 scope 的话，只拉子集。

本地建的、云端没有匹配 Memory Bank 的 workspace 一切从新开始；首次 push (capability 3) 在服务端自动 provision 新的 per-repo Memory Bank。Provisioning 由三个幂等 helper 拥有 —— 见第 4.3 节。

## 3.2 Sync cycle

push/pull 循环：从最近 cursor 拉变更、应用它们（必要时合并）、然后推所有 local-only 改动、最后推进 cursor。失败是 fail-soft —— 本地写永远成功并入队，sync 在重连后自动恢复。

流程图详见英文 §3.2（Mermaid 图）。文本说明：

1. **Pull**：capability 1 拉 cursor 之后所有 entry（create / update / move / tombstone）。
2. **逐条处理**：每条按类型分支：
   - `tombstone` → 删本地文件、更新 flags；
   - `move` → 本地原地重命名（保留 hash 和 flags）；
   - `create / update` → capability 2 拉 body：本地未改 → 直接落盘；本地改了 → 进 Tier 1。
3. **Push**：本地队列里 op 走 capability 3 / 4 / 5：
   - 200 OK → 下一条；
   - 409 stale → 把 server 返回的 currentBody 当 base，进 Tier 1；
   - 404 + `movedTo` → retarget 到新 path 再进 Tier 1。
4. **推进 cursor** → `✓ Synced`。

任一阶段网络不通 → `○ Offline`，改动留队列；重连后从头跑。

阅读图表的指南：上半是 **pull-then-merge**；下半是 **push-with-409-feedback**。Tier 1 是枢纽 —— pull 路径和 push-409 路径都汇入它；只有 Tier 3 会让状态栏出 `⚠`。

## 3.3 冲突解决

**用户永远不手工合并文本。** 金字塔从不要求用户在文件里读内联 `<<<<<<<` marker、编辑三方合并的 body、或在版本之间挪 hunk。Tier-3 可以展示**只读**的 diff 视图帮用户选边 —— 但用户的动作永远是**二选一**（Use mine / Use theirs），不是合并。金字塔细化：

| 层级 | 触发 | 行为 | 用户看到 |
|---|---|---|---|
| **1. 机械合并** | 双方在共同 base 之后都有编辑 | 客户端跑 3 路 diff-match-patch。hunk 不重叠 → 合并 body 写通。 | 什么都没有。`✓ Synced` 保持。**多数实际冲突走这条。** |
| **2. AI 合并** | 机械合并失败（hunk 重叠） | 两条路：(a) 用户配了个人 LLM key → 客户端直连 LLM；(b) 没 key → 调 capability 7。两路都返回 `{ mergedBody, mergeSummary }`。body 直接落盘；如果文件正打开且 dirty，靠 VS Code 原生"文件外部变更"对话框（**plugin 不叠加任何 Jolli UI**）。 | 常态什么都没有。sidebar 里可选有"recently auto-merged (N)"条目列出 Tier-2 解决的文件及它们的自然语言合并摘要。**无 diff 视图、无历史 body。** 用户不满意就手动改文件 —— 下次 sync 把改正上传。 |
| **3. 二选一** | (a) AI 调用失败（网络 / HTTP / 超时），**或** (b) cheap output guard 抓到明显垃圾：空 body / `"I cannot"`、`"I'm sorry"` 等拒绝 token 起头 / 长度 <10% 较短输入 / JSON 内容解析不出。除此之外的语义质量检查一律不做。 | 非模态提示带**四个选项**：`[Use mine]` / `[Use theirs]` / `[View diff]` / `[Skip]`。`View diff` 打开**只读**的双栏 mine vs theirs 视图（plugin 用 VS Code `vscode.diff` 命令；CLI 用 `$PAGER` 显示 unified diff）。看完返回提示让用户选边。**diff 视图里不能编辑，文件本体里没有内联 conflict marker。** | `⚠ N conflicts`。**唯一需要用户动作的路径** —— 动作是**二选一**（可选先看 diff 再决定），从不是文本合并。 |

**Per-type 策略：**

| 类型 | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| markdown / 类文本 | diff-match-patch 三方合并 | LLM 合并 | 二选一 |
| `manifest.json`（plugin 拥有） | 从当前磁盘文件集合重建 | — | — |
| `flags.json`（plugin 拥有） | 永不本地重建，只写 change feed 给的 | — | — |
| 二进制 / 其他 | 服务端时间戳 last-modified-wins | — | — |

**Tier-3 语义细节：**

- **"Use theirs"** 完全不上传。客户端已经从 409 应答里拿到 server body；写到本地磁盘；推进 synced-hash 跟上 server hash。
- **"Use mine"** 用 capability 3 上传本地 body，`baseVersion` 用 **409 应答里返回的 currentVersion**（不是导致冲突的那个 stale base）。这样上传就 match 了，写通。
- 两台设备都走完 Tier 3 之后抢着推 "Use mine" 的话，第二个拿 409 重新进金字塔。终态收敛，无需特殊处理。

**Trade-off vs Obsidian。** 用**可审计性**（Obsidian 每个冲突留 `.conflict.md`）换**零摩擦 UX**。代价：每个 Tier-2 冲突的 LLM 成本（被实际重叠编辑率限制 —— 个人 KB 这种很少，Tier 1 大部分时候已经吸收掉了）；AI 偶尔 hallucinate（用合并摘要 + 文件本身可编辑 + 低温度"merge faithfully"prompt 兜底）；离线操作更容易堆冲突（可接受 —— 用户始终有清晰的二选一路径）。

## 3.4 结构性冲突边界

| 冲突 | 规则 | 为什么 |
|---|---|---|
| 两台设备各为同一 `(repoIdentity, commitHash)` 产生 summary | first-writer-wins。`(memoryBankFolderId, repoIdentity, commitHash) WHERE commitHash IS NOT NULL` partial unique index —— 第二次 push 200 no-op。 | LLM 输入相同；第二次只是浪费功，不是冲突。 |
| 两台设备抢着 provision per-repo Memory Bank 子文件夹 | `ensureMemoryBankRoot` 和 `ensureMemoryBankForRepo` 幂等（partial unique index）；两个调用都收敛到同一 folder id。 | 不用锁就消掉了 bootstrap race。 |
| 一台编辑 + 另一台删除 | 按 `baseVersion` 因果性判。**delete-after-edit**（deleter 的 baseVersion 包含 edit）→ delete 胜。**edit-after-delete**（editor 的 baseVersion 包含 tombstone）→ edit 胜。**真并发**（两边 baseVersion 都 stale）→ edit 胜；`concurrentlyDeletedElsewhere: true` 跨设备传播，客户端在该文件上显示一个小徽标，但**不**并排展示被删的那个版本。用户可以一键再删一次或继续编辑（下次 sync 清掉 flag）。 | 物理墙钟时间戳不够；得用因果序。flag 是纯元数据不是幽灵文件 —— 再删一次很容易，恢复被静默销毁的工作很难。 |
| rebase / force-push 把某 commit 的 summary 变成孤儿 | memory 留在 KB 里"未挂靠"。夜间 reconciler 7 天后标 `orphaned: true`；sidebar 在每台设备上显示"Orphaned memories (N)" 分组。 | memory 独立于 commit 也有价值；rebase 默默删除是最差结果。 |
| rename A→B + 编辑 A（并发） | **rename 先到：** 设备 2 编辑 A 收 404 + `movedTo: B`；客户端 retarget 到 B、用 B 的 `baseVersion` 重新进金字塔（通常 Tier-1 干净合并 —— 本地 A 和服务端 B 字节相同到本地编辑应用为止）。**edit 先到：** 设备 1 rename 收 409 + 当前 A body；客户端要么放弃 rename、要么用新 `baseVersion` 重发 capability 5。 | path 变化不是内容丢弃；把 edit 重定向到新 path。 |
| rename A→B + 删除 A | **delete 先到** → rename 收 404；客户端取消 rename 意图。**rename 先到** → delete 收 404 + `movedTo: B`；客户端弹 Tier-3 "这个文件被改名到 B 了 —— 删 B / 保留 B"，因为删的意图在 rename 之后是有歧义的。 | delete 是 destructive；rename 是文件继续存在的隐式同意。不要默默销毁被改了名的内容。 |
| 两台设备各自把 A rename 到不同目标（A→B vs A→C） | first-writer-wins。败方收 409 + 当前状态（显示 A 现在在 B）。客户端弹 Tier-3 "另一台设备把它移到 B 了 —— 还是移到 C / 保留在 B"。 | 两个意图都合理；让用户拍板。同形 Tier-3 流程。 |

## 3.5 CLI 写流程

CLI 的角色是把 summary 文件丢到磁盘上；plugin 的 watcher 做剩下的。

```
git commit
  │
  ▼
CLI post-commit hook
  │
  ├──► 读 ~/.jolli/jollimemory/config.json（鉴权，未变）
  ├──► 生成 commit summary
  └──► 写 <localFolder>/<repoFolderName>/<branchFolderName>/summaries/<commit>.md
       │
       ▼
  (CLI 退出；无网络调用)
       │
       ▼
  plugin watcher（如果在跑）
       │
       ├──► 检测到新文件
       └──► 入 capability 3 上传队列

  (plugin 没跑 → 第 3.6 节后续捡回来)
```

## 3.6 启动 discovery scan

plugin 启动时，在 live watcher 接管之前，对照 `manifest.json` 做一次对账：

```
对 <localFolder> 下每个文件：
  - 磁盘有、manifest 没有       → 入 Cap 3 上传队列
    (典型：CLI 在 plugin 没跑时写的 summary)
  - manifest 有、磁盘没有       → 入 Cap 4 删除队列
    (典型：用户在 plugin 没跑时从 VS Code 外删了文件)
    (仅当本 session 从未观察到时；否则是刚刚发生的删除已经被处理了)
```

这条流程是 CLI-without-plugin handoff 真正能跨 session 闭环的关键：session 之间写的文件在下次 plugin 启动时到达云端。

---

# 第四部分 — 实现方案

## 4.1 七个 sync 能力（API 契约）

名字和一句话。具体 endpoint 路径和 verb 由实现选（REST `PUT /files/{path}` 或 RPC `POST /upload` 都行）。

| # | 名称 | 方向 | 携带 |
|---|---|---|---|
| **1** | List changes since a cursor | Pull | `cursor` → 从 cursor 起所有 create/update/move/tombstone 的元数据 + per-entry flag + `nextCursor` |
| **2** | Fetch one file's body | Pull | `path` → `{ body, version, hash }` |
| **3** | Upload one file | Push | `{ path, body, baseVersion, contentType }` |
| **4** | Delete one file | Push | `{ path, baseVersion }` → tombstone |
| **5** | Move/rename one file | Push | `{ fromPath, toPath, baseVersion, body?, contentType? }` |
| **6** | Manifest snapshot | Pull（批量） | 完整 path→metadata 映射；等价于 "list since cursor=0" |
| **7** | AI merge（代理） | Push 时刻 | `{ base, mine, theirs, contentType }` → `{ mergedBody, mergeSummary, model, qualitySignal }` |

3、4、5 是三个写操作；都用 `baseVersion` 做乐观并发。1、2、6 是三个读操作。7 是唯一专用 endpoint。

**通用规则：**

- 所有 capability **按 `(userId, orgId, repoIdentity)` scope**。`orgId` 由 tenant middleware 注入，不是函数参数。`repoIdentity` 选目标 per-repo Memory Bank。branch 在内部只是 path 片段。
- 3、4、5 都要 `baseVersion`；stale → 409 + 当前状态。
- path-traversal 校验：每个 path 参数（`path` / `fromPath` / `toPath`）都得在调用者的 Memory Bank 内。
- 每个 endpoint 都有 owner check：`apiKeyCreatedById === space.ownerId`，复用 [`backend/src/dao/SpaceDao.ts:287-289`](backend/src/dao/SpaceDao.ts#L287-L289) 的 `isInaccessiblePersonalSpace`。**不加新的 API key scope。**

### 4.1.1 Capability 1 — List changes since a cursor

服务端只返回元数据（body 单独通过 Cap 2 取）。每条 entry 带 server-authoritative flag（`lastMergeSummary`、`lastMergeModel`、`concurrentlyDeletedElsewhere`、`orphaned`），客户端不用多一次 round trip 就能更新 `flags.json`。move entry 带 `{ fromPath, toPath, newVersion }`。

**Cursor 实现（v1）：** cursor 是 `(updatedAt, id)`，**按 per-repo Memory Bank 分**（见 §2.2）。cursor 不是用户全局的 —— 每个 `repoIdentity` 一个。Cap 1 接收调用者的 `repoIdentity`（URL 或 header 里）+ 对应 repo 的 cursor，只返回该 scope 内的变更。查询：

```sql
SELECT FROM docs
WHERE space_id = <personalSpaceId> AND repo_folder = <repoFolderName>
  AND (updated_at, id) > cursor
ORDER BY updated_at ASC, id ASC LIMIT N
```

soft-deleted 行（`deletedAt IS NOT NULL`）作为 tombstone 浮出来；改了名的行作为 move 浮出来（path 列变了但 row id 稳定）。**不另起 audit / event 表** —— `Doc` 自己的 monotonic 字段对个人尺度够用。

**不变量：** 任何服务端进程修改 row 的 flag 但**不改 body** 时（比如孤儿 reconciler 设 `orphaned: true`），**必须也 bump `updatedAt`**，否则 flag-only 更新不会出现在 change feed 里。在写 flag 的 DAO 方法里 enforce，不要靠每个调用方记得。

### 4.1.2 Capability 2 — Fetch one file's body

trivial：`path` → `{ body, version, hash }`。Cap 1 的消费者用。

### 4.1.3 Capability 3 — Upload one file

**类文本** 内容（`contentType: text`）：matching `baseVersion` → 写通；stale → 409 + `{ currentVersion, currentBody }`。

**二进制** 内容（`contentType: binary`）：无条件写、服务端时钟 last-modified-wins；`baseVersion` 被忽略。

**服务端 sanity check：** 如果 `path` 以已知文本扩展名结尾（`.md`、`.txt`、`.json`、`.py`、`.ts`、`.tsx`、`.js`、`.jsx`、`.yml`、`.yaml`、`.toml`、`.html`、`.css`、`.sh`、`.sql` —— 列表由实现维护），服务端拒绝 `contentType: binary` 返 400。防的是客户端 bug 把 markdown 标成 binary 然后触发静默 last-modified-wins 覆盖。

**全新文件**（`path` 上没 row）：客户端省略 `baseVersion`（或发 `null`）；服务端只在 path 上无 row 时创建，否则返 409。

### 4.1.4 Capability 4 — Delete one file

matching `baseVersion` → soft delete + tombstone，返回新 tombstone 版本。stale → 409 + `{ currentVersion, currentBody, deletedAt }`。如果 row 自 deleter 上次 pull 之后被 rename 了 → 404 + `{ movedTo, currentVersion }`。

这些 409 / 404 应答就是把"并发编辑 vs 删除"和"rename 之后再删"作为不同情况浮出来给冲突金字塔的方式（§3.4）。

### 4.1.5 Capability 5 — Move/rename one file

服务端按 `fromPath` 查 row；missing → 404（如果之前被 rename 过则 404 + `movedTo`）。校验 `baseVersion`；stale → 409 + `fromPath` 当前状态。校验 `toPath` 没被非 tombstone row 占；被占 → 409 + `toPath` 当前状态。

成功时：原子地把 path 改为 `toPath`，bump version，**保留 row id、version chain、和所有 server-authoritative flag**。可选 `body` 字段支持"改名 + 改内容"一次提交。change feed 里出 `move` entry（不是 delete+create）。跨 branch 移动（比如 `feature^x/notes/foo.md` → `main/notes/foo.md`）天然支持 —— branch 只是 path 片段。

没有这条 capability 的话 rename 会退化为 delete+create —— row id 变了、flag 和合并历史丢了、其他设备会把同样内容重新下载一份到新 path。

### 4.1.6 Capability 6 — Manifest snapshot

完整 path → 元数据映射。用于 §3.1（首次 setup）和漂移检测。可以等价于 "list since cursor=0"。

### 4.1.7 Capability 7 — AI merge（仅代理模式）

只在用户没配个人 LLM key 时被调（配了 key 的客户端直连 LLM —— 服务端永远看不到合并调用）。

服务端跑一次**单次 LLM 调用**（不是完整 agent loop），用固定 prompt：

> *"Merge these two `<contentType>` texts faithfully. Preserve both sides' content where they don't conflict. For true conflicts, prefer the more specific or more recent-seeming wording. Produce two outputs — the merged body, and a short plain-language merge summary describing what differed between the two sides and why the merge resolved each difference the way it did."*

返回 `{ mergedBody, mergeSummary, model, qualitySignal }`。合并摘要通过后续 Cap 3 上传作为 row 的元数据持久化，并在 Cap 1 change-feed entry 里跨设备浮出来。

复用 [`backend/src/agents/JolliAgentHandler.ts`](backend/src/agents/JolliAgentHandler.ts) 和 `AgentHubTools`。代理调用的计费 / 计量本 plan 不管。

## 4.2 客户端模块（plugin）

新的 `MemoryBankSyncService` 拥有整个 sync engine：

- **filesystem watcher** 看 `localFolder`，含自触发抑制：每次 sync engine 自己写之前，把 `(absolutePath, sha256(body))` 推到 5 秒 TTL 的内存最近写集合。watcher 事件来时，hash 文件内容 + 查集合 —— `(path, hash)` 命中 → 丢掉事件。TTL 覆盖 OS 级事件延迟；hash 比较覆盖窗口内外部编辑同时落地的竞争。delete 事件没 hash 可比，无条件通过。
- **rename 检测。** watcher 把 `delete A + create B` 合成一个 move 事件，需要**同时**满足：(a) create 在 delete 后 500 ms 内、(b) B 的内容 hash 等于 A 上次已知 synced hash。否则退化为 delete + create。
- **变更检测簿记。** 每文件三状态：local hash / synced hash / server hash。`synced_hash` 存 `manifest.json`，`cursor` 存 `sync-state.json`。
- **push 队列** + 重试退避。网络不通时不丢。
- **push 实时从磁盘读，永远不发缓存快照。** 队列里某个 push item 即将发出时，引擎重新从磁盘读文件、以那个内容作 body。`baseVersion` 是引擎对这个文件最近一次确认的服务端版本（存在 `manifest.json` 的 `syncedHash` 旁边，由最近一次成功的 pull 或 push 填）。两个推论：
  1. 队列 entry 不是"push body B"，而是"考虑 push 路径 P 当前的内容"。如果用户在 enqueue 到 send 之间又存了一次，那次改动也会在本轮上传（没有 stale push）。
  2. send 时刻 live hash 跟 `syncedHash` 相等的话（文件回到 synced 状态 —— 比如用户撤销了改动、或并发的 pull 写了同样的 body），push 直接跳过。

  跟服务端 Cap 3 的 `baseVersion` 检查联合起来，就是协议依赖的完整"版本未变"不变量：push 只在 **(a) 本地文件内容从 queue → send → server 接收期间稳定**（send 前 live 重读会抓住任何并发本地编辑，然后那个编辑变成新的 body）**且 (b) 服务端版本从建立当前 `syncedVersion` 的那次 pull 起没动过**（否则 Cap 3 返 409 → 进冲突金字塔）时才能写通。换种说法：一次干净的 push 只有在**两端都没动过**（从 pull 建立 `syncedVersion` 到 server 应用写入）才会成功。两边任意一边变了，都会通过已有机制浮出来（客户端是 send 前的 live 重读，服务端是 409）。
- **type-dispatched 冲突 resolver** 实现 §3.3 的金字塔。
- **Tier-2 dirty 文件处理。** 合并 body 正常落盘；靠 VS Code 原生"文件外部变更"对话框。**不叠加 Jolli 自己的提示** —— VS Code 在后台时 Jolli UI 反正用户看不到，叠两层对话框比仅有一个用户熟悉的差。
- **启动 discovery scan** 见 §3.6。

**设置面板。** 最少三项：账号状态、sync 开关、scope 选择器（"Everything" / "Selected folders"）。更细粒度（`.jolliignore` 模式、右键 exclude 等）插件团队自行决定 —— Obsidian 设置面板是个有用参照。

`localFolder` 字段旁常驻提示：*"如果这个目录也被外部工具同步（iCloud / Dropbox / OneDrive / Syncthing / git），**不要**同时开 Jolli sync —— 一台设备一个 backend"。*

**隐藏文件和 symlink 无条件排除。** 任何 `.` 起头的文件 / 目录（除 `.jolli/`） —— `.DS_Store`、`.idea/`、`.vscode/` —— 不 watch、不上传、不 pull。同步根目录下的 symlink 不跟随。

## 4.3 后端模块

**三个幂等 provisioning helper**（都用 CLAUDE.md 的 `DaoPostSyncHook` 幂等模式 —— partial unique index + `IF NOT EXISTS`）：

1. **`createPersonalSpaceIfNeeded(userId)`** —— 已存在于 [`backend/src/dao/SpaceDao.ts:611-646`](backend/src/dao/SpaceDao.ts#L611-L646)。不改。org context **不是函数参数**，由 tenant middleware 注入。
2. **`ensureMemoryBankRoot(personalSpaceId)`** —— 新增。在 Personal Space 下建 `Memory Bank/` 根文件夹，按稳定 ID 识别。幂等。
3. **`ensureMemoryBankForRepo(memoryBankRootId, repoIdentity)`** —— 新增。建 per-repo 子文件夹，按客户端给的**不透明 `repoIdentity`**索引。服务端不解析也不归一化。幂等。

Branch 子文件夹**懒创建**：Cap 3 或 Cap 5 第一次进某 branch 路径时建 row 并分配 stable id。不需要 `ensureBranchFolder` helper。三个 helper 都在第一次有 sync capability 从尚无 row 的 `(userId, orgId, repoIdentity)` 进来时按需触发。没有单独 provisioning endpoint。

**服务端 enforcement：**

- **upload / delete / rename 的版本检查。** Cap 3、4、5 都要 `baseVersion`，同一规则：match → 写；stale → 409 + 当前状态。Cap 5 还多校验 `toPath` 没被占。**对称处理**是让 §3.4 的 edit / delete / rename 因果规则真能在服务端 enforce 的关键 —— 没有版本检查的 rename，stale rename 会默默成功绕过冲突金字塔。二进制上传跳过版本检查（last-modified-wins）**但只在 path 扩展名跟 `binary` 一致时**；文本扩展名 + `contentType: binary` 直接 400。
- **flag-only 更新必须 bump `updatedAt`。** 见 §4.1.1。
- **partial unique index 实现幂等。** provisioning helper + `(memoryBankFolderId, repoIdentity, commitHash) WHERE commitHash IS NOT NULL` 给 summary 去重。
- **每个 endpoint owner check。** `apiKeyCreatedById === space.ownerId`，复用 `isInaccessiblePersonalSpace`。
- **path-traversal 校验。** 每个 path 参数都限定在调用者的 per-repo Memory Bank 内。
- **每文件 monotonic 版本链。** 服务写序 / `baseVersion` 检查用，**不**用于 body 级历史读取 —— 合并前 body 不保留。
- **tombstone 和 move 通过 change feed 派发**（靠 cursor 查询机制）。

服务端**不**跑 diff / merge 逻辑。服务端的活是在并发写下显然正确。

**与旧 JM push API 物理隔离：**

- **旧路径保持不变。** [`backend/src/router/PushRouter.ts`](backend/src/router/PushRouter.ts) 的 `POST /api/push/jollimemory` 保留现有行为；服务老版本插件。
- **新 router 给 sync。** 独立 `backend/src/router/SyncRouter.ts`，独立 URL 前缀（比如 `/api/sync/jollimemory/*` —— **不**嵌套在 `/api/push/*` 下）。
- **不共享 DAO。** sync 用自己的 `backend/src/dao/MemoryBankSyncDao.ts`；旧 push 用现有 JM pipeline。不共享 mutation 路径。
- **迁移在客户端做。** 客户端升级 + opt-in 就开始调新 endpoint。没有服务端数据迁移 job；老团队 JM 数据继续通过旧路径可达。
- **不加新 API key scope。** owner check 是唯一鉴权来源。

代价（少量 middleware 重复）值得 —— 让 sync engine（冲突策略、AI 合并升级、change-feed 格式）演进时不冒回归旧 push 流程的风险。

## 4.4 备选 backend

Personal Space 是**默认推荐** backend。on-disk 格式让两种 fallback 可用：

1. **外部同步工具**（iCloud / Dropbox / OneDrive / Syncthing）。用户关 Jolli sync，把 `localFolder` 指给外部工具。普通文件 + 原子写 + 可移植 JSON 设计让它零客户端改动工作。冲突解决退化到外部工具自己的规则。
2. **独立 git remote**（未来）。一个专用于 KB 文件夹的 git remote。本 plan 之外；on-disk layout 没排除它。

**一台设备一个 backend。不混用。**

## 4.5 Design references

| 产品 | 我们借鉴的 |
|---|---|
| **Obsidian Sync** | local-first 文件布局；folder 级选择性同步；vault = 云端容器。（`.conflict.md` 同伴文件：**不**借鉴。） |
| **Logseq Sync** | 后台 watcher + push 队列；per-device sync state 跟同步文件放在一起。 |
| **Git** | base/local/remote 变更检测；类型感知合并；冲突时不静默丢数据。 |
| **diff-match-patch**（Neil Fraser） | 具体的三方合并算法 —— Google Docs 等用的同一个库。**仅作第一道防线**。 |
| **iCloud / Dropbox / Syncthing** | "外部同步作为降级 fallback" —— on-disk 格式可移植到这些工具下零改动可用。 |

**最显著的分歧：** Obsidian 在冲突时写 `<filename>.conflict.md` 让用户读 diff。我们不。plugin 有 AI 访问；冲突解决就是 LLM 擅长的判断任务。用户的角色缩到二选一，且只在 AI 自己也搞不定的少数场景。第三部分整个金字塔都从这个选择流出来。

---

# 第五部分 — 实现步骤

## 5.1 后端文件

- **新增：** `backend/src/router/SyncRouter.ts` —— 七个 capability 的 handler。
- **编辑：** [`backend/src/dao/SpaceDao.ts`](backend/src/dao/SpaceDao.ts) —— 加 `ensureMemoryBankRoot` 和 `ensureMemoryBankForRepo`，与 `createPersonalSpaceIfNeeded`（611-646 行）平行。复用 287-289 行的 `isInaccessiblePersonalSpace` 做 owner guard。
- **编辑：** [`backend/src/dao/DocDao.ts`](backend/src/dao/DocDao.ts) —— 确认 Personal Space inserts 不带 JM-flag 假设；通过 `startupMaintenance` 加 `(memoryBankFolderId, repoIdentity, commitHash) WHERE commitHash IS NOT NULL` partial unique index（**不写 migration 文件**）。
- **新增：** `backend/src/dao/MemoryBankSyncDao.ts` —— cursor 逻辑（含 move 事件）、path-keyed 文件 CRUD、版本守护写（upload / delete / move）、hash 簿记、保留 row id 的 rename。
- **不变：** [`backend/src/router/PushRouter.ts`](backend/src/router/PushRouter.ts)（老路径继续服务老客户端）。
- **核对：** [`backend/src/util/JolliMemoryBindings.ts`](backend/src/util/JolliMemoryBindings.ts) 没把 Personal Space 滤出 agent search path（关系 Decision 2）。

## 5.2 后端测试

- **每个 capability 一个测试：** cursor 推进；matching `baseVersion` 写通；stale → 409 + 当前 body；非文本绕过版本检查；delete 产生 tombstone；**move/rename**：matching `baseVersion` + 未被占 `toPath` 写通（row id 保留 + version 推进 + flag 跟随），stale → 409 at `fromPath`，被占 → 409 at `toPath`，缺失 → 404（曾被 rename 则带 `movedTo`），change feed 出 `move`（不是 delete+create），跨 branch 移动 work，path-traversal 两端都校验；manifest 首次调用自动 provision；七个 capability 都对非 owner 403。
- **AI merge handler：** 返回 `{ mergedBody, mergeSummary, model, qualitySignal }`；下次 change-feed 应答里可见持久化的 summary。
- **`DocDao.test.ts`：** partial unique index 让第二次同 summary push no-op；多个 `NULL`-commitHash row 可以为同一 `repoIdentity` 共存。
- **`SpaceDao.test.ts`：** `ensureMemoryBankRoot` 和 `ensureMemoryBankForRepo` 并发幂等。
- **集成测试：** 旧 `POST /api/push/jollimemory` 继续服务老客户端（不回归）。

## 5.3 客户端文件（plugin 团队拥有 —— 本 repo 不动）

- **CLI** ([`~/jolli/jolliai/cli/`](~/jolli/jolliai/cli/)): 把 post-commit pipeline 改成**写文件**到 `<localFolder>/<repoFolderName>/<branchFolderName>/summaries/<commit>.md`，不调 sync API。
- `~/jolli/jolliai/vscode/src/services/JolliMemoryApiService.ts` —— 把 `listJolliMemorySpaces` + chooser 换成七个 sync 调用。
- **新增：** `~/jolli/jolliai/vscode/src/services/MemoryBankSyncService.ts` —— 按 §4.2 实现 sync engine。
- `~/jolli/jolliai/vscode/src/services/JolliPushService.ts:165-254` —— 老 push 保留兼容老版本；升级饱和后可删。
- `~/jolli/jolliai/vscode/src/views/SidebarHtmlBuilder.ts:128-145` —— 渲染四个状态；`kb` tab 读本地 FS；"recently auto-merged (N)" 入口；Tier-3 一键二选一。
- `~/jolli/jolliai/vscode/src/views/BindingChooserWebviewPanel.ts` —— 新流程下死代码；可删。

## 5.4 客户端测试

- Sync service：变更检测区分"只本地" / "只服务端" / "都改了"；push 队列重试；Tier-1 干净合并；Tier-2 调 AI；AI 不可达时 Tier-3 浮出。
- rename 检测：500 ms 窗口 + 内容 hash 匹配 → move；否则 → delete + create。
- 编辑器集成：dirty buffer 上的 Tier-2 结果靠 VS Code 原生外部变更对话框。
- watcher：自身写不重触发 push；CLI 写的 summary 被 watcher 拾起；启动 discovery scan 把 orphan 文件对账上。
- CLI：post-commit hook 写到正确路径；CLI 不发任何网络请求。

## 5.5 Verification 场景（端到端）

1. **首次 opt-in。** 用户在设备 1 开 sync。后端自动 provision Personal Space + Memory Bank 根 + per-repo 子文件夹。本地 KB 空；commit 产 summary；sync 上传。同设备打开第二个 repo provision 第二个 per-repo Memory Bank。
2. **第二设备首次（默认拉全部）。** 设备 2 看到一次提示 → Sync Now。所有 per-repo Memory Bank 拉到本地。VS Code 还没打开的 workspace 也落到磁盘。
3. **Tier-2 AI 合并，文件正打开且 dirty。** 两设备改同一段；文件在设备 1 上打开且 dirty。AI 合并、正常写盘；VS Code 原生外部变更对话框出现。用户选 Reload（或保留自己的改动 —— 跟任何外部文件变更一样处理）。`✓ Synced`。
4. **Tier-1 静默合并。** 设备 1 改顶部，设备 2 改底部；都 push。loser 收 409 → diff-match-patch 干净合并 → 重传。无用户可见痕迹。
5. **Tier-2 AI 合并（文件没打开）。** 重叠改动；机械合并失败；LLM 合并；sidebar 出现"recently auto-merged"条目。
6. **Tier-3 二选一。** 重复 (5) 但 AI 不可达。`⚠ 1 conflict` → 用户选 → `✓ Synced`。
7. **二进制 last-modified-wins。** 两设备上传不同 `screenshot.png` 到同一 path；后写的胜。
8. **同 commit 重复 summary。** 两设备为同一 `(repoIdentity, commitHash)` 产 summary；partial unique index 让第二次推 200 no-op。
9. **跨用户隔离。** 同 org 里用户 B 有自己的 Personal Space + Memory Bank 根；七个 capability 都对用户 A 的 path 403。
10. **离线 + 重连。** 设备 2 断网；用户建 3 个 memory；`○ Offline — 3 changes queued`；重连 → 排空 → `✓ Synced`。
11. **外部同步替代方案。** 无 Jolli 账号；关 Jolli sync；`localFolder` 指给 iCloud Drive；第二台机器看到 KB；无服务器流量。
12. **并发 edit + delete。** edit 胜；`concurrentlyDeletedElsewhere: true` 徽标在两台设备上出现。
13. **rebase 孤儿处理。** force-push 重写 branch；孤儿 summary 留 7 天后浮到"Orphaned memories"分组。
14. **CLI / plugin handoff（都在跑）。** `git commit` → CLI 写 → plugin watcher 上传。CLI 无网络调用。plugin 没跑时文件躺磁盘上；下次 plugin 启动上传。
15. **rename 保身份。** 设备 1 把 `notes/foo.md` 改名为 `notes/daily.md`。watcher 合成 move；Cap 5 保留 row id、version chain、`lastMergeSummary`。设备 2 从 change-feed `move` entry 原地重命名 —— 不重新下载 body，不丢 flag。
16. **隐藏文件不同步。** `.DS_Store`、`.idea/workspace.xml` 等永不上传。同步根下的 symlink 也忽略。例外：`.jolli/` 按 §2.5（部分 server-coupled、部分 device-local）。
17. **CLI-without-plugin orphan discovery。** 用户在 plugin 没跑时 commit。后续打开 VS Code；plugin 启动 discovery scan 找到文件（磁盘上有，manifest 没有）；通过 Cap 3 入队。对称：manifest 有、磁盘没有 → 通过 Cap 4 入队。

---

# Decisions（规划期已定）

1. **配额阈值。** v1 每用户软上限 + 状态栏告警；不拒绝上传。具体阈值留给实现。服务端记录每 (user, org) 总字节数用于观测。
2. **Agent search scope。** `SearchJolliMemorySourceTool`（JOLLI-1336）只能查调用者自己的 Memory Bank —— 不能查别人的、不能通过 team-space 绑定。靠 `apiKeyCreatedById === space.ownerId` enforce。
3. **AI-merge 路由。** 两条路：(a) 个人 LLM key → 客户端直连 LLM，服务端永远看不到；(b) 没 key → 客户端调 Cap 7（后端代理）。代理路径的计费 / 计量本 plan 不管。
4. **Tier-2 到 Tier-3 升级条件。** 触发于：(a) AI 调用失败（超时 / HTTP / 不可达），或 (b) cheap output guard：空 body、拒绝 token 起头、长度 <10% 较短输入、JSON 解析失败。**无**语义检查。投资放在 prompt 质量。
5. **合并摘要持久化。** 作为文件元数据存（`lastMergeSummary`），不是单独的表。生命周期跟文件绑 —— 删文件，摘要消失。无保留计时器。sidebar "recently auto-merged" 列表 = 在选定时间窗（比如 30 天）内对 manifest 的扫描。合并前 body 不保留。
6. **AI-merge model 选择。** 直连 key 路径：用户在插件 LLM 设置里配的。代理路径：现有 agent 基础设施的默认 model。两条路都把 model 名字记在合并摘要旁边。
7. **CLI / plugin 并发 KB 访问。** CLI 只写内容文件；plugin 独占 `.jolli/`。它们永不写同 path。原子写处理同内容文件竞争。不需要锁文件。
8. **外部同步 + Jolli sync 冲撞。** 不做运行时检测。插件设置在 `localFolder` 字段旁显示静态提示让用户选一个 backend。检测启发式不可靠。
9. **rename 检测启发式。** 500 ms 窗口 + 内容 hash 匹配 → move；否则 → delete + create。常见平台上编辑器驱动的 rename 在窗口内成对发事件。
10. **隐藏文件和 symlink 无条件排除。** 任何 `.` 起头的文件 / 目录（除 `.jolli/`）和同步根下的 symlink。无条件 —— 不需要 `.jolliignore` 规则。
11. **v1 不做 block-level delta。** 所有上传整 body 传。未来 v2 可能给**文档加 chunked upload**。**二进制永远整文件 PUT** —— 不规划 delta 路径。Cap 3 协议向前兼容这种可选编码。
12. **删除恢复 UI 延后。** v1 有服务端 soft delete；web UI 留给 v2。数据保留在服务端；未来 UI 加上不需要后端改动。
13. **不做"文件正在使用"感知。** VS Code 插件无法可靠观察其他应用的文件句柄。VS Code 内 dirty buffer 靠编辑器原生外部变更对话框。外部编辑器：v1 接受小的覆盖风险；原子写保证无半文件损坏。
14. **不为多设备并发同步调优。** v1 设计目标是设备间顺序使用。两台同时在线还能工作（409 串行化 + 金字塔解决冲突），但不加 presence 信号、锁、实时推送让它感觉"原生"。实现影响：什么都不加 —— 已经用 polling + 乐观并发。这条单独写出来是为了切掉"另一台设备在线时 cursor 是不是该轮询更快"这种推测性需求 —— 答案是否。

---

# Open questions（实现期才定）

1. **`.jolli/` schema 枚举。** 两个 server-coupled 文件，规则不同：
   - `manifest.json`（客户端从磁盘重建）：每文件 `syncedHash`、`size`、`contentType`、repo 级字段（`repoIdentity`、branch 列表）。
   - `flags.json`（客户端只写 change feed 给的）：`lastMergeSummary` + 时间戳、`lastMergeModel`、`concurrentlyDeletedElsewhere`、`orphaned`。

   有没有其他值得提前枚举的字段（mime hint、custom tag）？建议实现期枚举；两个 schema 保持开放集，加字段不需要 migration。约定：磁盘可推导 → `manifest.json`；服务端驱动 → `flags.json`。