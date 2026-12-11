---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の演習では、ユーザー体験の改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクの進行状況を監視することも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理するためのツールがいくつかあります。この Mission Control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは、次のことを行います。

- cloud agent のタスクを監視するためにエージェント ページを確認します。
- 進行中のセッションを誘導し、機能を追加で依頼します。

## シナリオ

高コントラスト モードの作成をエージェントに依頼した後、チームはライト モードも追加することにしました。サイトのスタイル更新と切り替え機能の実装がすでに進んでいるため、ライト モードも一緒に実装するのが適切です。エージェントに追加の指示を出し、高コントラスト モードに加えてライト モードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインの両方にタスクの一覧が表示されます。Copilot に割り当てた次のタスクなどがあることを確認します。
   - コードベースのドキュメントを更新する
   - ゲームを変更するための API を生成する
   - Web サイトに高コントラスト モードを追加する
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。たとえば、次の操作が含まれます。
   - リポジトリをチェックアウトする
   - Copilot の作業環境を作成する
   - MCP サーバーを設定する
   - 割り当てられたタスクを完了するためのさまざまな手順を実行する

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認してください。PR と変更されたファイルが表示され、さらに状況を監視できます。

## cloud agent に追加の指示を出す

実行中のタスクを確認したので、高コントラスト モードを作業中の Copilot にライト モードの切り替えも追加するよう依頼します。

1. 高コントラスト モードのタスクに対応するセッションを選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission Control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページで、作業中の cloud agent に指示するダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot の作業を続ける

前回と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が終わると、新しいリクエストを作業に取り込みます。

今回も完了まで数分かかります。その間に、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視し、誘導するための中心的な場所である Copilot agents ページを確認しました。Mission Control では、進行中および完了したタスクを追跡し、実行中の作業を確認し、途中で指示を追加してタスクの範囲を調整できます。

次の内容を学びました。

- Mission Control とエージェント ページで cloud agent のタスクを監視する方法
- 進行中のセッションに指示を追加して機能を依頼する方法

Copilot がアクセシビリティ機能の作業を進めている間に、Copilot が作成した[プルリクエストを反復して改善][next-lesson]しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
