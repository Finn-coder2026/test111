---
commitHash: ddfc20814e0b4f260f01d00a03087fe1107da16b
branch: JOLLI-1336-memory-space-as-source
author: foster.han
date: 2026-05-09T05:25:00.000Z
type: commit
commitType: amend
filesChanged: 4
insertions: 7
deletions: 116
---
# Closes JOLLI-1336: Add secure, scoped Jolli Memory content source type

- **Commit:** `ddfc20814e0b4f260f01d00a03087fe1107da16b`
- **Branch:** `JOLLI-1336-memory-space-as-source`
- **Author:** foster.han
- **Date:** May 11, 2026 at 3:07 PM
- **Duration:** 1 day
- **Changes:** 33 files changed, +2302 insertions, −58 deletions
- **Conversations:** 86 turns
- **Jolli Memory:** [https://jolli.ai/very/articles?doc=2095](https://jolli.ai/very/articles?doc=2095)

---

## Plans & Notes

- [JOLLI-1336 — Add a Jolli Memory Space as a Source to any Space](https://jolli.ai/very/articles?doc=2096)

## E2E Test (7)

### 1. Add a Jolli Memory source to a Space

**Preconditions:** Have at least one Space set up and at least one Jolli Memory space available in the organization.

**Steps:**
1. Open the app and navigate to a Space's settings page.
2. Find the "Sources" section and click the button to add a new source.
3. Look for the Jolli Memory option in the list of source types and click it.
4. In the dialog that appears, select a Jolli Memory space from the list of candidates.
5. Confirm the selection and save.
6. Check that the new Jolli Memory source now appears in the Space's sources list.

**Expected Results:**
- The add-source dialog should show Jolli Memory as a selectable source type.
- After saving, the Jolli Memory source card should appear in the sources list showing the space name and the repository names bound to it.
- No error message should appear during the process.

### 2. Agent searches a bound Jolli Memory source

**Preconditions:** Have a Space with a Jolli Memory source already added and enabled. The Jolli Memory space should contain at least one document with searchable content.

**Steps:**
1. Open the Space that has the Jolli Memory source bound to it.
2. Start a conversation with the agent in that Space.
3. Ask the agent to search the Jolli Memory source for a keyword you know exists in one of its documents (for example, type "search my memory for login redesign").
4. Wait for the agent to respond.

**Expected Results:**
- The agent should return one or more matching results with short content snippets from the Jolli Memory documents.
- Each result should include the document title and a brief excerpt showing where the keyword appeared.
- The agent should not return an error about missing permissions or disabled sources.

### 3. Agent cannot search a Jolli Memory source from a different Space

**Preconditions:** Have two Spaces (Space A and Space B). Space A has a Jolli Memory source bound to it. Space B does not have that source bound.

**Steps:**
1. Open Space B and start a conversation with the agent.
2. Ask the agent to search the Jolli Memory source that belongs to Space A by guessing or providing its source identifier.
3. Wait for the agent to respond.

**Expected Results:**
- The agent should refuse the request and return an error message indicating the source is not bound to the current Space.
- No content from Space A's Jolli Memory should be returned.

### 4. Agent respects disabled Jolli Memory source

**Preconditions:** Have a Space with a Jolli Memory source that is currently disabled (toggled off in the Space's source settings).

**Steps:**
1. Open the Space that has the disabled Jolli Memory source.
2. Start a conversation with the agent.
3. Ask the agent to search the disabled Jolli Memory source.
4. Wait for the agent to respond.

**Expected Results:**
- The agent should return an error message saying the source is disabled and must be enabled before searching.
- No search results should be returned.

### 5. Jolli Memory icon matches between sidebar and Space switcher dropdown

**Preconditions:** Have at least two Jolli Memory spaces visible in the organization.

**Steps:**
1. Open the app and look at the sidebar where Jolli Memory spaces are listed.
2. Note the appearance of the space icons (colored letter avatars) next to each space name.
3. Open the Space switcher dropdown at the top of the page.
4. Find the Jolli Memory spaces in the dropdown list.

**Expected Results:**
- The Jolli Memory space icons in the dropdown should look identical to those in the sidebar — colored letter avatars, not a generic icon.
- Both surfaces should display the same visual style for every Jolli Memory space listed.

### 6. Jolli Memory source card shows repository names and handles many repos

**Preconditions:** Have a Space with a Jolli Memory source that has four or more repositories bound to it.

**Steps:**
1. Open the Space's settings page and go to the Sources section.
2. Find the Jolli Memory source card in the list.
3. Look at the repository names displayed on the card.

**Expected Results:**
- The card should show the first few repository names.
- If there are more than a certain number of repositories, a "+N more" label should appear indicating how many additional repos are not shown.
- The space name associated with the Jolli Memory source should also be visible on the card.

### 7. Remove a Jolli Memory source binding from a Space

**Preconditions:** Have a Space with at least one Jolli Memory source already bound to it.

**Steps:**
1. Open the Space's settings page and go to the Sources section.
2. Find the Jolli Memory source card.
3. Click the remove or unbind button on the card.
4. Confirm the removal if prompted.
5. Check the sources list after the action completes.

**Expected Results:**
- The Jolli Memory source card should disappear from the Space's sources list.
- No error message should appear.
- The source should no longer be accessible to the agent in that Space.

---

## Summaries (17)

### 01 · Replace removed memory icon with consistent alternatives across settings UI `bugfix`

**⚡ Why This Change**

After a previous commit removed the custom Jolli Memory icon component, several settings screens were left with broken imports and missing icons. The "Add Jolli Memory Source" button and source cards in the space settings page were visually broken or using mismatched icons.

**💡 Decisions Behind the Code**

- **Source cards use SpaceIcon**: Each Jolli Memory source card has a known space name, so a colored letter-avatar (`SpaceIcon`) gives per-source visual identity — consistent with how the sidebar already renders JM space rows.
- **Add button uses Plus instead of a branded icon**: The "Add Jolli Memory Source" button sits next to an "Add Source" button that already uses `Plus`; visual consistency between the two sibling buttons outweighed having a branded icon, and avoids re-introducing a deleted component.
- **Favicon and Brain icon discarded**: `/assets/favicon.png` was tried but felt out of place in a button; `Brain` (lucide) was tried but didn't match the original visual intent. Both were rejected in favor of simpler, already-used patterns.

**✅ What Was Implemented**

- `AddJolliMemorySourceDialog.tsx`: replaced `JolliMemoryIcon` import with `SpaceIcon`; swapped both candidate-row icon wrapper divs with `<SpaceIcon name={candidate.jolliMemorySpaceName} size={6} />`
- `SpaceSourcesSettings.tsx`: replaced `JolliMemoryIcon` import with `SpaceIcon`; changed the "Add Jolli Memory Source" button icon to `<Plus>` (matching the adjacent "Add Source" button); replaced the `SourceCard` icon wrapper with `<SpaceIcon name={jmSpaceName} size={8} />`
- Intermediate attempts using `Brain` (lucide) and `/assets/favicon.png` were tried and reverted before landing on the final approach

**📁 FILES**
- `frontend/src/ui/spaces/settings/AddJolliMemorySourceDialog.tsx`
- `frontend/src/ui/spaces/settings/SpaceSourcesSettings.tsx`

### 02 · Fix five code review findings in Jolli Memory source feature

**⚡ Why This Change**

A code review of the new Jolli Memory source type surfaced several issues: a test fixture using the wrong data shape, a missing retry when binding a source after creating it, incomplete test coverage for an input validation rule, an unclear test name, and an internal ID leaking into the UI as a display label.

**💡 Decisions Behind the Code**

- **Retry over rollback for partial failure**: The bind operation is an upsert on the server side, making a second attempt safe with no risk of duplicate rows. A full rollback would require a new delete endpoint and added complexity, while a retry costs nothing and handles the common transient-failure case.
- **"(Unknown JM space)" over "Space #ID"**: Showing a raw internal database ID in the UI could confuse users and exposes implementation details. A generic human-readable label makes the fallback clearly synthetic without leaking internals.
- **Loop over both boolean values in the enabled test**: The validation rule rejects any explicit value, not just `false`. Testing only `false` left the intent ambiguous — a reader could mistake it for a falsy-value check rather than a presence check.
- **Rename test rather than rewrite it**: The dispatch test's shallow coverage is acceptable because a dedicated tool test file covers argument forwarding end-to-end. Renaming makes the intentional scope limitation explicit without duplicating test setup.

**✅ What Was Implemented**

- `common/src/core/SourceClient.test.ts`: updated `mockCandidates` fixture to match the real `JolliMemorySourceCandidate` interface (`jolliMemorySpaceId`, `jolliMemorySpaceName`, `isDefault`, `repoNames`) instead of the stale `{ space: { id, name }, repoName }` shape
- `frontend/src/ui/spaces/settings/SpaceSourcesSettings.tsx`: added a retry on `bindSource` inside a nested try/catch after `createSource` succeeds, preventing an orphaned source row when the bind call fails on first attempt
- `backend/src/router/SourceRouter.ts`: changed the defensive fallback label from `Space #${id}` to `"(Unknown JM space)"` so the internal space ID is never surfaced in the UI
- `backend/src/router/SourceRouter.test.ts`: expanded the `enabled` rejection test to loop over both `false` and `true`, and updated the fallback-name assertion to match the new label
- `backend/src/adapters/tools/AgentHubTools.test.ts`: renamed the dispatch test and added a comment clarifying that forward-argument coverage lives in a separate test file

**📁 FILES**
- `frontend/src/ui/spaces/settings/SpaceSourcesSettings.tsx`
- `backend/src/router/SourceRouter.ts`
- `common/src/core/SourceClient.test.ts`

### 03 · Remove unused Jolli Memory grouped-source API field and its dead code `tech-debt`

**⚡ Why This Change**

The developer discovered that the Account Settings → Sources page never actually displayed Jolli Memory sources — the grouped-sources API returned a `jolliMemory` field that no frontend consumer ever read, making the entire code path dead.

**💡 Decisions Behind the Code**

- **Delete over preserve**: The field had no frontend consumer and no planned near-term use; keeping it would be dead code that misleads future readers. The team explicitly chose deletion over leaving it as a "reserved" API.
- **Retain supporting utilities**: `groupBindingsByJmSpaceId` and `jolliMemoryRepoBindingDao.listByOrg()` were kept because they are still actively used by the JM picker candidates endpoint and space-level tooling — only the grouped-sources path was dead.
- **Defensive fallback was moot**: The "(Unknown JM space)" fallback string, previously described as a user-visible safety net, was confirmed to be unreachable by any UI path, removing the argument for keeping it as a precaution.

**✅ What Was Implemented**

- Deleted `JolliMemorySourceGroup` interface and `GroupedSourcesResponse.jolliMemory` field from the shared types package
- Removed `buildJolliMemorySourceGroups` function from the source router, along with its `bindings` parallel fetch and `jolliMemoryRepoBindingDao` destructuring in `buildGroupedSourcesResponse`
- Removed unused `Source` type import from the router
- Deleted two tests covering the now-removed function ("includes a jolliMemory group…" and "falls back to a synthetic JM space name…"); updated the empty-response shape assertion to drop `jolliMemory: []`

**📋 Future Enhancements**

If Account-level visibility of Jolli Memory sources is ever needed, the `jolliMemory` field and its builder will need to be re-introduced with an actual frontend consumer.

**📁 FILES**
- `common/src/types/Source.ts`
- `backend/src/router/SourceRouter.ts`

### 04 · Add error logging to silent catch block when adding a Jolli Memory source `bugfix`

**⚡ Why This Change**

The catch block that handles failures when a user adds a Jolli Memory source to a space was completely silent — it swallowed the error without logging anything, making failures invisible during debugging.

**💡 Decisions Behind the Code**

- **Symmetric logging pattern**: The fix deliberately mirrors the error-logging style used in the candidate-loader catch block in the same file, keeping the codebase internally consistent rather than introducing a new pattern.

**✅ What Was Implemented**

Added `console.error("Failed to add Jolli Memory source:", err)` inside the previously empty catch block in the JM source add handler, matching the logging pattern already used elsewhere in the same file.

**📁 FILES**
- `frontend/src/ui/spaces/settings/SpaceSourcesSettings.tsx`

### 05 · Fix local development HTTPS access blocked by Clash proxy DNS interception `devops`

**⚡ Why This Change**

The developer could not access local development URLs (e.g. `https://*.jolli-local.me`) in the browser — requests were resolving to Apple/Akamai CDN servers instead of localhost, showing an Apple certificate error. Acrylic DNS proxy configuration appeared correct but had no effect.

**💡 Decisions Behind the Code**

- **Root cause was Clash, not Acrylic or certificates**: Clash's built-in DNS server (`fdfe:dcba:9876::2`) and Fake-IP mode intercepted all DNS queries before Acrylic could respond, and its TUN mode then routed TCP connections through the proxy — two separate interception layers both needed to be addressed.
- **`nameserver-policy` over `fake-ip-filter` alone**: Using only `fake-ip-filter` stopped the fake-IP substitution but left Clash querying public DNS, which returned NXDOMAIN for the private local domains. Routing those queries explicitly to Acrylic via `nameserver-policy` was required to get real `127.0.0.1` responses.
- **DIRECT routing rules required alongside DNS fix**: Even with correct DNS resolution, Clash's TUN mode would still intercept TCP connections and forward them through the proxy. A matching `DIRECT` rule was needed to let connections to these domains reach localhost.

**✅ What Was Implemented**

No code changes were made. The resolution was a Clash proxy configuration change on the developer's machine: adding `nameserver-policy` entries to route `*.jolli-local.me` (and sibling domains) DNS queries to Acrylic at `127.0.0.1`, adding matching `fake-ip-filter` entries to prevent Clash from replacing real IPs with fake ones, and adding `DOMAIN-SUFFIX,DIRECT` rules so TCP connections bypass the proxy tunnel entirely.

### 06 · Fix security gap allowing agents to read unauthorized Jolli Memory spaces `security`

**⚡ Why This Change**

A code review identified that the new Jolli Memory source type had no access checks scoped to the requesting user: any user with access to one space could potentially bind a source pointing at a different Jolli Memory space and have the agent read its contents.

**💡 Decisions Behind the Code**

- **Test each auth predicate independently**: Each guard (active-space presence, binding membership, type check, enabled flags) gets its own test case so a regression in any single predicate surfaces as a named failure rather than a combined assertion, making future breakage easier to diagnose.
- **No active space short-circuits before any DAO call**: The test explicitly asserts that neither DAO is called when there is no active space context, preventing org-wide JM content leakage from stray invocations outside a space context.
- **Scope search to bound JM space ID, not active space**: The critical invariant — that the search runs against the space the source row points to, not the space the agent is operating in — is verified as an explicit assertion rather than left implicit in the implementation.

**✅ What Was Implemented**

- Added `findOrCreateJolliMemorySource: vi.fn()` to the shared `SourceDao` mock (`SourceDao.mock.ts`) and the tool test utilities (`AgentHubToolTestUtils.ts`) to fix the broken TypeScript build
- Created `SearchJolliMemorySourceTool.test.ts` with 11 test cases covering every authorization predicate independently: no active space, source not bound to active space, wrong source type, null JM space ID, source disabled, binding disabled, empty results, successful search, query trimming, and result-count capping
- Tests assert that `docDao.searchInSpace` is always called against the *bound* JM space ID (not the active space or any attacker-supplied ID), enforcing the core containment invariant

**📁 FILES**
- `backend/src/adapters/tools/SearchJolliMemorySourceTool.test.ts`
- `backend/src/dao/SourceDao.mock.ts`
- `backend/src/adapters/tools/AgentHubToolTestUtils.ts`

### 07 · Diagnose why Jolli Memory documents land outside their branch folder after migration `bugfix`

**⚡ Why This Change**

After running a migration intended to organize Jolli Memory documents into branch folders, some documents were still found directly under the default repo folder instead of inside the correct branch subfolder, even though their metadata clearly recorded a branch name.

**💡 Decisions Behind the Code**

- **Scope fix to migration only, not push router**: The push router's behavior of skipping the branch folder when no branch is supplied was initially suspected as a bug, but the user clarified that old plugin versions always sent a branch in the payload — the real issue was the migration's blind spot for documents already parented to the default repo folder, not a server-side routing defect.
- **Extend the SELECT predicate rather than rewrite the sweep**: Widening the existing query to also match documents whose parent is the default repo folder reuses all downstream grouping, branch-folder creation, and reparenting logic without duplication.
- **Fix path concatenation to use basename only**: Documents already under the default repo folder have a path that includes the folder prefix, so naively appending the full path would double the prefix; extracting only the filename component handles both the flat and pre-parented cases correctly.

**✅ What Was Implemented**

Root cause identified through conversation: the migration's SQL query filtered only for documents with a null parent (flat/unorganized documents), but an earlier version of the push code placed documents directly under the default repo folder with a non-null parent ID. These documents were invisible to the migration's sweep query and were never moved into branch folders.

**📋 Future Enhancements**

Apply the confirmed fix to the migration file: extend the sweep SELECT to include documents whose parent is the default repo folder (not just null-parent documents), and update path concatenation to extract only the basename before building the new branch-folder path.

**📁 FILES**
- `backend/src/dao/migrations/2026-04-29-0000-jm-default-repo-folder.ts`

### 08 · Migration regex corrupts document titles by swallowing body content

**⚡ Why This Change**

A database migration meant to clean up commit-message prefixes from document titles was instead replacing entire titles with a short hash placeholder. A real example: a title containing "Add MAX_SPACES config field to TenantConfigForm" was being rewritten to "b7f36c6 #60", losing the meaningful content entirely.

**💡 Decisions Behind the Code**

- **Uniform greedy quantifiers over mixed greedy/lazy**: PostgreSQL enters an undocumented "weird RE" mode when greedy and lazy quantifiers coexist, making behavior unpredictable. Switching to `[^·]+` everywhere makes segment boundaries a hard property of the character class, not the quantifier, eliminating the engine-quirk entirely.
- **Preserve original title instead of synthesizing a placeholder**: The old fallback (`<sha> #<docId>`) permanently destroyed information that cannot be reconstructed. Leaving prefix-only titles untouched is strictly safer — the original metadata string is the best available label for that document.
- **JS-side regex test to mirror PG behavior**: The fixed regex uses only anchors, character classes, and greedy `+`, which behave identically in JS and PG. This lets the test suite validate semantic correctness without needing a live database.

**✅ What Was Implemented**

- Fixed the prefix-stripping regex in `2026-04-29-0000-jm-default-repo-folder.ts`: replaced mixed greedy/lazy quantifiers (`.+?`, `[^·]+?`) with uniformly greedy negated character classes (`[^·]+`) to avoid PostgreSQL's "weird RE" mode that caused the author segment to consume the body
- Removed the `<sha> #<docId>` fallback from the SQL UPDATE; replaced with a `length(trim(...)) > 0` WHERE guard so prefix-only titles are left completely untouched rather than overwritten with a synthetic placeholder
- Updated the docblock to document the new "never destroy a title" invariant and explain why the old approach was unsafe
- Added 9 real-world strip cases and 3 prefix-only / 4 no-match cases to the migration test file to pin semantic behavior and prevent regression of the `.+?` form

**📁 FILES**
- `backend/src/dao/migrations/2026-04-29-0000-jm-default-repo-folder.ts`

### 09 · Redundant DDL removed from Jolli Memory space ID migration script

**⚡ Why This Change**

A migration script that was supposed to add a partial unique index was also re-issuing column and foreign key creation statements that Sequelize's model sync already handles. The team questioned whether the extra DDL was necessary and whether the whole migration could be removed.

**💡 Decisions Behind the Code**

- **Keep the migration, remove only the redundant DDL**: The partial unique index cannot be expressed through Sequelize's `define()` index specs (no WHERE clause support), so the migration is genuinely necessary. The column and FK statements, however, are always applied by model sync before migrations run, making them pure duplication.
- **Do not move the index to a postSync hook**: The current approach matches the style of neighboring migrations and preserves an auditable record in `schema_migrations`. A postSync hook would lose that audit trail and add a probe query on every startup.

**✅ What Was Implemented**

- Removed the `ADD COLUMN IF NOT EXISTS` and `ADD CONSTRAINT` (FK) statements from `2026-05-06-1800-sources-jolli-memory-space-id.ts`, leaving only the `CREATE UNIQUE INDEX IF NOT EXISTS ... WHERE jolli_memory_space_id IS NOT NULL` statement
- Rewrote the migration docblock to clearly state that the column and FK are owned by the model and applied by `sync({ alter: true })`, while the partial index is the sole responsibility of this migration
- Updated the comment in `Source.ts` to accurately reference the migration file
- Created a new test file for this migration verifying the single index statement is issued against the runner's transaction

**📁 FILES**
- `backend/src/dao/migrations/2026-05-06-1800-sources-jolli-memory-space-id.ts`
- `backend/src/model/Source.ts`

### 10 · Test coverage gaps filled across Jolli Memory source feature files

**⚡ Why This Change**

After the Jolli Memory source type feature was merged, several files had coverage below 100%. The team wanted to raise coverage on all changed files to meet the project's quality bar.

**💡 Decisions Behind the Code**

- **Test the dispatch path via the authz short-circuit**: The cheapest way to prove the `search_jolli_memory_source` case arm is wired correctly is to let it fail fast on the "no active Space" guard — no DAO setup needed, and the error message is deterministic.
- **Attach the repo binding DAO mock directly to the database object**: The shared mock database factory doesn't know about the new DAO, so the test attaches it after construction to avoid changing shared infrastructure that other tests depend on.

**✅ What Was Implemented**

- Added dispatch test for `search_jolli_memory_source` in `AgentHubTools.test.ts` covering the previously uncovered case arm
- Added two new test cases in `ListSpaceSourcesTool.test.ts`: one verifying JM sources are enriched with space name and sorted repo names, one verifying graceful fallback when the target space or bindings are missing
- Added six new test cases in `SourceDao.test.ts` covering `findOrCreateJolliMemorySource`: happy-path find, happy-path create, concurrent-insert race winner, name-collision retry with disambiguated suffix, double-collision error propagation, and non-unique-constraint error propagation
- Added a new test file `2026-05-06-1800-sources-jolli-memory-space-id.test.ts` for the migration

**📁 FILES**
- `backend/src/adapters/tools/AgentHubTools.test.ts`
- `backend/src/adapters/tools/ListSpaceSourcesTool.test.ts`
- `backend/src/dao/SourceDao.test.ts`
- `backend/src/dao/migrations/2026-05-06-1800-sources-jolli-memory-space-id.test.ts`

### 11 · Jolli Memory icon displayed inconsistently between sidebar and dropdown

**⚡ Why This Change**

The Jolli Memory spaces list in the sidebar showed colored letter avatars for each space, but the space switcher dropdown used a generic icon instead. The two surfaces looked visually inconsistent.

**💡 Decisions Behind the Code**

- **Reuse the existing sidebar component rather than creating a new shared one**: The sidebar already had the correct visual treatment; applying the same component to the dropdown was the minimal, lowest-risk fix with no new abstraction needed.

**✅ What Was Implemented**

Replaced the generic icon component with the colored letter avatar component in the space switcher dropdown rows, matching the rendering already used in the sidebar list.

**📁 FILES**
- `frontend/src/ui/spaces/JolliMemorySpaceSwitcher.tsx`

### 12 · Add secure, scoped Jolli Memory content source type end-to-end `feature`

**⚡ Why This Change**

The team needed a new source type that lets a Space pull content from a Jolli Memory space, with proper access scoping so agents can only search memory spaces explicitly bound to the active Space.

**💡 Decisions Behind the Code**

- **Scoped access enforcement**: The search tool validates that the requested source is bound to the active Space before querying, preventing the "guess a sibling source ID" attack pattern where an agent could access memory from an unrelated Space.
- **Find-or-create with retry**: Rather than failing on a race condition when two requests try to create the same JM source simultaneously, the DAO retries on unique-constraint violations up to a fixed limit, trading a small complexity increase for resilience in concurrent environments.
- **Non-fatal candidate fetch failure**: If the backend call to list JM candidates fails on the settings page, the UI catches the error, logs it, and renders an empty list rather than blocking the whole page — keeping the rest of source management functional.
- **Icon correction (SpaceIcon over JolliMemoryIcon)**: The per-row icon in the candidate dropdown was changed to match the sidebar's visual language, prioritising UI consistency over a more "literal" representation.

**✅ What Was Implemented**

Full-stack implementation of the Jolli Memory source type:

- `dao/SourceDao.ts`: `findOrCreateJolliMemorySource` with happy path, race-winner, name-collision retry, exhausted-retries, and non-unique-error propagation
- `dao/migrations/2026-05-06-1800-sources-jolli-memory-space-id.ts`: schema migration adding `jolliMemorySpaceId` column
- `router/SourceRouter.ts`: `POST /sources` JM branch (all 400 + 200 paths), `GET /sources/jolli-memory-candidates`, and `buildJolliMemorySourceGroups` arm of `/grouped`
- `adapters/tools/AgentHubTools.ts`: dispatcher arm for the new tool
- `adapters/tools/SearchJolliMemorySourceTool.ts`: scoped search enforcing active-Space binding, enabled checks, and result capping
- `adapters/tools/ListSpaceSourcesTool.ts`: JM-source enrichment branch and missing-space fallback
- Frontend: `AddJolliMemorySourceDialog.tsx` (new), `SpaceSourcesSettings.tsx` JM additions (picker, create+bind flow, error toast, JM source card rendering)

**📁 FILES**
- `backend/src/dao/SourceDao.ts`
- `backend/src/router/SourceRouter.ts`
- `backend/src/adapters/tools/SearchJolliMemorySourceTool.ts`
- `backend/src/adapters/tools/ListSpaceSourcesTool.ts`
- `frontend/src/ui/spaces/settings/AddJolliMemorySourceDialog.tsx`

### 13 · Resolve HTTPS certificate expiry and local DNS routing for development environment `devops`

**⚡ Why This Change**

The local development site was showing "not secure" in the browser, and after replacing the certificate, requests were still not reaching the local nginx server — instead hitting an Apple CDN endpoint.

**💡 Decisions Behind the Code**

- **mkcert over Let's Encrypt renewal for local dev**: Renewing Let's Encrypt requires a DNS challenge and 90-day rotation; mkcert generates a locally-trusted certificate in seconds with a multi-year validity, making it the better fit for a single developer's machine.
- **Do not commit mkcert certificate to the repository**: The mkcert CA is machine-specific, so committing its output would break other team members who rely on the shared Let's Encrypt certificate; the files are left as untracked local modifications.
- **Generate directly into WSL path from Windows**: Writing the certificate file directly to the WSL filesystem via the `\\wsl.localhost\` UNC path avoids a separate copy step and keeps the file in the location nginx expects.

**✅ What Was Implemented**

- Diagnosed expired Let's Encrypt certificate (expired April 2026) as the initial cause
- Identified that Windows hosts file wildcard entries (`*.jolli-local.me`) are silently ignored — only explicit per-subdomain entries are honored
- Discovered Mihomo/Clash proxy with fake-IP mode was intercepting DNS queries before they reached Acrylic DNS Proxy, routing the subdomain to a public IP
- Resolved by generating a new mkcert certificate directly into the WSL filesystem path and adding the specific subdomain to the Windows hosts file

**📁 FILES**
- `gateway/certs/domain.cert.pem`

### 14 · Configure nginx to serve project gateway config via systemd override `devops`

**⚡ Why This Change**

The system nginx was starting with its default configuration instead of the project's gateway config, causing port conflicts and incorrect routing for local development.

**💡 Decisions Behind the Code**

- **Systemd override over copying config to `/etc/nginx/`**: Copying the config would require converting all relative paths to absolute paths and keeping two copies in sync as the project evolves; the override approach lets nginx load the project config directly without modifying any project files.
- **Override `ExecStart` rather than modifying the unit file**: Drop-in overrides survive package upgrades and are the recommended systemd pattern; editing the unit file directly would be overwritten on the next nginx package update.
- **Grant read access to `www-data` rather than changing the nginx user**: Changing the worker user to the developer's account would be a broader privilege change; granting minimal read permissions to the existing `www-data` user is the safer, more targeted approach.

**✅ What Was Implemented**

- Identified that the system nginx service uses `ExecStart=/bin/true` as a meta-service and the real per-cluster service was not pointing to the project config
- Created a systemd drop-in override (`/etc/systemd/system/nginx.service.d/override.conf`) that replaces `ExecStart` and `PIDFile` to launch nginx with the project's prefix path and config file
- Set filesystem permissions so the `www-data` worker user can read certificates and snippets from the home directory
- Created the `gateway/logs/` directory required by the project nginx config

**📁 FILES**
- `gateway/gateway.sh`
- `gateway/nginx.conf`

### 15 · Achieve full test coverage for all newly added lines `test`

**⚡ Why This Change**

After the feature was implemented, coverage runs showed gaps in newly added code paths — including edge cases in the dialog, source card rendering, and error handling branches — that needed dedicated tests before the commit could be considered complete.

**💡 Decisions Behind the Code**

- **Lint-driven reformatting bundled with coverage work**: Rather than a separate cleanup commit, formatter and linter fixes were applied in the same pass as coverage additions, keeping the diff reviewable without a separate churn commit.
- **`vi.fn()` over inline arrow for spy mock**: The `console.error` spy implementation was changed from `() => undefined` to `vi.fn()` to satisfy the linter's no-empty-function rule while keeping the intent identical.

**✅ What Was Implemented**

- `AddJolliMemorySourceDialog.test.tsx`: added tests for the `+N more` repo summary label (4+ repos), and the default badge on an already-bound candidate row
- `SpaceSourcesSettings.test.tsx`: added tests for the `+N more` branch on the JM source card, the remove-button flow triggering unbind, and reformatted the candidates-fetch-failure test to use `vi.fn()` instead of an inline arrow function
- `SearchJolliMemorySourceTool.test.ts`: reformatted long call-site lines (lint-driven); no new test logic added
- `JolliMemoryBindings.test.ts`: replaced nullable assertion (`sorted!`) with nullish coalescing default to satisfy linter

**📁 FILES**
- `frontend/src/ui/spaces/settings/AddJolliMemorySourceDialog.test.tsx`
- `frontend/src/ui/spaces/settings/SpaceSourcesSettings.test.tsx`
- `backend/src/adapters/tools/SearchJolliMemorySourceTool.test.ts`
- `backend/src/util/JolliMemoryBindings.test.ts`

### 16 · Rebase feature branch onto latest main, resolving migration conflicts `devops`

**⚡ Why This Change**

The feature branch had fallen behind the main branch, and there were uncommitted local changes that needed to be preserved across the rebase.

**💡 Decisions Behind the Code**

- **Take main's version for migration conflicts**: Main's version of the conflicting migration files was more correct — it used `RETURNING docs.id` for accurate row counts and sourced the regex pattern from the production binding rather than hard-coding it, making it safer and more maintainable.
- **Stash rather than commit the local change**: The uncommitted `IntlayerMock.ts` change was not ready to commit, so stashing preserved it cleanly across the rebase without polluting history.

**✅ What Was Implemented**

- Stashed an uncommitted change in `frontend/src/test/IntlayerMock.ts` before rebasing
- Fetched `origin/main` (at `20a70336`) and replayed the JOLLI-1336 branch on top
- Resolved two conflicts in `2026-04-29-0000-jm-default-repo-folder.ts` and its test file, taking main's version (uses `RETURNING docs.id` for accurate counts and reads the regex pattern from the production binding)
- Restored the stashed `IntlayerMock.ts` change after rebase completed

**📁 FILES**
- `frontend/src/test/IntlayerMock.ts`

### 17 · Remove outdated eager default space creation plan document `docs`

**⚡ Why This Change**

A planning document for an approach to eager default space creation had been superseded by the actual implementation and was no longer needed in the repository.

**💡 Decisions Behind the Code**

- **Delete rather than archive**: The plan had been fully implemented and merged; keeping it would create confusion about whether it still represented intended future work. Deletion is the appropriate signal that the work is complete.

**✅ What Was Implemented**

Deleted `docs/superpowers/plans/2026-05-01-jollimemory-eager-default-space.md` (212-line design plan) and reverted the `IntlayerMock.ts` file to its committed state.

**📁 FILES**
- `docs/superpowers/plans/2026-05-01-jollimemory-eager-default-space.md`

---

*Generated by Jolli Memory · June 2, 2026 at 1:06 PM*