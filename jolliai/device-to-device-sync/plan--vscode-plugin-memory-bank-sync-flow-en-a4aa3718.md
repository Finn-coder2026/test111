---
type: plan
slug: vscode-plugin-memory-bank-sync-flow-en-a4aa3718
---

# Personal Memory Bank Sync — Complete Flow

> **⚠ Backend contract has been updated (2026-05-18).** The endpoint paths
> below are correct (`/api/mb-sync/*`), but the request/response shapes and
> the db→git first-sync flow are authoritatively specified in
> [`jolli-1316-aggregate-merge-design.md`](jolli-1316-aggregate-merge-design.md):
>
> - **Response of `POST /api/mb-sync/credentials`** now includes
>   `alreadyVaultBound` (boolean; renamed from `personalSpaceBacking` in
>   b7070569 — `true` ↔ old `"git"`, `false` ↔ old `"db"`),
>   `repoFullName`, `repoCloneUrl`, `defaultBranch`,
>   `githubRepoCreated` (in addition to `token` + `expiresAt`).
> - **Body of `POST /api/mb-sync/notify-push`** is `{ commitSha, branch }`
>   (not `{ sha }`).
> - **New endpoints**: `GET /api/mb-sync/legacy-content` and
>   `POST /api/mb-sync/complete-migration` — used during db→git first-sync
>   migration (`alreadyVaultBound === false`).
> - **`POST /api/mb-sync/ai-merge`** returns 501 today; the plugin uses its
>   local Anthropic key path (Tier 2) instead.
>
> The flow described below is still structurally correct; treat shape
> details here as illustrative and consult the design doc for canonical
> contract. The client-side implementation plan tracks both:
> [`plan-personal-memory-bank-jolly-breeze.md §0.5`](plan-personal-memory-bank-jolly-breeze.md).

## 0. Scope

This document specifies the **end-to-end execution flow** for the v1 design (GitHub Private Repo under `jolli-vaults` org), covering:

- One-time team setup
- User first login + repo provisioning
- Regular sync round
- Multi-device login
- Device revocation
- Token renewal
- S3 cold backup
- Disaster recovery / v2 migration path

**Out of scope**:

- Whether to use git at all (see main spec)
- GitHub vs self-hosted comparison (see git-backend-comparison)
- Multi-tenant isolation details (see §10)

## 1. Key Concept Clarifications

### 1.1 Naming Collision: Two Kinds of "Org"

| Concept | Where | Owner | Count |
|---|---|---|---|
| **GitHub org** `jolli-vaults` | github.com | Jolli Inc. (the company) | **1, globally shared** |
| **Jolli tenant/org** | Jolli backend DB | Jolli's customer companies | N (one per customer) |

```
                 GitHub.com
                      │
                      └── jolli-vaults (a single GitHub org, owned by Jolli Inc.)
                              │
                              ├── my-notes-a3b7k9      (Alice's personal space repo)
                              ├── writing-vault-x9q2lm (Bob's personal space repo)
                              ├── space-k4m7nz         (Carol's personal space repo, pure-CJK name fell back)
                              └── work-log-p8r3vt      (Dave's personal space repo)


                 Jolli Backend DB
                      │
                      ├── tenant-A.jolli.app
                      │     ├── user Alice → personalSpace.gitRepoSlug = "my-notes-a3b7k9"
                      │     └── user Bob   → personalSpace.gitRepoSlug = "writing-vault-x9q2lm"
                      ├── tenant-B.jolli.app
                      │     └── user Carol → personalSpace.gitRepoSlug = "space-k4m7nz"
                      └── ...
```

### 1.2 Key Terminology

The terms below are listed in **call-chain order**. After reading this section, you should be able to mentally string together:
`App private key → sign App JWT → call installation with App JWT → exchange for Installation Token → use token to run git`.

---

**GitHub App**

- **What it is**: A "bot identity" provided by GitHub, registered by us (one-time) and holding an RSA private key
- **Difference from OAuth App**: An OAuth App represents a **user**; a GitHub App is an **independent identity**, not tied to any user
- **What it can do**: Sign JWTs with its private key to act on GitHub resources on behalf of its installations
- **In our design**: Register an app called "Jolli Vault Sync"; private key stored in SSM Parameter Store (SecureString, KMS-encrypted at rest)

---

**Installation**

- **What it is**: The concrete instance of "a GitHub App being **installed onto** an org/account"
- **Analogy**: App = "software", Installation = "the software's installation record on a specific machine"
- **Identifier**: Each installation has a numeric `installation_id` (e.g., `12345678`)
- **Scope**: The installation determines which repos the App can see (when installing, choose "All repositories" or specific ones)
- **In our design**: Install the App onto `jolli-vaults` org, get one `installation_id`, **shared by all users**

---

**App JWT** (short-lived, only used to exchange for tokens)

- **What it is**: An RS256 JWT signed with the App's RSA private key
- **TTL**: Maximum 10 minutes (GitHub hard limit)
- **Usage**: Can **only** call the `/app/...` family of management endpoints, e.g.:
  - `POST /app/installations/<id>/access_tokens` (exchange for Installation Token)
  - `GET /app/installations` (list installations)
- **Cannot**: Be used directly for git push/pull — the git protocol doesn't accept JWTs, only Installation Tokens
- **Issued by**: Backend signs in memory on-the-fly, **never persisted**
- **Lifecycle**: Sign → immediately exchange for Installation Token → discard

---

**Installation Token** (short-lived, used for actual git operations)

- **What it is**: An opaque string like `ghs_aBcDeF123...` (GitHub-prefixed scoped token)
- **How to obtain**: Call `POST /app/installations/<id>/access_tokens` with the App JWT; the body can **further restrict permissions**:
  ```json
  {
    "repositories": ["my-writing-notes-a3b7k9"],
    "permissions": { "contents": "write" }
  }
  ```
- **TTL**: Fixed 1 hour (GitHub hard limit, **cannot be shortened**)
- **Permission scope**: Intersection of `repositories` ∩ `permissions` declared at mint time
- **How to use**: As HTTPS Basic Auth password (username is `x-access-token`); the git command authenticates with this
- **In our design**: Backend mints and sends to plugin; plugin feeds it to `git` via `GIT_ASKPASS`

---

**Device key**

- **What it is**: A per-device API key **issued by Jolli itself**, introduced by JOLLI-1519
- **Unrelated to GitHub**: Used for authentication between Jolli backend and plugin, **never sent to GitHub**
- **Format**: The `jolliApiKey` (`sk-jol-…`) stored in `~/.jolli/jollimemory/config.json`. Its base64url-decoded payload carries `{ t: tenant, u: tenantUrl, o?: orgSlug }`.
- **Lifecycle**: Issued when user logs in on a specific device; can be revoked individually (delete the DB row)
- **Function**: When plugin calls `POST /api/mb-sync/credentials`, it sends `Authorization: Bearer <jolliApiKey>` **to the tenant subdomain** (`keyMeta.u`) with `x-tenant-slug` (path) and `x-org-slug` (`keyMeta.o`) headers. Bare-domain requests (no tenant subdomain) yield `403 tenant_resolution_failed`. Backend uses these to identify which user's which device, same path as `/api/push/jollimemory`.
- **Relationship to Installation Token**: Plugin uses the jolliApiKey to request an Installation Token from backend; backend mints only after the tenant-resolution middleware validates the key.

