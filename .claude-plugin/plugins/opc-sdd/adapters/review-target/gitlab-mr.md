# review-target: gitlab-mr

本文件是 `/cr` 与 `/sdd:verify` Phase 3 主 Agent 在 `review_target: gitlab-mr` 时读取的指令模板。

## 前置条件

- `GITLAB_TOKEN` 已设置（含 `api` scope）
- `gitlab_project` 已知（URL 编码）
- `gitlab_host` 可选，默认 `gitlab.com`

## 解析用户输入为 MR 引用

| 输入形式 | 解析 |
| --- | --- |
| 纯数字 `456` | MR iid = 456 |
| `!456` | MR iid = 456 |
| `https://{gitlab_host}/.../merge_requests/456` | MR = project#456 |

## 取 MR diff

```bash
curl -sH "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://{gitlab_host}/api/v4/projects/{url_encoded_project}/merge_requests/{iid}/changes"
```

从响应 `.changes[]` 中提取 diff。

## 检测"已跟进"历史评论

```bash
curl -sH "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  "https://{gitlab_host}/api/v4/projects/{url_encoded_project}/merge_requests/{iid}/notes"
```

过滤以 `## 代码审查报告` / `## 跟进审查报告` 开头的 note。

## 回写总评

```bash
curl -sH "PRIVATE-TOKEN: $GITLAB_TOKEN" \
  -X POST \
  -d "body=$(cat report.md)" \
  "https://{gitlab_host}/api/v4/projects/{url_encoded_project}/merge_requests/{iid}/notes"
```

## 回写行内评论（讨论）

GitLab 的行内评论走 discussions API，需要 `position` 对象，参考：
https://docs.gitlab.com/ee/api/discussions.html#create-a-new-thread-in-the-merge-request-diff

## Git 状态检查

调用 `GET /merge_requests/{iid}`，检查：

- `has_conflicts: true` → 阻断
- `diff_refs.base_sha` 与 base 分支最新 commit 不一致 → 落后阻断
