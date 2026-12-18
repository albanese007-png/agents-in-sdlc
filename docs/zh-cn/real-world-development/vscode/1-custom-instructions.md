---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Agent 模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 应了解背景信息，就应确保相关上下文可访问。[指令文件][instruction-files]可以说明代码生成方式。

本练习将介绍：

- 项目上下文、编码准则和文档标准如何通过存储库自定义指令和按路径限定范围的指令文件传递给 Copilot。
- 在当前指令已生效的情况下生成筛选功能的首个数据切片（publishers helper）。
- 向 `.github/copilot-instructions.md`添加新的存储库级标准。
- 再次运行相同提示词，观察生成代码采用新标准。
- 提交指令更新和筛选切片，以便后续练习使用更新后的指导。

> [!CAUTION]
> 生成的代码可能不会完全符合设定的所有标准。Copilot 具有概率性。本练习的重点是观察更新指令后的行为趋势，而不是逐字符匹配输出。

## 指令文件

### 场景

与优秀的开发团队一样，Tailspin Toys 有一套开发实践准则，包括：

- 数据层始终需要单元测试。
- 用户界面应采用深色模式并保持现代外观。
- 应使用 TSDoc 文档注释为代码添加文档。
- 文件头部应添加说明文件用途的注释块。

通过指令文件，可以确保 Copilot 获得正确信息并按照团队实践完成任务。

### 自定义指令

自定义指令可以向 Copilot 提供上下文和偏好，帮助它理解编码风格与要求。你可以指定编码约定、库和希望包含的注释类型。既可为整个存储库创建指令，也可为特定文件类型创建任务级上下文。

主要分为两类：

- `.github/copilot-instructions.md`：面向整个存储库的单个指令文件，适用于存储库中的每次请求。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建，用于提供特定语言、文件类型或任务的指导。

> [!NOTE]
> 在 IDE 中，指令文件只用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。

## 探索项目中的自定义指令

存储库已包含一个核心 `copilot-instructions.md`和一组面向不同任务的 `*.instructions.md`文件。

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure**等部分。
3. 打开 `.github/instructions`文件夹。注意其中包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo`字段。
5. 查看当前项目创建单元测试的具体要求。
6. 打开 `.github/instructions/drizzle.instructions.md`并查看底部；注意其中指向其他指令文件和项目现有文件的链接。

> [!NOTE]
> **Code formatting requirements**说明了项目编码规范，但尚未要求代码内文档。下一步将添加 TSDoc 注释和文件注释头规则。

## 创建分支

创建分支以隔离更改：

```bash
git checkout -b custom-instructions
```

## 更新指令前运行提示词

要观察自定义指令的影响，先使用当前指令运行提示词：

1. 打开 `src/lib/publishers.ts`。
2. 在 Copilot Chat 中选择 **Agent**。
3. 发送：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Copilot 会探索项目并更新帮助函数及其测试。
5. 注意生成的帮助函数是带类型的，并使用 `db`客户端作为第一个参数且返回发布商数组。这来自适用于 `src/lib/*.ts`的 Drizzle 指令。
6. 生成的代码可能缺少 TSDoc 注释和文件级注释头。

## 添加新的存储库标准

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分。
3. 在现有规范下方添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 存储库级指令适用于项目范围标准；`*.instructions.md`适用于特定语言、文件类型或任务。

## 重新运行提示词并观察变化

1. 在 Copilot Chat 中选择 **New Chat**。
2. 再次打开 `src/lib/publishers.ts`。
3. 发送与之前相同的提示词。
4. 比较更新前后的代码差异，确认生成代码是否采用了新标准。

## 提交更改

审查并满意后提交指令更新和筛选切片，并将它们合并到 `main`，以便下一练习使用更新后的指导。

## 总结与后续步骤

你已了解项目指令如何影响 Copilot，并添加了新的存储库级文档标准。

接下来学习 [Agent 模式][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[awesome-copilot]: https://github.com/github/awesome-copilot
