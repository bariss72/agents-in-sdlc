---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 检查工作

整个教程中，你与 GitHub Copilot 协作完成了多项任务，以改进用户体验和添加功能。你要求 Copilot 为代码添加文档、构建设计团队可以继续迭代的相关游戏功能，以及实现包含高对比度和浅色模式开关的无障碍功能。现在我们来检查代码改动，并在必要时向 Copilot 提供反馈，帮助它改进工作。

### 场景

正如前面多次提到的，加入生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要检查生成的代码，并遵循正常的 DevOps 流程。基于这个原则，先检查 GitHub Copilot 为代码添加文档、实现相关游戏功能和无障碍功能时提交的建议，然后再启用团队其他成员的审查。

## 安全和 GitHub Copilot 云端代理

Copilot 云端代理会异步且自主地执行任务，因此它必须遵守一些安全限制，以确保操作安全。这些限制包括：

- Copilot 对存储库只有读取权限，对写入操作**仅**有权访问用于提交代码的分支。
- 云端代理在 GitHub Actions 中运行，并创建独立的临时环境来执行任务。
- 所有 GitHub Actions 工作流都必须由人工批准后才能运行。
- [默认情况下，外部资源访问受限](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 检查生成的文档

先检查 GitHub Copilot 云端代理创建的第一个拉取请求（PR），其中包含为代码添加的文档。你将使用 GitHub.com 的标准 PR 界面完成检查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认无法完全访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云端代理的防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似于 **Add missing documentation** 或更完整标题的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。请等待 Copilot 完成任务。这可能需要几分钟；你可以休息一会儿，也可以回顾目前学到的内容。

4. 拉取请求准备就绪后，选择 **Files changed** 选项卡并检查改动。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 检查更新后的代码，其中包含新生成的 TSDoc 文档注释和其他文档。具体改动会有所不同。

    检查时，留意 TSDoc 文档注释、TypeScript 惯例和注释头。这些来自你在练习 2 开始时查看的自定义说明文件。

6. 检查更新并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到一些工作流正在等待批准的指示。
8. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)
9. 你应该会看到工作流在拉取请求检查部分排队运行。如果一切正常，单体 Astro 应用的项目检查将通过。这可能需要几分钟。

## 请求 GitHub Copilot 修改内容

与 Copilot 协作并非单向过程。你可以像在拉取请求中提及团队成员一样，在 PR 评论或代码行内评论中提及 Copilot。Copilot 会看到这些评论，并启动新的会话来处理它们。由于结果具有非确定性，我们无法提供确切的请求文本。你可以要求 Copilot 更新以下内容：

- 在每个代码文件顶部添加简要说明文件用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，介绍 Astro 应用的结构。

1. 添加评论，请求修改生成的文档，并像提及用户一样标记 **@copilot**。可以使用上面的任一建议，也可以提出其他你希望 Copilot 在代码库中实现的文档改进。
2. 选择 **View Session**，观察 Copilot 执行任务。留意 Copilot 如何启动新会话来进行更新。
3. 选择 **Back to pull request** 即可返回拉取请求。

    ![返回拉取请求](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成改动后，你应该会在拉取请求中看到新的提交。
5. 选择 **Files changed** 选项卡，检查改动。

可以继续迭代，直到满意为止。完成后，可以将 PR 从草稿状态改为准备好审查，然后合并到主分支。

![将 PR 转为准备好审查](../../../_images/ex7-ready-for-review.png)

## 检查相关游戏功能

现在回到 Copilot 为解决“在游戏详情页显示相关游戏”问题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Show related games on the game details page** 或更完整标题的 PR。
4. 选择 **Files changed** 选项卡，检查生成的代码。
5. 检查更新并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
6. 你应该会看到一些工作流正在等待批准的指示。
7. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 你应该会看到工作流在拉取请求检查部分排队运行。如果一切正常，单体 Astro 应用的项目检查将通过。这可能需要几分钟。
9. **可选：**你也可以在 Codespace 中切换到此分支，手动测试相关游戏功能。进入 Codespace，打开终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经构建了相关游戏功能！和之前一样，你可以通过迭代与 Copilot 云端代理协作，请求它更新功能。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加注释头和 TSDoc 文档注释（请记住，分配此任务时，你还没有更新自定义说明！）。和之前一样，可以在 **Conversation** 选项卡中添加评论来提出请求，Copilot 会据此启动新会话。

## 检查无障碍功能

最后，检查由无障碍自定义代理实现的功能。这个 PR 应该同时包含你在练习 3 中分配的高对比度模式，以及你在练习 4 的 Mission control 中请求添加的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似于 **Add high contrast mode to website** 或更完整标题的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。请等待 Copilot 完成任务。这可能需要几分钟。

4. 选择 **Files changed** 选项卡，检查生成的代码。
5. 检查实现时，特别留意：
   - 用于切换模式的 UI 组件。
   - 使用 local storage 保存用户偏好。
   - 高对比度和浅色模式对应的 CSS 或样式改动。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 检查更新并确认一切正常后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到一些工作流正在等待批准的指示。
8. 如果工作流正在等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应该会看到工作流在拉取请求检查部分排队运行。如果一切正常，单体 Astro 应用的项目检查将通过。这可能需要几分钟。
10. **可选：**你可以在 Codespace 中切换到此分支，手动测试无障碍功能。进入 Codespace，打开终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式开关，确认功能正常，并且在重新加载页面后仍然保留选择。

请注意，无障碍自定义代理如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进点，可以像处理之前的 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习 — 继续委派任务

如果能把真实的待办事项交给云端代理，然后专注于其他工作，就能充分发挥它的作用。可以在自己的存储库中创建更多问题并分配给 Copilot，逐步养成这种习惯。以下是一些建议：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已经完成云端代理教程。在这些课程中，你：

- **检查了存储库随附的自定义说明文件**，以便之后了解它们对云端代理输出的影响。
- **将问题分配给 Copilot 云端代理**，并观察它如何设置环境、制定计划并异步执行任务。
- **创建并使用自定义代理**来实现无障碍功能，包括高对比度和浅色模式开关。
- **使用 Copilot agents 页面作为 Mission control**，监控并引导无障碍会话。
- **检查并迭代云端代理创建的拉取请求**，通过提及 `@copilot` 请求改动并批准工作流。

## 回顾和后续步骤

你已经完成云端代理教程。如果想继续学习，可以试试其他教程：

- 🖥️ **[VS Code 教程](../../vscode/)** — 在 IDE 中直接探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 教程](../../cli/)** — 从终端交付两个经过检查的改动，使用 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云端代理衔接功能。

也可以在自己的存储库中尝试以下后续任务：

- 将重构或测试覆盖率问题分配给云端代理。
- 为其他领域创建自定义代理。
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云端代理防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
