---
name: init
description: 【SDD 工作流】opc-sdd 仓库初始化：生成 CLAUDE.md + docs/ 索引-子文件骨架 + .claude/dev-workflow.local.md 配置。四轮 AskUserQuestion 收集项目类型/issue 来源/审查目标/门禁命令；Phase 4 派 Explore subagent 按档位探索产出 tech-arch 子文件；支持 NEW / LEGACY_FLAT / MIGRATED / RESET 四种幂等模式。触发条件：用户说 /sdd:init、初始化 SDD、或首次在项目中接入 opc-sdd 工作流时使用。
argument-hint: "[--reset]"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, Agent, TodoWrite
---

# opc-sdd 仓库初始化

在当前项目仓库中初始化 SDD 工作流，产出 `CLAUDE.md` + `docs/` 索引-子文件骨架 + `.claude/dev-workflow.local.md`。对存量扁平 overview 自动备份并拆分迁移。

## 参数

- 无参数 → **正常模式**：幂等，已存在的文件不覆盖，只补缺
- `--reset` → **强制重建**：基于备份回写骨架，已存在的文件将被模板覆盖（需二次确认）

## 核心原则

- **幂等优先**：多次执行不破坏既有内容
- **不覆盖用户改动**：存量 `CLAUDE.md` 只追加 SDD 章节，原内容一字不改
- **存量拆分有备份**：迁移前整个 `docs/` 复制为 `docs.backup-<timestamp>/`
- **tech-memory 留空**：`docs/tech-memory/` 由后续 `/sdd:distill` 蒸馏产生，init 阶段不塞内容
- **无配置不生成**：`tech-rule/` 只在检测到 `.eslintrc*` / `tsconfig.json` / `.prettierrc` 时生成对应子文件，**不凭空写**

---

## Phase 0：环境检测

检测当前项目状态，判定四种模式之一：

| 判据 | 模式 |
| --- | --- |
| 无 `docs/` 且无 `CLAUDE.md` | `NEW`（全新项目） |
| 有 `docs/*.md` 扁平结构（无 `docs/*-overview.md`） | `LEGACY_FLAT`（存量扁平） |
| 有 `docs/*-overview.md` + 任一子目录（`docs/tech-arch/` 等） | `MIGRATED`（已迁移，幂等补缺） |
| 用户传 `--reset` 参数 | `RESET`（强制重建） |

### 执行步骤

1. `Bash` `ls docs/ 2>/dev/null` 检测 `docs/` 目录存在性
2. `Bash` `ls docs/*-overview.md 2>/dev/null` 检测 overview 索引文件
3. `Bash` `ls docs/*.md 2>/dev/null | grep -v overview` 检测扁平内容文件
4. 解析命令行参数，判断是否含 `--reset`
5. 综合以上信号判定 `{init_mode}`：
   - 若 `--reset` → `AskUserQuestion` 二次确认：「`--reset` 会基于备份回写骨架，已存在的子文件将被模板覆盖。继续吗？」确认后 `{init_mode} = RESET`
   - 否则按上表判定
6. `TodoWrite` 建立本次 init 的任务清单（按模式选子流程）：
   - `NEW` → Phase 1 → 2 → 3 → 4 → 5 → 6
   - `LEGACY_FLAT` → Phase 1 → 2 → 3.5（迁移）→ 4（仅补缺）→ 5 → 6
   - `MIGRATED` → Phase 1 → 2（仅补缺）→ 4（仅补缺）→ 5（仅追加）→ 6
   - `RESET` → Phase 1 → 2（强制备份）→ 3 → 4 → 5 → 6

### 输出

打印检测结果：

```
检测到模式：{init_mode}
- docs/ 目录：{存在 / 不存在}
- CLAUDE.md：{存在 / 不存在}
- overview 索引：{N 个 / 0 个}
- 扁平文件：{N 个 / 0 个}

本次将执行：{子流程描述}
```

---

## Phase 1：采集项目配置（四轮 AskUserQuestion）

依次问用户 4 轮，收集配置信息。所有问题都支持 "Other" 自定义。

### Q1 项目类型

`AskUserQuestion` header="项目类型"，选项：

- `react-ts`：React + TypeScript（`/sdd:exec` 将加载内置 `guidelines/react-ts.md`）
- `vue-ts`：Vue + TypeScript（**无内置指南**，提示用户后续自补 `docs/tech-rule/`）
- `svelte-ts`：Svelte + TypeScript（同上）
- `node-ts`：Node.js + TypeScript 后端（同上）
- `Other`：追问自定义 `project_type` 值

