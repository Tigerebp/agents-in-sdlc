---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown file でエージェントを定義し、対象を絞った指示、ベスト プラクティス、コーディング パターン、分野固有の知識を提供します。チームは専門知識を再利用可能なエージェントにまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ エージェント、安全なコーディングを確認するセキュリティ エージェント、一貫したテスト パターンを保つテスト エージェントなどです。

カスタムエージェントは、プロジェクトの `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown file で定義します。各 file には `name` と `description` を含む YAML front matter があり、続いてエージェントの動作、専門知識、指示を記載した Markdown prompt があります。

### カスタムエージェントとエージェント スキルの違い

カスタムエージェントと[エージェント スキル][agent-skills-concept]には重なる部分があります。どちらも主に Markdown file で定義され、AI に作業方法を伝えます。簡単に区別すると、**カスタムエージェントは作業者、スキルはツール**です。

カスタムエージェントには独自のコンテキスト ウィンドウがあり、スキルやほかのエージェントを調整できます。このラボでは、アクセシビリティ向けカスタムエージェントがガイドラインに沿ってサイトをレビュー、更新します。その作業で、プルリクエスト ワークフローやテストの実行、管理に関するスキルを呼び出すこともできます。

> [!NOTE]
> カスタムエージェントを作成する唯一の正解はありません。AI のほかの使い方と同様に、環境とシナリオに合わせてテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、カスタムエージェントを使って次のことを学びます。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスクの割り当て方。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディング プラットフォームを利用できるようにしたいと考えています。最近のフィードバックでは、現在のダークテーマはテキストと背景色のコントラストが不足し、読みにくいという声がありました。デザイン チームは、オン / オフを切り替えられるハイ コントラスト モードを求めています。

アクセシビリティは重要なため、カスタムエージェントを使ってできるだけ早く機能を作成します。

## アクセシビリティ向けカスタムエージェントを確認する

アクセシビリティ向けカスタムエージェントはすでに作成されています。Copilot の作業をどのように導くのか確認します。

Codespace に戻り、アクセシビリティ向けのカスタムエージェント file を開きます。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML front matter を確認します。

> [!CAUTION]
> `name` と `description` を含む front matter はカスタムエージェントに必須です。

3. 続くセクションを確認します。
   - アクセシビリティに配慮したサイトのコードを生成する際の主な責任。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## Issue を作成して割り当てる

Mission control は環境内のエージェントを管理する中心的な場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加の指示を送れます。まず、ハイ コントラスト モードの作成を Copilot に割り当てます。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue ダイアログを開きます。
4. **Blank issue** を選びます。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create** を選択します。
8. 右側で **Assign to Copilot** を選び、割り当てダイアログを開きます。
9. 一覧から **Accessibility agent** を選択します。

   ![カスタムエージェントとして Accessibility が強調表示された cloud agent の割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

この演習では、特定のタスクや分野に対応した GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。チームの専門知識や標準を再利用可能なエージェントにまとめられます。

次の内容を確認しました。

- カスタムエージェントの定義方法。
- カスタムエージェントにタスクを割り当てる方法。

Copilot がハイ コントラスト モードを実装している間に、次は mission control から[エージェント セッションを監視して指示します][next-lesson]。

## リソース

- [カスタムエージェントについて][custom-agents]
- [organization でカスタムエージェントを利用する準備][org-custom-agents]
- [enterprise でカスタムエージェントを利用する準備][enterprise-custom-agents]

---

| [← 前の演習: GitHub Copilot cloud agent][previous-lesson] | [次の演習: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
