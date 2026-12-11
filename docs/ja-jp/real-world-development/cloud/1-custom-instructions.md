---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に背景情報を伝えたい場合は、その情報を参照できるようにします。[命令ファイル][instruction-files]を使うと、Copilot は何をするかだけでなく、どのように進めるかも理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパス指定の命令ファイルによって、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの実行前後を比較しません。Copilot cloud agent は GitHub issue を使って非同期に動作するため、リアルタイムで並べて効果を示すのは困難です。このハーネスの後半で cloud agent が作成したプルリクエストをレビューするときに、命令ファイルの影響を確認できます。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発プロセスに関するガイドラインと要件があります。たとえば、次のようなものです。

- データ層には必ずユニット テストを用意します。
- UI はダーク モードに対応し、現代的な見た目にします。
- コードには TSDoc のドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使い、これらの開発慣行に沿ってタスクを実行するために必要な情報を Copilot に伝えます。

### カスタム命令

カスタム命令を使うと、コンテキストや設定を Copilot に伝えて、コーディング スタイルや要件を理解した提案を得られます。好みの規約、ライブラリ、コードに含めるコメントなどを指定できます。リポジトリ全体に適用する命令も、特定のファイルやタスクに適用する命令も作成できます。

命令ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送られる単一の命令ファイルです。技術スタック、開発中の内容、ベスト プラクティス、全体的なガイダンスなど、チャットや CLI の多くのリクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のファイル種別 (TypeScript や Astro など) や、UI コンポーネントの作成、ユニット テストの追加などのタスクに適用できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成にのみ使われます。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの命令と、`applyTo` フロントマターで対象を指定した `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の命令ファイルにも対応しています。[命令ファイルのサポート][custom-instructions-support]をご覧ください。

### 命令ファイルを管理するためのベスト プラクティス

命令ファイルの作成方法をすべて説明することは、このワークショップの範囲外です。サンプル プロジェクトの例は、一般的な方法を示しています。基本として、次の点を意識してください。

- `copilot-instructions.md` には、作成するもの、プロジェクトの構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ層などのファイル種別や、特定のタスクに関する命令を記載します。
- 自然な言葉を使い、明確なガイダンスと例を示します。

命令ファイルの作成方法に決まりはありません。AI の使い方と同様に、プロジェクトの環境やシナリオに合わせて試し、改善してください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、十分な命令ファイルを用意しましょう。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの命令が見つかります。
>
> Copilot に命令ファイルを作成させることもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、利用する環境によって方法が異なります。該当するレッスンで説明します。
>
> テンプレートや出発点を探す場合は、命令ファイル、カスタム エージェントなどを集めたリポジトリ [awesome-copilot][awesome-copilot] をご覧ください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム命令ファイルを確認する

このリポジトリに用意されている命令ファイルを読みましょう。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明や、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** にある **GitHub Actions Workflows** のガイダンスも確認してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどに関する命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob はリポジトリのルートからの相対パスで、命令の適用先を指定します。たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトでユニット テストを作成する場合の命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの別の命令ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな命令セットを再利用可能な小さなファイルに分け、Copilot がコードを生成するときに参考にする例を示せます (パスはリポジトリのルートではなく命令ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc のドキュメント コメントとファイル先頭のコメント ヘッダーを追加します。

## リポジトリ全体に適用する標準を追加する

ここで編集するのは、ドキュメントを TSDoc のコメントとしてコードに記載し、ファイル レベルのコメント ヘッダーを追加するという、プロジェクト全体のルールです。後の演習で cloud agent に issue を割り当てると、このルールが適用されます。

編集する前に、作業ブランチを作成します (cloud agent は issue の対象ブランチから命令を読み取りますが、変更を整理してコミットするためです)。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に伝えるファイルです。コード提案の質を高めるため、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準は記載されていますが、コード内のドキュメントに関するルールがないため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準のすぐ下に次の Markdown を追加し、ファイルのコメント ヘッダーと TSDoc のドキュメント コメントを Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ レベルの `.github/copilot-instructions.md` は全体的なガイダンスに使い、`*.instructions.md` は言語、ファイル種別、タスクに応じた命令に使います。今回追加したドキュメント コメントのルールのように、プロジェクト全体に適用する標準はリポジトリ レベルのファイルに記載します。

## 命令の変更をコミット、プッシュ、マージする

Cloud agent は issue の対象ブランチから命令ファイルを読み取ります。次の演習で Copilot に割り当てる issue は `main` からブランチを作るため、cloud agent がこの命令を使うには変更を `main` に取り込む必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを開き、マージします。次の演習で Copilot に割り当てる issue の作業時に、cloud agent がこの命令を読み取れるようになります。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチを作成せずに `main` にコミットしてもかまいません。実際のプロジェクトでの手順に近づけるため、ここではブランチを使います。

## まとめと次のステップ

Copilot がこのプロジェクトの命令ファイルからコンテキストを取得する方法を確認し、リポジトリ全体に適用する標準を追加しました。このハーネスの後半で cloud agent が作成するプルリクエストをレビューするときに、その標準が適用されていることを確認できます。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [カスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
