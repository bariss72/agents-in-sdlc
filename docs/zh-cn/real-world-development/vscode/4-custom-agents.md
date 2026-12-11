---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

GitHub Copilot 中的[自定义代理][custom-agents-concept]可以创建专门针对开发工作流中某些任务或领域的 AI 助手。通过在存储库的 `.github/agents` 文件夹中定义代理 Markdown 文件，你可以提供有针对性的说明、最佳实践、编码模式和领域知识，帮助 Copilot 更有效地完成特定类型的工作。团队可以把专业经验整理成可复用的代理，例如确保符合 [WCAG][wcag] 的无障碍代理、遵循安全编码实践的安全代理，或保持测试模式一致的测试代理。

自定义代理通过项目 `.github/agents` 文件夹中的 Markdown 文件定义，也可以在全局 `~/.copilot/agents` 目录中定义。每个文件都包含 YAML frontmatter，至少指定 `name` 和 `description`，后面是用于定义代理行为、专业知识和指令的 Markdown 提示。

### 自定义代理与代理技能的比较

自定义代理和[代理技能][agent-skills-concept]在概念上有些重叠。两者主要通过 Markdown 文件定义，并告诉 AI 如何执行操作。最简单的区分方式是：**自定义代理**是执行者，**技能**是工具。

自定义代理拥有独立的上下文窗口，并用于协调技能（甚至其他代理）来完成工作。在本教程中，无障碍自定义代理会依据无障碍指南检查并更新网站；在执行过程中，它可以调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 编写自定义代理没有唯一的正确方式。和所有 AI 相关实践一样，需要在适用的环境和场景中测试并不断迭代。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，无论用户的视觉能力或偏好如何。近期用户反馈指出，由于文本与背景颜色之间对比度不足，有些用户难以阅读当前的深色主题。为解决这一无障碍问题，设计团队要求实现可以切换的高对比度模式。

无障碍功能至关重要，因此你希望尽快实现。接下来将使用自定义代理生成此功能。

本练习将介绍如何：

- 查看现有的无障碍自定义代理。
- 在 Copilot Chat 中使用无障碍代理实现高对比度模式。

## 查看无障碍自定义代理

我们已经为你创建了一个无障碍自定义代理。先查看其内容，了解它将如何引导 Copilot。

返回 Codespace，打开终端，并从 `main` 创建新分支来处理无障碍功能（筛选 PR 将保留在练习 3 的分支中）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理必须包含 `name` 和 `description` frontmatter。

3. 接着浏览并检查以下部分：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见问题和错误列表。

## 在 Copilot Chat 中使用自定义代理

VS Code 会在 Copilot Chat 视图底部的代理下拉菜单中显示 `.github/agents` 中定义的所有自定义代理。你可以选择自定义代理，让 Chat 会话遵循该代理的说明和工具配置。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 Codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始干净的新对话。不同练习所需的模式和模型可能不同，相关步骤会在适当位置说明。

1. 如果代理下拉菜单中尚未选中 **Agent**，请选择它。

   ![Chat 视图中代理选择器的截图。](../../../_images/shared-chat-mode-selector.png)

2. 选择 Chat 视图底部的代理下拉菜单（它会显示当前启用的代理，默认是 **default**）。
3. 从可用代理列表中选择 **Accessibility agent**。
4. 向无障碍代理发送以下提示：

    ```plaintext
    为网站添加高对比度模式。应提供一个开关供用户启用或停用高对比度模式，并将该设置存储在浏览器的 local storage 中，以便重新加载页面后仍然保留。
    ```

5. Copilot Chat 会开始工作——它会探索代码库、提出改动并修改项目文件。每项编辑都会以内联方式显示在 Chat 中，包括文件路径和可供检查的差异。
6. 随着改动不断加入，**Files changed** 指示器会更新，让你查看代理在会话中修改的文件。

> [!NOTE]
> 这个过程可能需要几分钟。Copilot 会实际修改存储库中的文件，例如 Astro 组件、CSS 和相关测试。

下一练习中，你将检查并引导这项正在进行的工作。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 中的自定义代理][custom-agents]，即针对特定任务和领域设计的专用 AI 助手。使用自定义代理可以将团队的专业知识和标准整理成可复用的代理，帮助 Copilot 更有效地完成特定类型的工作。

你了解了以下概念：

- 自定义代理的定义方式。
- 如何在 Copilot Chat 代理模式中使用自定义代理。

接下来，你将[监控并引导代理的工作][next-lesson]，在改动过程中进行检查，并在同一个会话中添加浅色模式开关。

## 资源

- [关于自定义代理][custom-agents]
- [在 IDE 中创建自定义代理][creating-custom-agents-ide]
- [VS Code 中的自定义代理][custom-agents-vscode]
- [自定义代理配置][custom-agents-config]
- [awesome-copilot 中的自定义代理][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
