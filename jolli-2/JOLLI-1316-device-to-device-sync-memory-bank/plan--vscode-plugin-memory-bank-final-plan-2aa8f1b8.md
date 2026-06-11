---
type: plan
slug: vscode-plugin-memory-bank-final-plan-2aa8f1b8
---

# Personal Memory Bank — Implementation Plan (GitHub-Backed)

> **⚠ 2026-05-18 backend contract update**: The endpoint schemas originally listed in this document (e.g., `POST /api/mb-sync/credentials` returning `{ gitUrl, token, expiresAt }`, `notify-push` using `{ sha }`) **are outdated**. The current authoritative definition is in [`jolli-1316-aggregate-merge-design.md`](jolli-1316-aggregate-merge-design.md):
>
> - `credentials` response adds `personalSpaceBacking` / `repoFullName` / `repoCloneUrl` / `defaultBranch` / `githubRepoCreated`
> - `notify-push` body changed to `{ commitSha, branch }`
> - New endpoints added: `GET /api/mb-sync/legacy-content` and `POST /api/mb-sync/complete-migration` (for the initial db→git migration)
> - `/api/mb-sync/ai-merge` returns 501 from the backend; the plugin uses a local Anthropic key
>
> The client-side implementation plan is in [`plan-personal-memory-bank-jolly-breeze.md §0.5`](plan-personal-memory-bank-jolly-breeze.md).
>
> This document is retained as an **architectural reference** (StorageProvider decisions, lock ordering analysis, UI copy constraints, phase breakdown). For endpoint fields and the db→git migration flow, refer to the design doc and jolly-breeze plan.

## 0. Document Scope and Decision Baseline

This document merges two source plans into **a single, immediately actionable phased delivery plan**:

- **Primary source**: [`vscode-plugin-memory-bank-sync-flow.md`](vscode-plugin-memory-bank-sync-flow.md) —
  GitHub Private Repo under the `jolli-vaults` org as the sync backend;
  the backend is reduced to a token broker + provisioner + webhook receiver + local mirror.
- **Absorbed source**: [`vscode-plugin-transient-shamir.md`](vscode-plugin-transient-shamir.md) —
  client-side disk layout, conflict pyramid, `migrate` operation, allow-list,
  transcripts opt-in, plugin/CLI role separation, UI states, phasing approach, and validation scenarios.

**Key architectural decisions (aligned)**:

| # | Decision | Value | Rationale |
|---|------|------|---------|
| A1 | Repo topology | **1 user = 1 GitHub repo**; source repos are partitioned into subdirectories within the repo | Simple provisioning (O(1) per user), one-time token mint, single backend mirror; subdirectory isolation within the repo is sufficient |
| A2 | Source of truth | **GitHub repo**; backend read-only mirror serves Web UI / agent | GitHub provides CDN + backup + audit out of the box; backend mirror is a read-path optimization only |
| A3 | Client-side git implementation | **System `git` CLI** (child_process) | Best protocol compatibility; Jolli's target users already have the git CLI installed (see [project_jolli_memory_target_audience.md](project_jolli_memory_target_audience.md)) |
| A4 | Backend credential storage | **AWS Parameter Store SecureString** | Consistent with [feedback_aws_parameter_store.md](feedback_aws_parameter_store.md) |
| A5 | Where sync metadata lives | Mostly **in git** (commit contents + branches); only `lock` / `sync-state.json` / token cache remain device-local | Lets GitHub be the idempotency source; clients no longer maintain cross-device sync metadata tables |
| A6 | Multi-tenant isolation | v1 shares the `jolli-vaults` org; schema reserves a per-tenant org switch | See sync-flow §10 |

---

## 1. System Overview

