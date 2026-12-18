---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]允许你创建针对开发流程中特定任务或领域定制的专用 AI 助手。通过在存储库的 `.github/agents`文件夹中定义 Markdown 文件，可以为 Copilot 提供专注指令、最佳实践、编码模式和领域知识。

团队可以将专业知识固化为可复用智能体，例如强制 [WCAG][wcag]合规性的无障碍性智能体、遵循安全编码实践的安全智能体或保持一致测试模式的测试智能体。

自定义智能体在项目的 `.github/agents`文件夹中定义，也可放在全局 `~/.copilot/agents`目录中。每个文件使用 YAML frontmatter 至少指定 `name`和 `description`，随后是定义智能体行为、专业能力和指令的 Markdown 提示词。

### 自定义智能体与智能体技能

自定义智能体和[智能体技能][agent-skills-concept]都主要由 Markdown 文件定义，并告诉 AI 如何执行操作。最简单的区分是：**自定义智能体**是工作者，**技能**是工具。

自定义智能体拥有自己的上下文窗口，并可编排技能，甚至编排其他智能体。本实验中的无障碍性自定义智能体会依据无障碍性指南审查并更新网站。

> [!NOTE]
> 创建自定义智能体没有唯一标准。应结合环境和场景进行测试与迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

本练习将介绍：

- 审查现有的无障碍性自定义智能体。
- 在 Copilot Chat 中使用无障碍性智能体实现高对比度模式。

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户都可访问。最近反馈表明，部分用户认为当前深色主题的文字与背景对比度不足。设计团队希望实现可开关的高对比度模式。

由于无障碍性至关重要，你希望尽快实现该功能，并使用自定义智能体生成。

## 审查无障碍性自定义智能体

存储库中已提供无障碍性自定义智能体：

1. 返回 Codespace，并创建无障碍性工作分支：

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. 打开 `.github/agents/accessibility.md`。
3. 注意其中包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 frontmatter 必须包含 `name`和 `description`。

4. 浏览后续部分：
   - 为无障碍性网站生成代码时的核心职责。
   - 无障碍性最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见问题和错误列表。

## 在 Copilot Chat 中使用自定义智能体

VS Code会在 Copilot Chat 底部的智能体下拉列表中显示 `.github/agents`中定义的每个自定义智能体。

> [!TIP]
> **打开 Copilot Chat**
>
> 从此次练习开始，打开 Copilot Chat 面板并选择 **New Chat**。

1. 在智能体下拉列表中选择 **Accessibility agent**。
2. 发送：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

3. Copilot Chat 会探索代码库、提出更改并编辑项目文件。
4. 每项编辑都会在聊天中以内联差异形式出现。
5. 顶部的 **Files changed**指示器会更新，以显示智能体修改的工作集。

> [!NOTE]
> 该过程可能需要几分钟。智能体会编辑 Astro组件、CSS 和相关测试。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 中的自定义智能体][custom-agents]。自定义智能体可以将团队专业知识固化为可复用助手。

接下来，[监控并引导智能体的工作][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 中的自定义智能体][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
