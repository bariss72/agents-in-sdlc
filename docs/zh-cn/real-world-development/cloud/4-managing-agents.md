---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你要求 Copilot 云端代理执行了三项不同的任务，目的是改进用户体验和添加功能。云端代理可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云端代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。你可以从这个 Mission control 查看所有具有打开 PR 的代理任务、查看已执行的操作，甚至引导正在运行的会话。

本课将介绍如何：

- 使用代理页面监控云端代理任务。
- 引导正在运行的会话，请求添加其他功能。

## 场景

将创建高对比度模式的任务分配给代理后，团队意识到同时添加浅色模式也很合适。既然正在更新网站样式并添加切换功能，顺便实现这个功能就很合理。你将引导代理，同时添加浅色模式和高对比度模式。

## 查看 Copilot 云端代理任务

查看当前分配给 Copilot 云端代理的所有任务的状态。

1. 导航到 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
    - 为代码库添加文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，检查 Copilot 已执行的操作，其中可能包括：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 的工作状态和执行方案而变化。

4. 同时留意右侧出现的拉取请求（PR）面板。你可以在此查看 PR 和已更改的文件，以便进一步监控。

## 引导云端代理

现在已经了解当前正在执行的任务，我们要求 Copilot 在处理高对比度模式时也添加浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。确切标题会根据 Copilot 采用的名称和当前工作状态而有所不同。

    ![Mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到会话显示已完成设置并开始执行任务。出现类似以下的消息时，就表示已经开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    在实现高对比度模式的同时，也添加浅色模式。还应提供一个开关，供用户选择自己偏好的显示模式。
    ```

    ![代理页面中的云端代理任务截图，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 完成工作

和之前一样，Copilot 会开始处理更新后的任务！它会先完成发送消息时正在执行的步骤，再将新请求加入工作流程。

和之前一样，这需要几分钟。此时可以暂停一下，回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，它是监控和引导 GitHub Copilot 云端代理任务的中心。你可以使用这个 Mission control 跟踪所有正在进行和已完成的任务、检查代理正在执行的工作，还可以调整正在运行任务的范围或提供额外指导。

你了解了以下概念：

- 使用 Mission control 和代理页面监控云端代理任务。
- 引导正在运行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能，接下来我们将[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
