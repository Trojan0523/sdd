---
name: distill
description: 【SDD 工作流】知识蒸馏器。扫描两个源：(1) docs/insights/ 中 distilled: false 的草稿；(2) plans/*/7-review.md 的「待蒸馏候选」表中 distilled: false 行。逐条与用户确认后提炼为 docs/<subdir>/ 下的独立子文件（tech-memory / tech-rule / tech-design），并在对应 overview 索引追加三段式条目。触发条件：用户说 /sdd:distill、SDD 蒸馏、整理洞察、提炼 insights 时使用。
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, TodoWrite
---

# /sdd:distill — 知识蒸馏器

把零散的洞察提炼为结构化的 `docs/<subdir>/` 子文件 + overview 索引条目。

## 核心原则

- **索引与内容分离**：蒸馏产出是独立子文件 + overview 索引条目，不是往 overview 正文塞段落
- **frontmatter 完整**：每个蒸馏产出的子文件必须带完整 frontmatter（title / tags / module / summary / status / source_*）；**不写 `created` / `updated`**（tech-memory / tech-rule / tech-design 均为长期知识，不记录时间）
- **溯源清晰**：子文件 frontmatter 的 `source_iteration` / `source_insights` 指回原始来源
- **用户把关**：每个蒸馏目标都询问用户确认，不静默执行
- **不重复**：已蒸馏的 insight 标记 `distilled: true`，下次扫描跳过

## 蒸馏源（两类）

| 源 | 位置 | 何时产生 | 典型蒸馏目标 |
|---|---|---|---|
| insights 草稿 | `docs/insights/*.md`（`distilled: false`） | `/sdd:exec` Phase 6.5 写入 | tech-memory / tech-rule / tech-design |
| 7-review 待蒸馏候选 | `plans/*/7-review.md` 中「待蒸馏候选」表的 `distilled: false` 行 | `/sdd:verify` Phase 8 迭代复盘写入 | 按该行 `建议目标` 字段（tech-memory / tech-rule / tech-design） |

> code-review 报告中遇到的规范争议不单独作为蒸馏源——冲突项通常在 `/sdd:verify` Phase 4 的修复循环中处理；若需要沉淀为规范，由用户在 Phase 8 复盘时手动登记到「待蒸馏候选」表。

> 开源版无 `bugs/` 目录；蒸馏只扫 `docs/insights/` 和 `plans/*/7-review.md` 两个源。若用户项目自行维护 bug 跟踪，可在子文件 frontmatter 手动填 `source_bugs` 字段（字段保留、本命令不主动写入）。

## 执行流程

---

### Phase 0：读配置

Read `.claude/dev-workflow.local.md`，确认项目上下文（issue_source / project_name）。若文件不存在，提示用户先执行 `/sdd:init`。

---

### Phase 1：扫描蒸馏候选

#### 1.1 扫描 insights 草稿

```bash
Glob docs/insights/*.md   # 排除 _template.md
```

对每个文件 Read frontmatter，筛选 `distilled: false`。

**frontmatter 关键字段**：`title` / `tags` / `candidate_targets` / `source_iteration` / `distilled`。若某条 frontmatter 缺 `distilled` 字段视为 `distilled: false`（兼容老草稿）。

#### 1.2 扫描 7-review 待蒸馏候选

```bash
Glob plans/*/7-review.md
```

对每个 7-review.md 文件：
1. Read 「待蒸馏候选」章节的表格
2. 按行解析出：`来源层 / 标题 / 建议目标 / distilled / distilled_to`
3. 仅保留 `distilled: false` 的行作为候选
4. 来源定位：`plans/<ISSUE-ID>/7-review.md` 的对应章节（问题与根因·N / 经验教训·N / 改进建议·N），后续 3.1 生成子文件内容时需回读该章节的具体正文

> 若 7-review.md 中不存在「待蒸馏候选」章节（老版本迭代复盘），跳过该文件。

#### 1.3 汇总候选清单

```
📚 找到 {N} 条蒸馏候选：

