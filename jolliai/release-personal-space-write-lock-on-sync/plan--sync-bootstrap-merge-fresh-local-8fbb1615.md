---
type: plan
slug: sync-bootstrap-merge-fresh-local-8fbb1615
---

# Sync — Bootstrap Merge：本地全新 vault + 远端已有仓库

## Context

报错现场：

```
Sync: Couldn't merge changes — git pull --rebase failed:
From https://github.com/JolliSync/personal-space-wdyzxt1
 * branch main -> FETCH_HEAD
error: The following untracked working tree files would be overwritten by checkout:
  jolliai/.jolli/migration.json
  jolliai/.jolli/transcripts/<40hex>.json
  ...
```

用户场景：**本地 Memory Bank 文件夹刚创建（fresh），远端 Personal Space 仓库已经有数据**（其他设备早就推过了）。

### 根因

1. MigrationEngine 初始化时往 `<vaultRoot>/<repo>/.jolli/` 下写了 `migration.json` 和 `transcripts/<hash>.json`。
2. 此时本地 git 还是 unborn HEAD（或刚 init 没提交过），这些文件是 **untracked**。
3. `ensureOnDefaultBranch` 在 unborn-HEAD 路径里检测到 `hasUncommittedChanges({includeIgnored:true})` 为真，**defer 到 auto-reconcile + pullRebase（Tier 1.5）**（[SyncEngine.ts:1791-1803](cli/src/sync/SyncEngine.ts#L1791-L1803)）。
4. auto-reconcile 走 `stageVaultTracked`（allowlist），但 `classifyVaultPath("<repo>/.jolli/migration.json")` 返回 `null`（**分类器漏洞** — 该文件是合法 FolderStorage 输出 [MetadataManager.ts:44](cli/src/core/MetadataManager.ts#L44)，但 [VaultPathClassifier.ts:189-215](cli/src/sync/VaultPathClassifier.ts#L189-L215) 只识别 5 个文件名）。
5. `migration.json` 没被 stage → 没进 reconcile commit → pullRebase 时 git reset 到 upstream 阶段炸："untracked working tree files would be overwritten by checkout"。
6. 本轮翻 `offline`，**之后每一轮都卡在同一个错** —— 正是 [SyncEngine.ts:750](cli/src/sync/SyncEngine.ts#L750) 注释警告的 sticky failure。

transcripts 文件本身是被分类的（`"transcript"`），但只在 `syncTranscripts: true` 时 stage。关掉 transcripts 时同样未跟踪、同样撞车。

### 关键语义约束（用户提示）

bootstrap 场景下 **只有增量、没有删除**。本地从未见过远端，所以：
- 远端有、本地无 → 不是"本地删除了"，是"本地从未拥有"。
- 本地有、远端无 → 纯增量。
- 都有、内容相同 → no-op。
- 都有、内容不同 → 才是真正的冲突。

这消掉了通用三方合并里最难的 delete-vs-modify 歧义，让 bootstrap merge 可以走一条比稳态 pullRebase 简单一个数量级的路径。

## Approach

两层修复：分类器补全 + 专用 bootstrap merge 路径。

### 1. 分类器补全（precise）

[VaultPathClassifier.ts](cli/src/sync/VaultPathClassifier.ts)：

- `OwnedPathKind` 新增 `"repo-migration"`。
- `classifyStrict` 在 `<repo>/.jolli/<file>` 的 switch 里加 `case "migration.json": return "repo-migration"`。
- 加 unit test 覆盖正例 + 几种负例（`<repo>/migration.json`、`<repo>/.jolli/migration.txt`、`<repo>/.jolli/sub/migration.json`）。

`stageVault` / `hasOwnedDirtyPaths` 复用同一个分类器，所以这一处改完，`migration.json` 在所有 sync 路径下都会被正确识别。这是个独立 bug，与 bootstrap merge 路径并行修。

### 2. Bootstrap merge 路径（robust）

#### 触发条件（严格）

**bootstrap merge 是带数据销毁副作用的路径**（会 `git checkout -B <default> origin/<default>` 覆盖工作树）。误触发的代价是**抹掉本地真实 git 历史**。所以触发条件必须是**充分**的"本地从未与远端交互过"信号，宁可漏触发、退回 offline，让用户人工介入，也不能错触发。

替换 [SyncEngine.ts:1791-1803](cli/src/sync/SyncEngine.ts#L1791-L1803) 中"`hasUncommittedChanges:true` 时 defer"的真分支。

**全部满足才进 bootstrap merge：**

| 条件 | 检查 | 含义 |
|---|---|---|
| C1 | `!(await client.hasHead())` | 本地分支是 unborn HEAD —— 没有任何 commit |
| C2 | `await client.refExists("refs/remotes/origin/" + defaultBranch)` | 远端 default branch 存在且已 fetch |
| C3 | `await client.hasUncommittedChanges({includeIgnored: true})` | 本地工作树有内容（含 ignored —— deny-all .gitignore 下所有 FolderStorage 写都是 ignored 的，必须 includeIgnored 才能看到）|
| C4 | `(await client.listAllLocalRefs()).filter(r => r.startsWith("refs/heads/")).length === 0` | 本地**没有任何 branch ref**，包括 default 之外的。stranded-commits 场景下可能 default 是 unborn 但有别的 branch 指向真实 commit —— 那种情况绝对不能走 bootstrap |
| C5 | `await client.refExists("refs/stash") === false` | 没有 git stash（防止把用户的 git stash 当成无历史）|
| C6 | `(await client.reflog("HEAD", { maxCount: 1 })).length === 0` | HEAD 的 reflog 为空 —— 真的 fresh，没"曾经 checkout 过什么"的痕迹 |

C1+C2+C3 是原 unborn-HEAD-with-content 分支的判据，C4-C6 是新增的"真 fresh"加固。

**任何一条不满足都不进 bootstrap merge**：

- C1 不满足（有 HEAD）→ 走稳态 doRound，常规 pullRebase + Tier 1.5/2/3。
- C2 不满足（远端空）→ 保持 unborn，等本轮 commit 创建首个 ref（[SyncEngine.ts:1805-1807](cli/src/sync/SyncEngine.ts#L1805-L1807) 现有逻辑）。
- C3 不满足（工作树空）→ 直接 `checkoutTrackingBranch(defaultBranch)`（原 [SyncEngine.ts:1802](cli/src/sync/SyncEngine.ts#L1802) 行为）。
- C4 不满足（有其他 branch）→ 这是 stranded-commits 场景，**必须**走原 `ensureOnDefaultBranch` 的恢复路径（[SyncEngine.ts:1812+](cli/src/sync/SyncEngine.ts#L1812)）。
- C5/C6 不满足 → 本地不是真 fresh，回 offline，下一轮重试；如果用户确认要重来，由用户清掉 stash / reflog（或我们提供 `jolli reset --fresh` 命令，但不在本 plan 范围）。

#### 不进 bootstrap merge 的负例（必须显式覆盖测试）

1. **本地有正常 commit 历史，工作树有改动**：C1 不满足 → 稳态 sync。
2. **本地刚 `git init`，工作树空**：C3 不满足 → adopt remote 直接 checkout（无副作用）。
3. **远端是个全空仓库**：C2 不满足 → empty-remote first-bind，本轮 commit 创建 default。
4. **stranded-commits**（default 是 unborn，HEAD 在某个 feature branch 上有未推送的真实 commit）：C4 不满足 → 走原 stranded-commits 恢复路径，**绝对不能** stash 那些 commit 后 reset。
5. **用户在 vault 跑过 `git stash`**：C5 不满足 → offline + 日志告警。
6. **HEAD 有 reflog**（说明 HEAD 曾被 checkout 过）：C6 不满足 → offline + 日志告警。

#### Pre-flight 安全 check（即使触发条件全满足，也最后兜底一次）

进入 bootstrap merge 体内、stash + checkout 之前再做一次断言：

```ts
// Belt-and-suspenders — 重复检查 C1+C4。如果同时跑的 git 操作（用户手动 / 另一个 jolli 进程）
// 在触发条件检查后偷偷 commit 了，这里能拦下。
if (await state.client.hasHead()) {
  log.error("bootstrap-merge invariant violated: HEAD appeared between trigger check and stash. Aborting.");
  return { ok: false, code: "internal", message: "race detected; will retry next round" };
}
const localBranches = (await state.client.listAllLocalRefs()).filter(r => r.startsWith("refs/heads/"));
if (localBranches.length > 0) {
  log.error("bootstrap-merge invariant violated: local branch ref appeared mid-flight: %s", localBranches.join(","));
  return { ok: false, code: "internal", message: "race detected; will retry next round" };
}
```

这两个 race 即使发生，最大代价也只是退回 offline、下轮重试 —— 不会执行 destructive checkout。

#### bootstrapMergeFreshLocal 流程

```
1. Stash：
   a. listAllPaths(<vaultRoot>) 含 ignored，排除 .git/ 和 .jolli-bootstrap-stash/。
   b. 把每个本地文件按相对路径搬到 <vaultRoot>/.jolli-bootstrap-stash/<rel>/。
      用 mv（rename）以避免双倍磁盘占用；rename 失败时回退到 copy+unlink。
   c. 清空工作树（除 .git/ 和 stash 目录）—— 实际上前一步 mv 已经基本清空。

2. Adopt remote:
   git checkout -B <default> origin/<default>
   （工作树现在是远端最新内容）

3. Walk stash, 按路径合并：
   for stashPath in stash:
     workingPath = stash 路径去掉 stash 前缀
     if !fileExists(workingPath):
       // 远端无 → 纯增量，搬回去
       mv stashPath workingPath
     else:
       stashBytes = read(stashPath)
       workingBytes = read(workingPath)
       if stashBytes === workingBytes:
         // 字节一致，丢 stash
         rm stashPath
       else:
         kind = classifyVaultPath(workingPath)
         switch kind:
           case "repo-index" | "repo-manifest" | "repo-branches"
              | "repo-catalog" | "root-repos" | "repo-migration":
             // 已知聚合 JSON，跑 Tier 1.5 deterministic merge
             merged = tier15Merge(kind, workingBytes, stashBytes)
             write(workingPath, merged)
             rm stashPath
           case "summary" | "transcript":
             // content-addressed：路径名 = 哈希。哈希一样的两个不同字节内容
             // = 数据损坏，把 stash 副本送 quarantineCorruptJson，工作树保留远端版。
             quarantineCorruptJson(...) // 复用 SyncEngine.ts:943 已有逻辑
             rm stashPath
           case "plan" | "plan-progress" | "note"
              | "visible-summary" | "visible-plan" | "visible-note":
             // 单文件 owned。bootstrap 场景下两边不同 = 内容分歧，
             // 远端版优先留工作树，本地版留在 stash 目录由 canary 上报。
             // 保留 stashPath 不动。
           case "user-content" | "root-gitignore" | "repo-config" | null:
             // 同上：远端版留原位，本地版留 stash 目录。
             // 保留 stashPath 不动。

4. Stage + commit:
   stageVaultTracked(client, vaultRoot, { syncTranscripts })
   commit("[jolli-mb] reconcile: bootstrap merge of fresh local into populated remote", author)

5. Canary 上报：
   stash 目录里还剩下的所有路径 → 推到 canary.unowned（或新增一个 canary.bootstrapStashed 桶），让用户感知。

6. 清理（条件性）：
   if stash 目录为空: rmdir
   else: 保留供用户人工查看；下一轮不会重复进 bootstrap 路径（HEAD 已存在）。
```

#### 关于 stash 目录的 gitignore

`<vaultRoot>/.gitignore`（[MemoryBankBootstrap.ts](cli/src/sync/MemoryBankBootstrap.ts)）追加一行：

```
.jolli-bootstrap-stash/
```

`classifyVaultPath` 已经 reject leading-dot segment，stash 目录路径不会被 `stageVaultTracked` 误收。`.gitignore` 这条是双保险 + 让用户看 `git status` 时不出现噪声。

### 3. Tier 1.5 merger 复用

复用现有 `ConflictResolver` 的 deterministic merge。当前那条路径以"两个 commit 树 + 路径"为输入；bootstrap 时是"两个 byte buffer + kind"。需要薄薄一层 wrapper 把 byte buffer 包装成 conflict resolver 期望的 input。

如果 wrapper 比预期复杂，退而求其次：对 6 个聚合 kind 分别实现 union merge（它们都是 JSON 对象，key 是哈希/branch 名，value 是 entry，union 就是 `{...remote, ...local}` —— 同 key 不同 value 时按最近 `updatedAt` 取胜，这条规则在现有代码里已经有了）。

实际实现时先尝试复用，复杂度超过 50 行 wrapper 就改走专用 union merge。

## Acceptance

### 单元测试

- `VaultPathClassifier.test.ts`：
  - `<repo>/.jolli/migration.json` → `"repo-migration"`
  - `<repo>/migration.json` → `"user-content"`（fallthrough）
  - `<repo>/.jolli/migration.txt` → `null`
  - `<repo>/.jolli/sub/migration.json` → `null`（深度不对）
- `BootstrapMerge.test.ts`（新文件）：
  - 远端有、本地无 → 远端版到工作树
  - 本地有、远端无 → 本地版到工作树
  - 都有 + 字节一致 → no-op，stash 清空
  - 都有 + 不同（聚合 JSON）→ union merge
  - 都有 + 不同（content-addressed）→ quarantine + 远端胜
  - 都有 + 不同（user-content）→ 远端胜 + canary 上报 + stash 保留
  - 整个流程异常退出（mock fs 抛错）→ stash 完整，下一轮可重试

### 集成测试

`SyncEngine.test.ts` 新增场景：

1. 起一个空 local repo（`git init` 完，无 commits）。
2. 在 vault 根写若干 FolderStorage 文件（migration.json + 一个 summary + 一个 transcript + 一个 plan + 一个 user-content）。
3. 准备一个远端 bare repo，里面已有 default branch + 部分重叠路径 + 部分独有路径。
4. 跑 runRound。
5. 断言：
   - HEAD 存在并指向 default 上的新 commit。
   - 工作树包含：所有本地独有路径 + 所有远端独有路径 + 重叠路径的合并结果（聚合 JSON 是并集，user-content 是远端版）。
   - canary 包含 stash 里剩下的 user-content 本地原版。
   - `.jolli-bootstrap-stash/` 在 `.gitignore` 里、不在 commit 里。

### 回归

- 现有 unborn-HEAD + 空工作树测试不受影响（走原 `checkoutTrackingBranch` 路径）。
- 现有 empty-remote first-bind 测试不受影响（`refExists(origin/<default>)` 为 false 时不进 bootstrap）。
- CLI 覆盖率门槛 97% — 新增方法和测试一同提交。

## Followups（本期不实现）

### Case B — 工作树被删但 `.git/` 保留

用户场景：原本同步正常，用户 `rm -rf <vaultRoot>/<repo>/` 删掉工作树内容，但 `.git/` 完整。MigrationEngine 再次启动时把 FolderStorage 文件重写出来。

差别：HEAD 存在 → **C1 失败 → 不进本期的 bootstrap merge**。

危险：稳态 sync 会把所有 tracked-but-missing 路径当成"用户主动删除"，stage 进 reconcile commit，push 给远端 → **静默抹掉远端数据**，比 Case A 的报错更危险（Case A 至少明着报错卡住）。

后续 ticket 需要新增 "suspected destructive local reset" 检测：

```
hasHead()
  && (tracked-but-missing count) >= max(10, totalTracked * 0.5)
  && 工作树存在 migration.json 且内容是"刚初始化"的 marker
  && origin/<default> 与本地 HEAD 不同
```

命中后走 bootstrap-like 路径：stash 工作树 → `git reset --hard origin/<default>` → 复用本期实现的 bootstrap merge 函数体。**不**让那些"删除"进 reconcile commit。

留作单独 ticket / plan：`sync-bootstrap-merge-after-local-wipe.md`（暂未创建）。

## Out of Scope

- 稳态同步路径的优化（pullRebase 后的常规冲突仍走现有 Tier 1.5/2/3 resolver，不动）。
- 通用"untracked-file 碰撞清扫"作为 pullRebase 前置（曾考虑作为兜底，被"bootstrap 专用路径 + 分类器补全"两者覆盖后不需要了）。
- `vault-write.lock` 行为变更（`release-personal-space-write-lock-on-sync` 分支的范围，独立 plan [eager-forging-bonbon.md](eager-forging-bonbon.md)）。

## File-level Diff Sketch

| 文件 | 改动 |
|---|---|
| `cli/src/sync/OwnedPathKind.ts` | 加 `"repo-migration"` 联合分支 |
| `cli/src/sync/VaultPathClassifier.ts` | switch case + 注释 |
| `cli/src/sync/VaultPathClassifier.test.ts` | +4 cases |
| `cli/src/sync/SyncEngine.ts` | `ensureOnDefaultBranch` 真分支替换调用 `bootstrapMergeFreshLocal` |
| `cli/src/sync/BootstrapMerge.ts`（新） | `bootstrapMergeFreshLocal(state, ctx, syncTranscripts)` |
| `cli/src/sync/BootstrapMerge.test.ts`（新） | 7 个 case |
| `cli/src/sync/SyncEngine.test.ts` | +1 集成 scenario |
| `cli/src/sync/MemoryBankBootstrap.ts` | `.gitignore` 模板追加 `.jolli-bootstrap-stash/` |
| `cli/src/sync/StageVault.ts`（如需） | 复用现有 stageVault，不改主体；可能加 `kind === "repo-migration"` 分支处理 |

预计 diff 规模：~400 行（含测试），release 分支可控。