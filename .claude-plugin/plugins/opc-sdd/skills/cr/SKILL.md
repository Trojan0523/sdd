---
name: cr
description: 前端专用的代码审查 skill，执行 8 阶段结构化工作流：审查范围确定（MR/指定文件/本地 diff）→ Git 状态阻断 → 历史审查检测（首次/跟进分流）→ 逐文件审查 → 前端规范检查 → 安全检查 → 严重问题二次核查（对每条 [严重] 候选独立 subAgent 复核，过滤误报/降级次优写法）→ 回写反馈。跟进模式自动对比上轮问题修复状态。支持 github-pr / gitlab-mr / local-diff 三种 review_target。触发：/cr、代码审查、review PR。
argument-hint: "[<file-path> | <PR URL> | <PR number>]"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, Agent
---

# /cr — 前端代码审查工作流

## 参数

- `target`（可选）：PR/MR URL、PR/MR number、本地文件路径，或空
  - GitHub PR URL：`https://github.com/owner/repo/pull/123` → **github-pr 模式**
  - GitLab MR URL：`https://gitlab.xxx/group/project/-/merge_requests/456` → **gitlab-mr 模式**
  - 纯数字 `123` 或 `#123`：按 `.claude/dev-workflow.local.md` 中的 `review_target` 值决定走 github-pr 还是 gitlab-mr
  - 文件路径（文件存在） → **local-files 模式**（审查指定文件，走 local-diff adapter）
  - 未提供 → **local-diff 模式**（审查当前未提交的改动）

---

## 工作流总览（8 阶段）

| #   | 阶段                 | 类型    | 适用模式                    |
| --- | -------------------- | ------- | --------------------------- |
| 1   | 审查范围确定         | 📋 必须 | 通用                        |
| 2   | Git 状态检查         | 🚫 阻断 | 通用（按 adapter 分流）     |
| 3   | 历史审查检测         | 📋 必须 | 通用（按 adapter 分流）     |
| 4   | 分析变更 + 逐文件审查 | 📋 必须 | 通用                        |
| 5   | 前端规范检查         | 📋 必须 | 通用                        |
| 6   | 安全检查             | ⚠️ 强制 | 通用                        |
| 6.5 | 严重问题二次核查     | 🔍 必须 | 通用（有 `[严重]` 候选时）  |
| 7   | 提交反馈             | 📋 必须 | 通用（按 adapter 分流）     |

**不变式**：

- Phase 2 是硬门禁，失败时终止并（远程模式下）写阻断评论，不得绕过。
- **Phase 6.5 是严重问题的防误报关卡**：Phase 4-6 产出的每条 `[严重]` 候选都必须经过独立 subAgent 二次核查；未通过核查的一律降级或过滤，不允许直接进入 Phase 7 报告。
- Phase 7 必须按 `review_target` 分流：github-pr / gitlab-mr 回写远程评论 + Console 简报，local-diff 仅 Console（可选 Write 到 `plans/<ISSUE-ID>/code-review-*.md`）。
- 不依赖任何第三方 MCP（如 gitlab-review-server）；全部通过 `gh` CLI / REST API（curl）/ 本地 `git` 实现。

---

## Phase 1：审查范围确定

### 1.1 判定 review_target

按以下优先级解析用户输入：

| 输入形式                                                         | review_target | 说明                                                           |
| ---------------------------------------------------------------- | ------------- | -------------------------------------------------------------- |
| URL 匹配 `https?://github\.com/.+/pull/\d+`                      | `github-pr`   | 直接从 URL 推出 owner/repo + PR number                         |
| URL 匹配 `https?://.+/-/merge_requests/\d+`                      | `gitlab-mr`   | 直接从 URL 推出 project + MR iid                               |
| 纯数字 `123` / `#123` / `!123`                                   | 按配置回退    | 读 `.claude/dev-workflow.local.md` 的 `review_target` 字段决定 |
| 参数是存在的文件路径（相对 / 绝对路径）                          | `local-diff`  | local-files 子模式（循环对每个文件做文件级审查）               |
| 未提供任何参数                                                   | `local-diff`  | 审查当前未提交的改动                                           |

判定后，输出一行模式标识到 Console：

```
[mode] <review_target> (<sub-mode 如 github-pr / local-files>)
```

### 1.2 读取对应 adapter

