# 贡献指南

## 开发环境

- macOS / Linux
- 任意最新版 Claude Code
- Git

## 本地开发流程

```shell
# 1. clone 本仓库
git clone https://github.com/<your-org>/opc-sdd.git
cd opc-sdd

# 2. 在任意测试项目里挂本地 marketplace
claude plugin marketplace add ~/path/to/opc-sdd
claude plugin install opc-sdd

# 3. 修改 SKILL.md / adapter / references 后，在测试项目里重启 Claude Code，即时生效
```

## 修改 SKILL.md 的规则

见 `docs/design.md` 第 3 章「必须保留的不变式」。违反不变式的 PR 会被拒绝——不是保守，是这些属性是 SDD 工作流价值的核心。

## 新增 adapter

见 `docs/adapter-authoring.md`。新增 Gitea / Codeberg 等 adapter 欢迎 PR。

## 版本与发布

每次用户可见变更：
1. 递增 `plugin.json` 和 `marketplace.json` 的 `version`（两者应保持一致）
2. 在 `CHANGELOG.md` 的 `[Unreleased]` 节记录
3. 发版时把 `[Unreleased]` 改为具体版本号 + 日期

## PR 审查

- 每个 PR 必须跑一遍本地测试（在测试项目里完整执行相关 `/sdd:*` 命令）
- 贴一段 Before / After 的行为对比在 PR description

## Commit 风格

conventional commits，中文。示例：

```
feat(sdd:plan): 支持 GitLab 自建站
fix(cr): 修复 Phase 6.5 对 ?. 链的误判
docs: 补充 adapter-authoring 示例
```
