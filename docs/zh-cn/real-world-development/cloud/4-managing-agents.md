---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前面的练习中，你让 Copilot 云智能体处理了三个独立任务，以改善用户体验并添加功能。云智能体虽然以异步方式自主运行，但监控任务仍然很重要。

GitHub.com上的[智能体页面][agents-page]提供任务管理中心，可查看所有带开放拉取请求 (PR) 的智能体任务、已执行操作，甚至引导进行中的会话。

本课将介绍：

- 使用智能体页面监控云智能体任务。
- 引导进行中的会话以请求附加功能。

## 场景

分配高对比度模式任务后，团队希望同时添加浅色模式。由于当前工作正在更新网站样式并添加切换功能，顺便增加浅色模式是合理的。

## 审查 Copilot 云智能体任务

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务。你应能看到已分配给 Copilot 的任务，包括文档更新、游戏 API生成和高对比度模式。
3. 选择一个运行中的任务，审查 Copilot 已执行的操作，例如检出存储库代码、创建环境、设置 MCP 服务器和完成分配任务。

> [!NOTE]
> 实际执行步骤取决于 Copilot 工作状态和采用的方案。

4. 查看右侧的拉取请求面板，监控 PR 和已更改文件。

## 引导云智能体

现在为正在处理高对比度模式的会话添加浅色模式请求：

1. 选择与高对比度模式相关的会话。具体标题取决于 Copilot 使用的名称和当前状态。

   ![任务控制中心中的无障碍性会话](../../../_images/ex6-accessibility-session.png)

2. 等待几分钟，直到会话完成设置并开始工作。
3. 在 **Steer active session while Copilot is working**对话框中发送：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中高亮显示引导对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示词。
5. 查看 Copilot 如何确认提示词并将它纳入工作流程。

## 让 Copilot 完成工作

Copilot 会把更新后的任务纳入工作流程，并在完成当前步骤后继续处理。该过程可能需要几分钟。

## 总结与后续步骤

本课介绍了 Copilot 智能体页面，展示了如何跟踪活跃和已完成任务、审查工作并重定向进行中的任务。

接下来，[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
