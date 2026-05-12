# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

（暂无）

## [0.1.0] - 2026-05-12

### Added

首个公开版本。包含完整的 opc-sdd Claude Code plugin：

#### 元信息与基础设施
- `.claude-plugin/marketplace.json` — marketplace 注册
- `.claude-plugin/plugins/opc-sdd/plugin.json` — plugin 清单
- MIT `LICENSE`
- `README.md`（开源用户视角主页）+ `CLAUDE.md`（维护者指引）
- 设计文档 `docs/design.md` + 实现计划 `docs/plan.md`
- 贡献文档 `docs/contributing.md` + `docs/adapter-authoring.md`

#### 7 个 `/sdd:*` skill + `/cr` 旁路
- `/sdd:init` — 项目初始化（7 Phase + 四轮 AskUserQuestion + Explore subagent；4 模式幂等 NEW/LEGACY_FLAT/MIGRATED/RESET）
- `/sdd:plan <issue>` — 迭代规格生成（按关键词路由的反哺检索 + 复杂度判定 + 技术设计 + 任务拆分）
- `/sdd:exec <issue>` — 分批开发（两层编码指南 + 反哺注入 + 每 3 任务强制 tsc + code-reviewer 双重验证）
- `/sdd:verify` — 质量门禁 8 阶段（git 阻断 → 代码审查 → typecheck → **独立 Lint phase** → 测试 → 修复循环 ≤ 3 轮 → 三层复盘；不自动冒泡）
- `/sdd:commit` — 语义化 commit + SDD 收尾检查（未蒸馏 / 反哺过期 / 人工自测 C 阻断 / playground 残留 / spec 完整度）
- `/sdd:distill` — 双源蒸馏（`docs/insights/` 草稿 + `plans/*/7-review.md` 待蒸馏候选表）
- `/sdd:garden` — 文档健康度维护 + 反哺过期登记落地（只改元数据不改正文）
- `/cr` — 8 阶段代码审查 + **Phase 6.5 严重问题二次核查**（防误报，三档 confirmed/downgrade/false_positive）+ 跟进审查模式

#### Adapter 抽象层
- `adapters/issue-source/`：`github.md`（gh CLI）/ `gitlab.md`（REST API）/ `local.md`（手写需求）
- `adapters/review-target/`：`github-pr.md` / `gitlab-mr.md` / `local-diff.md`

#### 运行时参考
- `guidelines/react-ts.md` — 从零写的社区通用 React/TS 编码指南（7 章，不含业务特有规则）
- `references/sdd-structure.md` — SDD 文档结构规范 v1.0（开源版）
- `references/frontend-check.md` — 前端代码审查规范（裁剪版，含 9 项必查 + React/Next + 易误判）
- `references/language-checks.md` — JS/TS 通用检查
- `references/security-checks.md` — 前端安全（XSS/SSRF/命令注入/密钥/依赖）

#### Assets 模板
- `assets/CLAUDE.md.template` — 用户项目 AI 协作指引五段式
- `assets/dev-workflow.local.md.template` — SDD 配置（11 键含 adapter 选择与门禁命令）
- `assets/overview/` — 5 份索引模板（requirements / tech-arch / tech-design / tech-memory / tech-rule）
- `assets/tech-arch/` — 5 份 init 探索产出模板（tech-stack / project-type / layering / dependency-graph / deploy）
- `assets/insights/_template.md` — exec Phase 6.5 写入草稿模板

#### 支持的配置
- `project_type`：`react-ts`（内置 guideline）/ `vue-ts` / `svelte-ts` / `node-ts` / `other`（其他需用户在 `docs/tech-rule/` 自补）
- `issue_source`：`github` / `gitlab` / `local`
- `review_target`：`github-pr` / `gitlab-mr` / `local-diff`
- 门禁命令：`typecheck_cmd` / `lint_cmd` / `test_cmd` / `playground_enabled`

### Design decisions

详见 `docs/design.md` 附录 B（12 条关键决策记录）。核心：

- 单 plugin + `adapters/` 子目录架构（方案 A）
- 外部系统通过抽象适配层对接，默认 GitHub，使用 `gh` CLI 不依赖 MCP
- 完整保留四层知识反哺（insights → tech-memory/rule/design → plan 注入 → exec 种子）
- 反哺关键词路由三条硬规则（performance / refactor / new feature 分别扩读不同 overview）
- `/sdd:verify` 独立 Lint phase（Phase 5）
- `plans/<ISSUE-ID>/` 三前缀格式（`gh-<number>` / `gl-<iid>` / `local-<slug>-YYMMDD`）
