---
type: plan
slug: jolli-1336-plan-overview-users-can-snug-owl-bb616c40
---

# JOLLI-1336 — Add a Jolli Memory Space as a Source to any Space

## Context

Repo-level Jolli Memory storage just landed on `JOLLI-1335-jollimemory-repo`: developers push CLI / Claude-Code memories (commit memories, plans, notes) and they materialize as docs inside a "Jolli Memory" Space, keyed by a `JolliMemoryRepoBinding` row that maps `(orgId, canonicalRepoUrl) → jmSpaceId, repoName`. An org may have several JM spaces, and a single JM space can hold memories from multiple repos (M:1 binding model).

JOLLI-1336 closes the loop on the consumption side: a regular (non-JM) Space should be able to **add an existing Jolli Memory Space as a Source**, so the Jolli agent in that Space can answer with context drawn from the memories pushed to that JM space — across all repos and branches it covers.

**Source unit = JM space** (decided): the user picks an entire JM space, not a single repo binding. The picker still surfaces each JM space's bound repo names as informational context (so the user knows what's inside), but the unit of access is the space. This matches the existing system, where the org chooses up-front whether each repo gets its own JM space or several share one — adding a "JM source" is then "pull in everything the org already grouped under this space".

The existing Source / SpaceSource infrastructure ([common/src/types/Source.ts](common/src/types/Source.ts#L4), [backend/src/model/Source.ts](backend/src/model/Source.ts#L62), [backend/src/router/SourceRouter.ts](backend/src/router/SourceRouter.ts#L781)) already gives us:
- A `SourceKind` union (`"git" | "file"`) explicitly *extensible for future integrations*.
- A nullable `integrationId` field — *"null for virtual sources"*.
- A `space_source` junction with M:N binding, `enabled` toggle, and CASCADE on delete.
- Per-space binding endpoints: `POST/GET/DELETE /spaces/:spaceId/sources`.
- Agent tools (`list_space_sources`, `search_articles_in_space`, `get_article_content`) we can plug straight into.

So this is mostly: a new `SourceKind`, a small picker UI inside per-Space settings, and a few validation tweaks. **No new tool, no repo-URL filtering, no new agent code path** — `search_articles_in_space` against the bound JM space is exactly what we need.

## Recommended Approach

### Data Model

[common/src/types/Source.ts](common/src/types/Source.ts#L4):
```ts
export type SourceKind = "git" | "file" | "jolli_memory";
```

[backend/src/model/Source.ts](backend/src/model/Source.ts#L62) — add one column:
```ts
jolliMemorySpaceId: {
  type: DataTypes.INTEGER,
  allowNull: true,
  field: "jolli_memory_space_id",
  references: { model: "spaces", key: "id" },
  onDelete: "CASCADE",
}
```

For a JM source row:
- `type = "jolli_memory"`
- `integrationId = null`
- `jolliMemorySpaceId = <jmSpace.id>`
- `repo`, `branch`, `cursor` = null
- `name` = auto-derived from the JM space's name (e.g. `"JM: Backend Memories"`), user-editable; the existing `(orgId, name)` unique index keeps it tidy.

Update `Source`, `NewSource`, `CreateSourceRequest`, and `GroupedSourcesResponse` in [common/src/types/Source.ts](common/src/types/Source.ts) to carry the new field.

Add a Sequelize migration creating the column with the FK + CASCADE.

### Backend

1. **Validation + lookup-or-create** — extend `POST /sources` in [backend/src/router/SourceRouter.ts](backend/src/router/SourceRouter.ts#L79):
   - When `type === "jolli_memory"`: require `jolliMemorySpaceId`, forbid `integrationId` / `repo` / `branch`.
   - Verify the referenced space exists, belongs to caller's org, and has `isJolliMemory === true`.
   - **Idempotent on `(orgId, jolliMemorySpaceId)`**: if a Source row already exists for this JM space in this org, return its `id` instead of erroring. This is the critical case where the same JM space is being added to a *second* regular Space — we must reuse the existing Source row, not error and not create a duplicate.
   - Add a unique DB index on `sources(org_id, jolli_memory_space_id) WHERE jolli_memory_space_id IS NOT NULL` so the invariant holds even under concurrent creation.
   - Per-Space dedupe (binding-level) is enforced separately by the existing `space_sources_space_source_key` unique index — `POST /spaces/:spaceId/sources` already returns 409 on duplicate `(spaceId, sourceId)`.

   Three operational cases to support:
   | Case | Source row | `space_source` row | Behavior |
   |---|---|---|---|
   | A. JM space first ever bound anywhere | doesn't exist → INSERT | doesn't exist → INSERT | normal create |
   | B. JM space already bound to Space T, now adding to Space S | exists → **reuse id** | doesn't exist for S → INSERT | `POST /sources` returns existing id; `POST /spaces/S/sources` adds binding |
   | C. JM space already bound to current Space S (real duplicate) | exists | exists for S | picker disables row up-front; if it slips through, `bindSourceToSpace` upserts (silent no-op) |

2. **Listing** — `GET /spaces/:spaceId/sources` already returns all bound sources generically; JM rows ride along automatically. Extend `GroupedSourcesResponse` and the `/sources/grouped` aggregation in [SourceRouter.ts](backend/src/router/SourceRouter.ts#L452) with a new `jolliMemory` group (`{ sourceId, jmSpaceId, jmSpaceName, repoNames[], spaces: SourceSpaceRef[] }`) so they render in `AccountSourcesPage` if/when needed.

3. **Polling — explicitly out of scope for this ticket.** JM sources do **not** participate in `SpacePollJobs` and do **not** drive document generation. They exist purely as on-demand retrieval targets for the agent (see step 5). [SpacePollJobs.ts](backend/src/jobs/SpacePollJobs.ts) needs **zero edits** — the existing guard `!source.integrationId` already short-circuits JM rows (their `integrationId` is null by design). No cursor advancement, no marker job, no JobActivityPanel entries for JM sources. (A future ticket may reintroduce polling once "JM-driven impact analysis" — feeding new memories to an LLM to propose article changesets — is product-scoped.)

4. **Agent listing** — `ListSpaceSourcesTool` surfaces JM source rows with `{ sourceId, type: "jolli_memory", jolliMemorySpaceId, jolliMemorySpaceName, repoNames[], hint }`. The hint points the agent at `search_jolli_memory_source`.

5. **Agent retrieval** — new dedicated tool `search_jolli_memory_source(sourceId, query)`:
   - Resolves the source row, validates `type === "jolli_memory"`, follows `jolliMemorySpaceId`.
   - Calls `DocDao.searchInSpace(jmSpaceId, query)` — Postgres **full-text search** across both title (ILIKE) and document body (`to_tsvector` / `plainto_tsquery`), ranked by `ts_rank`. Title-only matching is insufficient: JM leaves are commit summaries / plans / notes whose titles are often auto-generated `<sha> #<docId>` placeholders — the answer always lives in the body.
   - Returns title + JRN + path + `ts_headline`-generated snippet (HTML `<b>` markup stripped) + `matchType` ("title" / "content" / "both") + `relevance`. Snippets often answer the user's question directly without a follow-up `get_article_content` call.
   - Auth model: caller obtains `sourceId` from `list_space_sources` which already validated the binding to the active Space; the JM space is therefore transitively allowed for read.

### Frontend

1. **Per-Space "Add Source" entry** ([per-Space settings — chosen entry point](#)). The Space's settings/sources tab gets an "Add Source" action that opens a JM-space picker dialog directly (skipping the org-level `AddSourceDialog` source-type chooser, which is still used for GitHub flows on the account-sources page).

2. **`JolliMemorySourcePickerDialog.tsx` (new)** — fetches via a backend list of JM spaces in the org (extend [JolliMemoryRouter.ts](backend/src/router/JolliMemoryRouter.ts) or reuse `GET /spaces` filtered to `isJolliMemory`). For each JM space, displays:
   - JM space name (and "default" badge if applicable, mirroring [JolliMemorySpacesList.tsx](frontend/src/ui/unified-sidebar/JolliMemorySpacesList.tsx#L197-L210))
   - Bound repo names (from `JolliMemoryRepoBindingDao.listByOrg()`, aggregated by `jmSpaceId`) — informational context so the user knows what's inside (similar to `buildRepoTooltip` already in use)
   - **Disable rule**: a JM space row is disabled iff it is **already bound to the current Space** (case C). A JM space bound only to *other* regular Spaces (case B) stays enabled — the user is allowed to add it here too. The picker fetches the current Space's bindings via `GET /spaces/:spaceId/sources` and computes the disabled set as `{ s.jolliMemorySpaceId | s ∈ currentSpaceSources, s.type === "jolli_memory" }`.

   On confirm: `POST /sources` with `{ type: "jolli_memory", jolliMemorySpaceId, name }` (idempotent — returns existing Source row's id in case B), then `POST /spaces/:spaceId/sources` with the returned `sourceId`. Both calls inside the same user gesture; if the second call fails (network/transient), surface a "source created but not bound — retry?" affordance using the cached `sourceId`.

3. **Per-Space sources list** — render JM source rows inline alongside any GitHub rows; show the JM space name and the bound repo names as a subtitle. Unbind via the existing `DELETE /spaces/:spaceId/sources/:sourceId` endpoint.

4. **`AccountSourcesPage.tsx`** — add a "Jolli Memory" group below the existing GitHub / Static File groups, pulling from the new `jolliMemory` array in `GroupedSourcesResponse`. (Lower priority than the per-Space flow, but consistent.)

5. **Localization** — add intlayer entries for the new picker dialog title/description, the empty-state ("No Jolli Memory spaces yet — push memories from a repo first"), and JM-source row labels.

### Agent UX

Once a JM source is bound to a regular Space, the agent in that Space:
1. Sees it via `list_space_sources` — JM rows carry `jolliMemorySpaceId`, `jolliMemorySpaceName`, `repoNames[]`, and a `hint` pointing at the next tool.
2. Calls `search_jolli_memory_source(sourceId, query)` — full-text search (title + body) returning ranked snippets.
3. Reads individual docs via existing `get_article_content(jrn)` only when the snippet isn't enough.

This matches the existing tool-driven retrieval pattern in [JolliAgentHandler.ts](backend/src/agents/JolliAgentHandler.ts) — no system-prompt stuffing, no embeddings.

### Schedule integration

**Out of scope for this ticket.** JM sources are skipped by `SpacePollJobs` entirely. The "Auto-update from sources" / "Check on a schedule" controls still apply to a Space's git/file sources; JM sources just don't participate. This means:
- No `source.cursor` advancement for JM rows.
- No JobActivityPanel cards for JM polls.
- No marker / impact jobs.

Retrieval is on-demand via the agent (`search_jolli_memory_source`). When polling is wanted later, it can be reintroduced as a follow-up ticket bundled with the actual impact-analysis design (prompt, noise control, changeset attribution).

## Critical Files

**New:**
- [frontend/src/ui/spaces/settings/AddJolliMemorySourceDialog.tsx](frontend/src/ui/spaces/settings/AddJolliMemorySourceDialog.tsx) — JM-space picker UI.
- [backend/src/adapters/tools/SearchJolliMemorySourceTool.ts](backend/src/adapters/tools/SearchJolliMemorySourceTool.ts) — agent full-text search tool over a bound JM source.
- [backend/src/dao/migrations/2026-05-06-1800-sources-jolli-memory-space-id.ts](backend/src/dao/migrations/2026-05-06-1800-sources-jolli-memory-space-id.ts) — Sequelize migration adding `sources.jolli_memory_space_id` (column + FK + partial unique index).

**Modified:**
- [common/src/types/Source.ts](common/src/types/Source.ts) — extends `SourceKind` with `"jolli_memory"`; adds `jolliMemorySpaceId` to `Source` / `CreateSourceRequest`; adds `JolliMemorySourceGroup` / `JolliMemorySourceCandidate` / `JolliMemorySourceCandidatesResponse` types; adds `jolliMemory` to `GroupedSourcesResponse`.
- [common/src/core/SourceClient.ts](common/src/core/SourceClient.ts) + [.mock.ts](common/src/core/SourceClient.mock.ts) — adds `listJolliMemoryCandidates()`.
- [backend/src/model/Source.ts](backend/src/model/Source.ts) — adds `jolliMemorySpaceId` column with FK + CASCADE.
- [backend/src/dao/SourceDao.ts](backend/src/dao/SourceDao.ts) — adds `findOrCreateJolliMemorySource(jmSpaceId, name)` (idempotent on the partial unique index).
- [backend/src/router/SourceRouter.ts](backend/src/router/SourceRouter.ts) — `POST /sources` three-way split (git/file/jolli_memory); JM path returns 200 from `findOrCreateJolliMemorySource`; new `GET /sources/jolli-memory-candidates`; `/sources/grouped` adds `jolliMemory` group.
- [backend/src/dao/migrations/index.ts](backend/src/dao/migrations/index.ts) — registers the new migration.
- [backend/src/adapters/tools/ListSpaceSourcesTool.ts](backend/src/adapters/tools/ListSpaceSourcesTool.ts) — JM rows carry `jolliMemorySpaceId` / `jolliMemorySpaceName` / `repoNames` / hint.
- [backend/src/adapters/tools/AgentHubTools.ts](backend/src/adapters/tools/AgentHubTools.ts) — registers `search_jolli_memory_source`.
- [backend/src/agents/JolliAgentHandler.ts](backend/src/agents/JolliAgentHandler.ts) — system-prompt entries for the new tool.
- [frontend/src/ui/spaces/settings/SpaceSourcesSettings.tsx](frontend/src/ui/spaces/settings/SpaceSourcesSettings.tsx) — "Add Jolli Memory" button + picker mount + `boundJmSpaceIds` for case-C disable + `handleAddJolliMemorySource` + JM SourceCard branch.
- [frontend/src/ui/spaces/settings/SpaceSettings.content.ts](frontend/src/ui/spaces/settings/SpaceSettings.content.ts) — picker / source-row strings (en + es).

**Reused (no changes):**
- [backend/src/jobs/SpacePollJobs.ts](backend/src/jobs/SpacePollJobs.ts) — the existing `!source.integrationId` guard already skips JM rows (their `integrationId` is null), so the dispatcher needs no JM-aware code.
- [backend/src/dao/SourceDao.ts](backend/src/dao/SourceDao.ts) — generic `bindSourceToSpace`, `listSourcesForSpace` already handle JM rows.
- [backend/src/dao/JolliMemoryRepoBindingDao.ts](backend/src/dao/JolliMemoryRepoBindingDao.ts) — `listByOrg()` for picker-row repo names.
- [backend/src/dao/SpaceDao.ts](backend/src/dao/SpaceDao.ts) — `listJolliMemorySpaces()` + `getDefaultJolliMemorySpace()` for picker contents.
- [backend/src/dao/DocDao.ts](backend/src/dao/DocDao.ts) — `searchInSpace` (full-text search) drives `search_jolli_memory_source`. No new methods — polling helper was scoped out.
- [backend/src/router/SourceRouter.ts](backend/src/router/SourceRouter.ts) — per-Space binding endpoints already generic.

## Verification

1. **Manual end-to-end (primary)**:
   - From a CLI repo, push some memories so they land in a JM space (default or named).
   - In a regular (non-JM) Space, open Settings → Sources → Add Source → pick the JM space from the picker → confirm.
   - Ask the agent in that Space: *"What design decisions has this codebase made about authentication?"* — verify the agent calls `list_space_sources`, then `search_articles_in_space` with the JM space ID, and quotes a memory doc.
   - Add a second JM space (covering different repos) as a source on the same regular Space; verify the agent can retrieve from both.
   - Delete the JM space (or unbind via `DELETE /spaces/:spaceId/sources/:sourceId`); verify the regular Space's source list updates and the agent loses access.

2. **Unit tests**:
   - `SourceRouter` POST validation: rejects `jolli_memory` with missing `jolliMemorySpaceId`, non-JM space ID, cross-org space ID; **returns existing row idempotently** when called twice for the same `(orgId, jolliMemorySpaceId)` (case B).
   - **Two-case dedup**: case A creates a new Source + new binding; case B reuses the Source and creates a second `space_source` binding. (Re-binding to the same Space is upserted by `bindSourceToSpace`, not a 409 — the picker disables those rows up-front.)
   - `SpacePollJobs.processSpaceConfig`: JM source is skipped by the pre-existing `!source.integrationId` guard (no integration lookup, no jobs queued, no cursor change). No new test logic needed beyond confirming the existing branch covers JM rows.
   - `search_jolli_memory_source` tool: rejects non-JM source ids; returns body-snippet matches via `searchInSpace` full-text search; respects the 10-result cap and `total` count.
   - Frontend: `AddJolliMemorySourceDialog` lists JM spaces with bound repo names, disables only rows already bound to the *current* Space (not rows bound to other Spaces), posts the right requests on confirm.

3. **Final**: `npm run all` (lint + build + tests, all workspaces) per [CLAUDE.md](CLAUDE.md) rules.

---