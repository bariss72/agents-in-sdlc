---
title: "练习 3 - 自定义代理"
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

你将使用自定义代理探索以下内容：

- 自定义代理的定义方式。
- 如何为自定义代理分配任务。

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，无论用户的视觉能力或偏好如何。近期用户反馈指出，由于文本与背景颜色之间对比度不足，有些用户难以阅读当前的深色主题。为解决此无障碍问题，设计团队要求实现可以切换的高对比度模式。

无障碍功能至关重要，因此你希望尽快实现。接下来将使用自定义代理生成此功能。

## 查看无障碍自定义代理

我们已经为你创建了一个无障碍自定义代理。先查看其内容，了解它将如何引导 Copilot。

返回 Codespace，然后查看无障碍自定义代理文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意其中包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义代理必须包含 `name` 和 `description` frontmatter。

3. 接着浏览并检查以下部分：
   - 为无障碍网站生成代码时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见问题和错误列表。

## 创建并分配问题

Mission control 是管理环境中所有代理的中心。你可以将任务分配给 Copilot 云端代理、监控任务、引导代理，甚至为正在运行的会话提供额外指导。现在将创建高对比度模式的任务并分配给 Copilot。

1. 导航到你的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建问题对话框。
4. 选择 **Blank issue** 创建空白问题。
5. 将 **Title** 设置为 `Add high contrast mode to website`。
6. 将 **Description** 设置为：

    ```plaintext
    我们需要为网站添加高对比度模式。应提供一个开关供用户启用或停用高对比度模式，并将该设置存储在浏览器的 local storage 中。
    ```

7. 选择 **Create** 创建问题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。
9. 从自定义代理列表中选择 **Accessibility agent**。

    ![云端代理分配界面截图，突出显示自定义代理和无障碍代理](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台开始处理任务！

## 总结和后续步骤

本课介绍了 [GitHub Copilot 中的自定义代理][custom-agents]，即针对特定任务和领域设计的专用 AI 助手。使用自定义代理可以将团队的专业知识和标准整理成可复用的代理，帮助 Copilot 更有效地完成特定类型的工作。

你了解了以下概念：

- 自定义代理的定义方式。
- 如何为自定义代理分配任务。

Copilot 正在实现高对比度模式，接下来我们将[从 Mission control 监控和引导代理会话][next-lesson]。

## 资源

- [关于自定义代理][custom-agents]
- [在组织中使用自定义代理的准备工作][org-custom-agents]
- [在企业中使用自定义代理的准备工作][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云端代理][previous-lesson] | [下一课：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
