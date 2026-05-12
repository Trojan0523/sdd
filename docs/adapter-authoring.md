# Adapter 编写指南

`adapters/` 目录下的文件是 opc-sdd 抽象出的"平台适配器"——它们告诉 SKILL.md 主 Agent"如何在 X 平台完成某个抽象动作"。

## 两类 adapter

### issue-source

当 `/sdd:plan <arg>` 运行时，主 Agent 读 `dev-workflow.local.md` 的 `issue_source` 字段，派 `adapters/issue-source/<source>.md` 执行"解析输入 + 取 issue 详情"。

当前内置：`github.md` / `gitlab.md` / `local.md`

### review-target

当 `/cr` 或 `/sdd:verify` Phase 3 运行时，主 Agent 读 `review_target` 字段，派 `adapters/review-target/<target>.md` 执行"取 diff + 扫历史评论 + 回写反馈 + git 状态检查"。

当前内置：`github-pr.md` / `gitlab-mr.md` / `local-diff.md`

## 编写一个新 adapter（以 Gitea 为例）

假设你要支持 Gitea。

### Step 1：新建 `adapters/issue-source/gitea.md`

按以下模板填充（参考 `adapters/issue-source/gitlab.md` 结构）：

```markdown
# issue-source: gitea

## 前置条件
- Gitea API token 已设置为 `GITEA_TOKEN` 环境变量
- `gitea_host` 已在 dev-workflow.local.md 配置

## 解析用户输入为 issue ID
...

## 取 issue 详情
调用 GET /api/v1/repos/{owner}/{repo}/issues/{index}，解析为归一化字段：

```yaml
id: "gt-{{index}}"
...
```

## 错误处理
...
```

### Step 2：新建 `adapters/review-target/gitea-pr.md`

参考 `adapters/review-target/github-pr.md` 结构，替换为 Gitea API（PR 在 Gitea 里也叫 PR，走 `/api/v1/repos/.../pulls/{index}`）。

### Step 3：让 init 识别新选项

修改 `skills/init/SKILL.md` 的 Phase 1 Q2 / Q3 选项，增加 `gitea` / `gitea-pr`。

### Step 4：测试

在一个接 Gitea 的项目里跑 `/sdd:init` 选 gitea → `/sdd:plan <issue>` → `/sdd:verify`，确认全流程工作。

### Step 5：提 PR

- 更新 README "支持的 adapter" 章节
- 更新 `docs/design.md` §2.3 核心抽象表
- CHANGELOG 加一条

## adapter 的"归一化字段"协议

所有 issue-source adapter 的"取 issue 详情"必须输出以下 YAML 结构给主 Agent：

```yaml
id: "<prefix>-<identifier>"   # 用于 plans/<ISSUE-ID>/ 目录命名
title: "..."
description: |
  ...
labels: []
assignee: "..."
url: "..."
```

所有 review-target adapter 必须能回答：

1. 如何取 diff？
2. 如何扫历史评论（判定跟进）？
3. 如何回写总评？
4. 如何回写行内评论（可选）？
5. 如何做 git 状态检查（冲突 / 落后 / 主分支）？
