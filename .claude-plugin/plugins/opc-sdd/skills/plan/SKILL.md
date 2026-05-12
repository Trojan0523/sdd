---
name: plan
description: 【SDD 工作流】基于 issue 创建迭代规格目录（plans/<ISSUE-ID>/）。支持 github/gitlab/local 三种 issue 来源（由 dev-workflow.local.md 决定）。内嵌需求讨论 → 复杂度判定 → 按关键词路由的反哺检索 → 技术设计 → 任务拆分 →（可选）可验证设计的完整流程。幂等续做。触发条件：用户说 /sdd:plan、创建 SDD 规格、基于 issue 要求规划需求时使用。
argument-hint: "<issue>"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, Agent, TodoWrite
---

# /sdd:plan — 迭代规格生成器

基于 issue 生成完整的迭代规格目录 `plans/<ISSUE-ID>/`。**零参数**（除 issue 外），所有分支决策通过交互询问；**幂等续做**，多次运行不覆盖已有文件。

## 产出

```
plans/<ISSUE-ID>/
├── 1-requirements.md      必选（含「验证策略」章节）
├── 2-research.md          仅复杂（L）迭代
├── 3-exec-design.md       必选（简单迭代内容简练；含「参考历史知识」章节）
├── 4-exec-tasks.md        必选（状态列：待执行/进行中/已完成/已跳过）
├── 5-test-design.md       可选（启用 playground 复测时：可验证设计 + playground 配置）
└── 6-test-tasks.md        可选（启用 playground 复测时：playground 搭建任务清单）
```

## 核心原则

- **零参数 + 幂等续做**：用户多次跑 `/sdd:plan <issue>` 不重复生成已有文件，按阶段探测补齐
- **反哺检索在需求讨论后、技术设计前**（硬性顺序）：需求阶段不引入历史知识干扰
- **命中必须注入**：反哺命中的条目必须写入 `3-exec-design.md` 的「参考历史知识」章节
- **插件隔离**：plan 阶段**禁止**写入 `docs/tech-*`（反哺库写入走 `/sdd:distill`）
- **一次一问**：复杂度、续做、反哺筛选都用 AskUserQuestion，避免信息过载

---

## Phase 0：读配置 + 解析 issue

### 0.1 读项目配置

1. Read `.claude/dev-workflow.local.md`
   - 文件不存在 → 提示用户先执行 `/sdd:init` 或手动创建，终止流程
2. 解析 frontmatter，提取以下字段：
   - `project_name`
   - `project_type`
   - `issue_source`（github / gitlab / local）
   - `github_repo`（`issue_source: github` 时必填，格式 `owner/repo`）
   - `gitlab_project` / `gitlab_host`（`issue_source: gitlab` 时必填）

### 0.2 按 adapter 解析用户输入

按 `issue_source` 读取对应 adapter 文件（路径为当前插件安装路径下的 `adapters/issue-source/<source>.md`）：

| issue_source | adapter 文件 |
| --- | --- |
| `github` | `adapters/issue-source/github.md` |
| `gitlab` | `adapters/issue-source/gitlab.md` |
| `local` | `adapters/issue-source/local.md` |

按 adapter 的「解析用户输入」和「取 issue 详情」两节指令执行：

- 主 Agent Read adapter 文件后，按文件中描述的 bash 命令或解析规则执行
- 若 adapter 声明的前置条件不满足（如 `gh` 未安装、`GITLAB_TOKEN` 未设置），按 adapter 的「错误处理」节处理并终止

### 0.3 得到归一化 issue 字段

adapter 执行后输出统一结构：

```yaml
id: <ISSUE-ID>             # 如 gh-123 / gl-456 / local-<slug>-YYMMDD
title: <issue 标题>
description: <issue 正文>
labels: [...]
assignee: <username 或 null>
url: <issue 原文链接 或 空字符串>
```

记为 `{issue}`，供后续所有 Phase 使用。

### 0.4 续做判定

