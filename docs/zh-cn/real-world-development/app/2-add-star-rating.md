---
title: "第 2 课 - 添加星级评分：快速上手"
description: "在 GitHub Copilot app 中开始第一个智能体会话，对游戏卡片进行小改动，并创建和合并第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

熟悉工作区并尝试快速聊天后，现在可以开始一个**智能体会话**，并对项目进行第一次更改了。本课将完成一项小改动：游戏数据中已经包含星级评分，但主页上的游戏卡片还没有显示。你将请智能体展示评分、审查更改，并创建和合并第一个拉取请求。

本课将：

- 开始智能体会话并了解会话结构。
- 请智能体对项目进行小而明确的更改。
- 在工作区差异视图中审查更改。
- 在本地运行应用，并在浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每个游戏都可以有星级评分，该评分已显示在游戏详情页中，但主页游戏卡片只显示标题、类别、出版社和说明。作为热身练习，请智能体在每张卡片上显示现有评分。这是一项小型且独立的更改，很适合首次使用会话。

## 会话的组成

**会话**是你与智能体对话的独立工作区。每个会话都有专用的 **Git 工作树和分支**，因此可以同时运行多个会话，例如一个会话添加功能，另一个会话修复 bug，而更改不会相互冲突。会话按存储库分组显示在侧边栏中，选择任意会话即可切换。

会话中会显示三类内容：与智能体的**对话**、智能体探索和编辑文件时的**工具活动**，以及包含差异的**已更改文件**列表。

## 开始会话并请求更改

开始新会话以探索项目并实现功能。在[应用设置][prior-lesson]期间，你已从 GitHub 存储库添加了项目。现在为该存储库创建新会话并请求更改。

1. 返回或打开 GitHub Copilot app。
2. 选择侧边栏顶部的 **+**，开始会话。
3. 为存储库选择 `tailspin-toys`。
4. 在提示框下方选择**新的工作树**和 **Interactive** 模式。使用以下提示请求更改：

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. 按 <kbd>Enter</kbd> 将提示发送给 Copilot。

Copilot app 会先创建新的工作树，也就是项目的隔离副本，然后探索项目并查找需要修改的文件来添加功能，最后生成所需代码。现在已使用 Copilot app 添加了新功能。

## 审查差异

即使是小改动，在合并前也必须审查 AI 生成的更改。现在直接在 Copilot app 中查看更改。

1. 在应用右上角选择 **Toggle review panel**。在打开的面板中选择 **Changes**，查看已更改文件及其差异。

    ![GitHub Copilot app 顶部工具栏屏幕截图，箭头指向 Create PR 右侧的 Toggle review panel 按钮](../../../_images/app-2-review-panel.png)

2. 你应能看到 `GameCard.astro` 中添加的代码，这是显示游戏详情的核心文件。代码应与以下内容类似：在评分存在时显示评分，在 `starRating` 为 `null` 时回退为“No rating yet”：

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 的行为具有概率性，而非确定性，因此代码细节可能与示例不同，但实现方式应该大致相似。

## 检查更改

打开浏览器前，先审查智能体运行的自动检查结果。确认测试涵盖数字 `starRating` 和 `null` 回退两种情况。缺少前置条件或跳过的检查都不算通过；批准任何安装请求前，请先进行审查。

不能只阅读代码就假定它能正常运行。请 Copilot 打开网站，然后在浏览器画布中检查更新后的 UI。

> [!TIP]
> 画布是 Copilot app 中的交互式小组件。稍后会探索自定义画布并创建自己的画布；现在先使用内置的浏览器画布。

1. 使用以下提示，请 Copilot 启动应用并在浏览器画布中打开页面：

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 片刻后，应用会启动，浏览器窗口会在 Copilot app 中打开。
3. 确认已评分的游戏卡片会显示五分制评分。
4. 完成后，使用以下提示让 Copilot 停止此会话启动的开发服务器：

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 创建并合并第一个拉取请求

功能已完成，现在创建拉取请求 (PR)，将新代码合并到现有代码库。

1. 在右上角选择 **Create PR**。
2. 如果系统提示，请选择 **Sign in with your browser** 并按照提示完成身份验证。
3. 如果 Copilot 说明存储库策略要求先关联议题才能创建 PR，请确认它应遵循此流程。
4. Copilot 会开始创建 PR。
5. 选择聊天上方的 **PR** 气泡，在审查面板中打开 PR。可以在此审查拉取请求。
6. 准备就绪后，选择 **Ready to merge**。
7. 在新对话框中选择 **Merge pull request**，合并拉取请求。

## 总结与后续步骤

恭喜你！你已使用 GitHub Copilot app 发布了第一个更改。本课中，你：

- 开始智能体会话并了解了会话结构。
- 引导智能体对游戏卡片进行小而明确的更改。
- 在工作区差异视图中审查更改。
- 在本地运行应用，并在浏览器中确认星级评分。
- 打开并审查了 PR 1 的检查结果，然后明确合并该 PR。

接下来从筛选议题开始，使用 [Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]
- [关于 GitHub Copilot app][about-copilot-app]
- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#安装并配置-github-copilot-app
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