记录 `{project_type}`。

### Q2 Issue 来源

`AskUserQuestion` header="Issue 来源"，选项：

- `github`：GitHub Issues（需本地装 `gh` CLI，且需要 `github_repo`）
- `gitlab`：GitLab Issues（需 `GITLAB_TOKEN` 环境变量，且需要 `gitlab_project`）
- `local`：无 tracker，手写需求文件

记录 `{issue_source}`。按选择追问：

- `github` → `AskUserQuestion` 单问 `github_repo` 的值（header="GitHub 仓库"），格式 `owner/repo`；记录 `{github_repo}`
- `gitlab` → 连问 `gitlab_project`（header="GitLab 项目路径"）与 `gitlab_host`（header="GitLab Host"，默认 `gitlab.com`）；记录 `{gitlab_project}` 与 `{gitlab_host}`
- `local` → 无附加问题

### Q3 代码审查目标

`AskUserQuestion` header="审查目标"，选项根据 Q2 结果推导：

| `{issue_source}` | 默认 | 可选 |
| --- | --- | --- |
| `github` | `github-pr` | `local-diff` |
| `gitlab` | `gitlab-mr` | `local-diff` |
| `local` | **强制** `local-diff`（不给选项，直接确认） | — |

记录 `{review_target}`。

### Q4 门禁命令

在问之前先**探测默认值**（用 `Bash` 一次性拉齐）：

| 字段 | 探测规则 | 默认值 |
| --- | --- | --- |
| `typecheck_cmd` | `ls tsconfig.json 2>/dev/null` 有输出 | `"tsc --noEmit"`，否则空字符串 |
| `lint_cmd` | `ls .eslintrc* eslint.config.* 2>/dev/null` 有输出 | `"eslint ."`，否则空字符串 |
| `test_cmd` | `jq -r '.scripts.test // empty' package.json`；非空且不等于 `"echo \"Error: no test specified\" && exit 1"` | 该 scripts 值，否则空字符串 |
| `playground_enabled` | 无需探测 | `auto` |

展示探测结果给用户，`AskUserQuestion` 让用户确认或调整每个字段。实现者可选择 4 次单问 或 1 次多项确认（UX 自决）。

记录 `{typecheck_cmd}` / `{lint_cmd}` / `{test_cmd}` / `{playground_enabled}`。

---

## Phase 2：写 `.claude/dev-workflow.local.md`

### 执行步骤

1. `Bash` `mkdir -p .claude/`
2. `Read` `.claude-plugin/plugins/opc-sdd/assets/dev-workflow.local.md.template`
3. 替换占位符：

   | 占位符 | 值来源 |
   | --- | --- |
   | `{{PROJECT_NAME}}` | `jq -r '.name' package.json`，无则询问用户 |
   | `{{PROJECT_TYPE}}` | Phase 1 Q1 答案 |
   | `{{ISSUE_SOURCE}}` | Phase 1 Q2 答案 |
   | `{{REVIEW_TARGET}}` | Phase 1 Q3 答案 |
   | `{{TYPECHECK_CMD}}` / `{{LINT_CMD}}` / `{{TEST_CMD}}` | Phase 1 Q4 答案 |
   | `{{PLAYGROUND_ENABLED}}` | Phase 1 Q4 答案 |
   | `{{GITHUB_REPO}}` | Phase 1 Q2 追问（仅 github），否则空 |
   | `{{GITLAB_PROJECT}}` / `{{GITLAB_HOST}}` | Phase 1 Q2 追问（仅 gitlab），否则空 |

4. 若文件已存在：`AskUserQuestion`「`.claude/dev-workflow.local.md` 已存在，是否覆盖？（默认：否，保留原文件）」；选否则跳过 Write。
5. `Write` 到 `.claude/dev-workflow.local.md`。

### 不变式

- `NEW` / `RESET` 模式：总是 Write
- `MIGRATED` 模式：仅当文件不存在时 Write，否则跳过
- `LEGACY_FLAT` 模式：与 `MIGRATED` 相同

---

## Phase 3：生成 `docs/` 骨架

**仅 `NEW` 与 `RESET` 模式执行**。`MIGRATED` 跳过（骨架已有），`LEGACY_FLAT` 走 Phase 3.5 迁移子流程。

### 执行步骤