来源：insights 草稿（{n1} 条）
  1. docs/insights/2026-05-03-rn-ref-timing.md
     title: RN Fabric ref 时机
     candidate_targets: [docs/tech-memory/]
     source_iteration: plans/gh-123/
  2. ...

来源：7-review 待蒸馏候选（{n2} 条）
  1. 来自 plans/gh-123/7-review.md · 经验教训·2 · 跨 lib/app 类型同步策略
     建议目标: docs/tech-memory/
  2. 来自 plans/gh-123/7-review.md · 改进建议·1 · useEffect cleanup 约定
     建议目标: docs/tech-rule/
```

- 若候选为 0 → 输出「无待蒸馏内容」并结束
- 有候选 → 建议使用 `TodoWrite` 为每条候选创建一个 todo，便于跟踪进度；进入 Phase 2

---

### Phase 2：按目标分组

对每个候选提取目标子目录：
- insights 草稿：读 frontmatter 的 `candidate_targets` 字段
- 7-review 待蒸馏候选：读该行「建议目标」列

```
目标分组：

docs/tech-memory/  ←  5 条
  - RN Fabric ref 时机
  - 跨 lib/app 类型同步策略
  - ...

docs/tech-rule/    ←  2 条
  - useEffect cleanup 约定
  - ...

docs/tech-design/  ←  1 条
  - 订单精度计算新模式
```

> 若候选 `candidate_targets` 指向 `docs/tech-arch/`，拒绝处理并提示用户：架构演进由 `/sdd:init` 或人工维护，`/sdd:distill` 不产出 tech-arch 条目。将该候选置为「跳过」。

---

### Phase 3：逐条蒸馏

对每条候选，按以下流程处理。优先处理 `docs/tech-memory/` 类（数量最大、最直接）。

#### 3.1 生成子文件内容

**主 Agent 亲自做**，不委托给 subAgent（避免产出质量失控）。

根据候选源：

| 源类型 | 生成方式 |
|---|---|
| insights 草稿 | 把 Discovery / Context / Implications / Candidate Updates 四节重组为标准正文结构 |
| 7-review 待蒸馏候选 | 读 7-review.md 对应章节（如「问题与根因·2」）的完整条目（现象/根因/修复/下次怎么做 / 经验背景/收获/行动项 / 改进建议等），重组为对应模板（tech-memory / tech-rule / tech-design） |

生成的 frontmatter 字段从源推断：
- `title`：直接取自源的标题
- `tags`：从源的 tags / 关键词提取；最多 5 个，小写英文
- `module`：从 `source_iteration` 关联的 `1-requirements.md` 推断业务模块（与 `docs/requirements-overview.md` 的业务模块对齐）；无法归类到具体业务模块的跨模块技术点填 `general`
- `summary`：一句话摘要，50 字内（同时用于 overview 索引的摘要行）
- `status: active`
- `source_iteration`：原始迭代目录（如 `plans/gh-123/`）
- `source_insights`：若来自 insights 草稿，填 `[docs/insights/<file>.md]`
- `source_bugs`：默认 `[]`；用户项目若维护 bug 跟踪且希望关联，可在 3.3 的「B. 修改后蒸馏」步骤手动填入

> **不写 `created` / `updated`**。tech-memory / tech-rule / tech-design 均为长期知识，对时间不关心；溯源走 `source_iteration` / `source_insights`。
>
> **文件名不带日期前缀**。

#### 3.2 候选命名

文件名：`<slug>.md`（**不带日期前缀**）
- `slug`：从 title 转 kebab-case 英文（如 `RN Fabric ref 时机` → `rn-fabric-ref-timing.md`）
- 若 title 含中文无法直译，让用户指定英文 slug

重复检测：
- 若 `docs/<subdir>/<slug>.md` 已存在 → 询问用户：合并 / 重命名 / 跳过（见 3.5）

#### 3.3 展示 diff 预览 + 用户确认

```
📝 蒸馏候选 1/{N}

来源：docs/insights/2026-05-03-rn-ref-timing.md
目标：docs/tech-memory/rn-fabric-ref-timing.md

