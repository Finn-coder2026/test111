---
commitHash: 9b01ff8e42e83e2572b0dbcc7a3ecadb44b1d9d5
branch: JOLLI-1576-unify-backend-git-cli
author: foster.han
date: 2026-06-01T07:14:06.000Z
type: commit
commitType: amend
---
# Part of JOLLI-1576: Refactor git CLI into GitExec, GitRepo, and GitClone modules

- **Commit:** `9b01ff8e42e83e2572b0dbcc7a3ecadb44b1d9d5`
- **Branch:** `JOLLI-1576-unify-backend-git-cli`
- **Author:** foster.han
- **Date:** June 2, 2026 at 10:23 AM
- **Duration:** 1 day
- **Changes:** 27 files changed, +1502 insertions, −1231 deletions
- **Conversations:** 22 turns

---

## Plans & Notes

- Refactor: unify backend git-CLI wrapping & cut GitHub API calls

## Quick recap

The developer undertook a substantial refactoring of all git interactions in the backend, motivated by three goals: reducing GitHub API rate-limit exposure, eliminating duplicated git command wrappers scattered across many files, and aligning with mainstream best practices. The work was organized into three phases. The first phase introduced a new low-level execution module and rewired the private repository indexing path to use an authenticated local clone instead of making one REST call per file — cutting what had been a variable number of API calls down to zero for bulk reads. The second phase migrated the persistent vault mirror module onto the same shared execution layer, including its write path for committing and pushing changes. The third phase extracted all git read operations (file listing, file reading, commit history, diffs, ref resolution) into a single shared repository-operations module, eliminating duplicated parsing logic across the codebase and fixing a latent bug where files with non-ASCII characters in their names were silently dropped on the public clone path. The work concluded with renaming the ephemeral clone lifecycle module to better reflect its actual scope after the refactor.

This commit completed the linting and formatting cleanup that followed a refactor splitting the git command-line interface into three separate modules. After the refactor introduced new import orderings across roughly twenty files, the linter flagged both import-sort violations and code-style issues that needed mechanical correction. Two rounds of fixes were required: the first pass resolved the bulk of the import ordering and formatting problems, while the second pass caught additional issues that surfaced afterward, including a rule requiring loop bodies to always use braces and further formatting violations in files not caught initially. All changes were applied as direct source edits rather than running the auto-formatter, since the developer handles verification independently.

---

## Summaries (5)

### 01 · Eliminate per-file GitHub API calls during private repository indexing `performance`

**⚡ Why This Change**

Indexing a private git-backed space was making one GitHub REST API call per markdown file to fetch blob content, causing rate-limit problems at scale and slowing down reindexing operations.

**💡 Decisions Behind the Code**

- **Blobful clone over blobless for private repos**: The public clone path uses a blobless filter, which lazily fetches file contents on demand over the smart protocol. For private repositories this would require the server to re-authenticate each lazy fetch, which is not supported by the credential injection approach used. A full blobful clone at depth 1 was chosen instead — it costs more bandwidth upfront but makes all subsequent reads purely local with authentication needed only once.
- **Authenticated ls-remote for SHA resolution instead of stderr parsing**: An earlier design considered detecting missing branches by matching clone error output against known strings, but this approach is fragile across git versions and locales. Using an authenticated ls-remote call first gives a clean, version-stable signal for branch existence and yields the commit SHA in one step, at the cost of one additional network round-trip before cloning.
- **Keeping single-file and change-detection paths on REST**: The rate-limit problem was specific to bulk reindexing, where N files meant N API calls. For single-file reads and polling for changes, a REST call is faster and cheaper than cloning the repository. Mixing the two approaches at a well-defined boundary avoids over-engineering while capturing the meaningful win.

**✅ What Was Implemented**

- The private repository read path in the space indexer was rewritten to perform an authenticated shallow clone of the full working tree, then read all files locally. The authentication token is injected as an HTTP extra-header at clone time and never written to disk, mirroring the approach already used by the vault mirror module. Because the clone fetches all blobs upfront (rather than using a blobless filter), subsequent local reads require no further network calls.
- The commit SHA previously obtained via a REST branches endpoint is now resolved through an authenticated `ls-remote` call over the git smart protocol, which also provides clean branch-existence detection without parsing error output. The public path already used this approach; the private path now matches it.
- The single-file read path and change-detection path were deliberately left on REST, since cloning an entire repository to read one file would be strictly worse in both latency and bandwidth.

**📋 Future Enhancements**

- Authenticated partial clone (using a credential helper so lazy fetches can authenticate) as a future escape hatch for large monorepos where a docs subtree is small relative to the full working tree — the current blobful approach pulls everything.

**📁 FILES**
- `backend/src/services/GitSpaceIndexer.ts`
- `backend/src/util/PublicGitHubApi.ts`

### 02 · Unify all git command execution behind a single shared low-level module `refactor`

**⚡ Why This Change**

Git command invocations were duplicated across five or more separate files, each reimplementing process spawning, timeout handling, buffer limits, credential suppression, and token injection independently. This made security hardening inconsistent and changes difficult to apply uniformly.

**💡 Decisions Behind the Code**

