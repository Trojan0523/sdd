# issue-source: github

本文件是 `/sdd:plan` 主 Agent 在 `dev-workflow.local.md` 的 `issue_source: github` 时读取的指令模板。

## 前置条件

- `gh` CLI 已安装（`command -v gh` 可检测）
- `dev-workflow.local.md` 的 `github_repo` 字段非空（格式 `owner/repo`）
- `gh auth status` 返回已登录；未登录时提示用户跑 `gh auth login`

## 解析用户输入为 issue ID

用户调用 `/sdd:plan <arg>`，`<arg>` 可为：

| 输入形式 | 解析 |
| --- | --- |
| 纯数字 `123` | issue number = 123 |
| `#123` | issue number = 123 |
| `https://github.com/.../issues/123` | issue number = 123 |
| 其他字符串 | 视为手写标题，跳过 "取 detail" 步骤，直接进 plan 需求讨论 |

## 取 issue 详情

```bash
gh issue view <number> --json number,title,body,labels,assignees --repo <github_repo>
```

解析 JSON，输出归一化字段：

```yaml
id: "gh-{{number}}"           # 用于 plans/<ISSUE-ID>/ 目录
number: {{number}}
title: "{{title}}"
description: |
  {{body}}
labels:
  - name1
  - name2
assignee: "{{login}}"  # 取 assignees[0].login，无则为 null
url: "https://github.com/{{github_repo}}/issues/{{number}}"
```

## 回填归一化字段给主 Agent

主 Agent 拿到归一化字段后：

1. 创建 `plans/gh-{{number}}/` 目录
2. 在 `1-requirements.md` 顶部写入 issue 原文链接与标题
3. description 作为后续需求讨论的底稿

## 错误处理

- `gh` 未安装：提示用户安装（`brew install gh` / 见 https://cli.github.com），中止
- 未登录：提示用户跑 `gh auth login`，中止
- issue 不存在：提示"仓库 {{github_repo}} 下无 issue #{{number}}"，询问用户是否作为手写标题继续
- 仓库权限不足：提示"无 {{github_repo}} 仓库读权限"，中止
