---
name: verify
description: 【SDD 工作流】代码验证 + 迭代复盘：对 /sdd:exec 完成的改动执行质量门禁——git 状态检查 → 代码审查（走 review_target adapter）→ 类型检查 → Lint → 测试（playground 复测或 test_cmd）→ 迭代复盘（三层对话，产出 7-review.md）。失败触发 3 轮修复循环（禁止降低验收标准），产出 code-review-*.md + test-report-*.md 写入 plans/<ISSUE-ID>/。触发条件：用户说 /sdd:verify、SDD 代码验证、SDD 迭代复盘时使用。
argument-hint: "[ISSUE-ID] [--skip-review]"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, Agent, TodoWrite
---

# /sdd:verify — 代码验证 + 迭代复盘

在 `/sdd:exec` 完成后执行完整质量门禁 + 迭代复盘，生成代码审查、测试与复盘报告。质量门禁通过后自动进入结构化复盘对话，产出 `7-review.md`；复盘阶段不直接写 `docs/tech-*`，所有可沉淀条目登记到「待蒸馏候选」表，由用户后续手动 `/sdd:distill` 消费。

## 核心原则

- **硬性门禁**：git 状态异常 → 阻断；代码审查严重问题 → 阻断；typecheck / lint / 测试任一失败 → 阻断
- **禁止弱化测试换通过**：修复不得删除测试、跳过用例、弱化断言、关闭 lint 规则
- **修复循环上限 3 轮**：超过上抛给用户，不无限循环
- **阻断性步骤优先**：git 状态异常时直接终止，不浪费后续计算
- **独立 Lint phase**：Lint 独立于代码审查，由 `lint_cmd` 驱动（开源版独有，不合并进 Phase 3）
- **报告多轮累积**：每次运行生成带时间戳的新 `code-review-*.md` / `test-report-*.md`，不覆盖历史
- **复盘不自动冒泡**：三层对话中判定"值得蒸馏"的条目写入 `7-review.md` 的「待蒸馏候选」表，由用户后续 `/sdd:distill` 消费；复盘阶段**不**直接写 `docs/tech-*`

---

## Phase 1：Git 状态检查（🚫 阻断性）

执行以下检查，任一命中立即中止并输出阻断报告到 Console（不产出 code-review 文件，节省 IO）：

### 1.1 主分支且有未提交

```bash
git branch --show-current                 # 若为 main / master
git status --porcelain                    # 若有输出
```

→ 中止，提示用户切到 feature 分支或先提交。不允许在主分支验证。

### 1.2 合并冲突

```bash
git status --porcelain | grep -E '^(UU|AA|DD|AU|UA|UD|DU)'
```

有输出 → 中止，提示用户先解决合并冲突。

### 1.3 落后主分支

```bash
git fetch origin main 2>/dev/null || git fetch origin master 2>/dev/null
git rev-list HEAD..origin/main 2>/dev/null || git rev-list HEAD..origin/master 2>/dev/null
```

有输出 → 中止，提示用户先 `git pull --rebase` 再重跑 verify。

### 阻断输出格式

```
🚫 /sdd:verify 已中止（Git 状态检查未通过）

阻断原因：<1.1 / 1.2 / 1.3 对应描述>
建议动作：<切 feature 分支 / 解冲突 / git pull --rebase>

修复后请重新执行 /sdd:verify。
```

---

## Phase 2：读迭代上下文

### 2.1 定位迭代目录

按以下优先级：

1. `$ARGUMENTS` 显式传入 ISSUE-ID → 使用 `plans/<ISSUE-ID>/`
2. 从当前 git 分支名提取（若分支名形如 `PROJ-123` / `feature/PROJ-123-*`）
3. 扫 `plans/` 下所有目录，取「最近修改时间」的迭代
4. 仍无法确定 → `AskUserQuestion` 列出候选让用户选

记录为 `{iter_dir}`。

### 2.2 读配置

Read `.claude/dev-workflow.local.md`，提取：

- `project_name`
- `review_target`（github-pr / gitlab-mr / local-diff）
- `typecheck_cmd`
- `lint_cmd`
- `test_cmd`
- `typecheck_timeout`（可选，默认 120 秒）

文件不存在 → 终止，提示先执行 `/sdd:init`。

