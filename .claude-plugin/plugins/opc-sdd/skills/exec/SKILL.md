---
name: exec
description: 【SDD 工作流】按 plans/<ISSUE-ID>/4-exec-tasks.md 执行开发任务。加载编码指南（内置 react-ts.md 仅当 project_type=react-ts + 用户 docs/tech-rule/），注入 plan 阶段反哺知识，分批强制验证（tsc + code-reviewer agent），支持断点续执行。Phase 5 按 6-test-tasks.md 搭建 playground（条件执行）。触发条件：用户说 /sdd:exec、SDD 开发执行、按 SDD 任务清单写代码时使用。
argument-hint: "<ISSUE-ID>"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, Agent, TodoWrite
---

# /sdd:exec — 开发执行器

根据 `plans/<ISSUE-ID>/` 下的任务清单系统化执行当前项目的开发任务（业务代码 + 可选 playground 搭建）。

## 核心原则

- **先理解再动手**：执行前加载编码指南、读取反哺知识、派 Explore subagent 探索代码
- **澄清不猜测**：遇到模糊点立即询问，不做假设
- **分批执行**：每 3 个业务任务为一批，完成后强制 `typecheck_cmd` + code-reviewer 双重验证
- **强制验证**：每批必须通过两项验证，失败进修复循环（上限 3 轮），不通过不进入下一批
- **断点续执行**：重新运行自动跳过已完成任务（状态列是唯一真相来源）
- **持续同步**：实时更新 `4-exec-tasks.md` 和 `6-test-tasks.md` 的任务状态
- **反哺优先**：`3-exec-design.md` 的「参考历史知识」必须在代码探索和实现中**正面处理**（不适用时也必须显式说明），不得默默忽略
- **指南冲突仲裁**：用户项目 `docs/tech-rule/` > 内置 `guidelines/react-ts.md`

---

## Phase 0：读迭代上下文

### 0.1 读项目配置

1. Read `.claude/dev-workflow.local.md`
   - 文件不存在 → 提示用户先执行 `/sdd:init`，中止
2. 解析 frontmatter，提取以下字段：
   - `project_name`
   - `project_type`（react-ts / vue-ts / svelte-ts / node-ts / other）
   - `typecheck_cmd`（Phase 2.3 验证 1 使用；留空则跳过并在后续报告中警告）
   - `playground_enabled`（影响 Phase 5 条件执行）

### 0.2 参数解析与目录检查

从 `$ARGUMENTS` 解析 `<ISSUE-ID>`：

- 未提供 → 列出 `plans/` 下所有迭代（按修改时间倒序），让用户用 AskUserQuestion 选择
- 已提供但 `plans/<ISSUE-ID>/` 不存在 → 提示用户先跑 `/sdd:plan <ISSUE-ID>`，中止

### 0.3 读 spec 文档

Read 以下文件（缺失 3 或 4 时中止并提示用户回到 `/sdd:plan` 续做）：

- `plans/<ISSUE-ID>/1-requirements.md`（含「验证策略」章节）
- `plans/<ISSUE-ID>/2-research.md`（若存在，仅复杂迭代）
- `plans/<ISSUE-ID>/3-exec-design.md`（含「参考历史知识」章节）
- `plans/<ISSUE-ID>/4-exec-tasks.md`（状态列为续做唯一来源）
- `plans/<ISSUE-ID>/5-test-design.md`（若存在）
- `plans/<ISSUE-ID>/6-test-tasks.md`（若存在）

### 0.4 统计任务状态 + 模式判定

解析 `4-exec-tasks.md` 中每个任务的状态列（`待执行` / `进行中` / `已完成` / `已跳过`）：

| 状态分布 | 模式 | 处理 |
| --- | --- | --- |
| 全部「已完成」/「已跳过」 | **收尾模式** | 询问用户：进入 Phase 5 搭建 playground（若 `1-requirements.md` 验证策略为启用），还是直接 `/sdd:verify` |
| 存在「进行中」 | **续做模式** | 从「进行中」的任务继续；跳过 Phase 1 代码探索（上次已完成），告知用户「检测到断点，如需重跑探索请说『重新探索』」 |
| 全部「待执行」 | **全新模式** | 走完整 Phase 0.5 → 1 → 2 |
| 混合「已完成」+「待执行」 | **续做模式** | 同「存在进行中」；从首个「待执行」继续 |

