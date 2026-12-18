---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：Agent 模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你已使用 Agent 模式构建筛选功能。打开拉取请求前，应在浏览器中确认功能有效。连接 **Playwright MCP 服务器**后，可让 Copilot 驱动真实浏览器测试功能，再发布分支并创建 PR。

本练习将介绍：

- MCP 是什么，以及 MCP 服务器如何为 Copilot 添加工具。
- 将 Playwright MCP 服务器添加到工作区。
- 使用它手动测试筛选功能。
- 发布分支并创建拉取请求。

## 什么是 MCP？

Agent 模式若能访问编辑器之外的系统，能力会更强。模型上下文协议 (MCP) 是 Copilot 与外部工具和服务通信的标准方式。

![示意图：Agent 模式如何与上下文、LLM 和 MCP 服务器及扩展提供的工具交互](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI 智能体提供与外部工具和服务通信的方式。通过 MCP，智能体可访问实时信息并代为执行操作。

这些工具和资源通过 MCP 服务器访问，服务器充当 AI 智能体与外部工具和服务之间的桥梁。每个 MCP 服务器代表一组工具和资源。

常见 MCP 服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：管理 GitHub 存储库、议题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化。

GitHub 维护 [MCP registry][mcp-registry]，帮助发现和贡献 MCP生态。

> [!CAUTION]
> MCP 服务器应像项目中的其他依赖项一样审查。使用前检查源代码、验证发布者并评估安全影响。只使用可信服务器，并谨慎授予敏感资源或操作权限。

## 查看 MCP 配置

`.vscode/mcp.json`配置工作区可用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 应能看到已配置的 `github`服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

此 `github`条目随项目模板提供，因此 Copilot 能在上一练习中读取议题待办事项。它使用[远程 GitHub MCP Server][remote-github-mcp-server]，无需本地安装；VS Code通过 HTTP连接，并在首次使用工具时验证 GitHub身份。

## 添加 Playwright MCP 服务器

[Playwright MCP Server][playwright-mcp-server]可为 Copilot 提供可控制的浏览器。

1. 在 `.vscode/mcp.json`中添加 `playwright`：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是本地服务器：VS Code通过运行 `npx @playwright/mcp@latest`启动。`--headless`要求无可见窗口运行浏览器，因此适合 Codespace。

> [!NOTE]
> Tailspin Toys 已使用 Playwright 进行端到端测试，通常浏览器已安装。如果 Copilot 报告缺少浏览器，可运行 `npx playwright install chromium`。

## 启动并信任服务器

VS Code按需启动 MCP服务器；首次需要工具时会询问是否信任。

1. 在 `.vscode/mcp.json`中选择 `playwright`条目上方的 **Start**。
2. 如果 VS Code询问是否信任服务器，请审查配置并选择信任。

也可跳过手动启动，等下一步首次使用工具时再由 VS Code启动并提示信任。

## 测试筛选功能

Playwright MCP服务器提供真实浏览器。Copilot 可打开页面、导航、应用筛选并报告结果。

应用运行后发送：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP启动浏览器、逐步执行并报告结果。请将结果与议题验收标准对照；有异常时可要求智能体修复代码。

## 发布分支并创建拉取请求

确认功能有效后，即可创建拉取请求 (PR)，供团队审查。

### 发布分支

1. 打开 **Source Control**面板并审查 Copilot 的更改。
2. 使用 **+**暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![Source Control 面板中已更改文件的截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

### 创建拉取请求

可通过 github.com 或 GitHub CLI 创建 PR。既然已经使用 Copilot，可让 Copilot 创建：

1. 打开 Copilot Chat，并选择 **New Chat**。
2. 确信智能体下拉列表中选择了 **Agent**。
3. 请 Copilot 创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要选择 **Continue**允许 Copilot 收集信息并执行操作。首次使用 GitHub 工具时可能需要验证身份。
5. 查看 Copilot 如何搜索议题、找到正确议题并创建 PR。
6. 选择 Copilot 生成的链接审查 PR，但暂时不要合并。

## 总结与后续步骤

恭喜！本练习中，你：

- 了解了 MCP，以及 MCP 服务器如何为 Copilot 添加工具。
- 将 Playwright MCP 服务器添加到工作区。
- 在交付前于浏览器中手动测试筛选功能。
- 发布分支并为筛选工作创建拉取请求。

接下来，[创建自定义智能体][next-lesson]，以简化无障碍性审查等专注任务。

## 资源

- [MCP 简介][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[remote-github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[mcp-registry]: https://github.com/mcp
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
