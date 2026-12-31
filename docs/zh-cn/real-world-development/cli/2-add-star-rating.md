---
title: "第 2 课 - 添加星级评分：快速上手"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中审查更改，并创建和合并第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过对话后，现在可以开始对项目进行第一次更改了。本课将完成一项小改动：游戏数据中已经包含星级评分，但主页上的游戏卡片还没有显示。你将请智能体展示评分、审查更改，并创建和合并第一个拉取请求。

本课将：

- 在功能分支中开始一个有明确范围的 Copilot 对话。
- 请智能体对项目进行小幅更改。
- 使用 `/diff` 审查更改。
- 运行应用，在 Codespaces 转发的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每个游戏都可以有星级评分，该评分已显示在游戏详情页中，但主页游戏卡片只显示标题、类别、出版社和说明。作为热身练习，请智能体在每张卡片上显示现有评分。这是一项小型且独立的更改，很适合首次使用 CLI 会话。

## 对话的组成

**对话**是你使用 Copilot CLI 完成任务的工作空间。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，而不会创建专用工作树。保存的对话可让你稍后返回相同讨论，文件和分支仍然是磁盘上的常规 Git 状态。

对话中会显示三类内容：你发送的提示和智能体回复、智能体探索和编辑文件时的工具活动，以及可通过 `/diff` 检查的更改。

## 开始对话并请求更改

开始新的对话，实现这项功能。

1. 返回 Codespace。
2. 如果终端尚未打开，请按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未启动，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确认已开始新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、查找显示游戏详情的文件并编写所需代码。你已使用 Copilot CLI 添加了新功能。

## 审查差异

即使是小改动，在合并前也必须审查 AI 生成的更改。现在直接在 Copilot CLI 中查看更改。

1. 输入 `/diff`，检查每个已更改文件。
2. 确认游戏卡片会在评分存在时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试涵盖这两种情况。
4. 查看 Copilot 运行的检查结果，并要求它修复任何失败。
5. 完成审查后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的行为具有概率性，而非确定性，因此实际代码可能有所不同。请审查代码行为，不要期待某种固定实现。

## 检查更改

不能只阅读代码就假定它能正常运行。请 Copilot 启动网站，然后在 Codespaces 转发的浏览器中检查更新后的 UI。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces 显示端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片会显示五分制评分。
4. 返回 Copilot，并请它停止刚启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已完成，现在创建拉取请求 (PR)，将新代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。创建 PR 时，Copilot CLI 会推送已有提交并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，打开 PR。
4. 审查已更改文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，输入 `/exit` 退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜你！你已使用 GitHub Copilot CLI 发布了第一个更改。本课中，你：

- 在功能分支中开始了一个有明确范围的 Copilot 对话。
- 引导智能体对游戏卡片进行小幅更改。
- 使用 `/diff` 审查更改。
- 运行应用，在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来从筛选议题开始，使用 [Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
