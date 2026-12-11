---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数のファイルの編集やテスト実行が必要になることがあります。開発者は、関連ファイルを探し、変更し、テストを実行し、問題を修正して、漏れていたファイルも更新します。

この作業に役立つのが Copilot Agent Mode です。

Copilot Agent Mode は IDE でより自律的に作業します。プロジェクト構造を調べ、必要なファイルを更新し、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使ってサイトに機能を追加してみましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる体験を提供します。agent mode は IDE 内で動作し、すばやいフィードバックと対話を可能にします。cloud agent はチームメンバーのように非同期で作業し、Issue や pull request を通じてやり取りします。

この演習では、次の内容を学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定し、複数ファイルを連携して変更する方法。
- UI とデータレイヤーにまたがる機能を実装する方法。
- Copilot Agent Mode が生成した変更とテストを、コードベースにマージする前にレビューする方法。

## シナリオ

ゲームが増えてきたため、カテゴリーとパブリッシャーで絞り込めるようにします。前の演習で publishers ヘルパーを追加しました。残りのデータレイヤー、UI、テストを Copilot Agent Mode で完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、現在の機能を理解するために Tailspin Toys の Web サイトを確認します。

この Web サイトは、開発者向けのテーマを持つボードゲームのクラウドファンディングプラットフォームです。ゲーム一覧と詳細を表示します。単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使う小規模な Astro `<script>` で実装します。

### Web サイトを起動する

`npm run dev` タスクを使うと、単一の Astro 開発サーバーを起動できます。

1. Codespace に戻ります。前の演習後は `main` にいるはずです。
2. Codespace のターミナルで <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost のリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace の Web サーバーへのプライベートトンネルです。

### Web サイトを確認する

Web サイトの主な機能は次のとおりです。

- **ホームページ**: タイトル、画像、説明とともにボードゲームを一覧表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルで **New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所で説明します。

Web サイトの初期実装は動作しますが、機能を強化したいと考えています。まずバックログを確認しましょう。テンプレートからプロジェクトを作成すると、Issue のバックログも自動で作成されています。GitHub Copilot に内容を表示するよう依頼します。

1. Chat ビューのエージェント一覧で **Agent** を選択します。Agent は複数ファイルの変更を計画・実装し、ターミナルコマンドやツールを実行します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルから **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップは特定のモデルを推奨するものではありません。作成時に Claude Sonnet 4.5 を使用したため、手順に記載しています。提案をできるだけ一貫させることを意図していますが、LLM は確率的に動作するため、結果が異なる場合があります。これは通常の動作です。

> [!NOTE]
> 確率的な動作により Copilot が別の MCP コマンドを使うことがありますが、タスクを完了できるはずです。

3. 次のプロンプトを送信し、バックログについて Copilot に尋ねます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. Copilot が作成した一覧を確認します。

Copilot はユーザーに最も役立つと思われる項目を優先順位付けします。

## 指示ファイルを確認する

コードを生成する前に、作業のコンテキストを Copilot に伝える指示ファイルを確認します。Web サイトの機能追加の進め方を説明する [user interface (UI) ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関するガイダンスを確認します。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則
   - Astro、Tailwind CSS、Drizzle などのファイル種類ごとの指示へのリンク

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルを基準とします。これにより大きな指示を再利用可能な小さなファイルに分け、例を参照できます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の3種類の変更が必要です。

- データレイヤー (`src/lib/`) の残りのフィルター処理を追加または調整する。
- フィルターの動作をテストする。
- ゲーム一覧ページにフィルター UI を追加または更新する。

コードベースにマージする前に、テストを実行して成功する必要があります。Copilot Agent Mode にこれらを依頼しましょう。

1. 現在の Copilot の会話を続けるか、**New Chat** を選択します。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルを選択する画面](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. 関連するバックログの Issue に基づいて実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、データレイヤー、UI、テストの関連ファイルを特定して変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調べ、ファイルを変更し、テストを実行します。作業内容によっては数分かかります。処理中にコードエディターで **Keep** と **Undo** が表示されることがあります。作業中に選択する必要はなく、完了後に変更全体を保持または取り消せます。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat でテスト実行の確認を求める画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりする場合があります。Copilot はコード生成とテストを反復し、エラーがないと判断するまで作業します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新機能を試します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys に機能を追加しました。次の内容を学びました。

- GitHub Copilot Agent Mode で UI とデータレイヤーにまたがる機能を実装する。
- プロジェクトを調べ、関連ファイルを特定し、連携して変更する。
- Agent Mode が生成した変更とテストを、コードベースにマージする前にレビューする。

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、pull request を作成します。

### 発展演習 — ページネーションを実装する

ゲームが増えるとページネーションが必要になります。この演習で学んだ方法を使い、Copilot にページネーションの実装を依頼します。既存の指示ファイルなどのベストプラクティスに従い、ページサイズをユーザーが選ぶか固定するかを決め、希望する実装に必要な情報をプロンプトで伝えます。Copilot にコンテキストを追加して変更を依頼する反復作業は、通常の使い方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