### 2.3 读 spec 文档

从 `{iter_dir}` 读取：

- `1-requirements.md`（必须，含验证策略）
- `3-exec-design.md`（必须，含「参考历史知识」反哺记录）
- `4-exec-tasks.md`（必须，检查未完成任务）
- `5-test-design.md`（可选，启用 playground 时必须）
- `6-test-tasks.md`（可选，启用 playground 时必须）

### 2.4 前置检查

- `1-requirements.md` / `3-exec-design.md` / `4-exec-tasks.md` 任一缺失 → 终止，提示先跑 `/sdd:plan` + `/sdd:exec`
- `4-exec-tasks.md` 中「待执行」或「进行中」状态任务数 > 0 → 终止，提示先跑 `/sdd:exec` 完成
- 启用 playground 但 `5-test-design.md` / `6-test-tasks.md` / `playground/<ISSUE-ID>/` 缺失 → 终止，提示补齐

---

## Phase 3：代码审查

### 3.1 选 adapter

读 `review_target`，按值加载对应 adapter：

| review_target | adapter 文件 |
| --- | --- |
| `github-pr` | `.claude-plugin/plugins/opc-sdd/adapters/review-target/github-pr.md` |
| `gitlab-mr` | `.claude-plugin/plugins/opc-sdd/adapters/review-target/gitlab-mr.md` |
| `local-diff` | `.claude-plugin/plugins/opc-sdd/adapters/review-target/local-diff.md` |

未配置或值非法 → 提示用户补齐 `dev-workflow.local.md`，终止。

### 3.2 取变更范围

按 adapter 的取材方式获取 diff / changed_files。`/sdd:verify` 默认形态：

- local-diff：`git diff origin/<main>...HEAD`（本迭代累积改动）
- github-pr / gitlab-mr：取对应 PR/MR 的 unified diff

### 3.3 历史审查检测

```bash
ls {iter_dir}/code-review-*.md 2>/dev/null
```

- 0 份 → 首次审查（`{review_mode}` = `first`）
- ≥ 1 份 → 跟进审查（`{review_mode}` = `followup`），读最新一份提取「严重 / 中等」遗留问题作为本轮对照项

### 3.4 执行审查

**与 `/cr` 的关系**：`/sdd:verify` Phase 3 **内部直接调用审查引擎**（主 Agent 按 adapter + references/ 执行审查流程），**不通过 `/cr` 命令**——避免跨 skill 循环调用。审查标准同源，共用 `references/frontend-check.md` / `language-checks.md` / `security-checks.md`。

主 Agent 按以下顺序执行审查：

1. **前置上下文**：读 `3-exec-design.md` 的「参考历史知识」章节，提取反哺 `{recall_context}`；读 `1-requirements.md` 的验收标准
2. **逐文件审查**：对每个 changed file，按 `references/language-checks.md` 做语言级检查（TS/JS 通用代码质量 + 类型安全 + 死代码 / 无用 import / TODO）
3. **前端规范检查**：按 `references/frontend-check.md` 做前端 9 项必查（loading/error/empty 四态 / 异步清理 / 列表虚拟化 / memo / XSS / 安全边界 / Hook 薄 / 单一职责 / TypeScript 严格）+ React/Next 规范
4. **安全检查**：按 `references/security-checks.md` 做敏感字段 / 鉴权 / 注入 / 密钥泄露检查
5. **反哺知识验证**（必填）：对每条 `{recall_context}` 反哺条目，明确标注：
   - ✅ 已应用（位置：文件:行号）
   - ❌ 未应用（理由：<…>）
   - ⚠️ 本次发现过期（登记到 Phase 8 的反哺过期表）
6. **跟进模式对比**（仅 followup）：对上轮 `{prev_issues}` 每条标注「✅ 已修复 / ❌ 未修复 / 🚧 部分修复」

### 3.5 严重问题判定

审查通过条件：**0 严重 + 0 反哺硬约束违反**。中等 / 轻微可留给用户决定（进入报告但不阻断修复循环）。

### 3.6 产出报告

写入：

```
{iter_dir}/code-review-{YYYYMMDD}-{HHmm}.md
```

时间戳精确到分钟，多轮不覆盖。报告结构：

