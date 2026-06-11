---
type: plan
slug: MemoryBankSyncSetup.en-455dcbda
---

# Personal Memory Bank — Cross-Device Sync Setup Guide

This document explains how to configure the GitHub Org and GitHub App that the backend needs for **JOLLI-1316 (Personal Memory Bank cross-device sync)**, and how to assemble the `JM_VAULT_GITHUB_APP_INFO` environment variable.

> Only ops / backend deployers need to do this. Each environment (dev / staging / prod) gets its own App and its own Org. End-user developers go through the plugin / CLI and receive short-lived Installation Tokens — they never touch these credentials.
>
> Naming note: the code still uses legacy "Vault" identifiers — `JM_VAULT_*` env vars, `getVaultGithubApp()`, `JolliVaultTokenUtil.ts`, the `/webhooks/github-vault` route, etc. (renaming is a separate effort). This document uses **Memory Bank** in prose, but **keeps code identifiers / file paths / routes verbatim**.

---

## 1. Environment Variables

Definitions live in [backend/src/config/Config.ts](../../backend/src/config/Config.ts#L311-L330).

| Variable | Required | Description |
|---|---|---|
| `JM_VAULT_SYNC_ENABLED` | Yes | Master switch. When `false`, every `/api/mb-sync/*` endpoint rejects calls and the webhook ignores `.jolli/` changes. Dark-ship first, then flip to `true` after the App is installed. |
| `JM_VAULT_ORG` | Yes | GitHub Organization slug that hosts all user Memory Bank repos. Defaults to `jolli-vaults`; use a distinct org per environment (e.g. `jolli-mb-sync-staging`). |
| `JM_VAULT_GITHUB_APP_INFO` | Yes | App credentials serialized as a JSON string. Shape in §4. In production, store as an SSM Parameter Store SecureString. |
| `JM_VAULT_INSTALLATION_ID` | Yes | The installation id (integer) returned after installing the App into `JM_VAULT_ORG`. Used to mint installation tokens. |
| `JM_VAULT_MIRROR_DIR` | No | Local git mirror directory, defaults to `/var/lib/jolli/vaults`. **Create it manually with correct ownership before deploy** — the backend process must be able to read and write it. |

---

## 2. Prepare the GitHub Org

Each user's Memory Bank is materialized in GitHub as a **per-user private repo**, created dynamically by the backend (see the `POST /orgs/:org/repos` call in [JolliVaultProvisioningService.ts:139](../../backend/src/services/JolliVaultProvisioningService.ts#L139)), so the host must be an **Org**, not a personal account.

### 2.1 Access model (understand this before configuring)

There is exactly one path that reaches a Memory Bank repo:

```
plugin / CLI ──device API key──▶ Jolli backend ──App private key mints installation token──▶ GitHub Memory Bank repo
```

- The **sole writer** is the Memory Bank Sync GitHub App, pushing with a repo-scoped installation token
- End users **never** access the repo with their GitHub identity — they only authenticate to the Jolli backend with a device API key
- Therefore: **no need** to add users as Org members, **no need** for Outside collaborators, **no need** to configure SSO / SAML
- The only real humans in the Org are 1–2 ops admins maintaining the App and handling incidents

This also means the Org won't trigger billing thresholds tied to "real collaborator counts" — a free Org is sufficient.

### 2.2 Steps

1. Create a new GitHub Organization (e.g. `jolli-mb-sync-prod`). The free plan is enough.
2. **Disable** "Member privileges → Repository creation" for regular members — only the App should create repos.
3. **Disable GitHub Actions at the Org level** — Memory Bank repos only store `.jolli/` files; there is no CI to run. Leaving Actions enabled is purely attack surface: if the App's permissions are ever misconfigured or a token leaks, an attacker can push a `.github/workflows/*.yml` and execute arbitrary code on GitHub's runners, inheriting `GITHUB_TOKEN`'s repo write permissions. Configuration path:
   - **Settings → Actions → General → Actions permissions** → choose **Disable actions**
   - This disables Actions across all sub-repos, and any new repo the App creates via `POST /orgs/:org/repos` inherits "disabled" by default
   - "Workflow permissions / Fork pull request workflows / Artifact and log retention" don't apply once Actions is disabled — ignore them
4. **Disable Org-level Packages / Pages / Discussions** (Settings → respective sections) for the same attack-surface reason — Memory Bank repos don't need any of these surfaces.
5. **Base permissions = No permission** (Settings → Member privileges → Base permissions). This is usually the default; verify explicitly so that if anyone manually adds an Org member they don't automatically get read access to every Memory Bank repo.
6. Record the org slug — this becomes `JM_VAULT_ORG`.

---

## 3. Create and Configure the Memory Bank Sync GitHub App

This App must be **separate** from the "Jolli core" App (which is provided by `GITHUB_APPS_INFO` and consumed by [getCoreJolliGithubApp()](../../backend/src/model/GitHubApp.ts#L16)).

### 3.1 Create

Go to **Org → Settings → Developer settings → GitHub Apps → New GitHub App** (**important**: create it from the Org's settings, not from a personal account — this way the App is owned by the Org, not by a specific user).

- **GitHub App name**: e.g. `Jolli Memory Bank Sync (prod)`.
- **Homepage URL**: your environment origin, e.g. `https://jolli.app`.
- **Webhook**:
  - **Webhook URL**: `https://<backend-host>/webhooks/github-vault` (handler in [WebhookRouter.ts:169](../../backend/src/router/WebhookRouter.ts#L169); the route name keeps its legacy slug).
  - **Webhook secret**: generate with `openssl rand -hex 32` (32 bytes of entropy / 64 hex chars). Goes into the `webhook_secret` field below. GitHub only shows this once at create/rotate time — save it to a password manager or scratch file before continuing; you'll write it to SSM shortly.
  - **Active**: checked.
- **Repository permissions**:
  - `Administration` — **Read & write** (required to create / delete repos)
  - `Contents` — **Read & write** (plugin push tokens are scoped down to `contents: write, metadata: read`, see [JolliVaultTokenUtil.ts:88](../../backend/src/util/JolliVaultTokenUtil.ts#L88))
  - `Metadata` — **Read** (mandatory)
- **Organization permissions**: all No access.
- **Account permissions**: all No access.
- **Subscribe to events**: check `Push` (nothing else needed).
- **Where can this GitHub App be installed?**: **Only on this account** — this App is only installed into `JM_VAULT_ORG`; there's no reason to make it public.

Click Create.

### 3.2 Collect credentials

Once the App is created, gather these from its settings page:

| App field | JSON key |
|---|---|
| App ID (number at top) | `app_id` |
| Slug (from the URL, e.g. `jolli-mb-sync-prod`) | `slug` |
| Client ID | `client_id` |
| Value produced by "Generate a new client secret" (**shown once**) | `client_secret` |
| The webhook secret you set during creation | `webhook_secret` |
| The full `.pem` downloaded from "Private keys → Generate a private key" | `private_key` |
| App display name | `name` |
| App's public page URL, e.g. `https://github.com/apps/jolli-mb-sync-prod` | `html_url` |

The `.pem` is PEM format (`-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----\n`). When you embed it in JSON, real newlines must be encoded as the literal `\n` escape — JSON strings cannot contain raw line breaks.

### 3.3 Install into the Org

In the App settings sidebar: **Install App** → select `JM_VAULT_ORG` → **All repositories** (Memory Bank repos are created by the App itself; you must authorize All, otherwise newly-created repos fall outside the installation's scope) → Install.

The resulting redirect URL looks like `https://github.com/organizations/<org>/settings/installations/12345678` — the trailing number is `JM_VAULT_INSTALLATION_ID`.

---

## 4. Assemble `JM_VAULT_GITHUB_APP_INFO`

The JSON shape is validated by `GithubAppInfoSchema`. Serialize to a single-line string and use that string as the env var value.

```json
{
  "app_id": 1234567,
  "slug": "jolli-mb-sync-prod",
  "client_id": "Iv23liXXXXXXXXXXXXXX",
  "client_secret": "<rotate-me>",
  "webhook_secret": "<rotate-me>",
  "private_key": "-----BEGIN RSA PRIVATE KEY-----\n<...>\n-----END RSA PRIVATE KEY-----\n",
  "name": "Jolli Memory Bank Sync (prod)",
  "html_url": "https://github.com/apps/jolli-mb-sync-prod"
}
```

To compact it (when you have an `app.json` file on hand), use [`jq`](https://jqlang.org/) — a command-line JSON tool; `-c` = compact, which collapses multi-line JSON into a single line:

```bash
jq -c . app.json
```

Install `jq` on Ubuntu / WSL:

```bash
sudo apt install jq
```

If you don't have `jq`, Python's standard library does the same job:

```bash
python3 -c 'import json,sys; print(json.dumps(json.load(sys.stdin)))' < app.json
```

Either command's output goes straight into the env var.

### 4.1 Local / dev

Write to `backend/.env.local`:

```bash
JM_VAULT_SYNC_ENABLED=true
JM_VAULT_ORG=jolli-mb-sync-dev
JM_VAULT_INSTALLATION_ID=12345678
JM_VAULT_GITHUB_APP_INFO={"app_id":1234567,"slug":"jolli-mb-sync-dev",...}
```

Note: do **not** quote the JSON value in `.env.local` — `dotenv` treats the rest of the line as the string value. If the JSON happens to contain a `#`, wrap the whole value in single quotes.

### 4.2 staging / prod (SSM Parameter Store)

Per the project convention, secrets live in SSM SecureString (**not** Secrets Manager):

```bash
aws ssm put-parameter \
  --name "/jolli/<env>/JM_VAULT_GITHUB_APP_INFO" \
  --type SecureString \
  --value "$(jq -c . app.json)" \
  --overwrite

aws ssm put-parameter \
  --name "/jolli/<env>/JM_VAULT_INSTALLATION_ID" \
  --type String \
  --value "12345678" \
  --overwrite
```

The deployment pipeline (following the same assembly pattern as other `*_INFO` variables) injects the SSM value into the process environment at container start.

---

## 5. Pre-create the mirror directory

The backend process writes to `JM_VAULT_MIRROR_DIR` (default `/var/lib/jolli/vaults`):

```bash
sudo mkdir -p /var/lib/jolli/vaults
sudo chown -R <backend-user>:<backend-user> /var/lib/jolli/vaults
sudo chmod 700 /var/lib/jolli/vaults
```

Skipping this causes the first sync to fail on permissions, and the webhook will keep redelivering with 5xx.

---

## 6. Verify

Once deployed, either run a real plugin push with a test device API key, or hit the endpoint directly:

```bash
# 1. The backend should be able to mint an installation token
curl -X POST https://<backend-host>/api/mb-sync/credentials \
  -H "Authorization: Bearer <device-api-key>" \
  -H "Content-Type: application/json"
# Expected: 200 with a short-lived GitHub token

# 2. Webhook reachability (GitHub App settings → Advanced → Recent Deliveries)
# A 200 OK confirms the handshake works
```

If `/credentials` returns 503 `vault_sync_disabled` (the error code keeps its legacy name), walk through the checks in [JolliVaultTokenUtil.ts:31](../../backend/src/util/JolliVaultTokenUtil.ts#L31):
- Is `JM_VAULT_SYNC_ENABLED` actually `true`?
- Did `JM_VAULT_GITHUB_APP_INFO` parse successfully? (zod schema failures are logged explicitly at startup.)
- Is `JM_VAULT_INSTALLATION_ID` non-empty and > 0?

---

## 7. Credential rotation

- **Client secret / webhook secret**: Regenerate from the App settings page, write the new value to SSM, restart the backend. GitHub allows both old and new values to coexist during a transition window, but this system only reads one — **rotation briefly breaks webhooks**, so schedule it during a low-traffic window.
- **Private key**: An App can have multiple private keys attached. Generate a new key on GitHub → write to SSM → restart the backend → delete the old key on GitHub.
- **Leak response**: If `private_key` or `client_secret` is exposed, immediately Generate a new private key, Regenerate the client secret, and Revoke the old ones in GitHub. Once revoked, any JWT signed with the old key is immediately invalid.