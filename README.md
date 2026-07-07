# Codex Collaboration Workflow

这是一套可复用的 Codex 项目协作工作流，目标是把 Codex 从“单次代码助手”升级为可以支持长期项目的协作系统。

核心思想：

- 主对话负责需求、架构、任务拆分、上下文管理和最终验收。
- 子对话或子 agent 负责边界清晰的局部任务。
- 分支和 worktree 用于隔离风险。
- `task_plan.md`、`findings.md`、`progress.md` 用于持久化项目上下文。
- Skill 可以看作项目依赖或工具函数，在不同阶段按需触发。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `Codex项目协作工作流.md` | 主工作流文档，包含流程、prompt、上下文压缩、skill 路由等 |
| `AGENTS.md` | 本仓库的 Codex 协作规则 |
| `task_plan.md` | 文件化任务计划 |
| `findings.md` | 关键发现和设计记录 |
| `progress.md` | 进度记录 |

## 推荐使用方式

新项目启动时，先阅读 `Codex项目协作工作流.md`，再根据项目情况生成项目专属的 `AGENTS.md`、任务计划和子任务 prompt。
