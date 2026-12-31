---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者 Copilot 需要了解背景信息，就应确保它能够获取这些上下文。可以通过多种方式向 Copilot 提供特定上下文，其中重要的一种是[指令文件][instruction-files]，用于指导代码生成。

本练习将：

- 了解存储库自定义指令和按路径限定的指令文件如何向 Copilot 提供项目上下文、编码指南和文档标准。
- 在现有指令下生成第一部分筛选数据代码（出版社辅助函数）。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。
- 重新发送相同提示，观察生成的代码如何遵循新标准。
- 将指令更新和筛选代码提交到 `main`，供 Copilot 在下一课中使用。

> [!CAUTION]
> 生成的代码可能不会完全遵循你指定的标准。Copilot 的输出具有概率性。本练习旨在观察更新指令前后行为的总体变化，而不是让输出逐字匹配。

## 指令文件

### 场景

Tailspin Toys 制定了一套开发实践准则和要求，包括：

- 数据层必须始终有单元测试。
- UI 应采用深色模式，并具有现代感。
- 代码中应使用 TSDoc 文档注释。
- 每个文件开头都应添加一段注释，说明文件用途。

通过指令文件，可以确保 Copilot 了解这些实践要求，并据此完成任务。

### 自定义指令

自定义指令可向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。借助这项功能，可以引导 Copilot 提供更符合要求的建议和代码片段。例如，可以指定编码约定、库，以及希望使用的注释类型。既可以为整个存储库创建指令，也可以为特定文件类型或任务创建指令。

指令文件有两种类型：

- `.github/copilot-instructions.md`：针对存储库中的**每个**请求发送给 Copilot 的单个指令文件。此文件应包含项目级信息，即大多数 Copilot Chat 或 CLI 请求都适用的上下文，例如技术栈、项目概览、最佳做法和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建的指令文件。例如，可为 TypeScript 或 Astro 等语言创建指引，也可为 UI 组件或单元测试创建指引。

