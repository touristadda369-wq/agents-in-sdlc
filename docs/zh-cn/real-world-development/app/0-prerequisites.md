---
title: "第 0 课 - 先决条件"
description: "为 GitHub Copilot app 课程做好准备：为 Tailspin Toys 项目安装 Node.js，并从模板创建自己的存储库副本。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app 是一款桌面应用，是集中使用 Copilot 和 GitHub 的工作中心。它可以快速访问议题和拉取请求，当然也可以用 GitHub Copilot 编写代码。本研讨会中，你将在本地使用 GitHub Copilot app 修改基于 Astro 构建的 Tailspin Toys 应用。开始前先确认本地已安装 Node.js，然后安装 Copilot app。

本课将介绍如何：

- 安装 Node.js，以便在计算机上运行项目测试。
- 从模板创建自己的 Tailspin Toys 项目副本。

## 安装 Node.js

多节课程会要求智能体构建功能并在本地运行 Tailspin Toys 测试套件，这需要安装项目唯一必需的运行时 **[Node.js][nodejs]**。请安装当前的 **LTS** 版本。

所有平台上最简单的方式都是使用官方安装程序：

1. 在操作系统中打开终端，例如 Windows Terminal、macOS 终端或平时使用的终端。
2. 运行以下命令，检查已安装的 Node.js 版本：

    ```shell
    node --version
    npm --version
    ```

3. 如果两个命令都成功，且 Node.js 满足项目 README 和 `package.json` 中的要求，可以跳到下一节。

> [!TIP]
> 只有尚未安装 Node.js 或需要更新时，才需要完成以下步骤。

4. 打开 [Node.js 下载页面][node-download]。
5. 下载适用于操作系统的 **LTS** 版本。
6. 运行安装程序并接受默认选项。在 Windows 上，保持选中 **Add to PATH**。
7. 安装完成后，打开新的终端窗口。
8. 在新终端窗口中运行以下命令，确认安装成功：

    ```bash
    node --version
    npm --version
    ```

9. 你应能看到已安装的 Node.js 和 npm 版本。

> [!IMPORTANT]
> Copilot app 中的智能体也必须能够运行 `node --version` 和 `npm --version`。在常用终端中成功运行，并不代表 app 也能访问这些命令。安装 Node.js 或更改 PATH 后，请完全退出并重新打开 app。如果会话中仍无法运行其中任一命令，请先按照[会话环境故障排除步骤][session-environment]处理。

> [!IMPORTANT]
> 每个工作树还需要项目依赖项和 Playwright Chromium，才能运行端到端 (E2E) 检查。准备工作树时请遵循 Tailspin Toys 存储库 README，并在批准任何安装请求前先审查。

## 设置实验存储库

你将在自己的 Tailspin Toys 项目副本上完成练习。现在从[模板存储库][template-repository]创建副本。新存储库包含实验所需的全部文件；安装 app 后会将它连接到 app。

1. 在新的浏览器窗口中，打开本实验的 GitHub 存储库：`https://github.com/github-samples/tailspin-toys`。
2. 在实验存储库页面中选择 **Use this template**，再选择 **Create a new repository**，创建自己的存储库副本。

    ![Use this template 按钮，下拉菜单中已选择 Create a new repository](../../../_images/app-0-use-template.png)

3. 如果你参加由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可以在有权使用 GitHub Copilot 的组织中创建新存储库。

    ![Create a new repository 表单，已将 github-samples/tailspin-toys 设为模板并填写存储库名称](../../../_images/app-0-create-repository.png)

4. 记下创建的存储库路径（**organization-or-user-name/repository-name**），稍后练习时会用到。

> [!NOTE]
> 从模板创建存储库时，系统会自动为你创建 GitHub 议题待办列表。本研讨会中会使用这些议题，无需自行创建。

请使用研讨会模板的最新副本。它包含存储库指令、应用代码、测试、`quality-checks` 技能和现有画布扩展。本研讨会中会自定义该技能并创建 QA 智能体。如果使用的是较旧副本，请咨询导师，确认其中包含所需文件。

## 总结与后续步骤

环境已准备就绪！本课中，你：

- 安装了 Node.js，以便在计算机上构建和测试项目。
- 从模板创建了自己的 Tailspin Toys 存储库副本。

接下来，你将[安装 GitHub Copilot app][next-lesson]、连接刚创建的存储库并熟悉工作区。

## 资源

- [下载 Node.js][node-download]
- [从模板创建存储库][template-repository]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#从议题启动会话