- 审查对象（diff 范围 / changed_files / review_mode / round）
- 严重问题清单（文件:行 + 原文 + 问题描述 + 修复建议）
- 中等 / 轻微问题清单
- 反哺知识验证结果
- 跟进模式对比（若 followup）
- 结论（通过 / 进入修复循环）

### 3.7 按 adapter 回写（可选）

- `github-pr` / `gitlab-mr`：按 adapter 回写 PR/MR 评论（verify 场景默认**不回写**，避免污染 PR 评论区；如需回写可在配置里开启）
- `local-diff`：不回写，仅产出本地报告

未通过 → 进入 Phase 7 修复循环（失败阶段 = `code-review`）。

---

## Phase 4：类型检查

### 4.1 读命令

读配置的 `typecheck_cmd`：

- **非空** → 执行 4.2
- **空** → 跳过，在 `test-report-*.md` 标注「⚠️ 未配置 typecheck_cmd，已跳过类型检查」

### 4.2 运行

```bash
<typecheck_cmd>
```

超时限制：`typecheck_timeout`（默认 120 秒，用户可在 `dev-workflow.local.md` 覆盖）。

### 4.3 结果

- 退出码 0 → 记录通过，进入 Phase 5
- 退出码非 0 → 进入 Phase 7 修复循环（失败阶段 = `typecheck`，失败输出 = 命令 stdout + stderr）

---

## Phase 5：Lint（独立阶段）

> ⚠️ **此 Phase 是独立阶段**，由 `lint_cmd` 驱动，不依赖 code-reviewer 的实现细节。**不得合并进 Phase 3 代码审查**。

### 5.1 读命令

读配置的 `lint_cmd`：

- **非空** → 执行 5.2
- **空** → 跳过，在 `test-report-*.md` 标注「⚠️ 未配置 lint_cmd，已跳过 Lint」

### 5.2 运行

```bash
<lint_cmd>
```

### 5.3 结果

- 退出码 0 → 记录通过，进入 Phase 6
- 退出码非 0 → 进入 Phase 7 修复循环（失败阶段 = `lint`，失败输出 = 命令 stdout + stderr）

---

## Phase 6：测试

### 6.0 分流

读 `1-requirements.md` 的「验证策略」章节：

- **Playground 复测: enabled** → 走 6.1（playground 复测）
- **Playground 复测: skipped**（或章节缺失视为跳过） → 走 6.2（`test_cmd` 或人工自测）

### 6.1 Playground 复测

本分支假设 playground 已由 `/sdd:exec` Phase 5 搭建完成。

#### 6.1.1 等待 playground 就绪

**主 Agent 不直接启动任何进程。** 告知用户按 `5-test-design.md` 的「Playground 配置」启动：

```
请按 5-test-design.md 的 Playground 配置启动 playground（cd playground/<ISSUE-ID>/ && <启动命令>），就绪后回复「已启动」继续。
```

启动失败 → 进入 Phase 7 修复循环（失败阶段 = `playground-startup`）。

#### 6.1.2 逐条验证用例

对 `5-test-design.md` 的验证用例清单，逐条执行：

```
对每条用例 Vn:
  1. AI 输出验证指令：
     ─────────────────────────────
     【验证 Vn】<验收标准文字>

     请依次完成以下操作：
       1. <具体步骤 1>
       2. <具体步骤 2>

     预期结果：<明确的判定条件>

     请回传证据：
       - 截图路径 或 控制台输出粘贴
       - 或直接告知「已通过 / 未通过 / 出现异常 + 描述」
     ─────────────────────────────
  2. 等待用户回传证据
  3. AI 按"期望结果"判定：
     ✅ 通过 — 证据符合预期
     ❌ 未通过 — 进入 Phase 7 修复循环（失败阶段 = `playground-case-Vn`）
     ⚠️ 部分通过 / 无法判定 — 询问用户手动确认
```

**关键规则：**
- 每条用例独立处理，不合并
- 证据不强制截图（用户确认「已通过」也接受）
- 发现疑似 bug 立即停止本用例，进入修复循环

#### 6.1.3 覆盖率核对

全部用例执行完后，对照「验收覆盖率目标」：