---

**Repo slug**

- **What it is**: The name of the GitHub repo corresponding to a user's personal space
- **Format**: `<sanitized-space-name>-<6-char base36 random>`
  - `sanitized-space-name` is at most 93 characters
  - Total length ≤ 100 (GitHub repo name hard limit)
- **Generation rule** (computed once at first sync, **never changes afterwards**):
  ```
  slug = (sanitize(space.name).slice(0, 93) || 'space')
       + '-'
       + randomBase36(6)

  sanitize steps:
    1. NFKD normalize
    2. lowercase
    3. replace non-[a-z0-9-] with -
    4. collapse consecutive -
    5. trim leading/trailing -
  ```
- **Examples**:
  - `My Writing Notes` → `my-writing-notes-a3b7k9`
  - `📝📝📝` → all-non-ASCII sanitizes to empty → fallback → `space-a3b7k9`
  - `Foster's Personal!` → `foster-s-personal-a3b7k9`
- **Full path**: `github.com/jolli-vaults/<slug>`
- **Rename behavior**: After space is renamed, slug **stays unchanged** (locked at creation; avoids URL invalidation / cache invalidation issues)
- **Collision handling**: 6-char base36 ≈ 2.1B combinations; if GitHub returns 422 (name taken) when creating the repo, retry once
- **One-to-one**: Each Jolli user = one personal space = **one** repo
- **PII note**: The slug may contain fragments of user-input space name; **not fully opaque** — see §13 risk matrix

---

### Relationship Diagram

```
                    ┌─────────────────┐
                    │ App RSA priv key│  (downloaded once, stored in SSM SecureString)
                    └────────┬────────┘
                             │ sign
                             ▼
                    ┌─────────────────┐
                    │ App JWT (10min) │  (generated in memory, ephemeral)
                    └────────┬────────┘
                             │ POST /app/installations/<id>/access_tokens
                             │ with repositories + permissions
                             ▼
                    ┌─────────────────┐
                    │ Installation    │  (TTL 1h, ghs_xxx)
                    │   Token         │  (narrowed to a single repo at mint)
                    └────────┬────────┘
                             │ HTTPS Basic Auth
                             ▼
                    ┌─────────────────┐
                    │ git clone/push  │  → github.com/jolli-vaults/<slug>
                    └─────────────────┘


  Independent parallel chain (Jolli's own auth):
                    ┌─────────────────┐
                    │ Device Key      │  (held by plugin)
                    └────────┬────────┘
                             │ Authorization: Bearer
                             ▼
                    ┌─────────────────┐
                    │ Jolli backend   │  → only enters the chain above after validation
                    └─────────────────┘
```

### 1.3 One GitHub App + One Installation = Covers All Users

**Users do not install any app, do not need a GitHub account, and never see GitHub.**

```
GitHub App "Jolli Vault Sync"  ←─── team registers once
        │
        │ install (installed only once)
        ▼
jolli-vaults (org, owned by Jolli)
        │
        └── all users' repos live in this org
```

The backend holds three secrets (all in SSM Parameter Store, SecureString/String as appropriate):
1. App private key (PEM, loaded into memory at boot)
2. `installation_id` (a number)
3. Webhook secret (HMAC-validates webhooks from GitHub)

Every time we mint a token for a device: sign an App JWT with these two → call `/app/installations/<id>/access_tokens` → get a scoped short-lived token.

### 1.4 Plugin-Side Git Implementation: System `git` CLI

**Choice**: The plugin uses `child_process` to invoke the system `git` command for clone / fetch / commit / push.

**Why**:

- **Strongest protocol compatibility** — all git servers are tested against git CLI behavior; fewest odd corner cases
- **Lowest maintenance cost** — upgrades and CVE fixes ride along with the OS package manager; plugin doesn't have to track a library
- **Best performance for large files / complex merges** — native binary, no need to pack/unpack in JS
- **Avoids extra native dependencies** (`nodegit` requires compiling libgit2; cross-platform distribution is painful)

**Prerequisites**:

- Jolli Memory's target users are developers, who **almost universally already have git CLI installed** — git is a baseline part of their daily toolchain (writing code, running CI, working with GitHub/GitLab all depend on it)
- Plugin **explicitly checks** `git --version` on startup; in the rare absent case, shows a friendly prompt to install
- This is a **deliberate relaxation** of R1's "no need to install git CLI" requirement — justified by the target-user profile

**Wrapper shape**:

```typescript
// Plugin-internal GitClient interface
interface GitClient {
  clone(url, dir, auth): Promise<void>
  fetch(dir, auth): Promise<void>
  commit(dir, files, msg): Promise<string>  // returns sha
  push(dir, auth): Promise<void>
  status(dir): Promise<{ ahead, behind, modified, ... }>
}

// Implementation uses child_process.spawn('git', [...])
// Credentials are passed via GIT_ASKPASS env var or credential helper script,
// to avoid putting the token in command-line arguments
```

**Credential-passing security essentials**:

- **Never** concatenate the token into the URL passed to `git` (it leaks into `ps` and shell history)
- Use `GIT_ASKPASS` pointing to a one-shot script inside the plugin, which reads the token from an env var
- Or use `git -c credential.helper='!f() { ...; }; f'` inline helper
- Token lives only in the child process's env vars, never written to a file, never written to `~/.git-credentials`

## 2. Phase 0: One-Time Team Setup

```
[Tech Lead + Security]
   │
   ├── ① Create GitHub org: jolli-vaults
   │       Free plan, unlimited private repos
   │       (Decision D1: whether a dedicated org is needed)
   │
   ├── ② Register GitHub App "Jolli Vault Sync"
   │       Permissions:
   │         - contents: read/write
   │         - metadata: read
   │         - administration: write (for repo creation)
   │       Webhook URL: https://backend.jolli.ai/v1/webhooks/github
   │       Webhook secret: <random 32 bytes>
   │       Download .pem private key
   │
   ├── ③ Install the App onto jolli-vaults org
   │       → obtain installation_id (e.g., 12345678)
   │
   ├── ④ Private key + installation_id + webhook secret → AWS Parameter Store
   │       (SecureString type, KMS-encrypted)
   │       Backend pod fetches via IAM Role
   │
   ├── ⑤ Backend schema additions (on personal_spaces table, since 1 user = 1 space = 1 repo):
   │       personal_spaces.gitBackend       ENUM('github','gitea','byo')
   │       personal_spaces.gitRepoSlug      VARCHAR(100) (nullable)
   │       personal_spaces.gitRepoUrl       VARCHAR (computed or stored)
   │       personal_spaces.latestCommitSha  VARCHAR (nullable)
   │
   └── ⑥ Deploy backend with two new endpoints:
           POST /api/mb-sync/credentials
           POST /v1/webhooks/github
```

