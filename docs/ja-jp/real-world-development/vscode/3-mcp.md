---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前の演習: エージェント モード][previous-lesson] · [次の演習: カスタムエージェント →][next-lesson]

エージェント モードでフィルタリング機能を構築しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認してください。自分でアプリを操作する代わりに **Playwright MCP server** を接続し、Copilot に実際のブラウザーで機能をテストしてもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次の内容を学習します。

- Model Context Protocol (MCP) と、MCP server が Copilot にツールを追加する仕組みを学ぶ。
- Playwright MCP server を workspace に追加する。
- Copilot にブラウザーからフィルタリング機能を手動テストしてもらう。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成する。

## Model Context Protocol (MCP) とは

エージェント モードは、エディターの外にある機能を利用するとさらに強力になります。Model Context Protocol (MCP) は、Copilot が外部のツールやサービスとやり取りするための標準です。

![コンテキスト、LLM、ツールを含む MCP server と VS Code 拡張機能がエージェント モードと連携する仕組みを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部のツールやサービスとやり取りできます。MCP によって、エージェントはリソースから最新情報にアクセスし、ツールでユーザーに代わって操作できます。

ツールやリソースには、AI エージェントと外部サービスの橋渡しをする MCP server を通じてアクセスします。MCP server は、既存の API や npm package などのローカル ツールといった外部ツールとの通信を管理します。各 server はエージェントがアクセスできるツールやリソースを提供します。

よく使われる MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリ管理 API を提供します。リポジトリの作成や更新、Issue とプルリクエストの管理などができます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。Web ページの表示、フォーム入力、ボタンの選択などができます。

ほかにもツールやリソースにアクセスできる MCP server があります。GitHub の [MCP registry](https://github.com/mcp) で検索し、エコシステムにコントリビュートできます。

> [!CAUTION]
> セキュリティの観点から、MCP server もプロジェクトのほかの依存関係と同じように扱ってください。利用前にソース コードを確認し、公開元を検証して、セキュリティ上の影響を考慮します。信頼できる MCP server のみを使用し、機密リソースや操作へのアクセス許可には注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` では、この VS Code workspace で利用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. 次のような `github` server がすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクト テンプレートに含まれているため、前の演習で Copilot が Issue のバックログを読めました。これは[リモート GitHub MCP server][remote-github-mcp-server]を使用します。ローカルにインストールするものはなく、VS Code は HTTP で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に 2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は Copilot が操作できるブラウザーを提供するため、機能のテストに適しています。

1. `.vscode/mcp.json` で、`github` と並べて `playwright` エントリを追加します。ファイルは次のようになります。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` server とは異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーを画面に表示せずに実行します。デスクトップがない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys はエンドツーエンド テストに Playwright を使うため、通常はブラウザーもインストールされています。Copilot がブラウザーの不足を報告した場合は、`npx playwright install chromium` を実行してから再試行するよう依頼してください。

## server を起動して信頼する

VS Code は必要に応じて MCP server を起動します。Copilot が server のツールを初めて必要としたときに、VS Code が起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に **Start** が表示されます。これを選択して server を起動し、設定が正しいことを確認します。
2. VS Code から server を信頼するか確認されたら、構成を確認し、server の起動を許可します。

手動で起動する手順は省略してもかまいません。その場合、次の手順で Copilot がツールを必要としたときに VS Code が server を起動し、信頼するか確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot に実際のブラウザーを操作させることができます。エージェントがページを開き、移動し、フィルターを適用して結果を読み取り、確認内容を要約します。会話を離れず、機能が想定どおりに動作するか素早く確認できます。

Playwright MCP server はスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を使います。つまり、エージェントは支援技術と同様に、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を調べます。機能確認を行いながら、アクセシビリティも簡易確認できます。

server を接続してアプリを起動したら、Copilot に次の手順でフィルタリングをテストするよう依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server からブラウザーを起動し、各手順を確認して結果を報告します。Issue に記載された受け入れ条件と照らして内容を確認します。問題がある場合は、プルリクエストを開く前に追加で質問するか、コードの修正を依頼します。

> [!NOTE]
> このテストには `http://localhost:4321` でアプリが動作している必要があります。開発サーバーを停止していた場合は、プロンプトを送る前に起動します。Playwright MCP server を初めて使うときは、ブラウザーのダウンロードが必要な場合があります。不足が報告されたら `npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したので、チームがレビューできるようにプルリクエスト (PR) を開きます。最初に `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルで Copilot の変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンで commit message を生成します。

   ![変更されたファイルが表示された Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してリポジトリにブランチを push します。

## プルリクエストを作成する

github.com や GitHub command-line interface (CLI) など、プルリクエストを作成する方法はいくつかあります。GitHub Copilot を使って PR を作成してもらいましょう。該当する Issue を検索し、PR に関連付けられます。

1. Copilot Chat パネルで **New Chat** を選択して新しいセッションを開始します。
2. GitHub ツールを使えるように、エージェント選択欄で **Agent** が選択されていることを確認します。
3. Copilot に PR を作成するよう依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報収集や操作の実行に必要なときは **Continue** を選択します。GitHub ツールを初めて使うとき、GitHub への認証を求められる場合があります。表示された手順に従います。
5. Copilot が Issue を検索して該当するものを見つけ、PR を作成することを確認します。
6. Copilot が生成したリンクを選択して PR を確認します。**まだマージしないでください**。

## まとめと次のステップ

おめでとうございます。この演習では、次のことを行いました。

- Model Context Protocol (MCP) と、MCP server が Copilot にツールを追加する仕組みを学んだ。
- Playwright MCP server を workspace に追加した。
- 機能をリリースする前に、ブラウザーで手動テストしてもらった。
- ブランチを公開し、フィルタリング機能のプルリクエストを作成した。

MCP server を使って機能を*テスト*しましたが、MCP は Copilot を拡張する方法の 1 つです。次は、アクセシビリティ レビューなど、対象を絞った作業を効率化する[カスタムエージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