- **功能性验收**：必须 100% 通过（硬要求）。任一未通过 → 阻断上抛
- **边界场景**：≥ 70%（推荐）。未达标 → 记入报告，不阻断
- **视觉一致性**（若有 Figma）：关键页面 100%。偏差 → 记入报告

未覆盖用例必须在报告中明确列出，供 Phase 8 复盘讨论。

### 6.2 test_cmd 或人工自测

#### 6.2.1 test_cmd 非空

```bash
<test_cmd>
```

- 退出码 0 → 记录通过，进入 Phase 7 结果归档
- 退出码非 0 → 进入 Phase 7 修复循环（失败阶段 = `test`）

#### 6.2.2 test_cmd 空（人工自测）

`AskUserQuestion`：

```
本次迭代未启用 playground 复测，且未配置 test_cmd。
/sdd:verify 已完成 git 检查 + 代码审查 + typecheck + lint，但缺少交互层面的实际验证。

请手动在真实环境完成以下动作并确认：
  - 走一遍本次迭代涉及的主要用户路径
  - 确认没有明显回归（之前的功能没被意外破坏）
  - 如有 Figma，对照视觉是否一致

完成后请明确回复：
  A. 已人工自测完成，未发现问题 ✅
  B. 已人工自测完成，发现问题（请描述） ❌
  C. 暂未自测，保留为待办 ⚠️
```

处理：

- A → verify 结论 = 通过；`test-report-*.md` 标注「人工自测: ✅ 用户确认通过」，进入 Phase 8
- B → 进入 Phase 7 修复循环（失败阶段 = `manual-test`，失败输出 = 用户描述）
- C → **中止 verify**，`test-report-*.md` 标注「人工自测: ⚠️ 未完成（C）」；`/sdd:commit` 会再次检查此状态并阻断（详见 commit skill）。不产出 pass 报告

### 6.3 产出 test-report

不论 6.1 / 6.2 哪条路径，均产出：

```
{iter_dir}/test-report-{YYYYMMDD}-{HHmm}.md
```

包含各 Phase（typecheck / lint / 测试）的日志摘要、验证用例逐条结果（若有）、未覆盖用例、修复循环记录、最终结论。

---

## Phase 7：修复循环（上限 3 轮）

Phase 3 / 4 / 5 / 6 任一失败触发。每个失败阶段独立计数。

### 7.1 派 Fix subagent

每轮派一个**新的** Fix subagent（保证上下文隔离，不被上轮污染）。Prompt 模板：

```
你是 Fix subagent，负责修复 /sdd:verify 的失败阶段。

## 失败阶段
<phase-name>（如 code-review / typecheck / lint / test / playground-case-V2 / manual-test）

## 失败输出
<完整错误日志 / 审查报告严重问题 / 用户反馈>

## 迭代上下文
- iter_dir: {iter_dir}
- 1-requirements.md（验收标准）
- 3-exec-design.md（技术设计 + 反哺）
- 本轮失败报告文件：{iter_dir}/code-review-*.md 或 test-report-*.md 最新一份

## 修复要求（硬约束）

- 必须修复根因，不得仅消除表象
- ❌ 不得删除测试用例
- ❌ 不得跳过测试（it.skip / describe.skip / xit 等）
- ❌ 不得弱化断言（改 expect / 放宽正则 / 改阈值）
- ❌ 不得关闭 lint 规则（eslint-disable / rule: 'off'）除非在 docs/tech-rule/ 有明确例外说明
- ❌ 不得修改 5-test-design.md 的验证预期换通过
- ❌ 不得修改 playground 入口绕过验收
- ❌ 不得把严重问题标注为「已知问题」跳过

## 修改完成后

1. 说明修改了哪些文件、修复了什么根因
2. 返回主 Agent：主 Agent 会重跑对应失败 phase 验证修复效果

返回格式（纯文本）：
- 修改文件清单
- 根因分析
- 修复说明
```

### 7.2 重跑失败 phase

Fix subagent 完成后，主 Agent 回到**失败的那个 phase** 重新执行：

- 失败阶段 = `code-review` → 回 Phase 3
- 失败阶段 = `typecheck` → 回 Phase 4
- 失败阶段 = `lint` → 回 Phase 5
- 失败阶段 = `test` / `playground-case-Vn` / `manual-test` / `playground-startup` → 回 Phase 6

