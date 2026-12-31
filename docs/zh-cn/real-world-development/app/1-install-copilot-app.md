---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，连接通过模板创建的存储库，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款面向智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道开箱即用。该应用适用于需要同时指导多个智能体并行工作，且每个智能体都运行在独立工作区中的流程。它还可以自动执行重复任务。现在已安装 Node.js 并准备好项目副本，接下来安装应用并连接存储库。

本课将：

- 安装 GitHub Copilot app 并登录。
- 从 GitHub 存储库将项目添加到应用。
- 熟悉工作区，包括模板自动创建的待办事项。
- 尝试快速聊天，了解应用本身。

## 场景

团队正在采用 AI 智能体来处理日益增长的待办事项。Copilot app 提供一个统一位置来指导这些工作，包括领取议题、运行智能体、审查更改和合并拉取请求。本课会帮助你完成安装、连接并熟悉如何围绕项目开始对话。

> [!NOTE]
> 使用 Copilot app 需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须保持 **GitHub Copilot app** 策略处于启用状态。

## 安装并配置 GitHub Copilot app

要使用 GitHub Copilot app，首先需要安装。该应用提供 Windows、macOS 和 Linux 版本。接下来安装应用、完成身份验证，并将 Tailspin Toys 存储库添加到应用。

1. 在浏览器中打开 [GitHub Copilot app 登录页面][download-app]。
2. 下载适用于你平台的应用，并按照该页面提供的说明进行安装。
3. 安装完成后打开应用。
4. 选择 **Sign in to GitHub**，按照提示使用 GitHub.com 或 GHE.com 帐户登录。如果使用具有数据驻留功能的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云帐户完成入门设置。然后打开 **Settings**，选择 **Accounts**，选择 **Add account**，再选择 **GitHub Enterprise Server**。按照 [Enterprise Server 登录指南][ghes-sign-in]中的说明，在浏览器中授权应用。

5. 如果入门流程允许选择存储库，请选择从模板创建的 Tailspin Toys 存储库。也可以跳过存储库选择，在入门流程完成后再添加项目。
6. 按提示选择主题，然后完成入门设置。
7. 在侧边栏的 **Sessions** 下查找存储库。如果它已列出，则无需再次添加。
8. 如果尚未连接存储库，请选择 **Sessions** 旁边的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库出现在侧边栏中。在此处使用的布局中，`tailspin-toys` 等存储库文件夹位于 **Sessions** 下，每个存储库下方列有独立会话。

## 熟悉工作区

连接项目后，花点时间了解应用的布局。侧边栏中有几个区域：

- **New**：可以在这里开始与 Copilot 的新聊天会话。
- **Pull requests**：通过应用的 GitHub 原生集成显示拉取请求。在这里可以浏览和筛选拉取请求、查看 CI 状态并审查拉取请求，无需离开应用。
- **Issues**：同样通过 GitHub 集成显示议题。在这里可以浏览和筛选议题，并从议题启动会话。
- **Automations**：已保存的智能体任务，可按计划或按需运行。它们适用于管理待办事项、定期维护项目或委派其他繁琐工作。总结课程会将自动化列为后续步骤，而非另一项工作坊练习。
- **Customize**：为 Copilot app 添加 MCP 服务器、插件、技能和其他组件等功能。本工作坊会使用此区域配置 Playwright MCP。
- **Chats**：轻量级对话，适用于不需要独立分支或工作区的问题和头脑风暴。开始第一次聊天后，此区域才会显示。如果看不到，请选择 **Sessions** 旁边的 **+** 开始第一次聊天。
- **Sessions**：按存储库文件夹分组显示智能体会话。选择 `tailspin-toys` 等存储库名称可打开该存储库的视图，也可以选择其下方的会话返回对应对话。每个会话都有独立工作区，因此可以同时运行多个会话而不会让更改相互冲突。添加星级评分时会开始第一个会话。

学习本工作坊的过程中，你将继续了解工作区的各个部分。

> [!TIP]
> 遇到问题时，可以询问 Copilot！如果不确定如何操作或某项功能是否可用，可以向 Copilot 提问，它会帮助你找到方向。

### 查找模板创建的待办事项

几乎所有项目都有待办事项，Tailspin Toys 也不例外。现在查看创建模板时自动生成的待办事项。

1. 在侧边栏的 **Sessions** 下选择 Tailspin Toys 存储库文件夹，而不是其中的某个会话。然后选择存储库顶部导航中的 **Issues**。
2. 按标题查找以下议题，不要假设议题编号固定：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择一个议题并阅读详细信息。每个议题也可用于启动智能体会话。完成第一项小改动后，会从筛选议题开始工作。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示已添加到 Copilot app 的存储库中的项目。要查看其他存储库的工作项，请将它们添加到应用中。

## 尝试快速聊天

熟悉应用的好方法之一是用它了解**应用本身**；这正适合使用**快速聊天**。快速聊天可以提问或头脑风暴，而无需创建分支或工作树，因此适合快速、一次性的问题，无需启动会话。

1. 在侧边栏中，选择 **Chats** 旁边的 **+** 打开新聊天。如果尚未显示 **Chats**，请先选择 **Sessions** 旁边的 **+** 开始第一次聊天；之后会显示 **Chats**。
2. 询问应用自己的会话如何工作：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 在对话视图中阅读回复。你会了解到，每个会话都在独立的 Git 工作树中运行，这样便可同时运行多个智能体而不让它们的更改相互冲突。可以继续对话，也可以随时开始新聊天。

## 总结与后续步骤

恭喜你！你已安装 GitHub Copilot app、连接项目并探索工作区。你了解到如何：

- 安装应用并登录 GitHub。
- 从 GitHub 存储库添加项目。
- 熟悉工作区，并在 **Issues** 中查找模板创建的待办事项。
- 使用快速聊天提出一次性问题。

接下来[开始第一个智能体会话][next-lesson]，并使用它在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [开始使用 GitHub Copilot app][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
