---
type: plan
slug: ticklish-dancing-petal-716fa1c0
---

# 统一后端 git-CLI 封装:把 vault 与所有直接 git 调用并入单一执行层

## Context(为什么做这件事)

当前分支(JOLLI-1597)引入了 `backend/src/services/github-gateway/` 这套 **GitHubGateway**——带分类(Class A 本地 / B 远程 / C REST API)、限流、并发控制、token 自动 mint 的"策略层"。git-backed spaces 的**远程**操作(clone/fetch/push、PR API)已走 gateway。

但后端的 git 调用并未真正统一,存在**多套并行的直接 `execFile/spawn("git", …)`**:

- `util/JolliVaultGitMirror.ts` —— personal space **vault** 镜像(本问题的起点),完全绕过 gateway,自己 mint token、自己拼 `authHeaderArg`、自己管 timeout/buffer。
- `util/GitBackingMirror.ts` —— git-backed **spaces** 的本地裸镜像 plumbing(read-tree/write-tree/commit-tree/worktree/rebase…),同样裸调用。
- `util/PublicGitClone.ts`、`util/PublicGitHubApi.ts` —— 公共仓库的 ls-tree/show/ls-remote。
- `services/git-merge/GitMergeGitClient.ts`、`util/DocGenerationUtil.ts`、`adapters/tools/ImportRepoDocsTool.ts` —— 其余零散 git 调用。
- `services/github-gateway/GitHubTransports.ts` —— gateway 自身的 `GitTransport`,又是**第二份**几乎相同的 exec 封装(同样的 `authHeaderArg`、no-prompt env、timeout/buffer)。

也就是说,安全敏感的 git 调用逻辑(token 注入不落盘、禁交互提示、CJK `core.quotePath=false`、ref/path 防选项注入、超时/缓冲)在 6+ 处各写一遍,极易漂移。并行分支 JOLLI-1576 已用 `GitExec` + `GitRepo` 验证过这条收敛路线,但**不合并它**——本计划按其设计思想在当前分支重新实现。

**目标产物**:全后端只有**一个**真正 `spawn/execFile("git")` 的地方(`GitExec`);一个共享的读/解析层(`GitRepo`);GitHubGateway 退化为**叠在 GitExec 之上**的策略层(分类/限流/并发/token),不再自带 exec 实现。本地 plumbing 直接走 GitExec/GitRepo;一切**远程** git 操作(含 vault 的 clone/fetch/push)走 gateway。

## 已确认的两项决策

1. **架构 = 分层**:`GitExec` 做唯一执行原语,`GitHubGateway` 叠在其上(不是"全部 git 调用都构造 GitCommandCall 走 gateway")。
2. **纳入方式 = 在本分支重新实现**(参考 JOLLI-1576 的 `GitExec.ts`/`GitRepo.ts` 设计,但不 merge/cherry-pick 那个分支)。

## 分层模型(目标态)

```
            ┌─────────────────────────── 调用方 ───────────────────────────┐
   本地 plumbing / 读                                         远程操作 (网络)
 (read-tree, write-tree, commit-tree,                  (clone, fetch, push, ls-remote, REST API)
  update-ref, ls-tree, show, rev-parse…)                          │
            │                                                       ▼
            │                                          GitHubGateway.run()
            │                                   (classify A/B/C · 限流 · 并发 · token-mint)
            │                                                       │ transport="git"
            ▼                                                       ▼
   GitRepo (解析层: lsTree/show/log/…)  ───►  GitExec.runGit / runGitWithStdin  ◄─── GitTransport 委托
                                              (唯一 execFile+spawn · 安全硬化 · auth header · env)
```

要点:
- **GitExec = 唯一 exec git 的模块**。gateway 的 `GitTransport` 不再自己 `execFileAsync`,改为调用 `GitExec.runGit(...)`。
- **本地 Class A plumbing 不经 gateway**(无网络、无需限流),直接 GitExec/GitRepo——避免把重型策略层强加到高频本地操作上。
- **远程 Class B/C** 经 gateway,享受现有限流/并发/token 缓存;gateway 内部最终仍落到同一个 GitExec。
- vault 与 spaces 各自的**本地裸镜像锁(Redis)保留**(gateway 的并发限流是单进程级,二者互补,不替代)。

## Phase 1 — 新建底层 `GitExec` 与解析层 `GitRepo`

新增 `backend/src/util/GitExec.ts`,作为全后端唯一的 git 子进程封装,合并现有两份实现(`GitHubTransports.ts` 与 JOLLI-1576 的 GitExec)的**硬化项并集**:

- 常量:`GIT_MAX_BUFFER`(50MB)、`GIT_TIMEOUT`(120s)。
- `NO_CREDENTIAL_PROMPT_ENV` / `gitExecEnv()`:`GIT_TERMINAL_PROMPT=0`、`GIT_ASKPASS=""`、`SSH_ASKPASS=""`、`GCM_INTERACTIVE=Never`(取两份的并集,含 gateway 的 `SSH_ASKPASS`)。
- `PROTECTED_ENV_KEYS`:沿用 `GitHubTransports.ts:28-39`,调用方 env override 不得覆盖这些键。
- `authHeaderArg(token)`:per-invocation `-c http.extraHeader=Authorization: Basic …`,token 不落 `.git/config`(两份实现一致,合并为一处)。
- `validateGitRef()` / `validateGitPathArg()`:防选项注入/控制字符(取 JOLLI-1576 设计)。
- `runGit(args, opts)`:`execFile` 缓冲式,支持 `cwd`、`token`、`env` delta(merge over `gitExecEnv()`)、`timeoutMs`、`maxBuffer`、`encoding:"buffer"`(供 `cat-file blob`/二进制 show)。**始终**前置 gateway 现有的安全 `-c` 标志:`credential.helper=`、`http.version=HTTP/1.1`(见 `GitHubTransports.ts:117-127`,本地操作无害、远程必需)。
- `runGitWithStdin(args, stdin, opts)`:`spawn` 流式,驱动 `hash-object -w --stdin`、`update-index --index-info`(`execFile` 无法做)。
- 错误:抛 `GitExecError`,**携带 `code` / `stdout` / `stderr`**(让 gateway 据此做 rate-limit 探测与 `GitCommandError` 包装,见 Phase 2)。

新增 `backend/src/util/GitRepo.ts`,绑定一个 `cwd`(裸镜像或工作树目录)、**无 token、无网络**的读/解析层,把当前散落各处的 ls-tree/show 解析收敛:

- `lsTree(ref, opts)` → `GitTreeEntry[]`:**始终** `-c core.quotePath=false`(修复 CJK 路径被八进制转义后解析丢失;此前只有 vault 镜像做了,`PublicGitClone.listFiles` 等会静默丢非 ASCII 路径)。
- `showText(ref, path)` / `showBytes(ref, path)`(后者用 `runGit({encoding:"buffer"})`)、`tryRevParseCommit(ref)`、`log(...)`、`commitMeta(sha)`(解析 `%cI%x1f%an`)等,覆盖 vault/spaces/public 三处共用的读操作。

测试:`GitExec.test.ts`(mock `child_process`,覆盖 token 注入位置、protected-env 拦截、stdin、buffer 编码、错误字段、ref/path 校验)、`GitRepo.test.ts`(quotePath、解析、CJK 路径)。

## Phase 2 — 让 GitHubGateway 的 GitTransport 委托给 GitExec

改 `backend/src/services/github-gateway/GitHubTransports.ts`:

- 删除其自有的 `execFileAsync`、`authHeaderArg`、`NO_PROMPT_ENV`、`buildEnv`、安全 `-c` 标志拼装(全部已迁入 `GitExec`)。
- `GitTransport.exec()` 保留:`assertSafeGitArgs(call.args, …)`(分类/安全校验仍是 gateway 职责)→ 调 `GitExec.runGit(call.args, { cwd: call.cwd, token: opts.token, env: call.overrides?.env, timeoutMs: opts.timeoutMs, maxBuffer: opts.maxBuffer })`(`signal`/abort 透传需在 `runGit` 增加可选 `signal` 入参)。
- 保留**错误映射**:捕获 `GitExecError`,用其 `code/stdout/stderr` 复现现有逻辑——命中 `rate limit|429|secondary rate` → `GatewayRateLimitedError`,否则 `GitCommandError`(`GitHubTransports.ts:142-155`)。
- **注意分类不变**:`classifyCall` 读 `call.args[0]`,而 GitExec 内部前置的 `-c` 标志在 `runGit` 内拼装、不进入 `call.args`,故 A/B 判定不受影响(维持 `GitHubTransports.ts:114-116` 的约束)。

gateway 的限流/并发/token-mint/分类(`GitHubGateway.ts`、`GitHubGatewayClassifier.ts`、`*RateLimiter.ts`、`GitHubTokenProvider.ts`)**保持不变**——它们叠在 GitExec 之上。

## Phase 3 — 迁移 vault(`JolliVaultGitMirror.ts`)

按"本地直连 GitExec/GitRepo、远程走 gateway"拆分:

- **本地 plumbing / 读**(Class A,在本地裸镜像上,无网络):改用 `GitExec`/`GitRepo`,删掉本文件自带的 `execFileAsync`/`spawn`/`authHeaderArg`/env 常量。
  - `read-tree`(771/777)、`write-tree`、`commit-tree`、`update-ref` CAS(897)→ `GitExec.runGit`(`commit-tree` 带 `GIT_AUTHOR_*/GIT_COMMITTER_*` env;`GIT_INDEX_FILE` 临时索引隔离)。
  - `hash-object -w --stdin`、`update-index --index-info`(1004/1025 的 `runGitWithStdin`)→ `GitExec.runGitWithStdin`。
  - `ls-tree`(353)、`show`(383)、`show -s --format`(419)、`rev-parse`(524)→ `GitRepo` 对应方法。