检查 `plans/<issue.id>/` 是否存在：

- **不存在** → 新建目录，进入 Phase 1 全新跑
- **已存在** → 进入**续做模式**：
  - `ls plans/<issue.id>/` 扫描已存在文件
  - 对 1~6 号文件，已存在则跳过对应 Phase 的生成（读取用于上下文），不存在则走正常生成
  - 在 Phase 1/4 开头向用户展示"检测到以下文件已存在，将跳过生成"清单
  - 用户若要求重跑某阶段 → AskUserQuestion 二次确认后覆盖

---

## Phase 1：需求讨论

目标：产出 `plans/<issue.id>/1-requirements.md`。

### 1.1 展示理解

基于 `{issue.title}` + `{issue.description}` + `{issue.labels}`，向用户输出一段「我理解的需求」：

```
## 我理解的需求

- 业务目标：<一句话概括>
- 关键功能点：
  - <FR-1>
  - <FR-2>
- 边界条件：<从 description 里读出的约束>
- 涉及模块（推测）：<根据 labels / 关键词猜测>
```

### 1.2 核对（AskUserQuestion）

逐一询问（不合并提问）：

1. 业务目标是否正确？
2. 是否有隐性需求未在 issue description 中描述？
3. 验收标准（功能性）有哪些？用 Given-When-Then 或可验证清单形式描述

### 1.3 生成 1-requirements.md

使用以下模板（**「验证策略」章节在 Phase 4.4 才填**）：

```markdown
# <title>

## Issue
- ID: <issue.id>
- 链接: <issue.url 或 "本地手写">
- Assignee: <issue.assignee 或 "未指派">
- Labels: <issue.labels>

## 背景
<从 issue.description 提炼的业务背景>

## 业务目标
- <G-1>
- <G-2>

## 验收标准
- [ ] Given ... When ... Then ...
- [ ] ...

## 验证策略
（Phase 4.4 填）
```

### 1.4 续做处理

若 `1-requirements.md` 已存在 → Read 并展示摘要，询问用户是否修订（A 保留原样 / B 局部修订 / C 全部重生成）。默认 A。

---

## Phase 2：复杂度判定

### 2.1 硬规则自动判定

按以下顺序扫描，命中即升级，不再下调（判据 3 在 Phase 3 反哺后回补）：

1. **判据 1**：`{issue.title}` / `{issue.description}` / `{issue.labels}` 含关键词：
   - 中文：「迁移」「重构」「新模块」「架构」
   - 英文：`refactor` / `migrate` / `architecture`
   - 命中 → `level = L`
2. **判据 2**：issue 涉及 **≥ 2 个包/工作区**（通过 `git diff --stat` 预测涉及路径，或由用户声明）
   - 命中 → `level ≥ M`
3. **判据 3**（Phase 3 反哺后回补）：反哺命中 `status: active` 的 tech-memory 且 tag 交集 ≥ 1
   - 命中 → `level ≥ M`
4. **默认**：未命中任何硬规则 → LLM 按下表判断

### 2.2 LLM 判据表

| 级别 | 典型场景 |
| --- | --- |
| **S** | bug 修复 / UI 微调 / 配置变更 / 单文件改动 |
| **M** | 新页面 / 新 hook / 标准 CRUD / 单端改动 |
| **L** | 新模块 / 架构变更 / 三方集成 / 迁移 |

### 2.3 展示依据 + AskUserQuestion

```
## 复杂度判定

自动判定：**{level}**（S/M/L）

判定依据：
- {硬规则命中清单}
- {LLM 理由}

请确认：
  A. 保持 {level}       ← 推荐
  B. 降为 {lower}
  C. 升为 {higher}
```

记录最终 `{level}` 供后续阶段使用。

---

## Phase 3：反哺检索（按关键词路由）★

**输入源是 Phase 1 产出的 `1-requirements.md` + `{issue}`。** 此时关键词已澄清。