### 0.5 TodoWrite 同步

调用 TodoWrite 将「待执行」和「进行中」的任务同步到 Claude Code 任务跟踪，便于跨 Phase 状态观察。

---

## Phase 0.5：加载编码指南（两层）★

**硬性流程**：exec 必须加载以下指南，才能进入后续代码探索与实现。冲突时按优先级仲裁。不得跳过。

### 0.5.1 第一层：内置 guideline

读 `project_type` 字段：

- `project_type: react-ts`：
  - Read 插件安装路径下的 `guidelines/react-ts.md`（完整七章：组件设计 / Hooks / 类型安全 / 性能 / 副作用与数据流 / 常见陷阱 / 验收清单）
  - 将内容作为「通用前端编码规范」层加载到上下文
- `project_type` 非 `react-ts`（vue-ts / svelte-ts / node-ts / other）：
  - **跳过第一层**，仅加载第二层
  - 打印提示：
    ```
    ⚠️ project_type=<X> 无内置 guideline，仅按 docs/tech-rule/ 执行
       （内置指南目前仅覆盖 react-ts；其他类型建议在 docs/tech-rule/ 下补充项目规范）
    ```

### 0.5.2 第二层：用户项目 docs/tech-rule/

1. Read `docs/tech-rule-overview.md` 索引
   - 文件不存在 → 跳过第二层，打印提示「未检测到 docs/tech-rule/，仅按内置指南执行」
2. 从索引中提取所有 `status: active` 的子文件路径（过滤 `status: deprecated` / `status: superseded`）
3. Read 每个 active 子文件，将内容作为「项目级硬约束」层加载

### 0.5.3 冲突仲裁规则

```
1. 用户 docs/tech-rule/ 条目（项目级硬约束）
       ↓ 未覆盖
2. 内置 guidelines/react-ts.md（通用前端准则，仅 react-ts）
       ↓ 未覆盖
3. 反哺上下文（Phase 0.5.4 注入，见下）
       ↓ 未覆盖
4. 项目现有代码惯例
       ↓ 无先例
5. 列为「需用户决策」，不自行选边
```

冲突项必须在 Phase 2.3 的 code-reviewer 审查报告和 Phase 4 的完成报告中明确记录。

### 0.5.4 注入反哺知识

从 `3-exec-design.md` 的「参考历史知识」章节逐条提取：

- 来自 tech-memory 的条目（踩坑经验，本次必须正面规避或利用）
- 来自 tech-design 的条目（可复用资产，本次必须定位实现位置）
- 来自 tech-rule 的条目（硬约束，本次必须检查合规性）

Read 每条引用的子文件（相对路径），保存为 `{recall_context}`。**作为「高优先级种子」附在编码指南之后**——意思是：

- Phase 1 代码探索时，反哺条目作为 Explore subagent 输入的「优先检查点」
- Phase 2 实现时，对每条反哺条目必须在 mental model 中正面处理：
  - 规避（tech-memory 踩坑）
  - 复用（tech-design 资产）
  - 合规（tech-rule 约束）
  - **或显式说明「本次不适用」**（在代码注释、commit message、Phase 4 完成报告中三选一落地）

若 `3-exec-design.md` 中「参考历史知识」写明「本次无相关历史知识 / 知识库未初始化」，跳过注入；继续后续 Phase。

### 0.5.5 告知用户

```
📚 已加载编码指南：
  1. 项目级硬约束（docs/tech-rule/）：<N 条>
  2. 通用前端准则（guidelines/react-ts.md）：{已加载 | 已跳过（project_type=<X>）}

反哺知识注入：
  - tech-memory：<N1 条>
  - tech-design：<N2 条>
  - tech-rule：  <N3 条>

冲突仲裁：docs/tech-rule/ > 内置 react-ts > 反哺上下文 > 项目惯例
实现时必须对每条反哺条目正面处理（规避 / 复用 / 合规 / 显式说明不适用）。
```

---

## Phase 1：代码探索（仅首次执行）

**目标**：为实现做准备——理解待修改文件的现状、依赖链路、现有测试覆盖；验证反哺条目在当前代码中的对应位置。

