---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，用 Autopilot 根据议题构建筛选功能，再在 Interactive 模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

我们前面已经向项目添加了一个小功能，但较大的更改需要更健全的流程。GitHub Copilot CLI 建立在组织现有的开发流程之上，可确保以合适的方式构建合适的功能。接下来的几节课会演示典型的智能体驱动开发流程：先从议题生成功能，确保代码有效、功能符合预期，最后成功合并到项目中。

> [!NOTE]
> 后续筛选工作将继续使用同一个对话和分支。通常，不同文件类型会使用不同分支或 PR，但这里会采用简化流程，以便集中学习核心概念。

本课将介绍如何：

- 从 GitHub 议题开始新的 Copilot 对话。
- 在 Plan 模式中明确需求。
- 使用 Autopilot 模式实现功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续实现该功能时，你还会更新存储库指令、自定义现有的 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体，并创建功能 PR。

## 场景

Tailspin Toys 的游戏目录正在扩大，访问者需要按类别和发行商筛选。议题描述了功能，但类别组合等细节需要在编码前达成共识。

## 背景

向开发流程引入 AI 编码智能体不会改变软件开发的基本原则；相反，这些原则会变得更加重要。大多数开发人员遵循的流程通常包括：

1. 从描述待办工作的议题开始。
2. 制定需要构建的计划。
3. 构建并审查代码。
4.运行测试验证代码。
5. 手动验证新功能。
6. 创建拉取请求 (PR)。
7. 经审查且持续集成成功后合并代码。

> [!NOTE]
> 团队和组织的具体流程可能有所不同，但大多数流程都与上述流程相近。

遵循这一标准流程，可以确保 AI 生成的代码满足要求，并像人工编写的代码一样经过相同的审查流程。

## 对话模式

**对话模式**决定智能体具有多少自主性。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>循环切换：

- **Interactive**：智能体提出更改并等待输入。
- **Plan**：智能体先制定计划，不编辑项目文件。
- **Autopilot**：智能体自主编写代码、运行测试并迭代，直到任务完成。

## 从议题开始

开始筛选工作前，返回 Codespace 并确认存储库和终端已准备就绪。

1. 返回 Codespace；如果已停止，请先重启。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`并创建筛选工作分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd>两次打开 **Issues** 标签页。
7. 按 <kbd>A</kbd>显示所有议题。
8. 使用方向键选择标题为 **Allow users to filter games by category and publisher** 的议题。
9. 按 <kbd>C</kbd>将议题添加到提示词并返回 **Session** 标签页。

提示词现在会以 `#7`（或相近编号）开头。`#`可将 GitHub 议题或拉取请求 (PR) 引入上下文。

## 规划筛选功能

规划可以让你在交给 Copilot 前确定实现方案。对于复杂工作，花一点时间规划是明智的。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换到 Plan 模式，并确认提示框下方显示 **Plan**。
2. 在上一步骤添加的议题引用后，输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Copilot 可能会询问筛选能力应如何工作，请根据偏好回答。这里没有唯一错误答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动并审查计划。
6. 要求 Copilot 修改不符合决策的部分。

## 批准 Autopilot

计划已编写并审查后，就可以开始实现。

> [!NOTE]
> 批准可能立即开始实现，因此应先审查计划。如果 Copilot 报告缺少依赖或端口冲突，请先解决环境问题，再将检查视为完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或安装版本中标注相近的选项。
2. 确认提示框下方显示 **Autopilot**。
3. 查看 Copilot 如何执行既定计划、生成代码并运行测试。

## 审查并验证

代码生成后，应像审查其他代码一样在合并前审查。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive 模式，并确认模式指示器不再显示 **Plan**或 **Autopilot**。
2. 输入 `/diff`并检查筛选实现和测试。
3. 将结果与议题及规划期间做出的决策比较。
4. 启动应用并测试类别筛选、发行商筛选及组合筛选：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 报告端口 `4321` 可用后，选择 **Open in Browser**。
3. 测试类别筛选、发行商筛选以及计划中约定的组合。
4. 确认重置和空结果行为符合议题及你的决策。
5. 返回 Codespace，并让 Copilot 健止已启动的开发服务器。

## 总结与后续步骤

你已使用不同对话模式构建并审查功能。本课中，你：

- 从 GitHub 议题开始了新的 Copilot 对话。
- 在 Plan 模式中明确了需求。
- 使用 Autopilot 模式实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，通过[自定义指令][next-lesson]进一步引导 Copilot。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
