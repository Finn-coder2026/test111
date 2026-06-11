---
type: plan
slug: sync-memory-bank-to-wobbly-sunbeam-cffadea0
---

# Personal Memory Bank — Cross-Device Sync for the VS Code Plugin

## Context

The Jolli VS Code plugin (JOLLI-1336, just merged) pushes "memory bank" content — commit summaries, plans, notes — to a **Jolli Memory (JM) space**. Today every JM space is **org-shared**: every member of the org sees the same JM space and the same notes. There is currently no way for a user to keep their memory bank private to themselves.

Goal: when the same user uses the VS Code plugin from multiple devices (laptop + desktop, work + home), their memory bank should stay in sync — privately, without leaking to teammates.

**Design constraint from user feedback** (this conversation):
- **The existing Personal Space and the user's memory bank are unrelated entities**. Personal Space (`isPersonal: true`) remains untouched and continues to be the user's private docs scratchpad on Jolli web.
- The memory bank is **its own thing**: a JM space (`isJolliMemory: true`) that is owned by — and visible only to — a single user.
- **One memory bank per user per org.** The plugin targets exactly this one.

**Note on the `isPersonal` / `isJolliMemory` invariant**: today, the rule that no Space row has both flags `true` is **convention-only**, enforced by the DAO creation functions (`createPersonalSpaceIfNeeded`, `createJolliMemorySpaceIfNeeded`, `createNamedJolliMemorySpace`) — there is no DB CHECK constraint. This plan keeps that convention as-is; the user-private memory bank is `isJolliMemory: true, isPersonal: false`.

## Peer Product Survey

| Product | Memory storage | Cross-device sync | Notes |
|---|---|---|---|
| **Cursor** memories | Cloud, per-user, per-project | Yes (account-tied) | Long-standing feature request for a "Global Memory Bank" across repos |
| **Windsurf / Cascade** memories | **Local only** (`~/.codeium/windsurf/memories/`) | **No** — explicitly per-workspace, per-machine. Docs tell users to commit `.windsurf/rules/` or `AGENTS.md` instead | Cloud sync absent |
| **Cline Memory Bank** | Files in `memory-bank/` folder, committed to git | Only via git. Community workarounds use MCP servers (Notion, custom backends) | Requires the repo; awkward for cross-repo notes |
| **Jolli (current)** | Server-side JM space, org-scoped | Yes for teammates of the same org | No private per-user destination — every push is visible to the whole org |

**Insight**: every IDE-memory product has a gap somewhere. Cursor and Windsurf don't give a true cross-device, cross-repo, per-user memory store; Cline depends on git. Jolli has the server primitives to ship the cleanest version of this — but only if a JM space can be **user-private**, which is the change in this plan.

## Design Recommendation

Introduce a **user-private JM space** as a distinct flavor of JM space, fully separate from the existing Personal Space. Auto-provision exactly one per (user, org) — call it the user's **Personal Memory Bank**. The VS Code plugin always pushes here for that user across all their devices, achieving cross-device sync by hitting the same row from any logged-in client.

### Data model

```
Space row
  isPersonal       isJolliMemory   ownerId        meaning
  --------------------------------------------------------------------
  true             false           <user>         Personal Space      (existing, unchanged)
  false            true            (any user)*    Team JM space       (existing, unchanged)
  false            true            <user>         Personal Memory Bank (NEW)

  * Team JM spaces today still record an `ownerId` (the creator) but are
    visible org-wide. User-private memory banks reuse the same column and
    add a new visibility predicate.
```

