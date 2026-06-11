---
commitHash: 6dd55bfda4a87205afef3811c35d8757675d3381
branch: JOLLI-1316-device-to-device-sync-memory-bank
author: foster.han
date: 2026-05-22T10:04:17.000Z
type: commit
commitType: commit
filesChanged: 4
insertions: 22
deletions: 1
---
# Part of JOLLI-1316: Fix test mocks and add generatePersonalSpaceSlug tests

- **Commit:** `6dd55bfda4a87205afef3811c35d8757675d3381`
- **Branch:** `JOLLI-1316-device-to-device-sync-memory-bank`
- **Author:** foster.han
- **Date:** May 22, 2026 at 6:04 PM
- **Duration:** 1 day
- **Changes:** 4 files changed, +22 insertions, −1 deletions
- **Conversations:** 4 turns

---

## Summaries (4)

### 01 · Fix broken fetch mock missing JSON method in vault lock status test `bugfix`

**⚡ Why This Change**

A test checking that the vault lock status endpoint throws a meaningful error on failure was crashing with "response.json is not a function" instead of the expected "Internal Server Error" message.

**💡 Decisions Behind the Code**

The fix adds a minimal `json` stub returning an empty object rather than a realistic error payload. This keeps the test focused on the fallback-to-statusText path: an empty body forces the error handler to use `statusText` ("Internal Server Error"), which is exactly the behavior the test is asserting. Returning a realistic structured error body would have changed which code path was exercised and made the test verify the wrong thing.

**✅ What Was Implemented**

Added `status: 500` and `json: async () => ({})` to the mock fetch response in `SpaceClient.test.ts`. The error-handling path calls `response.json()` to attempt parsing a structured error body before falling back to `statusText`, so the bare mock without a `json` method caused an unhandled crash before the expected error message could be produced.

**📁 FILES**
- `common/src/core/SpaceClient.test.ts`

### 02 · Add missing cache method to test mocks causing TypeScript compile errors `bugfix`

**⚡ Why This Change**

A new method was added to the cache client interface but the existing test mocks were not updated, causing TypeScript to reject compilation of the test file with four separate "property missing" errors.

**💡 Decisions Behind the Code**

The mock returns `true` (indicating no pending create was found) as the default stub value. This is the non-blocking path that lets the surrounding test logic proceed normally, keeping each test focused on its own assertion rather than on the behavior of the new cache method.

**✅ What Was Implemented**

Added `rpushIfNoPendingCreate: vi.fn().mockResolvedValue(true)` to four separate mock cache client objects in `UserPreferenceDao.test.ts`. Each mock was a standalone object literal typed as the full cache client interface, so all four needed the new method independently.

**📁 FILES**
- `backend/src/dao/UserPreferenceDao.test.ts`

### 03 · Fix import of read-only space error class from wrong module `bugfix`

**⚡ Why This Change**

A test file was importing an error class directly from a provider module that only re-exported it internally, causing a TypeScript error because the class was not part of that module's public exports.

**💡 Decisions Behind the Code**

Importing from the canonical declaration module rather than a consumer of that module is the correct approach: it avoids fragile transitive imports that break whenever the intermediate module's internal structure changes, and it makes the dependency relationship explicit in the test file.

**✅ What Was Implemented**

Changed the import of `ReadOnlyGitBackedSpaceError` in `GitSpaceContentProvider.test.ts` to come from `./SpaceContentErrors`, which is the module where the class is actually declared. The provider module imports it from there itself, so the test now references the canonical source directly.

**📁 FILES**
- `backend/src/services/space-content/GitSpaceContentProvider.test.ts`

### 04 · Add test coverage for personal space slug generation `test`

**⚡ Why This Change**

The function that generates slugs for personal spaces had no test coverage, leaving its format contract (prefix, length, and character set) unverified and vulnerable to silent regressions.

**💡 Decisions Behind the Code**

The test pins the lowercase-alphanumeric character class as an explicit regression guard rather than treating it as an implementation detail. Personal space slugs flow into GitHub repository names, which have strict character requirements, so a silent change to the character set would cause downstream failures that would be hard to trace back to the slug generator. Making this constraint visible in the test surface documents the contract and catches breakage at the source.

**✅ What Was Implemented**

Added a new test block in `SlugUtils.test.ts` for `generatePersonalSpaceSlug`. The test imports `CROSS_TENANT_SLUG_SUFFIX_LENGTH` and `generatePersonalSpaceSlug` and asserts three properties: the slug starts with the `personal-space-` prefix, the suffix is exactly the expected length, and the suffix contains only lowercase alphanumeric characters. The character-class assertion is explicitly documented as a regression guard for the GitHub repository name requirement downstream.

**📁 FILES**
- `common/src/util/SlugUtils.test.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:06 PM*