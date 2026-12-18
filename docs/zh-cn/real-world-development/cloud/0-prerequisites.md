---
title: "练习 0：先决条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要准备环境。你将创建自己的 Tailspin Toys 存储库副本，并启动可用于编辑指令文件、审查云智能体成果的 [Codespace][codespaces]。

## 设置实验存储库

要为要创建的代码建立存储库副本，请根据[模板][template-repository]创建实例。新实例包含实验所需的全部文件，你将在练习中使用它。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template**，再选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主导的研讨会，请按照导师提供的说明操作。否则，请在可访问 GitHub Copilot 的组织中创建新存储库。

    ![存储库模板设置输入](../../../_images/ex0-repository-settings.png)

4. 记录创建的存储库路径（**organization-or-user-name/repository-name**），后续练习会用到它。

## 创建 Codespace

接下来使用 Codespace 完成实验。

[GitHub Codespaces][codespaces]是一种云端开发环境，可直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces**标签页，再选择 **+**创建新的 Codespace。

    ![创建新的 Codespace](../../../_images/ex0-create-codespace.png)

创建 Codespace 可能需要几分钟；但仍比手动安装所有服务快得多。你也可以利用这段时间探索 GitHub Copilot 的其他功能。

> [!CAUTION]
> 后续练习会再次使用此 Codespace。暂时不要关闭浏览器标签页。

> [!NOTE]
> 本工作坊可在 Codespace 或本地[开发容器][dev-containers]中运行。两者都能确保环境具备顺利完成实验所需的前置条件。若要在本地运行，请打开克隆的存储库，并在提示时选择 **Reopen in Container**；VS Code 会构建与 Codespace 相同的开发容器。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验存储库副本，并开始创建 Codespace；后续会在其中与 Copilot 云智能体协作。

## 下一步

接下来添加云智能体要遵循的自定义指令。继续学习[练习 1：自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [通过模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