| review_target | adapter 文件                                                             |
| ------------- | ------------------------------------------------------------------------ |
| `github-pr`   | `.claude-plugin/plugins/opc-sdd/adapters/review-target/github-pr.md`     |
| `gitlab-mr`   | `.claude-plugin/plugins/opc-sdd/adapters/review-target/gitlab-mr.md`     |
| `local-diff`  | `.claude-plugin/plugins/opc-sdd/adapters/review-target/local-diff.md`    |

**用 Read 工具读该 adapter**，把其中的「解析输入」「取 diff」「检测历史评论」「Git 状态检查」「回写」指令作为后续 Phase 2/3/4/7 的执行脚本。

### 1.3 前置校验

- 若 `review_target=github-pr` 但 `gh` 未安装或未登录 → 报错并中止（让用户执行 `gh auth login`）
- 若 `review_target=gitlab-mr` 但 `GITLAB_TOKEN` 未设置 → 报错并中止
- 若 `review_target=local-diff` 但不在 git 仓库 → 报错并中止

---

## Phase 2：Git 状态检查（🚫 阻断）

按 Phase 1 选中的 adapter 中的「Git 状态检查」章节执行：

### github-pr 模式

- `gh pr view <pr-ref> --json mergeable`：返回 `CONFLICTING` → 阻断
- `gh pr view <pr-ref> --json baseRefName`：落后 base 分支（diff 统计异常）→ 阻断

### gitlab-mr 模式

- `GET /merge_requests/{iid}`：`has_conflicts: true` → 阻断
- `diff_refs.base_sha` 与 base 分支最新 commit 不一致 → 落后阻断

### local-diff 模式

- 当前分支是主分支（main/master）且有未提交 → 提示切 feature 分支或先提交，中止
- `git status` 包含 `both modified`（合并冲突） → 中止
- `git rev-list HEAD..origin/<main>` 有输出 → 提示先 rebase，中止

### 失败处理

- **github-pr / gitlab-mr**：用阻断评论模板生成一条评论，按 adapter 的「回写总评」指令写入远程（见 Phase 7.1），同时 Console 输出阻断提示；**不执行 Phase 3-7**。

  阻断评论模板：

  ```markdown
  ## ⛔ 代码审查已阻断

  检测到以下状态问题，请先处理后再触发审查：

  - <具体阻断原因，如「与 base 分支存在合并冲突」>

  _此审查由 AI 自动生成 (/cr v0.1.0)_
  ```

- **local-diff**：Console 打印阻断原因 + 建议操作，直接中止（不写任何文件）。

---

## Phase 3：历史审查检测

按 adapter 的「检测已跟进历史评论」指令执行。

### 3.1 取历史评论（按 review_target 分流）

| review_target | 取法                                                                                                                                                                 |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `github-pr`   | `gh pr view <pr-ref> --json comments --jq '.comments[] \| select(.body \| startswith("## 代码审查报告") or startswith("## 跟进审查报告"))'`                           |
| `gitlab-mr`   | `curl -sH "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_HOST/api/v4/projects/$PROJECT/merge_requests/$IID/notes"`，过滤 body 以 `## 代码审查报告` / `## 跟进审查报告` 开头 |
| `local-diff`  | 若能从当前分支推断 `ISSUE-ID`（见 3.2），扫 `plans/<ISSUE-ID>/code-review-*.md`；按文件名时间戳排序，最近一份作为上轮源；否则按首次审查处理                         |

**阻断报告**（`## ⛔ 代码审查已阻断`）**不**纳入历史候选——它不含问题列表，无法作为跟进 base。

### 3.2 ISSUE-ID 推断（仅 local-diff）

优先级：

1. 当前分支名含 issue key 模式（如 `feat/ABC-123-xxx` / `fix-GH-456`）→ 取 `ABC-123` / `GH-456`
2. `plans/` 目录只有一个子目录 → 直接用该目录名
3. 多个目录且无法从分支推断 → 跳过历史扫描，按首次审查处理

### 3.3 模式判定

- 历史候选 0 条 → **首次审查**模式（`round_number = 1`）
- 历史候选 ≥ 1 条 → **跟进审查**模式（`round_number = candidates.length + 1`，取 `created_at` 最新的一条作为上轮 `base`）

**不设轮次上限**。

### 3.4 跟进模式：上轮问题提取

从 `base.body`（或 `base` 对应的 Markdown 文件内容）解析：

