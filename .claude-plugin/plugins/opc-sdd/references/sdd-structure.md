# SDD 文档结构规范 v1.0（开源版）

> 本规范定义 opc-sdd 工作流中，`docs/` 与 `plans/` 的目录结构、文件格式、索引规则，是后续所有 SDD 插件（`init` / `plan` / `exec` / `verify` / `commit` / `distill` / `garden`）的共同约定。

## 0. 设计原则

1. **索引与内容分离**：每类知识一个 overview 索引 + 一个同名子目录，索引只含清单与摘要，内容写在子文件
2. **一条经验一个文件**：子文件颗粒度最小，便于按 tag / module 精准检索
3. **frontmatter 可机读**：所有子文件强制带 YAML frontmatter，字段固定，供插件机器检索
4. **反哺可溯源**：子文件记录来源（`source_iteration` / `source_insights`），追溯闭环
5. **生命周期可标注**：`status` 字段区分 active / deprecated / superseded，`garden` 可自动维护
6. **需求按 Epic 划分**：`docs/requirements/` 一个 Epic 一个文件，汇总该 Epic 下所有子需求

## 1. 完整目录结构

```
<project-root>/
├── CLAUDE.md                          # init 生成：项目指引 + SDD 约定
├── .claude/
│   └── dev-workflow.local.md          # 项目配置（含 issue_source / review_target 适配器）
│
├── docs/
│   │
│   ├── requirements-overview.md       # 索引：Epic 清单
│   ├── requirements/                  # 内容：一个 Epic 一个文件
│   │   └── <EPIC-KEY>.md
│   │
│   ├── tech-arch-overview.md          # 索引
│   ├── tech-arch/                     # 内容：架构分主题
│   │   ├── tech-stack.md              # 技术栈清单
│   │   ├── layering.md                # 分层架构
│   │   ├── dependency-graph.md        # 依赖关系
│   │   ├── deploy.md                  # 部署结构
│   │   └── project-type.md            # 项目类型（RN/Web/lib）由 init 固化
│   │
│   ├── tech-design-overview.md        # 索引
│   ├── tech-design/                   # 内容：一个数据模型/状态机/算法一个文件
│   │   └── <topic>.md
│   │
│   ├── tech-memory-overview.md        # 索引
│   ├── tech-memory/                   # 内容：一条踩坑/经验一个文件
│   │                                  # （/sdd:distill 的落点——消费 insights + 7-review 待蒸馏候选）
│   │   └── <slug>.md
│   │
│   ├── tech-rule-overview.md          # 索引
│   ├── tech-rule/                     # 内容：一条规范一个文件
│   │   └── <rule-name>.md
│   │
│   └── insights/                      # 未蒸馏草稿区（不做下钻）
│       ├── _template.md
│       └── YYYY-MM-DD-<slug>.md
│
└── plans/
    └── <ISSUE-ID>/                    # 一个 issue 一个目录
        ├── 1-requirements.md          # plan 产出
        ├── 2-research.md              # plan 产出（条件生成，复杂需求）
        ├── 3-exec-design.md           # plan 产出（必选；简单迭代内容简练）
        ├── 4-exec-tasks.md            # plan 产出（必选）
        ├── 5-test-design.md           # plan 产出（可选；启用 playground 复测时生成）
        ├── 6-test-tasks.md            # plan 产出（可选；同上）
        ├── 7-review.md                # /sdd:verify Phase 8 产出
        ├── code-review-*.md           # verify 产出
        └── test-report-*.md           # verify 产出（条件）
```

## 2. overview 索引文件格式

**所有 `*-overview.md` 遵循同一格式。overview 只做索引，不写具体内容。**

### 2.1 标准模板