**续做模式跳过本 Phase**（上次已完成）。

### 1.1 优先读架构索引

Read `docs/tech-arch-overview.md` 索引（若存在）：

- 按 tag 和关键词匹配定位相关子文件：`layering.md` / `dependency-graph.md` / `tech-stack.md` / `project-type.md`
- 若本次任务涉及数据模型 / 状态机 / 接口契约，追加 Read `docs/tech-design-overview.md` 索引定位子文件
- **只读命中的子文件，不全读**

### 1.2 派 Explore subagent

启动 1-2 个 Explore subagent 并行探索（复杂任务可派 3 个）。**每个 subagent 的 prompt 必须包含反哺条目作为优先检查点**。

Prompt 模板：

```
你是代码探索 subagent。目标是为实现下述业务任务做准备，**不修改任何代码**。

## 项目根目录
<abs-path>

## 待实现任务（来自 4-exec-tasks.md）
<任务标题 + 涉及文件 + 验收标准>

## 反哺条目（高优先级检查点）

### 来自 tech-memory（历史踩坑，请验证当前代码是否仍有相关隐患）
<逐条列出 recall_context.hit_memories 的摘要 + 文件路径>

### 来自 tech-design（可复用资产，请定位当前代码中的实现位置）
<逐条列出 recall_context.hit_designs>

### 来自 tech-rule（硬约束，请检查当前代码是否遵循）
<逐条列出 recall_context.hit_rules>

## 需要确认（产出清单）

- **files_to_modify**：将要被修改的文件清单 + 每个文件的当前职责
- **dependencies**：调用关系链（谁调用它、它调用谁），至少覆盖一度依赖
- **existing_tests**：相关测试覆盖情况（测试文件路径 + 覆盖的行为）
- **recall_hits**：反哺条目在当前代码中的对应位置（例：tech-memory「RN ref 获取时机」对应 src/components/ref.tsx:45）
- **concerns**：模糊点 / 发现的潜在风险 / 需要用户澄清的问题

## 禁止

- 🚫 不修改任何代码（只读探索）
- 🚫 不大量读无关文件，控制在 **10 文件以内**
- 🚫 不假设 / 不猜测——无法确定的点写进 concerns

## 返回

结构化 JSON：

{
  "files_to_modify": [{"path": "...", "current_role": "..."}],
  "dependencies": [{"from": "...", "to": "...", "kind": "imports|calls|extends"}],
  "existing_tests": [{"path": "...", "covers": "..."}],
  "recall_hits": [{"recall_title": "...", "code_location": "...", "status": "relevant|not_applicable|outdated"}],
  "concerns": ["..."]
}
```

### 1.3 阅读关键文件

读取 subagent 返回的 `files_to_modify` 中所有路径，以及 `recall_hits` 中 `status: outdated` 对应的代码位置（核对反哺条目是否仍然适用）。

### 1.4 concerns 澄清

若任一 subagent 返回 `concerns` 非空：

- 汇总所有 concerns 为去重列表
- 用 AskUserQuestion 逐条（或合并为一次多选）询问用户
- 得到答复后记录为「澄清记录」附加到 `{recall_context}` 旁，Phase 2 实现时作为背景

concerns 全部清空前，**不得进入 Phase 2**。

### 1.5 输出探索摘要

```
🔍 代码探索完成

待修改文件：
- src/xxx/ — <职责>
- src/yyy/ — <职责>

依赖链：
- <from> → <to> (<kind>)
- ...

现有测试：
- tests/xxx.test.ts — 覆盖 <行为>

反哺条目在当前代码的命中点：
- tech-memory「<标题>」— 对应 src/aaa.ts:42（status: relevant，本次规避方式：<说明>）
- tech-design「<标题>」— 对应 src/bbb/（status: relevant，本次复用方式：<说明>）
- tech-memory「<标题>」— 对应 src/ccc.ts:10（status: outdated，建议在 Phase 3 insights 登记过期）

关键文件清单：
- src/aaa.ts — 需要修改
- src/bbb.ts — 可参考
- src/ccc.ts — 现有模式样本
```

---

## Phase 2：业务代码分批执行

**批次规则**：每 3 个业务任务为一批。

