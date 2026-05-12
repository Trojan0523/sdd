# issue-source: gitlab

本文件是 `/sdd:plan` 主 Agent 在 `dev-workflow.local.md` 的 `issue_source: gitlab` 时读取的指令模板。

## 前置条件

- 已设置 `GITLAB_TOKEN` 环境变量（含 `api` scope）
- `dev-workflow.local.md` 的 `gitlab_project` 字段非空（格式 `group/project` 或数字项目 ID）
- `gitlab_host` 可选，默认 `gitlab.com`

## 解析用户输入为 issue ID

| 输入形式 | 解析 |
| --- | --- |
| 纯数字 `456` | issue iid = 456 |
| `#456` | issue iid = 456 |
| `https://{gitlab_host}/.../issues/456` | issue iid = 456 |
| 其他字符串 | 视为手写标题 |

## 取 issue 详情

URL 编码 `gitlab_project`（`/` → `%2F`），调用：

```bash
curl -sH "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://{{gitlab_host}}/api/v4/projects/{{url_encoded_project}}/issues/{{iid}}"
```

解析 JSON，输出归一化字段：

```yaml
id: "gl-{{iid}}"
iid: {{iid}}
title: "{{title}}"
description: |
  {{description}}
labels:
  - name1
assignee: "{{assignee.username}}"
url: "{{web_url}}"
```

## 错误处理

- `GITLAB_TOKEN` 未设置：提示用户 `export GITLAB_TOKEN=glpat-xxx`
- 401/403：提示 token 权限不足或过期
- 404：提示"项目或 issue 不存在"，询问是否作为手写标题继续
