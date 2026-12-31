---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加のリソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の開発ワークフロー全体を進めました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、用意されたフィルタリング Issue を見つけた。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージした。
- フィルタリングの Issue から始め、Plan モードで方法を決め、Autopilot モードで構築し、Interactive モードでレビューした。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、unit test、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを調べた。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーの証拠を確認した。
- フィルタリングの変更全体をレビューし、Agent Merge で PR のマージを許可した。
- コンテキスト、モデル、共有、クラウドへの任意の委任に使うスラッシュ コマンドを確認した。

## リリースした内容

このワークショップには、更新済みの `main` からそれぞれ作成する 2 つの PR があります。

1. **星評価**: 既存の `starRating` と、未評価であることを明示する表示をゲーム カードに追加する。
2. **フィルタリングと品質確認のワークフロー**: フィルタリング機能を実装し、指示を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルと関連テストを追加する。

フィルタリングの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめています。

## 検証方法

自動テスト、ブラウザーでの手動確認、MCP を介した Copilot のブラウザー操作という複数の方法でコードを確認しました。`quality-checks` スキルは unit test、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は、PR の前に要件とテスト カバレッジのレビューを結果と合わせて確認しました。

追加のテストは、実際に不足しているカバレッジを補う必要があります。追加テストが不要だとした QA の結果が正しい場合もあります。マージを許可する前にコードと証拠を確認し、変更後は関連する証拠を取り直してください。

## ベスト プラクティス

Copilot に渡すコンテキストとツールが、作業結果に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成して、MCP server を設定しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。指示は標準を設定し、スキルは繰り返し行うタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP server は外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った **モードとモデル**を選びます。構築前の検討には **Plan**、範囲を絞った変更を確認しながら進めるには **Interactive**、明確に定義されたタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同様に、コンテキストも重要です。何を、なぜ、どのように構築するかを明確に伝えると、結果が大きく変わります。

## さらに試す

中心となるワークフローは完了しました。次の CLI 機能も試してみてください。

- `/review` でコード レビュー エージェントに変更を分析してもらう。
- `/rubber-duck` で問題を整理し、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して調整する。
- `/worktree` で別タスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを渡す。

## 次のステップ

ツールを上達させるには、使い続けるのが一番です。本番コード、趣味のコード、長い間作ろうと思っていた小さなアプリなどで試してください。チームと学んだことを共有し、ほかの人からも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比べるには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