每次重跑产生新的 `code-review-*.md` / `test-report-*.md`（时间戳递增，不覆盖历史）。

### 7.3 3 轮上限

```
round = 1
while round ≤ 3:
  派 Fix subagent → 重跑失败 phase
  通过 → 进入下一 phase
  未通过 → round += 1

若 round > 3 仍未通过:
  → 中止 verify
  → 打印完整失败历史（3 轮的错误输出 + 修复说明）
  → 上抛用户：
      「<phase-name> 经 3 轮修复仍未通过。原因可能是需求不清 / 设计缺陷 / 环境问题。
       请手动介入决定：
         A. 回到 /sdd:plan 更新需求或设计
         B. 标记为已知问题，在 6-test-tasks.md 阻塞记录中登记
         C. 手动修复后重跑 /sdd:verify」
```

### 7.4 不变式

- ❌ 禁止以弱化测试 / 跳过用例 / 关闭 lint 规则 / 修改验收预期换通过
- ❌ 禁止超过 3 轮继续循环（硬上限）
- ❌ 禁止同一个 subagent 连续多轮修复（每轮新 subagent，避免上下文污染）
- ❌ 禁止在上抛用户时隐藏失败历史

---

## Phase 8：迭代复盘

质量门禁（Phase 3~6）全部通过后自动进入。

### 8.0 跳过开关

- 默认执行 Phase 8
- 若 `$ARGUMENTS` 含 `--skip-review` → 跳过 Phase 8，Phase 10 汇总标「⏭️ 已跳过」
- 若 `{iter_dir}/7-review.md` 已存在 → `AskUserQuestion`：
  - A. 覆盖重写（基于本次 verify 结论重新生成）
  - B. 追加更新（保留原内容，末尾追加本轮新条目）
  - C. 跳过（不产出本轮复盘）

### 8.1 准备材料

- 汇总 Phase 3~6 结论为 `{verify_summary}`（严重问题数 / typecheck / lint / 测试状态 / 修复循环轮次）
- Read `1-requirements.md` / `3-exec-design.md` / `4-exec-tasks.md` / `5-test-design.md`（若有） / `6-test-tasks.md`（若有），提取 `{iteration_context}`
- 从 `3-exec-design.md` 的「参考历史知识」章节提取 `{recall_hits}`（反哺命中记录），用于 8.2 的反哺过期识别

### 8.2 三层结构化对话（用户主导）

**本阶段严禁主 Agent 自行脑补答案**。用 `AskUserQuestion` 逐个收集，每个问题给 2-3 个选项；用户选「Other」时才展开开放式追问。

#### 步骤 A：展示 `{verify_summary}` 作为讨论起点

```
📋 本次 /sdd:verify 结论：

### 代码审查
- 严重：{n}（已修复 / 遗留）
- 中等：{n}
- 反哺知识验证：{hits} 条反哺均已应用 / 部分违反

### 质量门禁
- typecheck: {pass/skip/fail-rounds}
- lint: {pass/skip/fail-rounds}
- 测试: {状态}
- 修复循环总轮次：{n}

请围绕以上信息 + 你的开发感受，我们来聊三层：问题与根因 / 经验教训 / 改进建议。
```

#### 步骤 B：L1 问题与根因

逐个询问：

- 本次迭代遇到了哪些非预期问题？（用户可连续输入多条）
- 每个问题的**根因**是什么？（追问根因，不是现象）
- 是一次性踩坑还是可能复现的系统性问题？
- 是否有通用规律值得记住？

#### 步骤 C：L2 经验教训

- 本次迭代哪些做法值得下次重复？
- 哪些是新发现的通用模式？
- 哪些反哺条目验证是真的有效的？哪些是过期的？（对照 `{recall_hits}` 逐条询问）

#### 步骤 D：L3 改进建议

- 流程上哪些地方可以改进？
- 编码规范上哪些需要补充？
- 工具链上有什么缺口？

#### 步骤 E：反哺过期识别（对照 `{recall_hits}` 逐条）

对每条反哺命中条目问用户：

- A. 本次验证——仍然有效，保留
- B. 本次验证——已过期，建议 garden 标为 deprecated
- C. 本次验证——部分过期，建议 superseded 并指定新条目

