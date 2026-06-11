---
type: plan
slug: vectorized-growing-rose-4f172e57
---

# Fix version-history restore + change diff semantics

## Context

Two problems reported in the article **Version History** rail panel
([HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx)):

1. **Restore is a silent no-op.** Clicking *Restore* toasts "Version restored
   successfully" but the editor shows no change. Root cause: `handleConfirmRestore`
   updates the zustand store and calls `store.saveNow` (which *does* persist via
   `docClient.updateDoc`), but the **visible editor** ([ArticleEditorPane.tsx](frontend/src/ui/ArticleEditorPane.tsx))
   is fed by `ArticleDraft`'s local `editingArticle` state and only re-renders when
   `brainResetKey` is bumped via `syncStoreFromDoc`. Nothing tells the pane to
   reload, so it keeps showing stale content — and the stale on-screen content can
   then be re-saved by autosave, undoing the restore. The existing
   `VersionHistoryContext.onVersionRestored` refresh hook is dead code (its provider
   is never rendered; only the unused `VersionHistoryDialog` consumes it).

2. **Diff shows the wrong comparison.** Clicking a version diffs
   *that version vs the current/latest doc* (`getDiffContent` / `getDiffTitle` in
   HistoryPanel diff `docSnapshot.content` against `currentDocRef.content`). The
   user wants each entry to show **this version vs the previous version** — the change that version
   introduced, like a single git commit / PR diff.

Scope confirmed with user: restore applies to **DB-backed articles + git-backing
spaces**; the diff-semantics change applies uniformly (the git-space path is shared
with personal vault, which gets it for free).

