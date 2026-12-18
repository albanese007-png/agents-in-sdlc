---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解背景信息，就应确保相关上下文可访问。[指令文件][instruction-files]可以提供指导，让 Copilot 不仅了解要做什么，还了解如何做。

本练习将介绍：

- 项目上下文、编码准则和文档标准如何通过存储库自定义指令和按路径限定范围的指令文件传递给 Copilot。
- 在 `.github/copilot-instructions.md`中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作坊不同，此处不会并列演示实时提示词前后的效果。Copilot 云智能体会在 GitHub 议题中异步工作；指令文件的影响会在后续审查云智能体生成的拉取请求时体现。

## 指令文件

### 场景

与优秀的开发团队一样，Tailspin Toys 有一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- 用户界面应采用深色模式并保持现代外观。
- 应通过 TSDoc 文档注释为代码添加文档。
- 文件头部应添加说明文件用途的注释块。

通过指令文件，可以确保 Copilot 获得正确上下文，按照这些实践要求完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解编码风格与要求。你可以创建面向整个存储库的指令，也可以创建面向特定任务或文件类型的指令。

主要分为两类：

- `.github/copilot-instructions.md`：面向整个存储库的单个指令文件，适用于存储库中的每次请求。它应包含项目级信息，例如技术栈、项目概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建，用于提供特定语言、文件类型或任务的指导。

> [!NOTE]
> 在 IDE 中，指令文件只用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体会在生成代码时使用存储库级指令和带有 `applyTo` frontmatter 的 `*.instructions.md`文件。

## 探索项目中的自定义指令

花一点时间阅读此存储库提供的指令文件：核心文件是 `copilot-instructions.md`，另有面向多种任务的 `*.instructions.md`文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。注意 **Code standards**下的嵌套 **GitHub Actions Workflows**指导。
3. 打开 `.github/instructions`文件夹。注意其中包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段，它使用相对于存储库根目录的 glob 确定适用范围。例如，`**/*.test.ts`会匹配 TypeScript 测试文件。
5. 查看项目创建单元测试的具体要求。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并查看底部；注意其中指向其他指令文件和项目现有文件的链接。这样可以将大型指令集拆分为较小、可复用的文件，并指向生成代码时应遵循的示例。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**说明了项目编码规范，但尚未要求代码内文档。下一步将添加 TSDoc 文档注释和文件注释头规则。

## 添加新的存储库标准

在 `.github/copilot-instructions.md`中找到 **Code formatting requirements**部分，并在现有规范下方添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存 `copilot-instructions.md`。

## 提交、推送并合并指令更新

云智能体读取议题目标分支中的指令文件。提交到 `main`后，后续练习分配给 Copilot 的议题才能应用这些指令。

1. 创建并切换分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

3. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

4. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。

> [!TIP]
> 如果本工作坊直接使用 `main`，可跳过分支并直接提交到 `main`。分支步骤只是演示真实项目中的处理方式。

## 总结与后续步骤

你已了解 Copilot 如何通过指令文件获取项目上下文，并在 `.github/copilot-instructions.md`中添加了新的存储库级标准。后续云智能体生成的拉取请求中将体现这条标准。

接下来，[将第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——指令文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