1. 创建子目录：

   ```bash
   mkdir -p docs/requirements docs/tech-arch docs/tech-design docs/tech-memory docs/tech-rule docs/insights
   ```

   每个目录写入 `.gitkeep` 占位。

2. 从 `assets/overview/` 复制 5 份模板到 `docs/`（移除 `.template` 后缀）：

   - `requirements-overview.md.template` → `docs/requirements-overview.md`
   - `tech-arch-overview.md.template` → `docs/tech-arch-overview.md`
   - `tech-design-overview.md.template` → `docs/tech-design-overview.md`
   - `tech-memory-overview.md.template` → `docs/tech-memory-overview.md`
   - `tech-rule-overview.md.template` → `docs/tech-rule-overview.md`

   实现方式：`Read` 模板 → `Write` 到目标路径（不做占位符替换，overview 是纯索引骨架）。

3. 从 `assets/insights/_template.md` 复制到 `docs/insights/_template.md`。

### 不变式

- **`docs/tech-memory/` 留空**（仅 `.gitkeep`），不由本 Phase 生成任何 `.md` 内容
- `RESET` 模式可覆盖既有 overview；其他模式不覆盖

---

## Phase 3.5：扁平 overview 迁移（仅 `LEGACY_FLAT` 模式）

### 执行步骤

1. **备份**（阻断式，失败则终止）：

   ```bash
   timestamp=$(date +%Y%m%d-%H%M%S)
   cp -r docs/ docs.backup-${timestamp}/
   ```

   记录 `{backup_dir}`。若已有 `docs/insights/`，一并备份。

2. 枚举待拆 overview（按本规范命名，非空且含 `## ` 二级标题）：

   - `docs/requirements-overview.md`
   - `docs/tech-arch-overview.md`
   - `docs/tech-design-overview.md`
   - `docs/tech-memory-overview.md`
   - `docs/tech-rule-overview.md`

3. 对每个待拆 overview，派一个拆分 subagent（见下方 prompt 模板）。主 Agent 并行分发，不亲自拆。

4. subagent 返回后，展示拆分预览给用户（条数、每条的 title / tags / summary），`AskUserQuestion` 让用户选择：
   - `✅ 接受` → 从 staging 目录落地到正式路径
   - `⚙ 部分修改` → 让用户指出要合并/剔除的条目，主 Agent 按指示调整 staging 内容后落地
   - `✗ 保持单文件不拆` → 跳过此 overview，保留原貌

5. 全部 overview 处理完后 `rm -rf docs/.migration-staging/`。

### 拆分 subagent prompt 模板

```
你是一个 Markdown 拆分 subagent，负责把一个扁平 overview 文件按二级标题拆成独立子文件。

### 输入
- 目标 overview：{target_overview}
- 目标子目录：{target_subdir}
- 备份目录：{backup_dir}
- 项目类型：{project_type}

### 执行步骤
1. Read 目标 overview
2. 按 `## ` 切块，每块视为一个候选子文件
3. 对每个候选块提取：
   - title：取 `## ` 标题
   - slug：kebab-case 英文（中文按核心词转英文）
   - 文件名：
     - tech-arch / requirements → `YYYY-MM-DD_<slug>.md`（取 git log 首次出现日期，无则今日）
     - tech-memory / tech-rule / tech-design → `<slug>.md`（不带日期）
   - tags：3-5 个小写英文 tag
   - summary：正文第一段摘要，50 字内
   - frontmatter：
     - tech-arch / requirements：含 `created` / `updated`
     - tech-memory / tech-rule / tech-design：**不写 `created` / `updated`**
     - 所有类型：`status: active`，`source_iteration:` 留空（存量来源不可考）
4. 写入临时区 `docs/.migration-staging/{target_subdir}/`
5. 生成新 overview 预览 `docs/.migration-staging/{target_overview_basename}.new`：
   - tech-arch → 四段式 `链接 · tags · 日期 · 摘要`
   - 其他 → 三段式 `链接 · tags · 摘要`

### 返回（JSON）
{
  "target": "<overview 路径>",
  "staged_count": <条数>,
  "staged_dir": "<staging 目录>",
  "new_overview_preview": "<预览路径>",
  "items": [{"title": "...", "tags": [...], "summary": "..."}]
}
```

---

## Phase 4：派 Explore subagent 做代码探索

**目的**：基于代码扫描结果生成"有肉"的 `docs/tech-arch/` 子文件；`tech-rule/` 按实际配置提炼；`tech-design/` 只落入口级。

### 4.1 档位判定（主 Agent 先做，信号扫描不派 subagent）

扫以下信号：

```bash
# 依赖数
dep_count=$(jq '(.dependencies // {} | length) + (.devDependencies // {} | length)' package.json 2>/dev/null || echo 0)

