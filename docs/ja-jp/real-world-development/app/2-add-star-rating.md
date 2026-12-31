---
title: "レッスン 2 - 星評価の追加: 小さな成果"
description: "GitHub Copilot app で最初のエージェント セッションを開始し、ゲーム カードに小さな変更を加えて、最初のプルリクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認してクイック チャットを試しました。次は**エージェント セッション**を開始し、プロジェクトに最初の変更を加えます。変更の範囲は小さくします。ゲームのデータには星評価がすでにありますが、ホーム ページのゲーム カードには表示されていません。エージェントに評価を表示してもらい、変更をレビューして、最初のプルリクエストとしてマージします。

このレッスンでは、次の内容を学習します。

- エージェント セッションを開始し、セッションの構成を理解する。
- プロジェクトに小さく対象を絞った変更を加えるようエージェントに依頼する。
- workspace の差分ビューで変更をレビューする。
- アプリをローカルで実行して、ブラウザーで変更を確認する。
- 最初のプルリクエストを作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。一方、ホーム ページのゲーム カードには、タイトル、カテゴリ、発行者、説明だけが表示されています。最初のセッションでは、各カードに既存の評価を表示してもらいます。小さく独立した変更なので、最初の作業に適しています。

## セッションの構成

**セッション**は、独自の分離された workspace で動作するエージェントとの会話です。各セッションには**専用の Git worktree とブランチ**が割り当てられます。そのため、あるセッションで機能を追加し、別のセッションでバグを修正するなど、変更を競合させずに複数のセッションを並行して実行できます。セッションはリポジトリごとにグループ化されてサイドバーに表示されます。選択すると切り替えられます。

セッションでは、エージェントとの**会話**、ファイルを調査して編集するときのエージェントの**ツール アクティビティ**、差分を含む**変更済みファイル**一覧の 3 つが表示されます。

## セッションを開始して変更を依頼する

新しいセッションを開始し、プロジェクトを調査して機能を実装します。[アプリのセットアップ][prior-lesson]で GitHub リポジトリからプロジェクトを追加しました。そのリポジトリ向けのセッションを作成して変更を依頼します。

1. GitHub Copilot app に戻るか、アプリを開きます。
2. サイドバーの上部にある **+** を選択してセッションを開始します。
3. リポジトリに `tailspin-toys` を選択します。
4. プロンプト ボックスの下で **new working tree** と **Interactive** モードを選び、次のプロンプトを送信します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

5. <kbd>Enter</kbd> を押して、プロンプトを Copilot に送信します。

Copilot app は最初にプロジェクトの分離されたコピーである新しい worktree を作成します。次にプロジェクトを調べ、新機能に必要なファイルを見つけてコードを作成します。Copilot app を使って新しい機能を追加できました。

## 差分をレビューする

小さな変更でも、AI が生成した内容はすべてマージ前にレビューします。Copilot app 内で変更を確認しましょう。

1. アプリの右上隅にある **Toggle review panel** を選択します。開いたパネルで **Changes** を選び、変更されたファイルと差分を確認します。

   ![Create PR の右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲームの詳細表示に使用される中心的なファイル `GameCard.astro` にコードが追加されていることを確認します。評価があれば表示し、`starRating` が `null` の場合は "No rating yet" と表示する、次のような小さなブロックが追加されているはずです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot を含む生成 AI ツールは確率的に動作するため、コードは上記と異なる場合があります。ただし、おおむね似た内容になるはずです。

## 変更を確認する

ブラウザーを開く前に、エージェントが自動実行したチェックの結果をレビューします。数値の `starRating` と `null` の場合の代替表示がテストされていることを確認します。前提条件が不足していたり、チェックがスキップされたりした場合は成功ではありません。インストールを求められた場合は、内容を確認してから承認してください。

コードを読むだけで動作すると判断せず、Copilot に Web サイトを起動してもらい、更新された UI を確認します。アプリを起動し、ブラウザー キャンバスで開いてもらいます。

> [!TIP]
> Canvas は Copilot app 内にあるインタラクティブなウィジェットです。少し後のレッスンではカスタム Canvas を確認して作成しますが、ここでは組み込みのブラウザー Canvas を使います。

1. 次のプロンプトで、アプリを起動してブラウザー Canvas に表示するよう Copilot に依頼します。

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. しばらくするとアプリが起動し、Copilot app 内にブラウザー ウィンドウが開きます。
3. 評価のあるゲーム カードに 5 段階の評価が表示されることを確認します。
4. 確認が終わったら、次のプロンプトでこのセッションが起動した開発サーバーを停止します。

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## 最初のプルリクエストを作成してマージする

機能を作成できました。次は、新しいコードを既存のコードベースにマージするプルリクエスト (PR) を作成します。

1. 右上隅の **Create PR** を選択します。
2. 求められた場合は **Sign in with your browser** を選び、画面の指示に従って認証します。
3. リポジトリ ポリシーで PR 作成前に関連する Issue が必要だと Copilot が説明した場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. チャットのすぐ上にある **PR** バブルを選択し、レビューペインでプルリクエストを開きます。ここで必要に応じて PR をレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 新しいダイアログで **Merge pull request** を選択してマージします。

## まとめと次のステップ

GitHub Copilot app を使って最初の変更をリリースしました。具体的には、次のことを行いました。

- エージェント セッションを開始して、セッションの構成を学んだ。
- ゲーム カードに小さく対象を絞った変更を加えるよう依頼した。
- workspace の差分ビューで変更をレビューした。
- アプリをローカルで実行して、ブラウザーで星評価を確認した。
- PR 1 を開き、チェックをレビューして、明示的にマージした。

次は、[フィルタリングの Issue から始め、Plan モードと Autopilot モードを使って][next-lesson]、より大きな機能を作成します。

## リソース

- [GitHub Copilot app でのエージェント セッションの操作][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして設定する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
