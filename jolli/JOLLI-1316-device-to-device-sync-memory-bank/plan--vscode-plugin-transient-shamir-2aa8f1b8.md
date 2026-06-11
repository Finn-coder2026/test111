---
type: plan
slug: vscode-plugin-transient-shamir-2aa8f1b8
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
- **Realtime sync over websocket / SSE.** v1 is **polling-only** — no server push for content changes or presence-beacon hand-offs. The beacon's specific polling cadence (20 s heartbeat while holder, 60 s retry while waiting) is detailed in §2.5.1.
- **Block-level delta uploads.** All uploads transfer the whole body. v2 may add chunked upload for documents only; binary files always whole-file PUT.
- **Deletion-recovery UI.** Server-side soft delete is in v1; web UI for "recently deleted KB files" is v2.
- **"File in use" detection.** A VS Code plugin can't reliably observe whether other applications hold a file open.
- **Auto-retry on beacon acquire failure.** A sync attempt is single-shot: heartbeat once, if not the holder, the attempt aborts and the UI surfaces the conflicting device. No polling loop, no automatic re-acquire timer, no "↻ Waiting for laptop" hold state. The user re-triggers sync when they want to try again (manual click; the next file-change or post-commit event also produces a fresh attempt). Real-time presence push (Mercure / SSE) is out of scope for the same reason — failure just hands control back to the user.

## 1.4 Hard constraints (not negotiable in v1)