# 代码行数（主源码目录）
loc=$(find src 2>/dev/null \( -name '*.ts' -o -name '*.tsx' -o -name '*.js' -o -name '*.jsx' -o -name '*.vue' -o -name '*.svelte' \) -print0 | xargs -0 wc -l 2>/dev/null | tail -1 | awk '{print $1}')

# monorepo 判定
has_workspaces=$(jq -r '.workspaces // empty' package.json 2>/dev/null)
has_packages_dir=$(ls -d packages/ 2>/dev/null)
```

判档位：

| 档位 | 判据 |
| --- | --- |
| **S** | 单包（无 workspaces / 无 `packages/`） AND 依赖 < 30 AND 代码 < 5000 行 |
| **M** | 单包中型（5000 ≤ 代码 < 20000） |
| **L** | monorepo OR 代码 ≥ 20000 行 |

输出档位给用户（展示依据信号），不需要确认，直接进入下一步。

### 4.2 Explore subagent 派发（产出 tech-arch 子文件）

派 **一个** Explore subagent，`Agent` 调用，prompt 模板：

```
你是一个代码探索 subagent。请探索当前项目（根目录：<abs_path>），档位为 <S/M/L>，并按以下清单产出对应 tech-arch 子文件的**完整内容**（不是大纲）。

### 需要产出（按档位选）
- S 档产出：tech-stack.md、project-type.md
- M 档产出：S 档 + layering.md
- L 档产出：M 档 + dependency-graph.md、deploy.md

### 每份子文件的格式
见 `~/Desktop/oss/opc-sdd/.claude-plugin/plugins/opc-sdd/assets/tech-arch/<name>.md.template`。以该模板为骨架，填充真实内容。

### 产出硬规则
- frontmatter 必填：title / tags / summary / created（今日日期） / updated（今日日期） / status: active
- 正文章节按模板骨架填充，**禁止残留 `{{...}}` 占位符**
- **禁止列具体版本号**（tech-stack 的维度、dependency-graph 的库都只写名称 + 说明；版本号以 package.json 为唯一真源，避免文档漂移）
- 每份子文件不超过 150 行
- 扫描结果为空时不凭空想象——此时只写 frontmatter + 一句「待补：扫描到 0 个入口，后续迭代时补充」
- 文件路径引用必须实际存在

### 各子文件的内容指引
- tech-stack.md：语言/框架/状态管理/网络/存储/UI/I18n/监控/构建/静态检查等维度的选型（markdown 表格）
- project-type.md：项目类型（react-ts / vue-ts 等）+ 交付形态（app / lib / cli / service）+ 目标运行环境
- layering.md：顶层目录树（`ls src/` 或主源码目录的一级子目录）+ 每个目录的职责说明
- dependency-graph.md：workspaces / tsconfig paths / 关联外部库 推导出的依赖关系
- deploy.md：Dockerfile / CI 配置 / charts / fastlane / android+ios 壳 的部署入口；无则写「未探测到部署配置」

### 返回格式
单条 JSON 回复，key 为文件名（不含 .md），value 为完整文件内容字符串：