```markdown
# <中文主题名> · 索引

> 本文件为索引，仅含条目清单。具体内容见 `docs/<subdir>/` 下的同名文件。
> 维护规则：新增由 `plan` / `distill` 自动追加；过时检测由 `garden` 执行。

## 按主题

### <分类1>
- [<标题>](./<subdir>/<file>.md) · `tag1,tag2` · YYYY-MM-DD
  > 一句话摘要（50 字内）
- [<标题>](./<subdir>/<file>.md) · `tag1,tag2` · YYYY-MM-DD
  > ...

### <分类2>
- ...

## 按模块（可选，便于反向检索）

- **<模块名>**：[<条目1>](...), [<条目2>](...)
- **<模块名>**：...
```

### 2.2 索引条目格式

索引格式按 overview 类型区分：

**tech-arch-overview.md → 四段式**（架构演进需要记录时间）：
```
- [<标题>](./子目录/文件.md) · `tag1,tag2` · YYYY-MM-DD
  > 一句话摘要
```

**tech-memory / tech-design / tech-rule → 三段式**（长期知识不记录时间）：
```
- [<标题>](./子目录/文件.md) · `tag1,tag2`
  > 一句话摘要
```

**requirements-overview.md → 自由格式**（静态业务模块地图，由用户手动维护）

| 字段 | 作用 | 来源 |
|---|---|---|
| 标题 | 人类可读 | 子文件 frontmatter 的 `title` |
| 链接 | 下钻路径 | 相对 overview 的路径 |
| tags | 机器检索（plan 反哺用） | 子文件 frontmatter 的 `tags` |
| 日期（仅 tech-arch） | 时间排序 | 子文件 frontmatter 的 `created` |
| 摘要 | 人类快速过滤 + 插件语义匹配 | 子文件 frontmatter 的 `summary` |

### 2.3 各 overview 的分类维度（默认）

| overview | 按主题分类维度 | 按模块分类 |
|---|---|---|
| `requirements-overview.md` | 静态业务模块地图（不做索引 ↔ 子文件映射）| 用户手动维护 |
| `tech-arch-overview.md` | 技术栈 / 分层 / 依赖 / 部署 / 项目类型（**四段式**，保留日期） | 不需要 |
| `tech-design-overview.md` | 按业务模块（**三段式**，不记录日期）| 通用（跨模块）兜底 |
| `tech-memory-overview.md` | 按业务模块（**三段式**，不记录日期）| 通用（跨模块）兜底 |
| `tech-rule-overview.md` | 编码 / 命名 / 目录 / Git / 测试 / 主题（**三段式**） | 不需要 |

> 分类维度不是硬性约定——`init` 先生成默认分类，项目可在 `docs/tech-rule/doc-structure.md` 中覆盖。

## 3. 内容子文件格式

### 3.1 通用 frontmatter schema

**所有内容子文件必须带 YAML frontmatter，字段固定。缺字段的文件视为非法，`garden` 会标记修复。**

**tech-arch / requirements（保留时间）：**
```yaml
---
title: <中文标题>                      # 必填
tags: [tag1, tag2]                    # 必填，小写英文，用于检索
module: <模块名>                       # 可选，业务模块归属
summary: <一句话摘要，50 字内>          # 必填，同步写入 overview 索引
created: YYYY-MM-DD                   # 必填
updated: YYYY-MM-DD                   # 必填
status: active                        # 必填：active | deprecated | superseded
source_iteration: plans/<ISSUE-ID>/   # 可选，来源迭代目录
source_insights: [docs/insights/xxx.md]  # 可选，来源 insight 草稿
superseded_by: docs/<subdir>/xxx.md   # 可选，被哪个文件取代（status=superseded 时必填）
---
```

**tech-memory / tech-rule / tech-design（不记录时间）：**
```yaml
---
title: <中文标题>                      # 必填
tags: [tag1, tag2]                    # 必填
module: <业务模块 或 general>           # 必填（tech-memory 按业务模块分类）
summary: <一句话摘要，50 字内>          # 必填
status: active                        # 必填
source_iteration: plans/<ISSUE-ID>/   # 可选
source_insights: [docs/insights/xxx.md]  # 可选
superseded_by: docs/<subdir>/xxx.md   # 可选
---
```
> ⚠️ tech-memory / tech-rule / tech-design 子文件**不写 `created` / `updated`**。这三类为长期生效的知识，对时间不关心；溯源走 `source_iteration` / `source_insights`。

