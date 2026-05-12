# CLAUDE.md

本文件为 Claude Code 在本仓库工作时提供指引。

## 仓库类型

本仓库是 **opc-sdd**，一个 Claude Code plugin marketplace。所谓"代码"是 SKILL.md、adapter、模板与元信息——修改是 prompt 工程和元信息编排。

## 设计哲学

见 `docs/design.md`。核心原则：

1. 文档即上下文
2. 规格即约束
3. 流程即质量
4. 迭代即记忆

## 本地测试

```shell
# 在另一个前端项目测试
claude plugin marketplace add ~/Desktop/oss/opc-sdd
claude plugin install opc-sdd
/sdd:init
```

修改本仓库 SKILL.md 后，在测试项目里重启 Claude Code 即生效。

## 编辑 SKILL.md 的硬约束

见 `docs/design.md` 第 3 章各命令的"必须保留的不变式"：

- `/sdd:init`：NEW/LEGACY_FLAT/MIGRATED/RESET 四模式；已有 CLAUDE.md 只追加；tech-memory 留空
- `/sdd:plan`：零参数 + 幂等续做；反哺在需求后、设计前；命中必注入
- `/sdd:exec`：两层指南加载；每 3 任务强制验证；反哺必处理；状态跨会话续做
- `/sdd:verify`：Phase 1 git 阻断；修复循环禁止弱化测试；Phase 8 不自动冒泡；独立 Lint phase
- `/sdd:distill`：双源蒸馏；tech-memory/rule/design 去时间字段
- `/sdd:garden`：只修元数据不改正文
- `/cr`：Phase 6.5 严重问题必复核；三档处理

## 常用命令

本仓库没有编译/测试——`README.md` 所述的安装测试就是"验证"。

修改后：
1. 递增 `plugin.json` 的 `version`
2. 在 `CHANGELOG.md` 的 `[Unreleased]` 节追加条目
3. 在真实前端项目里跑相关 `/sdd:*` 命令验证

## Commit 风格

conventional commits + 中文 commit message。示例见本仓库 git log。
