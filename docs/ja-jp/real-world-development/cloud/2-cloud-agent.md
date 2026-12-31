---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前の演習: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残った機能依頼など、課題はさまざまです。GitHub Copilot の cloud agent は、コード更新や機能追加などの作業を自律的に実行できます。完了すると、人間の開発者がレビューできるドラフト PR を作成します。手間のかかる作業を委任して開発を加速し、開発者がより大きな課題に集中できます。

この演習では Copilot cloud agent を使って、次のことを行います。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する方法を確認する。
- Issue の範囲を明確にする重要性を学ぶ。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した請負業者は、ドキュメントを適切に整備していません。実際にはドキュメントがほとんどありません。まず、アプリケーション内のエクスポートされた関数すべてに TSDoc の doc comment を追加します。

また、デザイン チームはゲームを探しやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示して、ユーザーがさらに閲覧できるようにします。最初は、UX の受け入れテストに使える基本的な実装でかまいません。これは現在のブロッカーではありませんが、優先度がさらに高い Issue もあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に非同期で作業させると、開発者は別の作業に集中し、後から Copilot の変更をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行します。たとえば、[GitHub Issue を Copilot に割り当てる][cloud-agent-start]方法があります。割り当てると、Copilot は進行状況を記録するドラフト プルリクエストを作成し、環境を準備してタスクに取り組みます。実行中でも完了後でも、Copilot のセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、プルリクエストであなたに通知します。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳細を掘り下げると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペア プログラマーとして段階的に取り組み、学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot の作業を導く方法を確認しました。すでにカスタム指示の演習を完了している場合は `.github/copilot-instructions.md` の動作を見ています。未実施の場合は、今のうちに確認しましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれている指示ファイルを読み取り専用で確認し、後でその影響を見つけられるようにします。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクション、特に TypeScript 規約と TSDoc doc comment の要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` front matter に注目します。この指示が `**/*.test.ts` ファイルに適用されます。

次の演習で `Code lacks documentation` Issue を cloud agent に割り当てます。作成されるプルリクエストで、これらの指示ファイルから TSDoc doc comment、TypeScript 規約、コメント ヘッダーが適用されているか確認してください。後の演習でプルリクエストをレビューするときにも触れます。

## Copilot cloud agent 用の開発環境を設定する

誰がコードを作る場合でも、通常は適切な状態で作業を始めるため、特定の環境やセットアップ スクリプトが必要です。同様に、Copilot にタスクを割り当てる場合も、ソフトウェア エンジニアと同じような手順で作業するため、環境を設定します。

Cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業開始前に必要な開発ツールと依存関係をインストールできます。このラボでは、学習を進めやすくするために事前設定済みです。単一の Astro app に必要な Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、移行と seed が済んだ SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできるようにする
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # この手順に必要な最小限の権限を設定する。Copilot の操作には別の token が付与される。
    permissions:
      # 依存関係のインストールなど、セットアップでリポジトリを clone する場合は contents: read が必要。clone しない場合は、セットアップ完了後に Copilot が自動で行う。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ - Node.js (現在、app 全体が Astro + Drizzle/libSQL)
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

      # ローカル SQLite データベースを移行して seed を実行し、build と test 用のデータを用意する。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub workflow と同じですが、いくつかのポイントがあります。

- `copilot-setup-steps` という単一の job を含みます。この job は、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを設定しているため、Copilot の作業を待たずにリポジトリの **Actions** タブから手動で workflow を実行できます。セットアップをテストするのに便利です。

## ドキュメントを追加する

ドキュメントの重要性は誰もが理解していますが、情報が古かったり、ドキュメントが不足したりしているプロジェクトは少なくありません。このような技術的負債は後回しにされやすく、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成を得意とするため、cloud agent に割り当てるのに適した Issue です。Copilot はバックグラウンドで必要なドキュメントを作成し、後の演習で結果をレビューできます。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選んで新しい Issue ダイアログを開きます。
4. **Blank issue** を選びます。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選び、割り当てダイアログを開きます。
9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo list を作成したことを確認します。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで数分かかる場合があります。Copilot は環境を準備し (前述の workflow を実行します)、プロジェクトを分析して、問題を解決する方法を決めています。

13. todo list を確認し、実行するタスクを確かめます。
14. プルリクエストのタイムラインを下へスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されていない場合は、ウィンドウを再読み込みしてください。

16. ライブ セッションをスクロールし、Copilot がどのように問題を解決しているかを確認します。コードを調べて状態を理解し、計画を考えて判断し、コードを作成する様子を見られます。

この作業には数分かかることがあります。Copilot cloud agent の主な目的の 1 つは、タスクを非同期で実行して、ほかの作業に集中できるようにすることです。この機能を活用し、もう 1 つタスクを割り当ててから、アプリケーションに機能を追加するコード作成に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チームのために関連ゲーム セクションを追加する作業中も、別のタスクに取り組めます。時間がかかる作業でなくても、その時間をほかの作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選んで新しい Issue ダイアログを開きます。
4. **Blank issue** を選びます。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次のテキストを入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選んで Issue を作成します。
8. 右側の **Assign to Copilot** を選び、割り当てダイアログを開きます。
9. **Assign** を選択します。

間もなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことがわかります。

![Copilot が目の絵文字を使って Issue に取り組んでいることを示す画面](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同様に動作するため、常に監視する必要はありません。完了後にレビューします。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent に Issue を割り当てると、非同期で作業できます。技術的負債への対応、新機能の作成、別のフレームワークへのコード移行などに利用できます。

この演習では、次の内容を確認しました。

- コード生成用の環境をカスタマイズする。
- 操作を安全に実行する方法を確認する。
- Issue の範囲を明確にする重要性を学ぶ。
- Issue を Copilot に割り当てる。

Copilot がバックグラウンドで作業している間に、カスタムエージェントを作成して使う方法を確認します。[Copilot cloud agent は MCP server も利用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム指示も使用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ workflow のベスト プラクティス][cloud-agent-best-practices]

| [次の演習: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
[cloud-agent-start]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