### 2.1 批次划分

从 `4-exec-tasks.md` 按顺序取所有「待执行」/「进行中」任务，每 3 个划为一批。最后一批若不足 3 个，单独成批。

### 2.2 每批执行

对批次中的每个任务按顺序处理：

1. **标记进行中**：Edit `4-exec-tasks.md`，将该任务的状态列改为 `进行中`，TodoWrite 同步
2. **实现代码**：
   - 遵循 Phase 0.5 加载的编码指南（仲裁规则见 0.5.3）
   - 对 Phase 0.5.4 注入的每条反哺条目在实现中正面处理（规避 / 复用 / 合规 / 显式说明不适用）
   - 简单任务主 Agent 直接实现；涉及多文件、复杂抽象的任务可派 Implement subagent
3. **标记已完成**：实现完成后 Edit `4-exec-tasks.md`，将该任务的状态列改为 `已完成`，TodoWrite 同步

**non-trivial 决策文档同步**：实现中若做出架构或技术选型决策（新增依赖 / 新类型文件 / 新路由等），**先更新 `3-exec-design.md` 再动代码**，保持文档与代码同步。

### 2.3 批次验证（强制，按序执行）

**每批 3 个任务完成后必须跑以下两项验证，按顺序执行，不可跳过。** 每项失败进修复循环，上限 3 轮。

#### 验证 1：类型检查（typecheck_cmd）

1. 读 Phase 0.1 提取的 `typecheck_cmd`
2. 若非空：
   ```bash
   <typecheck_cmd>
   ```
   - 通过 → 进入验证 2
   - 失败 → 派 Fix subagent 修复，prompt：
     ```
     以下类型检查失败，请修复根因：

     命令：<typecheck_cmd>
     输出：<error-output>

     修复要求：
     - 修复根因（补全类型定义 / 修正类型错误）
     - 禁止 `as any` / `as unknown as X` 绕过
     - 禁止关闭 lint 规则或 @ts-ignore 注释除非在 docs/tech-rule/ 有明确例外说明
     - 修改完成后重跑 <typecheck_cmd> 确认通过
     ```
     - 重跑通过 → 进入验证 2
     - 仍失败 → 累计 1 次；达到 3 次 → 中止，上抛用户，打印所有失败历史
3. 若为空：跳过本验证，但在 Phase 4 完成报告中警告「未配置 typecheck_cmd」

#### 验证 2：code-reviewer agent

派一个代码审查 subagent 对本批改动做聚焦审查。

**首选路径**：若用户已安装 `superpowers` 插件，调用内置 `code-reviewer` agent。

**降级路径**：若不确定 `code-reviewer` agent 是否可用，或调用失败，改用 `Agent` 工具派 general-purpose subagent，prompt 模板（降级版）自带前端规范要点：

