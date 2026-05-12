---
name: commit
description: 【SDD 工作流】智能代码提交 + SDD 收尾检查。自动分析改动并按语义拆分 commit（conventional commits、最小粒度、自动清理测试代码）；提交完成后检查未蒸馏 insights / 反哺过期标记 / 人工自测状态 / playground 残留 / spec 完整度，仅提示不阻断（人工自测 C 除外）。触发条件：用户说 /sdd:commit、SDD 提交、SDD 收尾时使用。
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, TodoWrite
---

# /sdd:commit — 智能提交 + SDD 收尾检查

当用户调用 `/sdd:commit` 或请求 SDD 工作流的提交时使用此 skill。本 skill 做两件事：

1. **Phase 1：分析改动 + 按文件域拆分语义化 commit**（conventional commits 格式）
2. **Phase 2：SDD 收尾检查**（未蒸馏 insights / 反哺过期 / 人工自测状态 / playground 残留 / spec 完整度）

## 核心原则

- **语义化提交**：conventional commits 格式（`feat:` / `fix:` / `docs:` / `refactor:` / `chore:` / `test:` / `perf:` / `style:`），中文 description
- **最小粒度**：一个 commit 只做一件事；跨多个文件域时必须拆分
- **收尾检查只提示不阻断**：SDD 收尾是"最后提醒"，不是质量门禁。用户可能明确想"先 commit 后 distill"，阻断会反人性
- **例外：人工自测状态 C**：最近一份 test-report 的人工自测标记为「C 待完成」时，🚫 输出强提示（提交本身 Phase 1 已执行，无法回滚，但必须显式告警用户）
- **测试代码防御性清理**：playground 已在 `/sdd:verify` Phase 8 清理；此处只做防御性扫描（`console.log` / `debugger` / `// TODO` 等）

---

## Phase 1：改动分析 + 拆 commit

### 1.1 扫描当前改动

```bash
git status --porcelain
git diff --stat
git diff --cached --stat   # 已 stage 部分
```

**边界情况：**

- 工作区干净（无改动）→ 输出 `✓ 工作区干净，无需提交` 并终止
- 存在合并冲突（`UU` / `AA` / `DD` / `AU` / `UA` / `UD` / `DU` 状态）→ 🚫 拒绝提交：
  ```
  ⚠️ 检测到未解决的合并冲突，请先解决后再提交：
    - <file-path>
  ```
- 当前分支为 `main` / `master` → 询问是否创建 feature 分支：
  ```
  ⚠️ 当前在主分支 {branch}，不建议直接提交。

  选择：
    A. 创建新分支 <type>-YYYYMMDD-<desc> 并切换后提交
    B. 继续在主分支提交（不推荐）
    C. 取消提交
  ```
  选 A → 根据改动类型生成分支名，`git checkout -b <branch>` 后继续。

### 1.2 按文件域拆分

按以下维度将改动文件归类为独立 commit：

| 文件域                                       | Commit 前缀       | 说明                                           |
| -------------------------------------------- | ----------------- | ---------------------------------------------- |
| `docs/**`（不含 `docs/insights/`）           | `docs:`           | 项目文档更新（含 overview / tech-\*）          |
| `docs/insights/**`                           | `docs(insights):` | 未蒸馏洞察草稿（由 `/sdd:exec` 写入）          |
| `plans/<ISSUE-ID>/**`                        | `docs(sdd):`      | SDD 迭代规格文件（1-requirements / 3-exec / …）|
| `src/**` 新增功能                            | `feat:`           | 新功能实现                                     |
| `src/**` 修复 bug                            | `fix:`            | 缺陷修复                                       |
| `src/**` 重构（不改行为）                    | `refactor:`       | 内部结构调整                                   |
| `src/**` 性能优化                            | `perf:`           | 性能提升                                       |
| `src/**` 纯格式                              | `style:`          | 仅格式调整，不影响逻辑                         |
| `tests/**` / `__tests__/**` / `**/*.test.*`  | `test:`           | 测试用例新增 / 修改                            |
| `package.json` + `package-lock.json` / `yarn.lock` / `pnpm-lock.yaml` | `chore(deps):` | 依赖变更**必须**单独成 commit |
| `tsconfig.json` / `.eslintrc*` / `.prettierrc*` / `vite.config.*` / `webpack.config.*` / `.gitignore` | `chore:` | 工具链 / 配置                                  |
| `.github/**` / `.gitlab/**` / CI 脚本         | `chore(ci):`      | CI/CD 配置                                     |
| 其他根目录配置（除 `package.json` 外）        | `chore:`          | 杂项                                           |

