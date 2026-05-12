# review-target: github-pr

本文件是 `/cr` 与 `/sdd:verify` Phase 3 主 Agent 在 `review_target: github-pr` 时读取的指令模板。

## 前置条件

- `gh` CLI 已安装、已登录（见 issue-source/github.md 前置）
- 目标 PR 所在仓库的 `github_repo` 已知（从 `dev-workflow.local.md` 或用户传入）

## 解析用户输入为 PR 引用

| 输入形式 | 解析 |
| --- | --- |
| 纯数字 `123` | PR number = 123（使用 `github_repo`） |
| `#123` | PR number = 123 |
| `https://github.com/owner/repo/pull/123` | PR = owner/repo#123 |
| `无参数` / `<file-path>` | 不是 PR 模式，走 local-diff adapter |

## 取 PR diff

```bash
gh pr diff <pr-ref>
```

输出：unified diff 文本。

## 取 PR 元信息

```bash
gh pr view <pr-ref> --json number,title,body,headRefName,baseRefName,author
```

## 检测"已跟进"历史评论

取 PR 所有评论，查找以 `## 代码审查报告` 或 `## 跟进审查报告 (第 n 轮)` 开头的评论：

```bash
gh pr view <pr-ref> --json comments --jq '.comments[] | select(.body | startswith("## 代码审查报告") or startswith("## 跟进审查报告"))'
```

- 找到 0 条 → 首次审查
- 找到 ≥ 1 条 → 跟进审查（取最近一条作为上轮问题源）

## 回写总评

```bash
gh pr comment <pr-ref> --body-file <tmpfile>
```

`<tmpfile>` 内容为完整的审查报告 Markdown。

## 回写行内评论（可选）

使用 `gh api`：

```bash
gh api \
  -X POST \
  /repos/<owner>/<repo>/pulls/<pr-number>/reviews \
  -f event=COMMENT \
  -f body="审查总评" \
  -f 'comments[][path]=src/foo.ts' \
  -f 'comments[][line]=42' \
  -f 'comments[][body]=行内评论内容'
```

## Git 状态检查

在执行审查前检查 PR 是否：

- 与 base 分支有合并冲突：`gh pr view --json mergeable` 返回 `CONFLICTING`
- 落后于 base：`gh pr checks` 或 diff 头部的 `files changed` 计数异常

任一命中则写阻断评论并中止审查。

## 错误处理

- `gh` 未安装 / 未登录 / 仓库权限不足：同 issue-source/github.md
- PR 不存在或已关闭：提示并中止
