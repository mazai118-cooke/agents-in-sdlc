---
title: "练习 2 - 添加星级评分：快速改进"
description: "使用 Copilot CLI 小幅修改游戏卡片，在转发的浏览器中检查变更，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过一次对话后，现在可以首次修改项目了。先从小处着手：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示评分。让智能体显示评分、检查变更，然后将其作为第一个拉取请求合并。

本课将：

- 在功能分支上开始一次专注的 Copilot 对话；
- 让智能体对项目进行小幅修改；
- 使用 `/diff` 审查变更；
- 运行应用，并在转发的浏览器中确认变更；
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，游戏详情页已经显示评分。不过，主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身练习，让智能体在每张卡片上显示现有评分。这项小而独立的修改很适合首次使用 Copilot CLI。

## 对话的组成

**对话**是你使用 Copilot CLI 完成任务的工作区。与 Copilot app 不同，普通 CLI 对话使用终端当前检出的存储库和 Git 分支，而不会创建专用工作树。保存的对话可以稍后继续使用；文件和分支仍是磁盘上的常规 Git 状态。

对话中有三类内容：你输入的提示和智能体的回复、智能体探索和编辑文件时调用工具的活动，以及可通过 `/diff` 检查的变更。

## 开始对话并请求修改

开始新的对话，实现这项功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未运行，请执行以下命令：

   ```bash
   copilot --yolo
   ```

4. 输入斜杠命令 `/new`，然后按 <kbd>Enter</kbd>，确保开始新会话。
5. 使用以下提示请求修改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目，找到用于显示游戏详情的文件，并创建所需代码。这样就使用 Copilot CLI 添加了第一个功能。

## 审查差异

所有 AI 生成的变更在合并前都应审查，即使是小改动也不例外。现在就在 Copilot CLI 中检查变更。

1. 输入 `/diff` 并检查每个变更文件。
2. 确认游戏卡片会在有评分时显示数值，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种状态。
4. 检查 Copilot 运行的验证结果，并要求它修复失败项。
5. 完成审查后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的输出具有概率性而非确定性，因此具体代码可能不同。应审查行为，不要期待某一种固定实现。

## 检查变更

不能只阅读代码就假定它能正常工作。让 Copilot 启动网站，然后在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 让 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 提示端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片会显示五分制评分。
4. 返回 Copilot，并要求它停止刚才启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已经完成。现在创建拉取请求（PR），将代码合并到项目中。

1. 让默认智能体提交变更：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），同时选择 Copilot CLI 显示的 URL，以打开 PR。
4. 检查变更文件和验证结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main` 分支：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜你使用 GitHub Copilot CLI 发布了第一个变更！具体来说，你已经：

- 在功能分支上开始了一次专注的 Copilot 对话；
- 指示智能体修改游戏卡片；
- 使用 `/diff` 审查变更；
- 运行应用，并在转发的浏览器中确认星级评分；
- 创建并合并第一个拉取请求。

接下来，将从筛选议题开始，使用 Plan 和 Autopilot 模式构建更大的功能：[规划并实现功能][next-lesson]。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
