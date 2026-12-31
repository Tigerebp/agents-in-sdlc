---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルタリング、指示、スキルの更新、QA プロファイル、テストを確認してから PR を作成し、Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、すべて 1 つのブランチに保存されています。全体を確認してプルリクエストを開きましょう。星評価のプルリクエスト (PR) は自分でマージしましたが、今度は **Agent Merge** に処理を任せます。

> [!NOTE]
> 通常は、機能、指示、スキル、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質確認の作業を 1 つの会話とブランチで進め、1 つの PR にまとめています。

このレッスンでは、次の内容を学習します。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを理解する。
- 機能全体の変更と検証結果を確認する。
- フィルタリングの PR を作成する。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認する。

## シナリオ

フィルタリングの開発では、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys では、マージを許可する権限は開発者が保持したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プルリクエストをマージ可能な状態にするために残っている作業を自動化します。有効にすると、Copilot は CI チェックの失敗の修正、レビュー コメントへの対応、必要に応じたリベースなど、PR を妨げている問題に取り組みます。その後、リポジトリの設定で許可されていれば GitHub の自動マージを有効にします。

これまでは自分で **Merge pull request** を選択していました。Agent Merge に処理を任せる場合も、有効にする前に作業をレビューし、マージしてよい状態だと判断してください。

## Agent Merge で PR を処理する

コードがそろったので、全体をレビューして PR を作成し、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェント ダイアログを開きます。
3. 一覧から **Default** を選び、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` コマンドで Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションの状況を確認します。すべて成功すると、マージが実行されます。
7. Copilot から「PR #14 was squash-merged successfully.」のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージ キュー、リポジトリの設定、権限不足を回避しません。処理がブロックされた場合は理由を確認し、リポジトリで許可されている通常のレビュー済みマージを手動で完了します。

## まとめと次のステップ

コード生成、テストと検証、プルリクエストの処理など、開発プロセスの複数の手順を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学んだ。
- 機能全体の変更と検証結果を確認した。
- フィルタリングの PR を作成した。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認した。

次は、コンテキスト、モデル、共有、任意のクラウド委任に便利な [Copilot CLI のスラッシュ コマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