```
你是一个代码审查 subagent，对本批开发任务的改动做**聚焦审查**（不覆盖整仓范围，那是 /cr 的职责）。

## 审查对象

- 改动文件：<git diff --name-only HEAD 或本批 Edit 过的文件清单>
- 涉及任务：T<n1>, T<n2>, T<n3>
- 任务目标：<task titles>

## 审查标准（按优先级）

### 第一优先级：反哺处理是否到位

对下列每条反哺条目，检查实现是否正面处理（规避 / 复用 / 合规 / 显式说明不适用）：

<注入 recall_context.hit_memories / hit_designs / hit_rules 的标题 + 摘要>

默默忽略反哺条目 = 严重问题。

### 第二优先级：编码指南合规

- 用户 docs/tech-rule/ 的 status: active 条目（最高）
- 内置 guidelines/react-ts.md（仅 project_type=react-ts）

编码指南要点（降级路径自带，正式 code-reviewer agent 应从加载的规范读取）：

1. **类型安全**：禁显式 `any`；unknown 数据用类型守卫收窄；`as X` 必须有注释说明安全性
2. **Hook 依赖**：`useEffect` / `useCallback` / `useMemo` 依赖数组必须诚实列出所有外部变量；不得关闭 `react-hooks/exhaustive-deps`
3. **副作用清理**：`useEffect` 里注册的 listener / interval / subscription 必须在 cleanup 函数注销；`fetch` 用 AbortController 或卸载 flag
4. **列表 key**：必须是稳定 ID，不允许 `index`（除非列表永不重排/插入）
5. **状态归属**：状态放在最近公共父节点；UI 临时状态不提全局
6. **异步错误**：Promise 链必有 `.catch()`；async 函数必有 try/catch；竞态用 AbortController
7. **组件设计**：单一职责；单文件 < 400 行；props > 7 是拆分信号

### 第三优先级：明显 bug / 类型安全 / 副作用正确性

- 边界条件处理（null / undefined / 空数组 / 0）
- 错误分支是否覆盖
- 条件渲染陷阱（`{count && <X/>}` 当 count=0 时渲染 "0"）

## 检查维度

1. 反哺处理是否到位
2. 编码指南合规
3. 功能正确性（任务要求、边界情况、潜在 bug）
4. 项目规范（命名、目录、现有模式）
5. 冲突仲裁：按 Phase 0.5.3 规则判定；冲突项明确列出

## 不覆盖的范围

- 🚫 整仓审查（/cr 职责）
- 🚫 安全性深度审查（/cr 的 Phase 6 和 references/security-checks.md 职责）
- 🚫 性能深度分析（本批次未命中瓶颈时跳过）

## 返回格式

```json
{
  "verdict": "pass" | "fail",
  "severe_issues": [
    {"file": "...", "line": ..., "issue": "...", "reason": "..."}
  ],
  "general_issues": [
    {"file": "...", "line": ..., "issue": "...", "suggestion": "..."}
  ],
  "recall_handling": [
    {"recall_title": "...", "handled": true|false, "how": "..."}
  ],
  "conflicts": [
    {"rule_a": "...", "rule_b": "...", "resolution": "..."}
  ]
}
```
```

处理结果：

- `verdict: pass` 且 `severe_issues` 为空 → 进入 2.4
- `verdict: fail` 或 `severe_issues` 非空 → 派 Fix subagent 修复严重问题；重跑 code-reviewer
- 修复循环上限 **3 轮**：仍失败 → 中止，上抛用户，打印历史

**non-trivial 决策同步**：修复涉及新增依赖 / 新类型文件 / 新路由等，先更新 `3-exec-design.md` 再动代码。

### 2.4 批次检查点报告

两项验证通过后输出：

```
📊 检查点：已完成 X/Y 个任务（批次 N）

已完成（本批）：
- [x] T{n1}: ...
- [x] T{n2}: ...
- [x] T{n3}: ...

修改文件：
- src/xxx.ts（新增）
- src/yyy.ts（修改）

验证结果：
- ✅ 类型检查（<typecheck_cmd>）：通过
- ✅ code-reviewer：通过（严重问题 0 / 一般问题 N）

反哺处理情况：
- <recall_title 1> — 已规避 / 已复用 / 已合规 / 显式说明不适用
- ...

冲突项（若有）：
- <rule_a> vs <rule_b>：按 <resolution> 处理

下一批任务预览：
- [ ] T{n4}: ...
- [ ] T{n5}: ...
- [ ] T{n6}: ...

选择操作：
  A. 继续下一批           ← 推荐
  B. 先处理一般问题再继续
  C. 暂停（断点已自动持久化到 4-exec-tasks.md 状态列）
```

AskUserQuestion 等待用户确认后继续 2.1 取下一批。

---

## Phase 3：insights 草稿捕获（按需）

在业务代码执行过程中，若主 Agent 发现**值得沉淀**的洞察，按以下步骤写草稿。

**触发条件**（任一满足即捕获）：

- 代码探索中发现未文档化的模式或约定
- 做出了架构或技术选型决策（不只是「遵循现有模式」）
- 遇到了非显而易见的坑或 workaround
- 发现了性能相关的洞察
- 纠正了代码规范违反且该规范未被记录
- 反哺的某条 tech-memory 被证实**已过期 / 不再适用**（status: outdated）

**不触发**：纯粹按已有文档和模式执行的常规开发。

### 执行步骤

