---
title: "练习 2 - GitHub Copilot 云端代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务。这些问题可能是尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云端代理可以自主执行更新代码和添加功能等任务。代理完成工作后，会创建一个草稿 PR，供开发者检查。这样可以将繁琐任务交给代理，加快开发流程，让开发者专注于更重要的工作。

你将使用 Copilot 云端代理探索以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 了解明确界定问题范围的重要性。
- 将问题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受聘创建网站的承包商没有妥善编写文档——事实上，代码完全缺少文档。首先，团队希望为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已经准备好改进游戏发现体验。他们希望每款游戏的详情页都显示相关游戏，即同一类别中的其他游戏，以便访客继续浏览。他们暂时不需要完善的实现，只需要可以用于验收测试用户体验（UX）的版本。目前这项工作受其他事项阻碍，而且优先级较低。

这两项任务都可能被不断降低优先级，非常适合交给 Copilot 云端代理。它可以异步处理任务，让开发者专注于其他工作，之后再回来检查结果并确认一切符合预期。

## 介绍 GitHub Copilot 云端代理

[GitHub Copilot 云端代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发者一样在后台执行任务。就像与人类开发者协作一样，你可以通过多种方式启动任务，其中一种方式是[将 GitHub 问题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求来跟踪进度、设置工作环境并开始处理任务。你可以在 Copilot 会话执行期间或完成后查看详情。解决方案准备好供你检查时，Copilot 会在拉取请求中提及你！

## 明确界定说明范围的重要性

GitHub Copilot 并非魔法——你仍然需要思考。看似简单的操作，深入分析后也可能很复杂，因此[请谨慎界定交给 Copilot 云端代理的任务范围][cloud-agent-best-practices]。把它当作 AI 结对程序员：分阶段工作、学习、试验并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

前面的练习介绍了自定义说明以及它们如何引导 Copilot。如果你已经完成自定义说明练习，就会看到 `.github/copilot-instructions.md` 的实际效果；如果还没完成，现在可以快速查看。将任务分配给 Copilot 云端代理之前，先以只读方式查看存储库中已有的说明文件，以便稍后发现它们的作用。

在 GitHub 网页界面中打开以下文件，或者使用正在运行的 Codespace 查看：

- `.github/copilot-instructions.md`：检查 **Code standards** 部分，特别是其中对 TypeScript 惯例和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它会将这些说明限定在 `**/*.test.ts` 文件。

下一部分将 `Code lacks documentation` 问题分配给云端代理时，注意查看生成的拉取请求中是否包含 TSDoc 文档注释、TypeScript 惯例和注释头。这些内容来自说明文件。之后的练习会再次介绍如何检查 PR。

## 为 Copilot 云端代理设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，以确保项目状态正常。将任务分配给 Copilot 时也是如此，因为它会像软件工程师一样执行任务。

云端代理使用 [GitHub Actions][github-actions] 作为工作环境。你可以通过创建专用设置工作流来自定义该环境。在 `.github/workflows/copilot-setup-steps.yml` 文件中配置[设置工作流][setup-workflow]，让它在代理开始工作前运行，以便访问所需的开发工具和依赖项。此工作流已预先配置，便于完成教程并了解相关内容。它会确保 Copilot 可以使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及为单体 Astro 应用迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为 *你的步骤* 设置所需的最低权限。Copilot 会获得自己的令牌来执行操作。
    permissions:
      # 如果希望在设置步骤中克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果未在设置步骤中克隆存储库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

这看起来像其他 GitHub 工作流文件，但有几个关键点：

- 其中只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，该作业会在 GitHub Actions 中运行。
- 注意 `workflow_dispatch` 触发器，它允许你从存储库的 **Actions** 选项卡手动运行工作流。这有助于验证工作流是否成功，而不必等待 Copilot 启动。

## 添加文档

大家都知道文档的重要性，但大多数项目的信息要么过时，要么完全缺失。这类技术债务常常无人处理，降低工作效率，也让维护代码库或引入新开发者变得更加困难。幸运的是，Copilot 很擅长编写文档，因此这是适合交给 Copilot 云端代理的问题。它会在后台生成所需文档。你将在之后的练习中回来检查结果。

1. 在浏览器的新选项卡中访问 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建问题对话框。
4. 选择 **Blank issue** 创建空白问题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    我们组织要求在适当情况下为函数和方法添加 TSDoc 文档注释。遗憾的是，近期更新没有遵循此标准。我们需要更新现有代码，确保在有助于说明行为时添加文档注释。
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给问题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot 问题分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求（PR），标题类似于 `[WIP]: Code lacks documentation`。如果列表中没有出现新的 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，你应该会看到 Copilot 创建了一个待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会出现在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定最佳方案。

13. 检查任务列表以及它将要完成的工作。
14. 向下滚动拉取请求时间线，查看 Copilot 已开始处理问题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的指示器。

16. 留意你可以滚动查看实时会话，以及 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适的计划，以及编写代码。

这通常需要几分钟。Copilot 云端代理的一个主要目标是异步执行任务，让我们可以专注于其他事情。我们将利用这一功能：先将另一个任务分配给 Copilot 云端代理，再转而为应用编写新功能。

## 在游戏详情页添加相关游戏部分

正如前面提到的，GitHub Copilot 云端代理的一大优点是可以拆分工作：你专注于一组任务时，它可以处理另一组任务。为设计团队添加相关游戏部分也许不需要太多时间，但这些时间仍可用于处理其他工作。现在就把它分配给 Copilot 云端代理！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建问题对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    我们希望在每款游戏的详情页显示相关游戏，帮助用户发现更多游戏。设计团队希望探索用户体验并进行验收测试。要求如下：

   - 在 `src/lib/` 中添加数据访问辅助函数，返回与指定游戏类别相同的其他游戏，但不包括该游戏本身
   - 在游戏详情页显示“相关游戏”部分，并使用该辅助函数
   - 处理游戏没有相关游戏的情况
   - 为新辅助函数创建单元测试
   - 创建 PR 之前，确保所有测试通过
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 Copilot 分配给问题](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久后，你应该会看到问题的第一条评论中出现一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理问题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理你的第二个请求！Copilot 云端代理的工作方式类似于软件工程师，因此你不需要一直监视它，可以等任务完成后再检查结果。现在我们来创建并使用自定义代理。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云端代理][copilot-agents]。使用云端代理可以将问题分配给 Copilot，让它异步处理任务。你可以让 Copilot 处理技术债务、创建新功能，或协助将代码迁移到另一个框架。

你了解了以下概念：

- 自定义代码生成环境。
- 确保操作安全。
- 了解明确界定问题范围的重要性。
- 将问题分配给 Copilot。

Copilot 云端代理正在后台处理任务，现在我们可以转而创建并使用自定义代理。[Copilot 云端代理也可以使用 MCP 服务器][cloud-agent-mcp]，并且可以使用自定义说明；我们在前面的模块中已经了解过自定义说明。

## 资源

- [关于 Copilot 云端代理][copilot-agents]
- [将 GitHub 问题分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
