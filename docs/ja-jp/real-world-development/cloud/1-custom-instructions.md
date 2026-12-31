---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前の演習: 前提条件][previous-lesson] · [次の演習: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で作業する必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、それを参照できるようにします。[Instruction file][instruction-files] を使うと、Copilot に「何をしてほしいか」だけでなく、「どのように作業してほしいか」も伝えられます。

この演習では、次の内容を学習します。

- リポジトリのカスタム指示とパス単位の instruction file を使い、プロジェクトのコンテキスト、コーディング ガイドライン、ドキュメント標準を Copilot に伝える方法を確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは指示の更新前後で同じプロンプトを比較しません。Copilot cloud agent は GitHub Issue を非同期で処理するため、効果をリアルタイムで比較するのは難しいためです。後の演習で cloud agent が作成するプルリクエストをレビューするとき、指示ファイルの影響を確認できます。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。

- データ レイヤーには常に unit test が必要です。
- UI はダーク モードで、モダンな印象にします。
- コード内のドキュメントには TSDoc の doc comment を使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

Instruction file を使って、これらのプラクティスに沿ってタスクを実行するために必要な情報を Copilot に渡します。

### Custom instructions

Custom instruction は、コンテキストや設定を Copilot に提供し、コーディング スタイルや要件を理解させます。コーディング規約、ライブラリ、コメントの例などを指定できます。instruction はリポジトリ全体向けにも、タスク レベルのコンテキストとして特定のファイルの種類向けにも作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送信される単一のファイルです。技術スタック、構築している内容、ベスト プラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類向けに作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、unit test の作成などに関するガイダンスを提供します。

> [!NOTE]
> IDE では instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent はコード生成時に、リポジトリ レベルの指示と `applyTo` front matter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、[ほかの標準に従った instruction file][custom-instructions-support]にも対応しています。

### Instruction file を管理するベスト プラクティス

instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。サンプル プロジェクトに含まれる例は、代表的な方法を示しています。

- `copilot-instructions.md` には、構築しているものの説明、プロジェクト構造、全体的なコーディング標準などのプロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、unit test、Astro コンポーネント、データ レイヤーなど、ファイルの種類や特定のタスク向けの指示を記載します。
- 自然言語で明確に説明し、望ましいコードと望ましくないコードの例を示します。

instruction file や AI の使い方に唯一の正解はありません。プロジェクトに合う方法を試しながら見つけます。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した instruction file を用意しましょう。このプロジェクトでは [UI 更新][ui-instructions]や [Astro][astro-instructions]など、多くのタスク向けにファイルを用意しています。
>
> Copilot は instruction file の生成にも役立ちます。各 surface で方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions** や Copilot CLI の `/init`)。各 surface 向けのレッスンで、該当する方法を紹介します。
>
> テンプレートや出発点を探す場合は、instruction file、カスタムエージェント、その他のリソースが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` が含まれています。エディターまたは GitHub Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指示は、Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ レイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、指示を適用するファイルを決める glob を設定します。たとえば `**/*.test.ts` に一致する TypeScript test file が対象です。
5. このプロジェクトの unit test 作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて最後までスクロールします。`unit-tests.instructions.md` などの別ファイルや既存のプロジェクト ファイルへのリンクがあります。大きな指示を小さく再利用可能な単位に分け、コード生成時に参考にする例を示せます。パスはリポジトリ ルートではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準がありますが、コード内ドキュメントのルールはまだありません。次の手順で TSDoc の doc comment とファイル コメント ヘッダーを追加します。

## 新しいリポジトリ標準を追加する

次に行うのは、このレッスンで唯一の編集です。コードには TSDoc の doc comment とファイル レベルのコメント ヘッダーを記載するよう、リポジトリ全体に適用するルールを追加します。cloud agent は、このハーネスの後半で Issue に取り組むときにこの指示を使います。

編集を始める前にブランチを作成します。cloud agent は Issue が対象とするブランチから指示を読み取りますが、変更はブランチで commit します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` にコーディング標準を追加します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。コーディング標準は記載されていますが、コード内ドキュメントのルールがありません。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、instruction file はリポジトリ全体向けの `.github/copilot-instructions.md` と、言語やファイルの種類、タスク向けの `*.instructions.md` のどちらにも配置できます。ここで追加した doc comment ルールなど、プロジェクト全体に適用する標準はリポジトリ レベルのファイルに置きます。

## instruction の変更を commit、push してマージする

cloud agent は Issue の対象ブランチから instruction file を読み込みます。次の演習で Copilot に Issue を割り当てると、`main` から分岐するため、指示の変更を `main` に反映しておく必要があります。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けてプルリクエストを開き、マージします。これにより、次の演習で Issue を割り当てたときに cloud agent が新しい指示を使えます。

> [!TIP]
> ワークショップでは `main` に直接作業してもかまいません。その場合はブランチ作成を省略し、`main` に直接 commit します。ここでは実際のプロジェクトを想定した手順にしています。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを得る方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスで cloud agent が作成するプルリクエストをレビューするとき、標準が適用されたことを確認できます。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [カスタム指示を作成するベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム指示をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
