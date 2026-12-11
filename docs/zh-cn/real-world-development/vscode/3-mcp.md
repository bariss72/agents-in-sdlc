---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：代理模式][previous-lesson] · [下一课：自定义代理 →][next-lesson]

你刚刚使用代理模式构建了筛选功能。创建拉取请求之前，应确认它在浏览器中能够正常工作。你不必亲自操作应用，可以连接 **Playwright MCP 服务器**，让 Copilot 驱动真实浏览器测试功能，然后发布分支并创建 PR。

本练习将介绍如何：

- 了解模型上下文协议（MCP）以及 MCP 服务器如何使用新工具扩展 Copilot。
- 将 Playwright MCP 服务器添加到工作区。
- 要求 Copilot 使用该服务器在浏览器中手动测试筛选功能。
- 发布分支，并为筛选功能创建拉取请求。

## 什么是模型上下文协议（MCP）？

当代理模式能够访问编辑器以外的工具时，它会更加强大。Copilot 使用模型上下文协议（MCP）实现这一能力——这是一种让代理与外部工具和服务通信的标准方式。

![代理模式内部工作原理及其与上下文、LLM 和工具交互的示意图，其中包括 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)为 AI 代理与外部工具和服务通信提供了一种方式。借助 MCP，AI 代理可以实时访问外部工具和服务，使用资源获取最新信息，并使用工具代表你执行操作。

这些工具和资源通过 MCP 服务器访问。MCP 服务器充当 AI 代理与外部工具和服务之间的桥梁，负责管理代理与外部工具（例如现有 API 或 NPM 包等本地工具）之间的通信。每个 MCP 服务器都代表 AI 代理可以访问的一组工具和资源。

目前有几个常用的 MCP 服务器：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供一组用于管理 GitHub 存储库的 API，让 AI 代理可以创建存储库、更新现有存储库，以及管理问题和拉取请求。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化功能，让 AI 代理可以访问网页、填写表单和选择按钮。

