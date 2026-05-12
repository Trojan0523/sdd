# opc-sdd 设计文档

> Open-source Spec-Driven Development workflow for frontend projects, distributed as a Claude Code plugin.
>
> **Status**: v0.1.0
>
> **Purpose**: 为前端项目提供一套与业务无关、与技术栈耦合度低的 Spec-Driven Development（SDD）工作流骨架，以 Claude Code plugin 形式分发。

---

## 1. 设计目标

### 1.1 为什么要做这个

给 Claude / Cursor 提问时，常见痛点：

> "这个模块用的是哪一套状态管理？"
>
> AI：「可能是 Redux，也可能是……我看一下。」

然后它翻一遍代码，翻完给你一个**看起来对但和团队约定对不上**的答案。下一次新会话，它又从零推断。

**问题本质**：AI 缺的不是能力，是**持久化的项目上下文**。

项目里沉淀了大量隐性知识——选型理由、数值计算的硬红线、订阅必须 unsubscribe 的约定、资源切换策略——但这些散在代码注释、个别人的脑袋、过期的 wiki 里。**AI 每次都要从零推断**。

### 1.2 四条原则

1. **文档即上下文**：把"是什么 / 怎么分层 / 踩过什么坑 / 硬红线在哪"用 AI 能检索的结构固化下来
2. **规格即约束**：新需求不允许直接写代码，必须先产出需求 → 技术设计 → 任务清单
3. **流程即质量**：强制的 `tsc + 代码审查 + 测试` 流水线，每次迭代都得过
4. **迭代即记忆**：每次迭代踩的坑自动沉淀到下一次的上下文里，让反哺命中

核心观点：**让 AI 在明确的规格框架内工作，比让 AI 自由发挥更可靠**。

### 1.3 非目标

- ❌ **不做**跨框架适配层。默认 React/TS，其他框架（Vue / Svelte / Angular）通过用户项目自己的 `docs/tech-rule/` 扩展，不内置多框架 guideline
- ❌ **不做**独立 CLI / npm 包。只走 Claude Code plugin marketplace 一条路
- ❌ **不替代**测试框架 / lint / typecheck 本身。只编排它们的调用时机
- ❌ **不内置** GitLab / Gitea / 企业 MCP 等私有基础设施。用户自己装

---

## 2. 架构概览

### 2.1 单 plugin + 适配器目录（方案 A）

一个插件包含全部 `/sdd:*` 命令；外部系统适配器作为插件内部的"可替换文件"存在，默认实现放 `adapters/github/`，用户通过 `.claude/dev-workflow.local.md` 切换。

```
opc-sdd/
└── .claude-plugin/plugins/opc-sdd/
    ├── skills/{init,plan,exec,verify,commit,distill,garden,cr}/
    ├── adapters/
    │   ├── issue-source/{github.md, gitlab.md, local.md}
    │   └── review-target/{github-pr.md, gitlab-mr.md, local-diff.md}
    ├── guidelines/
    │   └── react-ts.md             # 社区通用 React/TS 编码指南
    ├── assets/                     # CLAUDE.md / overview / tech-arch 等模板
    └── references/                 # frontend-check / language-checks / security-checks / sdd-structure
```

### 2.2 候选方案对比

| 方案 | 结构 | 取舍 |
| --- | --- | --- |
| **A: 单插件 + 适配器目录**（选用） | 一个 `opc-sdd` 插件 + `adapters/` 子目录 | 用户一条命令装完；适配器是 SKILL.md 运行时读的参数文件，新增 adapter 不动核心流程 |
| B: 多插件分包 | `opc-sdd-core` + `opc-sdd-github` / `-gitlab` / `-local` | 职责最干净，但 Claude Code plugin 无真正依赖机制；用户上手要装 2+ 个插件，体验更重 |
| C: 运行时 AskUserQuestion 分流 | 单插件但不写 adapter 文件，SKILL.md 内嵌三套分支逻辑 | 零配置，但每条 SKILL.md 过长；用户每次跑都被问同样的问题，多人协作场景难用 |

