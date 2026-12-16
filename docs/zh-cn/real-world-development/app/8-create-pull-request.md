---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置文件和测试，然后授权 Agent Merge 处理 PR。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、指令更新、技能更新、质量保证 (QA) 配置文件和测试都已保存在同一分支上。现在一起审查这些内容并创建拉取请求。你已亲自合并星级评分拉取请求 (PR)；这次将由 **Agent Merge** 管理流程。

> [!NOTE]
> 通常会将功能、指令更新、技能更新和 QA 智能体拆分到几个 PR 中。为简化研讨会流程，筛选功能和质量工作都保留在同一个会话和分支中，并通过此 PR 一起提交。

本课将介绍如何：

- 了解 Agent Merge 及其如何自动处理合并生命周期。
- 检查完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在筛选功能工作流中，你使用 Copilot 规划、实现并验证了一项功能。现在 Tailspin Toys 希望自动处理剩余的 PR 工作，同时由开发人员掌控合并授权。

## 了解 Agent Merge

**Agent Merge** 会自动处理在 GitHub Copilot app 中合并拉取请求所需的剩余工作。启用后，app 会话会读取 PR 并处理阻止合并的问题——修复持续集成 (CI) 检查失败、回应审查意见，并在需要时变基；一旦 GitHub 允许，就会合并 PR。该流程在后台运行，即使 app 重启也会继续，并会在 PR 合并后自动关闭。

之前的课程中，你都亲自选择 **Merge pull request**。Agent Merge 可以代为处理这部分工作，但仍需要你明确授权它编辑代码并合并。授予合并权限前，请审查允许执行的操作和已有更改。

## 使用 Agent Merge 管理 PR

所有代码都已完成并审查。现在让 Agent Merge 管理 PR 流程。

1. 使用智能体选择器选择 **Default agent**。
2. 选择 **Create PR** 旁的下拉菜单。
3. 选择 **Agent Merge**。按钮会变为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮以启动流程。仅在下拉菜单中选择选项并不会启动流程。

Agent Merge 流程随即启动，并会：

- 创建包含标题和说明的拉取请求。
- 如果会话从议题启动，则在 PR 正文中引用相关议题。
- 变基，或处理与目标分支之间可能发生的合并冲突。
- 监控 CI 流程，确保所有检查通过。
- 监控 PR 中其他开发人员或 Copilot 代码审查的反馈，并修复相关意见。
- 一切成功后，可以选择自动合并 PR。

现在让 Agent Merge 在所有检查通过后合并 PR。

5. 授予合并权限前，先审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉菜单。
7. 确认 **Merge pull request** 旁有勾选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟进进度并处理报告的阻碍因素。继续前确认 PR 状态为 **Merged**；仅启用合并权限或智能体仍在运行，并不能证明 PR 已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护措施或权限限制。继续前请先解决这些阻碍因素。

## 总结与后续步骤

你已自动处理开发流程中的多个环节，包括生成代码、测试和验证代码，以及管理拉取请求。本课中，你：

- 了解了 Agent Merge 及其如何自动处理合并生命周期。
- 检查了完整的功能 PR 和验证证据。
- 仅在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，你将[使用现有画布并创建待办事项分类画布][next-lesson]，探索使用智能体检查、规划和可视化工作的更多方式。

## 资源

- [在 GitHub Copilot app 中管理议题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
