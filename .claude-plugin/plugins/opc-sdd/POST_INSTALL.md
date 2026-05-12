# opc-sdd 安装完成

## 下一步

在你的前端项目根目录跑：

```
/sdd:init
```

它会问你四个问题（约 30 秒）：

1. 项目类型：react-ts / vue-ts / svelte-ts / node-ts / other
2. Issue 来源：github / gitlab / local
3. 审查目标：github-pr / gitlab-mr / local-diff
4. 门禁命令：typecheck_cmd / lint_cmd / test_cmd（有默认值，确认即可）

跑完后你会得到：

- `CLAUDE.md`（AI 协作指引）
- `.claude/dev-workflow.local.md`（SDD 配置）
- `docs/` 五个 overview 索引 + tech-arch/ 子文件（按档位）
- `docs/tech-rule/`（按 eslint / tsconfig 提炼）

## 如果是已有项目

已有 `CLAUDE.md` 的项目：`/sdd:init` 只追加 SDD 章节，不改原内容。

已有 `docs/` 扁平结构的项目：`/sdd:init` 会备份 `docs.backup-<timestamp>/` 后拆分迁移。

## 命令速查

装完后在 Claude Code 输入 `/` 应能看到：

- `/sdd:init` / `/sdd:plan` / `/sdd:exec` / `/sdd:verify` / `/sdd:commit` / `/sdd:distill` / `/sdd:garden`
- `/cr`

看不到就重启一次 Claude Code。
