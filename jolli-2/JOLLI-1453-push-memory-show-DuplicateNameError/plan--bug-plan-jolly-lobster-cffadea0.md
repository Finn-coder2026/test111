---
type: plan
slug: bug-plan-jolly-lobster-cffadea0
---

# JOLLI-1453: Push Memory shows DuplicateNameError — adopt-or-rename server-side fix

## Context

`POST /push/jollimemory` returns HTTP 500 (`DuplicateNameError`) when the VS Code
plugin pushes a leaf whose resolved `(spaceId, path)` is already occupied. Three
production-relevant triggers, two confirmed in `preview-20260513.log` (tenant
`org_flyer`, JM space id=3, binding `https://github.com/jolliai/jolliai`):

1. **No docId** — plugin pushes a file whose title already exists in the resolved
   parent (cross-device first push, fresh install, cleared workspaceState).
   Eight repeated 500s for `Leaf-Only Memory Display — Cleanup Visible \`.md\`
   Files After Amend Rebase`.
2. **Stale docId** — plugin pushes `docId=2071` (from another environment,
   e.g. jolli.ai) into `org_flyer.docs` where ids are 46–49. `findExistingDoc`
   rejects via `isValidJolliDoc`, handler falls through to create-new,
   `createDoc` raises `DuplicateNameError`, generic catch maps to 500.
3. **Web-created same-name doc** — user creates a doc with the same title via
   the web UI inside the JM space (or any non-JM source: agent, sync, manual).
   Plugin later pushes the local file with that title and no docId. The
   existing doc is non-JM-source, so a JM-source-filtered lookup would miss it,
   but the path-uniqueness check inside `createDoc` still fires
   `DuplicateNameError`. Same 500 outcome as (1) and (2).

The plugin / CLI source is off-limits ([[feedback_no_jollimemory_edits]]), so
the fix must be server-side. The user has decided push must **always succeed**:
adopt the existing leaf when safe; auto-rename when not. The strict-contract
410/409 approach was considered and rejected because the plugin can't act on it
today — `404/409/410/500` are equivalent failures from the client's perspective
while [[feedback_no_jollimemory_edits]] holds.

The underlying architectural issue lives in the plugin: its
`(file → docId)` cache is not partitioned by `(server origin, tenantId)`, so
a docId from one environment leaks into another whose `docs.id` namespace is
independent. The server self-heal here makes pushes resilient to that
mis-partitioning; whether the plugin ever fixes its cache scheme is outside
this repo's scope.

## Approach

Inside `handleNewPath` in [`backend/src/router/PushRouter.ts`](../../jolli/jolli-338/backend/src/router/PushRouter.ts),
after binding/space resolution and parent materialization, insert an
**adopt-or-rename** decision step. Three outcomes:

| Outcome | Trigger | Action |
|---|---|---|
| **`update`** (unchanged) | `findExistingDoc(docId)` resolves | Existing update arm |
| **`adopt`** (new) | docId miss, `findDocByPath` returns a non-empty row set, **all gates pass on the first row** | Route through update arm with the path-matched leaf as `existing` |
| **`create-renamed`** (new) | docId miss, `findDocByPath` returns a row but **gates fail**, OR clean-create raises `DuplicateNameError` (rare TOCTOU) | Loop title `"X (2)"`, `"X (3)"` … until path is free, then create |
| **`create`** (unchanged) | docId miss, `findDocByPath` returns `[]` | Existing create arm |

### Lookup vs adoption gates — design rationale

The lookup uses the existing **generic** `findDocByPath`
([DocDao.ts:351](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L351)). Its
real signature is

```ts
findDocByPath(spaceId: number, path: string, excludeDocId?: number, transaction?: Transaction): Promise<Array<Doc>>
```

— **it returns an array, not a single Doc**. The router must destructure:
`const [candidate] = await docDao.findDocByPath(spaceId, leafPath, undefined, tx)`.
The third arg `excludeDocId` is `undefined` for adoption lookups (we want to
see everything at the path including ourselves, which is moot since we don't
have a doc id yet); pass `tx` as the **fourth** arg, not the third.

Do NOT add a JM-source-filtered variant. With the single-catch design, both
generic and JM-filtered lookups can _correctly_ recover from non-JM
collisions (clean-create catches `DuplicateNameError` and enters the rename
loop either way). Generic wins on two grounds:

1. it lets the router detect non-JM colliders at the **initial lookup**, skip
   the doomed clean-create, and go straight to rename — saving one DAO
   roundtrip and avoiding a misleading "created → duplicate" log pair
2. one DAO method serves both adoption lookup and rename-loop probes —
   uniform mechanism, easier to test

JM / owner / binding gates live in the router (next section).

### Adoption gates — all must hold

1. `!candidate.deletedAt` (filtered in `findDocByPath` already)
2. `getJolliMemorySource(candidate.source)` — only adopt JM-source leaves.
   **Non-JM colliders (web-UI / agent / sync source) fail this gate and route to
   the rename branch** — they must NOT be silently converted into JM docs.
3. `isOwnedByUser(candidate.createdBy, createdById)` — reuse helper at
   [PushRouter.ts:115-117](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L115-L117)
4. **docType discriminator**: if both `payload.docType` and
   `candidate.sourceMetadata.docType` are present, they must match. If either
   side omits docType, treat as match (legacy plugins).
