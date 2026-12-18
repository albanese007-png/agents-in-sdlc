---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

在 Agent 模式中运行 Copilot 时，它会自主探索代码库、提出更改、编辑文件并运行命令。VS Code中的 Copilot Chat 可实时显示工具调用和文件编辑。你可以逐项审查差异、接受或拒绝更改，并通过后续提示词调整工作。

本练习将介绍：

- 实时监控无障碍性智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话进行中添加浅色模式切换。

## 场景

[练习 4][previous-lesson]中的无障碍性自定义智能体正在实现高对比度模式。设计团队希望同时添加浅色模式，以方便觉得默认主题过暗的用户。无需重新开始，可继续同一个会话并扩展工作。

## 监控 Copilot 的进度

Copilot Chat 会实时显示智能体执行的每一步。

1. 返回练习 4 使用的 Copilot Chat。
2. 智能体工作时查看文件读取、编辑和终端命令。
3. 智能体提出文件编辑时，差异会以内联形式出现：
   - 选择 **Keep**接受更改。
   - 选择 **Undo**撤销更改并让智能体重新尝试。
4. 可打开聊天顶部的 **Files changed**查看完整工作集。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式；它会提供总结最终更改的消息。

## 引导智能体添加浅色模式

高对比度模式就绪后，在同一会话中添加浅色模式切换：

1. 在 Copilot Chat 输入框中发送：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体会延续上下文并提出浅色模式更改。
3.逐项审查差异并使用 **Keep**或 **Undo**。
4. 如果智能体方向不符合预期，可选择聊天输入旁的 **Stop**，再发送澄清提示词。

> [!TIP]
> 引导进行中的会话比重新开始更快。可通过后续提示词调整、纠正方向或扩展范围，例如“简化 CSS，使用 CSS变量而不是重复选择器”。

## 审查工作集

提交前快速检查智能体修改的全部内容：

1. 打开 VS Code的 **Source Control**视图。
2. 查看全部已更改文件。
3. 打开几个差异，确认无障碍性模式包括：
   - ARIA 属性。
   - 键盘导航。
   - 语义化 HTML。
   - 使用本地存储持久化。
4. 满意后在 **Source Control**面板中暂存并提交更改。

## 总结与后续步骤

你已使用 Copilot Chat 实时监控并引导智能体：

- 实时监控智能体工作。
- 接受或拒绝每项文件编辑。
- 使用后续提示词在会话中扩展功能。

接下来，[迭代 Copilot 的工作][next-lesson]并发布无障碍性更改。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用 Agent 模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