### 3.2 各类子文件的正文结构模板

**`docs/requirements/<EPIC-KEY>.md`**（一个 Epic 一个文件）
```markdown
---
title: <Epic 标题>
tags: [epic, <业务域>]
module: <模块>
summary: ...
...
---

# <Epic 标题>

## Epic 背景
从 issue / Epic description 提炼。

## 业务目标
- 目标 1
- 目标 2

## 子需求清单
| ISSUE-ID | 标题 | 状态 | spec 目录 |
|---|---|---|---|
| gh-124 | ... | done | plans/gh-124/ |
| gh-125 | ... | in_progress | plans/gh-125/ |

## 关键决策
<从子需求的 7-review.md 中提炼的 Epic 级决策>

## 相关
- 原始 Epic / Issue: <link>
- PRD: <link>
- 设计稿: <link>
```

**`docs/tech-memory/<slug>.md`**（一条经验一个文件，不带日期前缀）
```markdown
---
title: ...
tags: [...]
module: ...
...
---

# 标题

## 背景
## 问题现象
## 根因
## 解决方案
## 踩坑复盘
## 相关
```

**`docs/tech-rule/<rule-name>.md`**（一条规范一个文件）
```markdown
---
title: 命名约定
tags: [naming, style]
...
---

## 规则
## 示例
## 反例
## 例外情况
## 相关
```

**其他子目录类似：由 `init` 插件按标准模板创建，正文结构在对应插件里细化。**

## 4. insights/ 草稿区格式

`docs/insights/` 是**未蒸馏草稿区**，不做索引下钻（因为是临时区）。

**入口收敛**：
- ✅ 允许写入方：仅 `/sdd:exec` Phase 6.5（探索期洞察捕获）
- ✅ 允许读取方：仅 `/sdd:distill`
- ❌ 复盘类产出不进 insights；所有复盘产出走 `7-review.md` 的「待蒸馏候选」/「反哺过期登记」两张表（见本规范第 8 节）

`docs/insights/_template.md`：
```markdown
---
title: <简短标题>
tags: []
created: YYYY-MM-DD
created_by: <git config user.name>
source: exec              # 仅 /sdd:exec Phase 6.5 写入
source_iteration: plans/<ISSUE-ID>/
distilled: false         # distill 处理后改为 true
candidate_targets:       # 候选蒸馏目标
  - docs/tech-memory/
  - docs/tech-rule/
---

## Discovery
<发现了什么>

## Context
<在什么场景下发现的>

## Implications
<这个发现意味着什么，对项目有什么影响>

## Candidate Updates
<建议蒸馏后写入哪个文件、写什么内容>
```

## 5. plans/<ISSUE-ID>/ 迭代目录

### 5.1 目录命名

- 直接使用 ISSUE-ID：`plans/<ISSUE-ID>/`
- 不加日期前缀（ISSUE-ID 本身可带时序提示，且便于跨项目引用）

**ISSUE-ID 格式由 `dev-workflow.local.md` 的 `issue_source` adapter 决定**：

| adapter | 格式 | 示例 |
|---|---|---|
| `github` | `gh-<issue-number>` | `gh-123` |
| `gitlab` | `gl-<iid>` | `gl-456` |
| `local` | `local-<slug>-YYMMDD` | `local-auth-refactor-260512` |

> 三前缀（`gh-` / `gl-` / `local-`）保证不同来源的 ID 天然隔离，同一目录下可并存多个 adapter 的迭代。`local` adapter 带日期后缀用于手动命名场景的可追溯性。

### 5.2 文件清单

