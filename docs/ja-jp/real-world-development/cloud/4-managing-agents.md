---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の数回の演習で、ユーザー体験の改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

GitHub.com の[agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがあります。ここでは、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認し、実行内容を調べ、進行中のセッションに指示を追加できます。

このレッスンでは、次の内容を学習します。

- agents ページを使って cloud agent のタスクを監視する。
- 進行中のセッションに指示を送り、機能を追加する。

## シナリオ

エージェントにハイ コントラスト モードを依頼した後、チームはライト モードも追加したいと考えました。サイトのスタイルと切り替え機能を更新しているため、ハイ コントラストだけでなくライト モードも作成するよう、エージェントに追加で指示します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左側のペインにあるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。次の操作が表示されることがあります。
   - リポジトリのチェックアウト。
   - Copilot が作業する環境の作成。
   - MCP server のセットアップ。
   - 割り当てられたタスクの完了に向けた作業。

> [!NOTE]
> 表示される手順は、作業の状態や Copilot が選んだ方法によって異なります。

4. 右側に表示される PR ペインも確認します。PR と変更ファイルを参照し、進行状況を監視できます。

## Cloud agent に指示を追加する

実行中のタスクを確認できました。次に、ハイ コントラスト モードに取り組んでいる Copilot に、ライト モードも追加してもらいます。

1. ハイ コントラスト モードを追加しているセッションを選択します。Copilot が付けたタイトルや作業状況によって、表示内容は異なります。

   ![Mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まるまで数分待ちます。次のようなメッセージが表示されたら作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents ページで、実行中の cloud agent に指示するダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業に追加することを確認します。

## Copilot に作業を続けてもらう

前回と同様に、Copilot は更新されたタスクに取り組みます。送信時に進めていた手順が完了した後、新しい依頼を作業に加えます。

今回も数分かかるため、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視して指示する中心的な場所である agents ページを確認しました。この mission control では、進行中と完了済みのタスクを追跡し、作業内容を確認し、進行中のタスクの方向を調整できます。

このレッスンでは、次のことを行いました。

- mission control と agents ページを使って cloud agent のタスクを監視した。
- セッション途中で追加の機能を依頼した。

アクセシビリティ機能の作業が進んでいる間に、次は Copilot が作成した[プルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前の演習: カスタムエージェント][previous-lesson] | [次の演習: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