1. 扫描所有符合 `\[严重\]|\[中等\]|\[建议\]` 级别标记的段落
2. 每段提取：
   - 级别（严重 / 中等 / 建议）
   - 位置（正则 `([^\s:]+\.(tsx?|jsx?|vue|svelte)):(\d+)`）
   - 描述（标记后紧跟的首个非空文本片段）
3. 产出中间表 `{last_issues}`：

   | # | 级别 | 文件 | 行号 | 原描述 |

解析失败（正则未命中）→ 降级为首次审查并 Console 提示「上轮问题无法解析，按首次审查处理」。

---

## Phase 4：分析变更 + 逐文件审查

### 4.1 获取变更（按 adapter）

| review_target | diff 取法                                                                                                |
| ------------- | -------------------------------------------------------------------------------------------------------- |
| `github-pr`   | `gh pr diff <pr-ref>`                                                                                    |
| `gitlab-mr`   | `curl` 调 `/merge_requests/{iid}/changes` 取 `.changes[]`                                                 |
| `local-diff`  | 无参数：`git diff HEAD`；指定文件：`git diff HEAD -- <file>`，若无改动则 `cat <file>` 做文件级审查       |

### 4.2 逐文件审查

对每个变更文件，用 Read 工具加载 `.claude-plugin/plugins/opc-sdd/references/language-checks.md`，按其中的规则逐条核对：

- TypeScript 类型安全（禁 `any` / `unknown` 收窄 / 泛型边界 / 避免 `as` 硬断言）
- null / undefined 处理（可选链 / nullish coalescing / 禁非空断言 `!`）
- 异步 / Promise（catch 兜底、竞态、组件卸载后更新）
- 不可变性（避免直接 mutate、数组方法选型）

每条问题产出候选项格式：

```
[严重] / [中等] / [建议]  <file>:<line> — <问题描述>
命中规则：language-checks.md#<section>
原文：<code snippet>
```

---

## Phase 5：前端规范检查

用 Read 工具加载 `.claude-plugin/plugins/opc-sdd/references/frontend-check.md`，对每个变更文件（组件 / hook / 逻辑）核对：

1. **9 项必查**：网络请求处理 / 订阅 & 监听清理 / 文档 / 代码卫生 / 性能 / 安全与风格 / 组件设计 / 异步安全 / TypeScript
2. **React/Next.js 规范**：稳定 key、useEffect 副作用管理、合理 memoization、条件渲染陷阱（`{count && ...}` 的 0 bug）、`'use client'` / `'use server'` 边界、`next/image` / `next/link`、环境变量命名
3. **可访问性 a11y**：语义化 HTML、`alt`、`label`、可聚焦性、颜色对比度、ARIA 使用
4. **国际化 i18n**：用户可见文案必经 `t()`、`Intl.*` 格式化、复数 ICU、RTL 支持
5. **错误边界**：顶层 ErrorBoundary、关键区域独立边界、错误上报、降级 UI
6. **易误判知识点**：查 `frontend-check.md` 的「易误判」表，**慎报**：
   - `useEffect` cleanup 顺序（cleanup 先于新 effect）
   - `useRef` 在 cleanup 中的值
   - `?.` / `?? ''` / `|| 0` 防御性写法（不是"未处理 null"）
   - `React.StrictMode` 双调用（非 bug）
   - RxJS `throttleTime` 默认 `{ leading: true, trailing: false }`
   - Server Component 不能用 hooks（`'use client'` 之外）

发现违规时，按 Phase 4.2 的候选项格式补充 `[严重]` / `[中等]` / `[建议]`。

> 用户项目自己的 `docs/tech-rule/` 可在此之上叠加——`/cr` 若识别到当前仓库存在 `docs/tech-rule/` 目录，应额外读取其中的规则文件作为叠加规范。

---

## Phase 6：安全检查（⚠️ 强制）

用 Read 工具加载 `.claude-plugin/plugins/opc-sdd/references/security-checks.md`，按**零遗漏原则**（不确定时默认报告）对每个变更文件核对：

- 硬编码密钥 / token / 日志敏感数据
- XSS（`dangerouslySetInnerHTML`、`innerHTML`、`v-html`）
- SSRF（用户提供 URL 被直接传给 `fetch` / `axios`）
- 命令注入（`child_process.exec` / `spawn` 接入用户输入）
- 路径遍历（Node SSR / 文件读写场景）
- 弱加密（MD5、SHA1、ECB）
- 依赖安全（已知高危依赖）

