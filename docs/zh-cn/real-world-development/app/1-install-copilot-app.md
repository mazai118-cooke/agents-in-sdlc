---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，连接通过模板创建的存储库，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款用于智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道都可以直接使用。它适用于同时指挥多个智能体的工作流——每个智能体都在隔离的工作区中运行——而不是自己完成所有工作，也可以自动执行重复任务。安装好 Node.js 并准备好项目副本后，下一步是安装应用并连接该存储库。

本课将：

- 安装 GitHub Copilot app 并登录；
- 从 GitHub 存储库将项目添加到应用；
- 熟悉工作区，包括模板为你创建的待办事项；
- 通过快速聊天了解应用本身。

## 场景

团队正在采用 AI 智能体来处理不断增加的待办事项。Copilot app 提供统一的工作位置，可领取议题、运行智能体、审查更改并合并拉取请求。本课将帮助你安装并连接应用，也让你熟悉如何开始有关项目的对话。

> [!NOTE]
> 使用 Copilot app 需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须启用 **GitHub Copilot app** 策略。

## 安装并配置 GitHub Copilot app

要使用 GitHub Copilot app，第一步自然是安装它。应用适用于 Windows、macOS 和 Linux。现在安装应用、进行身份验证，并将 Tailspin Toys 存储库添加到应用。

1. 在浏览器中打开 [GitHub Copilot app 下载页面][download-app]。
2. 下载适用于当前平台的应用，并按照页面上的说明安装。
3. 安装完成后打开应用。
4. 选择 **Sign in to GitHub**，并按照提示使用 GitHub.com 或 GHE.com 账户登录。如果使用支持数据驻留的 GitHub Enterprise Cloud，选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，先使用云账户完成初始设置。然后打开 **Settings**，选择 **Accounts**、**Add account**，再选择 **GitHub Enterprise Server**。按照 [Enterprise Server 登录指南][ghes-sign-in]中的说明，在浏览器中授权应用。

5. 如果初始设置提供存储库选择，请选择通过模板创建的 Tailspin Toys 存储库。你也可以跳过存储库选择，在完成初始设置后再添加项目。
6. 按提示选择主题，然后完成初始设置。
7. 在侧边栏的 **Sessions** 下查找存储库。如果已经列出，无需再次添加。
8. 如果尚未连接存储库，选择 **Sessions** 旁的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库显示在侧边栏中。此处使用的布局会将 `tailspin-toys` 等存储库文件夹归在 **Sessions** 下，并在每个存储库下显示单独的会话。

## 熟悉工作区

连接项目后，花一点时间熟悉工作区。应用将功能组织在侧边栏的几个区域中：

- **New**：在这里开始与 Copilot 的新聊天会话。
- **Pull requests**：通过应用与 GitHub 的原生集成显示拉取请求。在这里无需离开应用，即可浏览和筛选拉取请求、查看 CI 状态并审查拉取请求。
- **Issues**：以同样的方式显示议题。在这里可以浏览和筛选议题，并从议题启动会话。
- **Automations**：按计划或按需运行的已保存智能体任务。适合管理待办事项、定期项目维护或其他希望委派的重复性工作。本工作坊的总结会将其作为后续学习资源，而不是另一项练习。
- **Customize**：通过 MCP 服务器、插件、技能和其他组件，为 Copilot app 添加功能。你将使用它配置 Playwright MCP。
- **Chats**：用于提问和集思广益的轻量对话，无需单独创建分支或工作区。开始第一次聊天后，此区域才会显示。如果尚未显示，选择 **Sessions** 旁的 **+** 开始第一次聊天。
- **Sessions**：按存储库文件夹组织智能体会话。选择 `tailspin-toys` 等存储库名称可打开存储库视图；选择存储库下的会话则可返回相应对话。每个会话都在独立的隔离工作区中运行，因此可以同时运行多个会话而不会发生更改冲突。添加星级评分时，你将启动第一个会话。

随着工作坊的进行，你会逐步了解工作区！

> [!TIP]
> 不确定时就问 Copilot！如果不清楚如何操作，或某件事是否可行，可以向 Copilot 提问，它会提供帮助。

### 查找模板创建的待办事项

几乎每个项目都有待办事项，Tailspin Toys 也不例外。现在探索通过模板创建项目时生成的待办事项。

1. 在侧边栏的 **Sessions** 下选择 Tailspin Toys 存储库文件夹，而不是其下方的单个会话。然后在存储库顶部导航中选择 **Issues**。
2. 按标题查找以下议题，不要根据议题编号来查找：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择一个议题阅读详情。每个议题也可以作为智能体会话的启动点。完成一项快速的首次更改后，你将从筛选议题启动会话。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示已添加到 Copilot app 的存储库中的工作项。想查看其他存储库中的工作项？将那些存储库也添加到应用中！

## 尝试快速聊天

熟悉应用的一种好方法是用它来了解*应用本身*；**快速聊天**正适合这种场景。快速聊天让你无需创建分支或工作树即可提问或集思广益，因此非常适合无需启动会话的一次性问题。

1. 在侧边栏中选择 **Chats** 旁的 **+**，开始新聊天。如果尚未显示 **Chats**，选择 **Sessions** 旁的 **+** 开始第一次聊天；开始后 **Chats** 就会显示。
2. 询问应用自身的会话如何工作：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 在对话视图中阅读回复。你会了解到，每个会话都在独立的 git 工作树中运行，因此可以同时运行多个智能体而不会发生更改冲突。你可以随时继续对话或开始新聊天。

## 总结和后续步骤

恭喜！你已安装 GitHub Copilot app、连接项目并探索工作区。你学习了如何：

- 安装应用并登录 GitHub；
- 从 GitHub 存储库添加项目；
- 熟悉工作区，并在 **Issues** 中找到模板创建的待办事项；
- 使用快速聊天提出一次性问题。

接下来，你将[启动第一个智能体会话][next-lesson]，并用它在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
