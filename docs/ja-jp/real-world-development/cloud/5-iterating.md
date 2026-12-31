---
title: "演習 5 - GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前の演習: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験を改善して機能を追加する複数のタスクを GitHub Copilot に依頼しました。Copilot にコードのドキュメントを追加し、デザイン チームが反復して改善できる関連ゲーム機能を作成し、ハイ コントラストとライト モードの切り替えを含むアクセシビリティ機能を実装してもらいました。コード変更を確認し、必要に応じて Copilot にフィードバックを送り、チームにレビューを依頼する前に作業を改善しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って作業します。ここでは、チームのレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期で監視なしにタスクを実行するため、安全性を保つセキュリティ上の制約が設定されています。

- Copilot に付与される権限は、リポジトリの読み取りと、作業対象のブランチに限った書き込みのみです。
- Cloud agent は GitHub Actions 内で、作業用の一時的な環境を作成します。
- GitHub Actions workflow は、人間が承認するまで実行されません。
- [外部リソースへのアクセスは既定で制限][agent-firewall]されています。MCP server へのアクセスも含まれます。

## 生成されたドキュメントをレビューする

最初に、GitHub Copilot cloud agent がコードにドキュメントを追加したプルリクエスト (PR) を確認します。GitHub.com の通常の PR インターフェイスを使います。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。Copilot は既定で、外部 MCP server への呼び出しなど、外部リソースへのアクセスが制限されているため、これは想定どおりです。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プルリクエスト一覧を開きます。
3. **Add missing documentation**、または同様のタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだタスクを実行中の場合、プルリクエストのタイトルに **[WIP]** が含まれます。その場合は Copilot が作業を完了するまで待ちます。数分かかることがあるので、休憩したり、学んだことを振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選び、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc の doc comment など、更新されたコードを確認します。具体的な変更内容は異なる場合があります。

   TSDoc の doc comment、TypeScript 規約、コメント ヘッダーがあるか確認します。これらは演習 2 の冒頭で確認したカスタム指示ファイルに由来します。

6. 更新内容をレビューし、問題がなければ **Conversation** タブに戻って下へスクロールします。
7. 一部の workflow が承認待ちであることを示す表示を探します。
8. workflow が承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄で workflow の実行が開始されたことを確認します。単一の Astro app に対するプロジェクトのチェックがすべて成功するまで待ちます。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot と PR で作業するときは、変更を一方的に受け入れるだけではありません。チーム メンバーと同様に PR のコメントやコードのインライン コメントで Copilot にメンションできます。Copilot はコメントを読み、対応するための新しいセッションを開始します。結果は確率的であるため、依頼文を固定することはできません。次のような変更を依頼できます。

- 各コード ファイルの冒頭に、ファイルの役割を説明するコメント ヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. 上記の例、またはコードベースで見たいドキュメントについての別の提案を使い、PR にコメントを追加します。通常どおり **@copilot** にメンションしてください。
2. **View Session** を選び、Copilot の作業を確認します。更新のために新しいセッションが開始されます。
3. **Back to pull request** を選択して PR に戻れます。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しい commit が追加されます。
5. **Files changed** タブを選び、変更をレビューします。

納得できるまで反復できます。問題がなければ、ドラフト PR をレビュー可能な状態にして `main` ブランチにマージします。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page**、または同様のタイトルが付いた PR を選びます。
4. **Files changed** タブを開いて、生成されたコードをレビューします。
5. 更新内容を確認し、問題がなければ **Conversation** タブに戻って下へスクロールします。
6. workflow が承認待ちであることを示す表示を探します。
7. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄で workflow が開始されたことを確認します。単一の Astro app に対するプロジェクトのチェックが成功するまで待ちます。数分かかる場合があります。
9. **オプション:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) を `<branch-name>` に指定して、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を作成しました。Copilot cloud agent に更新を依頼して反復できます。たとえば表示する関連ゲームの数を調整したり、コメント ヘッダーや TSDoc doc comment を追加したりできます。関連ゲームの作業はカスタム指示を更新する**前**に依頼した点に注意してください。前と同じく、**Conversation** タブでコメントすると、Copilot が内容を読み、新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ向けカスタムエージェントを使って実装した機能をレビューします。この PR には、演習 3 で依頼したハイ コントラスト モードと、演習 4 で mission control から追加依頼したライト モードの両方が含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website**、または同様のタイトルが付いた PR を選びます。

> [!NOTE]
> Copilot がまだタスクを実行中の場合、プルリクエストのタイトルに **[WIP]** が含まれます。Copilot が作業を終えるまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - 表示モードを切り替える UI コンポーネント。
   - ユーザー設定を保存する local storage の利用。
   - ハイ コントラスト モードとライト モードの CSS またはスタイル変更。
   - アクセシビリティ属性 (ARIA label、キーボード ナビゲーションなど)。
   - モード切り替えを管理する JavaScript / TypeScript コード。

6. 更新内容をレビューし、問題がなければ **Conversation** タブに戻って下へスクロールします。
7. workflow が承認待ちであることを示す表示を探します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄で workflow が開始されたことを確認し、すべて成功するまで待ちます。数分かかる場合があります。
10. **オプション:** Codespace で PR ブランチに切り替え、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成したブランチ名を `<branch-name>` に指定して、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   その後、アプリケーションを起動し、ブラウザーでハイ コントラスト モードとライト モードを切り替えます。ページを再読み込みした後も設定が保持されることを確認します。

アクセシビリティ向けカスタムエージェントは、Copilot がアクセシビリティのベスト プラクティスに従って機能を実装するよう導きました。アクセシビリティに関する懸念や改善点がある場合は、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## オプションの演習 - 作業をさらに委任する

Cloud agent には、実際のバックログ項目を割り当てて別の作業に集中する方法が適しています。いくつか Issue を作成して Copilot に割り当て、使い方を身につけましょう。たとえば次のような内容です。

- ゲーム詳細ページに支援者向け問い合わせフォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンでは、次のことを行いました。

- **このリポジトリに含まれるカスタム指示ファイルを確認**し、後で cloud agent の出力にどのような影響があるかを確かめました。
- **Issue を Copilot cloud agent に割り当て**、環境を準備して計画し、非同期で実行する様子を確認しました。
- **アクセシビリティ向けカスタムエージェントを作成して使用**し、ハイ コントラストとライト モードの切り替えを追加しました。
- **Copilot agents ページを mission control として使用**し、作業中のアクセシビリティ セッションを監視して指示しました。
- **cloud agent のプルリクエストをレビューして反復**し、`@copilot` に変更を依頼して workflow を承認しました。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。関連するシナリオを別の環境で学ぶには、次のハーネスを確認してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェント モードと MCP 統合を体験します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、エージェント スキル、QA カスタムエージェント、Playwright MCP、Agent Merge、cloud agent に戻る任意の `/delegate` を使い、ターミナルからレビュー済みの変更を 2 つリリースします。

自分のリポジトリでも、次のアイデアを試してください。

- リファクタリングまたはテスト カバレッジの Issue を cloud agent に割り当てる。
- 別の分野向けにカスタムエージェントを作成する。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップ workflow のベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前の演習: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
