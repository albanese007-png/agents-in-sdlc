---
title: "第 8 课 - 创建并合并功能 PR"
description: "统一审查筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证 (QA) 配置和测试已保存在同一个分支上。现在将它们统一审查并创建拉取请求。你已手动合并星级评分拉取请求 (PR)；这次允许 **Agent Merge**管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA 智能体拆分到几个独立 PR。为了精简工作坊，这些筛选和质量工作保存在同一个对话和分支中，并合并到本 PR。

本课将介绍：

- Agent Merge 是什么，以及它如何自动化合并生命周期。
- 检查完整功能变更和验证证据。
- 创建筛选 PR。
- 审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，你已使用 Copilot 规划、实现和验证功能。Tailspin Toys 希望自动化剩余 PR 工作，同时由开发人员控制合并授权。

## Agent Merge 简介

**Agent Merge**可自动处理落地拉取请求所需的剩余工作。启用后，Copilot 会处理阻塞 PR 的事项，包括修复失败的持续集成 (CI) 检查、响应审查评论，以及在必要时变基，然后在存储库允许时启用 GitHub 自动合并。

到目前为止，你一直亲自选择 **Merge pull request**。Agent Merge 可以承担这项职责。启用前，请审查工作并确认它已准备就绪。

## 使用 Agent Merge 管理 PR

代码已经创建，现在统一审查并创建 PR，让 Agent Merge 管理剩余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项中选择 **Default**并按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建 PR。
5. 使用 `/pr agentmerge`启用 Agent Merge。
6. Copilot 会监视 PR 的持续集成流程。全部成功后，它会执行合并。
7. 确信看到类似 `PR #14 was squash-merged successfully` 的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或权限。如果被阻止，请阅读报告原因，并在存储库允许时手动完成已审查的合并。

## 总结与后续步骤

你已自动化开发流程中的多个环节，包括生成代码、测试和验证代码，以及拉取请求流程。本课中，你：

- 了解了 Agent Merge，以及它如何自动化合并生命周期。
- 检查了完整功能变更和验证证据。
- 创建了筛选 PR。
- 审查后启用了 Agent Merge，并确认 PR 已合并。

接下来，[探索更多 Copilot CLI 斜杠命令][next-lesson]，包括上下文、模型、共享和可选云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
