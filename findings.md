# 发现记录：Codex 项目协作工作流迭代

## Skill 依赖模型

用户提出的关键想法是：可以把整套 Codex 协作流程看成一个项目，而 skill 就像项目里的依赖、插件或工具函数。不同阶段不应该靠临时想起某个 skill，而应该通过阶段路由来触发。

## planning-with-files-zh 要点

- 适合复杂任务、多步骤项目、超过 5 次工具调用的工作。
- 核心模式是“上下文窗口 = 易失内存，文件系统 = 持久磁盘”。
- 推荐创建 `task_plan.md`、`findings.md`、`progress.md`。
- 压缩上下文前应确保进度和计划已写入文件。
- 外部内容应写入 `findings.md`，不要直接污染 `task_plan.md`。

## using-superpowers 要点

- 作为技能路由入口，要求先判断是否有相关 skill。
- 适合放在项目启动、需求分析、任务切换和子任务派发前。
- 可以作为“主对话启动协议”的一部分。

## 文档改进方向

- 增加“Skill 依赖与阶段路由”章节。
- 增加项目启动时生成 `AGENTS.md` 的 prompt。
- 增加复杂任务启用 `planning-with-files-zh` 的 prompt。
- 增加压缩上下文前先同步文件规划的约束。

## 已落地内容

- 在工作流文档中新增 `2.7 Skill 依赖与阶段路由`。
- 在项目启动 prompt 中加入 skill 路由和 `AGENTS.md` 判断。
- 新增 `3.1 AGENTS.md 生成 Prompt`。
- 新增 `8.1 文件规划启用 Prompt`。
- 将原上下文压缩 prompt 改为 `8.2`，并加入压缩前同步 `task_plan.md`、`findings.md`、`progress.md` 的要求。
