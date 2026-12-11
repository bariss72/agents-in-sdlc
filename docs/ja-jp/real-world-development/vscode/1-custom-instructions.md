---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うとき、コンテキストは重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合、その情報にアクセスできるようにします。Copilot にコンテキストを共有する方法はいくつかあります。特に重要なのは、コード生成の指針を伝える[指示ファイル][instruction-files]です。

この演習では、次の内容を学びます。

- リポジトリのカスタム指示とパス固有の指示ファイルを使い、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える。
- 現在の指示を使って、フィルター機能の最初のデータ部分 (publishers ヘルパー) を生成する。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加する。
- 同じプロンプトを再実行し、生成コードに新しい標準が反映されることを確認する。
- 指示の更新とフィルター機能の一部を `main` にコミットし、次の演習で新しい指示を利用できるようにする。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot の動作は確率的です。この演習では、出力の文字列を完全に一致させるのではなく、指示の更新後に動作がどのように変わるかを確認します。

## 指示ファイル

### シナリオ

優れた開発組織と同様に、Tailspin Toys には開発プラクティスのガイドラインがあります。

- データレイヤーには必ず単体テストを用意する。
- UI はダークモードで、現代的な見た目にする。
- TSDoc コメントでコードのドキュメントを追加する。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加する。

指示ファイルを使い、これらのプラクティスに沿ってタスクを実行できる情報を Copilot に提供します。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝え、より適切な提案やコードスニペットを得られます。コーディング規約、ライブラリ、コードに含めるコメントの種類などを指定できます。リポジトリ全体に適用する指示や、特定のファイル種類やタスクに適用する指示を作成できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリに関する**すべての**リクエストで Copilot に送信されます。技術スタック、構築するものの概要、ベストプラクティスなど、ほとんどのチャットや CLI リクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種類向けの指示です。TypeScript や Astro などの言語、UI コンポーネントや単体テストの作成などを対象にできます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` frontmatter が設定された `*.instructions.md` ファイルを使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準形式の指示ファイルも[サポートしています][custom-instructions-support]。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成全般はこのワークショップの範囲外ですが、サンプルプロジェクトには一般的な構成例があります。

- `copilot-instructions.md` には、構築するもの、プロジェクトの構造、全体に適用されるコーディング標準など、プロジェクト全体の指針を記載します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種類や、特定のタスクに関する指示を記載します。
- 自然な言葉で明確に記述し、コードのよい例と悪い例を示します。

指示ファイルの作成方法や AI の使い方に唯一の正解はありません。プロジェクトで試しながら適切な方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、指示ファイルを十分に用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを作成させることもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、環境ごとに操作が異なります。必要な場合は該当するレッスンで説明します。
>
> テンプレートや出発点を探すには、指示ファイルやカスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** の指針があります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、リポジトリのルートからの glob で、指示を適用するファイルを指定します。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトで単体テストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾まで確認します。`unit-tests.instructions.md` などの指示ファイルや、既存のプロジェクトファイルへのリンクがあります。大きな指示を再利用可能な小さなファイルに分け、Copilot に例を示す方法を確認できます。ここに記載されたパスはリポジトリではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトの標準がありますが、コード内のドキュメントを追加する要件はまだありません。次に TSDoc コメントとファイルヘッダーのルールを追加します。

## 変更用のブランチを作成する

変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルで **New Chat** を選び、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所で説明します。

カスタム指示の影響を確認するため、まず現在の指示ファイルを使ってプロンプトを送信します。その後、指示を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習で使ったエディタータブを閉じ、Copilot に必要なコンテキストだけを残します。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat ビューのエージェント一覧で **Agent** を選択し、ファイルを変更できるようにします。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べ、ヘルパーファイルやテストを更新します。
6. 提案されたヘルパーが、`db` クライアントを最初の引数に取り、型付きのパブリッシャー配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードに TSDoc コメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもコメントを追加する場合があります。その場合も問題ありません。指示を更新した後の一貫性向上がこの演習の目的です。

## リポジトリ標準を追加する

`.github/copilot-instructions.md` はプロジェクトレベルの情報を Copilot に伝えるファイルです。コーディング標準を追加して、提案の質を高めます。

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクション (27行目付近) を探します。現在はコード内のドキュメント要件がないため、生成されたヘルパーにコメントがありません。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、リポジトリ全体に適用する `.github/copilot-instructions.md` と、言語やファイル種類、タスクに適用する `*.instructions.md` のどちらにも指示を追加できます。今回のようなプロジェクト全体の標準はリポジトリレベルのファイルに記載します。

## 同じプロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し、Copilot に対象ファイルを伝えます。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys Crowd Funding プラットフォームのパブリッシャー向けデータアクセスヘルパーです。
    * データベースからパブリッシャー情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * すべてのパブリッシャーについて ID と名前の一覧を返します。
    *
    * @param db - Drizzle データベースクライアントです。
    * @returns パブリッシャーオブジェクトの配列に解決される Promise です。
    */
   ```

新しいプロジェクト標準に従うよう Copilot をガイドし、次の演習で使うコードに適用できました。

## 指示とブランチをコミットする

指示ファイルもほかのアセットと同様にソース管理します。指示とヘルパーの基礎をリポジトリにコミットしてプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
2. 指示とヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. 指示、ヘルパー、Copilot が作成した補助ファイル (テストなど) をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチをプッシュしたら、バックログのドキュメント標準に関する Issue に関連付けた pull request を作成します。GitHub ツールはすでに接続されているので、Copilot に Issue を探して PR を作成・マージするよう依頼します。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼する最初の演習です。プロジェクトテンプレートには GitHub ツールが構成されています。Copilot が初めて使うときに VS Code からサインインを求められた場合は、案内に従ってください。後の演習では、この接続に使われる Model Context Protocol を学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選ばれていることを確認します。
3. 次のプロンプトで、指示ファイルに関する Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. GitHub の操作を許可するよう求められた場合は、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR が作成されたら、次のプロンプトで PR をマージし、ローカルのブランチを `main` に戻して最新状態にするよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェルコマンドを許可するよう求められた場合は、操作を確認して必要に応じて **Allow** を選択します。

GitHub Copilot を使って pull request を作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを得る方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の指示を使ってコード生成プロンプトを送り、提案を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加した。
- 同じプロンプトを再送信し、提案されたコードに新しい標準が反映されることを確認した。
- 指示とヘルパーの基礎をコミットして `main` に反映し、次の演習で利用できるようにした。

次は、[agent mode][next-lesson]で指示を活用し、コードベース全体にまたがる新機能を追加します。

## リソース

- [GitHub Copilot のカスタム指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム指示を書く5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