5. **`repoUrl` strict equality** (stricter than `isValidJolliDoc`'s docId path):
    - Bound push (request `repoUrl` set): require
      `candidate.sourceMetadata.repoUrl === request.repoUrl`. **Do NOT accept
      undefined** as a legacy-match here — adoption is path-based, so the
      JOLLI-1335 cross-binding guard must be tightened to prevent silent
      binding upgrades.
    - Legacy push (no request `repoUrl`): require
      `candidate.sourceMetadata.repoUrl === undefined` (legacy ↔ legacy only).
6. **Parent identity assertion**: `candidate.parentId === resolvedParentId`.
   Path-based lookup encodes parent, so this should always hold; assert as a
   guard against future changes to `resolvePushParent` normalization. On
   violation: do NOT move (skip adoption), fall through to rename.

Any gate failure → rename loop. Owner-mismatch case still returns 403 from the
existing `runNewPathUpdate` ownership check at
[PushRouter.ts:720-728](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L720-L728)
only on the `findExistingDoc(docId)` hit path, not the adoption path
(adoption-gate failure → rename, never 403).

### Rename loop — sequential probe

The triggering scenario is **client-state divergence** (plugin doesn't know
the server already has a same-name doc), not concurrent racers. A single
plugin's push is sequential; the "existing" doc was created earlier by web
UI / another device / agent. So the rename loop doesn't need to defend
against high concurrency — just walk the suffix space:

**Title sanitization must match `createDoc`'s internal pipeline** — otherwise
the rename probe's path can disagree with the path that `createDoc` will
compute, and the loop "thinks" `X (2)` is free while createDoc still throws.
The pipeline `createDoc` uses
([DocDao.ts:524-528](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L524-L528),
[L588](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L588)):

```ts
const cleaned   = stripPathUnsafeChars(rawTitle);          // jolli-common
const safeTitle = sanitizeTitleForPath(cleaned);           // jolli-common
const path      = buildTitlePath(parentPath, safeTitle,
                                 "document", "text/markdown");
```

The router probe MUST use the same three-step chain (do not invent a
single-call `sanitize(...)`).

```
const MAX_RENAME_N = 100;
for N in [2..MAX_RENAME_N]:           // N takes 2, 3, …, 100 inclusive (99 attempts)
  candidateTitle = `${baseTitle} (${N})`
  cleaned        = stripPathUnsafeChars(candidateTitle)
  safeTitle      = sanitizeTitleForPath(cleaned)
  probePath      = buildTitlePath(parentPath, safeTitle, "document", "text/markdown")
  const [hit]    = await docDao.findDocByPath(spaceId, probePath, undefined, tx)
  if hit is undefined:
    attempt runNewPathCreate({ title: candidateTitle, ... })  // regenerates slug & JRN
    on DuplicateNameError (rare TOCTOU window): continue
    else: success, return { title: candidateTitle, doc }
// Loop exited without success
log.error and return 500
```

The probe uses the **generic** `findDocByPath` so non-JM siblings (web-created
"X (2)") are correctly recognized as occupied — the loop advances to "X (3)",
not silently overwriting via createDoc.

Sequential (not random) suffixes are intentional — gives users monotonic
`X`, `X (2)`, `X (3)` in the doc tree instead of jarring `X`, `X (47)`,
`X (3)`. The per-iteration `DuplicateNameError` catch handles the rare
probe-then-create TOCTOU window without needing random spread.

The 99-attempt cap exists as a safety net against pathological inputs (a
sanitization bug that maps every probe to the same path, sustained spam).
Production triggers produce N ≤ 3.

### Slug + JRN regeneration on rename — critical

`runNewPathCreate` at
[PushRouter.ts:1017](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L1017)
passes `generateSlug(title)` explicitly, so `createDoc` does NOT auto-uniquify
(it only uniquifies when `slug` is undefined — see
[DocDao.ts:530](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L530)). The
rename loop MUST regenerate `slug` from the renamed title:
`generateSlug("X (2)") → "x-2"`. JRN already includes `randomUUID()` suffix
([PushRouter.ts:1021](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L1021))
so collisions are impossible.

There is no DB-level unique index on `(spaceId, slug)` (confirmed by review),
so slug uniqueness is best-effort; the title-rename loop is sufficient.

### TOCTOU window — single catch on clean-create, no dispatch retry

This is **not** a concurrent-racers problem. A single plugin's push is
sequential; the colliding doc was created by an earlier action (web UI,
another device, agent write). So no top-level dispatch retry is needed.

The one window that does need handling: lookup returns undefined, then
`createDoc` raises `DuplicateNameError` (someone wrote that path between our
lookup and our create — extremely rare given the realistic load). Handle it
with a **single catch on the clean-create path**: enter the rename loop
directly, do NOT re-run adoption lookup.

The rename loop's per-iteration `DuplicateNameError` catch (above) covers the
same TOCTOU window inside the suffix space. One mechanism, used in two
places, no top-level wrapper.

`runNewPathUpdate`'s own `moveDoc` collision path
([DocDao.ts:2065-2073](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L2065-L2073))
is OUT OF SCOPE for this ticket. Adoption found by path means
`existing.parentId === resolvedParentId` (asserted), so `moveDoc` won't fire
on adoption. The pre-existing move-collision case for genuine reparents
remains a 500 → file as a follow-up (see Risks).

### Response shape — additive only

- Adoption: `{ url, docId, jrn, created: false, adopted: true }`
- Rename: `{ url, docId, jrn, created: true, renamedFrom: <original>, renamedTo: <suffixed> }`
- Unchanged on docId-update and clean-create paths

The plugin uses Zod parsing that drops unknown fields safely. Tests using
`toEqual({...})` exact match will break — must be updated to
`objectContaining`.

### Logging

All adopt and rename events log at `warn` (so monitoring can track frequency
— this is the SLO for plugin client-state drift):

- Adoption: `log.warn("JolliMemory new-path adoption: docId=%d title=%s spaceId=%d parentId=%d requestDocId=%s commit=%s — title-matched existing leaf, updating in place", existing.id, title, spaceId, parentId, requestDocId ?? "(none)", commitHash.slice(0,8))`
- Rename: `log.warn("JolliMemory new-path auto-rename: requestedTitle=%s finalTitle=%s spaceId=%d parentId=%d collidedWithDocId=%d", baseTitle, finalTitle, spaceId, parentId, collidedDocId)`
- Clean-create TOCTOU → switching to rename: `log.warn("JolliMemory new-path clean-create collided, switching to rename loop: title=%s spaceId=%d parentId=%d", baseTitle, spaceId, parentId)`
- Rename-loop exhaustion: `log.error` + 500

## Changes

### 1. No new DAO method — reuse `findDocByPath`

Use the existing
[`findDocByPath`](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L351) for
both the initial adoption lookup and rename-loop probing. It already applies
`orgScope()`, filters `deleted_at IS NULL` (load-bearing — DO NOT add
`paranoid` to the model without revisiting), and uses case-insensitive
`LOWER(path) = LOWER(:path)`.

**Signature & call conventions to get right**:

```ts
findDocByPath(spaceId: number, path: string, excludeDocId?: number, transaction?: Transaction): Promise<Array<Doc>>
```

- Returns `Promise<Array<Doc>>` — not a single `Doc | undefined`. Router
  destructures with `const [candidate] = await ...`
- For adoption lookup pass `excludeDocId = undefined` and `transaction = tx`
  as the **fourth** positional arg. Calling `findDocByPath(spaceId, path, tx)`
  would silently pass `tx` as `excludeDocId` — a typing-unsafe foot-gun.

**Inheriting case-insensitive matching is intentional** — JM leaves are
commit-summary / plan / note titles; case-only differences across pushes from
the same user are almost always the same logical file. Adoption merges them;
the gate checks prevent cross-user / cross-source merging.

### 2. Router restructure — [`backend/src/router/PushRouter.ts`](../../jolli/jolli-338/backend/src/router/PushRouter.ts)

Add a router-local helper:

```ts
async function resolveLeafTarget(args): Promise<
  | { kind: "update"; existing: Doc }
  | { kind: "adopt"; existing: Doc }
  | { kind: "create"; title: string; renamedFrom?: string }
>
```

**Imports to add to PushRouter.ts**:

```ts
import {
  DEFAULT_JM_REPO_FOLDER_TITLE,
  type DocDao,
  DuplicateNameError,                  // NEW — for the inline catch
  getScopedDocDao,
  JolliMemoryFolderCollisionError,
} from "../dao/DocDao";
import {
  buildTitlePath,                      // NEW — for path probe
  generateSlug,
  sanitizeTitleForPath,                // NEW — match createDoc pipeline
  stripPathUnsafeChars,                // NEW — match createDoc pipeline
} from "jolli-common/server";
```

Sequence in `handleNewPath` after `resolvePushParent`:

1. `findExistingDoc(docId)` — unchanged, returns `{kind:"update"}` on hit
2. On miss: compute leaf path using the same three-step chain `createDoc` uses
   internally:
   ```ts
   const safeTitle = sanitizeTitleForPath(stripPathUnsafeChars(title));
   const leafPath  = buildTitlePath(parentPath, safeTitle, "document", "text/markdown");
   ```
3. `const [candidate] = await docDao.findDocByPath(spaceId, leafPath, undefined, tx)`
   — generic lookup. Returns an array; we read the first row. Note the
   parameter order: `excludeDocId` is the third arg, `transaction` is the
   fourth. If `candidate` is defined, run gates:
   - **Source-type gate**: `getJolliMemorySource(candidate.source)` — non-JM
     collider (web/agent/sync source) **fails this gate** → route to rename
   - Use existing helper `isOwnedByUser`
   - Apply `docType` discriminator + strict-`repoUrl` check (above)
   - Assert `candidate.parentId === parentId`
   - All pass → `{kind:"adopt", existing:candidate}`
   - Any fail → rename loop (probing with `findDocByPath`), return
     `{kind:"create", title:finalTitle, renamedFrom:baseTitle}`
4. If `candidate` is undefined: `{kind:"create", title:baseTitle}` (current behavior)

Dispatch (all inside the existing `try` block at `handleNewPath` so the
pre-existing `JolliMemoryFolderCollisionError` catch at L825-840 keeps
working for folder collisions):

- `kind === "update" || kind === "adopt"` → call `runNewPathUpdate` with
  `existing` populated (the `kind === "adopt"` flag is held in `handleNewPath`'s
  scope; `runNewPathUpdate` itself stays unchanged). Response shape adds
  `adopted: true` only on the adopt path.
- `kind === "create"` (clean, baseTitle): call `runNewPathCreate` with
  `title = baseTitle`. Wrap this one call in an **inline** `try/catch` for
  `DuplicateNameError`. On catch, enter the rename loop with
  `renamedFrom = baseTitle`. Do NOT re-run adoption lookup — that would loop
  on the same result; the rename loop is the recovery path. The inline
  try/catch sits INSIDE the outer try so `JolliMemoryFolderCollisionError`
  still propagates to the existing 409 handler unaffected.
- `kind === "create"` (renamed from gate failure): directly invoke the
  rename loop helper (`renamedFrom` already set by `resolveLeafTarget`).
- **Rename loop** is a router-local helper that calls `runNewPathCreate` in
  its inner iteration with `title = ${baseTitle} (${N})` — `runNewPathCreate`
  already accepts `title` as a parameter ([PushRouter.ts:994](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L994))
  and regenerates slug/JRN from it. The loop catches `DuplicateNameError`
  per-iteration and advances N. Parent re-resolution inside `runNewPathCreate`
  is idempotent (`ensureJolliMemoryFolder` is `IF NOT EXISTS`-style), so
  re-invoking it across iterations is safe though slightly wasteful — acceptable
  given N ≤ 3 in production.

No top-level dispatch retry; the inline catch on clean-create and the
per-iteration catch in rename are the only TOCTOU mitigations needed.

### 3. Response shape — [`backend/src/router/PushRouter.ts`](../../jolli/jolli-338/backend/src/router/PushRouter.ts)

Update `runNewPathUpdate` response site
([PushRouter.ts:779](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L779)):
- Add `adopted: true` when `kind === "adopt"`; omit on `kind === "update"`

Update `runNewPathCreate` response site
([PushRouter.ts:819-824](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L819-L824)):
- Add `renamedFrom`, `renamedTo` when title was rewritten; omit on clean create

### 4. Test updates — [`backend/src/router/PushRouter.test.ts`](../../jolli/jolli-338/backend/src/router/PushRouter.test.ts)

Suite-level `beforeEach` (new-path describe at L1108): default
`vi.mocked(mockDocDao.findDocByPath).mockResolvedValue([])` (empty array —
matches the real `Promise<Array<Doc>>` signature) so existing tests don't
accidentally hit adoption. Then add focused tests mirroring the
folder-collision pattern at
[L1341-1361](../../jolli/jolli-338/backend/src/router/PushRouter.test.ts#L1341-L1361):

| # | Scenario | Expected |
|---|---|---|
| 1 | No docId, path leaf exists (JM source), all gates pass | 200, `adopted:true`, `created:false`, `updateDoc` called with existing's id |
| 2 | No docId, path hit (JM source), ownership-gate fails | 201, `renamedTo:"X (2)"`, `createDoc` called |
| 3 | No docId, path hit (JM source), docType mismatch | 201, `renamedTo:"X (2)"` |
| 4 | No docId, path hit (JM source), repoUrl mismatch | 201, `renamedTo:"X (2)"` |
| 5 | Bound push, path hit but existing has undefined repoUrl (strict gate) | 201, `renamedTo:"X (2)"` |
| 6 | Stale docId points at different space, path lookup finds match in target space (JM source, gates pass) | 200, `adopted:true` |
| 7 | Path hit AND `"X (2)"` also exists (both JM, gates fail on first) | 201, `renamedTo:"X (3)"` |
| 8 | Push title `"X"`, a soft-deleted leaf with that title exists at the path. `findDocByPath` returns `[]` (DAO-level `deleted_at IS NULL` filter); router can never observe a soft-deleted candidate. | 201, `created:true`, title=`"X"` (no suffix). **Router test mocks `findDocByPath` → `[]` and asserts clean-create succeeds**; the actual `deleted_at` filter belongs to DAO-level tests in `DocDao.test.ts`. |
| 9 | Rename-loop exhaustion (mock 99 collisions) | 500 |
| 10 | Clean-create path hits `DuplicateNameError` (rare TOCTOU, or the dual-device race from Risk #7) → switches to rename loop without re-running adoption lookup | 201, `renamedTo:"X (2)"` |
| 11 | **Path hit is a NON-JM doc (web-UI / agent / sync source, same title)** — source-gate fails | 201, `renamedTo:"X (2)"`, web-created doc untouched |
| 12 | Non-JM doc at `"X"` AND non-JM doc at `"X (2)"` — rename loop walks past both | 201, `renamedTo:"X (3)"`. Verifies rename probe uses generic `findDocByPath` (not source-filtered), so non-JM siblings correctly block the loop |

Existing tests at
[L1239-1315](../../jolli/jolli-338/backend/src/router/PushRouter.test.ts#L1239-L1315)
(fall-through-to-create cases for repoUrl/space/docId mismatch) inherit the
suite-level `findDocByPath.mockResolvedValue([])` default; they continue to
assert `created: true` because the adoption query returns empty.

### 5. Integration test fix — [`backend/src/router/IntegrationRouter.test.ts`](../../jolli/jolli-338/backend/src/router/IntegrationRouter.test.ts)

Lines 223 and 238 use exact-match `expect(response.body).toEqual({...})` on
push responses. Convert to `expect.objectContaining({...})` so additive fields
don't break them.

## Verification

1. **Unit tests** — `nvm use && cd backend && npx vitest run src/router/PushRouter.test.ts src/router/IntegrationRouter.test.ts`. All twelve new tests above pass; the three existing fall-through tests at L1239-1315 still pass with the suite-level `findDocByPath` undefined mock.
2. **Local reproduction of production case** — with a fresh local dev DB:
   - Push a leaf titled `T` via the plugin → 201 create at `docId=N`
   - Manually NULL out the plugin's local cache (or push from a second worktree without prior state) → server sees no docId for `T`
   - Push again with title `T` → expect 200, response `adopted: true`, server log `JolliMemory new-path adoption: docId=N…`
   - Push a different file titled `T` from a different user → expect 201, `renamedTo: "T (2)"`, log `JolliMemory new-path auto-rename…`
3. **Audit log spot-check** — verify the adoption write produces an `update`-action audit event with sane `changes` payload (not megabytes due to content swap; see Risks).

## Risks accepted

1. **Audit / history shape on adoption** — the user's "create" request results
   in an `action: 'update'` audit event and a history row tagged
   `changeType: 'jollimemory'` (same as legit updates). No current downstream
   consumer differentiates by action+source, so this is a latent risk only.
   If a future dashboard treats "JM creates per day" as a metric, adoption
   will appear as updates instead. Flag in commit message.
2. **`runNewPathUpdate` move-arm collision** —
   ([DocDao.ts:2065-2073](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L2065-L2073))
   `moveDoc` can throw `DuplicateNameError` when reparenting an adopted/updated
   leaf across branches collides. Adoption never triggers this (path-based
   lookup ensures `existing.parentId === resolvedParentId`), but legitimate
   docId-based update with branch-rename can. Out of scope here — current
   behavior (500) is unchanged. File a follow-up ticket.
3. **Frontend invisibility of auto-rename** — no surface currently shows
   `renamedTo: "X (2)"` to the user. They will discover the renamed doc only
   on next web visit by browsing the doc tree. Document as known limitation;
   future improvement is a `space_events`-based notification feed.
4. **Audit-changes payload size** — `computeAuditChanges` defaults to all
   tracked fields including `content`. An adoption with new content swaps a
   potentially large `content` field, producing a fat audit row with PII
   encryption cost. Out of scope: this concern applies to ALL JM-leaf updates,
   not just adoption. File as a separate performance ticket if measured.
5. **Case-insensitive path adoption** — `findDocByPath` uses
   `LOWER(path) = LOWER(:path)`. Same user pushing both `"README"` and
   `"readme"` will hit the same row. Because adoption flows through
   `runNewPathUpdate` which writes the **request's** title, the LATEST
   push's case wins (existing case is overwritten). Intentional behavior;
   document in the adoption helper's JSDoc.
6. **Self-heal masks client-state fragility** — this fix accepts that the
   plugin's docId cache is not partitioned by `(origin, tenantId)`
   ([[feedback_jm_push_contract]]). The adoption/rename warn-level logs are
   the SLO: their frequency measures how often clients are in a state the
   server has to clean up. If those warns drop to zero (e.g., a future plugin
   release partitions correctly), the self-heal becomes dead code and can be
   removed.
7. **Same-user dual-device concurrent push does not converge** — if device A
   and device B simultaneously push the same title with no docId, both miss
   the adoption lookup, both attempt clean-create. A wins; B catches
   `DuplicateNameError` and goes directly into the rename loop (the current
   design does NOT re-run adoption lookup after the catch), producing `"X"`
   on A and `"X (2)"` on B. The user must reconcile manually on next web
   visit. Accepted because: (a) per the user's framing, this is not a
   concurrency-driven bug; (b) the scenario is rare (genuinely simultaneous
   dual-device pushes); (c) the alternative (re-run adoption lookup on
   catch) adds branch complexity for an edge case.

## Critical files

- [`backend/src/router/PushRouter.ts`](../../jolli/jolli-338/backend/src/router/PushRouter.ts) — handler restructure, dispatch helper, response shape
- [`backend/src/router/PushRouter.test.ts`](../../jolli/jolli-338/backend/src/router/PushRouter.test.ts) — 12 new tests + suite-level `findDocByPath` default mock + 3 existing fall-through tests at L1239-1315 inherit the suite-level mock (no per-test additions needed beyond the beforeEach)
- [`backend/src/router/IntegrationRouter.test.ts`](../../jolli/jolli-338/backend/src/router/IntegrationRouter.test.ts) — exact-match → objectContaining at L223, L238

No new DAO method needed; reuse `findDocByPath` as-is.

## Existing utilities to reuse

- `findDocByPath` ([DocDao.ts:351](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L351), interface; [DocDao.ts:2389-2403](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L2389-L2403), implementation) — adoption lookup AND rename-loop probe; returns `Promise<Array<Doc>>`; case-insensitive, deletedAt-aware, org-scoped
- `DuplicateNameError` ([DocDao.ts:~355-360](../../jolli/jolli-338/backend/src/dao/DocDao.ts)) — thrown by `createDoc` / `moveDoc` on path collision; needs to be added to PushRouter imports
- `getJolliMemorySource` ([PushRouter.ts:103-112](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L103-L112)) — source-type gate
- `isOwnedByUser` ([PushRouter.ts:115-117](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L115-L117)) — owner gate
- `buildTitlePath` from `jolli-common/server` — leaf-path computation; **add to PushRouter import** (currently only `generateSlug` is imported from this module)
- `sanitizeTitleForPath` from `jolli-common/server` — title sanitization step 2; **add to PushRouter import**
- `stripPathUnsafeChars` from `jolli-common/server` — title sanitization step 1; **add to PushRouter import**
- `generateSlug` from `jolli-common/server` — slug regen on rename (already imported)
- `buildLeafSourceMetadata` ([PushRouter.ts:282-326](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L282-L326)) — sourceMetadata propagation on update
- `runNewPathUpdate`, `runNewPathCreate` — adoption/rename dispatch targets

## Branch

`JOLLI-1453-push-memory-show-DuplicateNameError` (already created, tracking
`origin/main` at `5701c9e8`).

---

## 中文版

### 背景

`POST /push/jollimemory` 在以下三种场景会返回 HTTP 500 (`DuplicateNameError`):

1. **无 docId** — plugin 推送一个标题在 resolved parent 下已存在的文件(跨设备首次推送、重装、清空 workspaceState)。生产日志中 `Leaf-Only Memory Display — Cleanup Visible \`.md\` Files After Amend Rebase` 连续 500 八次。
2. **过期 docId** — plugin 推送 `docId=2071`(来自另一个环境 jolli.ai),进入 `org_flyer.docs`(id 范围 46–49)。`findExistingDoc` 经 `isValidJolliDoc` 拒绝,fall through 到 create-new,`createDoc` 抛 `DuplicateNameError`,通用 catch 落 500。
3. **Web 端同名文档** — 用户通过 web UI(或 agent / sync 等非 JM source)在 JM space 里建了同标题的 doc;plugin 后续推送本地同名文件、无 docId。已有 doc 不是 JM source,但 `createDoc` 的路径唯一性检查不看 source,照样抛 `DuplicateNameError`。

由于 plugin/CLI 源码不可改([[feedback_no_jollimemory_edits]]),修复只能在 server 端做。用户决策:push **必须始终成功**——安全时 adopt 现有 leaf,不安全时自动重命名。strict-contract(410/409)被否决:plugin 改不动的情况下,`404/409/410/500` 对客户端是等价的失败。

根因在 plugin 端:本地 `(file → docId)` 缓存没有按 `(server origin, tenantId)` 分桶,docId 跨环境串号。这次的 server 自愈让 push 对该错误状态有韧性;plugin 是否、何时修正这一缓存策略不在本仓库 scope 内。

### 方案

在 `handleNewPath` 里,binding/space resolve 和 parent 物化之后,插入 **adopt-or-rename** 决策。四种出口:

| 结果 | 触发条件 | 行为 |
|---|---|---|
| **`update`**(不变) | `findExistingDoc(docId)` 命中 | 走原 update 分支 |
| **`adopt`**(新) | docId miss、`findDocByPath` 返回非空、**首行闸门全通过** | 用路径命中的 leaf 当 `existing`,走 update 分支 |
| **`create-renamed`**(新) | docId miss,`findDocByPath` 返回行但闸门失败,或 clean-create 撞 `DuplicateNameError` | 标题循环 `"X (2)"`、`"X (3)"` 直到空槽,然后 create |
| **`create`**(不变) | docId miss、`findDocByPath` 返回 `[]` | 原 create 分支 |

### Lookup vs 闸门 — 关键设计点

**用通用的 `findDocByPath`(不加 source 过滤)**。它的真实签名是:

```ts
findDocByPath(spaceId: number, path: string, excludeDocId?: number, transaction?: Transaction): Promise<Array<Doc>>
```

— **返回数组,不是单个 Doc**。Router 端要 `const [candidate] = await docDao.findDocByPath(spaceId, leafPath, undefined, tx)`,**注意 `tx` 是第四个参数,不是第三个**(第三个是 `excludeDocId`,adoption lookup 不需要,传 `undefined`)。

在单层 catch 设计下,**generic 和 JM-filtered 两种都能正确处理**非 JM collider(clean-create 撞 `DuplicateNameError` 后都会进 rename loop)。choose generic 的两个理由:

1. **能在初次 lookup 就识别非 JM collider**,直接跳过注定失败的 clean-create 走 rename → 少一次 DAO roundtrip + 日志干净(不会出现"created→duplicate"误导对子)
2. **同一个 DAO 方法同时服务 adoption lookup 和 rename probe** — 机制统一,测试简单

JM / owner / binding 等校验全部放到 router 侧的闸门上。

### 闸门(都要通过才 adopt)

1. `!candidate.deletedAt`(`findDocByPath` 已过滤)
2. `getJolliMemorySource(candidate.source)`——**非 JM source 的 collider 闸门失败、走 rename**,绝不静默吞并
3. `isOwnedByUser(candidate.createdBy, createdById)`
4. **docType 一致**:payload 与 candidate 两侧都有 docType 时必须相等;任一侧缺则视为相等(legacy plugin 兼容)
5. **`repoUrl` 严格相等**(比 `isValidJolliDoc` 的 docId 路径更严):
    - Bound push 且 candidate 的 `sourceMetadata.repoUrl` undefined → **拒绝**(防 JOLLI-1335 静默绑定升级)
    - Legacy push 且 candidate 有 `repoUrl` → 拒绝
6. **Parent 一致性断言**:`candidate.parentId === resolvedParentId`(防御 `resolvePushParent` 未来 normalization 变更)

任意闸门失败 → rename 循环。Owner 不符 403 仍只发生在 `findExistingDoc(docId)` 命中路径(adoption 路径的 owner 不符直接 rename,不 403)。

### Rename 循环

触发场景是**客户端状态错位**(plugin 不知道 server 已有同名 doc),不是并发竞争。单个 plugin 推送是串行的,colliding doc 是更早由 web UI / 别的设备 / agent 创建的,所以 rename 循环不需要按高并发设计,直接顺序走后缀空间:

**Title sanitization 必须与 `createDoc` 内部完全一致**,否则 probe path 和 createDoc 实际计算的 path 不匹配,probe 说 "free" 但 createDoc 仍 throw。`createDoc` 用的链是 `stripPathUnsafeChars → sanitizeTitleForPath → buildTitlePath`([DocDao.ts:524-528](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L524-L528))。Router probe 必须复用这套,**不能自己写一个单一 `sanitize(...)`**。

```
const MAX_RENAME_N = 100;
for N in [2..MAX_RENAME_N]:        // N 从 2 到 100,共 99 次尝试
  candidateTitle = `${baseTitle} (${N})`
  cleaned        = stripPathUnsafeChars(candidateTitle)
  safeTitle      = sanitizeTitleForPath(cleaned)
  probePath      = buildTitlePath(parentPath, safeTitle, "document", "text/markdown")
  const [hit]    = await docDao.findDocByPath(spaceId, probePath, undefined, tx)
  if hit is undefined:
    attempt runNewPathCreate({ title: candidateTitle, ... })  // 内部会重生 slug/JRN
    on DuplicateNameError(罕见 TOCTOU): continue
    else: 成功,返回 { title: candidateTitle, doc }
// 循环退出仍未成功
log.error + 500
```

probe **必须**用通用 `findDocByPath`,这样非 JM 兄弟(web 创建的 `"X (2)"`)也会让循环继续到 `"X (3)"`,而不是被静默覆盖。

后缀顺序(非随机)是刻意为之 — doc tree 里看到 `X`、`X (2)`、`X (3)` 单调连续,比 `X`、`X (47)`、`X (3)` 那种跳号更易理解。罕见的 probe-then-create TOCTOU 由 per-iteration catch 兜底,不需要随机散开。

slug 必须每次从新标题重新生成——`runNewPathCreate` 当前传的 slug 会绕过 `createDoc` 内部的 `generateUniqueSlug` 自唯一化。

### TOCTOU 窗口 — clean-create 一处 catch,无 dispatch 重试

这**不是**并发 racer 问题。单 plugin 推送是串行的,撞名的 doc 来自更早的动作(web、另一台设备、agent)。所以**不需要** dispatch 顶层重试。

唯一需要兜的窗口:adoption lookup 返回 undefined 后,`createDoc` 仍抛 `DuplicateNameError`(lookup 与 create 之间的 ms 级写入,极罕见)。处理:**clean-create 一处 catch**,**直接跳进 rename 循环**,**不重跑 adoption lookup**(重跑会陷入对同一结果的循环;rename 循环本身就是恢复路径)。

Rename 循环里 probe-then-create 之间的 TOCTOU 由循环的 per-iteration catch 同样覆盖。**同一种机制,用在两处,没有顶层 wrapper**。

`runNewPathUpdate` 自己的 `moveDoc` 冲突(跨分支重 parent 时撞名)**不在本 ticket 范围**——adoption 路径用 path 查询,意味着 `existing.parentId === resolvedParentId`,`moveDoc` 不会触发。原有的真实 reparent 撞名 500 行为不变,follow-up ticket 处理。

### Response 形状(纯附加)

- Adoption: `{ url, docId, jrn, created: false, adopted: true }`
- Rename: `{ url, docId, jrn, created: true, renamedFrom, renamedTo }`
- docId-update 和干净 create 路径不变

`toEqual({...})` 精确匹配的测试会破——`IntegrationRouter.test.ts:223, 238` 必须改成 `objectContaining`。

### 日志(全 warn 级,便于监控)

- Adoption: `JolliMemory new-path adoption: docId=%d title=%s spaceId=%d parentId=%d requestDocId=%s commit=%s`
- Rename: `JolliMemory new-path auto-rename: requestedTitle=%s finalTitle=%s spaceId=%d parentId=%d collidedWithDocId=%d`
- Clean-create 撞 TOCTOU 后转 rename: `JolliMemory new-path clean-create collided, switching to rename loop: title=%s spaceId=%d parentId=%d`
- Rename 循环耗尽: `log.error` + 500

### 修改清单

1. **不新增 DAO 方法**——复用 [`findDocByPath`](../../jolli/jolli-338/backend/src/dao/DocDao.ts#L351)。它已经 org-scope、过滤 `deletedAt IS NULL`、case-insensitive `LOWER(path)`。**注意**:返回 `Promise<Array<Doc>>` 不是单个 Doc;router 端 `const [candidate] = await ...`;`tx` 是第 4 个参数,第 3 个是 `excludeDocId`(adoption lookup 传 `undefined`)。需要在 `PushRouter.ts` 新增 import:`DuplicateNameError`(from `../dao/DocDao`)、`buildTitlePath` / `sanitizeTitleForPath` / `stripPathUnsafeChars`(from `jolli-common/server`)。
2. **Router 重构**——`handleNewPath` 里加 `resolveLeafTarget` helper,返回 `{kind: 'update' | 'adopt' | 'create', existing?, title?, renamedFrom?}`。dispatch 全部放在**原有 try 块内**(让原有 `JolliMemoryFolderCollisionError` 的 409 catch 继续生效):
   - `update`/`adopt` → 调 `runNewPathUpdate`,`runNewPathUpdate` 本身**不改**;只是在响应组装时按 `kind === 'adopt'` 决定是否加 `adopted: true`
   - `create`(clean):**内嵌** try/catch 包住 `runNewPathCreate` 的调用,捕到 `DuplicateNameError` 就进 rename loop(**不**重跑 adoption lookup)。这个内嵌 try 在外层 try 之内,所以 `JolliMemoryFolderCollisionError` 仍能正常冒泡到外层 409 handler
   - `create`(renamed-from-gate):直接进 rename loop helper(`renamedFrom` 已经在 `resolveLeafTarget` 里设好)
   - Rename loop 是 router-local helper,每次迭代调 `runNewPathCreate({ title: \`${baseTitle} (${N})\`, ... })`。`runNewPathCreate` 已接收 `title` 参数([PushRouter.ts:994](../../jolli/jolli-338/backend/src/router/PushRouter.ts#L994)),内部从 title 重新生成 slug/JRN。parent 重解析(`ensureJolliMemoryFolder`)是 idempotent 的,跨迭代重调安全(只是浪费一点 — 反正生产 N ≤ 3)。
3. **Response 形状**——在 update 响应加 `adopted: true`(只在 `kind === 'adopt'` 时),create 响应加 `renamedFrom` / `renamedTo`(只在重命名时)。
4. **测试更新**——12 个新测试(对应 12 种场景);现有 fall-through 测试通过 suite 级 `findDocByPath.mockResolvedValue([])`(注意是 `[]`,不是 `undefined`,匹配真实签名 `Promise<Array<Doc>>`)继承默认 mock。test #8 (soft-deleted) 在 router 层 mock `findDocByPath → []` 验证 clean-create 成功;`deleted_at` 过滤本身放到 DAO 层测试。
5. **集成测试修复**——`IntegrationRouter.test.ts:223, 238` 改用 `objectContaining`。

### 验证

1. **单元测试** — `nvm use && cd backend && npx vitest run src/router/PushRouter.test.ts src/router/IntegrationRouter.test.ts`。12 个新测试通过、原 fall-through 测试通过。
2. **本地复现产线场景** — 新 dev DB:
   - plugin 推送标题为 `T` 的 leaf → 201 create at `docId=N`
   - 清空 plugin 本地缓存(或换 worktree)→ 服务端看不到 docId
   - 再推同标题 `T` → 期望 200、`adopted: true`、日志有 `JolliMemory new-path adoption`
   - 用另一个用户推同标题 `T` → 期望 201、`renamedTo: "T (2)"`、日志有 `JolliMemory new-path auto-rename`
3. **审计日志抽查** — adoption 写入产生 `action: 'update'` 审计事件,changes payload 合理。

### 接受的风险

1. **adoption 在审计日志里是 `update`、不是 `create`** — 用户视角是"新建",但事件是"更新"。当前无下游消费者按 action+source 分类 JM doc,延迟风险。commit 信息里标注。
2. **`runNewPathUpdate` 的 move-arm 撞名** — adoption 路径不会触发(path-based 查询保证 parentId 一致);docId 路径下的 branch rename 仍可能 500,follow-up ticket。
3. **前端无重命名提示** — 用户下次访问 web 才会发现 `"X (2)"` 的"幽灵 doc"。文档已知限制,follow-up 用 `space_events` feed 提示。
4. **`computeAuditChanges` 在大 content swap 时膨胀** — 所有 JM leaf update 都有此问题,不止 adoption。性能 ticket 单独评估。
5. **path 大小写不敏感** — `findDocByPath` 用 `LOWER(path) = LOWER(:path)`。同用户推 `"README"` 和 `"readme"` 会命中同一行。adoption 走 `runNewPathUpdate`、写**请求**的 title,所以**最新一次推送的大小写胜出**(现有的会被覆盖)。adoption helper 的 JSDoc 写清楚。
6. **自愈代码掩盖了 plugin 端的状态分桶问题** — adoption/rename 的 warn 频率是 SLO,衡量客户端处于"需要 server 清理"状态的频率。如果 plugin 后续按 `(origin, tenantId)` 分桶 docId、warn 清零,这段自愈代码可作为 dead code 移除。
7. **同用户双设备并发推同标题不会收敛** — device A 和 B 几乎同时推同标题、都无 docId,两边 adoption lookup 都 miss、都进 clean-create。A 赢,B 拿 `DuplicateNameError` 后直接进 rename loop(当前设计**不**在 catch 后重跑 adoption lookup),最终 A 上是 `"X"`、B 上是 `"X (2)"`。用户下次访问 web 时需手动合并。接受的理由:(a) 用户表态"这不是并发问题";(b) 真·双设备同时推送罕见;(c) 替代方案(catch 后重跑 adoption)给一个 edge case 加了分支复杂度。