---
title: "第 12 课 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot app 配置 Pages 工作流，审查拉取请求，并确认实时发布的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

使用 GitHub Pages 为 Space Quiz 提供公开访问地址。Copilot 可以准备工作流并指导部署，但你仍需负责审查更改并确认网站已上线。

本课将介绍如何：

- 要求 Copilot 配置 GitHub Pages 部署。
- 合并前审查工作流和拉取请求。
- 跟踪部署并确认已发布的网站。

## 场景

Space Quiz 已位于 GitHub 存储库中，但用户仍需要一种简单的访问方式。使用 GitHub Pages 发布这个单文件网站，可以通过公开 URL 访问，无需添加服务器或运行时依赖项。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送提示词前，请审查批准设置和目标存储库。启用 **Approve all**时，不应预期另一个确认提示。

在 `space-quiz` 的 Copilot app 会话中发送：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认只有在存储库尚不存在 README 时才会添加 README。
2. 审查工作流的构建、部署、触发条件和权限。
3. 确认工作流部署默认分支，而不是未合并的拉取请求。
4. 等待必需检查通过，再授权合并。

## 授权合并和部署

> [!WARNING]
> 以下提示词授权智能体合并已审查的拉取请求、更改存储库的 Pages 设置并发布网站。只在完成审查并确认存储库及拉取请求后发送。批准设置可能允许这些操作，而无需再次确认。

将 `<PR_NUMBER>`替换为你审查的拉取请求编号：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的拉取请求、成功的 GitHub Actions 部署以及实时发布的 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 确认部署

1. 跟踪 GitHub Actions 部署运行，直到成功完成。
2. 打开报告的 URL，并确认 Space Quiz 可以加载。

如果智能体无法启用 Pages 或合并拉取请求，请按照它提供的具体说明操作。部署成功且实时网站可加载之前，不要将任务视为完成。

## 总结与后续步骤

你的 Space Quiz 现在已作为实时网站提供访问，并且部署已通过实际验证，而不只是依赖智能体的报告。

继续学习[第 13 课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