**Validated assumptions (load-bearing):**
- `DocHistory.docSnapshot` is the content **at** that version, not the pre-save
  content: [DocRouter.ts:936](backend/src/router/DocRouter.ts#L936)
  `getOrCreateDocHistory` stores `compressDocSnapshot(saved)` with `version: newVersion`.
  So `diff(previous.docSnapshot, this.docSnapshot)` = exactly what that version
  introduced, and equals the diff between two adjacent rows in the history list.
  Restore-to-version already relies on the same semantic.
- No live restore mechanism to reuse: `jolli:restore-version-request/result` is
  referenced only by the dead `VersionHistoryDialog` (no listener anywhere), so a
  dedicated reload event is correct rather than reuse.

Branch: `fix-history-and-diff-issue` (already created). Commits need a Linear
ticket number — will confirm before committing.

---

## Part A — Fix restore (reload the editor in place)

Reuse the in-place reload pattern `ArticleEditorPane` already uses for
changeset-apply: `syncStoreFromDoc` ([ArticleEditorPane.tsx:93](frontend/src/ui/ArticleEditorPane.tsx#L93))
resets the store, re-hydrates content, and bumps `brainResetKey` to remount the
editor.

1. **[DocHistoryEvents.ts](frontend/src/util/DocHistoryEvents.ts)** — add a new
   event `DOC_VERSION_RESTORED_EVENT = "jolli:doc-version-restored"` with detail
   `{ jrn: string }`, plus a `dispatchDocVersionRestored(jrn)` helper and a small
   `isDocVersionRestoredEventForJrn(event, jrn)` guard (mirror the existing
   `isDocHistoryChangedEventForDoc` style).

2. **[ArticleEditorPane.tsx](frontend/src/ui/ArticleEditorPane.tsx)** — extract the
   body of `handleChangesetApplyReload` (lines ~317-347) into a reusable
   `reloadDocInPlace(jrn)` (findDoc → `syncStoreFromDoc` → `dispatchDocHistoryChanged`
   → `onArticleReloaded?.`); have `handleChangesetApplyReload` call it. Add a
   `useEffect` that listens for `DOC_VERSION_RESTORED_EVENT` and, when the event jrn
   matches the current store doc's jrn, calls `reloadDocInPlace(jrn)`. Because
   `syncStoreFromDoc` calls `store.reset()` (→ `editorActivated=false`), this also
   closes the autosave-overwrite race.

3. **[HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx)** `handleConfirmRestore`
   — after `await store.saveNow(...)` succeeds (alongside the existing
   `jolli:doc-renamed` dispatch), dispatch `DOC_VERSION_RESTORED_EVENT` with
   `store.doc.jrn`. Keep `saveNow({ content: contentToSave, ... })` as the persist
   step (works for both DB-backed and git-backing). The pre-save
   `updateBrain/updateArticle` calls become redundant once the reload re-hydrates
   from the saved doc — simplify by removing them (the reload is the source of
   truth); keep `setEditorActivated(true)` removal too. Verify against existing
   HistoryPanel tests and adjust expectations.

---

## Part B — Diff = this version vs the previous version

The diff is computed frontend-side, so the backend must surface the **previous
version's content** in the detail response.

### Backend

4. **[DocHistoryDao.ts](backend/src/dao/DocHistoryDao.ts)** — add
   `getPreviousDocHistory(docId, version)` to the interface + impl:
   `findOne({ where: { docId, version: { [Op.lt]: version }, ...orgScope() },
   order: [["version","DESC"]] })`. Import `Op` from sequelize.

5. **[DocHistoryRouter.ts](backend/src/router/DocHistoryRouter.ts)**
   - Extend `DocHistoryDetailResponse` with `previousSnapshot?: Doc`.
   - **DB-backed `/:id` handler**: after loading `history`, call
     `getPreviousDocHistory(history.docId, history.version)`; if present, decompress
     and attach as `previousSnapshot`. Omit when none (oldest version).
   - **Git-space `handleGitSpaceDetailByReader`**: after reading content at
     `resolved`, fetch the prior commit that touched the file via
     `reader.listCommits(rowPath, { before: resolved, limit: 1 })` (the `before`
     cursor already walks `<sha>^` and older — confirmed in
     [GitBackingMirror.ts:1166](backend/src/util/GitBackingMirror.ts#L1166)). If a
     prior commit exists, `readFileAtCommit(rowPath, prevSha)` (catch → file was
     added in this commit → omit) and attach as `previousSnapshot` (same Doc shape
     as `docSnapshot`).

### Frontend

6. **[VersionHistoryTypes.ts](frontend/src/components/version-history/VersionHistoryTypes.ts)**
   — add `previousSnapshot?: DocSnapshot` to `DocHistoryDetailResponse`.

7. **[HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx)**
   - `getDiffContent()`: diff `previousSnapshot?.content ?? ""` (old) against
     `docSnapshot.content` (new). When there's no previous (oldest version), the
     whole doc shows as added.
   - `getDiffTitle()`: render `Previous Version Title → This Version Title` (localized labels);
     when no previous, label the left side as the initial/empty version.
   - Remove the now-unused `currentDocRef` + the `docResponse` fetch in
     `handleVersionClick` (the prefetch effect still sets `currentDocVersion` /
     `currentReferVersion` for the list badges — keep that, just drop the
     `currentDocRef.current = …` assignment). Drop the git-space `isGitSpaceDetail`
     branching in the two diff helpers since previous/this labels are now uniform.

8. **[HistoryPanel.content.ts](frontend/src/ui/rail/HistoryPanel.content.ts)** — add
   i18n keys for the diff labels (e.g. `diffPreviousLabel`, `diffThisLabel`,
   `diffInitialLabel`) with en + es.

---

---

## Part C — Restore the "Current" badge for git-space history

In [VersionHistoryItem.tsx:58-60](frontend/src/components/version-history/VersionHistoryItem.tsx#L58-L60)
the "Current" ribbon is suppressed for git-space items (`isVaultItem` forces
`isLatestVersion`/`isCurrentVersion` false) because they carry a commit SHA, not a
version integer — so a git-backing/vault history never marks which row is current.
The file's **newest commit** (HEAD) is the current version, and the list is returned
newest-first.

9. **[DocHistoryRouter.ts](backend/src/router/DocHistoryRouter.ts)**
   `listGitSpaceHistoryByReader` — mark the newest commit as current: when
   `params.page === 1` and there is ≥1 item, set `items[0].isCurrent = true` (on
   later pages the HEAD commit isn't present, so nothing is marked — correct). Add
   `isCurrent?: boolean` to the returned item shape.

10. **[VersionHistoryTypes.ts](frontend/src/components/version-history/VersionHistoryTypes.ts)**
    — add `isCurrent?: boolean` to `DocHistorySummary`.

11. **[VersionHistoryItem.tsx](frontend/src/components/version-history/VersionHistoryItem.tsx)**
    — derive `isLatestVersion = isVaultItem ? item.isCurrent === true : item.version
    === currentDocVersion`. The existing ribbon / primary-circle styling / non-clickable
    behavior then apply to the current git item too (matches DB-backed: the current
    version isn't clickable). Keep the short-SHA circle label for vault items; key the
    current-badge `data-testid` off `item.sha ?? item.version` to avoid `…-0` collisions.

(Decision: the current/newest version stays non-clickable, consistent with DB-backed.
Even though the new diff semantics would make its diff meaningful, leaving it
non-clickable matches existing behavior and the user's report is specifically about
the missing label.)

## Tests (write, do not run — user runs verification per their workflow)

- `DocHistoryDao` test: `getPreviousDocHistory` returns the next-lower version and
  `undefined` for the oldest.
- `DocHistoryRouter` tests: detail returns `previousSnapshot` for a mid-history
  version (DB + git-space), and omits it for the oldest / first commit.
- `HistoryPanel.test.tsx`: diff now uses previous-vs-this; restore dispatches
  `DOC_VERSION_RESTORED_EVENT`.
- `VersionHistoryItem.test.tsx`: a git-space item with `isCurrent: true` renders the
  Current ribbon and is non-clickable; without it, no ribbon.
- `DocHistoryRouter` git-space list test: page 1 marks the newest commit
  `isCurrent`, page 2 marks none.
- `ArticleEditorPane.test.tsx`: `DOC_VERSION_RESTORED_EVENT` for the current jrn
  triggers `reloadDocInPlace` (findDoc + remount); ignored for a non-matching jrn.
- `DocHistoryEvents` test: new dispatch/guard helpers.

## Verification

Per the user's workflow, **I will not run `npm run all` or its sub-commands** — the
user verifies. Manual end-to-end check:
1. Open an article with several versions; click an older version → diff shows only
   what changed *in that version* (vs its predecessor), not vs latest.
2. Click *Restore* → toast succeeds **and** the editor visibly updates to the
   restored content; reload the page → content persists.
3. Repeat for a git-backing space article.