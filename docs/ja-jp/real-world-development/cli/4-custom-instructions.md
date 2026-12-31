---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使って作業するときは、コンテキストが重要です。タスクを特定の方法で進めたい場合は、その指針を Copilot が参照できるようにします。[Instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も説明できます。フィルタリングを実装したので、Copilot が使った指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次の内容を学習します。

- リポジトリの指示とパス単位の instruction file がエージェントに適用される仕組みを確認する。
- コーディング標準が守られるように instruction file を更新する。
- instruction file がコードに与える影響を確認する。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` のエクスポートされた関数には、用途、パラメーター、戻り値を説明する TSDoc/JSDoc を記述する。該当する場合は、注入される `db` 引数についても記述する。
- 再利用可能な Astro コンポーネントでは `Props` の契約を説明し、関連コードを変更したときはコメントを最新の状態に保つ。
- 既存のフォーマットと lint のガイダンスを維持する。

Instruction file を使って、これらのプラクティスに沿ってタスクを実行するための情報を Copilot に渡します。

## Instruction file

Custom instruction を使うと、コンテキストや設定を Copilot に渡し、コーディング スタイルと要件を理解させられます。これにより、より関連性の高い提案やコード スニペットを得られます。好みのコーディング規約やライブラリを指定し、コメントの例を示すこともできます。instruction はリポジトリ全体向けにも、特定のタスクやファイルの種類向けにも作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。Copilot への多くのリクエストに関係する、プロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルの種類、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の instruction 形式とそのサポート状況は、環境によって異なります。形式を利用する前に[カスタム指示のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示を確認する

スターター プロジェクトには、すでに複数の instruction file が含まれています。変更を加える前に、内容を確認しましょう。

1. Codespace に戻ります。
2. ターミナルではなく Codespaces エディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの説明とコーディングに関するガイダンスを確認します。この指示は、このリポジトリにおける Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro、Drizzle のデータ レイヤー、テストなどに関する指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、指示を適用するファイルを決める glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file や既存のプロジェクト ファイルへのリンクを確認します。これにより、指示を再利用しやすい小さな単位に分け、Copilot が参考にする例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存ファイルはよい出発点ですが、まだ不足があります。`copilot-instructions.md` を変更し、新しい TypeScript に TSDoc コメントを追加するようにします。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示を保存した後、フィルタリングの会話を終了して再開します。会話のコンテキストを保持したまま、新しいガイダンスを読み込めます。

1. フィルタリングの会話が開いている場合は `/exit` を入力して閉じます。Copilot CLI は会話を自動保存します。
2. リポジトリ ルートで `game-filters-cli` ブランチにいることを確認し、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められたらフィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新した指示を適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。追加された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを得る仕組みを確認し、新しい標準を機能に適用しました。次のことを行いました。

- リポジトリの指示とパス単位の instruction file がエージェントに適用される仕組みを確認した。
- コーディング標準が守られるように instruction file を更新した。
- instruction file がコードに与える影響を確認した。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行できるようにします。

## リソース

- [GitHub Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム指示をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