**源码目录名兼容**：项目可能用 `app/` / `lib/` / `packages/*/src/` 替代 `src/`，按 `.claude/dev-workflow.local.md` 的 `source_dir` 或项目实际目录结构判定，统一归入 `feat/fix/refactor/…` 前缀。

**`src/` 子类型判定**：由 AI 读 diff 判断——新文件或新增函数 → `feat`；修改条件逻辑 / 错误处理 → `fix`；提取函数、改名、重组 → `refactor`；加 `useMemo` / 换数据结构 → `perf`。不确定时默认 `feat`，并在 commit body 中说明。

### 1.3 生成 commit message

对每个 commit 生成中文 message：

- **标题行**：`<type>(<scope>?): <描述>`，总长 < 60 字
  - 描述具体明确：✅ `feat: 添加订单列表分页功能` / ❌ `feat: 更新代码`
- **body**（可选但推荐）：说明"为什么"，引用 ISSUE-ID / `plans/<ISSUE-ID>/3-exec-design.md` 相关章节
  - 格式参考：
    ```
    <type>(<scope>?): <标题>

    <为什么改 / 关联的设计决策>

    Ref: <ISSUE-ID>
    ```
- **可选 footer**：`Co-Authored-By: Claude <noreply@anthropic.com>`（若项目约定保留则加，否则省略）

### 1.4 展示拆分方案 + 用户确认

展示给用户的输出模板：

```markdown
## 📝 Commit 计划

**当前分支：** <branch-name>
**改动文件：** X 个
**建议拆分：** Y 个 commit

---

### Commit 1: chore(deps): 添加表单验证依赖
**文件 (2):**
- package.json
- package-lock.json
**理由:** 依赖变更必须单独成 commit

---

### Commit 2: feat: 添加登录表单验证功能
**文件 (3):** src/ 目录
- src/components/Login.tsx
- src/components/Login.css
- src/utils/validator.ts
**理由:** 完整的验证功能实现（对应 plans/XXX-1/3-exec-design.md §4.2）

---

### Commit 3: docs(sdd): 补充 XXX-1 迭代 3-exec-design.md
**文件 (1):**
- plans/XXX-1/3-exec-design.md
**理由:** 开发过程中调整的设计决策补充

---

### ⚠️ 需要清理的测试代码
- src/components/Login.tsx:42 `console.log('debug:', data)`
- src/utils/validator.ts:88 `debugger`

---

按此计划提交？（可选择调整）
```

通过 `AskUserQuestion` 让用户选择：

- A. 按此方案提交
- B. 我要调整（让 AI 重新拆分 / 用户手动指定分组）
- C. 取消

### 1.5 执行提交

**提交顺序（按依赖先后）：**

1. `chore(deps):` 优先（依赖变更先入库，后续代码才能 build）
2. `docs(sdd):` 次之（规格文件锁定后再提业务代码）
3. `feat/fix/refactor/perf/style/test` 按语义分组
4. `docs:` / `chore:` / `chore(ci):` 最后

**命令格式（用 HEREDOC 保证换行正确）：**

```bash
git add <具体文件路径>   # 禁止 git add . 或 git add -A

git commit -m "$(cat <<'EOF'
<type>(<scope>?): <描述>

<body：为什么改 / 关联的设计决策>

Ref: <ISSUE-ID>
EOF
)"
```