1. Read 插件安装路径下的 `assets/insights/_template.md`
2. 填充占位符：
   - `{{SHORT_TITLE}}`：简短标题（如「RN ref 获取时机在 Fabric 下不适用」）
   - `{{TODAY}}`：今天日期（YYYY-MM-DD）
   - `{{GIT_USER_NAME}}`：`git config user.name` 的值
   - `{{ISSUE_ID}}`：当前迭代的 ISSUE-ID
3. 填充正文四节：
   - `Discovery`：发现了什么
   - `Context`：在什么场景下发现的
   - `Implications`：对项目有什么影响
   - `Candidate Updates`：建议蒸馏后写入哪个文件、写什么内容
4. 若发现**反哺条目过期**，在 `Candidate Updates` 中显式标注：
   ```
   status_should_be: deprecated
   superseded_by: <本次新结论的简述或指向新 insight 的路径>
   ```
5. Write 到 `docs/insights/YYYY-MM-DD-<slug>.md`
   - `<slug>`：标题转小写、空格转 `-`、去除非字母数字，截至 30 字符

### 不变式

- **insights 只由本 Phase 写入**，不在其他 Phase 追加
- frontmatter 的 `source_iteration` 必须指向 `plans/<ISSUE-ID>/`
- `distilled: false`（由后续 `/sdd:distill` 改为 true）
- 反哺过期只在 insights 的 `Candidate Updates` 登记；实际 status 变更由 `/sdd:garden` 落地

---

## Phase 4：业务代码收尾

### 4.1 状态核对

检查 `4-exec-tasks.md`：

- 所有任务状态列 ∈ {`已完成`, `已跳过`}
- 「已跳过」任务必须在任务详情中附有跳过理由注释
- 有任一任务仍为「待执行」/「进行中」 → 回到 Phase 2 继续，不得进 Phase 4.2

### 4.2 用户确认

打印业务代码完成报告：

```
✅ 业务代码完成

Issue: <ISSUE-ID> — <title>
复杂度: {S/M/L}

业务任务：X/X
- [x] T1: ...
- [x] T2: ...
- [⏭️] T3: ...（已跳过：<理由>）

修改文件：
- src/xxx.ts（新增）
- src/yyy.ts（修改）

编码指南加载：
- 项目级硬约束（docs/tech-rule/）：<N 条>
- 通用前端准则（guidelines/react-ts.md）：{已加载 | 已跳过}

反哺处理汇总：
- tech-memory「<标题>」— 已规避
- tech-design「<标题>」— 已复用
- tech-rule「<标题>」— 已合规
- tech-memory「<标题>」— 显式说明不适用（理由：<...>）

批次验证汇总：
- 类型检查（<typecheck_cmd>）：{全部通过 | 跳过（未配置）}
- code-reviewer：全部通过

insights 捕获：
- {N} 条，见 docs/insights/
```

AskUserQuestion 询问用户确认业务代码完成。

### 4.3 下一步分流

读 `1-requirements.md` 的「验证策略」章节：

- **`Playground 复测: skipped`** → 打印：
  ```
  本次迭代未启用 playground 复测。
  下一步：/sdd:verify <ISSUE-ID>
  ```
  **不进 Phase 5**，exec 流程结束。
- **`Playground 复测: enabled`** → 进入 Phase 5（条件检查通过）
  - 若 `plans/<ISSUE-ID>/6-test-tasks.md` 不存在 → 提示「迭代规格不完整，请先跑 `/sdd:plan <ISSUE-ID>` 续做生成 6-test-tasks.md」，中止 Phase 5
  - 若 `plans/<ISSUE-ID>/5-test-design.md` 不存在 → 同上

---

## Phase 5：Playground 搭建（仅启用时执行）

**条件执行**：`1-requirements.md` 验证策略为「启用」且 5/6 文件都存在。

**定位**：仅搭建 playground 入口 + mock 数据，**不执行验证**。实际验证由 `/sdd:verify` 完成（AI 出操作指令 + 用户手动操作 + 用户回传证据）。

> 开源版默认不假设项目有 jest / vitest / playwright 基建，本 Phase 不写 `*.spec.ts` / `*.test.ts` 测试代码；改为搭建可交互的 playground 页面用于后续复测。

### 5.1 读 6-test-tasks.md

解析任务状态列，按 `待执行 / 进行中 / 已完成 / 已跳过` 分类，支持断点续执行（同 Phase 0.4 逻辑）。