**硬性顺序**：本 Phase 必须在 Phase 2 之后、Phase 4 之前执行；不允许跳过（`docs/` 不存在时走兜底，见 3.6）。

### 3.1 路由规则（三条硬编码规则）

默认总是读 `tech-memory-overview.md`（命中率最高），按下表扩读：

| 关键词（在 `{issue.title}` + `{issue.description}` + `{issue.labels}` + `1-requirements.md` 中检测） | 扩读 overview |
| --- | --- |
| `performance` / `bundle` / `render` / 性能 / 渲染 | `tech-rule-overview.md` + `tech-design-overview.md` |
| `refactor` / `migrate` / `architecture` / 重构 / 迁移 / 架构 | 所有 overview（tech-memory + tech-arch + tech-design + tech-rule） |
| `new feature` / `create` / 新功能 / 新增 | `tech-design-overview.md` |

路由结果记为 `{selected_overviews}`，未选中的记为 `{skipped_overviews}`（供用户选 E 扩大范围用）。

### 3.2 检索步骤

1. `Glob docs/*-overview.md`：若零命中 → 走 3.6 兜底
2. Read `{selected_overviews}` 中存在的 overview 文件
3. 提取检索关键词：
   - `{issue.title}` 分词
   - `{issue.description}` 中的业务术语
   - `{issue.labels}`
   - 1-requirements.md 中的功能点和模块名
4. 对索引条目按三维匹配打分：
   - tag 精确匹配：+3
   - module 精确匹配：+3
   - 标题含关键词：+2
   - 摘要含关键词：+1
5. 过滤 `status: deprecated` / `status: superseded` 条目
6. 合并各 overview 命中，按得分排序取 Top 10
7. Read Top 10 条目对应的子文件（仅这几个，不全读）

记为 `{hit_list}`。

### 3.3 命中展示（AskUserQuestion）

```
## 📚 反哺检索命中 N 条

本次读取范围：{selected_overviews}（共 X 个）
未读 overview：{skipped_overviews}（共 Y 个）
触发路由：{命中的路由规则}

### 技术记忆（tech-memory）· N1 条
- [RN New Arch 迁移踩坑](docs/tech-memory/xxx.md) — 得分 7
  > Fabric 下 ref 获取时机变化...
- ...

### 技术设计（tech-design）· N2 条
- ...

### 技术规范（tech-rule）· N3 条
- ...

请选择：
  A. 全部纳入技术设计参考                    ← 推荐
  B. 逐条筛选（让我对每条说是/否）
  E. 扩大范围——把未读 overview 也纳入检索（当前结果不足时使用）
```

选项说明：

- **A**：`{hit_list}` 全部进入 `{recall_context}`
- **B**：对每条 AskUserQuestion 单独询问，用户勾选的条目进入 `{recall_context}`
- **E**：`{selected_overviews} ∪= {skipped_overviews}`，回到 3.2 重跑

### 3.4 回补复杂度（Phase 2 判据 3）

若 `{recall_context}` 含任一 `status: active` 的 tech-memory 条目，且该条目的 tag 与 `{issue}` 关键词交集 ≥ 1：

- 当前 `{level}` == S → 提升到 M
- 当前 `{level}` ≥ M → 不变

提升时 AskUserQuestion 二次确认用户是否接受。

### 3.5 构造 recall_context

```json
{
  "hit_memories": [
    {"title": "...", "path": "docs/tech-memory/...", "summary": "...", "content": "..."}
  ],
  "hit_designs": [...],
  "hit_rules": [...]
}
```

供 Phase 4 写入 `3-exec-design.md` 的「参考历史知识」章节。

### 3.6 兜底：docs/ 不存在或零命中

- `Glob docs/*-overview.md` 零命中 → 输出：
  ```
  ⚠️ 未检测到 docs/ 知识库（可能 /sdd:init 未执行）。
  本次跳过反哺检索。建议后续执行 /sdd:init 建立索引。
  ```
  记 `{recall_context} = {hit_memories: [], hit_designs: [], hit_rules: []}`，继续 Phase 4（在 3-exec-design.md「参考历史知识」章节写入"无命中 / 知识库未初始化"）