**Note**: This step is **done only once**; all users share the same App + installation.

## 3. Phase 1: User First Login + Repo Provisioning

```
[User]                [VSCode Plugin]              [Jolli Backend]              [GitHub]
  │                          │                            │                          │
  │ 1. Log in to Jolli       │                            │                          │
  ├─────────────────────────▶│                            │                          │
  │                          │ 2. OAuth, obtain           │                          │
  │                          │    device-scoped API key   │                          │
  │                          │    (JOLLI-1519)            │                          │
  │                          │                            │                          │
  │ 3. User starts using KB  │                            │                          │
  ├─────────────────────────▶│                            │                          │
  │                          │ 4. First sync triggers      │                          │
  │                          │    POST /api/mb-sync/      │                          │
  │                          │    credentials             │                          │
  │                          │    Header: Bearer <devKey> │                          │
  │                          ├───────────────────────────▶│                          │
  │                          │                            │                          │
  │                          │                            │ 5. Validate devKey       │
  │                          │                            │ 6. Look up               │
  │                          │                            │    space.gitRepoSlug     │
  │                          │                            │    → null (first time)   │
  │                          │                            │                          │
  │                          │                            │ 7. Generate slug:        │
  │                          │                            │    sanitize(space.name)  │
  │                          │                            │    .slice(0,93)          │
  │                          │                            │    + '-' + rand36(6)     │
  │                          │                            │    (retry once on        │
  │                          │                            │    collision)            │
  │                          │                            │                          │
  │                          │                            │ 8. Sign App JWT (10min)  │
  │                          │                            │    (in memory, RS256)    │
  │                          │                            │                          │
  │                          │                            │ 9. Mint admin token      │
  │                          │                            │    (no repositories      │
  │                          │                            │    filter — slug not     │
  │                          │                            │    created yet)          │
  │                          │                            │    POST /app/install-    │
  │                          │                            │    ations/<id>/access_   │
  │                          │                            │    tokens                │
  │                          │                            │    Auth: Bearer <JWT>    │
  │                          │                            │    { permissions:        │
  │                          │                            │       {administration:   │
  │                          │                            │        write} }          │
  │                          │                            ├─────────────────────────▶│
  │                          │                            │◀── admin token ──────────┤
  │                          │                            │                          │
  │                          │                            │ 10. Create repo          │
  │                          │                            │     POST /orgs/jolli-    │
  │                          │                            │     vaults/repos         │
  │                          │                            │     Auth: token          │
  │                          │                            │       <admin>            │
  │                          │                            │     { name: "<slug>",    │
  │                          │                            │       private: true,     │
  │                          │                            │       auto_init: true }  │
  │                          │                            ├─────────────────────────▶│
  │                          │                            │◀─── 201 Created ─────────┤
  │                          │                            │                          │
  │                          │                            │ 11. Write DB:            │
  │                          │                            │     space.gitRepoSlug =  │
  │                          │                            │     "<slug>"             │
  │                          │                            │     space.gitBackend =   │
  │                          │                            │     "github"             │
  │                          │                            │                          │
  │                          │                            │ 12. Mint scoped token    │
  │                          │                            │     (limited to this     │
  │                          │                            │     single repo)         │
  │                          │                            │     POST /app/install-   │
  │                          │                            │     ations/<id>/access_  │
  │                          │                            │     tokens               │
  │                          │                            │     Auth: Bearer <JWT>   │
  │                          │                            │     { repositories:      │
  │                          │                            │         ["<slug>"],      │
  │                          │                            │       permissions:       │
  │                          │                            │         {contents:write} │
  │                          │                            │     }                    │
  │                          │                            ├─────────────────────────▶│
  │                          │                            │◀─── { token: "ghs_..."   │
  │                          │                            │     expires_at: +1h }    │
  │                          │                            │                          │
  │                          │◀── 200 OK ─────────────────│                          │
  │                          │    { gitUrl: "https://     │                          │
  │                          │       github.com/jolli-    │                          │
  │                          │       vaults/<slug>.git",  │                          │
  │                          │      token: "ghs_...",     │                          │
  │                          │      expiresAt: ... }      │                          │
  │                          │                            │                          │
  │                          │ 13. Cache token in memory  │                          │
  │                          │     until expiresAt - 5min │                          │
  │                          │                            │                          │
  │                          │ 14. git clone              │                          │
  │                          │     auth: { username:      │                          │
  │                          │       "x-access-token",    │                          │
  │                          │       password: token }    │                          │
  │                          ├──────────────────────────────────────────────────────▶│
  │                          │                                                       │
  │                          │◀──── empty repo (just README) ────────────────────────┤
  │                          │                                                       │
  │                          │ 15. Add local KB files to workspace                   │
  │                          │     git add + commit + push                           │
  │                          ├──────────────────────────────────────────────────────▶│
  │                          │                                                       │
  │                          │ 16. POST /api/mb-sync/notify-push                         │
  │                          │     { sha: <pushed-sha> }                             │
  │                          ├───────────────────────────▶│                          │
  │                          │                                                       │
  │                          │                                          [GitHub also fires webhook]
  │                          │                            ◀────── POST /v1/webhooks/github
  │                          │                                                       │
  │                          │                            │ Dual trigger, same      │
  │                          │                            │ idempotent handler      │
  │                          │                            │ (details §4 / §4.2):    │
  │                          │                            │  - verify auth          │
  │                          │                            │  - if sha != space.    │
  │                          │                            │    latestCommitSha →   │
  │                          │                            │    fetch into local     │
  │                          │                            │    mirror               │
  │                          │                            │  - update space.latest │
  │                          │                            │    CommitSha = sha      │
  │                          │                            │
  ▼                          ▼                            ▼                          ▼
```

**Key invariants**:
- User **never sees** any git/repo/token
- Slug is `<sanitized-space-name>-<6-char random>` (may contain user-input fragments; see §13 PII risk row)
- Token lives only in plugin process memory

## 4. Phase 2: Regular Sync Round