还有许多其他 MCP 服务器，可以提供不同工具和资源的访问权限。GitHub 托管了 [MCP 注册表](https://github.com/mcp)，方便发现并为生态系统做出贡献。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前，请仔细检查其源代码、验证发布者，并考虑安全影响。只使用可信的 MCP 服务器，并谨慎授予其访问敏感资源或执行敏感操作的权限。

## 查看 MCP 配置

`.vscode/mcp.json` 文件用于配置 VS Code 工作区中可用的 MCP 服务器。

1. 在 Codespace 中打开 `.vscode/mcp.json`。
2. 你应该会看到已经配置好的 `github` 服务器：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

项目模板已经包含 `github` 条目，因此上一练习中 Copilot 可以读取待办问题。它使用[远程 GitHub MCP 服务器][remote-github-mcp-server]，无需本地安装——VS Code 通过 HTTP 连接到它，并在 Copilot 首次使用其工具时要求你通过 GitHub 身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供可控的浏览器，正好能用来测试功能。

1. 在 `.vscode/mcp.json` 中，在 `github` 旁边添加 `playwright` 条目，使文件内容如下：

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. 保存文件。

与远程 `github` 服务器不同，`playwright` 是**本地**服务器：VS Code 会在你的计算机上运行 `npx @playwright/mcp@latest` 来启动它。`--headless` 标记让 Playwright 在没有可见窗口的情况下运行浏览器，这对于没有桌面界面的 Codespace 是必需的。

> [!NOTE]
> Tailspin Toys 项目已经使用 Playwright 运行端到端测试，因此通常已安装 Playwright 所需的浏览器。如果 Copilot 后来报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code 会**按需**启动 MCP 服务器——Copilot 首次需要服务器工具时，VS Code 会启动它，并要求你确认是否信任该服务器。

1. 在 `.vscode/mcp.json` 中，`playwright` 条目上方会出现 **Start** 操作。选择该操作立即启动服务器，并确认配置正确。
2. 如果 VS Code 询问是否信任服务器，请检查配置并选择信任，以便启动服务器。

手动启动是可选的。如果跳过此步骤，下一步 Copilot 首次需要服务器工具时，VS Code 会自动启动服务器并询问你是否信任它。

## 测试筛选功能

[Playwright MCP 服务器][playwright-mcp-server]为 Copilot 提供了一个真实浏览器。你不必亲自操作应用检查改动，代理可以打开网页、浏览页面、应用筛选条件并读取结果，然后总结观察到的情况。无需离开对话即可快速确认功能是否符合预期。

Playwright MCP 服务器在幕后使用页面的[无障碍树][playwright-mcp-server]，而不是截图。这意味着代理会分析结构化且带有标签的元素（按钮、链接、列表项），这与辅助技术的工作方式相同，因此快速功能检查也可以顺便验证一些基本无障碍行为。

服务器已连接且应用正在运行时，要求 Copilot 试用刚刚构建的筛选功能：

```text
使用 Playwright MCP 服务器打开浏览器并访问正在运行的应用 http://localhost:4321，验证新的游戏筛选功能：

1. 转到游戏页面，并记录显示的游戏数量。
2. 应用类别筛选，并确认列表只显示该类别中的游戏。
3. 清除筛选，然后应用发行商筛选，并确认列表只显示该发行商的游戏。
4. 同时应用类别和发行商筛选，并确认结果同时符合两个条件。

报告每一步的观察结果，并指出任何行为异常。
```

Copilot 会通过 Playwright MCP 服务器启动浏览器，逐步执行操作并报告结果。根据问题中的验收标准检查摘要；如果发现异常，可以继续提问或让 Copilot 修复代码，然后再创建拉取请求。

> [!NOTE]
> 此测试要求应用在 `http://localhost:4321` 上运行。如果已停止开发服务器，请在发送提示前重新启动。如果 Copilot 首次使用 Playwright MCP 服务器时需要下载浏览器，而它报告浏览器缺失，请让它运行 `npx playwright install chromium`，然后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，就可以创建拉取请求（PR），让团队检查改动。首先发布 `filtering-vscode` 分支。

1. 导航到 Codespace 中的 **Source Control** 面板，检查 Copilot 所做的改动。
2. 选择 **+** 图标暂存改动。
3. 使用 **Sparkle** 按钮生成提交消息。

   ![显示改动的 Source Control 面板截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**，将分支推送到存储库。

## 创建拉取请求

创建拉取请求有多种方式，包括使用 github.com 和 GitHub 命令行界面（CLI）。既然已经在使用 GitHub Copilot，不如让它为你创建 PR！它可以找到相关问题，并创建与该问题关联的 PR。

1. 导航到 Copilot Chat 面板，并选择 **New Chat** 开始新会话。
2. 确认在代理下拉菜单中选中 **Agent**，这样 Copilot 才能使用 GitHub 工具。
3. 要求 Copilot 为你创建 PR：

   ```plaintext
   在存储库中查找与按类别和发行商筛选相关的问题。为当前分支创建拉取请求，并将它关联到正确的问题。
   ```

4. 根据需要选择 **Continue**，允许 Copilot 执行获取信息和执行操作所需的任务。首次使用 GitHub 工具时，系统可能会要求你进行 GitHub 身份验证；按照提示完成授权。
5. 留意 Copilot 如何搜索问题、找到正确的问题并创建 PR。
6. 选择 Copilot 生成的链接检查拉取请求，但**暂时不要合并**。

## 总结和后续步骤

恭喜！本练习中，你：

- 了解了模型上下文协议（MCP）以及 MCP 服务器如何使用新工具扩展 Copilot。
- 将 Playwright MCP 服务器添加到工作区。
- 在发布前使用它在浏览器中手动测试筛选功能。
- 发布了分支，并为筛选功能创建了拉取请求。

你使用 MCP 服务器测试了功能，但 MCP 只是扩展 Copilot 的方式之一。接下来，我们将[创建自定义代理][next-lesson]，以便简化无障碍审查等专门任务。

## 资源

- [什么是 MCP，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP 注册表][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
