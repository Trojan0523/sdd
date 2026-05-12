# opc-sdd plugin

前端专用 SDD（Spec-Driven Development）工作流，包含 7 个 `/sdd:*` 命令 + `/cr` 旁路。

## 功能

- `/sdd:init`：初始化项目 docs/ 骨架（含 4 轮 AskUserQuestion 采集配置）
- `/sdd:plan <issue>`：产出迭代规格目录（支持 GitHub / GitLab / 本地三种 issue 来源）
- `/sdd:exec <issue>`：分批开发 + 批次 `tsc + code-reviewer` 强制验证
- `/sdd:verify`：质量门禁 8 阶段 + 三层复盘（含独立 Lint phase）
- `/sdd:commit`：语义化提交 + SDD 收尾检查
- `/sdd:distill`：双源知识蒸馏（insights + 7-review 待蒸馏候选）
- `/sdd:garden`：文档健康度维护 + 反哺过期落地
- `/cr`：8 阶段代码审查（含严重问题二次核查 + 跟进审查）

## 安装后第一步

跑 `/sdd:init`。它会问你四个问题：项目类型、issue 来源、审查目标、门禁命令。

## 详细说明

见仓库根 `README.md` 与 `docs/design.md`。