- 有 overview 但零命中 → 正常进入 Phase 4，「参考历史知识」章节写入"本次无相关历史知识"

---

## Phase 4：技术设计

**前置硬性检查**：Phase 3 必须已完成（`{recall_context}` 已构造或明确为兜底值），且用户对反哺结果已达成一致（选了 A/B/E 任一）。否则不进入 Phase 4。

### 4.1 复杂迭代（L）先生成 2-research.md

仅当 `{level} == L` 时生成。模板：

```markdown
# <title> — 技术调研

## 调研目标
<本次要研究的关键问题>

## 方案对比

| 维度 | 方案 A | 方案 B |
| --- | --- | --- |
| ... | ... | ... |

## 数据流示意
<Mermaid 图 或 文字>

## 错误处理
<异常场景与兜底>

## 性能预估
<若相关>

## 推荐方案
<一句话>

## 风险与约束

## 参考资料
```

### 4.2 生成 3-exec-design.md（所有档位必生成）

使用以下模板，**「参考历史知识」章节必写**（反哺命中的条目逐条列出；零命中则写"本次无相关历史知识"）：

```markdown
# <title> — 技术设计

## 复杂度
{S/M/L}

## 总体方案
<S：100-200 字概览 | M：标准段落 + 关键决策 | L：详尽描述 + 链接到 2-research.md>

## 参考历史知识
<Phase 3 命中条目，逐条列出；/sdd:exec Phase 0.5 会检查并要求在实现中正面处理>

### 来自 tech-memory（踩坑经验，必须正面处理）
- [标题](相对链接) — 摘要：<...>；本次处理方式：<如何规避/利用>
- ...

### 来自 tech-design（可复用资产）
- [标题](相对链接) — 复用点：<具体如何复用>

### 来自 tech-rule（硬约束）
- [标题](相对链接) — 适用范围：<...>

（若本次无命中，写：本次无相关历史知识 / 知识库未初始化）

## 数据模型
<类型定义 / 表结构 / 接口契约的变更点>

## 接口变更
<对外暴露的接口改动 或 "无对外变更">

## 测试点
<关键的验证点清单，供 /sdd:verify 参考>
```

### 4.3 生成 4-exec-tasks.md

任务粒度按档位：S 档 3-8 个、M 档 8-15 个、L 档 15+。模板：

```markdown
# <title> — 开发任务清单

## 任务总览

| # | 任务 | 状态 | 涉及文件 |
| --- | --- | --- | --- |
| T1 | ... | 待执行 | ... |

## 详细任务

### T1: <任务标题>
- 状态: 待执行
- 目标: <做什么>
- 涉及文件: <修改/新增>
- 验收: <如何验证>
- 关联: <依赖 T0 / 无>

### T2: ...
```

**状态列值约定**：`待执行` / `进行中` / `已完成` / `已跳过`。这是 `/sdd:exec` 断点续执行读取的唯一来源。

### 4.4 填回 1-requirements.md 的「验证策略」章节

读 `.claude/dev-workflow.local.md` 的 `playground_enabled` 字段（值域：`auto` / `always` / `never`），按下表决策：

| 档位 | playground_enabled | 决策 |
| --- | --- | --- |
| S | auto | ⏭️ 跳过（默认） |
| S | always | ✅ 启用 |
| S | never | ⏭️ 跳过 |
| M | auto | ❓ AskUserQuestion 让用户决定 |
| M | always | ✅ 启用 |
| M | never | ⏭️ 跳过 |
| L | auto | ✅ 启用（默认） |
| L | always | ✅ 启用 |
| L | never | ⏭️ 跳过 |

记最终决策为 `{playground_strategy} ∈ {enabled, skipped}`。

将决策写入 `1-requirements.md` 末尾的「验证策略」章节（替换 Phase 1 留下的占位）：

