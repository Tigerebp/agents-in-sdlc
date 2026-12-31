---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "浏览存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就应向 Copilot 提供相应指导。[指令文件][instruction-files]不仅描述你希望代码实现什么，还说明代码应如何组织。现在已经完成筛选功能，接下来查看 Copilot 使用的指令、添加文档标准，并将其应用于代码。

本课将：

- 了解存储库指令和按路径限定的指令文件如何提供给智能体。
- 更新指令文件，确保遵循编码标准。
- 了解指令文件如何影响代码。

## 场景

Tailspin Toys 制定了一套开发实践准则和要求，包括：

- 注释应说明目的和不明显的决定，而不是复述代码。
- `db/` 和 `src/lib/` 中的导出函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值；如果有可注入的 `db` 参数，也应予以说明。
- 可复用 Astro 组件应说明其 `Props` 约定；相关代码更改时，注释也应保持最新。
- 应遵循现有格式和 lint 指引。

通过指令文件，可以确保 Copilot 了解这些实践要求，并据此完成任务。

## 指令文件

自定义指令可向 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。借助这项功能，可以引导 Copilot 提供更符合要求的建议和代码片段。例如，可以指定编码约定、库，以及希望使用的注释类型。既可以为整个存储库创建指令，也可以为特定文件类型或任务创建指令。

指令文件有两种类型：

- `.github/copilot-instructions.md`：针对存储库中的**每个**请求发送给 Copilot 的单个指令文件。此文件应包含与大多数请求相关的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导的指令文件。

> [!NOTE]
> 不同环境支持的其他指令格式可能有所不同。依赖某种特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 浏览项目中的自定义指令文件

起始项目已包含一组指令文件。先查看现有内容，再进行更改并观察其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（而非终端）中打开 `.github/copilot-instructions.md`。
3. 查看文件中的简短项目说明和编码指引。这些指令适用于此存储库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到针对 Astro 文件、Drizzle 数据层、测试等内容的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它会设置一个 glob，确定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看其中指向其他指令文件和项目现有文件的链接。这样可以将大型指令集拆分为小型可复用文件，并为 Copilot 提供示例。

## 更新指令文件以符合团队指导

现有文件是一个良好的起点，但仍有不足。更新核心 `copilot-instructions.md` 文件，要求新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，通常位于第 35 行附近。
2. 在最后一个项目符号后添加以下内容：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的情况下加载新指导。

1. 如果筛选功能对话仍处于打开状态，请输入 `/exit` 退出。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选功能对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`，查看已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认其准确说明代码。

## 总结与后续步骤

你了解了 Copilot CLI 如何从指令文件获取上下文，并将新标准应用于功能。本课中，你：

- 了解了存储库指令和按路径限定的指令文件如何提供给智能体。
- 更新了指令文件，确保遵循编码标准。
- 观察了指令文件对代码的影响。

接下来[自定义并运行可复用的 `quality-checks` 技能][next-lesson]，确保 lint 和测试始终一致地运行。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳做法][instructions-best-practices]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
