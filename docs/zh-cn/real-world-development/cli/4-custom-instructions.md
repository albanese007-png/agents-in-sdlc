---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。[指令文件][instruction-files]说明希望生成什么代码及代码应如何构建。

本课将介绍：

- 存储库指令和按路径生效的指令文件如何到达智能体。
- 更新指令文件以确保遵循编码规范。
- 查看指令文件对代码的影响。

与优秀的开发团队一样，Tailspin Toys 有一套开发实践准则，包括：

- 注释应解释意图和非显而易见的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中的导出函数应使用 TSDoc/JSDoc 说明用途、参数和返回值，并在适用时包含可注入的 `db` 参数。
- 可复用的 Astro 组件应说明 `Props` 协定，并在相关代码变化时更新注释。
- 保持现有格式和 lint 指导。

通过指令文件，可以确保 Copilot 获得正确上下文，以符合团队实践完成任务。

## 指令文件

主要分为两类：

- `.github/copilot-instructions.md`：面向存储库的全局指令。
- `.github/instructions/*.instructions.md`：面向特定语言、文件类型或任务的指令。

> [!NOTE]
> 其他指令格式和支持范围因环境而异。依赖特定格式前，请参阅[自定义指令支持参考][custom-instructions-support]。

## 探索项目中的指令

1. 打开 `.github/copilot-instructions.md`。
2. 查看项目简介及编码指导。这些指令适用于该存储库中的每次 Copilot 交互。
3. 打开 `.github/instructions`并查看其中的文件。注意其中包含 Astro、Drizzle 数据层、测试等方面的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它使用 glob 确定指令适用的文件。
5. 打开 `.github/instructions/drizzle.instructions.md`，查看其指向其他指令文件和项目文件的链接。这样可以将大型指令集拆分为较小、可复用的文件，并指向生成代码时可参考的示例。

## 更新指令

在 `.github/copilot-instructions.md` 的 **Code formatting guidance** 部分添加：

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

保存文件。

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，以便 Copilot 在保留功能上下文的同时应用新指导。

1. 输入 `/exit`关闭筛选对话。
2. 在 `game-filters-cli`分支的存储库根目录运行：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选对话，并确认已检出 `game-filters-cli`分支。
3. 要求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并阅读已更改的 TypeScript 文件。注意新增的 TSDoc 注释，并确认它们准确说明了代码。

## 总结与后续步骤

你已了解 Copilot CLI 如何通过指令文件获取上下文，并将新标准应用于功能。具体而言，你：

- 探索了存储库指令和按路径生效的指令文件如何到达智能体。
- 更新了指令文件以确保遵循编码规范。
- 观察了指令文件对代码的影响。

接下来，[自定义并运行 quality-checks 技能][next-lesson]。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot——指令文件及其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