The Personal Space row and the Personal Memory Bank row are **two different rows**; they share nothing except the `orgId` and the owning user. The model field is `ownerId` (not `ownerUserId`), declared at [`backend/src/model/Space.ts:13`](backend/src/model/Space.ts#L13) (`number`, non-nullable). The names (`isPersonal` vs `isJolliMemory`) stay orthogonal as they are today.

Because today's team JM spaces already populate `ownerId` (creator), we need a **new discriminator** to tell "user-private memory bank" apart from "team JM space created by user A". The cleanest approach is a new boolean column `isPrivateMemoryBank` (or similar) — see Open Question 4 — defaulting to `false`, set to `true` only by `ensurePersonalMemoryBank`.

### Lifecycle

1. **Auto-provision** on demand: `ensurePersonalMemoryBank(userId, orgId)` creates the row the first time the plugin's `GET /sources/jolli-memory-candidates` is called for that user, mirroring how `createPersonalSpaceIfNeeded` already works for Personal Space ([`backend/src/dao/SpaceDao.ts:611-646`](backend/src/dao/SpaceDao.ts#L611-L646)).
2. **Uniqueness**: enforce one row per (user, org) where `isJolliMemory = true AND isPrivateMemoryBank = true` via a partial unique index, parallel to the existing `idx_spaces_personal_owner_org` index that backs Personal Space uniqueness (defined in raw SQL inside `SpaceDao.startupMaintenance` at [`backend/src/dao/SpaceDao.ts:310-311`](backend/src/dao/SpaceDao.ts#L310-L311), not a migration file).
3. **Default name**: `"My Memory Bank"` (or per-org branded equivalent), localized via `intlayer`.
4. **No demotion / deletion / rename**: like Personal Space, the memory bank row is permanent. Reuse the existing guard pattern used for Personal Space in `SpaceRouter`:
   - rename guard at [`backend/src/router/SpaceRouter.ts:642-644`](backend/src/router/SpaceRouter.ts#L642-L644)
   - delete guard at [`backend/src/router/SpaceRouter.ts:697-699`](backend/src/router/SpaceRouter.ts#L697-L699)
   - `autoApplyChangesets` guard at [`backend/src/router/SpaceRouter.ts:636-638`](backend/src/router/SpaceRouter.ts#L636-L638)
   Add parallel `isPrivateMemoryBank` checks alongside the existing `isPersonal` checks in each guard.

### Visibility / authorization

- A Space row with `isJolliMemory = true AND isPrivateMemoryBank = true` is **owner-visible only**. All listing and lookup paths must filter it parallel to how `isInaccessiblePersonalSpace` already filters Personal Space — the helper lives in `SpaceDao` at [`backend/src/dao/SpaceDao.ts:287-289`](backend/src/dao/SpaceDao.ts#L287-L289) (`return space.isPersonal && space.ownerId !== userId;`), used indirectly by SpaceRouter via `getSpace(id, userId)`. Add a parallel predicate `isInaccessiblePrivateMemoryBank` and wire it into the same call sites.
- `JolliMemoryRepoBinding`s pointing at a user-private memory bank are owner-private too: only the owner can read / create / delete them.
- The push pipeline ([`backend/src/router/PushRouter.ts`](backend/src/router/PushRouter.ts)) requires `req.apiKeyCreatedById === space.ownerId` when the resolved target has `isPrivateMemoryBank = true`. Pushes from a different user's API key against the same binding row are rejected 403, even within the same org. The `apiKeyCreatedById` is already read at [`backend/src/router/PushRouter.ts:636`](backend/src/router/PushRouter.ts#L636) (new-path handler), [`backend/src/router/PushRouter.ts:1202`](backend/src/router/PushRouter.ts#L1202) (legacy path), and [`backend/src/router/PushRouter.ts:1394`](backend/src/router/PushRouter.ts#L1394) (DELETE handler) — we just need to add the owner-match assertion after `resolveBinding`.

### Plugin flow (server-side perspective; the plugin is read-only per `feedback_no_jollimemory_edits.md`)

`GET /sources/jolli-memory-candidates` returns:
1. The caller's Personal Memory Bank, pinned at the top, labeled with a `kind: "personal_memory_bank"` discriminator.
2. The org's team JM spaces (today's behavior).

The plugin's existing chooser picks one and creates a binding via `POST /api/jolli-memory/bindings`. From the plugin's perspective there's no new API — it just sees an extra candidate.

### Frontend (Jolli web)

- The Personal Memory Bank surfaces in the Spaces switcher. The `SpaceIcon` component lives at [`frontend/src/components/SpaceIcon.tsx`](frontend/src/components/SpaceIcon.tsx) (props defined at lines 13-14, including `isPersonal`) and is used at [`frontend/src/ui/spaces/Spaces.tsx:345`](frontend/src/ui/spaces/Spaces.tsx#L345). Extend it with a new `isPrivateMemoryBank` prop (or render-variant) so the icon can show a private-memory-bank glyph — distinct from the personal-space glyph — and the user can browse what their plugin has pushed.
- It does **not** appear in `GET /sources/jolli-memory-candidates` for any other user, nor in any "bindable as a content source" list for other spaces (open question 1 below).

## Critical files

**Backend**
- [`backend/src/model/Space.ts`](backend/src/model/Space.ts) — existing fields: `ownerId` at line 13 (non-nullable `number`), `isPersonal` at line 15 (default `false` at line 85), `isJolliMemory` at line 17 (default `false` at line 90). **Add** a new boolean field `isPrivateMemoryBank` (default `false`), used as the visibility discriminator for user-private JM spaces (so existing team JM spaces with a creator `ownerId` aren't accidentally treated as private).
- [`backend/src/dao/SpaceDao.ts`](backend/src/dao/SpaceDao.ts):
  - New `ensurePersonalMemoryBank(userId, orgId)` modeled on `createPersonalSpaceIfNeeded` (lines 611-646); sets `ownerId: userId, isPersonal: false, isJolliMemory: true, isPrivateMemoryBank: true`.
  - `listJolliMemorySpaces` (lines 681-688) — currently `where: { isJolliMemory: true, deletedAt: { [Op.is]: null }, ...orgScope() }`. Add a predicate: include private-memory-bank rows only when `ownerId = callerUserId`. Threading `userId` through requires either a new parameter on the function or a wrapping filter at the router layer.
  - New `isInaccessiblePrivateMemoryBank(space, userId)` helper alongside the existing `isInaccessiblePersonalSpace` at lines 287-289.
  - Add the new partial unique index inside `startupMaintenance` (paralleling `idx_spaces_personal_owner_org` at lines 310-311): `CREATE UNIQUE INDEX IF NOT EXISTS idx_spaces_private_memory_bank_owner_org ON spaces (org_id, owner_id) WHERE is_private_memory_bank = true AND deleted_at IS NULL;`. Idempotent (`IF NOT EXISTS`) per the `DaoPostSyncHook` rule in CLAUDE.md.
- [`backend/src/router/SourceRouter.ts`](backend/src/router/SourceRouter.ts) — `GET /sources/jolli-memory-candidates` (lines 97-106, `buildJolliMemoryCandidatesResponse` at lines 540-558): call `ensurePersonalMemoryBank` for the caller, then include it as the first candidate with a `kind: "personal_memory_bank"` flag. `POST /sources` with `type: "jolli_memory"` handler at lines 459-492 needs to reject attempts to source-bind someone else's private memory bank.
- [`backend/src/router/PushRouter.ts`](backend/src/router/PushRouter.ts):
  - `resolveBinding` at lines 379-406 — unchanged.
  - New-path dispatch at lines 1157-1179 routes to `handleNewPath` when the `X-Jolli-Client` header parses; legacy fallback at lines 1181-1372. After binding resolution in both paths, if the resolved space has `isPrivateMemoryBank = true`, assert `req.apiKeyCreatedById === space.ownerId`, else 403.
  - Note: `getDefaultJolliMemorySpace` and `getDefaultJolliMemorySpaceId` live in `SpaceDao` (lines 202-213 and 664-679 respectively), not in `PushRouter`; the router only calls them.
- Binding endpoints (`POST/DELETE /api/jolli-memory/bindings`, referenced from PushRouter) — same owner-check for any binding whose target row has `isPrivateMemoryBank = true`. The unique constraint on bindings is `(org_id, repo_url)` with name `jm_repo_bindings_org_repo` at [`backend/src/model/JolliMemoryRepoBinding.ts:57-60`](backend/src/model/JolliMemoryRepoBinding.ts#L57-L60) — no change needed.
- [`backend/src/router/SpaceRouter.ts`](backend/src/router/SpaceRouter.ts) — extend the personal-space guards to also reject the same operations on `isPrivateMemoryBank = true`:
  - rename guard at lines 642-644
  - delete guard at lines 697-699
  - `autoApplyChangesets` guard at lines 636-638
- New DB migration: add `is_private_memory_bank BOOLEAN NOT NULL DEFAULT false` column on the `spaces` table. The partial unique index is added via `startupMaintenance` (above), not the migration, to match the existing pattern.

**Frontend**
- [`frontend/src/ui/spaces/settings/AddJolliMemorySourceDialog.tsx`](frontend/src/ui/spaces/settings/AddJolliMemorySourceDialog.tsx) and [`SpaceSourcesSettings.tsx`](frontend/src/ui/spaces/settings/SpaceSourcesSettings.tsx) — render the personal memory bank candidate distinctly (icon variant + "Private — syncs across your devices" hint). Reuse `SpaceIcon`; do not add new UI primitives.
- Spaces switcher / list pages — show the Personal Memory Bank in the user's own space list with the private label. Localize all new strings via `intlayer`.

**Plugin** — no changes needed. The plugin already consumes `GET /sources/jolli-memory-candidates`; the new candidate flows through automatically.

## Tests to add

- `SpaceDao.test.ts`: `ensurePersonalMemoryBank` is idempotent; second call returns the same row. The partial unique index rejects a second insert (concurrent calls converge to one row).
- `SpaceDao.test.ts`: `listJolliMemorySpaces` filtered for user A excludes user B's personal memory bank in the same org, but still includes team JM spaces created by user B.
- `SourceRouter.test.ts`: `GET /sources/jolli-memory-candidates` for user A includes only user A's personal memory bank; user B in the same org gets only user B's. Both still see all team JM spaces.
- `PushRouter.test.ts`: push lands successfully in the personal memory bank when the API key's `createdById` matches `space.ownerId`. Push is rejected 403 when a different user's API key targets the same binding row.
- Binding endpoint test: a non-owner cannot create or delete a binding pointing at someone else's personal memory bank.
- Guard tests in `SpaceRouter.test.ts`: rename/delete/autoApplyChangesets on a private memory bank row are rejected with the same status code as the equivalent personal-space rejection.

## Verification (end-to-end)

1. As user A in org X, call `GET /sources/jolli-memory-candidates`. Confirm the response includes one personal memory bank row tagged `kind: "personal_memory_bank"`, freshly auto-provisioned. Confirm the Space row exists in DB with `isJolliMemory: true, isPrivateMemoryBank: true, ownerId: A, isPersonal: false`.
2. Bind a repo to the personal memory bank from the plugin. Confirm a `JolliMemoryRepoBinding` row exists.
3. Push commits from two different machines logged in as user A (different devices, same user, same API key or different API keys all owned by A). Confirm both pushes land as docs in the same personal memory bank row — this is the cross-device sync the feature is for.
4. As user B in org X, call `GET /sources/jolli-memory-candidates` — user A's personal memory bank must **not** appear; user B's own (auto-provisioned on this call) does. Attempt a push from a user-B API key against user A's binding row — must 403.
5. Existing team JM push flow: bind a repo to a team JM space, push from users A and B — both still land in the team space as before. No regression.
6. Jolli web: as user A, the Personal Memory Bank appears in the spaces list with the private label and the user can browse pushed notes. As user B, it's not in the list.

## Open questions

1. **Bindable as a content source for other spaces?** Should user A be able to bind their personal memory bank as a content source on *another* space (so agents on that other space can search their personal memory)? Recommend **no** — personal memory shouldn't leak into shared agent searches; keep it search-isolated.
2. **Org transfer / leave behavior**: when user A leaves org X, should their personal memory bank be deleted, soft-archived, or exported? Recommend mirroring whatever the existing rule is for Personal Space.
3. **Default name and rename**: lock the name to "My Memory Bank" (parallel to Personal Space's locked "My Space"), or allow user rename? Recommend locked, for consistency with Personal Space's restrictions.
4. **Discriminator: new column vs. reuse a flag combo?** This plan adds a new `isPrivateMemoryBank` boolean column because today's team JM spaces also have an `ownerId` (the creator) — so `isJolliMemory && ownerId IS NOT NULL` is not a safe predicate by itself. Alternative: add a DB CHECK constraint enforcing `isPersonal XOR isJolliMemory` and a separate `private_memory_bank_owner_id` nullable column. The new-boolean approach is recommended because it keeps `ownerId` semantics unchanged on existing rows and the per-row predicate is trivial.