**测试代码清理**：如 1.4 列出了待清理项，在 `git add` 前先 Edit 文件移除相关行；不由用户手动清理。

---

## Phase 2：SDD 收尾检查（仅提示不阻断，除 2.3）

Phase 1 完成后，逐项扫描 SDD 闭环状态。**输出为提示**，不阻断用户继续工作；2.3 人工自测 C 例外输出 🚫 强提示（但 commit 已执行，无法回滚，只能告警后续修正）。

### 2.1 未蒸馏 insights

```bash
# 扫 docs/insights/*.md 前 20 行 frontmatter
```

筛选 frontmatter 带 `distilled: false` 的文件：

```
⚠️ 发现 N 条未蒸馏 insights：
- docs/insights/YYYY-MM-DD-<slug>.md — <标题>
- docs/insights/YYYY-MM-DD-<slug>.md — <标题>

建议跑 /sdd:distill 蒸馏到 docs/tech-memory/ / tech-rule/ / tech-design/
```

- 无 `docs/insights/` 目录 → 跳过
- 全部 `distilled: true` → 静默通过

### 2.2 反哺过期登记未落地

```bash
# 扫 plans/*/7-review.md 的「反哺过期登记」表
# 识别无 ✅ 已落地 标记的行
```

筛出未落地行：

```
⚠️ 发现 N 条反哺过期未处理（来自 /sdd:verify Phase 8 迭代复盘）：
- plans/<ISSUE-ID>/7-review.md — docs/tech-memory/old-pattern.md — <过期原因>
- plans/<ISSUE-ID>/7-review.md — docs/tech-rule/<slug>.md — <过期原因>

这些是已被证实失效的 tech-memory / tech-rule / tech-design 条目。
建议跑 /sdd:garden 落地 status 变更（deprecated / superseded）。
```

- 无 `plans/*/7-review.md` → 跳过
- 所有行均 `✅ 已落地` → 静默通过

### 2.3 人工自测状态 C（🚫 强提示）

读最新一份 `plans/<ISSUE-ID>/test-report-*.md`（按文件名时间戳排序取最新）的「人工自测确认」章节：

- 状态 = ✅ 已通过 → 静默通过
- 状态 = ❌ 发现问题 → 输出 ⚠️：
  ```
  ⚠️ 最近的 /sdd:verify 报告显示人工自测发现问题。
     本次 commit 不阻断，但请确认问题已修复或记入后续迭代。
  ```
- 状态 = C 待完成 / ⚠️ 待完成 → 🚫 **强提示**：
  ```
  🚫 最近的 /sdd:verify 报告显示人工自测状态为「C 待完成」。
     SDD 工作流要求在 commit 前完成自测确认，本次提交本质上是问题代码入库。

     提交已发生，无法回滚。请立即：
     1. 完成人工自测，更新 test-report-*.md 的「人工自测确认」章节
     2. 若自测发现问题，立即修复并重新提交
     3. 若确认通过，Edit test-report-*.md 将状态改为 ✅ 已通过
  ```

### 2.4 playground 残留

```bash
ls playground/ 2>/dev/null
```

有输出：

```
⚠️ playground/ 目录仍残留：
- playground/<ISSUE-ID>/

playground 不应进入主分支。按理 PT-CLEANUP 任务应由 /sdd:verify Phase 8 触发清理。
建议手动删除：rm -rf playground/<ISSUE-ID>/
（确认 .gitignore 已排除 playground/ 后，残留文件不会进下一 commit）
```

- 无 `playground/` 目录 → 跳过

### 2.5 spec 完整度

从当前分支名或 `plans/` 下最近一次修改的子目录推断 ISSUE-ID，检查完整度：

