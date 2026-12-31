---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段使っているコード エディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で Copilot Chat のエージェント モードを操作し、MCP を通じて外部ツールに接続し、カスタムエージェントを使います。Copilot はエディターを離れずにファイル、ターミナル、問題を把握できます。

最初にカスタム指示を追加して Copilot の動作を確認し、次にエージェント モードで UI、データ レイヤー、テストにまたがるフィルタリング機能を構築します。Playwright MCP server を接続し、Copilot にブラウザーで機能をテストしてもらってからプルリクエストを開きます。最後に、アクセシビリティ向けのカスタムエージェントを確認して使用し、エディターを離れずに Copilot の変更を監視、調整、反復します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. カスタム指示][ex1] | コンテキスト | VS Code にカスタム指示を追加して確認する |
| [2. エージェント モード][ex2] | コード生成 | エージェント モードでフィルタリング機能を構築する |
| [3. Playwright MCP][ex3] | 外部ツール | Playwright MCP server を使い、ブラウザーで機能をテストする |
| [4. カスタムエージェント][ex4] | 専門エージェント | カスタムエージェントを確認して使用する |
| [5. エージェントの管理][ex5] | 監視 | エージェントのセッションを監視して指示する |
| [6. 反復][ex6] | レビュー | Copilot の作業をローカルでレビューし、次のステップを選ぶ |
| [オプション: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit を使い、3 つのモジュールでモデルを準備し、エージェントをデプロイしてサイトに接続する |

## 前提条件

ワークショップに参加する前に、次を準備してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかのプランを持つ GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランを利用していませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] から GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

[callout-student-plan-education]: https://github.com/education/students

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
