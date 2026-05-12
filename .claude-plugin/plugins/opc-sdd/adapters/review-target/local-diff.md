# review-target: local-diff

本文件是 `/cr` 与 `/sdd:verify` Phase 3 主 Agent 在 `review_target: local-diff` 时读取的指令模板。

## 前置条件

- 当前处于 git 仓库内（`git rev-parse --git-dir` 可执行）

## 解析用户输入

`/cr` 的三种 local 形态：

| 输入形式 | 取材 |
| --- | --- |
| 无参数 | `git diff HEAD`（未提交改动） |
| `<file-path>` | `git diff HEAD -- <file-path>`，若无改动则直接 `cat <file-path>` 做文件级审查 |
| 多个 `<file-path>` | 循环对每个文件做文件级审查 |

`/sdd:verify` Phase 3 的默认形态：

- 取 `git diff origin/<main-branch>...HEAD` 作为本迭代累积改动

## 输出

审查报告直接打印到 Console（Markdown 格式），不回写任何远程系统。

## Git 状态检查

- 当前分支是主分支（main/master）且有未提交 → 提示用户切到 feature 分支或先提交，中止
- 存在合并冲突（`git status` 含 `both modified`）→ 提示先解冲突，中止
- 本地落后于 origin/main：`git rev-list HEAD..origin/<main>` 有输出 → 提示先 rebase，中止

## 无远程回写

`local-diff` 模式不回写评论，因此：

- 首次 / 跟进的区分不再通过"扫历史评论"实现
- 改为扫 `plans/<ISSUE-ID>/code-review-*.md`：若有历史报告则算跟进，取时间戳最新的一份作为上轮源