```markdown
## 验证策略

- Playground 复测: {enabled / skipped}
- 决策依据: 复杂度 {level} + playground_enabled={auto/always/never}
- 决策时间: YYYY-MM-DD

{若 skipped：}
- 跳过理由: {默认策略 / 用户显式选择}
- 补偿措施: /sdd:verify 结束前要求用户明确回复「已人工自测完成」作为 gate

{若 enabled：}
- playground 目录: playground/<issue.id>/（临时资产，不进主分支）
- 验证方式: /sdd:verify 启动 playground → 用户逐条操作 → 回传证据 → AI 判定
```

此章节是 Phase 5、`/sdd:exec` Phase 5、`/sdd:verify` 的共同决策来源。

**硬性要求**：`1-requirements.md` 的「验证策略」章节必须写完后，Phase 4 才算完成。

---

## Phase 5：可选生成 5-test-design.md / 6-test-tasks.md

**条件执行**：仅当 Phase 4.4 决策 `{playground_strategy} == "enabled"` 时执行。否则跳过本 Phase，在 Phase 6 汇总明示"本次迭代未启用 playground 复测"。

本 Phase **不写单元/集成测试**（开源版默认不假设项目有 jest/vitest 基建），产出方向是 playground 可交互验证。

### 5.1 生成 5-test-design.md

模板：

```markdown
# <title> — 可验证设计

## 复杂度
{S/M/L}

## 验证范围
- 需要验证的功能点：<对应 1-requirements.md 的验收标准>
- 跳过的部分及原因：<列表>

## Playground 配置

- 入口目录: playground/<issue.id>/（临时资产，不进主分支）
- 项目类型: <Web 独立路由 / RN 独立 screen / Node 脚本 / 其他>
- 启动命令: <按项目补，如 `yarn dev` / `yarn ios` / 自定义 verify_cmd>
- Mock 策略:
  - 后端 API: <固定 fixture / 环境变量切换 / MSW（若已接入）>
  - 状态初始值: <默认 store / props / context>
  - 时间/随机数: <是否冻结及如何冻结>
- Mock 数据场景:
  - <场景 1>：<说明>
  - <场景 2>：<说明>

## 验证用例清单

| # | 验收标准 | 操作步骤 | 预期结果 | 证据类型 |
| --- | --- | --- | --- | --- |
| V1 | <文字> | 1. 打开 /xxx<br>2. 点击 yyy | 跳转 /aaa + 出现 "bbb" | 截图 |
| V2 | ... | ... | ... | 截图 + 控制台 |

## 验证方式

AI 仅产出操作清单和预期结果，**不调用外部自动化工具**。实际操作与证据采集由用户完成，AI 基于用户回传证据判定通过/失败。

## 参考规范
<引用 recall_context.hit_rules 中的相关规范（如有）>
```

### 5.2 生成 6-test-tasks.md

模板（任务命名以 `PT-` 开头区别于业务任务）：

```markdown
# <title> — Playground 搭建任务清单

## 任务总览

| # | 任务 | 状态 | 覆盖用例 |
| --- | --- | --- | --- |
| PT-SETUP | 创建 playground 目录 + 入口文件 + 依赖注入 | 待执行 | — |
| PT-MOCK-1 | 准备 mock 数据：<场景 1> | 待执行 | V1-V2 |
| PT-UI-1 | playground UI 入口：<功能 A> | 待执行 | V1 |
| PT-CLEANUP | 验证通过后清理 playground（不提交） | 待执行 | — |

## 详细任务

### PT-SETUP
- 状态: 待执行
- 目标: 建立 playground/<issue.id>/ 目录 + index 入口 + 必要依赖
- 文件: 新增
- 验收: 启动命令后入口可访问，渲染无报错

### PT-MOCK-<N>
- 状态: 待执行
- 目标: <准备什么 mock 数据>
- 文件: playground/<issue.id>/mocks/<场景>.ts
- 覆盖用例: <V?>
- 验收: 入口页可切换到该场景

### PT-UI-<N>
- 状态: 待执行
- 目标: <暴露什么交互入口>
- 文件: playground/<issue.id>/<feature>.tsx
- 覆盖用例: <V?>
- 验收: 可按用例步骤操作

### PT-CLEANUP
- 状态: 待执行（/sdd:verify 全部通过后执行）
- 目标: 删除 playground/<issue.id>/ 目录
- 文件: 删除
- 验收: git status 不含 playground 变更
```

