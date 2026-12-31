---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都面临技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少实施时间而长期搁置的功能请求。GitHub Copilot 云智能体旨在自主执行代码更新和添加功能等任务。完成工作后，智能体会创建草稿 PR，供开发人员审查。这样可以将繁琐的任务交给智能体，加快开发流程，让开发人员专注于更重要的工作。

本课将使用 Copilot 云智能体探索以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围明确的议题。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些需要处理的技术债务。最初受雇开发网站的承包商没有留下完善的文档，实际上完全没有文档。团队希望首先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改善游戏发现体验。他们希望在每个游戏的详情页中显示相关游戏，也就是同一类别的其他游戏，方便用户继续浏览。他们暂时不需要完善的实现，只希望有一个可用于用户体验验收测试的版本。虽然此项工作目前会阻碍验收，但还有其他优先级更高的议题。

这两项工作都容易被降级处理，很适合分配给 Copilot 云智能体。它可以异步处理任务，让开发人员继续其他工作，之后再回来审查 Copilot 的成果并确认一切符合预期。

## 认识 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像人类开发人员一样在后台执行任务。与人类开发人员协作的方式相似，可以通过多种方式使用它，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置工作环境并开始处理任务。会话进行期间或完成后，都可以查看 Copilot 的工作。解决方案准备好供你审查时，它会在拉取请求中提及你。

## 编写范围明确的指令的重要性

GitHub Copilot 并非魔法，使用它并不能免去思考。即使看似简单的操作，深入分析后也可能很复杂，因此应[谨慎界定分配给 Copilot 云智能体的任务范围][cloud-agent-best-practices]。请把它当作 AI 结对程序员：分阶段开展工作、学习、试验并逐步调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习已介绍自定义指令及其如何引导 Copilot。如果已经完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的作用；如果还没有，现在正好快速查看一下。分配任务给 Copilot 云智能体之前，先只读查看此存储库中已有的指令文件，之后便能观察到这些文件的影响。

在 GitHub 网页界面中打开自己存储库的以下文件；如果 codespace 已运行，也可以在其中打开：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter，它将这些指令限定为匹配 `**/*.test.ts` 的文件。

下一节将把 `Code lacks documentation` 议题分配给云智能体。请留意生成的拉取请求中是否包含 TSDoc 文档注释、TypeScript 约定和文件注释头；这些内容来自刚才查看的指令文件。后续课程审查 PR 时会再次说明。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要设置特定环境并运行脚本，以确保环境处于正常状态。将任务分配给 Copilot 时也是如此，它会以类似软件工程师的方式工作。

云智能体使用 [GitHub Actions][github-actions] 作为工作环境。你可以通过 `.github/workflows/copilot-setup-steps.yml` 文件创建并配置[专用设置工作流][setup-workflow]，让它在开始工作前运行。这样可以为智能体提供所需的开发工具和依赖项。为了让实验流程顺利，并提供学习机会，项目已预先配置此工作流。它会为单个 Astro 应用准备 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及完成迁移和数据播种的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的“Actions”选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 设置为完成这些步骤所需的最低权限。Copilot 会获得自己的操作令牌。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如为了安装依赖项），需要 contents: read 权限。如果不在设置步骤中克隆存储库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时使用数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件看起来与其他 GitHub 工作流文件类似，但有几点值得注意：

- 其中只有一个名为 `copilot-setup-steps` 的作业。该作业会在 Copilot 开始处理拉取请求前，在 GitHub Actions 中运行。
- 注意其中的 `workflow_dispatch` 触发器，它允许你从存储库的 **Actions** 选项卡手动运行工作流。这样可以先测试工作流是否成功，而不用等到 Copilot 启动它。

## 添加文档

大家都知道文档的重要性，但大多数项目的文档都已过时或完全缺失。这类技术债务往往一直得不到处理，会拖慢工作效率、增加维护代码库的难度，也让新开发人员更难加入团队。Copilot 擅长编写文档，因此很适合处理这类议题。它会在后台生成所需文档；后续练习会审查这项工作。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求 (PR)，其标题类似 `[WIP]: Code lacks documentation`。如果列表中尚未出现新 PR，请等待一两分钟并刷新浏览器窗口。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办事项列表。它需要创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方式。

13. 查看它将完成的任务列表。
14. 向下滚动拉取请求时间线，应能看到 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口，才能看到更新后的状态指示器。

16. 注意，你可以滚动查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适的计划，以及编写代码。

这可能需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让我们能够专注于其他工作。接下来会利用这一点：再分配一项任务给云智能体，同时开始编写代码，为应用添加功能。

## 为游戏详情页添加相关游戏

如前所述，GitHub Copilot 云智能体的一大优势是可以拆分工作，让你专注于某项任务，而它处理另一项任务。即使设计团队要求添加相关游戏的工作不会花太久，也可以利用这段时间处理其他事项。现在将此任务分配给 Copilot 云智能体。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择空白模板 **Blank issue**。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

之后，议题的第一条评论旁边会出现 👀，表示 Copilot 已开始处理任务。

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在处理第二个请求！Copilot 云智能体的工作方式类似软件工程师，因此无需主动监控；任务完成后再进行审查即可。现在可以开始创建并使用自定义智能体。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。你可以将议题分配给云智能体，让它异步处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课介绍了：

- 自定义代码生成环境。
- 确保操作安全。
- 编写范围明确的议题。
- 将议题分配给 Copilot。

云智能体正在后台处理任务，现在可以开始创建和使用自定义智能体。[Copilot 云智能体还可以使用 MCP 服务器][cloud-agent-mcp]，也可以读取前面模块介绍的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