{
  "tech-stack": "---\ntitle: ...\n---\n\n# 技术栈清单\n\n...",
  "project-type": "---\n...\n---\n\n# 项目类型\n\n...",
  ...
}
```

### 4.3 落盘

主 Agent 收到 subagent JSON 回复后：

1. 解析 JSON
2. 对每个 key-value：`Write` 到 `docs/tech-arch/<key>.md`
3. 从每份文件的 frontmatter 提取 `title` / `tags` / `summary` / `updated`，追加到 `docs/tech-arch-overview.md` 的「按主题」章节（**四段式** `链接 · tags · 日期 · 摘要`）

### 4.4 tech-rule/ 提炼（主 Agent 自己做，**不派 subagent**）

按实际配置存在与否生成：

| 配置文件 | 存在则生成 | 正文翻译来源 |
| --- | --- | --- |
| `.eslintrc*` / `eslint.config.*` | `docs/tech-rule/eslint-rules.md` | 提取 `extends` + 项目显式 `rules`，每条加一句用途说明 |
| `tsconfig.json` | `docs/tech-rule/typescript-rules.md` | 提取 `compilerOptions.strict` / `noImplicitAny` / `strictNullChecks` / `paths` 等 |
| `.prettierrc*` / `prettier.config.*` | `docs/tech-rule/prettier-rules.md` | 列配置项 + 一句话说明 |

**无对应配置 → 不生成**（不凭空写）。

frontmatter 必填：`title` / `tags` / `module` / `summary` / `status: active`；**不写 `created` / `updated`**（tech-rule 不记录时间）。

生成后追加 `docs/tech-rule-overview.md` 三段式条目（`链接 · tags · 摘要`）。

### 4.5 tech-design/ 入口级（主 Agent 自己做）

探测项目常见状态管理依赖：

```bash
jq -r '.dependencies + .devDependencies | keys[]' package.json 2>/dev/null | grep -E '^(redux|@reduxjs/toolkit|zustand|jotai|mobx|recoil|@tanstack/react-query|swr|pinia|vuex)$'
```

若命中任一依赖 → 生成 `docs/tech-design/state-management.md`（入口级，< 50 行）：

- 用了哪个库（从依赖识别）
- 入口文件位置（`Grep` store 配置，如 `src/store/`、`src/stores/index.ts`）
- 一句话数据分层原则
- 末尾：「具体 slice/store 设计由后续迭代补充」

frontmatter 必填：`title` / `tags` / `module` / `summary` / `status: active`；**不写 `created` / `updated`**。

生成后追加 `docs/tech-design-overview.md` 三段式条目。

### 4.6 模式门控

| 模式 | Phase 4 执行 |
| --- | --- |
| `NEW` | 全部执行（4.2 + 4.4 + 4.5） |
| `RESET` | 全部执行并覆盖 |
| `MIGRATED` | 仅补缺（目标文件已存在 → 跳过） |
| `LEGACY_FLAT` | 仅补缺（若 Phase 3.5 拆分产出同名文件 → 跳过） |

---

## Phase 5：CLAUDE.md 整合

### 5.1 已有 CLAUDE.md（只追加，不改原内容）

1. `Read` 现有 `CLAUDE.md`
2. 检查是否已含 SDD 章节（关键词：`SDD 工作流` / `/sdd:init` / `/sdd:plan`）
   - 已含 → 跳过（幂等保护），打印「CLAUDE.md 已含 SDD 章节，跳过追加」
   - 未含 → `Edit` 在文件末尾追加：

     ```markdown

     ---

     ## SDD 工作流（由 /sdd:init 追加）

     本项目使用 opc-sdd 规范。完整命令：

     - `/sdd:init`：首次初始化（本项目已跑）
     - `/sdd:plan <issue>`：产出迭代规格 `plans/<ISSUE-ID>/`
     - `/sdd:exec <issue>`：分批开发 + 批次验证
     - `/sdd:verify`：门禁 + 三层复盘
     - `/sdd:commit`：语义化提交 + 收尾检查
     - `/sdd:distill`：按需蒸馏 insights 到 `docs/tech-*`
     - `/sdd:garden`：按需文档健康度维护
     - `/cr`：旁路代码审查

     工作流概览与文档结构见 `docs/` 目录与 `.claude/dev-workflow.local.md`。
     ```

3. **禁止改写或合并原内容**：原文件是人工维护成果，必须保留。

### 5.2 无 CLAUDE.md（全量生成）

1. `Read` `.claude-plugin/plugins/opc-sdd/assets/CLAUDE.md.template`
2. 替换占位符：

   | 占位符 | 值来源 |
   | --- | --- |
   | `{{PROJECT_NAME}}` | `jq -r '.name' package.json`；无则用目录名 |
   | `{{ONE_LINE_DESCRIPTION}}` | `jq -r '.description' package.json`；若为空或为 null，`AskUserQuestion` 问用户一句话 |
   | `{{HIGH_FREQ_COMMANDS_FROM_PACKAGE_JSON}}` | 从 `jq -r '.scripts' package.json` 中按常用度（dev / build / test / lint / typecheck / start）选 5-8 条，格式化为 markdown 列表，形如 `- \`npm run dev\`：启动开发服务器` |

3. `Write` 到 `CLAUDE.md`。

---

## Phase 6：收尾提示

打印：

