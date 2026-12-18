---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并使用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是工作的一部分，还需要处理数据、外部服务和自动化。模型上下文协议 (MCP) 可让 Copilot CLI 使用内置功能之外的工具和服务。

MCP 服务器允许 Copilot 超越 CLI 内置功能，提供更多工具和服务。

本课将介绍：

- MCP 是什么，以及 Copilot CLI 如何使用它。
- 如果尚未配置，添加 Playwright MCP 服务器。
- 使用智能体驱动浏览器并探索筛选功能。

## 什么是 MCP？

[模型上下文协议 (MCP)][mcp-blog-post]让 AI 智能体能够与外部工具和服务通信。MCP 服务器充当智能体与外部工具之间的桥梁。

MCP 服务器通过一组工具和资源向 AI 智能体暴露外部系统。智能体可借此访问实时信息并代为执行操作。

常见服务器包括：

- [GitHub MCP Server][github-mcp]：管理 GitHub 存储库、议题和拉取请求。
- [Playwright MCP Server][playwright-mcp-server]：使用 Playwright 提供浏览器自动化。

GitHub 还维护 [MCP registry][mcp-registry]，帮助发现 MCP 服务器并促进生态贡献。

> [!CAUTION]
> MCP 服务器应像项目依赖项一样审查。使用前检查源代码、验证发布者并评估安全影响。

## 添加 Playwright MCP

如果 Playwright MCP 服务器尚未可用，请添加它，以便 Copilot 能像普通用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 已配置 Playwright MCP，可跳过本节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP 服务器对话框：

```plaintext
/mcp add
```

3. 名称输入 `playwright`，按 <kbd>Tab</kbd>。
4. 确认服务器类型为 **STDIO**，按 <kbd>Enter</kbd>，再按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中粘贴：

```plaintext
npx -y @playwright/mcp@latest --headless --no-sandbox
```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存服务器。
7. 按 <kbd>Esc</kbd>退出 MCP 对话框。

## 使用 Playwright 测试

此前已手动确认功能是否符合预期，现在使用可用的 Playwright MCP 服务器进行相同验证：

1. 使用以下提示词让 Copilot 使用 Playwright MCP 验证功能：

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

> [!NOTE]
> 通常无需明确要求 Copilot 使用 MCP，智能体会自行判断。但明确说明应使用的工具可提高一致性并节省令牌。

2. 查看 Copilot 在浏览器中执行的各项步骤。
3. 阅读报告并确认一切符合预期。

Copilot 会启动服务器、使用 Playwright 与网站交互、停止服务器并提供报告。

## 总结与后续步骤

你已使用 Playwright MCP 在真实浏览器中探索筛选功能。概括而言，你：

- 了解了 MCP，以及 Copilot CLI 如何使用它。
- 添加了尚未配置的 Playwright MCP 服务器。
- 要求智能体驱动浏览器并探索筛选功能。

接下来，[创建 QA 自定义智能体][next-lesson]，将技能和浏览器工具整合到专业角色中。

## 资源

- [MCP 简介][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
