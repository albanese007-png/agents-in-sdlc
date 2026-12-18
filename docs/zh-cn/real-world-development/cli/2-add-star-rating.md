---
title: "第 2 课 - 添加星级评分：快速上手"
description: "使用 Copilot CLI 对游戏卡片进行小改动，在转发的浏览器中审查，并通过第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试一次对话后，现在可以对项目进行第一次更改。此次改动保持精简：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。你将要求智能体呈现评分、审查更改，并通过第一个拉取请求合并。

本课将介绍如何：

- 在功能分支上开始一次专注的 Copilot 对话。
- 要求智能体对项目进行小改动。
- 使用 `/diff`审查更改。
- 在转发的浏览器中运行应用并确认更改。
- 打开并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，详情页也已经显示该评分。但主页上的游戏卡片只显示标题、类别、发行商和说明。作为热身，你将让智能体在每张卡片上显示现有评分。这项小型、独立的改动非常适合第一个会话。

## 对话剖析

**对话**是你使用 Copilot CLI 完成任务的工作区。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，不会创建专用工作树。保存对话后，可以稍后继续同一讨论，磁盘上的文件和分支仍是普通的 Git 状态。

在对话中，你会看到提示词和智能体的响应、智能体探索和编辑文件时的工具活动，以及可通过 `/diff`检查的更改。

## 开始对话

1. 返回 Codespace。
2. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未打开 Copilot，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new`并按 <kbd>Enter</kbd>，确保启动新会话。
5. 使用以下提示词请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件并创建必要代码。现在，你已使用 Copilot CLI 添加了一个新功能。

## 审查差异

需要合并所有 AI 生成的更改前都应审查，即使改动很小。接下来直接在 Copilot CLI 中查看更改。

1. 输入 `/diff`并检查每个已更改的文件。
2. 确认评分存在时显示数值，`starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 审查检查结果，并让 Copilot 修复失败项。
5. 审查完成后按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> Copilot 具有概率性，因此实际代码可能有所不同，应审查行为而不是期待某一种准确实现。

## 检查更改

当然，不能只阅读代码就假定它能运行。让 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的界面。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用后，选择 **Open in Browser**。
3. 确认游戏卡片显示满分为五分的评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 打开并合并拉取请求

现在功能已经创建完成，可以创建拉取请求 (PR)，将新代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。
3. 打开 PR：按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL。
4. 审查已更改文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI 完成第一次更改。具体而言，你：

- 在功能分支上开始了专注的 Copilot 对话。
- 指示智能体对游戏卡片进行小改动。
- 使用 `/diff`审查了更改。
- 在转发的浏览器中运行应用并确认星级评分。
- 打开并合并了第一个拉取请求。

接下来，从筛选议题开始使用 [Plan 和 Autopilot 模式][next-lesson]构建更大功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