发现违规时，按 Phase 4.2 的候选项格式补充 `[严重]` / `[中等]` / `[建议]`。

---

## Phase 6.5：严重问题二次核查（🔍 防误报关卡）

Phase 4-6 产出的每条 `[严重]` 候选，**在写入 Phase 7 报告之前**必须走独立 subAgent 复核。此关卡的目的是压住「看似严重实则防御性写法」「看似 bug 实则行为差异」的误报——这类误报一旦进入报告，会消耗开发者对 AI 审查的信任。

**`[中等]` / `[建议]` 不走此流程**——它们允许主观判断空间；只有 `[严重]` 声称「必须修复、阻断合并」，误报代价最高，必须强制核查。

### 6.5.1 输入

- `{severe_candidates}`：Phase 4-6 聚合出的所有严重候选，每条包含：级别、文件:行号、问题描述、命中的规则来源（language-checks / frontend-check / security-checks 的具体章节）、原文片段

若 `{severe_candidates}` 为空 → 跳过 6.5，直接进入 Phase 7。

### 6.5.2 逐条二次核查（独立 subAgent）

**对每一条严重候选**，派独立 subAgent（通过 Agent 工具）做复核。**不得合并多条 candidate 到同一 subAgent**——合并会让 agent 偷懒顺着上下文肯定上一条判断，丢失独立复核价值。

subAgent 完整 prompt 模板（原样填充 `<...>` 占位符）：

```
对以下代码审查候选项做二次核查：

候选项：
- 文件：<file>:<line>
- 原文：<code>
- 初判：[严重]
- 理由：<reason>
- 命中规则：<rule_source>（如 frontend-check.md#订阅-监听清理）

审查文件片段：
<读取 file 的 line ± 15 行上下文，包括 import、组件/函数签名、状态管理相关调用>

复核 4 步（逐项回答，不要略过）：

1. 事实核对：原文是否确实是你理解的那样？
   - 如「订阅未退订」：有没有 useEffect return 或 takeUntil / take(1)？cleanup 是否在更外层？
   - 如「dangerouslySetInnerHTML 未 sanitize」：上游是否已用 DOMPurify / sanitize-html？
   - 如「Promise 未 catch」：外层是否有 try/catch 或更高层的错误边界？

2. 易误判核对：是不是防御性写法（`?? ''`、`|| 0`、`?.` 链）？是不是次优但无害的选择？
   - 参考 frontend-check.md 的「易误判知识点」表
   - useEffect cleanup 顺序 / useRef 在 cleanup 中的值 / `?.` / `?? ''` / `React.StrictMode` 双调用 / RxJS throttleTime 默认 / Server Component hooks
   - 如命中，默认倾向于「不成立」，除非能给出不适用该易误判规则的证据

3. 严重性门槛：即使问题真实，它能否阻断合并？真会导致运行时崩溃 / 数据错误 / 安全漏洞 / 内存泄漏？
   - 未达门槛（只是次优写法、可读性问题、潜在性能隐患）→ 应降级为中等或建议，不是严重

4. 证据完备性：能否给出一条可直接展示给开发者的证据（文件:行号 + 原文引用）？
   - 无法给出具体行号原文 → 不成立

输出三档之一：
- confirmed：保留，必须附代码证据（文件:行号 + 原文）
- downgrade：降级为中等或建议，附降级理由
- false_positive：直接不进报告，附简短过滤理由

以严格 JSON 回复（不要 markdown 代码块包裹，直接输出 JSON）：
{
  "verdict": "confirmed" | "downgrade" | "false_positive",
  "confidence": "high" | "medium" | "low",
  "evidence": "具体文件:行号 + 代码原文引用",
  "reason": "一句话核查结论（为什么成立/降级/误报）",
  "suggested_level": "[严重]" | "[中等]" | "[建议]" | null
}

判定规则：
- confirmed：步骤 1-4 全部通过，且 confidence ≥ medium
- downgrade：问题真实但严重性未达门槛，suggested_level 填降级后的级别
- false_positive：命中易误判 / 防御性写法真实存在 / 无法举证
```

### 6.5.3 裁决与落地

主 Agent 根据 subAgent 返回的 `verdict` 处理：