预览：
───────────────────────────────
---
title: RN Fabric 下 ref 获取时机
tags: [rn, arch, ref, fabric]
module: general
summary: Fabric 下 ref.current 首次渲染后可能为 null，必须在 onLayout 内读取
status: active
source_iteration: plans/gh-123/
source_insights: [docs/insights/2026-05-03-rn-ref-timing.md]
source_bugs: []
---

# RN Fabric 下 ref 获取时机

## 背景
...

## 问题现象
...

## 根因
...

## 解决方案
...

## 踩坑复盘
...

## 相关
- 源迭代: plans/gh-123/7-review.md
- 源洞察: docs/insights/2026-05-03-rn-ref-timing.md
───────────────────────────────

选择：
  A. 接受（按预览蒸馏 + 更新索引）
  B. 修改后蒸馏（让我指出要调整的字段：标题 / tags / module / summary / slug / 正文大纲）
  C. 合并到已有条目（指定路径）
  D. 跳过（不蒸馏，保留原状态）
  E. 跳过并删除原 insights 草稿（确认无价值，仅对 insights 源可选）
```

使用 `AskUserQuestion`。**每条候选必须逐个询问用户，不得批量默认处理**。

选 B 时追问要修改哪些字段（title / tags / module / summary / slug / 正文大纲），按用户反馈调整后重新展示预览直到用户选 A。

#### 3.4 执行蒸馏（选项 A）

用户选择 A 后，主 Agent 按以下顺序写入：

1. **确保目标目录存在**：若 `docs/<subdir>/` 不存在（init 未创建），`Bash: mkdir -p docs/<subdir>/`
2. **写入子文件**：`Write` 到 `docs/<subdir>/<slug>.md`（内容 = 3.3 预览的 frontmatter + 正文）
3. **更新 overview 索引**：`Edit` 对应 overview，追加索引条目

   **三段式格式**（tech-memory / tech-design / tech-rule）：
   ```markdown
   - [{title}](./<subdir>/<slug>.md) · `tag1,tag2`
     > {summary}
   ```
   > 不写日期（`created` 字段在这三类子文件本来就不存在）。

   索引落位规则：
   - `tech-memory-overview.md`：按 `module` 字段落到「按业务模块」对应小节（如「钱包」「支付」）；`module: general` 落到「通用（跨模块）」小节
   - `tech-design-overview.md`：同上，按 `module` 落到业务模块或「通用（跨模块）」
   - `tech-rule-overview.md`：按条目性质落到「编码 / 命名 / 目录 / Git 工作流 / 测试策略 / 主题 / 样式」等主题小节；若 overview 尚未包含该主题小节，主 Agent 在追加条目前先添加小节标题

4. **回写源（标记已蒸馏）**：
   - 源是 insights 草稿 → `Edit` 原 insight 文件的 frontmatter：`distilled: false` → `distilled: true`，补上 `distilled_to: docs/<subdir>/<slug>.md`
   - 源是 7-review 待蒸馏候选 → `Edit` 对应 `plans/<ISSUE-ID>/7-review.md` 的「待蒸馏候选」表格：该行 `distilled` 列由 `false` 改为 `true`，`distilled_to` 列填 `docs/<subdir>/<slug>.md`

5. **更新 todo**：若 Phase 1.3 创建了 todo，`TaskUpdate` 标记该条为 completed。

#### 3.5 合并到已有条目（选项 C）

询问用户目标文件路径 → Read 该文件 → 展示合并预览 → 用户确认后 Edit：
- 在原文件正文追加新内容（用小标题区分源迭代，例如 `### 来自 gh-123 的补充`）
- 在 frontmatter 的 `source_insights` / `source_iteration` 数组追加来源（若数组不存在则新增）
- 回写源（按 3.4 步骤 4，`distilled_to` 填合并到的目标文件路径）
- overview 索引不改（条目已存在）

> 合并不更新 `updated` 字段（tech-memory / tech-rule / tech-design 本来就不记录时间）。

#### 3.6 跳过（选项 D / E）