每次 `/sdd:plan <ISSUE-ID>` 必定产出 4 个文件（1、3、4、外加复杂迭代的 2）；5、6 按验证策略可选；7-review 由 `/sdd:verify` Phase 8 生成。

| # | 文件 | 产出者 | 生成条件 |
|---|---|---|---|
| 1 | `1-requirements.md` | plan | 必选（末尾含「验证策略」章节） |
| 2 | `2-research.md` | plan | 仅复杂迭代 |
| 3 | `3-exec-design.md` | plan | 必选（简单迭代内容简练） |
| 4 | `4-exec-tasks.md` | plan | 必选 |
| 5 | `5-test-design.md` | plan | **可选**（启用 playground 复测时：可验证设计 + playground 配置） |
| 6 | `6-test-tasks.md` | plan | **可选**（启用 playground 复测时：playground 搭建任务清单，含 PT-CLEANUP） |
| 7 | `7-review.md` | verify Phase 8 | `/sdd:verify` 时生成（含反哺过期登记 + 待蒸馏候选表） |
| — | `code-review-*.md` | verify | `/sdd:verify` 时生成，多轮累积 |
| — | `test-report-*.md` | verify | `/sdd:verify` 时生成（含 playground 复测 或 人工自测确认 结果） |

**验证策略按复杂度分流**：

| 复杂度 | playground 默认策略 | 说明 |
|---|---|---|
| S | ⏭️ 跳过 | 小改动，人工自测即可；不生成 5/6 |
| M | ❓ 询问用户 | 折中场景，交互决定 |
| L | ✅ 启用 | 大改动，playground 交互复测兜底；生成 5/6 |

用户可在 `/sdd:plan` Phase 4.4 覆盖默认策略。决策写入 `1-requirements.md` 末尾的「验证策略」章节，作为后续阶段的共同依据。

**启用 playground 时**：由于开源版默认不假设项目有单元/集成测试基建（jest/vitest 等），`/sdd:verify` 不跑自动化测试，改为启动 `5-test-design.md` 指定的 playground（独立目录 `playground/<ISSUE-ID>/`）→ AI 按验证用例清单逐条输出操作指令 → 用户手动执行并回传证据 → AI 判定。Playground 是临时资产，`/sdd:verify` 全部通过后触发 PT-CLEANUP 清理，**不应进入主分支**。

**跳过 playground 时**：`/sdd:verify` 仅执行 tsc + 代码审查，并在结束前要求用户明确回复「已人工自测完成」作为补偿（A 通过 / B 发现问题 / C 待完成）。C 状态会阻止 `/sdd:commit` 推进。

### 5.3 复杂度判据（决定 2-research 是否生成 + 各文件详略程度）

复杂度**不**决定生成哪些文件（5 个文件始终生成），而是决定：
- `2-research.md` 是否生成
- 1/3/4/5/6 各文件的**详略程度**

| 级别 | 典型场景 | 2-research | 文件详略 |
|---|---|---|---|
| **简单 (S)** | bug 修复 / UI 微调 / 配置变更 / 命中已有 memory 的重复场景 | ❌ 不生成 | 简练（任务条目 3-8 个，设计段落 100-200 字） |
| **中等 (M)** | 新屏幕 / 新 hook / 标准 CRUD / 单端改动 | ❌ 不生成 | 标准 |
| **复杂 (L)** | 新模块 / 架构变更 / 三方集成 / 迁移 / 命中 status=active 的 tech-memory | ✅ 生成 | 详尽（含方案对比、数据流、错误处理） |

**判据硬规则（plan 自动判定 + 用户交互确认）：**
1. issue 描述含关键词「迁移」「重构」「新模块」「架构」 → L
2. plan 反哺命中 `status: active` 的 `docs/tech-memory/` 条目且 tag 交集 → 至少 M
3. 涉及 breaking API 变更 → 至少 M
4. 其他 → LLM 按上表判断

最终级别在 Phase 4 展示依据后由用户通过 `AskUserQuestion` 确认或覆盖。

