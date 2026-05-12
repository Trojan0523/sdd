# opc-sdd

> Open-source Spec-Driven Development workflow for frontend projects, distributed as a Claude Code plugin.

让 AI 在明确的规格框架内工作，比让 AI 自由发挥更可靠。

## 能做什么

- 从 GitHub / GitLab issue 或手写需求出发，产出迭代规格目录（需求 → 技术设计 → 任务清单）
- 分批开发时自动加载编码指南、注入历史踩坑经验
- 提交前强制跑 `tsc + lint + 测试 + 代码审查`，失败进入修复循环（禁止弱化测试换通过）
- 迭代结束三层复盘（问题根因 / 经验教训 / 改进建议），产出待蒸馏候选
- 知识反哺：下一次 `/sdd:plan` 自动呼出相关历史经验

## 安装

```shell
# 1. 添加 marketplace
claude plugin marketplace add https://github.com/<your-org>/opc-sdd.git

# 2. 装 opc-sdd plugin
claude plugin install opc-sdd

# 3. 在你的前端项目根目录跑
/sdd:init
```

`/sdd:init` 会问你四个问题：项目类型、issue 来源、审查目标、门禁命令。装完即可开始迭代。

## 命令速查

```
/sdd:init                  # 一次性：初始化 docs/ 骨架
/sdd:plan <issue>          # 产出迭代规格
/sdd:exec <issue>          # 分批开发 + 批次验证
/sdd:verify                # 质量门禁 + 三层复盘
/sdd:commit                # 语义化提交 + 收尾检查
/sdd:distill               # 蒸馏 insights 到 docs/
/sdd:garden                # 文档健康度维护
/cr [PR URL | file | nothing]  # 代码审查
```

## 工作流

```
/sdd:init（一次性）
    ↓
/sdd:plan <issue>  →  /sdd:exec <issue>  →  /sdd:verify  →  /sdd:commit
    ↑                                                              ↓
    └──────────────  /sdd:distill（按需）  ←  反哺库 docs/tech-*   ┘
```

## 设计文档

详细设计：`docs/design.md`

## 贡献

见 `docs/contributing.md` 与 `docs/adapter-authoring.md`（如何新增 adapter）

## License

MIT © 2026