```
┌─────────────────────┐   git push/pull       ┌──────────────────────────────┐
│ VS Code Plugin      │ ◀─────────────────▶  │ github.com/jolli-vaults/     │
│ (~/jolli/jolliai/   │   x-access-token      │   <user-slug>                │
│  vscode/)           │                        │   (1 repo per user)          │
└────────┬────────────┘                        └──────────────┬───────────────┘
         │                                                    │
         │ POST /api/mb-sync/credentials                       │ webhook
         │ (Bearer <devKey>)                                   │ push
         ▼                                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ Jolli Backend                                                                │
│  ├─ Token broker      (mint installation token, TTL ≤ 1h, scoped to 1 repo) │
│  ├─ Provisioner       (create repo + upsert spaces + space_content_backings) │
│  ├─ Webhook receiver  (POST /v1/webhooks/github, HMAC-SHA256 verification)   │
│  ├─ Notify-push       (POST /api/mb-sync/notify-push, plugin active notify)  │
│  ├─ Reconciler        (cron, 1h, SHA reconciliation)                         │
│  └─ Local mirror      (/var/lib/jolli/vaults/<slug>/.git, read-path source)  │
└─────────────────────────────────────────────────────────────────────────────┘
         ▲                                                    ▲
         │ Web UI / agent reads                               │
         │                                                    │
┌────────┴─────────────┐                          ┌──────────┴──────────────┐
│ Frontend (Web UI)    │                          │ AI / Search / Index     │
└──────────────────────┘                          └─────────────────────────┘

Auxiliary links:
  - Private key → Parameter Store SecureString
  - Device API key (JOLLI-1519) → Plugin↔Backend authentication
  - GitHub App JWT → temporarily signed in memory → exchanged for Installation Token → fed to git CLI
```

**Two independent trust chains** (details in sync-flow §1.2):

1. **Jolli-owned**: Plugin uses `device key` to call the backend mint endpoint
2. **GitHub chain**: Backend signs an App JWT with the App private key, exchanges it for an Installation Token,
   returns it to the plugin via the backend; plugin feeds it to git commands via `GIT_ASKPASS`

---

## 2. Data Model and Disk Layout

### 2.1 Schema (backend)

**Reuses existing git-backed space infrastructure**. The Personal Memory Bank repo is essentially a
`backingType='git'` Personal Space — `spaces` + `space_content_backings` already covers
all required fields (see [Space.ts](backend/src/model/Space.ts) / [SpaceContentBacking.ts](backend/src/model/SpaceContentBacking.ts)).

**Two new rows created during provisioning**:

```text
spaces:
  id, slug, jrn, name='Memory Bank',
  backing_type='git',             ← already exists, enum 'db' | 'git'
  is_personal=true,
  owner_id=<userId>,
  ...

space_content_backings:
  space_id=<above>, type='git',   ← already exists, unique(space_id, type)
  repo='jolli-vaults/foster-personal-a3b7k9',  ← <owner>/<repo> format, consistent with existing convention
  branch='main',
  root_path='',
  include=['**/*.md', '**/*.json'],            ← content area allow-list naturally lives here
  exclude=null,
  last_indexed_commit_sha=null,    ← already exists, equivalent to the earlier draft's latest_commit_sha
  last_indexed_at=null,
  source_id=null, integration_id=null,         ← both null for Jolli-provisioned vaults
                                                  (distinguishes from user-connected Source/Integration repos)
```

**No new columns in v1**. The GitHub org name and installation_id are **globally unique**
(all tenants are installed under the same `jolli-vaults` org, sharing a single `installation_id`);
v1 has no per-tenant branching logic to read — putting them in the `tenants` table would just create dead columns.

In v1, these two values live **only** in `Config.ts` (pulled from SSM at startup, resident in process memory, see §8.2):

```
githubAppOrgName        = 'jolli-vaults'      ← SSM /jolli/github-app/.../org-name
githubAppInstallationId = <number>             ← SSM /jolli/github-app/.../installation-id
```

**How to handle per-tenant isolation in v2**: Add a separate association table (e.g.,
`tenant_git_overrides { tenant_id PK FK, github_org_name, github_installation_id }`).
The global `Config` values are used by default; a row in this table overrides them.
**Do not** go back and add columns to `tenants` — an association table means the 99% of tenants without overrides don't carry a NULL field.