- D. 跳过：不做任何修改，候选保留 `distilled: false`，下次 `/sdd:distill` 会再次出现
- E. 跳过并删除 insights 草稿：仅当源是 insights 草稿时可选；用户明确确认草稿无价值（如探索性脚本、纯调试记录）后 `Bash: rm docs/insights/<file>.md`；**7-review 待蒸馏候选行不允许 E，只能 D（或改回 `/sdd:verify` Phase 8 重新整理）**

---

### Phase 4：批处理优化（可选）

对于数量多（> 10 条）的候选，询问用户是否进入批处理：

```
发现 {N} 条候选。选择处理模式：
  A. 逐条确认（推荐精准）
  B. 批处理：先展示所有候选的目标 subdir / slug 预判，用户确认后再逐条过正文
  C. 全部跳过（保留草稿，下次再处理）
```

> 批处理不等于无确认——B 模式仍然要求用户**逐条**确认子文件内容，只是先对「去哪个 subdir」批量决策一次。

---

### Phase 5：输出摘要

```
✅ 蒸馏完成

处理候选：{total}
├─ 蒸馏成功：{n1} 条
│   ├─ docs/tech-memory/ ← {a1} 条
│   ├─ docs/tech-rule/   ← {a2} 条
│   └─ docs/tech-design/ ← {a3} 条
├─ 合并到已有：{n2} 条
├─ 跳过：{n3} 条
└─ 跳过并删除草稿：{n4} 条

索引更新：
- docs/tech-memory-overview.md · 追加 {a1} 条
- docs/tech-rule-overview.md   · 追加 {a2} 条
- docs/tech-design-overview.md · 追加 {a3} 条

源回写：
- docs/insights/ · 标记 distilled: true {n_insights} 条
- plans/*/7-review.md · 标记待蒸馏候选行 distilled: true {n_review} 条

剩余状态：
- docs/insights/ · 剩余未蒸馏 {n5} 条（保留）
- plans/*/7-review.md · 剩余未蒸馏候选 {n6} 条

下一步建议：
- 下迭代 /sdd:plan 时反哺将覆盖本次新增 {n1} 条
- 定期 /sdd:garden 检查整体健康度 + 消费 7-review.md 反哺过期登记
```

---

## 常见异常与处理

| 异常 | 处理 |
|---|---|
| 候选的 frontmatter 损坏 | 标记「无法蒸馏」+ 提示用户修复，继续下一条 |
| insights 草稿缺少 title / tags | Phase 3.1 让用户补齐或标记为跳过 |
| overview 文件不存在（未 init） | 提示执行 `/sdd:init` 后重试 |
| 目标子目录不存在 | `mkdir -p` 创建 |
| 目标子文件已存在（同 slug） | 走「合并/重命名/跳过」三选项（3.5） |
| 候选 `candidate_targets` 指向 `docs/tech-arch/` | 拒绝处理，提示 tech-arch 由 /sdd:init 或人工维护 |
| 7-review.md 行格式不合规范 | 跳过该行并提示用户用 `/sdd:verify` Phase 8 重新登记 |

---

## 禁止事项

- ❌ 禁止批量默认处理（每条必须用户逐个确认）
- ❌ 禁止在 tech-memory / tech-rule / tech-design 子文件 frontmatter 写 `created` / `updated` 字段
- ❌ 禁止文件名带日期前缀（`YYYY-MM-DD-*.md` 仅用于 `docs/insights/` 草稿）
- ❌ 禁止往 overview **正文**写具体内容（overview 只做索引）
- ❌ 禁止写入 `docs/tech-arch/`（架构演进由人工或 `/sdd:init` 维护）
- ❌ 禁止绕过用户确认直接蒸馏
- ❌ 禁止删除 insights 草稿而不标记 `distilled: true` 到目标文件引用（除非选项 E 明确删除）
- ❌ 禁止蒸馏后不更新对应 overview 索引（索引与子文件必须同步）
- ❌ 禁止修改 `docs/<subdir>/` 下已存在的其他子文件的 `status`（那是 `/sdd:garden` 的职责）
- ❌ 禁止蒸馏 frontmatter 不完整的子文件（缺字段直接写入等于埋雷）