## 6. 索引更新契约（谁负责写索引）

索引维护是**自动化的**，不靠人肉维护。每个写入 `docs/<subdir>/` 的插件同时负责更新对应 overview。

| 动作 | 触发者 | 写入内容 | 同步更新 |
|---|---|---|---|
| 新建 Epic 文件 | `plan`（创建需求时） | `docs/requirements/<EPIC>.md` | `requirements-overview.md` 追加一行 |
| Epic 下新增子需求 | `plan` | Epic 文件的「子需求清单」表 | overview 不变（只更新 Epic 文件 updated 字段） |
| 新增 tech-memory 条目 | `distill`（蒸馏消费 insights + 7-review 待蒸馏候选） | `docs/tech-memory/*.md` | `tech-memory-overview.md` 追加 |
| 新增 tech-rule 条目 | `distill` | `docs/tech-rule/*.md` | `tech-rule-overview.md` 追加 |
| 新增 tech-design 条目 | `distill` / `plan`（技术设计沉淀时） | `docs/tech-design/*.md` | `tech-design-overview.md` 追加 |
| 标记过时 | `garden` | 子文件 `status: deprecated/superseded` | overview 对应条目打删除线或标记 ⚠️ |
| 删除条目 | `garden`（用户确认后） | `git rm` 子文件 | overview 移除条目 |

## 7. 知识反哺检索协议（plan 开局）

plan 开局必须执行反哺检索，把命中知识注入后续流程。

### 7.1 检索步骤

```
1. 默认总是读 tech-memory-overview.md（最高命中率）
2. 按路由规则扩读对应 overview（见下表）
3. 提取 issue 的关键词：标题分词 + description + labels 中的业务术语
4. 按以下维度匹配 overview 索引条目：
   a. tag 匹配（精确）
   b. module 匹配（精确）
   c. 标题 / 摘要关键词匹配（模糊）
5. 对匹配结果按相关度排序，取 Top 10
6. Read 命中条目的子文件（仅这几个，不全读）
7. 生成「相关历史知识」上下文块
```

**关键词路由（三条硬规则）**：

| 关键词（issue title + description + labels） | 扩读 overview |
|---|---|
| performance / bundle / render / 性能 / 渲染 | tech-rule-overview + tech-design-overview |
| refactor / migrate / architecture / 重构 / 迁移 / 架构 | 所有 overview |
| new feature / create / 新功能 / 新增 | tech-design-overview |

默认总是读 tech-memory-overview.md（最高命中率），按规则扩读。用户可选 E 扩大范围。

> 开源版无 `bugs/` 目录；反哺只扫 `docs/` 索引体系。历史 bug 经验如有通用价值，应通过 `distill` 提炼为 `docs/tech-memory/` 条目后才进入反哺范围。

### 7.2 注入格式

```markdown
## 📚 知识反哺检索结果

本次需求可能相关的历史知识（供 plan 参考）：

### 技术记忆（tech-memory）
- [RN New Arch 迁移踩坑](...) — 本次涉及 RN 升级，建议先读
- [Sentry sourcemap 陷阱](...) — release 相关，可能相关

### 技术设计（tech-design）
- [用户数据模型](...) — 本次涉及用户模块

### 技术规范（tech-rule）
- [命名约定](...)

### 相关 Epic
- [EPIC-122](...) — 同属支付域，前序 Epic

> 如有命中 status: deprecated 的条目，会自动过滤。
```

### 7.3 exec 阶段的注入

`/sdd:exec` 的代码探索阶段，把反哺命中的 insights/memory 作为探索 agent 的高优先级种子输入，而不是从零 grep。

## 8. 复盘 → 登记 → 蒸馏三段式协议

知识沉淀拆成两段，中间由用户显式触发，目的是让每条进入反哺库的知识都经用户把关。

