---
title: "レッスン 1 - GitHub Copilot app のインストール"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイック チャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使うデスクトップ アプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI pipeline をすぐに利用できます。すべての作業を自分で行うのではなく、それぞれ独立した workspace で複数のエージェントに並行して作業を依頼し、繰り返しのタスクを自動化するワークフロー向けに設計されています。Node.js をインストールし、プロジェクトのコピーも準備できたので、次はアプリをインストールしてリポジトリに接続します。

このレッスンでは、次の内容を学習します。

- GitHub Copilot app をインストールしてサインインする。
- GitHub リポジトリからプロジェクトをアプリに追加する。
- テンプレートに含まれるバックログを確認して、workspace に慣れる。
- クイック チャットを試してアプリについて質問する。

## シナリオ

チームでは、増え続けるバックログに対応するため、AI エージェントを導入しています。Copilot app では、Issue の選択、エージェントの実行、変更のレビュー、プルリクエストのマージを 1 か所から行えます。このレッスンでは、インストールしてプロジェクトに接続し、会話を始める方法を確認します。

> [!NOTE]
> Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) の対象プランが必要です。Copilot Business または Copilot Enterprise を使う場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして設定する

GitHub Copilot app を利用するには、まずアプリをインストールします。Windows、macOS、Linux 向けのバージョンがあります。アプリをインストールして認証し、Tailspin Toys リポジトリを追加します。

1. ブラウザーで [GitHub Copilot app のランディング ページ][download-app]を開きます。
2. 使用するプラットフォーム向けのアプリをダウンロードし、ページに記載された手順に従ってインストールします。
3. インストールが完了したらアプリを開きます。
4. **Sign in to GitHub** を選び、プロンプトに従って GitHub.com または GHE.com のアカウントでサインインします。データ レジデンシーを使用する GitHub Enterprise Cloud の場合は **GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使う場合は、まずクラウド アカウントでオンボーディングを完了します。次に **Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に記載されているように、プロンプトに従ってブラウザーでアプリを承認します。

5. オンボーディングでリポジトリを選択する場合は、テンプレートから作成した Tailspin Toys リポジトリを選びます。リポジトリの選択をスキップして、オンボーディングの後に追加することもできます。
6. テーマを選ぶ画面が表示されたらテーマを選択し、オンボーディングを完了します。
7. サイドバーの **Sessions** の下にリポジトリがあるか確認します。すでに一覧に表示されている場合は、もう一度追加する必要はありません。
8. まだ接続されていない場合は、**Sessions** の横にある **+** を選んで新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた owner 名とリポジトリ名を指定します。
9. リポジトリがサイドバーに表示されることを確認します。ここで使用するレイアウトでは、`tailspin-toys` のようなリポジトリ フォルダーが **Sessions** の下にまとめられ、その下に個々のセッションが表示されます。

## Workspace の構成を確認する

プロジェクトに接続したら、アプリの使い方を確認します。サイドバーには、いくつかの領域があります。

- **New** - Copilot との新しいチャット セッションを開始します。
- **Pull requests** - アプリの GitHub ネイティブ統合でプルリクエストを表示します。アプリを離れずに一覧表示、絞り込み、CI の状態確認、レビューができます。
- **Issues** - GitHub Issue を表示します。一覧表示や絞り込みを行い、Issue からセッションを始められます。
- **Automations** - スケジュールまたはオンデマンドで実行する、保存済みのエージェント タスクです。todo list の管理、定期的なプロジェクト保守、その他の面倒な作業を任せられます。まとめで次のステップとして紹介しますが、別のワークショップ演習ではありません。
- **Customize** - MCP server、plugin、skill などを追加して Copilot app の機能を拡張します。Playwright MCP の設定に使います。
- **Chats** - 独自のブランチや workspace を必要としない、質問やブレインストーミング向けの軽い会話です。最初のチャットを開始すると表示されます。表示されない場合は **Sessions** の横にある **+** を選び、最初のチャットを開始します。
- **Sessions** - リポジトリ フォルダーとエージェント セッションをまとめます。`tailspin-toys` などのリポジトリ名を選ぶとリポジトリ ビューが開き、その下のセッションを選ぶと会話に戻ります。各セッションは独立した workspace で実行されるため、変更が競合することなく複数のセッションを同時に実行できます。星評価を追加する演習で最初のセッションを開始します。

ワークショップを進めながら、workspace の各領域を確認します。

> [!TIP]
> 迷ったときは Copilot に質問してください。操作方法がわからない場合や、何かが可能か知りたい場合に案内してくれます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどなく、Tailspin Toys も例外ではありません。テンプレートからリポジトリを作成したときに用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** の下にある Tailspin Toys のリポジトリ フォルダーを選択します。配下にある個別のセッションではありません。次に、リポジトリの上部ナビゲーションから **Issues** を選択します。
2. Issue 番号を想定せず、次のタイトルで探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選択して詳細を読みます。各 Issue はエージェント セッションを始める入口でもあります。小さな変更を完了した後、フィルタリングの Issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧は自動的に絞り込まれ、Copilot app に追加したリポジトリの項目だけが表示されます。ほかのリポジトリの作業項目を見るには、そのリポジトリをアプリに追加してください。

## クイック チャットを試す

アプリに慣れるには、アプリ自体について質問するとよいでしょう。**quick chat** はその用途に適しています。クイック チャットではブランチや worktree を作らずに質問やブレインストーミングができます。そのため、セッションを必要としない簡単な質問に向いています。

1. サイドバーの **Chats** の横にある **+** を選択し、新しいチャットを開きます。**Chats** がまだ表示されない場合は、**Sessions** の横にある **+** を選んで最初のチャットを開始すると、**Chats** が表示されます。
2. アプリのセッションの仕組みを質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションが独立した Git worktree で実行されるため、変更が競合せず複数のエージェントを並行して実行できることがわかります。いつでも会話を続けたり、新しいチャットを開始したりできます。

## まとめと次のステップ

GitHub Copilot app をインストールしてプロジェクトに接続し、workspace を確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする。
- GitHub リポジトリからプロジェクトを追加する。
- workspace に慣れ、**Issues** で用意されたバックログを見つける。
- クイック チャットで簡単な質問をする。

次は[最初のエージェント セッションを開始][next-lesson]し、ゲーム カードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app のエージェント セッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
