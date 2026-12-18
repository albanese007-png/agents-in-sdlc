---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Copilot CLI 包含多种斜杠命令，可用于高级功能、后台信息和配置选项。你已使用 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr`，现在继续探索其他实用命令。

本课将介绍：

- 使用 `/context`和 `/compact`探索 Copilot 如何管理对话上下文。
- 使用 `/model`探索可用模型。
- 了解 `/share`如何导出或共享会话。
- 探索用于并行工作、工作树和委派给云智能体的可选命令。

## 场景

核心 CLI 工作流已经完成。现在再看看管理上下文、切换模型、共享会话，以及可选择委派给 [Copilot 云智能体][about-cloud-agent]等附加能力。

## 浏览 Copilot CLI 上下文

处理大型或复杂任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在必要时自动压缩对话，也可使用斜杠命令自行检查或压缩。

1. 返回 Codespace；如果尚未打开，请从存储库根目录启动 Copilot CLI。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前令牌使用量，以及上下文如何划分为系统指令、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本来就很短，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩。希望自行控制压缩时机，可使用 `/compact`。切换到无关任务并希望重新开始时，可使用 `/clear`或 `/new`。

## 选择模型

不同模型各有优势，开发人员也可能有不同偏好。Copilot CLI 可以列出并选择模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及使用信息。
3. 保留当前模型，选择另一个模型，或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验可帮助每个人更好地使用 AI 工具。`/share`可以将会话导出为 Markdown 或 HTML 文件、创建共享链接或发布 GitHub gist。

1. 输入 `/help`并查看当前版本的 `/share`选项。
2. 如果要共享会话，请选择适合需求的目标，例如使用 `/share file`导出本地 Markdown。
3. 发送给他人或发布前审查导出内容。会话导出可能包含提示词、响应和项目详情。

发布链接或 gist 是可选操作。不要发布团队不打算共享的存储库或对话内容。

## 可选：横向扩展或委派

核心工作坊已经完成。Copilot CLI 还提供适合大型任务的命令：

- `/fleet`可将独立子任务分配给子智能体并行运行。
- `/worktree`可为独立任务创建隔离 Git 工作树。
- `/delegate`可将任务发送给异步工作的 Copilot 云智能体，智能体可能会创建拉取请求。

这些命令是可选的，因为它们可能创建额外工作树或远程工作。尝试前请先创建一个范围明确的新任务，并通过正常工作流审查结果。如果希望深入了解异步智能体工作，可继续学习[云智能体工作坊][cloud-workshop]。

## 总结与后续步骤

斜杠命令可用于配置 Copilot CLI、共享会话并查看后台信息。本课中，你：

- 使用 `/context`和 `/compact`探索了 Copilot 如何管理对话上下文。
- 使用 `/model`探索了可用模型。
- 了解了 `/share`如何导出或共享会话。
- 探索了并行工作、工作树和委派给云智能体的可选命令。

Copilot CLI 还有更多斜杠命令可供探索。接下来，[回顾已学内容][next-lesson]并了解继续学习的方向。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