```
应存在（必选）：
  1-requirements.md
  3-exec-design.md
  4-exec-tasks.md
应存在（若 verify 已跑过，即有 test-report-*.md）：
  7-review.md
可选（启用 playground 复测时）：
  5-test-design.md
  6-test-tasks.md
```

- 缺 1/3/4 任一 → 输出：
  ```
  ℹ️ 本迭代 plans/<ISSUE-ID>/ 不完整，缺失：<list>
     建议：
     - 补齐 spec：/sdd:plan <ISSUE-ID>
  ```
- 有 `test-report-*.md` 但缺 `7-review.md` → 输出：
  ```
  ℹ️ 已运行 /sdd:verify 但缺 7-review.md（Phase 8 迭代复盘未完成）
     建议：重跑 /sdd:verify 触发三层结构化复盘对话
  ```
- 全部齐全 → 静默通过

### 2.6 输出收尾汇总

```
✅ Commit 完成

已提交：N 个 commit
分支：<branch>

SDD 收尾：
  📥 未蒸馏洞察：N 条           {有 / 无}
  ⚠️ 反哺过期登记：N 条          {有 / 无}
  ✅ 人工自测：                 {已通过 / 发现问题 / 🚫 C 待完成 / 无报告}
  ⏭️ Playground 清理：          {已清理 / ⚠️ 仍残留 / 不适用}
  ℹ️ SDD 完整度：               {完整 / 缺失 <list>}

下一步建议：
  - 推送：git push -u origin <branch>
  - 后续：/sdd:distill（蒸馏 insights）/ /sdd:garden（处理反哺过期）
```

---

## 禁止事项

- ❌ 不得在有合并冲突时提交（git 本身会阻止，skill 显式检查并拒绝）
- ❌ 不得一次 commit 跨多个无关域（必须按 Phase 1.2 拆分）
- ❌ 不得用 `--no-verify` 跳过 pre-commit hooks（除非用户明确要求）
- ❌ 不得 commit `playground/` 下的文件（应由 `.gitignore` 排除；若未排除，Phase 1 拒绝将其纳入任何 commit）
- ❌ 不得 `git add .` 或 `git add -A`（避免意外纳入敏感文件 / 大体积目录），应指定具体文件路径
- ❌ 不得在敏感文件变更时静默提交（`.env` / `credentials.*` / `*.pem` / `id_rsa*` 等），命中时拒绝并警告
- ❌ 不得以 Phase 2 收尾检查阻断用户提交（除 2.3 人工自测 C 为强提示，但也不回滚已发生的 commit）
- ❌ 不得修改 `plans/<ISSUE-ID>/` 下任何文件（spec 完整度检查仅提示缺失，不代为生成）
- ❌ 不得在 Phase 2 自动调用 `/sdd:distill` 或 `/sdd:garden`（只提示，交给用户主动触发）

---

## 边界与兼容

### 只有一个文件改动

直接生成单个 commit，跳过拆分展示，但仍走 1.4 的用户确认（可选择"按此方案提交"或"调整 message"）。

### 源码目录非 `src/`

读 `.claude/dev-workflow.local.md` 的 `source_dir` 字段；未配置时按以下优先级探测：`src/` / `app/` / `lib/` / `packages/*/src/`。命中的目录统一视为业务代码域。

### 敏感文件检测

提交前扫描暂存区是否含：

- `.env*`（除 `.env.example`）
- `*.pem` / `*.key` / `id_rsa*`
- `credentials.json` / `secrets.*`
- `node_modules/` 下任何文件

命中 → 🚫 拒绝提交，列出文件，要求用户确认是否需要加入 `.gitignore` 或显式跳过（显式跳过需用户二次确认）。

### 没有 `.claude/dev-workflow.local.md`

跳过 `source_dir` 读取，按默认目录探测逻辑。Phase 2 的 SDD 检查对无 `plans/` / 无 `docs/insights/` 的项目静默跳过——即没有 SDD 产物时本 skill 退化为纯 conventional commits 提交工具。
