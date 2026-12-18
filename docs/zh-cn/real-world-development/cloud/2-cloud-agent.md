---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都需要处理技术债务，包括未解决的安全问题、需要更新的旧代码，以及因时间不足而长期搁置的功能请求。GitHub Copilot 云智能体可以异步更新代码和添加功能。智能体完成工作后，会创建供人类开发人员审查的草稿拉取请求。

本练习将探索：

- 为生成代码自定义环境。
- 确信操作安全执行。
- 明确限定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有几项待处理的技术债务。承包商创建第一版网站时留下了不完整的文档。团队希望为应用导出的函数添加 TSDoc 文档注释。

设计团队还希望改进游戏发现体验。它希望每个游戏详情页展示同一类别中的相关游戏，以便用户继续浏览。该团队现在只需要可用于用户体验验收测试的实现。

这两项任务都适合交给 Copilot 云智能体异步处理。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体][copilot-agents]可在后台执行任务，方式与人类开发人员类似。分配 [GitHub 议题][assign-issue]后，Copilot 会创建草稿拉取请求跟踪进度、设置环境并开始工作。你可在智能体工作时或完成后查看会话；准备好审查时，智能体会在拉取请求中通知你。

## 明确限定任务范围

即使看似简单的任务，深入了解后也可能包含复杂性。因此，应[谨慎限定交给 Copilot 云智能体的任务范围][cloud-agent-best-practices]。可把智能体视为 AI结对编程伙伴：分阶段工作、学习、实验并随时调整。生成式 AI 不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令及其引导作用。先只读查看存储库指令，了解稍后审查拉取请求时可能看到的效果：

- `.github/copilot-instructions.md`：查看 **Code standards**，特别是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意用于限定适用范围的 `applyTo`frontmatter。

将下一个议题分配给云智能体时，请留意生成的拉取请求中的 TSDoc 注释、TypeScript 约定和注释头。

## 为 Copilot 云智能体设置开发环境

创建代码通常需要特定环境和设置脚本，以确保依赖和服务处于正确状态。将任务交给 Copilot 时也不例外。

云智能体使用 [GitHub Actions][github-actions]运行环境。可通过 `.github/workflows/copilot-setup-steps.yml`创建[专用设置工作流][setup-workflow]，在智能体开始工作前运行。工作流可让智能体访问所需开发工具和依赖。实验已预先配置该工作流，以确保 Copilot 可以访问 Node.js、项目依赖、端到端测试所需的浏览器，以及迁移并填充的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许从存储库的 Actions 标签页运行
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

工作流包含名为 `copilot-setup-steps`的单个任务，该任务在 Copilot 开始处理拉取请求前于 GitHub Actions 中运行。`workflow_dispatch`触发器允许从存储库的 **Actions**标签页手动运行工作流。

## 添加文档议题

文档是经常被搁置的技术债务。Copilot 非常适合生成文档。

1. 在新浏览器标签页中打开存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**。
4. 选择 **Blank issue**。
5. 将 **Title**设置为 `Code lacks documentation`。
6. 将 **Description**设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**。
9. 选择 **Assign**。
10. 打开 **Pull Requests**标签页，查看标题类似 `[WIP]: Code lacks documentation`的拉取请求。
11. 等待几分钟，查看 Copilot 创建的待办事项。

> [!NOTE]
> 待办事项可能需要几分钟才会出现。Copilot 此时正在创建环境、分析项目并确定实施方案。

12. 审查列表和待完成任务。
13. 查看拉取请求时间线中的工作状态。
14. 选择 **View session**查看 Copilot 实时探索代码、制定计划和创建代码的过程。

## 为游戏详情页添加相关游戏

你也可以在 Copilot 工作时将另一个任务交给它：

1. 返回 github.com 上的存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**和 **Blank issue**。
4. 将 **Title**设置为 `Show related games on the game details page`。
5. 将 **Description**设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

6. 创建议题并选择 **Assign to Copilot**。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。云智能体可异步处理议题，解决技术债务、创建功能或迁移代码。

接下来，[创建并使用自定义智能体][next-lesson]。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