- **远程**(Class B):`clone --mirror`、`fetch --prune`(272)、`push`、`ls-remote` → 改走 `getGitBackingGateway().run({ transport:"git", appId, installationId, repoFullName, cwd: mirrorPath, tokenScope, args:[…] })`。
  - **token**:不再 `mintVaultRepoScopedToken` 后手动注入;改为把 `appId = getVaultSyncConfig().app.appId`、`installationId = getVaultSyncConfig().installationId`、`repoFullName`、`tokenScope = { repositories:[repoSlug], permissions:{ contents:"write", metadata:"read" } }` 交给 gateway,由 `GitHubTokenProvider` mint 同等 scoped token 并**缓存**(消除 vault 侧每次重新 mint)。`getVaultSyncConfig()` 已提供 app+installationId(`JolliVaultTokenUtil.ts:36-62`)。
  - 保留 vault 的 `-c remote.origin.mirror=`、refspec `+refs/heads/<b>:refs/heads/<b>`、`remote set-url`(清 token)等业务参数——它们不在 `FORBIDDEN_DASH_C_KEYS` 内,经 `assertSafeGitArgs` 不受阻。
- 保留 vault 的 **Redis 跨副本锁**(`vault-mirror-lock:<repo>`)与进程内 mutex,以及 stale-ref/permanent 错误分类。

**关键集成校验(必须先确认)**:gateway 的 `GitHubTokenProvider.resolveApp(appId)` 必须能用 vault App 的 `appId` 解析出 `privateKey`。若 gateway 的 App 注册表与 `getVaultGithubApp()` 来源不同,需让二者读同一处(否则 gateway mint vault token 会失败)。这是 Phase 3 的前置阻塞项,先验证再迁移远程路径。

测试:更新 `JolliVaultGitMirror.test.ts` / `JolliVaultGitMirror.write.test.ts`(真实裸仓库端到端;注意 sandbox 需 `env -u GIT_CONFIG_COUNT/KEY_0/VALUE_0` 规避 `safe.bareRepository=explicit` 误报);为 vault 远程路径补 gateway mock。

## Phase 4 — 收口其余直接 git 调用(完成"统一")

把剩余裸调用按同样规则迁移(可在 Phase 3 之后分批落地,降低单次改动面):

- `util/GitBackingMirror.ts`(spaces 本地裸镜像 plumbing,最大一处)→ 本地 plumbing 用 `GitExec`/`GitRepo`;其内若有远程操作走 gateway。
- `util/PublicGitClone.ts`、`util/PublicGitHubApi.ts`(`ls-remote` 公共仓库,可匿名)→ ls-tree/show 用 `GitRepo`;`ls-remote` 走 gateway 的 `anonymous:true` 或 GitExec(公共、无 token,二选一,倾向 gateway 以纳入并发/限流)。
- `services/git-merge/GitMergeGitClient.ts`、`util/DocGenerationUtil.ts`、`adapters/tools/ImportRepoDocsTool.ts` → 本地操作走 GitExec;`clone` 等远程走 gateway。

完成后,全仓 `grep -rn 'execFile.*"git"\|spawn("git"' backend/src --include=*.ts` 应只剩 `GitExec.ts` 一处(测试除外)。

## 不在本次范围

- 不改 gateway 的限流/分类/token-mint 算法本身,只让其 transport 复用 GitExec。
- 不合并/cherry-pick JOLLI-1576 分支(仅作设计参考)。
- 不改 vault 的 Redis 锁语义、不改 mb-sync API 契约。

## 验证

1. **静态**:全仓搜索确认仅 `GitExec.ts` 直接 exec git;无重复的 `authHeaderArg`/no-prompt env 定义。
2. **单测**:`GitExec`/`GitRepo` 新测试;`JolliVaultGitMirror.*.test.ts`、gateway transport 测试、`GitBackingMirror` 等迁移点的现有测试全绿。
3. **端到端**(按 CLAUDE.md,验证留到最后,由用户跑 `npm run all`;coverage 阈值见 `vite.config.ts`):
   - vault:在 personal space 改文件 → 触发 flush → 确认本地 plumbing 构造 commit 且经 gateway push 成功(观察 gateway 限流/token 缓存日志命中)。
   - spaces:git-backed space 的 create/edit/delete/rename 写回链路(`GitBackingWritebackWorkers`)不回归。
   - CJK 路径:含中文路径的文件在 vault 与 public clone 两侧 `ls-tree` 均不丢失(验证 `core.quotePath=false` 收敛生效)。