---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行测试等操作。开发人员需要找到相关文件、进行修改、运行测试、调试，再找出遗漏的文件并继续更新，工作流程会不断重复。

Copilot 智能体模式可以帮助处理这些任务。

Copilot 智能体模式可以在 IDE 中更自主地工作。它会先探索现有项目结构，再执行必要的更新、运行测试等任务，并自动修复发现的问题。现在了解如何使用智能体模式为网站添加功能。

> [!NOTE]
> 智能体模式和云智能体的名称相似，但适用于不同的工作方式。智能体模式在 IDE 中执行任务，适合快速反馈和交互；云智能体则像团队中的同事一样异步工作，通过议题和拉取请求与你协作。

本练习将了解如何：

- 让 Copilot 智能体模式探索项目、查找相关文件并协调变更；
- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能；
- 在合并前审查 Copilot 生成的变更和测试。

## 场景

游戏数量不断增加，因此需要让用户按类别和发行商筛选。上一练习已添加 publisher helper，现在使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行修改前，先探索 Tailspin Toys 网站，了解现有功能。

该网站是一个以开发者为主题的桌游众筹平台，可列出游戏并显示详细信息。它是一个 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库；没有独立的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能由作用域有限的 Astro `<script>` 和标准 DOM API 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动 Astro 开发服务器。

1. 返回 Codespace。上一练习结束后应已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开终端。
3. 更新 main，并创建筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出提示询问是否打开 `http://localhost:4321`，选择 **x** 关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），同时选择终端中的 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 Codespace 中选择本地 URL 时，会自动转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 网站服务器的专用通道。

### 浏览网站

网站运行后，可以探索以下主要功能：

- **主页**：列出桌游的标题、图片和描述。
- **游戏详情页**：选择游戏后可查看标题、描述、发行商和类别等详细信息。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始练习前，返回 Codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始全新对话。模式和模型选择因练习而异；每个步骤会在需要时说明。

网站已有可运行的初始版本，现在要添加新功能。先查看项目模板自动创建的议题待办事项。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。Agent 可以自主规划并跨文件实现变更、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 工作坊作者并非推荐某个模型。编写本工作坊时使用了 Claude Sonnet 4.5，因此将其写入说明，以便获得较一致的体验。LLM 具有概率性，建议可能与示例不同，这是正常现象。

> [!NOTE]
> 由于 LLM 具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 发送以下提示，询问待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue** 运行列出所有议题的命令。
5. 查看生成的议题列表。Copilot 也会根据它认为对用户最有用的程度为事项排序。

## 审查说明文件

让智能体生成代码前，先查看用于提供上下文的说明文件。`.github/instructions/ui.instructions.md` 提供了网站功能开发的相关指导。

1. 在 Codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 注意其中的架构概述、组件设计原则、可测试性和无障碍要求，以及指向 Astro、Tailwind CSS 和 Drizzle 说明文件的链接。

> [!TIP]
> 说明文件可以引用其他说明文件和项目文件。路径相对于说明文件所在位置。这样可以复用内容、拆分复杂指导，并提供示例和模板。

## 实现筛选功能

完成筛选至少需要对应用进行三类更新：

- 在数据层（`src/lib/`）添加或完善筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页，添加筛选 UI。

合并前还需要运行并通过测试。Copilot 智能体模式可以完成这些任务。

1. 可以继续当前对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 说明文件。

   ![选择 UI 说明文件](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图中仍选中了 **Agent**。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5**。
5. 使用以下提示，让 Copilot 根据相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何探索项目、查找相关数据层 helper、UI 和测试，随后修改文件并运行测试。

   ![Copilot 正在探索项目文件](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 可能需要几分钟才能完成探索、修改和测试。过程中编辑器可能会显示 **Keep** 和 **Undo**；等待完成后再决定是否保留变更。

7. Copilot 提示时选择 **Continue** 运行测试。

   ![Copilot Chat 提示用户确认运行测试](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，或暂时出现测试失败。Copilot 会在生成代码和运行测试之间迭代，直到任务完成且未检测到错误。

   ![已完成的 Copilot 智能体模式会话](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码是否存在问题。

> [!CAUTION]
> Copilot 和其他 AI 工具生成的代码始终需要审查。

10. 返回运行网站的浏览器，体验新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加功能。你了解到如何：

- 使用智能体模式跨 UI 和数据层实现新功能；
- 让 Copilot 探索项目、查找相关文件并协调变更；
- 在合并前审查 Copilot 智能体模式生成的变更和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]并创建拉取请求。

### 扩展练习——实现分页

随着游戏列表不断增长，需要添加分页。运用本练习学到的技能，提示 Copilot 为网站实现分页。注意以下事项：

- 遵循现有最佳实践，包括使用已有说明文件；
- 考虑分页方式，例如是否允许用户选择每页大小；
- 提示中应包含足够指导，确保 Copilot 按照预期实现功能；
- 可能需要通过后续提示和补充上下文来迭代 Copilot；这是正常的协作流程。

## 资源

- [Copilot ask、edit 和 agent 模式：功能和使用时机][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