```
[Plugin]                              [Backend]                         [GitHub]
   │                                      │                                 │
   │ 1. Detect KB file change             │                                 │
   │    (debounced 2s)                    │                                 │
   │                                      │                                 │
   │ 2. Check in-memory cache:            │                                 │
   │    token still valid?                │                                 │
   │    (now < expiresAt - 5min)          │                                 │
   │                                      │                                 │
   │  ├─ Yes ─▶ jump to step 5            │                                 │
   │  └─ No  ─▶                           │                                 │
   │                                      │                                 │
   │ 3. POST /api/mb-sync/credentials     │                                 │
   ├─────────────────────────────────────▶│                                 │
   │                                      │ a. Validate devKey              │
   │                                      │ b. space.gitRepoSlug exists     │
   │                                      │ c. Mint token (skip provision)  │
   │                                      ├────────────────────────────────▶│
   │                                      │◀──── token, expiresAt ──────────┤
   │                                      │                                 │
   │◀── { gitUrl, token, expiresAt } ─────┤                                 │
   │                                      │                                 │
   │ 4. Update in-memory cache            │                                 │
   │                                      │                                 │
   │ 5. git fetch                          │                                 │
   ├──────────────────────────────────────────────────────────────────────▶│
   │◀──── remote unchanged / new commits ─────────────────────────────────│
   │                                      │                                 │
   │ 6. (On conflict) local merge / AI    │                                 │
   │                                      │                                 │
   │ 7. commit + push                     │                                 │
   ├──────────────────────────────────────────────────────────────────────▶│
   │◀──── 200 ─────────────────────────────────────────────────────────────│
   │                                                                       │
   │ 8. POST /api/mb-sync/notify-push         │                                 │
   │    Header: Bearer <devKey>           │                                 │
   │    { sha: <pushed-sha> }             │                                 │
   ├─────────────────────────────────────▶│                                 │
   │◀──── 200 (fire-and-forget) ──────────│                                 │
   │                                      │                                 │
   │                                              [Also: GitHub webhook]
   │                                      ◀──── POST /v1/webhooks/github ──┤
   │                                      │  (may arrive before step 8,    │
   │                                      │   after, or be lost entirely)   │
   │                                      │                                 │
   │                                      │  ── Dual trigger, same         │
   │                                      │     idempotent handler ──       │
   │                                      │                                 │
   │                                      │ 9. Verify (HMAC for webhook /  │
   │                                      │    devKey for notify-push)      │
   │                                      │                                 │
   │                                      │ 10. Proceed only if             │
   │                                      │     <sha> != space.latest       │
   │                                      │     CommitSha (SHAs are not    │
   │                                      │     ordered; dedup with ≠)     │
   │                                      │                                 │
   │                                      │ 11. Mint internal read-only    │
   │                                      │     token                       │
   │                                      │     permissions:                │
   │                                      │       contents:read             │
   │                                      ├────────────────────────────────▶│
   │                                      │◀──── token ─────────────────────┤
   │                                      │                                 │
   │                                      │ 12. git fetch into backend's   │
   │                                      │     local mirror:               │
   │                                      │     /var/lib/jolli/vaults/      │
   │                                      │       <slug>/.git               │
   │                                      ├────────────────────────────────▶│
   │                                      │◀──── pack data ─────────────────┤
   │                                      │                                 │
   │                                      │ 13. UPDATE space.latest         │
   │                                      │     CommitSha = <new-sha>       │
   │                                      │                                 │
   │                                      │ 14. (Optional) trigger          │
   │                                      │     downstream indexing/cache:  │
   │                                      │     - rebuild personal space    │
   │                                      │       content index             │
   │                                      │     - invalidate relevant API   │
   │                                      │       cache                     │
   ▼                                      ▼                                 ▼
```

**Frequency**: Peak ~10 rounds/hour per user, far below GitHub's 5000 req/h installation limit.

### 4.1 Why Backend Pulls a Local Copy

After the plugin pushes to GitHub, **GitHub is the source of truth**, but the backend needs to read the content directly. Otherwise:

