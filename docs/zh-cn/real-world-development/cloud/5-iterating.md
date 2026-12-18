---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你让 GitHub Copilot 处理了多个改善用户体验和添加功能的任务，包括文档、相关游戏功能，以及高对比度和浅色模式等无障碍性功能。生成式 AI 不会改变软件设计和 DevOps 的基本原则，因此应始终审查生成的代码并遵循正常流程。

### 场景

在使用生成式 AI 时，我们仍应审查代码建议，并遵循正常 DevOps 流程。接下来审查 Copilot 为文档、相关游戏功能和无障碍性功能生成的建议。

## 安全性

因为 Copilot 云智能体异步且无需监督地执行任务，所以实施了以下安全约束：

- Copilot 只能读取存储库，并且只对它用于编写代码的分支具有写入权限。
- 云智能体运行在 GitHub Actions 中，并使用独立、临时的环境。
- 工作流运行前需要人类批准。
- 默认限制对外部资源的访问，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot 云智能体生成的第一个拉取请求。

1. 在新浏览器标签页中打开存储库。
2. 选择 **Pull Requests**。
3. 打开标题类似 **Add missing documentation**的 PR。

> [!NOTE]
> 如果 Copilot 正在处理任务，PR 会包含 **[WIP]**标记，请等待完成后再继续。

4. PR 准备就绪后，选择 **Files changed**并审查更改。
5. 查看新增的 TSDoc 文档注释、TypeScript约定和其他文档。
6. 扫描更改时注意 TSDoc 文档注释、TypeScript约定和注释头。
7. 审查后返回 **Conversation**标签页。
8. 如果部分工作流正在等待批准，选择 **Approve and run workflows**。

批准后，工作流会进入 PR 检查队列，并验证单个 Astro 应用。

## 向 Copilot 请求更改

在拉取请求中，可在评论或代码行内标记 Copilot 请求修改。Copilot 会启动新会话处理评论。

由于结果具有非确定性，不能预设一段固定的请求文本。可请求：

- 在每个代码文件顶部添加简要说明。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建说明 Astro 应用结构的 README。

1. 在评论中标记 **@copilot**并请求文档更新。
2. 选择 **View Session**查看 Copilot 创建新会话并更新内容。
3. 完成后可返回拉取请求。
4. 查看新提交和 **Files changed**中的差异。

满意后可将草稿 PR 改为准备审查，并合并到 `main`。

## 审查相关游戏功能

返回 Copilot 为“在游戏详情页展示相关游戏”议题生成的 PR：

1. 打开存储库并选择 **Pull Requests**。
2. 选择标题类似 **Show related games on the game details page**的 PR。
3. 选择 **Files changed**审查生成的代码。
4. 确认更新无误后返回 **Conversation**。
5. 如果工作流正在等待批准，选择 **Approve and run workflows**。
6. 等待项目检查完成。

> [!NOTE]
> 可切换到此分支，在 Codespace 中手动测试相关游戏功能：
>
> ```bash
> git fetch origin
> git checkout <branch-name>
> ```

Copilot 会构建相关游戏功能，也可继续迭代。例如，请它调整相关游戏数量，或确保添加注释头和 TSDoc 文档注释。

## 审查无障碍性功能

最后审查由自定义无障碍性智能体实现的功能。该 PR 应包含高对比度模式和浅色模式：

1. 返回存储库并选择 **Pull Requests**。
2. 打开标题类似 **Add high contrast mode to website**的 PR。
3. 选择 **Files changed**审查生成的代码。
4. 特别检查：
   - 模式切换的用户界面组件。
   - 使用本地存储持久化用户偏好。
   - 高对比度和浅色模式的 CSS。
   - ARIA 标签、键盘导航等无障碍性属性。
   - 管理模式切换的 JavaScript/TypeScript。
5. 满意后返回 **Conversation**并批准等待中的工作流。
6. 可切换到分支，在浏览器中手动测试两种模式及页面刷新后的持久化效果。

## 可选练习：继续委派

云智能体最适合处理真实待办事项。可在存储库中再创建几个议题并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表。
- 在游戏列表页实现分页。
- 为数据访问助手添加输入验证和错误处理。

## 总结

在本工作坊中，你完成了：

- 检查了存储库自带的自定义指令及其对云智能体输出的影响。
- 将议题分配给 Copilot 云智能体，并监控其环境、规划和异步执行。
- 创建并使用无障碍性自定义智能体，实现高对比度和浅色模式。
- 使用 Copilot 智能体页面监控并引导无障碍性会话。
- 审查并迭代云智能体的拉取请求，标记 `@copilot`请求更改并批准工作流。

## 后续步骤

其他工作坊可补充此处练习：

- [VS Code 工作坊][vscode]：直接在 IDE 中使用 Copilot Chat 代理模式和 MCP。
- [CLI 工作坊][cli]：使用 Plan 和 Autopilot 模式、智能体技能、QA 智能体、Playwright MCP 和 Agent Merge。

在自己的存储库中，也可尝试：

- 分配重构或测试覆盖率议题。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[vscode]: ../../vscode/
[cli]: ../../cli/
[previous-lesson]: ../4-managing-agents/