```
/sdd:verify Phase 8            →  /sdd:distill            →  docs/tech-memory/* 等
  （登记待蒸馏候选）               （用户显式消费登记）        （反哺库落地）
/sdd:verify Phase 8            →  /sdd:garden             →  status 变更
  （登记反哺过期）                 （用户显式消费登记）        （落地 deprecated / superseded）
```

### 8.1 登记（verify Phase 8）

`/sdd:verify` Phase 8 生成 `7-review.md` 时，在文件末尾维护两张表：

**待蒸馏候选表**

```markdown
| 来源层 | 标题 | 建议目标 | distilled | distilled_to |
|---|---|---|---|---|
| 问题与根因·1 | RN Fabric ref 获取时机 | docs/tech-memory/ | false | — |
| 经验教训·2 | 跨 lib/app 类型同步策略 | docs/tech-memory/ | false | — |
| 改进建议·1 | useEffect cleanup 约定 | docs/tech-rule/ | false | — |
```

**反哺过期登记表**

```markdown
| tech-memory / tech-rule / tech-design 路径 | 过期原因 | 建议动作 | superseded_by |
|---|---|---|---|
| docs/tech-memory/android-slider.md | Android 14 已修复 | deprecated | — |
| docs/tech-rule/old-rule.md | 被新规范取代 | superseded | docs/tech-rule/new-rule.md |
```

**verify Phase 8 不得直接写 `docs/tech-memory/` 等子目录**，所有写入由后续两个命令完成。

### 8.2 蒸馏（/sdd:distill）

`/sdd:distill` 扫描所有 `plans/*/7-review.md` 的「待蒸馏候选」表，筛出 `distilled: false` 行：

1. 与用户逐条确认后，读对应 `7-review.md` 的具体章节（问题/经验/改进）生成子文件
2. 写入 `docs/<subdir>/<slug>.md`（frontmatter 完整）
3. 回写 7-review.md 该行：`distilled: true`、`distilled_to: <路径>`

### 8.3 落地过期（/sdd:garden）

`/sdd:garden` Phase 3 扫描所有 `plans/*/7-review.md` 的「反哺过期登记」表，筛出未落地（行尾无 ✅ 标记）的行：

1. 与用户逐条确认建议动作（或调整）
2. Edit 目标子文件的 frontmatter `status` 字段
3. 更新 overview 索引条目的前缀（⚠️ 或 ~~删除线~~）
4. 回写 7-review.md 该行：`✅ 已落地（YYYY-MM-DD）`

## 9. 存量项目迁移策略

现有项目的 `docs/` 如果已经是扁平 overview 结构，`init` 插件检测到存量时按以下策略：

1. **检测**：`docs/tech-memory-overview.md` 存在且内容不为空 → 判定为存量
2. **备份**：整个 `docs/` 复制为 `docs.backup-<timestamp>/`
3. **拆分**：
   - 扫描每个 overview，按章节拆成独立子文件
   - 每个子文件生成 frontmatter（`created` 用 git blame 推断，`tags` 让用户补充或 LLM 建议）
   - 原 overview 改写成索引表
4. **人工审核**：生成 diff，让用户逐个 overview 确认
5. **渐进式**：不强制一次迁完，可以先迁 `tech-memory`（最高收益），其他慢慢来

## 10. 决策记录（已定稿）

| # | 决策项 | 结论 |
|---|---|---|
| 1 | `project-codemap` 独立维度 | ❌ 不再使用，相关信息由 `docs/tech-arch/` 承接（存量项目保持原样，init 不迁移、不删除） |
| 2 | `insights/` 文件名格式 | `YYYY-MM-DD-<slug>.md`（中划线） |
| 3 | overview 保留「按模块」索引 | ✅ 保留，由插件自动维护 |
| 4 | `plans/<ISSUE-ID>/` 目录命名 | `plans/<ISSUE-ID>/`，不带日期前缀 |
| 5 | ISSUE-ID 三前缀 | `gh-` / `gl-` / `local-`，由 `issue_source` adapter 决定 |
