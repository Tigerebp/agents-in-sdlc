---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を調べます。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くこと以外にも必要な作業があります。データや外部サービスを扱い、Copilot が利用できる自動化機能を増やすこともあります。MCP server を使うと、CLI に組み込まれた機能を超えて、Copilot にツールやサービスを提供できます。

このレッスンでは、次の内容を学習します。

- Model Context Protocol (MCP) と Copilot CLI での使い方を理解する。
- Playwright MCP server がまだ利用できない場合に追加する。
- エージェントにブラウザーを操作してもらい、フィルタリング機能を確認する。

## シナリオ

unit test とエンドツーエンド テストは重要ですが、UI の変更を検証するには実際に操作する必要があります。Copilot がユーザーと同じように Web サイトを使えるようにして、変更を行う際の自動化と信頼性を高めます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部のツールやサービスとやり取りするための方法を提供します。MCP によって、エージェントは最新情報にアクセスし、代わりに操作を実行できます。

ツールとリソースは、AI エージェントと外部サービスの橋渡しをする MCP server を通じて利用します。各 MCP server は、エージェントが利用できるツールとリソースを提供します。

よく使われる MCP server の例を紹介します。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、プルリクエストを管理する API にアクセスできます。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ったブラウザー自動化機能を提供します。

ほかにも多くの MCP server があります。GitHub の [MCP registry][mcp-registry] でエコシステムの検索やコントリビューションができます。

> [!CAUTION]
> MCP server もプロジェクトのほかの依存関係と同じように扱ってください。利用前にソース コードを確認し、公開元を検証して、セキュリティ上の影響を考慮します。

## Playwright MCP server を追加する

Playwright MCP server がまだ利用できない場合は追加し、Copilot がユーザーと同じように Web サイトを操作できるようにします。

> [!NOTE]
> Copilot CLI に Playwright MCP がすでに設定されている場合は、このセットアップを省略して次のセクションに進みます。

1. Codespace に戻ります。
2. Copilot CLI で次のコマンドを入力し、MCP server の追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` と入力し、<kbd>Tab</kbd> を押します。
4. <kbd>Enter</kbd> を押して server の種類を **STDIO** にし、<kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次のコマンドを入力します。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して MCP server を保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを閉じます。

## Playwright で機能を確認するよう Copilot に依頼する

Copilot に利用可能な Playwright MCP server を使ってもらい、先ほど手動で確認した機能をテストします。

1. Playwright MCP server を使って機能を検証するよう、次のプロンプトを送信します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、自分で MCP server を選べるため、明示的に指示する必要はありません。ただし、利用する server がわかっている場合は、指定すると一貫性が高まり、トークンを節約できることがあります。

2. Copilot がブラウザーで機能を確認するために実行している手順を見ます。
3. レポートを読み、すべてが想定どおりに動作するかを確認します。

Copilot はサーバーを起動し、Playwright でサイトを操作してからサーバーを停止し、結果をレポートします。

## まとめと次のステップ

Copilot CLI から実際のブラウザーで機能を調べるために、Playwright MCP server を使いました。次のことを行いました。

- Model Context Protocol (MCP) と Copilot CLI での使い方を学んだ。
- 必要に応じて Playwright MCP server を追加した。
- エージェントにブラウザーを操作してもらい、フィルタリング機能を調べた。

次は、スキルとブラウザー ツールを組み合わせる [QA カスタムエージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP server を追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