| verdict                      | 动作                                      | 记录                                           |
| ---------------------------- | ----------------------------------------- | ---------------------------------------------- |
| `confirmed` (high/medium)    | 保留为 `[严重]`，携带 `evidence` 进 Phase 7 | 报告中列 `evidence` 作为证据                   |
| `confirmed` (low)            | 保守降级为 `[中等]`                        | 报告注明「核查 confidence=low，保守降级」      |
| `downgrade`                  | 改为 `suggested_level`                    | 报告注明原候选级别与降级理由                   |
| `false_positive`             | 从候选中**移除**，不进 Phase 7             | 仅在 Console 记一行「已过滤 N 条疑似误报」     |

### 6.5.4 产出

- `{final_severe}`：通过核查的严重问题列表（含 evidence）
- `{downgraded}`：被降级的原严重候选列表（合并到对应级别段）
- `{filtered_count}`：被判为误报移除的数量

Phase 7 使用 `{final_severe}` 填报告严重段、`{downgraded}` 合并到中等/建议段、`{filtered_count}` 输出到 Console 摘要。

### 6.5.5 禁止行为

- ❌ 合并多条 candidate 到同一 subAgent（破坏独立性）
- ❌ 主 Agent 自己二次核查（必须用独立 subAgent，避免确认偏误）
- ❌ 为了缩短报告而批量标 `false_positive`（核查必须有证据）
- ❌ 跳过 6.5 直接让 Phase 4-6 的严重候选进入报告
- ❌ 在 `false_positive` 时把原候选写进报告（只在 Console 记过滤计数）

---

## Phase 7：提交反馈

### 7.1 报告内容组织

首次审查与跟进审查用不同标题：

**首次审查模板**：

```markdown
## 代码审查报告

### 严重问题（N 条）
- <file>:<line> — <描述>
  - 证据：`<code snippet>`
  - 建议：<修复思路>

### 中等问题（N 条）
- <file>:<line> — <描述>
  - 建议：<修复思路>
  - _（若是 Phase 6.5 降级）原 [严重] 降级，理由：<reason>_

### 建议（N 条）
- <file>:<line> — <描述>

### 正面反馈
- <可选：值得肯定的做法>

---
_此审查由 AI 自动生成 (/cr v0.1.0)_
```

**跟进审查模板**（第 n 轮，n = `round_number`）：

```markdown
## 跟进审查报告 (第 <n> 轮)

### 上轮问题修复状态（共 M 条）

✅ 已修复：K 条（略，不展开）
❌ 未修复：L 条
🚧 部分修复：P 条

#### ❌ 未修复 / 🚧 部分修复 明细

- <file>:<line> — <原描述>
  - 状态：❌ 未修复 / 🚧 部分修复
  - 当前代码：`<code>`
  - 建议：<修复思路>

### 本轮新发现

#### 严重问题（N 条）
- ...（同首次模板）

#### 中等问题 / 建议
- ...

---
_此审查由 AI 自动生成 (/cr v0.1.0)_
```

**跟进模式修复状态判定**：

对每条 `{last_issues}` 记录：

1. 取上轮的 `file:line`
2. 用 Read 工具读当前文件该行及 ±3 行上下文（或 Bash `sed -n 'N-3,N+3p' <file>`）
3. 比对：
   - 代码未变 → `❌ 未修复`
   - 代码已变且原问题形态消失 → `✅ 已修复`
   - 代码已变但等价/变体问题仍存在 → `🚧 部分修复`
4. 不确定时保守标 `🚧 部分修复`，**不得**标 `✅ 已修复`

**跟进模式不重复列已通过项**——已修复的只在汇总里报数量，不展开明细。

### 7.2 按 adapter 回写（`review_target` 分流）

#### github-pr

1. 把 Phase 7.1 的 Markdown 写到临时文件：

   ```bash
   TMPFILE=$(mktemp /tmp/cr-report-XXXXXX.md)
   # 用 Write 工具把报告写到 $TMPFILE
   ```

2. 回写总评：

   ```bash
   gh pr comment <pr-ref> --body-file $TMPFILE
   ```

3. 如需行内评论（严重问题重点标注），走 `gh api`：

   ```bash
   gh api \
     -X POST \
     /repos/<owner>/<repo>/pulls/<pr-number>/reviews \
     -f event=COMMENT \
     -f body="<顶层总评简述>" \
     -f 'comments[][path]=src/foo.ts' \
     -f 'comments[][line]=42' \
     -f 'comments[][body]=<行内评论内容>'
   ```

#### gitlab-mr