B / C 的结果写入「反哺过期登记」表，供 `/sdd:garden` 消费。

### 8.3 写入 `7-review.md`

模板（严格按此结构，两张表必须齐全）：

```markdown
# 迭代复盘：<ISSUE-ID>

## verify 结论摘要

<从 {verify_summary} 生成的简要结论表>

## L1 问题与根因

### 问题与根因·1：<标题>
- **现象**：<…>
- **根因**：<…>
- **规律**：一次性 / 系统性 / 通用

### 问题与根因·2：<标题>
...

## L2 经验教训

### 经验教训·1：<标题>
<正文>

### 经验教训·2：<标题>
...

## L3 改进建议

### 改进建议·1：<标题>
<正文>

### 改进建议·2：<标题>
...

## 反哺过期登记（供 /sdd:garden 消费）

| 路径 | 过期原因 | 建议动作 | superseded_by |
|---|---|---|---|
| docs/tech-memory/old-pattern.md | 新框架版本已内建支持 | deprecated | — |
| docs/tech-rule/old-rule.md | 被新规范取代 | superseded | docs/tech-rule/new-rule.md |

## 待蒸馏候选（供 /sdd:distill 消费）

| 来源层 | 标题 | 建议目标 | distilled | distilled_to |
|---|---|---|---|---|
| 问题与根因·1 | <标题> | docs/tech-memory/ | false | — |
| 经验教训·2 | <标题> | docs/tech-memory/ | false | — |
| 改进建议·1 | <标题> | docs/tech-rule/ | false | — |
```

- `distilled: false` 是 `/sdd:distill` 的扫描游标，蒸馏完成后由 distill 改为 `true` 并填 `distilled_to`
- 表里每条条目必须对应 `7-review.md` 里某个章节的具体条目（「问题与根因·N」「经验教训·N」「改进建议·N」），避免空转
- 反哺过期表若本次无新增，保留表头 + 空行占位，便于下次追加

写入 `{iter_dir}/7-review.md`（覆盖 / 追加按 8.0 用户选择）。

### 8.4 Playground 清理触发（仅启用 playground 时）

若启用 playground **且** Phase 6.1 全部用例 ✅ 通过：

按 `6-test-tasks.md` 的 `PT-CLEANUP` 任务执行，`AskUserQuestion`：

```
Playground 复测全部通过。是否现在清理 playground/<ISSUE-ID>/？
  A. 立即清理（推荐，避免误提交）
  B. 保留到 /sdd:commit 前再清理
  C. 保留（我需要继续手动验证）
```

- A → `rm -rf playground/<ISSUE-ID>/`，更新 6-test-tasks.md 的 PT-CLEANUP 状态为「已完成」
- B → Phase 10 汇总提示"记得提交前清理"
- C → 6-test-tasks.md 登记 PT-CLEANUP 待手动执行

无论哪种选择，playground 都不应进入主分支。`/sdd:commit` 会再次检查 playground 残留。

### 8.5 不做自动冒泡（不变式）

- ❌ Phase 8 **不得**写 `docs/tech-memory/*.md` / `docs/tech-rule/*.md` / `docs/tech-design/*.md`
- ❌ Phase 8 **不得**更新任何 `docs/*-overview.md`
- ❌ Phase 8 **不得**修改 `1-requirements.md` / `3-exec-design.md` / `4-exec-tasks.md` / `5-test-design.md` / `6-test-tasks.md`（复盘只读 spec 文档；如需改需求走 `/sdd:plan` 更新模式）
- ✅ 所有值得沉淀的条目进入「待蒸馏候选」表，由用户后续手动 `/sdd:distill` 消费
- ✅ 反哺过期只登记到「反哺过期登记」表，`status` 变更由 `/sdd:garden` 落地

理由：让每条知识都经用户把关，避免低质条目污染反哺库。

---

## Phase 10：汇总输出

