---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown ファイルでエージェントを定義し、対象を絞った指示、ベスト プラクティス、コーディング パターン、分野固有の知識を Copilot に提供できます。チームは専門知識を再利用可能なエージェントにまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディング プラクティスに従うセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントなどです。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには少なくとも `name` と `description` を持つ YAML front matter があり、その後にエージェントの動作、専門知識、指示を定義する Markdown プロンプトが続きます。

### カスタムエージェントとエージェント スキルの違い

カスタムエージェントと[エージェント スキル][agent-skills-concept]には、役割の重なる部分があります。どちらも主に Markdown ファイルで定義し、AI に操作方法を伝えます。簡潔に言えば、**カスタムエージェントは作業者、スキルはツール**です。

カスタムエージェントには独自のコンテキスト ウィンドウがあり、作業を進めるためにスキルやほかのエージェントを調整できます。このラボでは、アクセシビリティ向けのカスタムエージェントがガイドラインに沿ってサイトを確認、更新します。その作業で、プルリクエスト ワークフロー用のスキルや、テストを実行、管理するスキルを呼び出すこともできます。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AI のほかの使い方と同様に、環境やシナリオに合わせてテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、カスタムエージェントを使って次のことを学びます。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングのプラットフォームを利用できるようにしたいと考えています。最近のユーザー フィードバックから、現在のダークテーマはテキストと背景色のコントラストが不十分で、読みにくいという声が寄せられました。このアクセシビリティの課題に対応するため、デザイン チームはオン / オフを切り替えられるハイ コントラスト モードの実装を依頼しました。

アクセシビリティは重要なため、カスタムエージェントを使って、できるだけ早く機能を作成します。

## アクセシビリティ向けのカスタムエージェントを確認する

アクセシビリティ向けのカスタムエージェントはすでに作成されています。Copilot をどのように導くのか、その内容を確認しましょう。

Codespace に戻り、アクセシビリティ向けカスタムエージェントのファイルを開きます。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドがある YAML front matter を確認します。

> [!CAUTION]
> カスタムエージェントでは、`name` と `description` を含む front matter が必要です。

3. 続くセクションを確認します。次の内容が説明されています。
   - アクセシビリティに配慮した Web サイトのコードを生成する際の主な責任。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## Copilot Chat でカスタムエージェントを使う

VS Code では、`.github/agents` に定義されたすべてのカスタムエージェントが、Copilot Chat ビュー下部のエージェント選択欄に表示されます。カスタムエージェントを選ぶと、その指示とツールに沿ったチャット セッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を開始してください。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で案内します。

1. まだ **Agent** が選択されていない場合は、Chat ビューのエージェント選択欄から **Agent** を選びます。

   ![Chat ビューのエージェント選択欄を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. Chat ビューの下部にあるエージェント選択欄を開きます。既定では、現在のエージェントとして **default** が表示されます。
3. 利用できるエージェント一覧から **Accessibility agent** を選びます。
4. アクセシビリティ エージェントに次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案して、プロジェクト ファイルに適用します。各編集はファイル パスと差分とともにチャット内に表示されます。
6. 編集が反映されると、**Files changed** の表示が更新され、エージェントが変更したファイルを確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilot はリポジトリに実際の変更を加え、Astro コンポーネント、CSS、関連するテストなどを編集します。

次の演習では、この作業の進行を確認し、必要に応じて指示します。

## まとめと次のステップ

この演習では、専門的なタスクや分野に対応する GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。チームの専門知識や標準を再利用可能なエージェントにまとめ、Copilot の作業を導くことができます。

次のことを確認しました。

- カスタムエージェントの定義方法。
- Copilot Chat のエージェント モードでカスタムエージェントを使う方法。

次は、[エージェントの作業を監視して指示し][next-lesson]、変更を確認しながら同じセッションにライト モードの切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前の演習: Playwright MCP server で機能をテストする][previous-lesson] | [次の演習: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