状态列值与 `4-exec-tasks.md` 一致：`待执行` / `进行中` / `已完成` / `已跳过`。

---

## Phase 6：收尾

### 6.1 TodoWrite 更新

将本次 plan 的所有 Phase 标记为已完成，遗留项（如用户推迟决定的开放问题）作为新 todo 留存。

### 6.2 打印汇总

```
# ✅ 迭代规格已生成

**Issue**: <issue.id> — <title>
**来源**: <github / gitlab / local>
**复杂度**: {S/M/L}
**验证策略**: {Playground 复测：启用 / 跳过}

## 产出文件
- plans/<issue.id>/1-requirements.md
- plans/<issue.id>/2-research.md  （仅 L）
- plans/<issue.id>/3-exec-design.md
- plans/<issue.id>/4-exec-tasks.md  （{task_count} 个任务）

{若启用 playground：}
- plans/<issue.id>/5-test-design.md  （{case_count} 个验证用例）
- plans/<issue.id>/6-test-tasks.md   （{pt_count} 个 playground 任务 + PT-CLEANUP）

{若跳过 playground：}
> ⏭️ 本次迭代未启用 playground 复测（复杂度 {level}，{默认策略 / 用户选择跳过}）。
> /sdd:verify 将仅执行 tsc + 代码审查，并在结束前要求用户回复「已人工自测完成」。

## 知识反哺
命中历史条目 {hit_count} 条，已注入 3-exec-design.md「参考历史知识」章节：
- tech-memory: {n1} 条
- tech-design: {n2} 条
- tech-rule:   {n3} 条

实现时请正面处理每一条（/sdd:exec Phase 0.5 会强制检查）。

## 下一步
- 开发执行：/sdd:exec <issue.id>
- 查看任务：cat plans/<issue.id>/4-exec-tasks.md
```

---

## 常见异常与处理

| 异常 | 处理 |
| --- | --- |
| `.claude/dev-workflow.local.md` 不存在 | 提示用户先跑 `/sdd:init`，中止 |
| adapter 前置条件不满足（如 `gh` 未安装） | 按 adapter「错误处理」节提示，中止 |
| issue 详情拉取失败 | 询问用户是否作为「手写标题」继续（走 local adapter 路径） |
| `docs/` 不存在 | Phase 3 走兜底：跳过检索，在 3-exec-design.md 注明"知识库未初始化" |
| 反哺命中 0 条 | 正常进入 Phase 4，「参考历史知识」章节写"本次无相关历史知识" |
| 续做时发现文件内容与 issue 严重偏差 | 询问用户 A 保留 / B 以 issue 为准重生成 |

---

## 禁止事项

- ❌ **不得跳过反哺检索**（Phase 3 是硬性流程；`docs/` 不存在时走兜底也算"已执行"）
- ❌ **不得在 plan 阶段写入 `docs/tech-*`**（反哺库写入走 `/sdd:distill`；本 Phase 只读不写）
- ❌ **反哺命中未达成一致前不进 Phase 4**（用户必须选 A/B/E 之一）
- ❌ **验证策略决策未写入 `1-requirements.md` 前不算 Phase 4 完成**
- ❌ **不得在 plan 阶段生成/修改任何代码**（写代码是 `/sdd:exec` 的职责）
- ❌ **不得跳过 `3-exec-design.md` 的「参考历史知识」章节**（即使零命中也要显式写明"无相关历史知识"，供 `/sdd:exec` Phase 0.5 检查）
