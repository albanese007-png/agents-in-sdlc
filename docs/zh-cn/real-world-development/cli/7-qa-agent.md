---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建可整合议题需求、quality-checks 技能和 Playwright MCP 的 QA 自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 观察筛选体验。现在将这些能力整合到具有明确 QA 流程的自定义智能体中。

本课将介绍：

- 自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体并依据筛选议题审查结果。

## 场景

Tailspin Toys 希望在打开拉取请求前统一审查需求、代码质量、自动检查、测试覆盖和浏览器行为。自定义智能体可以协调 QA 流程并提供可复用报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置中定义的 Copilot 专用版本。配置描述智能体的用途、指令和可用工具。本工作坊将在 `.github/agents/qa.agent.md`中定义 QA 角色，并在 Copilot CLI 中选择它。

自定义项承担不同职责。存储库指令描述团队标准，`quality-checks`技能封装可重复检查，Playwright MCP 提供浏览器工具，QA 配置说明 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些能力，也无需另起会话。

## 创建 QA 配置

在打开功能 PR 前，请 Copilot 创建可复用的 QA 配置。配置应同时定义检查范围和必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 请默认智能体创建配置：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新智能体前，审查配置以确认工作流和边界符合预期：

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description`是必需项；`name`可选，但加入后可提供清晰的显示名称。
3. 阅读配置指令，确认 QA 从需求出发、遵循存储库指令、运行 `quality-checks`技能，并使用 Playwright MCP。
4. 确信它提供证据、修改实现代码前询问，并且不提交或创建 PR。
5. 如果配置遗漏职责或边界，请让默认智能体先修改。

## 针对议题运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置后恢复筛选对话，再选择 QA，以便它使用已存在于上下文中的议题和规划决策。

1. 启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 新创建的智能体可能不会立即出现在可用智能体列表中，但 `/agent QA`命令仍可激活它。

2. 要求 QA 智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体开始工作。
4. 完成后阅读报告。

## 总结与后续步骤

你已向工作流添加可复用的专业角色，并审查了它的工作。本课中，你：

- 了解了自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择 QA 智能体，并依据筛选议题审查了结果。

实现、技能更新、QA 配置、测试和验证报告已准备好接受审查。接下来，[将这些成果整合到功能 PR 并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
