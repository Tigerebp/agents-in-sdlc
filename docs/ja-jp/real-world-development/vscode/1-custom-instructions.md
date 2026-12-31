---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前の演習: 前提条件][previous-lesson] · [次の演習: エージェント モード →][next-lesson]

生成 AI を使って作業するときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、その情報を参照できるようにします。Copilot とコンテキストを共有する方法はいくつかあります。重要なものの 1 つが [instruction file][instruction-files] です。コード生成の指針を提供します。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス単位の instruction file から、プロジェクトのコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる仕組みを確認する。
- *現在の*指示を使って、フィルタリング用データ スライスの最初の部分 (publishers helper) を生成する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。
- 同じプロンプトを再実行し、生成されたコードが新しい標準に沿うことを確認する。
- 指示の更新とフィルタリング用スライスを `main` に commit し、次の演習で Copilot が更新したガイダンスを利用できるようにする。

> [!CAUTION]
> 生成されたコードは、設定した標準から外れる場合があります。Copilot は非決定的です。この演習の目的は、指示を更新した後に動作の傾向がどう変わるか確認することであり、出力を 1 文字単位で一致させることではありません。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にします。
- ドキュメントは TSDoc の doc comment としてコード内に追加します。
- 各ファイルの冒頭に、ファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使って、これらのプラクティスに沿ってタスクを実行できるよう Copilot に情報を渡します。

### Custom instructions

Custom instruction を使うと、コンテキストや設定を Copilot に渡し、コーディング スタイルや要件を理解させられます。これにより、より関連性の高い提案やコード スニペットを得られます。好みのコーディング規約やライブラリを指定し、含めたいコメントの例を示すこともできます。instruction はリポジトリ全体向けにも、特定のファイルの種類向けにも作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。技術スタック、構築中のものの概要、ベスト プラクティスなど、多くのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語やファイルの種類 (TypeScript、Astro、UI コンポーネント、unit test など) 向けのガイドラインを提供します。

> [!NOTE]
> IDE では、instruction file は Copilot Chat のコード生成にのみ使用され、コード補完や next-edit suggestion には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの指示と、`applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準を使った instruction file][custom-instructions-support]にも対応しています。

### Instruction file を管理するベスト プラクティス

instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。サンプル プロジェクトの例は、代表的な方法を示しています。

- `copilot-instructions.md` には、構築中のもの、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルは、unit test、Astro コンポーネント、データ レイヤーなど、ファイルの種類や特定のタスクに関する詳細を記載するために使います。
- 自然言語で明確に説明し、コードの望ましい例と避けるべき例を示します。

instruction file に唯一の正解があるわけではなく、AI の使い方にも決まった方法はありません。試行錯誤しながらプロジェクトに合う方法を見つけます。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file を用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot は instruction file の生成にも役立ちます。surface ごとに方法が異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。現在の surface に該当するレッスンで説明します。
>
> テンプレートを探すには、instruction file、カスタムエージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトに含まれる instruction file を読み、現在の指示でコードを生成する前に内容を確認します。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明に加え、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** の各セクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスは、Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これはリポジトリ ルートからの glob で、たとえば `**/*.test.ts` に一致する TypeScript test file に適用されます。
5. このプロジェクトの unit test 作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、既存のプロジェクト ファイルへのリンクがあります。これにより、大きな instruction を小さな再利用可能なファイルに分け、生成時に参考にする例を示せます。ここにあるパスは、リポジトリ ルートではなく instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準がありますが、コード内ドキュメントはまだ要件に含まれていません。次に TSDoc の doc comment とファイル コメント ヘッダーのルールを追加します。

## 変更用のブランチを作成する

ベスト プラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選び、新しい会話を開始します。モードとモデルの選択は演習ごとに異なるため、該当する手順で説明します。

カスタム指示の効果を確認するため、最初に現在の指示でプロンプトを送信します。後で指示を更新して、同じプロンプトを再送します。

1. Copilot に必要なコンテキストだけを渡すため、前の演習で開いたエディター タブを閉じます。
2. helper の置き場所を Copilot に示すため、`src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェント選択欄で **Agent** を選び、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択欄を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べ、helper file とテストなどのコードを更新します。
6. 提案された helper は、第一引数に `db` client を受け取り、publishers の型付き配列を返す型付き関数です。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 生成されたコードには、TSDoc の doc comment とファイル レベルのコメント ヘッダーが**ありません**。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。指示を更新した後に、結果の一貫性が向上することが重要です。

## リポジトリ全体に適用する標準を追加する

`.github/copilot-instructions.md` は、Copilot にプロジェクト レベルの情報を提供します。コード提案を改善するために、リポジトリのコーディング標準を記載します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。既存の標準は記載されていますが、コード内ドキュメントのルールがありません。
3. 既存の標準のすぐ下に、次の Markdown を追加し、ファイル コメント ヘッダーと TSDoc の doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで説明したように、instruction file はリポジトリ全体向けの `.github/copilot-instructions.md` と、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` のどちらにも作成できます。doc comment のルールなど、プロジェクト全体の標準はリポジトリ レベルのファイルに置きます。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選んで会話の履歴を消去します。
2. `src/lib/publishers.ts` を選択して、Copilot に対象ファイルを示します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで、新しいプロジェクト標準を Copilot に伝え、次の演習で引き続き使う実際のコードに適用できました。

## 指示と helper を commit してブランチを push する

instruction file もほかのアセットと同様に、ソース管理で管理します。

1. ターミナルを開き、更新した指示と helper の変更を確認します。

   ```bash
   git status
   ```

2. 指示ファイルと helper の土台を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更 (テストなど) が表示される場合は、それらのファイルも追加する。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したので、instruction の標準に関する Issue に関連付けて PR を作成します。手動でも作成できますが、このプロジェクトには GitHub のツールがすでに接続されているため、Copilot に依頼します。

> [!NOTE]
> ここでは初めて Copilot に GitHub 上の操作を依頼します。テンプレートのプロジェクトでは、GitHub のツールがすでに workspace に設定されています。Copilot が初めて使うとき、VS Code から GitHub へのサインインを求められる場合があります。画面の指示に従って許可してください。後の演習では、この Model Context Protocol (MCP) 接続の仕組みを学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択欄で **Agent** が選択されていることを確認します。
3. instruction file の更新に関連する Issue を検索し、現在のブランチから PR を作成するよう、次のプロンプトで依頼します。指示の更新と、今後のフィルタリング作業に備えた publishers helper の土台の両方を説明に含めます。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探し、PR を作成します。
5. GitHub の操作を許可するよう求められたら、コマンドを確認して **Allow** を選択します。
6. PR が作成されたら、次のプロンプトで PR をマージし、ローカルのブランチを `main` に戻します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub の操作や shell command の実行を許可するよう求められたら、内容を確認して適切な場合に **Allow** を選択します。

GitHub Copilot の支援を使って PR を作成し、マージできました。

## まとめと次のステップ

このプロジェクトの instruction file から Copilot がコンテキストを得る仕組みを確認し、Copilot Chat を使って次の作業を行いました。

- *既存の*指示でコード生成プロンプトを送り、Copilot が生成する内容を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加した。
- 同じプロンプトを再実行し、提案されたコードが新しい標準に従うことを確認した。
- 指示の更新と helper の土台を commit し、次の演習で使えるよう `main` に反映した。

次は、[エージェント モード][next-lesson]を使って、これらの指示に従いコードベース全体にまたがる機能を追加します。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム指示を作成するベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム指示をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