1. 把 Phase 7.1 的 Markdown 做 URL 编码后回写：

   ```bash
   curl -sH "PRIVATE-TOKEN: $GITLAB_TOKEN" \
     -X POST \
     --data-urlencode "body@$TMPFILE" \
     "https://$GITLAB_HOST/api/v4/projects/$PROJECT/merge_requests/$IID/notes"
   ```

2. 行内评论走 discussions API（见 adapter，需附 `position` 对象）。

#### local-diff

1. 把 Phase 7.1 的 Markdown 原样打印到 Console（Markdown 渲染）。
2. 若能推断出 `ISSUE-ID`（Phase 3.2 的规则），同时 Write 一份到：

   ```
   plans/<ISSUE-ID>/code-review-<YYYYMMDD-HHmm>.md
   ```

   - 文件名带时间戳，每轮累积不覆盖
   - 无法推断 ISSUE-ID → 只 Console 输出，不写文件

### 7.3 Console 简报

无论哪种 review_target，都在 Console 输出简报：

```
[cr] 审查完成：<review_target>（<第 n 轮 / 首次>）
  严重: X 条  |  中等: Y 条  |  建议: Z 条
  核查: <len(final_severe)> 严重已核实 | <len(downgraded)> 降级 | <filtered_count> 疑似误报已过滤
  跟进: 已修复 K / 未修复 L / 部分修复 P（仅跟进模式）
```

「核查」一行仅在 Phase 6.5 有降级或过滤时才输出；都是 0 时可省略。

### 7.4 禁止行为

- ❌ 只输出 "审查完成" 等摘要性文字（必须附完整 Markdown 报告）
- ❌ 问用户要不要提交评论（github-pr / gitlab-mr 模式必须自动回写）
- ❌ 跳过任何一个 Phase
- ❌ 在跟进模式把「未解析到上轮问题」当通过处理（应降级为首次审查 + Console 提示）
- ❌ 在跟进报告中重复列出已通过项（✅ 已修复只报数量）
- ❌ 依赖 gitlab-review-server MCP 或其他第三方 MCP

---

## 严重级别约定

| 级别 | 标记     | 说明               | 二次核查               |
| ---- | -------- | ------------------ | ---------------------- |
| 严重 | `[严重]` | 必须修复，阻断合并 | **强制**（Phase 6.5）  |
| 中等 | `[中等]` | 应该修复           | 不强制                 |
| 建议 | `[建议]` | 可选改进           | 不强制                 |
| 正面 | `[赞]`   | 值得肯定的做法     | 不适用                 |

> `[严重]` 声称「必须修复、阻断合并」，误报代价高于其他级别，因此走强制二次核查。`[中等]` / `[建议]` 允许保留主观判断空间，不走核查流程。

---

## 审查原则

### 诚实与谨慎

- 不知道的事情直接说不知道
- 不确定的问题标注「需要验证」，区分「可能的问题」和「确定的 bug」
- 使用直接引用（文件:行号 + 原文）作为事实依据

### 先验证再下结论

- `useEffect` cleanup 执行顺序、RxJS `throttleTime` 默认配置、`?.` 防御性写法等易误判细节，下结论前查 `frontend-check.md` 的「易误判知识点」表

### 避免过度解读

- 不为找问题而找问题
- 留意 `?.` / `|| 0` / `?? ''` 等有意为之的防御性写法
- 区分「真正的 bug」、「行为差异」、「代码风格建议」

---

## 快速参考

### 文件结构

```
plugins/opc-sdd/
├── skills/cr/
│   └── SKILL.md                 # 本文件
├── adapters/review-target/
│   ├── github-pr.md             # github-pr 模式的取 diff / 历史评论 / 回写
│   ├── gitlab-mr.md             # gitlab-mr 模式同上
│   └── local-diff.md            # 本地 diff / 指定文件模式
└── references/
    ├── frontend-check.md        # 前端规范（9 必查 + React/Next + a11y + i18n + 易误判）
    ├── language-checks.md       # JS/TS + 通用代码质量
    └── security-checks.md       # XSS / SSRF / 命令注入 / 弱加密等
```

### Version

v0.1.0（2026-05-12）— opc-sdd 开源版首发：8 阶段工作流 + Phase 6.5 严重问题二次核查关卡 + 跟进审查模式，支持 github-pr / gitlab-mr / local-diff 三种 review_target。不依赖第三方 MCP。
