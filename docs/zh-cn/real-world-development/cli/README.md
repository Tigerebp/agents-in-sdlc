---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "在学习 Copilot CLI 模式、自定义项、MCP 工具和拉取请求自动化的同时，构建、验证并交付两项 Tailspin Toys 更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** 将 GitHub Copilot 作为智能体驱动的编码助手带入终端。它可以探索代码库、生成代码、运行命令并连接外部工具——所有操作都在命令行中完成，无需切换到图形化编辑器即可保持工作流畅。

在这些练习中，你将先安装并验证 Copilot CLI，然后通过自定义指令为它提供项目上下文，再使用 Plan 模式有目的地生成一项功能。接着连接 Playwright MCP 服务器，在真实浏览器中测试功能；然后通过可复用的智能体技能和自定义智能体扩展 Copilot。最后，探索管理上下文、模型和共享的斜杠命令，并回顾所学内容。还可以学习[使用 GitHub Copilot CLI 和 Foundry 的可选系列课程][foundry]，通过三个模块准备模型、构建并部署托管智能体，以及将其连接到网站。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI |
| [2. 添加星级评分][ex2] | 首次更改 | 在游戏卡片上显示评分，并合并第一个 PR |
| [3. 智能体模式：Plan 和 Autopilot][ex3] | 智能体模式 | 从议题规划功能、使用 Autopilot 构建，并在 Interactive 模式中审查 |
| [4. 自定义指令][ex4] | 上下文 | 添加代码文档标准，并将其应用于筛选功能 |
| [5. 智能体技能][ex5] | 可重复检查 | 自定义 `quality-checks` 报告格式并运行技能 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器验证 | 配置 MCP，并通过浏览器探索筛选行为 |
| [7. 创建并使用 QA 智能体][ex7] | 验收 | 审查需求、测试覆盖范围和验证证据 |
| [8. 创建并合并功能 PR][ex8] | 审查与合并 | 审查筛选功能，并在验证后使用 Agent Merge |
| [9. CLI 实用工具][ex9] | CLI 功能 | 探索上下文、模型、共享，以及可选的并行任务、工作树和云端委派 |
| [10. 总结与后续步骤][ex10] | 总结 | 回顾工作流、产出和更多资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型、构建并部署基于目录的 Backer Concierge，并将其连接到网站 |

## 先决条件

参加本工作坊前，请确保具备以下条件：

- [ ] 拥有有效 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 熟悉基本的终端或命令行操作
- [ ] 已安装并配置 Git

> [!TIP]
> 没有付费计划？经过验证的学生可通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊使用的智能体、MCP、代码审查和 Copilot CLI 功能，因此可用它完成所有学习路径。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 如果使用 Copilot Business 或 Copilot Enterprise，请确认管理员已启用 Copilot CLI。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