```
✅ SDD 初始化完成

本次模式：{init_mode}
生成内容：
- .claude/dev-workflow.local.md（{新建 / 已存在保留 / 已覆盖}）
- docs/ 骨架（5 overview + 5 子目录 + insights 模板）
- docs/tech-arch/：{生成的子文件列表，来自 Phase 4 档位}
- docs/tech-rule/：{生成的子文件列表，或"未检测到 lint/tsconfig/prettier 配置，跳过"}
- docs/tech-design/state-management.md：{生成 / 未检测到状态管理依赖，跳过}
- CLAUDE.md（{新建 / 已存在追加 SDD 章节 / 已含 SDD 章节跳过}）

下一步：
1. 检查 .claude/dev-workflow.local.md 配置是否正确
2. 看一眼 CLAUDE.md，有偏差直接让 Claude 改
3. 拿到第一个 issue 时跑 /sdd:plan <issue>
   - github: /sdd:plan 123 或 /sdd:plan #123
   - gitlab: /sdd:plan 456
   - local:  /sdd:plan "标题描述"

反哺库 docs/tech-memory/ 故意留空——它会在你跑完第一轮
/sdd:verify 和 /sdd:distill 后开始积累。

{若有 backup_dir：备份目录：docs.backup-<timestamp>/（LEGACY_FLAT / RESET 迁移前的快照，可手动回滚）}
```

---

## 禁止事项

- ❌ **Phase 4 不得生成 `docs/tech-memory/` 任何条目**（不变式 3，由 `/sdd:distill` 蒸馏产生）
- ❌ **不得在 NEW 以外模式全量覆盖已有文件**（`RESET` 除外，且 `RESET` 已做备份和二次确认）
- ❌ **不得修改用户已有 `CLAUDE.md` 的原有内容**（只在文件末尾追加 SDD 章节，heading 不改、正文不删、顺序不动）
- ❌ **Phase 4 主 Agent 不得自己做大规模代码扫描**（仅做档位信号扫描；具体 tech-arch 子文件内容必须派 Explore subagent 产出，以保护主 Agent 上下文）
- ❌ **tech-arch 子文件正文不得列具体版本号**（以 `package.json` 为唯一真源，避免文档漂移）

---

## 常见异常与处理

| 异常 | 处理 |
| --- | --- |
| `docs/` 存在但非标准结构（有 overview 但子目录名不符） | `AskUserQuestion` 询问：重命名子目录 / 保留 / 终止 |
| 存量 overview 内容过短（< 200 行、< 3 个二级标题） | `AskUserQuestion` 询问是否保持单文件不拆，默认保留 |
| Phase 3.5 拆分 subagent 返回异常 | 跳过该 overview，记入最终报告，不阻塞其他 overview |
| CLAUDE.md 已含 SDD 章节 | 跳过追加，打印幂等保护提示 |
| `--reset` 无备份可依 | 拒绝执行，提示：「请先正常执行 /sdd:init 产生初始骨架，再使用 --reset」 |
| Phase 4 Explore subagent 返回非 JSON 或 JSON 解析失败 | 重试 1 次；仍失败则降级为仅生成 `project-type.md`（主 Agent 自己写，基于 Phase 1 Q1 答案），其他 tech-arch 子文件记为"待补"占位 |
| `jq` 命令不存在 | 降级为 `grep` + `sed` 手工解析 package.json，或提示用户安装 `jq` |

---

## 设计约束（开发者参考）

- **不允许**本 skill 触碰 `plans/` 目录（那是 `/sdd:plan` 的领地）
- **不允许**修改用户手写的子文件内容（只改索引 overview）
- **不允许**把 Phase 4 的探索结果当成 tech-memory 塞入（避免 init 阶段瞎编反哺）
- **不允许** Explore subagent 在扫描结果为空时编造内容（只写 frontmatter + 「待补」占位）
- `Phase 3.5` 的拆分 subagent **只读**原 overview，写入只能到 `docs/.migration-staging/`
- CLAUDE.md 的「已存在」分支**只能追加**，禁止改原内容

---

## 依赖的文档规范

本 skill 的所有产出严格遵循 `references/sdd-structure.md`：

- overview 索引格式：
  - tech-arch / requirements → **四段式** `链接 · tags · 日期 · 摘要`（需要记录时间）
  - tech-memory / tech-rule / tech-design → **三段式** `链接 · tags · 摘要`（长期知识不记录时间）
- frontmatter schema：
  - 必填：`title` / `tags` / `summary` / `status`
  - 仅 tech-arch 与 requirements 需写 `created` / `updated`
- insights 文件名：`YYYY-MM-DD-<slug>.md`（草稿态带日期）
