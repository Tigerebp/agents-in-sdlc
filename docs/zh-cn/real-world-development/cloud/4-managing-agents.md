---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几课中，你请 Copilot 云智能体处理了三项改进用户体验和添加功能的任务。云智能体虽然以异步和自主方式工作，但仍然需要监控这些任务。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在此控制中心，可以查看所有拥有未关闭拉取请求 (PR) 的智能体任务、了解其执行的操作，甚至指导正在进行的会话。

本课将：

- 浏览智能体页面，监控云智能体任务。
- 指导正在进行的会话，要求添加额外功能。

## 场景

分配高对比度模式任务后，团队发现也可以同时添加浅色模式。由于网站样式和切换功能已在更新，加入此功能也很合理。现在要指导智能体，同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
    - 从存储库检出代码。
    - 创建 Copilot 工作所需的环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 工作进度和采用的方式而变化。

4. 也请查看右侧的拉取请求 (PR) 面板。你可以在其中查看 PR 和已更改文件，以便进一步监控任务。

## 指导云智能体

查看正在进行的任务后，请求 Copilot 在实现高对比度模式的同时添加浅色模式切换功能。

1. 选择与添加高对比度模式相关的会话。具体标题会根据 Copilot 采用的名称和当前工作状态而有所不同。

    ![控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 监控会话几分钟，直到 Copilot 完成设置并开始工作。出现类似以下消息时，表示它已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中的云智能体任务屏幕截图，其中突出显示了“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示，并将其纳入工作流程。

## 等待 Copilot 完成工作

与之前一样，Copilot 会继续处理更新后的任务！它会在完成收到消息时正在执行的步骤后，将新要求纳入工作流程。

与之前一样，此过程需要几分钟。你可以暂停一下，回顾目前学习和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，它是监控和指导 GitHub Copilot 云智能体任务的中心位置。借助此控制中心，可以跟踪所有进行中和已完成的任务、审查工作内容，还可以重定向正在运行的任务以调整范围或提供更多指导。

本课介绍了：

- 使用控制中心和智能体页面监控云智能体任务。
- 重定向正在进行的会话以请求额外功能。

Copilot 正在完成无障碍功能。接下来审查并[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代完善 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
