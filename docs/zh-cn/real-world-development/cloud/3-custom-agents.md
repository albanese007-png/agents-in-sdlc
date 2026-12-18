---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]允许你创建针对开发流程中特定任务或领域定制的专用 AI 助手。通过在存储库的 `.github/agents`文件夹中定义 Markdown 文件，可以为 Copilot 提供专注指令、最佳实践、编码模式和领域知识。

团队可以将专业知识固化为可复用智能体，例如强制遵循 [WCAG][wcag]合规性的无障碍性智能体、遵循安全编码实践的安全智能体或保持一致测试模式的测试智能体。

自定义智能体在项目的 `.github/agents`文件夹中定义，也可放在全局 `~/.copilot/agents`目录中。每个文件使用 YAML frontmatter 至少指定 `name`和 `description`，随后是定义智能体行为、专业能力和指令的 Markdown 提示词。

### 自定义智能体与智能体技能

自定义智能体和[智能体技能][agent-skills-concept]在逻辑上有所重叠；两者主要由 Markdown 文件定义，并告诉 AI 如何执行操作。最简单的区分是：**自定义智能体**是工作者，**技能**是工具。

自定义智能体拥有自己的上下文窗口，并可编排技能，甚至编排其他智能体。本实验中的无障碍性自定义智能体会依据无障碍性指南审查并更新网站；执行过程中可调用拉取请求工作流技能或运行测试的技能。

> [!NOTE]
> 创建自定义智能体没有唯一标准。应结合环境和场景进行测试与迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

你将探索：

- 自定义智能体如何定义。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户都可访问，无论用户视觉能力或偏好如何。最近反馈表明，部分用户认为当前深色主题的文字与背景对比度不足。为解决无障碍性问题，设计团队希望实现可开关的高对比度模式。

由于无障碍性至关重要，你希望尽快实现该功能，并使用自定义智能体生成。

## 审查无障碍性自定义智能体

存储库中已提供无障碍性自定义智能体：

1. 返回 Codespace，并审查无障碍性智能体文件：
2. 打开 `.github/agents/accessibility.md`。
3. 注意其中包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体的 frontmatter 必须包含 `name`和 `description`。

4. 浏览后续部分：
   - 为无障碍性网站生成代码时的核心职责。
   - 无障碍性最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见问题和错误列表。

## 创建并分配议题

以下步骤将把创建高对比度模式的任务分配给 Copilot：

1. 打开存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**。
4. 选择 **Blank issue**。
5. 将 **Title**设置为 `Add high contrast mode to website`。
6. 将 **Description**设置为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. 选择 **Create**创建议题。
8. 在右侧选择 **Assign to Copilot**。
9. 从自定义智能体列表中选择 **Accessibility agent**。
10. 选择 **Assign**。

## 总结与后续步骤

本课介绍了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是针对特定任务和领域定制的专用 AI 助手。通过自定义智能体，可以把团队专业知识和标准固化为可复用智能体。

接下来，[监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [在组织中准备使用自定义智能体][org-custom-agents]
- [在企业中准备使用自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