**Why we should not add `personal_spaces.git_backend` / `git_repo_slug` / `git_repo_url` / `latest_commit_sha`**:

| Column we once considered adding | Actual location | Notes |
|---|---|---|
| `git_backend` ('github'/'gitea'/'byo') | `spaces.backing_type` ('db'/'git') | `'git'` already covers GitHub/Gitea/BYO (all use the git protocol); the GitHub vs. Gitea provider distinction **should not** be stored per-space — it can be derived from the global `Config` + repo URL |
| `git_repo_slug` | `space_content_backings.repo` | Already in `<owner>/<repo>` format; the slug is the `<repo>` portion |
| `git_repo_url` | Derived: `https://github.com/<repo>.git` (GitHub) or `https://<gitea-host>/<repo>.git` (Gitea) | Not stored; computed at read time |
| `latest_commit_sha` | `space_content_backings.last_indexed_commit_sha` | One-to-one correspondence |

**Distinguishing Jolli-provisioned vaults from user-connected external source repos**: Currently, a `SpaceContentBacking`
with both `source_id` and `integration_id` as null is treated as a "Jolli vault". If this feels too implicit,
a `provisionedBy enum('jolli','user') NOT NULL DEFAULT 'user'` column could be added — defer to implementation review (decision point D15).

**Note**: Per [feedback_jm_push_contract.md](feedback_jm_push_contract.md), the old JM push API routes are completely untouched;
the new sync API uses a separate router (e.g., `backend/src/router/SyncRouter.ts`), with zero regression.

### 2.2 GitHub Repo Layout (single user, single repo)

```
github.com/jolli-vaults/<user-slug>/      ← 1 repo per user
├── README.md                              ← placeholder only, pushed by backend on init
├── .gitignore                             ← built-in allow-list inverse rules
├── a3f2c1-owner-repoA/                    ← <repoFolderName>: source repo 1
│   ├── main/                              ← <branchFolderName>
│   │   ├── summaries/<commit>.md
│   │   ├── plans/<id>.md
│   │   └── notes/<id>.md
│   └── feature^JOLLI-1336/                ← raw branch is 'feature/JOLLI-1336'
│       └── summaries/<commit>.md
├── 9be481-owner-repoB/                    ← source repo 2
│   └── main/
│       └── summaries/<commit>.md
├── 271fdc-my-notes/                       ← no git remote → folder basename
│   └── ...
└── .transcripts/<id>.txt                  ← opt-in, excluded by .gitignore by default
```

**Slug / encoding rules**:

| Name | How it's computed | Who computes it | Purpose |
|------|--------|------|------|
| `<user-slug>` | **Directly reuses `spaces.slug`** — this column is already generated by [`generateUniqueSlug`](common/src/util/SlugUtils.ts#L63) inside [`SpaceDao.createPersonalSpaceIfNeeded`](backend/src/dao/SpaceDao.ts#L593), format `<slugify(name)>-<7-char nanoid lowercase+digit>`, length ≤ 88, cross-tenant collision probability ~1/36^7 ≈ 1/78 billion | **Already generated by existing code**; `JolliVaultProvisioningService` reads `space.slug` directly as the GitHub repo name | GitHub repo name |
| `repoIdentity` | `(1)` git remote URL (normalized) `(2)` workspace folder basename | **Plugin**, fallback chain | Source repo disambiguation |
| `repoFolderName` | `<sha256(repoIdentity)[:8]>-<slug>` | **Plugin**, deterministic | Subdirectory name within the repo |
| `branchFolderName` | `/` → `^` (`^` is forbidden in git branch names by `git check-ref-format`, but valid in the filesystem) | **Plugin** | Branch subdirectory name |

**Difference from sync-flow §1.2**: The formula written there — `sanitize(space.name)[:93] + '-' + base36(6)` —
was designed without knowledge that the project already has `SlugUtils.generateUniqueSlug`.
This plan corrects that by **directly reusing the existing slug**: no need to re-sanitize, no need to mint a new random suffix,
the column already exists in the DB, and the generation timing is already covered (generated when the personal space is created).
`SpaceDao.createPersonalSpaceIfNeeded` is not changed at all.
The only new step is **taking the existing `space.slug` and using it to create a GitHub repo**.

**Collision handling**: If GitHub `POST /orgs/jolli-vaults/repos` returns 422 (name taken),
the backend re-mints a `generateUniqueSlug` + UPDATE `spaces.slug` + retries once.
With 78 billion combinations, this will almost never trigger.

**Why `^`**: Argued in transient-shamir §2.2 — using a character that can never appear in a git branch name as a stand-in
means **encoding can never collide**; the `__` approach would conflict with a branch literally named `foo__bar`.

### 2.3 Device-Local Layout

```
<localFolder>/                                        ← VS Code user-level setting; this is the git working tree root
├── README.md
├── .git/                                             ← standard git working tree
├── a3f2c1-owner-repoA/<branchFolderName>/...         ← same as above; contents maintained by plugin
├── 9be481-owner-repoB/...
└── 271fdc-my-notes/...

~/.jolli/jollimemory/                                 ← existing Jolli Memory CLI home, already an OS hidden directory
├── config.json                                       ← existing device key etc. (no change)
├── sync-state.json                                   ← new: per-device lastSyncAt / scope settings
└── sync.lock                                         ← new: flock(), mutual exclusion between plugin/CLI on same machine
                                                       ← token cache is **in-process memory only**, never written to disk
```

**Key differences vs. transient-shamir**:

The `manifest.json` / `branches.json` / `index.json` / `flags.json` from transient-shamir are not
"artifacts of the sync protocol" — they are **Memory Bank's own product-level bookkeeping files**,
storing the inventory that the Memory Bank feature wants to maintain (which files exist, which branches,
which commits, what state each file is in). transient-shamir stored them in the `MemoryBankMeta` table for cross-device sync
because that architecture had nowhere else to put this information.

**In the new architecture, the GitHub repo itself is the Memory Bank's storage**, and these bookkeeping abstractions **disappear entirely**:

| What Memory Bank needs to know | How transient-shamir answered it | How we answer it |
|---|---|---|
| Which files exist and at what version | `manifest.json` | **GitHub repo contents + git's content-addressed hash** — `git ls-files` / `git cat-file` is the answer |
| Which branches the source repo has | `branches.json` | **The directory listing under `<repoFolderName>/`** — one subdirectory per `branchFolderName` |
| Which commits have been summarized | `index.json` | **The `summaries/<commitHash>.md` filename itself is the index** |
| Which files were recently AI-merged or concurrently deleted | `flags.json` | **Commit message convention** (`[jolli-mb] merge(<file>): <summary> [model=<name>]`), parsed by the backend mirror and served to the UI (see D16) |

**The key difference is not "git replaces the sync protocol" but "the GitHub repo replaces Memory Bank's self-bookkeeping"** —
the plugin / CLI no longer holds any Memory Bank domain inventory; it reads directly from the git working tree / GitHub mirror.

**Only 2 truly device-local files remain** (`sync-state.json` + `sync.lock`),
placed directly in `~/.jolli/jollimemory/` alongside `config.json` — no longer nested under a `.memory-bank/<user-slug>/`
subdirectory (transient-shamir's original design was to accommodate N sets of per-repo Memory Bank metadata;
with 1 user = 1 repo, N=1, the subdirectory is purely ceremonial).

`~/.jolli/jollimemory/` is already an OS hidden directory (dot-prefixed), invisible to external sync tools,
and the goal of physical decoupling from `<localFolder>` is automatically satisfied.

Token cache lives only in process memory (`expiresAt - 5min`), never written to disk — writing short-lived credentials to disk only increases the attack surface.

**Pending alignment decision D16** (new): Should flags-type information (lastMergeSummary, etc.) use commit message parsing
vs. a separate table maintained by the backend? Recommendation: commit messages — they are atomic with the commit, automatically synced across mirrors, and cheap for the Web UI to parse. However, if the number of flags explodes in the future, a separate table should be considered.

### 2.4 Allow-List and Exclusion Rules

Reuses transient-shamir §1.4 + Decision 18:

- Content area (`<repoFolderName>/<branchFolderName>/...`): **only** `.md` and `.json` are synced
- `.transcripts/`: `.txt` files, and only when `syncTranscripts: true`
- All `.`-prefixed files / directories (except `.transcripts/` when opted in): **not** committed to git
- Any symlinks: **not** tracked
- The repo root `.gitignore` is written by the plugin as a **second line of defense**:

```gitignore
# Personal Memory Bank — auto-managed allow-list
*
!.gitignore
!README.md
!*/
!*.md
!*.json

# transcripts only if syncTranscripts is on
.transcripts/
```

(If `syncTranscripts: true`, the plugin comments out the `.transcripts/` line before committing.)

---

## 3. Eight-Phase End-to-End Flow

Directly reuses the phase numbering from sync-flow §2–§9 (changes are in the "client actions" subsection of each phase).

### Phase 0 — One-Time Team Preparation

Follows sync-flow §2 + §14 exactly. **No change**.

Deliverables: GitHub App "Jolli Vault Sync" + installed to `jolli-vaults` + 4 Parameter Store parameters +
backend mint endpoint live + webhook endpoint live.

### Phase 1 — User First Login + Repo Provisioning

Follows sync-flow §3 steps 1–16. **A few client-side action refinements**:

- After step 14 git clone completes, the plugin **must not** directly push the entire `<localFolder>` contents;
  instead, first run `migrate` (see §4) to generate content files, then add + commit + push.
- Step 15 commit message uses a fixed prefix (to help the webhook distinguish client pushes from other writes):
  `[jolli-mb] <op>: <human-readable>` — e.g., `[jolli-mb] add: 12 summaries from migrate`.
- Step 16: the plugin **must** call `POST /api/mb-sync/notify-push`; do not rely solely on the webhook
  (the "primary path" of the three-layer fetch trigger, see sync-flow §4.2).

### Phase 2 — Daily Sync Round

Replaces the client-side portion of sync-flow §4 steps 1–14, **replaced with a git pull --rebase + push pipeline**:

```
[Plugin watcher fires (file change / poll tick)]
   │
   ▼
1. Same-device lock (~/.jolli/jollimemory/sync.lock, flock 10s timeout)
   contention → CLI exits with warning / plugin defers tick
   │
   ▼
2. Check token cache (in-memory first, disk fallback)
   expired or missing → POST /api/mb-sync/credentials → get new token → cache until expiresAt-5min
   │
   ▼
3. git fetch (origin main)
   no new remote commits → skip pull, jump to step 6
   │
   ▼
4. git pull --rebase
   ├─ clean rebase → continue
   └─ conflict → enter §5 conflict pyramid
   │
   ▼
5. Handle locally unstaged changes (written by user while watcher was running) via conflict pyramid
   Tier 1 = `git add` + commit (rebase has already merged at this point)
   │
   ▼
6. If there are new local commits (content files written by plugin/CLI in this round)
   git add → git commit -m "[jolli-mb] <op>: ..." → git push
   ├─ 200 → continue
   ├─ rejected (non-fast-forward) → jump back to step 3 to re-pull → push again; max 3 attempts
   └─ consistently failing → UI shows ⚠ network/git error, wait for next tick
   │
   ▼
7. POST /api/mb-sync/notify-push { sha: <newHead> } (fire-and-forget)
   │
   ▼
8. Release lock, UI → ✓ Synced
```

**Why `pull --rebase` instead of merge**:
- Avoids dirty merge commits
- transient-shamir §2.6 Tier 1 = diff-match-patch **becomes** git's built-in 3-way merge here;
  non-overlapping hunks pass through silently

**Frequency cap**: Peak ~10 rounds/h per plugin per user, well below GitHub's 5000 req/h installation limit.

### Phase 3 — Multi-Device Login

Follows sync-flow §5, **with one addition**: Device B's clone contains the KB that Device A produced after migration.
B can regenerate via `migrate` (plugin webview button); auto-regeneration does not happen by default.

### Phase 4 — Device Revocation

Follows sync-flow §6. Deleting the device key is sufficient (Jolli-owned layer); GitHub installation tokens expire automatically within ≤1h.
For the lost-phone emergency scenario, follow sync-flow §6 Option B.

### Phase 5 — Token Renewal

Follows sync-flow §7. **Cache boundary = `expiresAt - 5min`** (decision point D6).

### Phase 6 — S3 Cold Backup

Follows sync-flow §8. Daily cron at 03:00, `git clone --mirror` + tar.gz + encrypted upload to S3.
Retains 30-day rolling + permanent monthly snapshots.

### Phase 7 — Disaster Recovery / Gitea Switchover

Follows sync-flow §9. Path to self-hosted:

- **Switching the entire tenant (v1 → v2 full migration)**: Change only the global `Config.ts` values →
  update the `owner` portion of `space_content_backings.repo` for each space (`'jolli-vaults/<slug>'`
  → `'<gitea-org>/<slug>'`) → one-time data migration, no schema changes.
- **Switching individual tenants separately** (does not happen in v1, considered in v2): Add the
  `tenant_git_overrides` association table (see §2.1); do not go back and add columns to `tenants`.

---

## 4. The `migrate` Operation (adapted from transient-shamir §2.5.5)

### 4.1 When It Triggers

- **First setup**: When the user enables sync and `<localFolder>/<repoFolderName>/` does not exist locally → prompt
  "Rebuild Memory Bank from git history?".
- **User-triggered**: Plugin webview "Regenerate Memory Bank" button (useful after
  the source repo has undergone a heavy rebase / squash).
- **Recovery**: Plugin detects on startup that `<localFolder>/<repoFolderName>/` exists but
  the git working tree is dirty (detecting that someone other than git operations has written to it) → prompts the user.

### 4.2 What It Does

1. Iterates over the **target source repo's** `git log` (not the Memory Bank repo itself),
   and for each commit decides whether to generate a summary (may invoke an LLM).
2. Writes to `<localFolder>/<repoFolderName>/<branchFolderName>/summaries/<commit>.md` (atomic write).
3. Scans other local sources (plans / notes, etc.) and writes the corresponding files.
4. Does **not** call any sync API — reads only from local sources and writes to the local git working tree.
5. After completion, the sync round in §3 Phase 2 pushes the changes.

### 4.3 Re-migrate Protection

Reuses the core idea from transient-shamir Decision 22, **but implementation is fully delegated to git**:

- After the user runs migrate, all file mtimes are updated, but if the **content is unchanged**,
  `git status` will not list them (git compares content, not mtime).
- Therefore, re-migrate produces no commits → triggers no push → re-migrate is a cheap, idempotent operation.
- transient-shamir's `manifest.syncedHash` is replaced here by the git index — **no manual implementation needed**.

---

## 5. Conflict Pyramid (revised version, git as Tier 1)

| Tier | Trigger | Behavior | User experience |
|------|------|------|---------|
| **Tier 1 — Mechanical merge** | git can merge automatically during `git pull --rebase` / `git push` | git merges directly | Invisible to user, `✓ Synced` |
| **Tier 2 — AI merge** | Files with conflict markers after rebase | Plugin reads conflict markers → assembles base/local/remote (`git show :1:` / `:2:` / `:3:`) → calls LLM (directly with user's API key, or via backend Cap-7-equivalent) → writes merged body back → `git add` → `git rebase --continue` | Usually invisible; sidebar shows "recently auto-merged (N)" |
| **Tier 3 — Binary pick** | LLM call fails / output guard flags garbage / no network | UI `⚠ N conflicts` + single prompt `[Use mine] / [Use theirs] / [View diff]` | The only case requiring user action; **users are never asked to edit text** |

### 5.1 Tier 2 Detail

Consistent with transient-shamir §3.3 Tier 2, **implementation bound to git rebase**:

```
After git pull --rebase, git status reports UU notes/foo.md
   │
   ▼
plugin reads conflict markers
  base   = git show :1:notes/foo.md
  local  = git show :2:notes/foo.md   (HEAD)
  remote = git show :3:notes/foo.md   (origin/main)
   │
   ▼
call LLM:
  - user has configured a personal LLM key → plugin connects directly
  - otherwise → POST /api/mb-sync/ai-merge (backend proxy, equivalent to transient-shamir Cap 7)
   │
   ▼
guard checks LLM output:
  - non-empty, does not start with a refusal token, length ≥ 10% of the shorter input, JSON parses (if .json)
  - any check fails → fall back to Tier 3
   │
   ▼
atomically write notes/foo.md ← LLM mergedBody
git add notes/foo.md
git rebase --continue
   │
   ▼
push commit with message containing `[jolli-mb] merge: <mergeSummary>` (for audit purposes)
```

### 5.2 Tier 3 Detail

- Plugin UI: non-modal prompt with 4 buttons: `[Use mine] [Use theirs] [View diff] [Skip]`.
- `View diff` opens VS Code `vscode.diff` command (read-only side-by-side).
- `Use mine`: write local body → `git add` → `git rebase --continue` (then push).
- `Use theirs`: write remote body → `git add` → `git rebase --continue` (then push).
- `Skip`: `git rebase --abort` + leave a flag file for the next round.
- CLI mode: follows transient-shamir §2.8 Tier 3 CLI section (two paths depending on TTY).

### 5.3 Per-Type Strategy

| Type | Conflict handling |
|------|---------|
| `.md` content | Full Tier 1→2→3 |
| `.json` content | **Structured merge first** (following the `JolliMetaMergeUtil` approach from transient-shamir §2.5.2) → fall back to Tier 2 on failure |
| Binary | Not in the allow-list, never reaches this point |

---

## 6. UI / Plugin States

Fully adopts the four states from transient-shamir §2.7:

| State | Meaning |
|------|------|
| `✓ Synced` | Local git working tree is clean and matches origin |
| `↻ Syncing…` | git pull/push in progress, or Tier 2 LLM call in progress |
| `⚠ N conflicts` | N files awaiting Tier 3 resolution |
| `○ Offline` | Network unreachable; local commits have been generated and are waiting to push |

**Settings panel**:
- `localFolder` path
- `syncTranscripts` toggle (default off, see transient-shamir §2.5.3)
- Scope selector ("Everything" / "Selected folders")
- Static warning banner: *"If `localFolder` is also synced by iCloud / Dropbox / Syncthing,
  please disable Jolli sync — pick only one backend per device."*

---

## 7. Plugin / CLI Role Separation

Follows transient-shamir §2.8 approach, **with git replacing the sync API**:

| | VS Code plugin | CLI |
|---|---|---|
| Lifecycle | Long-running | Short-lived |
| Filesystem watcher | ✅ | ✗ |
| Periodic git fetch | ✅ (every N minutes, N TBD) | ✗ |
| Single sync round (`git fetch` + `pull --rebase` + local change commit + `push`) | ✅ | ✅ |
| Tier 1 / 2 / 3 | ✅ / ✅ / ✅ | ✅ / ✅ / ✅ (TTY) or ✅ / ✅ / **skip** (non-TTY) |
| Write content files | ✅ | ✅ (post-commit hook) |
| Maintain `~/.jolli/jollimemory/sync-state.json` |