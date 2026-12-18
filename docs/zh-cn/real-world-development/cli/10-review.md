---
title: "第 10 课 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在一套连续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI：

- 准备 Codespace、安装 Copilot CLI、探索项目，并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中审查，并手动合并第一个拉取请求 (PR)。
- 从筛选议题出发，在 Plan 模式中确定方案，在 Autopilot 模式中构建，并在 Interactive 模式中审查。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks`技能并运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议 (MCP) 服务器，并在真实浏览器中验证筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整筛选更改并授权 Agent Merge。
- 探索用于上下文、模型、共享和可选云委派的斜杠命令。

## 已交付成果

工作坊包含两个 PR，每个 PR 都从更新后的 `main`创建独立分支：

1. **星级评分**：在游戏卡片上显示现有 `starRating`，并明确表示未评分状态。
2. **筛选和质量工作流**：实现筛选、更新指令并应用于功能、自定义 `quality-checks`报告、创建 QA 配置，并包含相关测试。

从规划筛选到创建 PR，你一直使用同一个对话和分支。为了精简工作坊，这些工作合并到了一个 PR。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自行检查浏览器，以及 Copilot 经 MCP 进行的浏览器探索。`quality-checks`技能运行单元测试、lint 和类型检查，并按新格式报告。PR 创建前，QA 将这些结果与需求审查和测试覆盖率结合。

新增测试应弥补真实缺口；如果 QA 无需新增测试，也可以是正确的。授权合并前应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作。在本工作坊中，你更新了指令、自定义了技能、创建了 QA 配置，并配置了 MCP 服务器。可在会话之间复用这些自定义项，并随团队需求调整。指令用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专业角色，MCP 服务器用于连接外部工具。审查实际更改和工具结果，而不只看智能体摘要。

应根据任务匹配模式和模型。使用 **Plan**在构建前梳理方案，使用 **Interactive**跟进范围明确的更改，使用 **Autopilot**处理边界清楚的任务。可为日常编辑选择更快的模型，为复杂工作选择能力更强的模型。

基础设施之外，上下文仍然很重要。清晰说明要构建什么、原因及方式，会显著改变输出。

## 更多可探索内容

- `/review`：请求代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获取另一视角。
- `/fleet`：并行编排独立子任务。
- `/worktree`：隔离独立任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

持续使用工具是提升能力的最佳方式。可在生产代码、爱好项目或长期想创建的应用中继续实践。与团队分享经验，也学习团队的经验。和往常一样，继续探索文档。

如果想从终端扩展 Tailspin Toys，可继续学习可选的 [Foundry Backer Concierge 系列][foundry]。要比较其他环境，请探索 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot 云智能体工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
