---
commitHash: 8860f9f18f283e5960c6386879a0bd847ac7a6c8
branch: add-prompt-template-v3
author: foster.han
date: 2026-06-02T02:27:10.000Z
type: commit
commitType: amend
---
# Closes JOLLI-1632. Add v0.99.2 prompt template patch with updated prompt versions

- **Commit:** `8860f9f18f283e5960c6386879a0bd847ac7a6c8`
- **Branch:** `add-prompt-template-v3`
- **Author:** foster.han
- **Date:** June 2, 2026 at 10:33 AM
- **Duration:** 1 day
- **Changes:** 2 files changed, +120 insertions, −1 deletions
- **Conversations:** 3 turns

---

## Quick recap

This commit introduced a new prompt template patch file for version 0.99.2 of the Jolli CLI, bundling updated versions of five core prompt actions: commit message generation, end-to-end test scenario generation, plan progress evaluation, quick recap writing, and squash consolidation. Several of these prompts received version bumps alongside substantive rule additions — most notably the end-to-end test prompt, which gained scenario count caps and more explicit filtering rules, and the squash consolidation prompt, which added ordering guarantees for source commits and tightened recap generation logic. The patch was created on a dedicated feature branch pulled from the latest main, with existing uncommitted changes carried forward into the new branch.

---

## E2E Test (2)

### 1. E2E test scenario count cap enforcement

**Preconditions:** Have a commit ready that touches 4 or more distinct user-facing features so the higher cap (max 8 scenarios) applies. Also prepare a second commit that touches only 1-3 user-facing features to test the lower cap (max 3 scenarios).

**Steps:**
1. Open the Jolli Memory tool and trigger an E2E test generation for the commit with 4 or more user-facing changes.
2. Count the number of test scenario blocks that appear in the output.
3. Verify the count does not exceed 8.
4. Now trigger E2E test generation for the commit with 1-3 user-facing changes.
5. Count the number of test scenario blocks in that output.
6. Verify the count does not exceed 3.

**Expected Results:**
- The output for the larger commit contains no more than 8 scenario blocks.
- The output for the smaller commit contains no more than 3 scenario blocks.
- In both cases, the scenarios that do appear cover the highest-impact changes, not minor or low-priority ones.

### 2. Minor topics excluded from E2E output without re-filtering

**Preconditions:** Have a commit whose summary includes only major topics passed in (minor topics such as version bumps or config tweaks have already been removed before the tool receives them).

**Steps:**
1. Open the Jolli Memory tool and trigger E2E test generation for a commit that contains only major user-facing changes in its summary.
2. Review the generated scenario list.
3. Check whether any scenario describes something like a version number change, a configuration file edit, or a documentation update.
4. Repeat with a commit summary that mixes clearly major changes with descriptions that sound like minor housekeeping, to confirm the tool does not add an extra filtering step that accidentally drops valid scenarios.

**Expected Results:**
- No scenario in the output describes a version bump, config tweak, or documentation-only change.
- All major user-facing changes from the summary each receive a scenario (subject to the count cap).
- The tool does not silently drop major topics by treating them as minor.

---

## Summary (1)

### 01 · Add version 0.99.2 prompt template patch with updated prompt versions `feature`

**⚡ Why This Change**

The team needed to ship updated prompt definitions for the 0.99.2 CLI release, capturing revised rules and version bumps for several core generation actions so that deployed CLI instances can pull the latest prompt behavior.

**💡 Decisions Behind the Code**

- **Patch file per CLI version**: Prompt updates are shipped as versioned patch files rather than overwriting a single canonical file. This preserves a full history of prompt evolution and allows older CLI versions to continue resolving their expected prompt text without being broken by newer rule changes.
- **Version bump strategy**: Only prompts with substantive rule changes received version increments, keeping the version number meaningful as a signal of behavioral change rather than incrementing it on every release regardless of content.

**✅ What Was Implemented**

- Added `manager/src/lib/prompts/patches/0.99.2-cli-prompt-template.json` containing five prompt definitions exported at CLI version 0.99.2. The `commit-message` and `e2e-test` prompts were bumped to version 2; `plan-progress` and `squash-consolidate` were also bumped to version 2; `recap` remains at version 1.
- The `e2e-test` prompt gained explicit scenario count caps (max 3 for 1-3 testable topics, max 8 for 4+ topics) and a clarification that minor topics are pre-filtered upstream and should not be re-filtered by the prompt itself.
- The `squash-consolidate` prompt added an explicit chronological ordering guarantee for source commits and tightened the recap placement rule so the recap is always emitted after all topic blocks, enabling literal lookback for major/minor classification.

**📁 FILES**
- `manager/src/lib/prompts/patches/0.99.2-cli-prompt-template.json`

---

*Generated by Jolli Memory · June 2, 2026 at 1:06 PM*