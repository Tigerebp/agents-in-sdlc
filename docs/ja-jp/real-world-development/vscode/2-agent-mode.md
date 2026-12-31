---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

単純なアプリケーション変更でも、複数のファイルを更新し、テストを実行する必要があります。開発者は通常、必要なファイルを探して変更し、テストを実行し、デバッグし、見落としたファイルを見つけて再び更新します。作業は次々に続きます。

このような場面で Copilot Agent Mode が役立ちます。

Copilot Agent Mode は、IDE 内でより自律的に動作します。開発者と同様に、まずプロジェクト構造を調べ、必要なファイルを更新し、テストなどを実行し、問題が見つかった場合は自動的に修正します。Agent Mode でサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途向けです。Agent Mode は IDE 内で作業して素早くやり取りできる機能です。Cloud agent はチーム メンバーのように非同期で作業し、Issue とプルリクエストを通じて連携します。

この演習では、次のことを学習します。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定して、複数ファイルにまたがる変更を行う方法。
- GitHub Copilot Agent Mode が UI とデータ レイヤーをまたいで機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲーム一覧が大きくなったため、ユーザーがカテゴリと発行者で絞り込めるようにします。前の演習で publishers helper を追加しました。次は Copilot Agent Mode を使って残りのデータ レイヤー、UI、テストを仕上げます。

## Tailspin Toys の Web サイトを実行する

変更を始める前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者向けテーマのボードゲーム クラウドファンディング プラットフォームです。ゲーム一覧を表示し、ゲームの詳細を表示できます。単一の Astro app であり、ビルド時に静的 HTML を生成します。ページは Drizzle ORM を通じて front matter からローカル SQLite データベースを直接検索します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス helper は `src/lib/` に置き、対話機能には標準 DOM API を使う小規模な Astro `<script>` を使います。

### Web サイトを起動する

`npm run dev` タスクで単一の Astro 開発サーバーを起動できます。GitHub Codespace で次の手順を実行します。

1. 前の演習の後、`main` に戻っていることを確認します。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL を含むメッセージが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選んで閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された `http://localhost:4321` を選択します。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Web サーバーをホストする Codespace へのプライベート トンネルです。

### Web サイトを確認する

サイトを起動したら機能を確認します。主な機能は次のとおりです。

- **ホーム ページ**: タイトル、画像、説明が付いたボードゲーム一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行者、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。該当する手順で説明します。

Web サイトはすでに動作しますが、新しい機能を追加したいと考えています。最初にバックログを確認しましょう。テンプレートからプロジェクトを作成したときに Issue のバックログも作成されています。GitHub Copilot に内容を確認してもらいます。

1. Chat ビューのエージェント選択欄で **Agent** を選びます。Agent は複数ファイルにまたがる変更を計画、実装し、ターミナル コマンドやツールを実行できます。

   ![Chat ビューのエージェント選択欄を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用できるモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップの作成には Claude Sonnet 4.5 を使用し、体験を一定にするため手順に記載しています。LLM は確率的に動作するため、説明と異なる提案が生成される場合があります。これは正常で、想定される動作です。

> [!NOTE]
> Copilot は別の MCP コマンドを使用する場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを送って、バックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択してすべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーにとって有益な内容に基づいて、項目に優先順位を付けたことを確認してください。

## Instruction file を確認する

コードを生成する前に、Copilot の作業にコンテキストを与える instruction file を確認します。Web サイトの機能追加の進め方を説明している [user interface (UI)][ui-instructions] file を使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加に関するガイダンスを確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト可能性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle などのファイル種別に関する指示へのリンク。

> [!TIP]
> instruction file から、別の instruction file やプロジェクト内のファイルを参照できます。パスは instruction file からの相対パスです。こうすると指示を再利用しやすい小さな単位に分け、例やテンプレートを Copilot に示せます。

## フィルタリング機能を実装する

フィルタリングには、少なくとも 3 つの変更が必要です。

- データ レイヤー (`src/lib/`) にフィルタリングのロジックを追加または調整する。
- フィルタリングの動作をテストするテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースにマージする前にテストを実行し、成功を確認する必要もあります。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. 現在の Copilot の会話を続けるか、**New Chat** を選んで新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選び、指示ファイルを追加します。

   ![UI instruction file の選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント選択欄で **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択欄を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの該当 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関連するファイルを探します。データ レイヤーの helper、UI、テストを見つけてファイルを変更し、テストを実行します。

   ![Copilot がプロジェクト ファイルを調査するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、変更、テストの実行を行います。タスクの複雑さやコードベースによって数分かかる場合があります。作業中にエディターに **Keep** と **Undo** が表示されることがあります。Copilot の作業が終わると、すべての変更に対して **Keep** または **Undo** が表示されます。作業の途中で選択する必要はありません。

7. Copilot に求められたら **Continue** を選び、テストを実行します。

   ![Copilot Chat がテストを実行してよいか確認するダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理の途中で一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot はコードの生成とテストを繰り返し、タスクを完了してエラーを検出しなくなるまで作業します。

   ![Copilot Agent Mode の完了したチャット セッションを示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を確認します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使い、Tailspin Toys に新しい機能を追加しました。次のことを学びました。

- GitHub Copilot Agent Mode が UI とデータ レイヤーをまたいで機能を実装する方法。
- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定して、複数ファイルにまたがる変更を行う方法。
- コードベースにマージする前に、生成された変更とテストをレビューする方法。

次は、[Playwright MCP server で機能をテストし][next-lesson]、プルリクエストを作成します。

### 追加の演習 - ページネーションを実装する

ゲーム一覧が大きくなると、ページネーションが必要です。この演習で学んだことを使い、Copilot にページネーションを実装するよう依頼します。次の点を検討してください。

- 既存の instruction file を使うなど、現在のベスト プラクティスに従う。
- ユーザーがページ サイズを選べるようにするか、固定値にするかを決める。
- 希望する実装に必要なガイダンスをプロンプトに含める。
- GitHub Copilot にコンテキストを伝えて修正を依頼しながら反復する。これは Copilot と作業するときの通常の流れです。

## リソース

- [Copilot の Ask、Edit、Agent モード: それぞれの機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