- **Custom wrapper over an off-the-shelf git library**: A popular third-party git library was explicitly evaluated and rejected. The most valuable parts of the existing wrappers — credential suppression, token injection without touching disk, option-injection prevention — are security concerns that the library does not address, meaning a custom wrapper layer would still be required on top of it. Adding the library would introduce bundle size costs (a hard constraint for the published plugin package), supply-chain surface, and a black-box abstraction layer, while solving only the output-parsing portion of the problem.
- **Separating execution, operations, and lifecycle into distinct modules**: Merging the ephemeral clone cache and the persistent vault mirror into one file was considered and rejected. The two modules share only the act of invoking git — their concurrency models (in-process map vs. cross-replica Redis locks), storage strategies (temporary directories vs. persistent bare mirrors), and write capabilities (read-only vs. full commit/push pipeline) are entirely different. Keeping them separate preserves cohesion and prevents unrelated concerns from coupling.
- **GitRepo handle does not own its directory's lifecycle**: The operations module takes a directory path and provides methods against it, but has no knowledge of how that directory was created or when it will be cleaned up. This allows both the ephemeral clone cache (which manages temporary directories) and the vault mirror (which manages persistent bare repos with Redis locks) to use the same operations layer without either owning the other's lifecycle logic.

**✅ What Was Implemented**

- A new execution module was created as the single home for all git process invocation: it handles environment setup (suppressing credential prompts, inheriting safe process environment), authenticated header injection via git's config mechanism (never touching the filesystem), configurable timeouts and output buffer limits, and ref/path argument validation to prevent option injection attacks. All other modules now delegate to this layer rather than calling the system directly.
- A new repository-operations module was created on top of the execution layer, providing a handle-based API for all read operations against a local git directory: recursive and non-recursive file listing, file content reads (text and binary), commit log, diff, ref resolution, blob SHA lookup, and commit metadata. Both the ephemeral clone path and the persistent mirror path now delegate their read operations to this shared module, eliminating duplicated output-parsing logic.
- The two previously separate ref validation implementations (one permissive, one stricter) were merged into a single canonical validator in the execution module, with the stricter rules winning. A path argument validator was added alongside it.

**📁 FILES**
- `backend/src/util/GitExec.ts`
- `backend/src/util/GitRepo.ts`
- `backend/src/util/PublicGitClone.ts`
- `backend/src/util/JolliVaultGitMirror.ts`

### 03 · Fix silent data loss for files with non-ASCII characters in their names `bugfix`

**⚡ Why This Change**

Files whose paths contained non-ASCII characters (such as Chinese or Japanese filenames) were being silently dropped when listing repository contents through the public clone path, while the vault mirror path handled them correctly.

**💡 Decisions Behind the Code**

- **Fixed as a side effect of consolidation, not as a targeted patch**: The bug existed because the same operation was implemented twice with slightly different flags. Rather than patching the missing flag in the clone path independently, the fix arrived naturally when both implementations were merged into a single shared module — ensuring the correct behavior is now the only behavior, with no risk of the two paths diverging again.

**✅ What Was Implemented**

The file listing implementation in the ephemeral clone path was missing a git configuration flag that disables octal-escape quoting of non-ASCII path characters. The vault mirror path had this flag but the clone path did not, causing the two implementations to behave differently for the same input. Consolidating both into the shared repository-operations module meant the flag is now applied consistently in one place, fixing the silent drop on the clone path as a side effect of the deduplication work.

**📁 FILES**
- `backend/src/util/GitRepo.ts`

### 04 · Rename ephemeral clone module to reflect its actual scope `refactor`

**⚡ Why This Change**

After the refactor, the module responsible for managing temporary repository clones still had a name suggesting it only handled public repositories, even though it had been extended to support authenticated private clones as well.

**💡 Decisions Behind the Code**

- **Rename only, no behavioral change**: The rename was kept strictly mechanical — no logic was moved or altered — to make the change easy to review and to avoid conflating a cosmetic improvement with a functional one. The internal class name was left as-is because it describes the caching strategy (which did not change) rather than the authentication capability (which did).

**✅ What Was Implemented**

The module was renamed from its original name to one reflecting its true role as a lifecycle manager for short-lived clones, with all twenty-two referencing files updated accordingly. The public class name inside the module was preserved unchanged since it accurately describes the caching behavior rather than the authentication scope.

**📁 FILES**
- `backend/src/util/GitClone.ts`

### 05 · Fix linter and formatter violations after git module refactor `tech-debt`

**⚡ Why This Change**

After splitting the git CLI into separate modules, the linter reported a large batch of import-ordering violations, code-style warnings, and formatter disagreements across many files. These needed to be resolved before the branch could be merged.

**💡 Decisions Behind the Code**

- **Direct source edits over running the auto-formatter**: The fixes were applied by hand rather than invoking Biome's auto-fix command. This was an explicit workflow choice by the developer, who handles lint and build verification independently after the AI applies changes, keeping the AI's role limited to targeted edits rather than broad tool invocations that could have unintended side effects.
- **Two-pass fix approach**: The second session's violations were not caught in the first pass because some files were not included in the initial lint output. Rather than attempting a speculative sweep of the whole codebase upfront, fixes were applied reactively as each lint run surfaced new files. This kept each change set small and auditable at the cost of requiring a second round trip.

**✅ What Was Implemented**

- Import ordering was corrected across approximately eighteen files in the repo-tool adapters, agent handler, and git service layers. In every case the new git clone module needed to sort ahead of utility modules like the logger and GitHub app utilities, matching Biome's alphabetical grouping rules.
- Two formatter violations were fixed by expanding inline constructs into multi-line form: a long inline type definition in the git executor test file, and a chained async assertion call in the git space indexer test file that Biome expected to be broken across lines.
- A `forEach` usage in the git executor test helper was converted to `for...of` loops per the linter's complexity rule, and a follow-up violation requiring braces around the loop bodies was then also corrected.

**📁 FILES**
- `backend/src/util/GitExec.test.ts`
- `backend/src/util/GitRepo.test.ts`
- `backend/src/util/JolliVaultGitMirror.ts`
- `backend/src/services/GitSpaceIndexer.ts`
- `backend/src/services/GitSpaceIndexerRepoReader.test.ts`

---

*Generated by Jolli Memory · June 2, 2026 at 1:06 PM*