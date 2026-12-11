---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

agent mode でフィルター機能を作成しました。pull request を開く前に、ブラウザーで実際に動作することを確認しましょう。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続して Copilot に実際のブラウザーを操作させ、機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、次の内容を学びます。

- Model Context Protocol (MCP) と、MCP サーバーで Copilot にツールを追加する方法を学ぶ。
- Playwright MCP サーバーをワークスペースに追加する。
- ブラウザーで機能を手動テストするよう Copilot に依頼する。
- ブランチを公開して、フィルター機能の pull request を作成する。

## Model Context Protocol (MCP) とは

agent mode は、エディターの外部にあるツールを利用すると、さらに強力になります。Model Context Protocol (MCP) は Copilot が外部のツールやサービスと通信するための標準的な仕組みです。

![agent mode、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールの関係を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部ツールやサービスと通信できます。MCP により、リソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わって操作したりできます。

ツールやリソースは、エージェントと外部サービスをつなぐ MCP サーバーを通じて利用できます。MCP サーバーは、既存の API や NPM パッケージなどのローカルツールとエージェントの間で通信を管理します。各サーバーは、エージェントが利用できるツールとリソースを提供します。

よく使われる MCP サーバーには、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API を利用できます。新しいリポジトリの作成、既存リポジトリの更新、Issue や pull request の管理などができます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を利用できます。Web ページへの移動、フォームへの入力、ボタンの選択などを行えます。

ほかにもさまざまなツールやリソースを提供する MCP サーバーがあります。GitHub は、エコシステムの発見や貢献を促進するために [MCP レジストリ](https://github.com/mcp)を提供しています。

> [!CAUTION]
> セキュリティの観点から、MCP サーバーはほかの依存関係と同様に扱ってください。利用前にソースコードをよく確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP サーバーだけを使い、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースから利用できる MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. 次のように `github` サーバーがすでに構成されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` 設定はプロジェクトテンプレートに含まれているため、前の演習で Copilot はバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うため、ローカルでインストールする必要はありません。VS Code は HTTP 経由で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP サーバーを追加する

2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は、Copilot が操作できるブラウザーを提供します。これを使って機能をテストします。

1. `.vscode/mcp.json` で `github` と並べて `playwright` を追加し、次のようにします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` はローカルサーバーです。VS Code はマシン上で `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行するオプションです。Codespace にはデスクトップ環境がないため必要です。

> [!NOTE]
> Tailspin Toys は E2E テストに Playwright を使うため、必要なブラウザーはすでにインストールされていることが多いです。Copilot がブラウザーが見つからないと報告した場合は、`npx playwright install chromium` を実行するよう依頼します。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。Copilot が最初にサーバーのツールを必要としたときにサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` の上にある **Start** 操作を選択し、今すぐサーバーを起動して構成を確認します。
2. VS Code がサーバーを信頼するか尋ねたら、構成を確認して信頼することを選択します。

手動で起動する必要はありません。実行しない場合は、次の手順で Copilot が初めてツールを必要とした際に VS Code が起動し、信頼を確認します。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実際のブラウザーを操作できます。自分でサイトを操作しなくても、エージェントがページを開き、移動し、フィルターを適用し、結果を読み取って報告できます。

内部的には、Playwright MCP サーバーはスクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使います。ボタン、リンク、リスト項目など、ラベル付きの構造化された要素をもとにエージェントが判断します。支援技術と同様の方法で操作するため、機能テストがアクセシビリティの簡易チェックにもなります。

サーバーを接続し、アプリを起動した状態で、Copilot にフィルター機能を確認させます。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバーを通じてブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件に照らして報告を確認します。問題がある場合は、pull request を作成する前に質問するか、コードの修正を依頼します。

> [!NOTE]
> テストするには `http://localhost:4321` でアプリが起動している必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。初めて Playwright MCP サーバーを使うとブラウザーのダウンロードが必要になる場合があります。見つからないと報告されたら、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認できたら、チームのレビュー用に PR を作成します。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot の変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![変更が表示された Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## pull request を作成する

github.com や GitHub CLI から PR を作成できますが、GitHub Copilot に作成を依頼しましょう。関連 Issue を探し、PR に関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. Copilot が GitHub ツールを使えるよう、エージェント一覧で **Agent** が選択されていることを確認します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、情報の取得や操作を許可します。GitHub ツールを初めて使用する場合は GitHub への認証が求められます。案内に従ってください。
5. Copilot が Issue を検索し、該当するものを見つけて PR を作成します。
6. Copilot が表示したリンクを選択して PR を確認します。**まだマージしないでください**。

## まとめと次のステップ

この演習では、次の内容を学びました。

- Model Context Protocol (MCP) と、MCP サーバーで Copilot にツールを追加する方法を学んだ。
- Playwright MCP サーバーをワークスペースに追加した。
- ブラウザーでフィルター機能を手動テストするよう Copilot に依頼した。
- ブランチを公開して、フィルター機能の pull request を作成した。

MCP サーバーを使って機能をテストしました。MCP は Copilot を拡張する方法の1つです。次は、アクセシビリティレビューなどの作業を効率化する[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