- When a user opens their personal space in **Jolli's Web UI**, they don't see the latest content (the Web UI can't pull from GitHub directly without exposing git to the frontend)
- Backend's **AI / indexing / search** features can't work on the latest KB data
- Cross-user analysis and platform-level operations lack a data source

So the **backend maintains a local mirror per space**:

| Aspect | Description |
|---|---|
| Storage location | `/var/lib/jolli/vaults/<slug>/.git` (bare repo or with worktree) |
| File system | Single-backend-node uses local SSD; multi-node uses EFS / shared volume |
| Auth | Backend mints its own short-lived read token per fetch (doesn't reuse the one sent to plugin) |
| Size estimate | A user's KB is typically <10MB; 100k users ≈ 1TB, acceptable |

**Key invariant**: The Web UI / internal API **never** calls GitHub directly — they only read from the backend's local mirror. This way, GitHub availability fluctuations don't affect the read path, and we don't ship GitHub tokens to the frontend.

### 4.2 Three-Layer Fetch Triggering: Guarding Against Webhook Loss

GitHub webhooks aren't 100% reliable:
- GitHub's own rate limits / occasional outages can drop messages
- Backend transient 503 / deploy windows can miss webhooks (GitHub retries for 24h, but users are already waiting for updates during that window)
- Misconfigured webhook secret can cause silent failures

So the backend's fetch trigger has **three layers of fallback**, **all routed through the same idempotent handler** (deduped via `sha != space.latestCommitSha` — SHAs are hex strings with no ordering relation, so use `≠` rather than `>`):

| Layer | Trigger source | Latency | Reliability | Role |
|---|---|---|---|---|
| **1. Plugin proactive notify** | Plugin calls `POST /api/mb-sync/notify-push` immediately after successful push | ~100ms | High (plugin can retry) | **Primary path**, ensures Web UI sees updates right after user pushes |
| **2. GitHub webhook** | GitHub auto-POSTs to `/v1/webhooks/github` | ~1-3s | Medium (subject to GitHub rate limits, may drop) | **Backup path**, catches cases where plugin didn't notify (e.g., plugin crashed, network interrupted) |
| **3. Reconciler fallback** | Hourly cron compares SHA | ≤1h | Very high | **Final fallback**, catches the rare case where both 1 and 2 failed |

**Plugin proactive notify endpoint**:

```
POST /api/mb-sync/notify-push
Header: Authorization: Bearer <devKey>
Body: { sha: "abc123..." }
Response: 200 (fire-and-forget; backend processes fetch async)
```

- Plugin side: call immediately after `push` returns 200; failure does **not** block the user — webhook + reconciler will still cover it
- Backend side: handler shares code path with the webhook handler; if `sha == space.latestCommitSha`, return 200 immediately (already processed)
- Auth: uses devKey, same as the mint-token endpoint; no new auth mechanism needed

**Out-of-order arrival handling** (webhook and notify-push can race):

Consider: plugin pushes A→B in quick succession; notify(B) arrives at backend before notify(A).
1. notify(B) arrives → fetch GitHub → HEAD=B → UPDATE latest=B ✓
2. notify(A) arrives → `A != latest(B)` → fetch GitHub → HEAD is still B → if we naively `UPDATE latest = request.sha`, we'd **rewind** to A

**Fix**: When updating, **don't trust the sha in the request**; read the actual HEAD of the local mirror after fetch:

```
on (sha from webhook/notify-push):
  if sha == space.latestCommitSha: return 200 (no-op)
  git fetch into local mirror
  actualHead = git rev-parse HEAD@{upstream}     // actual current HEAD
  UPDATE space.latestCommitSha = actualHead       // use the actual value, not the sha from the request
```

This way, regardless of arrival order, `latest` always reflects the true current HEAD and never rewinds.

The `sha != latest` check is only used to decide **whether to fetch**, not what to write. A stricter `sha reachable from latest` check (to skip fetches for old shas) is unnecessary in our case — repeated fetches are cheap idempotent operations; the cost of one extra fetch is far less than the implementation complexity.

## 5. Phase 3: Multi-Device Login

```
[User on Device B]    [Plugin B]              [Backend]                  [GitHub]
   │                     │                        │                          │
   │ 1. Log in to Jolli  │                        │                          │
   ├────────────────────▶│                        │                          │
   │                     │ 2. Get device key B    │                          │
   │                     │    (different from A)  │                          │
   │                     │                        │                          │
   │                     │ 3. POST /api/mb-sync/  │                          │
   │                     │    credentials         │                          │
   │                     ├───────────────────────▶│                          │
   │                     │                        │ 4. Validate devKey B     │
   │                     │                        │ 5. space.gitRepoSlug     │
   │                     │                        │    already exists        │
   │                     │                        │    → mint directly       │
   │                     │                        ├─────────────────────────▶│
   │                     │                        │◀── token (different one)─┤
   │                     │                        │                          │
   │                     │◀── { gitUrl: same URL  │                          │
   │                     │     token: new one }   │                          │
   │                     │                        │                          │
   │                     │ 6. clone same repo,    │                          │
   │                     │    pull, push as usual │                          │
   ▼                     ▼                        ▼                          ▼
```

**Both devices share the same repo**, tokens fully independent. Concurrent pushes to the same branch are handled by git itself (the second one must pull/rebase).

## 6. Phase 4: Revoke a Device

```
[User]              [Jolli Settings UI]         [Backend]                  [GitHub]
   │                       │                        │                          │
   │ 1. Click "Revoke      │                        │                          │
   │    Device B"          │                        │                          │
   ├──────────────────────▶│                        │                          │
   │                       │ 2. DELETE /v1/devices/B│                          │
   │                       ├───────────────────────▶│                          │
   │                       │                        │ 3. UPDATE devices SET    │
   │                       │                        │      revokedAt = now()   │
   │                       │                        │    WHERE id = B          │
   │                       │                        │                          │
   │                       │◀── 200 ────────────────│                          │
   ▼                       ▼                        ▼                          ▼
```

### What about the still-alive 1h token on Device B?

- **Default (Option A)**: Let it expire naturally (invalid within ≤1h); Device B can't mint a new one (devKey is now invalid)
- **Emergency (Option B, e.g. lost phone)**: GitHub has no API to "revoke all tokens for an installation" — `DELETE /installation/token` only revokes the token in the Authorization header, not in bulk. To force-invalidate all of them immediately, you must **uninstall the App and re-run §14.4 to reinstall** (getting a new `installation_id`; all old tokens become invalid), at the cost of **every other device having to re-onboard**. Rarely worth it — the 1h natural expiry is already a small exposure window.

## 7. Phase 5: Token Renewal (Long Sync Crossing the 1h Boundary)

```
[Plugin]                                                                [GitHub]
   │                                                                       │
   │ 1. Big sync starts (T=0)                                              │
   │    cached token: expires at T+55min (= T+1h - 5min)                   │
   │                                                                       │
   │ 2. clone / fetch                                                      │
   ├──────────────────────────────────────────────────────────────────────▶│
   │                                                                       │
   │ 3. Local AI merge / conflict resolution... 50min                      │
   │                                                                       │
   │ 4. push (T=53min)  ← still within cache validity                      │
   ├──────────────────────────────────────────────────────────────────────▶│
   │◀── 200 ───────────────────────────────────────────────────────────────│
   │                                                                       │
   │ [Alternative: T=58min, want to push, cache expired]                  │
   │                                                                       │
   │ 5. cache miss → call backend mint again                               │
   │ 6. Get new token → push                                               │
   │ 7. ~200ms extra latency, imperceptible to user                        │
   ▼                                                                       ▼
```

**Cache strategy** (Decision D6, ~~original~~): ~~Cache until `expiresAt - 5min`, leaving a 5-minute buffer for clock drift.~~

**Revised 2026-05-19** — `plan-personal-memory-bank-jolly-breeze.md §0.6` supersedes D6. The implementation mints fresh credentials at the start of every sync round (no cross-round cache). The "Phase 5" scenario above (token expiry inside a 50-minute round) is now handled by mid-round 401/404 detection in `GitVaultClient.push` → at-most-one re-mint in `SyncEngine` → retry the failing step (up to 3 attempts total per step). The motivation is correctness over latency: the cache used to mask GitHub repo state changes (deleted-repo / backing-type flipped) until expiry, which produced silent offline rounds.

## 8. Phase 6: S3 Cold Backup (Daily Cron)

```
[Cron, daily 03:00]              [Backend Worker]             [GitHub]            [S3]
        │                              │                          │                 │
        ├─────── trigger ─────────────▶│                          │                 │
        │                              │                          │                 │
        │                              │ 1. List all user repos   │                 │
        │                              │    (from DB)             │                 │
        │                              │                          │                 │
        │                              │ 2. For each user repo:   │                 │
        │                              │                          │                 │
        │                              │    a. Mint app JWT       │                 │
        │                              │    b. Mint read token    │                 │
        │                              │       for this repo      │                 │
        │                              ├─────────────────────────▶│                 │
        │                              │◀── token ────────────────│                 │
        │                              │                          │                 │
        │                              │    c. git clone --mirror │                 │
        │                              ├─────────────────────────▶│                 │
        │                              │◀── bare repo ────────────│                 │
        │                              │                          │                 │
        │                              │    d. tar.gz + encrypt   │                 │
        │                              │    e. Upload to S3       │                 │
        │                              ├──────────────────────────────────────────▶│
        │                              │                          │                 │
        │                              │ 3. Write to backup_log   │                 │
        ▼                              ▼                          ▼                 ▼
```

**Retention policy**: Daily full backup + 30-day rolling window + monthly archive (permanent).

## 9. Phase 7: Disaster Recovery (Migrate to Self-Hosted Gitea)

```
[Ops] decides to migrate
   │
   ├── 1. Prepare admin API key on self-hosted Gitea (stored in SSM Parameter Store)
   │
   ├── 2. Write migration job (per-space atomic):
   │      a. Lock space.sync_lock = "migrating"
   │      b. Pull latest mirror from S3 (or from GitHub if reachable)
   │      c. Gitea admin API: create <gitea>/jolli-vault/<slug>
   │      d. git push --mirror to Gitea
   │      e. UPDATE personal_spaces SET
   │           gitBackend = 'gitea',
   │           gitRepoUrl = '<gitea>/jolli-vault/<slug>'
   │         WHERE id = ?
   │      f. Unlock
   │
   ├── 3. Backend mint endpoint routes based on space.gitBackend:
   │      if (space.gitBackend === 'github')  → GitHub installation token
   │      if (space.gitBackend === 'gitea')   → Gitea admin API token
   │
   └── 4. On the plugin's next call to /api/mb-sync/credentials,
         it gets the Gitea URL back. Seamless to the plugin
         (the git protocol doesn't distinguish GitHub vs Gitea).
```

### 9.1 Why Choose Gitea as the Self-Hosted Candidate

- **Go single binary + SQLite/Postgres**: Can start with one machine; low ops barrier
- **API style similar to GitHub**: Migration adapter has minimal code (mostly swap the admin-token-issuing endpoint URL in mint logic)
- **Extremely low resource footprint**: ~500MB RAM is enough to run; one medium VM holds 100k users
- **Active community + commercial support**: Since Gitea Ltd. was founded in 2022, there's an official enterprise edition; in parallel, Forgejo (community fork) remains code-compatible — so if Gitea's commercialization drifts from the OSS path in the future, **switching to Forgejo is near-zero cost (API is identical)**

### 9.2 Gitea Scalability / Concurrency / Stability

| Aspect | Assessment | Notes |
|---|---|---|
| **Single-machine performance** | ✅ Strong | A 16C/32G box handles ~5000 active users / 100k repos; Go's concurrency model copes well with HTTP API peaks |
| **Database bottleneck** | ⚠ Swap to Postgres early | SQLite starts to hit IO bottlenecks around 10k users / 100k repos; switch to Postgres + connection pool tuning above 5k users |
| **Git operation concurrency** | ⚠ Repo-level write lock | Concurrent pushes to the same repo queue up; in our scenario one user = one repo, so concurrency is bounded by the user's device count (**<10/repo in practice**), no bottleneck |
| **HTTP API concurrency** | ✅ Strong | Tens of thousands QPS is not a problem; token mint is a cheap operation, far below physical I/O |
| **Horizontal scaling** | ⚠ Must roll your own | Gitea itself has **no native HA / multi-node**; scaling path: shared storage for repos (NFS/Ceph/MinIO) + Postgres primary/replica + multiple Gitea instances + LB; mind the repo-level lock coordination across nodes |
| **Storage scalability** | ✅ Linear | Personal KB markdown is <10MB per repo; 100k users ≈ 1TB; scale horizontally via EFS / Ceph |
| **Availability** | ⚠ Depends on ops | A single node easily reaches 99.5%; for 99.9%+ you need active-passive failover; 99.99% is practically unrealistic (not GitHub-scale ops investment) |
| **CI/CD (if needed)** | ⚠ Gitea Actions is new | 1.20+ added Actions, GH Actions-compatible syntax but thin ecosystem; v2 doesn't depend on this |
| **Audit / Secret Scanning** | ❌ Weak | Roll your own logging; no Secret Scanning / Dependabot like GitHub |
| **Ops cost** | ⚠ Medium | Small VM ~$50-80/month + ~4-8 engineering hours/month maintenance + on-call rotation |

**Fit for our v2 scenario**:
- We use Gitea purely for git storage (no issues / wiki / CI), so **we only touch its most stable core**
- The personal-KB operation pattern is "single repo + occasional push + multi-reader", which matches Gitea's sweet spot (small-to-medium teams / single-user single-repo) perfectly
- For 100k+ users long-term: shard repos across multiple Gitea instances (route by `hash(slug)`), each with its own Postgres — horizontal scaling without bottlenecks

### 9.3 Triggers for v2 Migration (Re-evaluate when any one is hit)

- User base > 50k AND GitHub Free org starts hitting secondary rate limits
- Large customers require fully self-hosted data (cannot live on GitHub)
- Sustained GitHub instability affects sync UX
- Legal confirms we need SOC2 / HIPAA / GDPR Article 28 compliance
- Product requires capabilities GitHub doesn't support (fine-grained ACL / custom hooks / etc.)

## 10. Multi-Tenant Isolation Strategy (Pending Alignment)

**Question**: Is it OK for all Jolli tenants' user repos to live in the same `jolli-vaults` GitHub org?

### Options Compared

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A. Single org (v1 default)** | All tenants share `jolli-vaults` | Simplest; one App + one install | Blast radius is platform-wide; GitHub Audit Log mixed across tenants |
| **B. Per-tenant org** | `jolli-vaults-acme`, `jolli-vaults-globex`, ... | Physical isolation; blast radius bounded to one tenant; per-tenant migration/export | Same GitHub App must be installed N times; manage N installation_ids; creating orgs isn't API-accessible |
| **C. Size-based sharding** | Regular users share shared-N; enterprise customers get their own org | Balances complexity and isolation | High implementation complexity; expensive migration |
| **D. GitHub Team soft isolation** | One org, one Team per tenant | Extra layer of audit | Same org, weak hard isolation |

### Recommendation

**v1 defaults to Option A**, because:
- Single org handles 100k+ users comfortably
- Simplifies operations

**But reserve schema headroom for per-tenant split**:

```typescript
Tenant {
  id: string
  githubOrgName: string         // defaults to 'jolli-vaults', mutable
  githubInstallationId: number  // corresponding installation_id
}
```

Mint endpoint reads `tenant.githubOrgName` first, falling back to `jolli-vaults` if unset. This way v1 doesn't change logic, and a v2 switch to Option B/C needs no DB migration.

## 11. Global Key Invariants

| Invariant | Enforcement |
|---|---|
| User has zero runtime awareness of git | UI copy contains no git/repo/commit terms; token never leaves plugin process memory (precondition: user has git CLI installed; checked at startup) |
| Token never enters command line / disk | `GIT_ASKPASS` passes token via env var; no `~/.git-credentials` |
| Token TTL ≤ 1h | GitHub hard limit. **Revised 2026-05-19** (see `plan-personal-memory-bank-jolly-breeze.md §0.6`): client mints fresh credentials at the start of every sync round; no cross-round in-memory cache. Mid-round 401/404 triggers at-most-one re-mint + step-level retry (max 3 attempts). |
| One token can only touch one repo | Declare `repositories: ["<slug>"]` at mint time |
| Device revocation effective within ≤1h | Delete devKey → old token expires naturally |
| Private key lives only in backend process memory | Loaded from SSM SecureString at boot (KMS-encrypted at rest); App JWT signed locally via Node `crypto.sign`; never written to disk; cleared on process exit |
| Webhook must be signature-verified | HMAC SHA-256 verify `X-Hub-Signature-256` |
| All write operations are recoverable | S3 mirror + daily full backup |
| Multi-tenant isolation enforced by backend | `user → personalSpace → gitRepoSlug` mapping is the single source of truth |
| Web UI / internal read path never hits GitHub | All reads go through backend's local mirror (see §4.1); GitHub is only a sync channel, not a read source |
| Backend mirror eventually consistent | Three-tier triggering (plugin notify-push + webhook + reconciler, see §4.2); handler is globally idempotent |

## 12. Decision Points Pending Alignment

| # | Decision | Default Recommendation | Owner |
|---|----------|------------------------|-------|
| D1 | Use existing GitHub org or create new | Create new `jolli-vaults` | Tech Lead |
| D2 | Where to store App private key | AWS Parameter Store (SecureString) + IAM Role | Security |
| D3 | Repo naming schema | `<sanitized-space-name>-<6-char base36>`, total length ≤100, slug doesn't change on space rename | Tech Lead |
| D4 | Backup frequency | Daily full mirror to S3 | Ops |
| D5 | Privacy policy rewrite | Explicitly mention data is stored on GitHub | Legal |
| D6 | Token TTL cache strategy | Cache until `expiresAt - 5min` after mint | Tech Lead |
| D7 | Provisioning failure retry | Exponential backoff, max 5 attempts | Tech Lead |
| D8 | UI copy review process | Add PR checklist item: "no git/repo terminology" | Tech Lead |
| D9 | Migration drill | One dry run within 30 days of v1 launch | Ops |
| **D10** | **Multi-tenant isolation** | **Option A + schema headroom for switch to B** | **Tech Lead** |

## 13. Risk & Mitigation Matrix

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| GitHub App private key leak | Low | **Extreme** | Private key only in SSM SecureString + loaded into pod memory at boot (never written to disk); monitor abnormal mint frequency; rotation runbook in §14.9 |
| GitHub Free org TOS change | Low-Medium | Medium | Watch policy; keep Gitea migration runbook ready (see §9) |
| GitHub long-running outage (>4h) | Low | Medium | Offline queue + friendly UI copy; automatic retry |
| Mint endpoint abuse | Medium | Medium | Per device-key rate limiting; exponential backoff |
| User commits binary / large files | Medium | Low | Sync client enforces allow-list |
| GitHub false-positive abuse ban | Low | High (entire tenant base) | Pre-communicate; keep cold backup; consider Option B to narrow blast radius |
| User tries to access repo URL directly | Low | Low | Never display URL on client; slug has random suffix, can't be guessed from space name alone |
| Slug contains user-input space-name fragment (PII risk) | Medium | Low-Medium | Privacy policy explicitly discloses "space name appears in our internal storage identifiers"; redact slug in internal logs; user-sensitive space names are acceptable risk |
| Webhook delivery failure | Medium | Low | Three-tier triggering (see §4.2): plugin proactive notify-push (primary) + webhook (backup) + reconciler (fallback); handler is globally idempotent |
| Backend local mirror corrupted/lost | Low | Medium (Web UI read path down) | `git fetch --prune` self-heal; worst case re-`clone --mirror` from GitHub; multi-node shared storage has redundancy |
| User doesn't have git CLI installed | Low-Medium | Medium (cannot sync) | Check `git --version` at startup; guide to install if absent; offline queue preserves edits |
| Token leaked via `git` command to `ps` / shell history | Low | High | Use `GIT_ASKPASS`; token only enters child-process env vars, never argv |

## 14. GitHub App Registration & Installation Runbook

This chapter is the **step-by-step operational manual** for §2 Phase 0, for Tech Lead / Ops to follow when actually standing up an environment. Takes about 30 minutes to complete a pass.

**Prerequisites**:
- A GitHub account with permission to create GitHub Orgs (recommend a Jolli company-owned account, not personal)
- AWS CLI configured + write permission to Parameter Store
- Local tools: `openssl`, `curl`, `jq`

---

### 14.1 Create the `jolli-vaults` GitHub Org

1. Log in to [github.com](https://github.com) with a Jolli company admin account
2. Top-right ➕ next to avatar → **New organization**
3. Select **Free** plan
4. Fill the form:
   - Organization account name: `jolli-vaults`
   - Contact email: use a Jolli team email (not personal)
   - This organization belongs to: My personal account (or company Enterprise if available)
5. Click **Next** → skip invite members
6. **Important settings**: Org → Settings → Member privileges
   - Base permissions: **No permission** (default: only owner / App can act)
   - Repository creation: **Disabled for members** (prevent human contamination)

Take note of the org name: `jolli-vaults` (used throughout this doc).

---

### 14.2 Register GitHub App "Jolli Vault Sync"

1. Go to: `https://github.com/organizations/jolli-vaults/settings/apps`
2. Click **New GitHub App**
3. Fill the form:

   | Field | Value | Notes |
   |---|---|---|
   | GitHub App name | `Jolli Vault Sync` | Globally unique; conflicts are rejected |
   | Description | `Backend integration for personal memory bank sync` | |
   | Homepage URL | `https://jolli.ai` | Required |
   | **Webhook → Active** | ✅ Check | |
   | **Webhook URL** | `https://backend.jolli.ai/v1/webhooks/github` | Replace with actual backend domain |
   | **Webhook secret** | Generated via `$(openssl rand -hex 32)` | **Generate locally and record it**; you'll need to write it twice: here + into Parameter Store |

4. **Permissions** (following the minimization principle of §1.4):

   | Category | Permission | Level |
   |---|---|---|
   | Repository permissions → Contents | Read and write | Required |
   | Repository permissions → Metadata | Read-only | Auto-granted |
   | Repository permissions → Administration | Read and write | Used for repo creation |
   | Repository permissions → Webhooks | No access | Not needed (webhook is App-level) |
   | Organization permissions → Administration | Read-only | Used for org info |
   | Everything else | **No access** | Strict minimization |

5. **Subscribe to events**:
   - ✅ Push
   - ✅ Repository (confirmations after repo creation)
   - Nothing else

6. **Where can this GitHub App be installed?**
   - Pick **Only on this account** (don't allow other orgs to install our App)

7. Click **Create GitHub App**

After creation, you'll land on the App settings page. **Record the App ID** at the top (a number like `1234567`).

---

### 14.3 Download & Save the Private Key

1. Scroll to the bottom of the App settings page, find the **"Private keys"** section
2. Click **Generate a private key**
3. The browser auto-downloads a `.pem` file, e.g.:
   ```
   jolli-vault-sync.2026-05-15.private-key.pem
   ```
4. **Important**:
   - This file can be downloaded **only once** (afterwards you can only generate a new one; the old one becomes invalid)
   - Do not commit it to any git repo
   - Do not send via email / Slack
   - Immediately follow §14.5 to push it to Parameter Store, then **delete the local file**

---

### 14.4 Install the App onto the `jolli-vaults` Org

1. On the App settings page, click **Install App** in the **left sidebar**
2. Find `jolli-vaults` → click **Install** on the right
3. Select **All repositories** (we dynamically create one repo per user)
4. Click **Install**
5. After installation, the browser URL changes to something like:
   ```
   https://github.com/organizations/jolli-vaults/settings/installations/87654321
   ```
   The number at the end is the **`installation_id`** (e.g., `87654321`); **record it**.

---

### 14.5 Write Credentials into AWS Parameter Store

```bash
# Assume the private key .pem is in the current directory
PEM_FILE="jolli-vault-sync.2026-05-15.private-key.pem"

# 1. Private key (SecureString, KMS-encrypted; PEM is ~1.7KB, fits the 4KB standard tier)
aws ssm put-parameter \
  --name "/jolli/github-app/jolli-vault-sync/private-key" \
  --description "RS256 private key for Jolli Vault Sync GitHub App" \
  --type "SecureString" \
  --value "$(cat "$PEM_FILE")"

# 2. App ID (use the number from §14.2 step 7; String is fine)
aws ssm put-parameter \
  --name "/jolli/github-app/jolli-vault-sync/app-id" \
  --type "String" \
  --value "1234567"

# 3. Installation ID (use the number from §14.4)
aws ssm put-parameter \
  --name "/jolli/github-app/jolli-vault-sync/installation-id" \
  --type "String" \
  --value "87654321"

# 4. Webhook secret (use the hex value generated in §14.2 step 3; SecureString)
aws ssm put-parameter \
  --name "/jolli/github-app/jolli-vault-sync/webhook-secret" \
  --type "SecureString" \
  --value "<hex string>"

# 5. Immediately delete the local private key
shred -u "$PEM_FILE"   # Linux
# or: rm -P "$PEM_FILE"  # macOS
```

**IAM policy template** (for the backend pod's IAM role):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ssm:GetParameter", "ssm:GetParameters", "ssm:GetParametersByPath"],
      "Resource": [
        "arn:aws:ssm:*:*:parameter/jolli/github-app/jolli-vault-sync/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["kms:Decrypt"],
      "Resource": "arn:aws:kms:*:*:key/<aws-managed-ssm-key-id>"
    }
  ]
}
```

---

### 14.6 Backend Environment Variables

On startup, backend fetches Parameter Store values via its IAM Role. Add these fields in `Config.ts`:

```typescript
// backend/src/config/Config.ts (configSchema/server)
{
  githubAppPrivateKey: z.string().describe(
    'PEM-encoded RS256 private key for the GitHub App; load from Parameter Store at boot'
  ),
  githubAppId: z.string().regex(/^\d+$/),
  githubAppInstallationId: z.string().regex(/^\d+$/),
  githubAppWebhookSecret: z.string().min(32),
  githubAppOrgName: z.string().default('jolli-vaults'),
}
```

At boot, use `@aws-sdk/client-ssm` with a single `GetParametersByPath` call (prefix `/jolli/github-app/jolli-vault-sync/`, `WithDecryption: true`) to load all 4 parameters into `Config`, then **stop reading Parameter Store** (avoid an external call on every mint).

---

### 14.7 Verification: Manually Run a Mint Flow

Drop this Node.js script into `tools/verify-github-app/index.ts` and run it locally:

```typescript
import { createPrivateKey, sign } from 'crypto';
import fetch from 'node-fetch';

const APP_ID = process.env.GITHUB_APP_ID!;
const INSTALLATION_ID = process.env.GITHUB_APP_INSTALLATION_ID!;
const PRIVATE_KEY_PEM = process.env.GITHUB_APP_PRIVATE_KEY!;

// 1. Sign App JWT (valid 10 min)
function makeAppJwt(): string {
  const now = Math.floor(Date.now() / 1000);
  const header = Buffer.from(JSON.stringify({ alg: 'RS256', typ: 'JWT' })).toString('base64url');
  const payload = Buffer.from(JSON.stringify({
    iat: now - 60,
    exp: now + 600,
    iss: APP_ID,
  })).toString('base64url');
  const signingInput = `${header}.${payload}`;
  const key = createPrivateKey(PRIVATE_KEY_PEM);
  const signature = sign('RSA-SHA256', Buffer.from(signingInput), key).toString('base64url');
  return `${signingInput}.${signature}`;
}

async function main() {
  const jwt = makeAppJwt();

  // 2. Mint installation token
  const r = await fetch(
    `https://api.github.com/app/installations/${INSTALLATION_ID}/access_tokens`,
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${jwt}`,
        'Accept': 'application/vnd.github+json',
      },
      body: JSON.stringify({
        permissions: { contents: 'write', administration: 'write' },
      }),
    }
  );
  const body = await r.json();
  console.log('Installation token:', body);
  // Expect: { token: 'ghs_...', expires_at: '...', permissions: {...} }
}

main().catch(console.error);
```

Run:
```bash
GITHUB_APP_ID=1234567 \
GITHUB_APP_INSTALLATION_ID=87654321 \
GITHUB_APP_PRIVATE_KEY="$(aws ssm get-parameter \
  --name /jolli/github-app/jolli-vault-sync/private-key \
  --with-decryption \
  --query 'Parameter.Value' --output text)" \
ts-node tools/verify-github-app/index.ts
```

✅ Seeing a `ghs_xxx`-format token in output confirms the App + Installation + private key are correctly wired.

---

### 14.8 Troubleshooting

| Error | Meaning | Fix |
|---|---|---|
| `401 Bad credentials` | App JWT signed wrong (private key mismatch, clock skew, exp too far out) | Check key integrity; `exp - iat ≤ 600`; sync clock via NTP |
| `404 Not Found` | Wrong installation_id, or installation doesn't exist | Re-check the number from §14.4; or revisit Install App page |
| `403 Resource not accessible by integration` | App permissions insufficient | Go back to §14.2 step 4 and check permissions; after changes, **users must accept new permissions** (GitHub notifies org owners) |
| `422 Validation Failed` on create repo | Repo name conflict / invalid characters | Sanitized slug is invalid; retry with new random suffix |
| Webhook not received | `Active` not checked, wrong URL, secret mismatch | App settings → Advanced → Recent Deliveries to see what GitHub actually sent |
| `401` but token is new | Token exceeded 1h | Check cache boundary; verify `expiresAt - 5min` logic |

---

### 14.9 Rotation / Emergency

**Private key rotation**:
1. App settings → Private keys → Generate a new private key
2. Use `aws ssm put-parameter --overwrite` to write the new key back to the same parameter name (Parameter Store keeps version history automatically)
3. After backend switches to the new secret, **delete the old private key** in the GitHub App settings
4. Key insight: **two private keys can coexist** (GitHub allows multiple); switch first, then delete — zero downtime

**Installation invalidated (e.g., org owner accidentally uninstalled)**:
1. Re-run §14.4 to reinstall → get a **new** `installation_id`
2. Update the `installation-id` in Parameter Store
3. Restart backend or hot-reload config
4. **Repo data is unaffected** (repos stay in the org)

**Entire org compromised / banned**:
1. Follow §9 disaster recovery → migrate to self-hosted Gitea
2. S3 mirror is the fallback data source

## Appendix: References

- [GitHub Apps documentation](https://docs.github.com/en/apps)
- [Installation access tokens](https://docs.github.com/en/rest/apps/apps#create-an-installation-access-token-for-an-app)
- Main spec: [`vscode-plugin-transient-shamir.md`](vscode-plugin-transient-shamir.md)
- Backend selection comparison: [`vscode-plugin-git-backend-comparison.md`](vscode-plugin-git-backend-comparison.md)
- Parent task: [JOLLI-1519](https://linear.app/jolli/issue/JOLLI-1519)