---
title: "练习 2 - 使用 Copilot Agent 模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用中的简单更新通常需要修改多个文件并执行测试。开发流程可能包括定位文件、实施更改、运行测试、调试、确定遗漏文件并再次更新。Copilot Agent 模式可自主探索项目结构、执行必要更新、运行测试并修正发现的错误。

> [!NOTE]
> Agent 模式和云智能体面向两种不同体验。Agent 模式在 IDE 中执行任务，可快速反馈和交互；云智能体异步工作，并通过议题和拉取请求与团队协作。

本练习将介绍：

- Copilot Agent 模式如何探索项目、识别相关文件并协调修改。
- GitHub Copilot Agent 模式如何跨用户界面和数据层实现新功能。
- 合并前如何审查 Copilot 生成的更改和测试。

## 场景

随着游戏数量增加，用户希望按类别和发行商筛选。上一练习已添加 publishers helper，现在将使用 Agent 模式完成剩余数据层、界面和测试工作。

## 运行 Tailspin Toys 网站

修改前先运行并探索网站。

网站是面向开发主题桌面游戏的众筹平台，允许用户查看游戏列表和详情。它是一个单体 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有独立后端 API 或客户端 UI框架。可复用的数据访问助手位于 `src/lib/`，小范围交互使用标准 DOM API 通过 Astro `<script>`实现。

### 启动网站

1. 在 Codespace 中返回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
3. 创建筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后会显示地址，例如：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果浏览器提示打开 `http://localhost:4321`，可选择关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择终端中的地址。

> [!NOTE]
> 在 Codespace 中，选择终端中的 localhost 链接会自动转到 `https://<your-codespace-name>-4321.app.github.dev/`。

### 浏览网站

主页显示带标题、图片和说明的桌面游戏列表。选择游戏后进入详情页，可查看标题、说明、发行商和类别。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 从此次练习开始，先打开 Copilot Chat 面板并选择 **New Chat**。模式和模型选择可能因练习而异。

模板会自动创建议题待办事项：

1. 在 Copilot Chat 的智能体下拉列表中选择 **Agent**。
2. 选择可用模型中的 **Claude Sonnet 4.5**。

> [!CAUTION]
> 作者不表示偏好特定模型。本工作坊使用 Claude Sonnet 4.5 创建示例。由于大语言模型具有概率性，实际建议可能有所不同。

3. 发送提示词：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出议题的命令。
5. 审查生成的议题列表。

## 审查指令文件

在启动智能体生成代码前，先审查将为 Copilot 提供上下文的指令文件：

1. 打开 `.github/instructions/ui.instructions.md`。
2. 注意其中的架构概述、组件设计、可测试性和无障碍性原则，以及对 Astro、Tailwind CSS 和 Drizzle 等指令文件的引用。

> [!TIP]
> 指令文件可引用其他指令文件和项目文件。相对路径以指令文件位置为基准，可以拆分复杂指令并复用示例。

## 使用 Agent 模式实现筛选

在 Copilot Chat 中选择相应议题，并让 Agent 模式跨数据层、界面和测试进行协调修改。实现后审查差异并运行项目检查。

## 总结与后续步骤

你已使用 Copilot Agent 模式探索项目、识别相关文件并实现筛选功能。

接下来使用 [Playwright MCP 测试功能][next-lesson]。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
