---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルタリング、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストは 1 つのブランチに保存されています。全体をレビューしてプルリクエストを開きましょう。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** に処理を任せます。

> [!NOTE]
> 通常は、機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質確認の作業全体を 1 つのセッションとブランチで進め、この PR にまとめました。

このレッスンでは、次の内容を学習します。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを理解する。
- 機能 PR 全体と検証の証拠を確認する。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認する。

## シナリオ

フィルタリングのワークフローでは、Copilot を使って機能を計画、実装、検証しました。Tailspin Toys では、マージの許可を開発者の管理下に置いたまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージするために残っている作業を自動化します。有効にすると、アプリのセッションがプルリクエストを読み取り、CI チェックの失敗の修正、レビュー コメントへの対応、必要に応じたリベースなど、マージを妨げている問題に対処します。GitHub が許可すると PR をマージします。バックグラウンドで動作し、アプリを再起動しても継続します。プルリクエストがマージされると自動的に無効になります。

これまでは自分で **Merge pull request** を選択していました。Agent Merge に処理を任せることもできますが、コード編集とマージには引き続き明示的な承認が必要です。マージ権限を与える前に、許可する操作と作業内容を確認してください。

## Agent Merge で PR を管理する

すべてのコードを作成してレビューしたら、Agent Merge に PR の処理を任せます。

1. エージェント選択欄で **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウンの項目を選んだだけでは開始されません。

Agent Merge の処理が開始され、次の作業を行います。

- タイトルと説明を付けてプルリクエストを作成する。
- Issue からセッションを始めた場合、説明の本文で関連する Issue を参照する。
- リベースを行うか、ターゲット ブランチとのマージ競合に対処する。
- CI の状態を確認し、すべてのチェックが成功することを確認する。
- 他の開発者や Copilot code review からフィードバックがないか PR を監視し、コメントを解決する変更を加える。
- 任意で、すべて成功した後に PR を自動マージする。

すべてのチェックが成功したら、Agent Merge に PR をマージしてもらいます。

5. マージ権限を与える前に、PR の差分と検証の証拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. エージェントにマージを明示的に依頼します。

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. 進行状況を確認し、報告された阻害要因を解消します。続行する前に PR の状態が **Merged** であることを確認します。マージ権限を有効にしたことやエージェントが動作中であることは、マージ完了の証明ではありません。

> [!IMPORTANT]
> Agent Merge はリポジトリの保護設定や権限不足を回避しません。続行する前に、それらの阻害要因を解消してください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストの処理など、開発プロセスの複数の作業を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを学んだ。
- 機能 PR 全体と検証の証拠を確認した。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認した。

次は[既存の Canvas を使い、トリアージ Canvas を作成します][next-lesson]。エージェントと一緒に、作業を確認、計画、視覚化する方法をさらに学びます。

## リソース

- [GitHub Copilot app で Issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
