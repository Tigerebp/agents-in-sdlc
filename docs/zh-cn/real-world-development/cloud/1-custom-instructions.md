---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：先决条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，或者 Copilot 需要了解背景信息，就应确保它能够获取这些上下文。[指令文件][instruction-files]可以提供此类指导，帮助 Copilot 理解你不只是**希望它做什么**，还包括**希望它怎么做**。

本练习将：

- 了解存储库自定义指令和按路径限定的指令文件如何向 Copilot 提供项目上下文、编码指南和文档标准。
- 在 `.github/copilot-instructions.md` 中添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 学习路径不同，本学习路径不会对比更新指令前后的提示效果。Copilot 云智能体会异步处理 GitHub 议题，难以实时展示前后差异。稍后审查云智能体创建的拉取请求时，可以看到指令文件的影响。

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

## 添加新的存储库标准

接下来只需进行一项编辑：添加项目级规则，要求代码中包含 TSDoc 文档注释和文件级注释头。之后的练习中，云智能体处理你分配的议题时会使用这项规则。

编辑前，先创建一个分支（云智能体会读取议题目标分支中的指令，但仍建议单独提交此次更改）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。添加编码标准有助于改进代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，通常位于第 27 行附近。注意其中记录了项目编码标准，但尚未要求添加代码文档，这正是生成的辅助函数没有文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，要求 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所见，指令文件既可以在存储库级别（`.github/copilot-instructions.md`）提供全局指导，也可以用 `*.instructions.md` 文件为特定语言、文件类型或任务提供指导。存储库级文件适合记录刚刚添加的这类项目通用标准。

## 提交、推送并合并指令更新

云智能体会读取议题目标分支中的指令。下一课将把议题分配给 Copilot，届时它会从 `main` 分支开始工作，因此必须先将指令更改合并到 `main`，云智能体才能使用这些指令。

1. 暂存并提交更改：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上从 `custom-instructions-cloud` 分支创建一个指向 `main` 的拉取请求，并合并该 PR。这样，下一课分配议题时，云智能体就能读取更新后的指令。

> [!TIP]
> 如果希望在本工作坊中直接使用 `main`，也可以跳过创建分支的步骤，直接提交到 `main`。这里创建分支是为了模拟真实项目中的处理方式。

## 总结与后续步骤

你了解了 Copilot 如何从项目的指令文件获取上下文，并在 `.github/copilot-instructions.md` 中添加了新的存储库级标准。接下来的学习路径中，可以在云智能体创建的拉取请求中看到该标准的影响。

接下来将[第一个议题分配给 Copilot 云智能体][next-lesson]。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳做法][instructions-best-practices]
- [编写更好的 Copilot 自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