```markdown
# ✅ /sdd:verify 执行完成

**ISSUE**: <ISSUE-ID>
**迭代**: {iter_dir}
**耗时**: {total_duration}

## 阶段结果

| 阶段 | 状态 | 耗时 | 轮次 |
|---|---|---|---|
| Git 状态检查 | ✅ | <1s | — |
| 代码审查 | ✅ | {duration} | {round}/3 |
| 类型检查 | ✅ / ⏭️ 未配置 | {duration} | {round}/3 |
| Lint | ✅ / ⏭️ 未配置 | {duration} | {round}/3 |
| 测试（playground / test_cmd / 人工自测） | ✅ / ⚠️ 待完成 | {duration} | {round}/3 |
| Playground 清理 | ✅ / ⏭️ 不适用 | <1s | — |
| 迭代复盘（Phase 8） | ✅ / ⏭️ 已跳过 | {duration} | — |

## 报告

- code-review-{timestamp}.md（{若多份：共 N 份}）
- test-report-{timestamp}.md
- 7-review.md（{若 Phase 8 执行：新建 / 追加更新 / 覆盖}）

## 复盘产出（仅 Phase 8 执行时）

- 待蒸馏候选：{n} 条（写入 7-review.md 待蒸馏候选表，供 /sdd:distill 消费）
- 反哺过期登记：{n} 条（写入 7-review.md 反哺过期登记表，供 /sdd:garden 消费）

## 下一步

- 立即蒸馏待处理候选：/sdd:distill（本次复盘新增 {n} 条待蒸馏）
- 清理过期反哺标记：/sdd:garden（本次复盘登记 {n} 条）
- 提交代码：/sdd:commit
- 下迭代：/sdd:plan <NEXT-ISSUE>
```

---

## 常见异常与处理

| 异常 | 处理 |
|---|---|
| 主分支未切 | Phase 1 阻断，提示切 feature 分支 |
| 合并冲突 | Phase 1 阻断，提示先解冲突 |
| 落后主分支 | Phase 1 阻断，提示 git pull --rebase |
| 4-exec-tasks 未全部完成 | Phase 2 阻断，提示跑完 /sdd:exec |
| typecheck_cmd / lint_cmd 未配置 | Phase 4 / 5 跳过，报告警告，不阻断 |
| typecheck / lint / test 3 轮未通过 | 上抛用户 + 写入报告，不无限循环 |
| Playground 某用例 3 轮未通过 | 上抛用户，严禁降低验收标准 |
| 5-test-design.md 缺失（启用 playground 时） | Phase 2 阻断，提示补齐 |
| 人工自测回复 C | 中止 verify，不产出 pass 报告，/sdd:commit 会再检查 |
| 7-review.md 已存在 | AskUserQuestion 覆盖/追加/跳过 |
| 1-requirements 缺「验证策略」章节 | 提示用户补齐策略或临时选择，禁止静默默认 |

---

## 禁止事项

- ❌ 不得跳过 Phase 1 的 git 状态检查（主分支 / 冲突 / 落后三种阻断状态）
- ❌ 不得在修复循环中删除 / 跳过 / 弱化测试换通过
- ❌ 不得在修复循环中关闭 lint 规则换通过（除非 `docs/tech-rule/` 有明确例外说明）
- ❌ 不得在修复循环中修改 `5-test-design.md` 的验证预期换通过
- ❌ 不得在修复循环中修改 playground 入口绕过验收
- ❌ 不得超过 3 轮修复循环（硬上限）
- ❌ 不得在 Phase 8 直接写 `docs/tech-*`（复盘只登记两张表）
- ❌ 不得在 Phase 8 修改 `1/3/4/5/6-*.md` 任何 spec 文档
- ❌ 不得覆盖已有 `code-review-*.md` / `test-report-*.md`（按时间戳产新文件）
- ❌ 不得将 Phase 5 Lint 合并进 Phase 3 代码审查（开源版独有的独立阶段）
- ❌ 不得通过 `/cr` 命令调用审查（Phase 3 直接调用审查引擎，避免循环调用）
- ❌ 不得调用外部自动化 skill（test-after-dev / chrome-devtools / ios-simulator 等）做验证集成；所有 playground 操作和证据采集由用户完成
- ❌ 不得在跳过 playground 时同时跳过人工自测确认（两者至少要有一个）
- ❌ 不得在 `7-review.md` 的「待蒸馏候选」表中漏掉 `distilled` 字段（/sdd:distill 依赖此字段判断已处理）
- ❌ 不得在 Phase 8 自动把「待蒸馏候选」写到 `docs/tech-memory/`（必须由用户手动 /sdd:distill）
