# issue-source: local

本文件是 `/sdd:plan` 主 Agent 在 `dev-workflow.local.md` 的 `issue_source: local` 时读取的指令模板。

## 前置条件

无。此 adapter 不依赖任何外部 tracker。

## 解析用户输入为 issue ID

用户调用 `/sdd:plan <arg>`，`<arg>` 是手写的需求标题或描述片段：

- 若 `<arg>` 长度 > 60 字，视为描述，标题取前 30 字并追加 `...`
- 否则 `<arg>` 直接作为标题

## 生成归一化字段

```yaml
id: "local-{{slug}}-{{YYMMDD}}"
title: "{{arg 或截断后的标题}}"
description: ""  # 由主 Agent 追问用户补充
labels: []
assignee: "{{git config user.name}}"
url: ""
```

其中：

- `slug`：标题转小写、空格转 `-`、去除非字母数字，截至 30 字符
- `YYMMDD`：今天日期

示例：`/sdd:plan "重构登录 hook"` → `id: local-chong-gou-deng-lu-hook-260512`（中文 slug 保留拼音或原字，具体实现按主 Agent 判断）

## 补充 description

创建目录后，询问用户：

> 这是本地 issue，没有 tracker 可取。请用几句话描述需求，我落到 `1-requirements.md` 的背景段。

用户回复后写入 `1-requirements.md`。
