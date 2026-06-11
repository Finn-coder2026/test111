---
type: plan
slug: jolli-vault-doc-url-jrn-2333ad76
---

# Plan: Vault 文档彻底弃用 numeric id,JRN 为唯一标识

## 背景与动机

Personal Space (vault-backed) 文档当前用 `syntheticRowId(spaceId, path)` ([VaultMirrorContentSource.ts:475-491](backend/src/services/space-content/VaultMirrorContentSource.ts#L475-L491)) 生成 31 位整数作为 `doc.id`,从后端流到 FE,被用于:
- URL 参数 `?doc=<int>`
- React key
- 客户端 `Map<docId, ...>` / `Set<docId>` 缓存
- createDoc 响应与 list 返回的 row id 对账

**核心问题:31 位空间 + SHA1 派生 → birthday collision 概率不可证伪**

| Vault 内文档数 | 碰撞概率 |
|---|---|
| 1,000 | ~0.02% |
| 5,000 | ~0.6% |
| 10,000 | ~2% |
| 65,000 | ~50% |

撞了之后症状难定位:React 渲染错位、组件状态串行、缓存覆盖、评论挂错文档、写入响应 vs 列表对账失配。**全生命周期累计必然踩雷**。

同时 URL 参数 `?doc=<int>` 与 DB-backed 文档的 `?doc=<real-pk>` 共用数字空间,FE 路由解析依赖"当前 space 类型"上下文消歧,深链 / 跨 tab / 外链场景脆弱。

**目标**:Vault 文档**完全不暴露 numeric id**,`jrn` 是后端权威且唯一的稳定标识。FE 端 vault 文档的 URL、React key、Map/Set 键、缓存键、写入对账全部基于 jrn 字符串。`syntheticRowId` 函数可删除。

## 范围 / 非目标

**范围内:**
- BE vault doc 响应:`Doc` 类型的 `id` 字段对 vault doc 不再有意义(返回 `null` 或保留为 0/旧值用于一段过渡期,FE 不再读)
- BE 所有按 docId 定位 vault 文档的接口(comment / history / inbox / chat 引用等)改为接受 `docJrn`,vault 路径上 `docId` 参数失效
- FE 所有消费 vault doc 的代码点:`doc.id` → `doc.jrn`(React key、Map、Set、URL、cache key、selection state、deep link)
- FE 通用 `Doc` 类型扩展:`jrn` 提升为必填(对 vault doc);`id` 标注为 vault 场景下不可用
- `syntheticRowId` 函数及其调用点删除
- inbox / comment / notification payload schema:vault 场景下用 `docJrn`,`docId` 字段标记为 deprecated

**范围外:**
- 不改 DB-backed 文档的 `?doc=<int>` URL 形态
- 不改 DB 表结构(`git_space_docs.id` 列保留)
- 不一次性迁移已分享的老外链(server 兜底解析老 `?doc=<synthId>` 参数,反查 path → jrn,一段过渡期后删除)
- 不动 vault git 存储格式 / JRN 算法

## 影响面盘点

### BE 改造点

| 文件 | 当前行为 | 改造后 |
|---|---|---|
| [VaultMirrorContentSource.ts:328 / 362 / 394](backend/src/services/space-content/VaultMirrorContentSource.ts#L328) | 给 doc row 注入 `id: syntheticRowId(...)` | 删除 `id` 设置,只设 `jrn`(或 `id: 0` 兼容旧 client 一段时间) |
| [VaultMirrorContentSource.ts:475-491](backend/src/services/space-content/VaultMirrorContentSource.ts#L475-L491) | `syntheticRowId` 实现 | 整函数删除 |
| [VaultWriteAwareContentProvider.ts:465-477](backend/src/services/space-content/VaultWriteAwareContentProvider.ts#L465-L477) | createDoc 响应用 syntheticRowId 对账 | 改为 jrn 对账(注释也要更新) |
| Comment / Inbox / History 等 router 接受 `docId` 的位置 | 按数字 docId 查找 vault doc(如有) | 接受 `docJrn`;vault 文档 docId 路径返回 410 Gone 或 deprecated 警告 |
| [CommentRouter.ts:58](backend/src/router/CommentRouter.ts#L58) `req.query.docId` | 同上 | 同上 |
| [DocHistoryRouter.ts:81](backend/src/router/DocHistoryRouter.ts#L81) `req.query.docId` | 同上 | 同上 |

### FE 改造点

#### a. 类型定义(common/ 或 frontend/types)
```ts
// 当前(推测)
interface Doc { id: number; jrn?: string; ... }

// 改造后
interface Doc { 
  id: number | null;  // vault doc 为 null
  jrn: string;        // 必填,vault / DB doc 均提供
  ...
}
```
对 DB doc:`id` 仍是真实 PK,jrn 同时填上。
对 vault doc:`id = null`,jrn 是唯一标识。

#### b. URL 生成 / 解析
| 文件 | 改造 |
|---|---|
| [MarkdownContent.tsx:25](frontend/src/components/MarkdownContent.tsx#L25) | 走 `buildDocUrl(doc)` |
| [Preview.tsx:52](frontend/src/ui/Preview.tsx#L52) | 同上 |
| [ArticleLinkNodeView.tsx:28](frontend/src/components/ui/ArticleLinkNodeView.tsx#L28) | 同上 |
| [CommentDetail.tsx:103-104](frontend/src/ui/inbox/CommentDetail.tsx#L103-L104) | 优先用 `payload.docJrn` |
| [JolliMemorySearchBox.tsx:186](frontend/src/ui/spaces/JolliMemorySearchBox.tsx#L186) | 优先用 `match.docJrn` |
| [NavigationContext.tsx:417-421](frontend/src/contexts/NavigationContext.tsx#L417-L421) | vault space 下只看 `?docJrn=` |
| [Spaces.tsx:147-181](frontend/src/ui/Spaces.tsx#L147-L181) | 老 `?doc=<synthId>` 兜底逻辑保留 6 个月,加 metric |

#### c. React key / Map / Set
全 grep `key={doc.id}` / `doc.id` 索引位:
- 列表渲染:`key={doc.jrn ?? String(doc.id)}`
- `Map<number, Doc>` → `Map<string, Doc>`(用 jrn)
- 任何 cache / selection state 索引

预估涉及:
- [SpaceTreeNav.tsx](frontend/src/ui/spaces/SpaceTreeNav.tsx) 列表渲染、`activeChangesetDocIds: Set<number>` 等
- [Articles.tsx](frontend/src/ui/Articles.tsx) / [Article.tsx](frontend/src/ui/Article.tsx) 选中态
- [ArticleEditorStore.ts](frontend/src/stores/ArticleEditorStore.ts) 等 store
- [HistoryPanel.tsx](frontend/src/ui/rail/HistoryPanel.tsx)、[CommentsRailPanel.tsx](frontend/src/ui/CommentsRailPanel.tsx) 已有"synthetic ids that won't resolve"的特判注释 —— 这些特判可以**简化**(因为 vault doc 不再有数字 id)

#### d. API 调用
所有 `/api/.../docs/:id/...` 形态的接口对 vault doc 失效,FE 切到 jrn-based 接口或加 `?docJrn=` 参数。

## 实施步骤

### 阶段 0:全量调研(0.5 天)
- grep 所有 `doc.id` / `docId` 使用点,分类:**vault 涉及 / 仅 DB / 无差别**
- grep 所有 `?doc=` 链接生成、`req.query.docId` 接收
- 列出受影响文件清单,确认 Doc 类型定义位置和约束面
- 输出"FE 改动清单"和"BE 改动清单"两份,review 后再动手

### 阶段 1:helper + Doc 类型(0.5 天)
- 新增 [frontend/src/util/DocUrlBuilder.ts](frontend/src/util/DocUrlBuilder.ts):
  ```ts
  export function buildDocUrl(doc: { id?: number | null; jrn?: string | null }): string {
    if (doc.jrn) {
      // vault doc: 只用 jrn
      if (isVaultJrn(doc.jrn)) {
        return `/articles?docJrn=${encodeURIComponent(doc.jrn)}`;
      }
      // DB doc 也可走 jrn 形式(便于统一)
    }
    if (doc.id != null) {
      return `/articles?doc=${doc.id}`;
    }
    throw new Error("buildDocUrl: doc has neither jrn nor numeric id");
  }
  
  export function docKey(doc: { id?: number | null; jrn?: string | null }): string {
    return doc.jrn ?? `db:${doc.id}`;  // 统一字符串 key,供 React key / Map 使用
  }
  ```
- 调整 `Doc` 类型:`jrn: string` 设为必填(向 DB doc 路径同步补 jrn);`id: number | null`

### 阶段 2:BE 改造(1-1.5 天)
- 删除 `syntheticRowId` 函数
- vault doc row 生成处不再设 `id` 字段(或暂设 `id: null` 给一个过渡期)
- createDoc / writePath 对账逻辑改 jrn-based
- comment / history / inbox 等 router 接受 `docJrn`;老的 `docId` query 参数对 vault 文档返回 410 + 提示用 `docJrn`
- inbox notification payload 加 `docJrn`,vault 场景必填
- 写 BE 单测覆盖:createDoc → list 一致性按 jrn 对账;query by docJrn 正常工作

### 阶段 3:FE 替换(1.5-2 天)
- 全量替换 URL 拼接为 `buildDocUrl(doc)`
- 列表 React key 改为 `docKey(doc)`
- `Map<number, ...>` / `Set<number>` 涉及 vault doc 的迁移为 `Map<string, ...>`
- API 调用从 `/docs/:id` 切到 jrn-based 接口
- 删除 [HistoryPanel.tsx:30-43](frontend/src/ui/rail/HistoryPanel.tsx#L30-L43)、[CommentsRailPanel.tsx:21](frontend/src/ui/CommentsRailPanel.tsx#L21) 等地的"synthetic ids that don't resolve"特判
- [Spaces.tsx:147-181](frontend/src/ui/Spaces.tsx#L147-L181) 的 syntheticId-to-path 反查改为**老链接 fallback 专用**,加 metric

### 阶段 4:测试(1 天)
- `buildDocUrl` / `docKey` 单测
- [Spaces.test.tsx](frontend/src/ui/Spaces.test.tsx) 加用例:vault 深链 `?docJrn=...` 直接打开;老 `?doc=<int>` 兜底打开(metric 计数)
- 更新所有测试中硬编码 vault doc URL 的断言
- 集成测试:vault createDoc → list → 选中 → 编辑 → 评论 全链路按 jrn 走通

### 阶段 5:灰度 / 监控(2-3 天)
- 上线 metric:
  - `vault_doc_url_legacy_doc_param_count`:vault 路径下收到 `?doc=` 的次数
  - `vault_doc_api_legacy_docid_count`:BE 收到针对 vault 文档的老 `docId` 接口调用次数
- 灰度后两个 metric 应快速衰减,稳定后接近 0(只剩外部老链接命中)

### 阶段 6:清理(后续 sprint,过渡期后)
- 观察 3-6 个月,两个 metric 长期为 0 或仅外部访问
- 移除 [Spaces.tsx](frontend/src/ui/Spaces.tsx) 的 syntheticId-to-path 反查兜底代码
- BE 老 `docId` query 参数对 vault 直接返回 400(不再 410 + 提示)
- 从 Doc 类型移除 vault `id: null` 的过渡字段,改为 vault doc 不带 `id` 字段

## 风险 / 缓解

| 风险 | 缓解 |
|---|---|
| FE 全量替换 `doc.id` 涉及面广,容易漏 | 阶段 0 全量 grep + 输出清单 review;TypeScript 把 `id` 改成 `number \| null` 后编译器会强制 narrow,漏的地方编译失败 |
| 老分享链接打不开 | 6 个月兜底 + metric 监控,确认无活流量再删 |
| 测试断言里硬编码了 `?doc=` URL | 阶段 0 grep 测试,统一更新 |
| 第三方/外部系统(LLM 工具、Slack 卡片等)缓存了老 docId | 接口端 410 + 引导改用 jrn,日志告警便于发现 |
| 数据库 `git_space_docs.id` 列与 syntheticRowId 历史值不再有任何关联 | DB 列保留作为内部 PK 即可,与对外 id 解耦 |
| BE 类型签名 `Doc.id: number \| null` 改动传染范围广 | 用 codemod / find-replace 批量改;TS 编译错误是最好的清单 |

## 工时估算

- 阶段 0:0.5 天
- 阶段 1:0.5 天
- 阶段 2:1-1.5 天
- 阶段 3:1.5-2 天
- 阶段 4:1 天
- 阶段 5:2-3 天(主要等待 metric 数据)
- 阶段 6:0.5 天

**编码合计 4.5-5.5 人天**,加灰度观察约 1.5-2 周交付。

## 退出条件

- [ ] `syntheticRowId` 函数及所有调用点删除
- [ ] FE grep `doc.id` 在 vault 上下文中只在过渡兜底代码里出现(并加 TODO/metric)
- [ ] `buildDocUrl` / `docKey` 为唯一 vault doc URL/key 生成入口
- [ ] BE vault doc 响应 `id` 字段为 null 或不存在,jrn 必填
- [ ] vault 深链 `?docJrn=...` 通过测试
- [ ] 老 `?doc=<synthId>` URL 兜底逻辑跑通,metric 上线后接近 0
- [ ] BE inbox / comment / history 接口对 vault 文档全部接受 `docJrn`