- **No new column on existing tables.** Reuse the existing Personal Space (`isPersonal: true`). A new `MemoryBankMeta` table is allowed (it stores `.jolli/` content physically separate from `Doc` — see §2.5).
- **Single-active-sync per Personal Space.** At any moment, at most one client (plugin or CLI, on any device) holds the active sync beacon for a given Personal Space. **Writes are hard-enforced server-side**: Cap 3 / 4 / 5 from a non-holder return `423 Locked` with the current beacon — no matter how the client misbehaves, only the beacon holder can mutate state. **Reads are unrestricted**: Cap 1 / 2 / 6 succeed for any authenticated client so a passive device can still observe progress. See §2.5.1.
- **`.jolli/` content is hidden from Personal Space UI.** The directory name is `.jolli/` — leading-dot **hidden directory** by Unix convention (`ls` skips by default, macOS Finder hides, Windows Explorer hides when the user hasn't enabled "show hidden"). And `.jolli/` lives in `MemoryBankMeta`, not `Doc`. So hiding works on two layers: (a) OS-level file browsers treat the on-disk path as hidden; (b) every existing query against the `Doc` table (Personal Space listings, search, agent sources) is automatically blind to `.jolli/` because the rows don't live there — no per-query filter required.
- **This repo doesn't contain the CLI or VS Code plugin source.** CLI lives in `~/jolli/jolliai/cli/`, plugin in `~/jolli/jolliai/vscode/`. Anything this plan says about client behavior is **contract** for the client team to implement in those repos — never something we ship from `~/jolli/jolli-338/`.
- **Plain files on disk.** No SQLite, no opaque containers. Atomic writes (write-temp + rename). Portable JSON — no device-local absolute paths in any synced file.
- **Content-area allow-list: `.md` and `.json` only.** Inside the user-content area of a Memory Bank (`<repoFolder>/<branchFolder>/...`), only files with extensions `.md` or `.json` are synced. Everything else — `.exe`, `.png`, `.jpg`, `.gif`, `.pdf`, arbitrary user binaries — is ignored by the watcher, never queued for upload, and rejected server-side. `.jolli/` files are governed separately by §2.5 (its own allow-list: `.json` for the four meta files, `.txt` for `transcripts/`).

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
| **`repoIdentity`** | Opaque string identifying a repo. Two-tier fallback, client-resolved: **(1) git remote URL** when available, normalized via [`backend/src/model/JolliMemoryRepoBinding.ts`](backend/src/model/JolliMemoryRepoBinding.ts) (e.g., `https://github.com/owner/repo`). **(2) workspace folder name** (basename of the workspace root) otherwise — covers git-without-remote and non-git workspaces. Both tiers are deterministic, so two devices that share the same identity in their respective tier compute the same `repoIdentity`. Tier-2 collisions are the user's responsibility (two different projects with the same folder name will share a Memory Bank). No UUIDs — random IDs can't be reproduced cross-device. | Client. Server treats as passthrough — never parses. |
| **`repoFolderName`** | Filesystem-safe encoding of `repoIdentity`. Used as folder name on disk and in cloud. Recommended: `<sha256-prefix-8>-<slug>` → e.g. `a3f2c1-owner-repo`. Cannot equal `repoIdentity` directly because `/` and `:` are illegal as folder names. | Client. Deterministic — every device computes the same name from the same identity. |
| **`branchFolderName`** | Filesystem-safe encoding of raw branch name. Recommended: `/` → `^`. E.g. `feature/JOLLI-1336` → `feature^JOLLI-1336`. **Why `^`:** per `git check-ref-format`, `^` is **forbidden** in git branch names; it's legal in filenames on Unix and Windows. Using a character that can't appear in the original makes the encoding **collision-free** — no two distinct branches can map to the same folder name. (`__` was an earlier option but a branch literally named `foo__bar` would collide with `foo/bar`.) | Client. Server sees branch as just a path segment. |
| **`baseFingerprint`** | A **compound** baseline the client sends with every write — `{ baseHash, baseVersion, baseUpdatedAt }`. All three must match the server's current row for the write to succeed; any one mismatch → 409 + current state. Compound because `Doc` reuses the same integer `version` for the whole 30-min live-edit window (auto-save every 2 s), so `version` alone can't catch in-window concurrent writes — `hash` (body identity) and `updatedAt` (server clock) close the gap. See Decision 23 + §4.1.3. | Client tracks all three from the last successful read (Cap 2 / Cap 3 / Cap 5 response); stored in `manifest.json` per file as `syncedHash` / `syncedVersion` / `syncedUpdatedAt`. |
| **`clientManifest`** | Per-repo on-disk inventory snapshot the client writes at the end of every sync round and sends as the Cap 1 diff baseline next round. Replaces the earlier `(updatedAt, id)` cursor design — manifests survive client state loss / re-migrate because they can be rebuilt from server-side `MemoryBankMeta`. **Scope: one manifest per `(userId, orgId, repoIdentity)`** — i.e., one per per-repo Memory Bank. See §2.5.4 for the protocol contract. | Client builds from disk + server response; persists locally at `~/.jolli/jollimemory/.memory-bank/<repoFolderName>/manifest.json` and uploads via Cap 3 to `MemoryBankMeta`. |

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
   └─ 271fdc-my-notes/                   ← no remote → repoIdentity is the folder name "my-notes"
```

All folders identified by **stable ID, not by name**. A user manually creating a folder named "Memory Bank" cannot collide with the plugin's folder. User-authored docs in Personal Space sit alongside, unaffected.

## 2.4 Disk-side layout

User-visible content and hidden bookkeeping live in **two physically separate roots**:

```
<localFolder>/                                ← VS Code user-level setting; one per user; user-visible content only
├── a3f2c1-owner-repo/                        ← <repoFolderName>, auto-created on first push
│   ├── main/                                 ← <branchFolderName>
│   │  ├── summaries/<commit>.md              ⇅ uploaded
│   │  ├── plans/<id>.md                      ⇅ uploaded
│   │  └── notes/<id>.md                      ⇅ uploaded
│   └── feature^JOLLI-1336/
│      └── summaries/<commit>.md
└── 271fdc-my-notes/
    └── ...

~/.jolli/jollimemory/                         ← existing Jolli Memory CLI home (config.json, etc.)
└── .memory-bank/                             ← hidden Memory Bank bookkeeping; nested inside the CLI home because Memory Bank is a Jolli Memory feature
    ├── a3f2c1-owner-repo/                    ← per-repo subdir directly under `.memory-bank/`
    │   ├── manifest.json                     ← per-file inventory, keyed by fileId
    │   ├── flags.json                        ← per-file server-event flags cache
    │   ├── branches.json                     ← per-branch metadata, dedup by `branch` name
    │   ├── index.json                        ← per-commit index, dedup by (commitHash, parentCommitHash)
    │   ├── sync-state.json                   ← device-local, NOT synced (per-device lastSyncAt / scope / lastSentManifestHash)
    │   ├── transcripts/                      ← opt-in (default OFF) — see §2.5
    │   └── lock                              ← device-local, NOT synced
    └── 271fdc-my-notes/
        └── ...
```

`localFolder` is **a VS Code user-level (global) setting**, not workspace-level — every workspace points at the same root. This is what makes the "default pull everything" flow coherent (see §3.1). The user can point it at any path: inside a workspace, under iCloud Drive / Dropbox / Syncthing (external-sync backend), or a user-level directory.

`~/.jolli/jollimemory/.memory-bank/` lives **inside the CLI's own home** `~/.jolli/jollimemory/` (next to `config.json`) because Memory Bank is a feature of Jolli Memory. The leading-dot `.memory-bank/` is itself an OS-hidden directory; per-repo subdirs sit directly under it. Single root means: wipe one directory to reset all sync state, simpler client path resolution, one place to mark hidden. Decoupling hidden bookkeeping from `localFolder` means: (a) the user is free to point `localFolder` at an external-sync tool — `.memory-bank/` doesn't ride along and won't be touched by iCloud/Dropbox conflict resolution; (b) Personal Space UI never sees its contents because the on-disk root is invisible to the user.

**Directory hierarchy:** `.memory-bank/` lives **inside** `~/.jolli/jollimemory/` (alongside the CLI's existing `config.json`) because Memory Bank is a feature of Jolli Memory. Per-repo subdirs sit **directly inside** `.memory-bank/`. Bookkeeping granularity is **per-repo, not per-branch** — per-branch state lives inside `branches.json`; all branches of a repo share the same `manifest.json` / `flags.json` / `branches.json` / `index.json` / `sync-state.json`.

## 2.5 The `.memory-bank/` storage model

**All bookkeeping files are synced cross-device**, with one exception (`lock`). Everything under `.memory-bank/<repoFolderName>/` lives in a dedicated `MemoryBankMeta` table — physically separate from the `Doc` table where content files live. The same `.memory-bank/<rest>` path namespace is used on disk and over the wire (as the `relativePath` in `MemoryBankMeta`). This separation is what makes the "hidden from Personal Space UI" property automatic: existing `Doc` queries never see these rows at all.

| File | Cross-device synced | Storage |
|---|---|---|
| `manifest.json` | ✅ | `MemoryBankMeta`. **Produced by the `migrate` operation** (scanning local sources like `git log` to regenerate the local KB — see §2.5.5), **not by sync.** Sync uses it as the diff baseline (see §2.5.4) and **maintains it incrementally** as files change in/out, and **merges it on 409** via client-side business-aware logic (see §2.5.2). **Entries are keyed by `fileId`** (server-assigned `Doc.id` / `MemoryBankMeta.id`) — not by `path`, so a rename via Cap 5 just updates the entry's `path` field, never duplicates an entry, never loses sync history. Per-file entry: `{ path, syncedHash, syncedVersion, syncedUpdatedAt, localMtime, size, contentType }`. The three `synced*` fields together form `baseFingerprint` for the next write (see §2.2 / §4.1.3). Repo-level: `repoIdentity`, `manifestHash` (rollup over all entries for quick "no change" comparison). Branch list lives in `branches.json`, not here. Brand-new files that haven't been pushed yet are keyed by a `local:<uuid>` placeholder until the first successful Cap 3 returns the server-assigned `fileId`, at which point the client rekeys the entry. |
| `flags.json` | ✅ | `MemoryBankMeta`. Per-file server-event flags cache (`lastMergeSummary`, `lastMergeModel`, `concurrentlyDeletedElsewhere`, `orphaned`) populated from Cap 1 diff metadata. Entries keyed by `fileId`. Server-derived cache — merge on 409 is just re-fetch + re-derive from latest Cap 1 walk, no client-side business logic needed. |
| `branches.json` | ✅ | `MemoryBankMeta`. Per-branch metadata for this repo. Entries deduped by **`branch`** name (e.g. `"branch": "JOLLI-658-change-set-locks"`). What each entry carries (last summarized commit, branch-local flags, …) is the plugin team's domain. Merge on 409: client-side business-aware (branch lifecycle — created / renamed / deleted / force-pushed — drives entry transitions). |
| `sync-state.json` | ✗ — **device-local only** | Filesystem only. Holds **this device's** `lastSyncAt`, scope settings, and `lastSentManifestHash` (§4.1.1 short-circuit cache). All fields are per-device state — sharing across devices would be wrong (each device has its own last-sync time and short-circuit hash). |
| `index.json` | ✅ | `MemoryBankMeta`. Per-commit index — search / commit-graph view / branch-merge bookkeeping. Entries deduped by **`(commitHash, parentCommitHash)`** composite — a rebase that produces a new commit with a new parent is a different entry; a squash that collapses N commits into 1 is N entries → 1 new entry. Merge on 409: client-side business-aware (the squash / rebase logic that produced the local update is replayed on top of the freshly-pulled server version, then re-pushed). |
| `transcripts/<id>.txt` | ✅ **only if user opts in** (default OFF) | `MemoryBankMeta`. Raw AI session text. Privacy-sensitive — may include code, chat, API keys. Random-id filenames → naturally collision-free when sync is on. See §2.5.3. |
| `lock` | ✗ — device-local only | Filesystem only. Per-device `flock` advisory mutex between same-device plugin/CLI. Cross-device coordination is the beacon (§2.5.1), not this file. Clients hardcode-skip `<repoFolder>/.memory-bank/lock` in their upload paths. |

**On-disk path:** every bookkeeping file lives under `~/.jolli/jollimemory/.memory-bank/<repoFolderName>/...` — single hidden `.memory-bank/` directory holds all repos' state (see §2.4). NOT under `<localFolder>`. Server-side storage in `MemoryBankMeta` is unchanged by where the file sits on disk — the client owns disk-path resolution, the server only sees `relativePath` (which is still expressed as `<repoFolder>/.memory-bank/<rest>` over the wire, see §4.1).

**Directory hierarchy:** `.memory-bank/` is **global** (one hidden root for the whole user). Per-repo subdirs sit directly inside it; bookkeeping granularity is **per-repo, not per-branch** — per-branch state (and the list of known branches) lives inside `branches.json`.

JSON-file conflict resolution is **structural merge + dedupe** (§2.5.2), never the diff-match-patch / AI-merge pyramid.

## 2.5.1 Per-Personal-Space sync presence beacon (hard on writes, soft on reads)

To enforce single-active-sync (§1.4), the server maintains a Redis-backed presence record per Personal Space and **hard-rejects any non-holder write** (Cap 3 / 4 / 5 → 423 Locked) while letting reads (Cap 1 / 2 / 6) through with a `presenceWarning` advisory:

```
Redis key:  sync-presence:{<personalSpaceId>}
TTL:        60s
Value JSON: {
  holderApiKeyId, holderDeviceName, holderClientKind: "plugin" | "cli",
  startedAt, lastHeartbeatAt
}
```

`holderDeviceName` reuses the per-device API-key scoping introduced in commit `04912cb5` (JOLLI-1519). The value is the machine hostname.

Modeled directly on [`backend/src/util/ChangesetLockUtil.ts`](backend/src/util/ChangesetLockUtil.ts) (`setnxpx` / `extendLockIfOwner` / `releaseIfOwner`); a new `backend/src/util/SyncPresenceUtil.ts` is the verbatim counterpart with a different key shape and TTL.

**Three-endpoint protocol** (introduced as Capability 0, see §4.1):

| Endpoint | Behavior |
|---|---|
| `POST .../presence/heartbeat` | Acquire or extend. Returns `{ youAreHolder, currentPresence }`. CAS: no holder OR holder == caller → write; held by someone else → do not overwrite, return `youAreHolder: false`. |
| `GET .../presence` | Read-only; returns `currentPresence \| null`. |
| `DELETE .../presence` | `releaseIfOwner`. Client calls on graceful sync-round exit. |

**Enforcement model — hard for writes, soft for reads:**

| Capability | Caller is holder | Caller is NOT holder |
|---|---|---|
| **Cap 0** (heartbeat / get / release) | normal: extend / read / release | normal: `youAreHolder: false`, no error |
| **Cap 1** (diff against manifest) | 200 with `diff` | 200 with `diff` + `presenceWarning: true` |
| **Cap 2** (fetch body) | 200 with body | 200 with body + `presenceWarning: true` |
| **Cap 6** (manifest snapshot) | 200 with snapshot | 200 with snapshot + `presenceWarning: true` |
| **Cap 3** (upload) | normal | **423 Locked** + `{ currentPresence }` |
| **Cap 4** (delete) | normal | **423 Locked** + `{ currentPresence }` |
| **Cap 5** (move) | normal | **423 Locked** + `{ currentPresence }` |
| **Cap 7** (AI merge proxy) | normal | normal (no state change; just a proxy) |

**Why writes are hard but reads are soft:**

- **Writes (Cap 3/4/5) hard-enforced** — single-writer is a real invariant we want enforced regardless of client behavior. A buggy or malicious client that ignores `presenceWarning` cannot mutate state. This is the security guarantee.
- **Reads (Cap 1/2/6) soft** — a second device that just wants to see what's happening (sidebar of recent edits, observability, the "another device is syncing" toast itself) can still query. Reads don't create conflicts, so there's no benefit to blocking them.

**Belt-and-suspenders correctness:** even on the read path where `presenceWarning` is advisory, every write that does land still passes the existing `baseFingerprint` (§2.2) compound check. So a stale holder coming back online and trying to write with old fingerprints gets a 409 from baseFingerprint **before** the 423 question even arises. 423 catches "no beacon at all"; 409 catches "beacon valid but data is stale".

**Lifecycle (single-shot acquire, no polling-while-waiting):**

A sync attempt is **driven by an explicit trigger** — manual click in the plugin UI, the CLI's post-commit hook, etc. Each attempt:

1. `POST .../presence/heartbeat` — single call.
2. `youAreHolder: true` → run the sync round. During the round, the client re-heartbeats every 20 s to keep the lease alive (TTL is 60 s; 3× safety margin). On round end, `DELETE .../presence`.
3. `youAreHolder: false` → **abort this attempt**. Surface "another device (`<holder.deviceName>`) is syncing right now — try again later" to the user. Do **not** start a polling/waiting loop. The next sync attempt happens only when the user (or the next file-change / post-commit event) explicitly triggers one.

Mid-round, if a heartbeat fails (TTL expired, or another caller took the beacon during a network blip), the next Cap 3/4/5 returns 423 and the round aborts the same way — surface to user, no auto-retry.

If the holder crashes or its network drops, the 60 s TTL frees the beacon naturally — the next *explicit* sync trigger picks it up. Concurrent acquire attempts: Redis `setnxpx` atomicity guarantees exactly one wins.

## 2.5.2 `.jolli/*.json` conflict resolution — sync + client-side merge

`.jolli/*.json` files are synced as ordinary blobs over Cap 3 with the standard `baseFingerprint` (§2.2) optimistic-concurrency check. **The server never merges them** — it just stores the latest bytes and rejects stale writes with 409. **Merge is done client-side**, and the strategy depends on the file's semantics:

| File | Natural key (dedup) | Merge strategy on 409 |
|---|---|---|
| `manifest.json` | `fileId` (per-entry) | Client-side business-aware: re-fetch server's current manifest, replay local file-change events on top, re-push. Plan doesn't specify the algorithm — client team owns it. |
| `flags.json` | `fileId` (per-entry) | **Server-derived cache** — no business logic. On 409, re-fetch + re-derive from the latest Cap 1 walk. |
| `branches.json` | `branch` (per-entry) | Client-side business-aware: replay branch-lifecycle events (create / rename / delete / force-push) on the fresh server state, re-push. |
| `index.json` | `(commitHash, parentCommitHash)` composite | Client-side business-aware: replay git ops (squash collapses N→1, rebase changes parent, etc.) on the fresh server state, re-push. |
| `transcripts/<id>.txt` | (filename = random id) | Naturally collision-free; last-writer-wins via `baseFingerprint` if it ever happens. No merge logic. |
| `sync-state.json` | — | Device-local (§2.5), never synced, no merge possible. |
| `lock` | — | Device-local, never synced. |

**409 retry loop (the shape, same for all "business-aware" files):**

1. Client gets 409 + `currentBody` from server.
2. Client parses `currentBody` (the server's now-canonical state) AND its own local in-memory state.
3. Client runs its file-specific business-aware merge (squash detection, branch-lifecycle replay, file-change replay …).
4. Client re-pushes with the freshly-bumped `baseFingerprint`. Loop until 200 OK (or the merge engine decides to surface a Tier-3 conflict to the user — rare).

The plan only specifies the **transport contract** (sync via Cap 3, 409 = re-merge-and-retry, dedup by the natural key listed above). The **merge algorithm** is the client team's domain — different per file.

**Never invokes Cap 7 AI merge.** Structural / business-aware merges are deterministic; LLMs would inject nondeterminism.

## 2.5.3 Transcripts sync — user-controlled opt-in

`.jolli/transcripts/<id>.txt` contains raw AI conversation text and may include source code, chat history, or accidentally captured API keys. Treating it like the four meta JSON files (always-on sync) would be a privacy footgun. The plugin exposes a setting `syncTranscripts: boolean` (per-device, default **off**) governing both upload and download:

| `syncTranscripts` | Upload behavior | Download behavior |
|---|---|---|
| `false` (default) | Watcher and push queue skip `.jolli/transcripts/*` entirely; nothing ever leaves the device. | Cap 1 change-feed entries for transcripts are dropped; Cap 2 fetches and on-disk writes skipped. |
| `true` | Normal sync — uploaded and pulled like any `.jolli/*` file. | Normal sync. |

Per-device setting (not per-user across devices): each device decides what its own disk holds. The server is agnostic — it stores whatever any device pushes, returns whatever's requested. A user with Device A `syncTranscripts: true` and Device B `syncTranscripts: false` will see transcripts only on Device A; the server keeps them; Device B never writes them locally.

## 2.5.4 Manifest as the diff baseline for sync

`manifest.json` is **produced by `migrate`** (§2.5.5), not by sync. Sync **uses it as the baseline** and **incrementally maintains** individual entries as files change — it does **not** rewrite the whole manifest every round. On 409 conflicts during push, sync applies the client-side business-aware merge from §2.5.2.

Why manifest, not a `(updatedAt, id)` cursor: cursors can't be reconstructed after the client loses state; manifests can, because migrate scans the local KB to rebuild them.

**Protocol:**

1. **Migrate produces the initial manifest.** Entries are keyed by `fileId` (server-assigned `Doc.id` / `MemoryBankMeta.id`); brand-new local files use a `local:<uuid>` placeholder until first push assigns a real `fileId`. Each entry: `{ path, syncedHash, syncedVersion, syncedUpdatedAt, localMtime, size, contentType }`. Top-level: `manifestHash` (rollup over all entries).
2. **Each sync round begins** with the client sending its current `manifest.json` as `clientManifest` to Cap 1 (§4.1.1). Server compares against current `Doc` + `MemoryBankMeta` state and returns the diff:
   - `download` — server has it but client hash differs → client downloads, writes to disk, **updates that entry**.
   - `delete-local` — client has it but server has tombstone → client deletes locally, **removes/tombstones the entry**.
   - `rename-local` — server renamed → client renames in place, **moves the entry to the new path**.
   - no entry → server unchanged since the manifest was generated.
3. **Local push queue** is computed by the client comparing live disk against `clientManifest`:
   - on disk + in manifest, **hash matches** → unchanged, skip (this is the re-migrate protection).
   - on disk + in manifest, **hash differs** → local edit → Cap 3 push; **update entry on success**.
   - on disk + not in manifest → local create → Cap 3 push; **add entry on success**.
   - in manifest + not on disk → local delete → Cap 4 push; **remove/tombstone entry on success**.
4. **End of round:** client pushes the updated `manifest.json` itself (Cap 3, same `baseFingerprint` rules; 409 → §2.5.2 business-aware merge + retry).

**Key:** sync is an **incremental maintainer**, not the **creator** of `manifest.json`. The full manifest comes from migrate. If a client loses its local manifest, the user should re-run migrate; short-term fallback is to send an empty `clientManifest` to Cap 1 and let the server return the full state as `download` entries.

**Bandwidth:** for a personal-scale KB (N=O(100) files, ~100 bytes/entry), the manifest is O(10 KB) — O(1-2 KB) after gzip. Sending one per sync round is comfortable. For larger KBs a