> [!NOTE]
> 在 IDE 中，指令文件只用于 Copilot Chat 生成代码，不适用于代码补全或下一步编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级指令，以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot [还支持其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳做法

详细讨论如何创建指令文件超出了本工作坊的范围，但示例项目展示了一种有代表性的做法：

- 将 `copilot-instructions.md` 中的内容限定为项目级指导，例如项目说明、结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型（单元测试、Astro 组件、数据层）或任务提供专门指导。
- 使用自然语言，让指导清晰易懂，并提供代码示例和反例。

创建指令文件没有唯一正确的方法，使用 AI 也是如此。通过实践可以找到适合项目的方式。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应配备完善的指令文件。在浏览本项目的指令时，你会看到其中涵盖了多种任务，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 也可以帮你生成指令文件。不同产品提供的入口各不相同（例如 VS Code 中的 **Configure Chat → Generate Agent Instructions**，或 Copilot CLI 中的 `/init`）。对应产品的课程会在相关位置介绍这些入口。
>
> 如需模板或入门示例，可浏览包含指令文件、自定义智能体等资源的 [awesome-copilot][awesome-copilot] 存储库。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 浏览项目中的自定义指令文件

花些时间阅读此存储库附带的指令文件：其中包含一个核心 `copilot-instructions.md` 文件，以及一组针对不同任务的 `*.instructions.md` 文件。可在编辑器或 GitHub 网页界面中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览文件，注意其中简短的项目说明，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下，注意嵌套的 **GitHub Actions Workflows** 指引。这些内容适用于你与 Copilot 的所有交互。
3. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到针对 Astro 文件、Drizzle 数据层、测试等内容的指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意文件顶部的 `applyTo` 字段，它设置了一个相对于存储库根目录的 glob，用于确定指令适用的文件。例如，任何匹配 `**/*.test.ts` 的 TypeScript 测试文件都会应用这些指令。
5. 查看本项目关于创建单元测试的具体说明。
6. 最后打开 `.github/instructions/drizzle.instructions.md` 并滚动到文件末尾。注意其中指向其他指令文件（例如 `unit-tests.instructions.md`）和项目现有文件的链接。这样可以将较大的指令集拆分为小型可复用文件，并为 Copilot 提供生成代码时可参考的示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目编码标准，但尚未要求添加代码文档。接下来的步骤会补充 TSDoc 文档注释和文件注释头的要求。

## 为更改创建分支

按照最佳实践为更改创建分支。

1. 返回上一课使用的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）在 codespace 中打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 更新指令前先使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始新的对话。不同练习使用的模式和模型可能不同，课程会在相关步骤中说明。

为了观察自定义指令的影响，先在当前指令文件的基础上发送提示。之后更新指令文件，再发送相同提示以查看区别。

1. 关闭之前练习中打开的编辑器选项卡，让 Copilot 只获取所需的上下文。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道辅助函数应放在哪里。
3. 在 Chat 视图的智能体下拉列表中选择 **Agent**，让 Copilot 应用文件更改。

   ![显示 Chat 视图中智能体选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常会同时修改辅助函数文件和对应测试。
6. 注意，生成的辅助函数是一个类型化函数，首个参数为 `db` 客户端，并返回类型化的出版社数组。这些做法来自适用于 `src/lib/*.ts` 的 `.github/instructions/drizzle.instructions.md` 数据层约定。
7. 注意，生成的代码**没有** TSDoc 文档注释和文件注释头。

> [!CAUTION]
> Copilot 的输出具有概率性，即使没有明确要求，它也可能添加文档注释。如果出现这种情况也没关系；重点仍然是观察更新指令后的一致性变化。

## 添加存储库级标准

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。添加编码标准有助于改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。注意其中记录了项目编码标准，但尚未要求添加代码文档，这正是前面生成的辅助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所见，指令文件既可以在存储库级别（`.github/copilot-instructions.md`）提供全局指导，也可以用 `*.instructions.md` 文件为特定语言、文件类型或任务提供指导。存储库级文件适合记录刚刚添加的这类项目通用标准。

## 重新发送提示并观察变化

1. 返回 Copilot Chat，选择 **New Chat** 清空对话内容。
2. 再次打开 `src/lib/publishers.ts`，让 Copilot 关注正确的文件。
3. 发送与之前**相同的提示**：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意，生成文件现在会以类似下面的注释块开头：

   ```typescript
   /**
    * Tailspin Toys 众筹平台的出版社数据访问辅助函数。
    * 提供从数据库检索出版社信息的函数。
    */
   ```

5. 注意，生成的函数现在会包含类似下面的 TSDoc 注释：

   ```typescript
   /**
    * 返回所有出版社及其 ID 和名称的列表。
    *
    * @param db - Drizzle 数据库客户端。
    * @returns 一个解析为出版社对象数组的 Promise。
    */
   ```

你刚刚引导 Copilot 遵循新的项目标准，并将标准应用于后续练习会继续使用的实际代码。

## 提交指令并推送分支

指令文件与存储库中的其他文件一样，使用相同的源代码管理方式进行管理。现在提交并推送此分支。

1. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）打开新终端。
2. 在终端中运行以下命令，确认指令更新和辅助函数更改均已存在：

   ```bash
   git status
   ```

3. 在终端中暂存并提交指令更新，以及 Copilot 为辅助函数基础代码所做的所有更改：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # 如果 git status 显示其他配套更改（例如测试），也将这些文件添加到暂存区。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 在终端中将分支推送到存储库：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，就可以创建拉取请求，并将其关联到待办事项中的文档标准议题。也可以手动操作，但这里会让 Copilot 使用已连接到项目的 GitHub 工具查找议题、创建用于关闭该议题的拉取请求，然后合并它。

> [!NOTE]
> 这是第一次让 Copilot 代表你在 GitHub 上执行操作。项目模板已配置好 GitHub 工具，无需额外设置。Copilot 首次使用工具时，VS Code 可能会提示你登录 GitHub。按照提示授权即可。后续课程会介绍这种连接方式（模型上下文协议）。

1. 在 codespace 中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat 视图，并确认在智能体选择器中选中了 **Agent**。
3. 请 Copilot 查找与更新指令文件相关的议题，并根据当前分支创建拉取请求，说明指令更新和新的出版社辅助函数基础代码：

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot 会查找议题并创建拉取请求。
5. 如果 Copilot 请求代表你执行 GitHub 操作，请检查命令，并在适当时选择 **Allow**。
6. 拉取请求创建后，发送以下提示，请 Copilot 合并该 PR 并将本地分支切回 `main`：

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 如果 Copilot 请求代表你执行 GitHub 操作或运行 shell 命令，请检查命令，并在适当时选择 **Allow**。

现在已经借助 GitHub Copilot 创建并合并了拉取请求！

## 总结与后续步骤

你了解了 Copilot 如何从项目的指令文件获取上下文，并在 VS Code 中使用 Copilot Chat 完成了以下工作：

- 发送代码生成提示，观察 Copilot 如何遵循**现有**指令。
- 在 `.github/copilot-instructions.md` 中添加存储库级标准。
- 重新发送相同提示，观察生成的代码如何采用新标准。
- 将指令更新和辅助函数基础代码提交到 `main`，以便在下一课中继续使用。

接下来，在[智能体模式][next-lesson]中应用这些指令，让 Copilot 跨代码库添加新功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳做法][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
