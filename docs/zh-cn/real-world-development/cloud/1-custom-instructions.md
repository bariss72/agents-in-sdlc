---
title: "练习 1 - 自定义说明（云端代理）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云端代理 →][next-lesson]

生成式 AI 领域中，几乎所有组织都会遇到技术债务。这些问题可能是尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云端代理可以自主执行更新代码和添加功能等任务。代理完成工作后，会创建一个草稿 PR，供开发者检查。这样可以将繁琐任务交给代理，加快开发流程，让开发者专注于更重要的工作。

本练习将介绍如何使用 Copilot 云端代理：

- 自定义代码生成环境。
- 确保操作安全。
- 了解明确界定问题范围的重要性。
- 将问题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受聘创建网站的承包商没有妥善编写文档——事实上，代码完全缺少文档。首先，团队希望为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已经准备好改进游戏发现体验。他们希望每款游戏的详情页都显示相关游戏，即同一类别中的其他游戏，以便访客继续浏览。他们暂时不需要完善的实现，只需要可以用于验收测试用户体验（UX）的版本。目前这项工作受其他事项阻碍，而且优先级较低。

这两项任务都可能被不断降低优先级，非常适合交给 Copilot 云端代理。它可以异步处理任务，让开发者专注于其他工作，之后再回来检查结果并确认一切符合预期。

## 说明文件

上下文是生成式 AI 的关键。如果任务需要以特定方式完成，或者 Copilot 应该了解一些背景信息，就需要确保它能访问这些上下文。[说明文件][instruction-files]可提供此类指导，帮助 Copilot 了解你希望它做什么，以及应该如何完成任务。

本练习将介绍如何：

- 通过存储库自定义说明和路径范围说明文件，向 Copilot 提供项目上下文、编码指南和文档标准。
- 在 `.github/copilot-instructions.md` 中添加新的全局存储库标准。

> [!NOTE]
> 与 VS Code 和 CLI 环境不同，这里不会运行“更新前/更新后”的提示进行比较。Copilot 云端代理会异步处理 GitHub 问题，因此难以实时并排展示影响。稍后查看云端代理创建的拉取请求时，你会看到说明文件的影响。

### 场景

和其他优秀的开发团队一样，Tailspin Toys 也有一套开发实践指南和要求，包括：

- 数据层始终需要单元测试。
- 用户界面应使用深色模式，并具有现代风格。
- 应使用 TSDoc 文档注释为代码添加文档。
- 每个文件开头都应添加一段注释，说明文件用途。

通过使用说明文件，可以确保 Copilot 获取正确的信息，并按照这些实践执行任务。

### 自定义说明

自定义说明可以为 Copilot 提供上下文和偏好，帮助它了解你的编码风格和要求。它能帮助你引导 Copilot 给出更贴合需求的建议和代码片段。你可以为整个存储库创建说明，也可以针对特定类型的文件创建说明，为任务提供上下文。

说明文件有两种：

- `.github/copilot-instructions.md`：单个说明文件，会发送给 Copilot 处理该存储库中的**每个**请求。此文件应包含适用于大多数聊天或 CLI 请求的项目级信息，例如所用技术栈、项目简介、最佳实践和全局指南。
- `.github/instructions/*.instructions.md`：为特定任务或文件类型创建的文件。你可以为特定语言（如 TypeScript 或 Astro），或者创建 UI 组件、单元测试等任务提供指南。

> [!NOTE]
> 在 IDE 中，说明文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云端代理在生成代码时，都会使用存储库级说明和带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> Copilot [还支持其他标准格式的说明文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md 文件。

### 管理说明文件的最佳实践

完整讨论如何创建说明文件超出了本教程的范围。不过，示例项目展示了一种有代表性的做法。总体而言：

- 将 `copilot-instructions.md` 中的说明限定为项目级指南，例如项目简介、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或特定任务提供专门说明。
- 使用自然语言，并让指南清晰易懂。提供代码应如何编写或不应如何编写的示例。

创建说明文件没有唯一正确的方法，使用 AI 也是如此。通过实践，你会找到适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应该有一组完善的说明文件。浏览本项目中的文件时，你可能会发现有针对许多任务的说明，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮你生成说明文件。不同产品界面的操作方式不同，例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`。相关教程会在适当位置介绍对应操作。
>
> 需要模板或起点？可以浏览 [awesome-copilot][awesome-copilot]，其中收录了说明文件、自定义代理和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 查看项目中的自定义说明文件

花点时间阅读存储库随附的说明文件，其中有一个核心 `copilot-instructions.md` 文件和一组用于不同任务的 `*.instructions.md` 文件。可以在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，注意其中的项目简介，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。**Code standards** 中还有一节嵌套的 **GitHub Actions Workflows** 指南。这些说明适用于你与 Copilot 的任何交互。
3. 打开 `.github/instructions` 文件夹并查看其中的文件。你会看到 Astro、Drizzle 数据层、测试等方面的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意文件顶部的 `applyTo` 字段，它指定了决定适用文件的 glob。此处会匹配任何 TypeScript 测试文件，例如符合 `**/*.test.ts` 的文件。
5. 查看该文件中针对单元测试编写的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到末尾。注意其中指向其他说明文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将大型说明集拆分成更小、可复用的文件，并向 Copilot 提供示例。（其中的路径相对于说明文件所在位置，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分介绍了项目的编码标准，但尚未要求在代码中添加文档。接下来，你将添加 TSDoc 文档注释和文件注释头的规则。

## 添加新的存储库标准

接下来要做的唯一编辑，是添加一条项目级规则，要求以 TSDoc 文档注释和文件级注释头的形式在代码中编写文档。之后在本教程中，将问题分配给 Copilot 时，云端代理会遵循此标准。

在编辑前，先创建一个分支（云端代理会从问题所针对的分支读取说明，不过我们仍然会按照正常方式提交改动）：

1. 在 Codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。我们将在其中记录存储库编码标准，改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分应位于第 27 行附近。注意该部分介绍了项目编码标准，但尚未规定代码内文档，因此生成的辅助函数没有文档注释。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - 每个导出的函数都应包含 TSDoc 注释，说明其用途、参数和返回值。
   - 在导入语句或任何代码之前，添加说明文件用途的注释块。
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所示，可以在存储库级别（`.github/copilot-instructions.md`）创建全局说明，也可以通过 `*.instructions.md` 为特定语言、文件类型或任务提供说明。存储库级文件适合放置项目级标准，例如刚刚添加的文档注释规则。

## 提交、推送并合并说明更新

云端代理会读取问题目标分支中的说明。下一练习中，你将把问题分配给 Copilot，而它会从 `main` 分支创建分支。因此，说明改动必须先合并到 `main`，云端代理才能使用。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。之后，云端代理处理本教程中的问题时就会读取这些说明。

> [!TIP]
> 如果希望直接在 `main` 分支上完成本教程，可以跳过创建分支的步骤，并直接提交到 `main`。此处创建分支是为了让教程更贴近真实项目的工作方式。

## 总结和后续步骤

你了解了 Copilot 如何获取本项目的说明，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。之后的教程中，你会看到云端代理生成的拉取请求如何遵循该标准。

接下来，你将[把第一个问题分配给 Copilot 云端代理][next-lesson]。

## 资源

- [用于自定义 GitHub Copilot 的说明文件][instruction-files]
- [编写有效自定义说明的最佳实践][instructions-best-practices]
- [编写更好的 Copilot 自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 说明文件及其他资源合集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
