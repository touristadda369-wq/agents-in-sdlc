---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，连接从模板创建的存储库，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款面向智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道开箱即用。该应用适合同时管理多个智能体的工作流——每个智能体在独立的工作区中运行——而不是所有工作都由你亲自完成，还可以自动执行重复任务。Node.js 已安装，项目副本也已准备就绪；接下来安装 app 并连接该存储库。

本课将介绍如何：

- 安装 GitHub Copilot app 并登录。
- 从 GitHub 存储库将项目添加到 app。
- 熟悉工作区，包括模板为你预置的待办事项。
- 尝试快速聊天，了解 app 本身。

## 场景

团队正开始使用 AI 智能体处理不断增长的待办事项。Copilot app 将这些工作集中到一个地方：选择议题、运行智能体、审查更改并合并拉取请求。本课会指导你完成安装和连接，并练习如何就项目与 Copilot 开始对话。

> [!NOTE]
> 需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须保持 **GitHub Copilot app** 策略处于启用状态。

## 安装并配置 GitHub Copilot app

若要使用 GitHub Copilot app，第一步自然是安装。该应用提供 Windows、macOS 和 Linux 版本。现在安装 app、完成身份验证并添加 Tailspin Toys 存储库。

1. 在浏览器中打开 [GitHub Copilot app 下载页面][download-app]。
2. 下载适用于你平台的 app，并按照下载页面上的说明安装。
3. 安装完成后打开 app。
4. 选择 **Sign in to GitHub**，按照提示使用 GitHub.com 或 GHE.com 账户登录。如果使用具有数据驻留的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云账户完成引导设置。然后打开 **Settings**，依次选择 **Accounts**、**Add account** 和 **GitHub Enterprise Server**。按照[企业服务器登录指南][ghes-sign-in]中的说明，在浏览器中授权 app。

5. 如果引导设置提供存储库选择，请选择从模板创建的 Tailspin Toys 存储库。也可以跳过存储库选择，在完成引导后添加项目。
6. 按提示选择主题，然后完成引导设置。
7. 在侧栏的 **Sessions** 下查找存储库。如果已经列出，无需再次添加。
8. 如果尚未连接存储库，请选择 **Sessions** 旁的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库显示在侧栏中。此处使用的布局会将 `tailspin-toys` 等存储库文件夹归在 **Sessions** 下，每个存储库下面列出各个会话。

## 熟悉工作区

连接项目后，花些时间了解 app 的界面。侧栏中有几个主要区域：

- **New**：在这里启动与 Copilot 的新聊天会话。
- **Pull requests**：通过 app 的 GitHub 原生集成查看拉取请求。你可以浏览和筛选 PR、检查 CI 状态并审查 PR，无需离开 app。
- **Issues**：同样通过 app 集成查看议题。你可以浏览和筛选议题，并从议题启动会话。
- **Automations**：保存按计划或按需运行的智能体任务。适合管理待办列表、定期项目维护或其他希望委派的繁琐工作。总结课程会将自动化列为后续步骤，而不是本研讨会的练习。
- **Customize**：通过 MCP 服务器、插件、技能和其他组件，为 Copilot app 添加功能。稍后会使用它配置 Playwright MCP。
- **Chats**：用于提问和头脑风暴的轻量对话，无需创建分支或专用工作区。启动第一次聊天后，此部分会显示。如果看不到，请选择 **Sessions** 旁的 **+** 启动第一次聊天。
- **Sessions**：此区域按存储库分组显示文件夹和智能体会话。选择 `tailspin-toys` 等存储库名称可打开存储库视图；选择存储库下的会话可返回对应对话。每个会话都在独立工作区中运行，因此可以同时运行多个会话而不会互相冲突。添加星级评分时会启动第一个会话。

随着研讨会逐步进行，你将探索这些工作区功能！

> [!TIP]
> 有疑问时，可以询问 Copilot！如果不确定如何操作或某项功能是否可用，可以让 Copilot 指引你。

### 查找预置的待办列表

几乎每个项目都有待办事项，Tailspin Toys 也不例外。现在查看创建模板时预置的待办列表。

1. 在侧栏 **Sessions** 下，选择 Tailspin Toys 存储库文件夹，而不是其下的某个会话。然后在存储库顶部导航中选择 **Issues**。
2. 根据标题查找以下议题，不要假定它们的编号：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择一个议题阅读详情。每个议题也都可以作为启动智能体会话的入口。完成第一个小更改后，将从筛选功能议题开始工作。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示添加到 Copilot app 的存储库中的事项。若要查看其他存储库的工作项，请将对应存储库添加到 app。

## 尝试快速聊天

熟悉 app 的一种好方法是让它介绍*自身*；使用**快速聊天**最为合适。快速聊天可以提问或头脑风暴，无需创建分支或工作树（worktree），因此适合快速、临时的问题，不需要启动会话。

1. 在侧栏中选择 **Chats** 旁的 **+**，开始新聊天。如果尚未显示 **Chats**，请选择 **Sessions** 旁的 **+** 启动第一次聊天；之后 **Chats** 会显示出来。
2. 询问 app 如何管理自身会话：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 阅读对话视图中的回复。你会看到，每个会话都在独立的 Git 工作树中运行，因此可以并行运行多个智能体而不让更改互相冲突。你可以继续对话，也可以随时开始新聊天。

## 总结与后续步骤

恭喜！你已安装 GitHub Copilot app、连接项目并熟悉工作区。你学会了如何：

- 安装 app 并登录 GitHub。
- 从 GitHub 存储库添加项目。
- 熟悉工作区，并在 **Issues** 中查找预置的待办列表。
- 使用快速聊天提出临时问题。

接下来，你将[启动第一个智能体会话][next-lesson]，在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [开始使用 GitHub Copilot app][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
