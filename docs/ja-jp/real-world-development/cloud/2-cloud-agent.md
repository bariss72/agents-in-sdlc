---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能追加などを自律的に実行します。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。手間のかかる作業を任せることで、開発を加速し、より大きな課題に集中できます。

Copilot cloud agent を使って、次の内容を学びます。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確に定めた Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを作成した開発者がドキュメントを残しておらず、アプリケーションのエクスポートされた関数に TSDoc のコメントを追加する必要があります。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに同じカテゴリーの関連ゲームを表示し、UX の受け入れテストに使える状態にしたいものの、ほかに優先度の高い Issue があるため、これは現在の作業を妨げています。

優先度が下がりやすいこれらの作業は、Copilot cloud agent に適しています。非同期で処理を任せている間にほかの作業を進め、後から結果をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば、[GitHub Issue を Copilot に割り当てる][assign-issue]ことができます。割り当てると、Copilot は進捗を追跡するドラフト pull request を作成し、環境を準備して作業を開始します。作業中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備ができると、PR で通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な作業でも、詳細を確認すると複雑なことがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペアプログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示が Copilot をガイドする方法を学びました。まだ `.github/copilot-instructions.md` を確認していない場合は、ここで目を通します。cloud agent に作業を割り当てる前に、リポジトリにある指示ファイルを読み取り専用で確認しておくと、後でその影響を確認できます。

GitHub の Web UI または起動中の Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc コメントに関する要件に注目してください。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。この設定は `**/*.test.ts` に指示を適用します。

次のセクションで **Code lacks documentation** Issue を Copilot に割り当てると、生成された PR に TSDoc コメント、TypeScript の規約、コメントヘッダーが反映されます。後の演習で PR をレビューするときに、もう一度確認します。

## Copilot cloud agent の開発環境を設定する

誰がコードを書く場合でも、適切な環境とセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同様です。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に[専用のセットアップワークフロー][setup-workflow]を作成すると、作業を始める前に開発ツールや依存関係を準備できます。この演習では、学習しやすいように事前構成されています。Node.js、プロジェクトの依存関係、E2E テスト用のブラウザーバイナリ、単一 Astro アプリ用にマイグレーションとシードを適用した SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な最小限の権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # 依存関係のインストールなど、セットアップ手順でリポジトリをクローンする場合は `contents: read` 権限が必要です。ここでクローンしない場合は、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL で構成されています)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストでデータを利用できるよう、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローと同じですが、重要な点がいくつかあります。

- `copilot-setup-steps` という1つのジョブがあり、Copilot が PR に取り組む前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、Copilot の作業を待たずにリポジトリの **Actions** タブからワークフローを実行し、正常に動作するか試せます。

## ドキュメントを追加する

ドキュメントの重要性は広く理解されていますが、情報が古かったり不足していたりするプロジェクトは少なくありません。こうした技術的負債は放置されやすく、生産性を落とし、保守や新しい開発者の参加を難しくします。Copilot はドキュメント作成にも役立つため、この作業を cloud agent に依頼します。後の演習で結果を確認します。

1. ブラウザーの新しいタブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選びます。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択します。

   ![Issue で Copilot に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しい PR を開きます。一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が TODO リストを作成していることを確認します。

> [!NOTE]
> TODO リストが PR に表示されるまで数分かかる場合があります。Copilot は先ほどのワークフローを実行して環境を作り、プロジェクトを分析して、問題への最適な取り組み方を決めています。

13. リストと、実行予定のタスクを確認します。
14. PR のタイムラインを下に移動し、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

   ![Copilot のセッション画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示を更新しないと、状態の更新が見えない場合があります。

16. ライブセッションをスクロールし、Copilot がコードと状態を調査し、計画を考え、コードを作成する様子を確認します。

この作業には数分かかる場合があります。cloud agent の利点は非同期に作業を任せられることです。別の作業に移る前に、もう1つのタスクも Copilot cloud agent に割り当てましょう。

## ゲーム詳細ページに関連ゲームを追加する

Copilot cloud agent に作業を分けて任せれば、自分は別のタスクに集中できます。デザインチーム向けの関連ゲーム機能は時間がかからないかもしれませんが、その時間をほかに使うため、cloud agent に割り当てます。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選びます。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選択します。

   ![Issue で Copilot に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに Copilot が作業中であることを示す 👀 が表示されます。

![目の絵文字で作業中を示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目のリクエストに取り組み始めました。人間の開発者と同様に、Copilot cloud agent を常に監視する必要はありません。完了後にレビューできます。次はカスタムエージェントの作成と使用を学びます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を学びました。cloud agent に Issue を割り当てると、非同期で作業させることができます。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などに利用できます。

このレッスンでは、次の内容を学びました。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確に定めた Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

cloud agent がバックグラウンドで作業している間に、カスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで学んだカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