**决策理由**：A 方案的适配器是"主 Agent 按配置读的参数文件"，不破坏 SKILL.md 主/子 Agent 分工；新增 Gitea / Codeberg 等 adapter 只需加两份 `adapters/*.md` 文件，不改流程骨架。

### 2.3 核心抽象

三个与"项目"强绑定的维度通过 adapter + 配置抽象：

| 抽象点 | 配置键 | 默认值 | 可选值 |
| --- | --- | --- | --- |
| Issue 来源 | `issue_source` | `github` | `github` / `gitlab` / `local` |
| 代码审查目标 | `review_target` | `github-pr` | `github-pr` / `gitlab-mr` / `local-diff` |
| 项目类型 | `project_type` | `react-ts` | `react-ts` / `vue-ts` / `svelte-ts` / `node-ts` / `other` |

adapter 文件内容是**给 SKILL.md 主 Agent 的"如何完成某个抽象动作"的指令模板**：

```markdown
# adapters/issue-source/github.md（节选）

## 取 issue 详情
- 运行：`gh issue view <number> --json title,body,labels,assignees --repo $github_repo`
- 解析 JSON，输出归一化字段：{id, title, description, labels[], assignee}

## 解析用户输入为 issue ID
- 纯数字 `123` → issue number 123
- `#123` → 123
- URL `https://github.com/.../issues/123` → 123
- 其他 → 当作手写标题，跳过取 detail 步骤
```

SKILL.md 主 Agent 读到 `dev-workflow.local.md` 的 `issue_source: github` 后，按"请读 `adapters/issue-source/github.md` 并按其中指令执行"继续。

---

## 3. 命令集

7 个 `/sdd:*` 命令 + 旁路 `/cr`。

| 命令 | 职责 |
| --- | --- |
| `/sdd:init` | 一次性初始化：`docs/` 骨架 + `CLAUDE.md` + `.claude/dev-workflow.local.md` 配置 |
| `/sdd:plan` | 基于 issue 产出迭代规格目录 `plans/<ISSUE-ID>/`（需求 → 调研 → 技术设计 → 任务清单 → 测试设计） |
| `/sdd:exec` | 按任务清单分批执行业务代码；每批强制 `typecheck + code-reviewer` 双重验证 |
| `/sdd:verify` | 8 阶段质量门禁：git 检查 → 代码审查 → typecheck → lint → 测试 → 修复循环 → 三层复盘 |
| `/sdd:commit` | 按文件域拆分语义化 commit + SDD 收尾检查（未蒸馏 / 反哺过期 / 人工自测 / playground 残留 / spec 完整度） |
| `/sdd:distill` | 知识蒸馏：将 insights 草稿 + 7-review 待蒸馏候选提炼为 `docs/tech-*/` 正式条目 |
| `/sdd:garden` | 文档健康度：索引一致性、frontmatter 合法性、反哺过期落地（只改元数据，不改正文） |
| `/cr`（旁路） | 8 阶段代码审查 + Phase 6.5 严重问题二次核查 + 跟进审查模式 |

### 3.1 `<ISSUE-ID>` 归一化

`plans/<ISSUE-ID>/` 目录名由 adapter 决定：

| adapter | 格式 | 示例 |
| --- | --- | --- |
| `github` | `gh-<number>` | `gh-123` |
| `gitlab` | `gl-<iid>` | `gl-456` |
| `local` | `local-<slug>-YYMMDD` | `local-auth-refactor-260512` |

---

## 4. 文档结构

### 4.1 用户项目最终结构（`/sdd:init` 产出）

```
<project-root>/
├── CLAUDE.md
├── .claude/
│   └── dev-workflow.local.md         # 项目配置（含 adapter 选择）
├── docs/
│   ├── requirements-overview.md      # 索引（按业务模块手动维护）
│   ├── requirements/<slug>.md
│   ├── tech-arch-overview.md         # 索引（四段式，保留日期）
│   ├── tech-arch/                    # init 按档位提炼
│   ├── tech-design-overview.md       # 索引（三段式，去时间）
│   ├── tech-design/
│   ├── tech-memory-overview.md       # 索引（三段式，去时间）
│   ├── tech-memory/                  # init 留空，由 distill 沉淀
│   ├── tech-rule-overview.md         # 索引（三段式）
│   ├── tech-rule/                    # init 按 eslint/tsconfig/prettier 提炼
│   └── insights/                     # 未蒸馏草稿
└── plans/
    └── <ISSUE-ID>/
        ├── 1-requirements.md
        ├── 2-research.md             # 仅 L 迭代
        ├── 3-exec-design.md
        ├── 4-exec-tasks.md
        ├── 5-test-design.md          # 启用本地验证时生成
        ├── 6-test-tasks.md           # 同上
        ├── 7-review.md               # verify Phase 8 产出
        ├── code-review-*.md
        └── test-report-*.md