### 5.2 派 playground-setup subagent

派 subagent 按清单搭建。Prompt 模板：

```
你是 playground 搭建 subagent。职责是按 plans/<ISSUE-ID>/6-test-tasks.md 搭建 playground 入口 + mock 数据，用于后续 /sdd:verify 的可交互复测。

## 输入

- 迭代目录：plans/<ISSUE-ID>/
- 5-test-design.md 内容：<含 Playground 配置 + 验证用例清单>
- 6-test-tasks.md 内容：<任务清单>
- 1-requirements.md 内容：<需求 + 验证策略>
- 3-exec-design.md 内容：<技术设计>
- 反哺 tech-rule 条目：<recall_context.hit_rules 中与 playground 相关的硬约束>
- 项目类型：<project_type>

## 核心原则

- **只搭建 playground，不跑测试**（验证由 /sdd:verify 在用户手动操作下完成）
- **playground 位置独立**：放在项目根目录 `playground/<ISSUE-ID>/`，与业务代码隔离
- **playground 是临时资产**：验证通过后由 PT-CLEANUP 任务清理，不提交到主分支
  （建议用户在 .gitignore 加入 `playground/` 模式；若已加则跳过此提示）
- 每个 playground 入口只关联当次迭代的验证用例，不跨迭代复用
- Mock 数据严格按 5-test-design.md 的「Mock 策略」和「数据准备」实现
- 禁止产出 *.spec.ts / *.test.ts / *.e2e.ts 形式的测试代码（与开源版默认假设不符）

## 执行步骤

1. 按 6-test-tasks.md 中 `待执行` / `进行中` 的任务顺序逐一完成：
   - Read 5-test-design.md 的「Playground 配置」章节确认路径、启动命令、mock 策略
   - Read 对应业务代码文件（入口组件 / hooks / service，理解集成点）
   - 搭建 `playground/<ISSUE-ID>/` 下的入口文件：
     - 入口（index.tsx / index.ts / main.ts 按项目类型）
     - mock 数据（mocks.ts / fixtures 目录）
     - 场景切换控制（按 5-test-design 的「数据准备」支持多场景）
   - 在入口页面/脚本暴露关键操作按钮/输入/路由切换，方便后续 /sdd:verify 按验证用例清单逐条触发

2. 每完成一个 PT-* 任务：
   - Edit 6-test-tasks.md，将该任务状态列改为 `已完成`
   - TodoWrite 同步

3. 不执行 playground（不跑 dev server / 模拟器），启动命令的执行由 /sdd:verify 负责

4. **PT-CLEANUP 任务保持 `待执行` 状态**，由 /sdd:verify 在全部验证通过后触发清理

## 禁止

- 🚫 不写 *.spec.ts / *.test.ts / *.e2e.ts 测试代码
- 🚫 不引用 jest / vitest / react-testing-library / playwright 等测试框架的 API
- 🚫 不把 playground 放到 src/ 下或与业务代码混合（必须在独立的 playground/<ISSUE-ID>/）
- 🚫 不修改业务代码以配合 playground（playground 应适配业务代码；反之则业务代码可能有问题，回到 Phase 2 修复）
- 🚫 不在本 Phase 执行 PT-CLEANUP（由 /sdd:verify 触发）
- 🚫 不调用外部自动化工具（/sdd:verify 也是「AI 出指令 + 用户手动操作」的模式，不依赖 chrome-devtools / ios-simulator 等）

## 返回

```json
{
  "generated_files": ["playground/<ISSUE-ID>/index.tsx", "playground/<ISSUE-ID>/mocks.ts", "..."],
  "completed_tasks": ["PT-SETUP", "PT-MOCK-1", "PT-UI-1"],
  "skipped_tasks": [],
  "blocked_tasks": [],
  "cleanup_task_pending": true,
  "playground_location": "playground/<ISSUE-ID>/",
  "gitignore_hint_needed": true | false
}
```
```

### 5.3 Phase 5 不做强制验证

playground 搭建完成后**不自动执行 tsc**（playground 代码变更不进主分支，不纳入业务代码的验证门禁）。真正的可用性验证在 `/sdd:verify` 完成。

### 5.4 Phase 5 完成报告

