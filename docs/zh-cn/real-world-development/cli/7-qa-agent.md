---
title: "第 7 课 - 创建并使用 QA 代理"
description: "创建 QA 自定义代理，将问题要求、quality-checks 技能和 Playwright MCP 结合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已经使用 `quality-checks` 技能运行自动检查，也使用 Playwright MCP 在浏览器中查看筛选体验。现在将这些能力整合到一个自定义代理中，并为其定义清晰的 QA 流程。

本课将介绍如何：

- 了解自定义代理如何结合说明、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 代理，并根据筛选问题检查其发现。

## 场景

在创建拉取请求（PR）之前，Tailspin Toys 希望统一检查要求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义代理可以协调 QA 流程，并提供可复用的报告。

## 什么是自定义代理？

自定义代理是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件说明代理的用途、指令和可用工具。本教程会在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择该角色。

你使用的自定义项各有用途：存储库说明描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置文件则告诉 Copilot 如何利用这些能力评估要求并报告发现。它不会取代这些能力，也不需要另开对话。

## 创建 QA 配置文件

打开功能 PR 之前，请 Copilot 创建可复用的 QA 配置文件。该文件将定义 QA 要执行的检查，以及必须遵循的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive 模式。
2. 要求默认代理创建新的自定义代理：

   ```plaintext
   创建一个名为 QA 的自定义代理，保存到 .github/agents/qa.agent.md。它应根据问题和已商定的要求检查功能，遵循存储库说明，运行 quality-checks 技能，使用 Playwright MCP 验证行为，并在测试覆盖不足时添加测试。

   对每项要求都报告通过、失败或受阻状态，并提供支持性证据。修改实现代码前必须征求同意，不得提交改动或创建拉取请求。

   现在只创建配置文件，供我检查。
   ```

## 检查配置文件

使用新代理之前，先检查其配置文件，确认 Copilot 捕获了预期的 QA 流程和边界。这样可以避免代理在你只想验证功能时进行不完整或范围过大的修改。

1. 输入 `/diff`，并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 为必填项；`name` 为可选项，但添加它可以提供清晰的显示名称。
3. 阅读代理说明，确认 QA 会从要求着手，遵循存储库说明，运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持性证据，修改实现代码前会征求同意，并且不会提交改动或创建拉取请求。
5. 如果生成的配置文件缺少上述职责或边界，请要求默认代理修改后再继续。

## 根据问题运行 QA

Copilot CLI 会在对话启动时加载项目代理。创建配置文件后，恢复同一个筛选对话，然后选择 QA，让它使用已有的问题和规划决策。

1. 使用以下提示启用代理：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于你刚创建代理，它可能不会显示在可用代理列表中。代理实际已经存在，上述命令会启用它。

2. 使用以下提示要求 QA 代理检查功能：

   ```plaintext
   根据问题和计划中的决定检查筛选功能。它是否可以准备创建 PR？
   ```

3. QA 代理会开始工作！
4. 完成后，阅读它提供的报告。

## 总结和后续步骤

你添加了一个可复用的专用角色，并检查了它的工作。本课中，你：

- 了解了自定义代理如何结合说明、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA 代理，并根据筛选问题检查了它的发现。

现在，你已准备好实现代码、更新技能、QA 配置文件、测试和验证报告。接下来，你将[汇总这些内容并创建功能 PR][next-lesson]，然后使用 Agent Merge。

## 资源

- [为 Copilot CLI 创建自定义代理][create-agents]
- [自定义代理配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