```

### 4.2 `.claude/dev-workflow.local.md` 配置

```yaml
---
project_name: my-app
project_type: react-ts           # react-ts | vue-ts | svelte-ts | node-ts | other
issue_source: github             # github | gitlab | local
review_target: github-pr         # github-pr | gitlab-mr | local-diff
typecheck_cmd: "tsc --noEmit"    # verify Phase 4；留空则跳过
lint_cmd: "eslint ."             # verify Phase 5；留空则跳过
test_cmd: "npm test"             # verify Phase 6；留空要求人工自测确认
github_repo: owner/repo          # issue_source=github 时必填
gitlab_project: ""               # issue_source=gitlab 时必填
playground_enabled: auto         # auto | always | never
---

# 项目 SDD 配置说明
...
```

### 4.3 overview 索引规范

所有 `*-overview.md` 遵循统一索引格式：

- **四段式**（`tech-arch-overview.md`）：链接 · tags · 日期 · 摘要（架构演进需要时间轴）
- **三段式**（`tech-memory` / `tech-design` / `tech-rule`）：链接 · tags · 摘要（长期知识不记录时间）
- **自由格式**（`requirements-overview.md`）：静态业务模块地图，用户手动维护

### 4.4 内置 `guidelines/react-ts.md`

社区通用版 React/TS 编码指南，覆盖：

- 组件与 Hook 拆分（单一职责、状态最小化、副作用隔离）
- 类型安全（禁用 any、导出入参类型、unknown + 断言收敛）
- 性能（memo / useMemo / useCallback 的使用门槛与反模式）
- 常见陷阱（stale closure / effect 依赖漏写 / setState 串联）

用户项目的 `docs/tech-rule/` 是叠加层，优先级高于内置 guideline。

---

## 5. 知识反哺机制

### 5.1 反哺四层结构

```
开发中产生洞察
   ↓
docs/insights/ (exec Phase 6.5 写入)          ← 草稿区
   ↓  /sdd:distill（用户显式触发）
docs/tech-memory/ + tech-rule/ + tech-design/  ← 正式反哺库
   ↑
next /sdd:plan 按关键词路由拉取               ← 下次迭代自动呼出
   ↓
注入 3-exec-design.md 的「参考历史知识」章节
   ↓