```
✅ Playground 搭建完成

位置: playground/<ISSUE-ID>/（临时资产，不进主分支）

已完成任务：
- [x] PT-SETUP: 创建目录 + 入口
- [x] PT-MOCK-1: ...
- [x] PT-UI-1: ...
- [ ] PT-CLEANUP: 待 /sdd:verify 全部验证通过后触发

生成文件：
- playground/<ISSUE-ID>/index.tsx
- playground/<ISSUE-ID>/mocks.ts
- ...

{若 gitignore_hint_needed = true:}
⚠️ 检测到 .gitignore 未包含 `playground/` 模式；建议手动添加以防误提交：
   echo 'playground/' >> .gitignore

下一步：
- 代码验证：/sdd:verify <ISSUE-ID>
  （启动 playground → 用户手动复测 → 生成报告 → 清理 playground）
```

---

## 遇阻处理（横切，任何 Phase 触发）

遇到以下情况**立即停止**：

- 需求描述不清楚（发现 1-requirements.md 有矛盾或缺失） → 回到 `/sdd:plan` 更新需求
- 设计文档缺失（3-exec-design.md 某章节为占位） → 回到 `/sdd:plan` 续做
- 连续验证失败超过 3 轮（Phase 2.3 的 tsc 或 code-reviewer）
- code-reviewer 发现严重问题且修复循环上限仍失败
- Phase 5 发现 playground 无法通过是指向业务代码问题（应回 Phase 2 修复，不应在 Phase 5 绕开）

停止后：

1. 在对应任务清单底部的「阻塞记录」章节记录问题（Phase 2 阻塞 → 写入 `4-exec-tasks.md`；Phase 5 阻塞 → 写入 `6-test-tasks.md`）
2. 明确告知用户阻塞原因和历史尝试
3. 提供解决建议：
   - 需求问题 → `/sdd:plan <ISSUE-ID>` 进入续做模式
   - 设计问题 → 先改 `3-exec-design.md` 再回 Phase 2
   - 业务代码问题 → 回到 Phase 2 修复后再进 Phase 5

---

## 快捷操作

| 命令          | 说明                                         |
| ------------- | -------------------------------------------- |
| `继续`        | 继续下一批任务                               |
| `跳过 <任务>` | 跳过指定任务（在 4-exec-tasks.md 注释理由）  |
| `暂停`        | 保存进度，稍后继续（状态列已自动持久化）     |
| `查看进度`    | 显示 4-exec-tasks.md / 6-test-tasks.md 汇总 |
| `重新探索`    | 强制重跑 Phase 1（代码探索）                 |
| `修复问题`    | 处理 code-reviewer 发现的一般问题            |

---

## 禁止事项

- ❌ 不得跳过 Phase 0.5 编码指南加载（两层必须依次加载，冲突按仲裁规则处理）
- ❌ 不得默默忽略 `3-exec-design.md` 的「参考历史知识」（对每条必须正面处理或显式说明不适用）
- ❌ 不得在批次验证失败时跳到下一批（Phase 2.3 是硬门禁）
- ❌ 不得关闭 / 删除 / 弱化已有测试来换取类型检查或 code-reviewer 审查通过（修复要动根因，不能动测试）
- ❌ 不得在未更新 `3-exec-design.md` 的情况下做 non-trivial 技术决策（新增依赖 / 新类型 / 新路由等）
- ❌ 不得在 Phase 5 产出 `*.spec.ts` / `*.test.ts` / `*.e2e.ts` 测试代码（开源版默认不假设测试基建）
- ❌ 不得在 Phase 5 启动 dev server / 模拟器（启动归 `/sdd:verify`）
- ❌ 不得在 Phase 5 把 playground 放到 `src/` 下或与业务代码混合（必须在独立的 `playground/<ISSUE-ID>/`）
- ❌ 不得在 Phase 5 修改业务代码以配合 playground（反向说明业务代码有问题，回 Phase 2 修复）
- ❌ 不得在 Phase 5 执行 PT-CLEANUP（清理由 `/sdd:verify` 全部验证通过后触发）
- ❌ 不得将 `playground/` 目录提交到主分支（建议项目 `.gitignore` 包含 `playground/`；commit 时主 Agent 会二次把关）
