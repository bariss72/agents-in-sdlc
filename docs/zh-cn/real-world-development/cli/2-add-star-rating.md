---
title: "第 2 课 - 添加星级评分：快速改进"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中检查结果，并将其作为你的第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过对话后，现在可以开始对项目进行第一次修改了。我们先从一个小改动入手：游戏数据中已经有星级评分，但主页上的游戏卡片还没有显示它。你将让代理显示评分、检查改动，并将其作为你的第一个拉取请求合并。

本课将介绍如何：

- 在功能分支上启动专注于单项任务的 Copilot 对话。
- 请求代理对项目进行小幅修改。
- 使用 `/diff` 检查改动。
- 运行应用，并在转发的浏览器中确认改动。
- 创建并合并你的第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，游戏详情页已经显示该评分。不过，主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身，你将让代理在每张卡片上显示已有评分。这个改动很小且独立，非常适合作为你的第一个会话任务。

## 对话的组成

**对话**是你使用 Copilot CLI 完成任务的工作区。与 Copilot app 不同，普通 CLI 对话会使用当前终端中检出的存储库和 Git 分支，而不会创建专用工作树。保存的对话可以让你稍后返回同一讨论，而文件和分支仍是磁盘上的普通 Git 状态。

对话中有三类内容：你的提示和代理的回复、代理探索和编辑文件时执行的工具操作，以及可通过 `/diff` 检查的改动。

## 开始对话并提出改动请求

启动新对话，开始实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未启动，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示请求改动：

   ```plaintext
   在列表页的游戏卡片上显示每款游戏的 starRating（满分为 5 星）。如果评分为 null，则显示“No rating yet”。保持卡片布局不变，添加测试，并运行相关检查。
   ```

Copilot 会探索项目，找到用于显示游戏详情的文件，并创建所需代码。你已经使用 Copilot CLI 添加了新功能！

## 检查差异

所有 AI 生成的改动都应该在合并前检查，即使改动很小也不例外。现在就在 Copilot CLI 中检查这些改动。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确认游戏卡片在有评分时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种情况。
4. 检查 Copilot 运行的检查结果，并要求它修复任何失败项。
5. 完成检查后，按 <kbd>Esc</kbd> 退出差异视图。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的输出具有概率性，并非确定性的，因此你得到的代码可能有所不同。请检查行为，而不是期待某种特定实现。

## 检查改动

当然，我们不能只读代码就假定它能正常工作。让 Copilot 启动网站，以便我们在 Codespaces 转发端口打开的浏览器中检查更新后的界面。

1. 要求 Copilot 启动应用：

   ```plaintext
   启动应用，让我在浏览器中检查星级评分改动。告诉我 URL，并让服务器继续运行。
   ```

2. Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示了满分为五颗星的评分。
4. 返回 Copilot，并要求它停止启动的服务器：

   ```plaintext
   停止你启动的开发服务器。
   ```

## 创建并合并你的第一个拉取请求

你已经创建了这个功能！现在可以创建拉取请求（PR），将新代码合并到项目中。

1. 要求默认代理提交改动：

   ```plaintext
   使用合适的提交消息提交已检查的星级评分改动。
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，以打开 PR。
4. 检查已更改的文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit` 退出 Copilot CLI。
7. 更新本地 `main` 分支：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你使用 GitHub Copilot CLI 发布了第一个改动！具体来说，你已经：

- 在功能分支上启动了专注于单项任务的 Copilot 对话。
- 指示代理修改游戏卡片。
- 使用 `/diff` 检查了改动。
- 在转发的浏览器中运行应用并确认了星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选问题着手，使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