exec 阶段作为 Explore agent 的高优先级种子
```

### 5.2 反哺时机三处

1. **plan 阶段关键词路由**：默认只读 `tech-memory-overview.md`；按关键词扩读特定 overview；用户可选 E 扩大范围
2. **命中条目注入 `3-exec-design.md`**：`/sdd:exec` Phase 0.5 必须明确在"如何处理"上答复每一条命中
3. **verify Phase 8 复盘反哺过期识别**：AI 对照本次实现与命中条目，登记反哺过期到 `7-review.md` 反哺过期登记表

### 5.3 `docs/insights/` 草稿入口收敛

- ✅ 仅 `/sdd:exec` Phase 6.5 写入
- ✅ 仅 `/sdd:distill` 读取
- ❌ 复盘产出不进 insights，走 `7-review.md` 两张表（待蒸馏候选 + 反哺过期登记）

### 5.4 关键词路由三条硬规则

| 关键词 | 扩读 overview |
| --- | --- |
| `performance` / `bundle` / `render` | `tech-rule-overview` + `tech-design-overview` |
| `refactor` / `migrate` / `architecture` | 所有 overview |
| `new feature` / `create` | `tech-design-overview` |

**不做**：完全让 LLM 按描述语义推断扩读哪些 overview。理由：过度智能不可控，硬规则用户心智负担最小。

### 5.5 `/sdd:distill` 与 `/sdd:garden` 消费

`/sdd:distill` 扫描双源：`docs/insights/*.md`（`distilled: false`）+ `plans/*/7-review.md` 待蒸馏候选表。逐条与用户确认后写 `docs/<subdir>/<slug>.md`（frontmatter 完整，去时间字段），追加 overview 索引条目，回写源 `distilled: true`。

`/sdd:garden` Phase 3 扫描 `plans/*/7-review.md` 反哺过期登记表，与用户逐条确认建议动作（deprecated / superseded / 保留），Edit 目标子文件 frontmatter `status` 字段 + 更新 overview 前缀（⚠️ 或 ~~删除线~~），回写 `✅ 已落地`。

---

## 6. 质量门禁

`/sdd:verify` 八阶段工作流。

### 6.1 八阶段

| Phase | 阶段 | 说明 |
| --- | --- | --- |
| 1 | Git 状态检查 | 主分支 + 未提交 / 合并冲突 / 落后 main → 阻断 |
| 2 | 读 plan 上下文 | 读 `1-requirements.md` / `3-exec-design.md` / `4-exec-tasks.md` |
| 3 | 代码审查（`/cr`） | 走 `review_target` adapter |
| 4 | 类型检查 | 跑 `typecheck_cmd`（默认 `tsc --noEmit`） |
| 5 | **Lint（独立阶段）** | `lint_cmd` 非空则跑；失败进入修复循环 |
| 6 | 验证测试 | 按 `5-test-design.md` 分流——启用 playground 跑用户脚本，否则跑 `test_cmd`；都未配置时要求回复「已人工自测完成」 |
| 7 | 修复循环（3 轮上限） | 上限 3 轮，超过上抛用户；禁止弱化测试换通过 |
| 8 | 迭代复盘 | 三层对话 + 反哺过期识别 + 待蒸馏候选登记，不自动冒泡 |

### 6.2 三条不变式

1. **Git 状态检查阻断**：Phase 1 三种状态必须中止，不允许跳过
2. **修复循环 3 轮上限，禁止弱化测试换通过**：修复不得删测试、跳测试或弱化断言
3. **Phase 8 不自动冒泡**：复盘只登记 `7-review.md` 两张表，不直接改 `docs/`

### 6.3 `/cr` 旁路

走**双模式**：

- **github-pr / gitlab-mr 模式**：`/cr <pr-url>` 或 `/cr #123` → 用 `gh` CLI / REST API 取 diff + 回写评论
- **local 模式**：`/cr`（无参）→ 审未提交的 git diff；`/cr src/foo.tsx` → 审指定文件

8 阶段工作流（含 Phase 6.5 严重问题二次核查）和跟进审查能力完整。

### 6.4 前端规范检查

`/cr` 的 `references/frontend-check.md` 覆盖：

- 9 项必查（prop 稳定性 / 组件粒度 / 状态归属 / useEffect 依赖 / 条件渲染边界 / 列表 key / 可访问性 / 国际化 / 错误边界）
- React / Next.js 通用规范
- 易误判知识点（防 Phase 6.5 误报：`?? ''` / `|| 0` / `?.` 链等防御性写法）

---

## 7. `/sdd:init` 流程

### 7.1 七个 Phase

| Phase | 职责 |
| --- | --- |
| 0 | 环境检测：判定 NEW / LEGACY_FLAT / MIGRATED / RESET |
| 1 | 采集项目配置：AskUserQuestion 四轮问完 |
| 2 | 写 `.claude/dev-workflow.local.md` |
| 3 | 生成 `docs/` 骨架：5 个 overview + 空子目录 + insights/ |
| 4 | **派 Explore subagent 做代码探索提炼**（见 7.3） |
| 5 | CLAUDE.md 整合：NEW 生成完整版；已有仅追加 SDD 章节 |
| 6 | 收尾提示：下一步做什么 |

### 7.2 Phase 1 的四轮 AskUserQuestion

**Q1 项目类型**：`react-ts` / `vue-ts` / `svelte-ts` / `node-ts` / `other`

**Q2 Issue 来源**：`github` / `gitlab` / `local`（按选择追问 repo / project / host）

**Q3 代码审查目标**：`github-pr` / `gitlab-mr` / `local-diff`

**Q4 门禁命令**（可跳过事后改）：`typecheck_cmd` / `lint_cmd` / `test_cmd` / `playground_enabled`；默认值通过探测 `tsconfig.json` / `.eslintrc*` / `package.json` scripts 得到。

### 7.3 Phase 4 派 Explore subagent 做代码探索

**为什么用 subagent**：探索结果不污染主 Agent 上下文，对大型 monorepo 更稳。

**Explore subagent 输入**：项目根路径 + 档位判定（S/M/L）+ 需要产出的 tech-arch 子文件清单。

**Explore subagent 产出**：按 tech-arch 子文件模板直接产出文件内容，主 Agent 写盘。

### 7.4 代码探索档位规则

| 档位 | 判据 | 产出 |
| --- | --- | --- |
| **S** | 单包、依赖 < 30、代码 < 5k 行 | `tech-arch/tech-stack.md` + `project-type.md` 两份 |
| **M** | 单包中型 | S + `layering.md`（按目录结构总结） |
| **L** | monorepo / 多包 / 代码 > 20k 行 | M + `dependency-graph.md` + `deploy.md` |

**不强制生成**：

- `tech-design/` 只落入口级（"状态管理入口"等），具体设计由后续 `/sdd:distill` 补
- `tech-memory/` 完全留空
- `tech-rule/` 仅当检测到 `.eslintrc*` / `tsconfig.json` / `.prettierrc` 时生成对应子文件

### 7.5 CLAUDE.md 模板五段式

1. 项目简介（从 package.json / README 摘一行）
2. 协作原则（目标不清先停 / 追根因不打补丁 / 输出只说重点）
3. SDD 工作原则（代码前先落文档、反哺优先、验证门禁强制）
4. 高频命令（从 package.json scripts 提炼 5-8 条）
5. 编码硬红线（`docs/tech-rule/` 索引 + 几条通用铁律）

**已有 `CLAUDE.md` 的项目只追加 SDD 章节，原内容不动**。

### 7.6 幂等四模式

| 检测结果 | 动作 |
| --- | --- |
| **NEW** | 无 `docs/` 与 `CLAUDE.md` → 全量生成 |
| **LEGACY_FLAT** | 有 `docs/*.md` 扁平结构 → 备份 `docs.backup-<timestamp>/` 后拆分迁移 |
| **MIGRATED** | 已有 `docs/*-overview.md` + 子目录 → 跳过骨架生成，补缺失文件 |
| **RESET** | `/sdd:init --reset` 显式重跑 → 全量覆盖（先备份） |

---

## 8. 仓库骨架

### 8.1 目录结构

```
opc-sdd/
├── .claude-plugin/
│   ├── marketplace.json                    # 单 plugin 注册
│   └── plugins/
│       └── opc-sdd/
│           ├── plugin.json                 # name/version/description
│           ├── README.md                   # 用户视角使用文档
│           ├── POST_INSTALL.md             # 装完提示跑 /sdd:init
│           ├── skills/
│           │   ├── init/SKILL.md
│           │   ├── plan/SKILL.md
│           │   ├── exec/SKILL.md
│           │   ├── verify/SKILL.md
│           │   ├── commit/SKILL.md
│           │   ├── distill/SKILL.md
│           │   ├── garden/SKILL.md
│           │   └── cr/SKILL.md
│           ├── adapters/
│           │   ├── issue-source/
│           │   │   ├── github.md
│           │   │   ├── gitlab.md
│           │   │   └── local.md
│           │   └── review-target/
│           │       ├── github-pr.md
│           │       ├── gitlab-mr.md
│           │       └── local-diff.md
│           ├── guidelines/
│           │   └── react-ts.md
│           ├── assets/
│           │   ├── CLAUDE.md.template
│           │   ├── dev-workflow.local.md.template
│           │   ├── overview/               # 5 份：requirements / tech-arch / tech-design / tech-memory / tech-rule-overview.md.template
│           │   ├── tech-arch/              # 5 份：tech-stack / project-type / layering / dependency-graph / deploy.md.template
│           │   └── insights/_template.md
│           └── references/
│               ├── frontend-check.md       # /cr 前端规范
│               ├── language-checks.md      # JS/TS 通用
│               ├── security-checks.md      # 前端安全
│               └── sdd-structure.md        # 文档结构规范 v1.0
├── docs/
│   ├── design.md                           # 本文档
│   ├── contributing.md
│   └── adapter-authoring.md                # 如何新增 adapter
├── CHANGELOG.md
├── LICENSE                                 # MIT
├── README.md                               # 项目主页
└── CLAUDE.md                               # 仓库自己的 AI 指引
```

### 8.2 版本与发布

- 初始版本 `0.1.0`（pre-1.0，允许破坏性变更）
- Keep a Changelog + SemVer
- `plugin.json` 版本与 `marketplace.json` 同步
- 手动打 tag + 在 GitHub Releases 写 release notes

---

## 9. 关键决策记录

| # | 决策项 | 结论 | 理由 |
| --- | --- | --- | --- |
| 1 | 外部系统耦合方式 | **抽象适配层，默认 GitHub** | 灵活且主流场景零配置 |
| 2 | 知识反哺复杂度 | **完整保留四层** | SDD 核心价值 |
| 3 | 技术栈约束 | **默认 React/TS，其他按需** | 最符合主流 |
| 4 | 分发形态 | **Claude Code plugin marketplace** | 与官方实践一致 |
| 5 | 架构方案 | **单插件 + adapters/ 子目录** | 用户上手轻，扩展点清晰 |
| 6 | `/sdd:init` adapter 选择 | **首次交互问** | 零配置上手 |
| 7 | `plans/<ISSUE-ID>/` 格式 | **三前缀（gh-123 / gl-456 / local-...）** | 视觉上一眼知道 adapter |
| 8 | 反哺关键词路由 | **三条硬规则 + E 扩展** | 心智负担最小 |
| 9 | `/sdd:verify` 独立 Lint phase | **加（Phase 5）** | 开源 React 项目 eslint 标配 |
| 10 | Phase 4 代码探索策略 | **Explore subagent** | 保护主 Agent 上下文 |

---

## 10. 非目标说明

以下事项**明确不做**，列出以避免后续 scope creep：

- ❌ 跨框架适配层（Vue / Svelte / Angular 完整内置）
- ❌ 独立 CLI / npm 包
- ❌ 替代测试框架 / lint / typecheck 工具本身
- ❌ 内置 GitLab / Gitea / 企业 MCP（用户自装）
- ❌ `bugs/` 扁平目录约定
- ❌ 自动化发布流水线（手动打 tag + GitHub Releases）
- ❌ 国际化（所有文档统一中文，README 例外可英文）

---

**End of design doc.**
