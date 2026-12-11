---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行一些操作，例如运行测试。作为开发者，你通常需要找到所有相关文件、进行改动、运行测试、调试、找出遗漏的文件、再次更新……这样的工作还会不断重复。

Copilot 代理模式正是为此而设计的。

Copilot 代理模式能够在 IDE 中更自主地工作。它的行为类似开发者：先探索现有项目结构，执行所需更新，运行测试等任务，并自动修复发现的问题。现在一起来了解如何使用代理模式为网站添加新功能。

> [!NOTE]
> 代理模式和云端代理虽然名称相似，但适用于两种不同的体验。代理模式在 IDE 中执行任务，可以快速反馈并与用户交互。云端代理则像团队成员一样异步工作，通过问题和拉取请求与你协作。

本练习将介绍如何：

- 使用 Copilot 代理模式探索项目、识别相关文件并协调执行多文件改动。
- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现新功能。
- 在将代码合并到代码库之前，检查 Copilot 代理模式生成的改动和测试。

## 场景

游戏列表不断增加，因此你希望允许用户按类别和发行商筛选。你已在上一练习中添加发行商辅助函数，现在将使用 Copilot 代理模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始改动之前，先浏览 Tailspin Toys 网站，了解其当前功能。

此网站是一个采用开发者主题的桌游众筹平台。用户可以浏览游戏列表并查看详情。它是一个单体 Astro 应用，会在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数放在 `src/lib/` 中，交互功能则通过调用标准 DOM API 的小型独立 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，便于启动单体 Astro 开发服务器。按照以下步骤在 GitHub Codespace 中运行：

1. 返回 Codespace。你应该已经在上一练习结束后切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新的终端窗口。
3. 创建并切换到此筛选功能的分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器准备就绪后，你应该会看到类似以下内容的横幅，其中显示 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 使用 Codespace 时，从终端选择 localhost URL 会自动将你重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是连接到 Codespace 的专用隧道，现在你的网站服务器就在其中运行！

### 浏览网站

网站启动后，可以浏览它的功能。网站主要包含以下功能：

- **主页**：显示桌游列表，包括标题、图像和描述。
- **游戏详情页**：选择游戏后会进入详情页，查看更多信息，包括标题、描述、发行商和类别。

## 使用 Copilot 探索待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始干净的新对话。不同练习所需的模式和模型可能不同，相关步骤会在适当位置说明。

网站的初始版本可以正常运行，但我们希望添加新功能。先查看待办事项列表。通过项目模板设置项目时，会自动创建待办问题。现在让 GitHub Copilot 为你显示这些问题。

1. 在 Chat 视图的代理下拉菜单中选择 **Agent**。**Agent** 代理可以自主规划并跨文件实现改动、运行终端命令和调用工具。

   ![Chat 视图中代理选择器的截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本教程作者并不偏好某个模型。编写本教程时使用了 Claude Sonnet 4.5，因此我们将其列为示例，希望代码建议能相对一致，提供良好的学习体验。不过，由于 LLM 的输出具有概率性，你得到的建议可能与教程有所不同。这完全正常，符合预期。

> [!NOTE]
> 由于 LLM 输出具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问待办事项：

   ```plaintext
   请显示我 GitHub 存储库中的待办事项。根据对用户最有用的程度，帮助我确定这些事项的优先级。
   ```

4. 选择 **Continue**，运行列出所有问题的命令。
5. 检查生成的问题列表。

请注意，Copilot 还根据它认为对用户最有帮助的程度，为问题安排了优先级。

## 查看说明文件

让代理生成代码之前，先查看将用于向 Copilot 提供上下文的说明文件。我们将使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)说明，其中介绍了如何向网站添加功能。

1. 在 Codespace 中找到 `.github/instructions/ui.instructions.md`。
2. 查看整体指南以及如何添加功能，其中包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍原则。
   - 指向各类文件专用说明的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 说明文件可以引用其他说明文件和项目中的文件。路径相对于说明文件所在位置。这样便于重复使用内容，将大型说明拆分成更小、更易管理的内容块，并提供示例和模板。

## 实现筛选功能

完成筛选至少需要对应用进行三类更新：

- 在数据层（`src/lib/`）添加或完善剩余的筛选逻辑。
- 添加或更新筛选行为测试。
- 更新游戏列表页，添加筛选 UI。

此外，合并前需要运行并通过测试。Copilot 代理模式可以完成这些工作！现在开始添加此功能。

1. 可以继续使用当前 Copilot 对话，也可以选择 **New Chat** 开始新的对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 说明文件。

   ![选择 UI 说明文件的示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的代理下拉菜单中仍然选中 **Agent**。

   ![Chat 视图中代理选择器的截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认当前仍选择 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，要求 Copilot 根据待办列表中的相关问题实现功能：

   ```plaintext
   请根据待办列表中相关 GitHub 问题的要求，更新网站以支持按发行商和类别筛选。上一练习中已经创建发行商辅助函数，请保留并视需要完善这部分工作，同时完成其余数据层、UI 和测试。结束前确保所有测试通过。服务器已经在运行，无需启动。
   ```

6. 观察 Copilot 如何先探索项目并找到与目标功能相关的文件。你应该会看到它查找数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂程度，这可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有改动都会有 **Keep** 或 **Undo** 按钮；工作进行时无需选择这些按钮。

7. Copilot 提示运行测试时，选择 **Continue**。

   ![Copilot Chat 面板中询问用户是否允许运行测试的对话框截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 整个过程中可能会有暂停，甚至出现测试失败。这没有关系！Copilot 会在代码生成和测试之间不断迭代，直至任务完成且未发现错误。

   ![Copilot 代理模式完整 Chat 会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请记住，始终需要检查 Copilot 或其他 AI 工具生成的代码。

10. 返回运行网站的浏览器，试用新功能！
11. 确认功能正常并完成代码检查后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加新功能。你了解了如何：

- 使用 GitHub Copilot 代理模式跨 UI 和数据层实现新功能。
- 使用 Copilot 代理模式探索项目、识别相关文件并协调执行多文件改动。
- 在将代码合并到代码库之前，检查 Copilot 代理模式生成的改动和测试。

接下来，让我们使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 加分探索练习 — 实现分页

随着游戏列表不断增大，需要支持分页。使用本练习中学到的技能，提示 Copilot 更新网站并实现分页。编写提示和代码时可以考虑：

- 遵循现有最佳实践，包括使用现有说明文件。
- 考虑分页的实现方式，例如是否允许用户选择每页条目数，还是固定条目数。
- 编写提示时，提供 Copilot 实现所需的指导，确保结果符合你的预期。
- 你可能需要与 GitHub Copilot 迭代，要求它修改并提供上下文。这是正常的协作流程！

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
