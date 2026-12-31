---
title: "レッスン 3 - エージェント モード: Plan と Autopilot"
description: "Plan で方針を決め、Autopilot で Issue のフィルタリング機能を実装し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

まずは小さな機能をプロジェクトに追加しました。より大きな変更には、さらに慎重な手順が必要です。GitHub Copilot CLI は組織の既存の作業手順に合わせて使えるため、適切なものを適切な方法で構築できます。このレッスンから始まる一連の演習では、Issue から機能を作り、コードが正しく、期待どおりに動作することを確かめてから、プロジェクトにマージする一般的なエージェント主導の開発プロセスを進めます。

> [!NOTE]
> 機能開発の各レッスンでは、同じ会話とブランチを使い続けます。通常はファイルの種類ごとに別のブランチや PR を使いますが、ここでは中心となる概念に集中できるよう簡略化しています。

このレッスンでは、次の内容を学習します。

- GitHub Issue から Copilot の会話を始める。
- Plan モードで要件を定義する。
- Autopilot モードで機能を実装する。
- コードをレビューする。
- 転送したブラウザーで機能を手動検証する。

この機能開発を続けながら、リポジトリの指示を更新し、`quality-checks` スキルをカスタマイズし、MCP による検証を追加し、QA エージェントを作成して、機能 PR を開きます。

## シナリオ

Tailspin Toys のカタログは拡大しており、訪問者がカテゴリや発行者でゲームを絞り込めるようにする必要があります。バックログの Issue に機能の概要はありますが、カテゴリを組み合わせる方法など、実装前に合意しておくべき詳細があります。Plan モードで決定し、Autopilot には範囲を限定した実装を依頼します。

## 背景

AI コーディング エージェントを開発に導入しても、基本的な手順は変わりません。むしろ重要性が増します。多くの開発者は、次のような流れで作業します。

1. 実装内容を説明する Issue から始める。
2. 何を構築するか計画する。
3. コードを構築してレビューする。
4. テストを実行してコードを検証する。
5. 新機能を手動で検証する。
6. プルリクエスト (PR) を作成する。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージする。

> [!NOTE]
> チームや組織によって具体的な手順は異なりますが、多くの場合、上記の流れに近い形で作業します。

この標準的な方法に従うことで、AI が生成したコードが要件を満たし、手作業で書いたコードと同じ確認プロセスを通るようにします。

## 会話モード

**会話モード**は、エージェントがどの程度自律的に動作するかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> でモードを切り替えます。

- **Interactive**: エージェントが変更を提案し、次に進む前に確認を待ちます。
- **Plan**: エージェントが最初に計画を作成します。プロジェクト ファイルの編集はできません。
- **Autopilot**: エージェントが自律的にコードを書き、テストを実行し、タスクが完了するまで反復します。

まず Plan モードで計画を確認し、その後 Autopilot で実装します。

## Issue から始める

フィルタリング機能に取り組む前に、Codespace とターミナルの準備を確認します。

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルタリング用ブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの Issue を選びます。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトに `#7` (または同様の番号) が含まれていることを確認してください。`#` を使うと、GitHub の Issue やプルリクエスト (PR) をコンテキストに追加できます。

## フィルタリング機能を計画する

計画を立てることで、機能実装やタスクを Copilot に依頼する前に、採用する方法を決められます。複雑な作業では、まず時間をかけて計画することをお勧めします。Plan モードに切り替えて、計画を作成してもらいましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプトの下に **Plan** と表示されることを確認します。
2. 直前の手順で追加した Issue の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調べ、適切な実装方法を検討して計画を作成します。

3. フィルタリングの動作について質問された場合は、希望に合わせて答えます。決まった正解はありません。
4. 計画ができたら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 計画全体を確認します。
6. 決定と異なる部分があれば、修正を依頼します。

## Autopilot を承認する

計画を確認できたら、Autopilot モードで実装します。Copilot は完了したと判断するまで問題に取り組みます。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済みバージョンで同様の名前が付いた選択肢を選びます。
2. プロンプトの下に **Autopilot** と表示されることを確認します。
3. Copilot が計画に沿って反復し、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が始まる場合があります。まず計画をレビューしてください。依存関係の不足やポートの競合が報告された場合は、チェックが完了したと判断する前にセットアップの問題を解決します。

## 実装をレビューして確認する

生成されたコードは、ほかのコードと同様、マージ前にレビューする必要があります。コードを確認し、サイトを起動して動作も確かめます。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示に **Plan** や **Autopilot** がないことを確認します。
2. `/diff` を入力し、フィルタリングの実装とテストを確認します。
3. Issue と計画で合意した内容に照らして、結果を確認します。
4. コードをレビューしたら <kbd>Esc</kbd> を押して差分表示を終了します。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に修正を依頼します。

## 新機能を試す

コードは問題なさそうです。実際に動作するでしょうか。以前と同様にアプリを起動し、Codespaces の転送ポートからサイトを開きます。

1. Copilot にアプリを起動するよう依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が使用可能になったら、**Open in Browser** を選択します。
3. カテゴリによる絞り込み、発行者による絞り込み、計画で合意した組み合わせを試します。
4. リセットと該当結果がない場合の動作が、Issue と合意内容に一致していることを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーを停止するよう依頼します。

## まとめと次のステップ

異なる会話モードを使って機能を構築し、レビューしました。このレッスンでは、次のことを行いました。

- GitHub Issue から Copilot の会話を始めた。
- Plan モードで要件を定義した。
- Autopilot モードで機能を実装した。
- コードをレビューした。
- 転送したブラウザーで機能を手動検証した。

次は、コード生成が文書化されたプラクティスに従うよう、[カスタム指示を使います][next-lesson]。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
