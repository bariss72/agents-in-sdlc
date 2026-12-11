---
title: "演習 5 - GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。コードへのドキュメント追加、デザインチームが試せる関連ゲーム機能、ハイコントラストとライトモードのアクセシビリティ機能を依頼しました。コードを確認し、必要に応じて Copilot にフィードバックして改善しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チーム全体にレビューを依頼する前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ無人で作業するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みは作業用のブランチに限られます。
- cloud agent は GitHub Actions 内に一時的な独立環境を作成して実行されます。
- GitHub Actions のワークフローは、人間が承認するまで実行されません。
- [外部リソースへのアクセスは既定で制限されます](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーへのアクセスも制限されます。

## 生成されたドキュメントをレビューする

まず、コードにドキュメントを追加するために Copilot cloud agent が作成した最初の pull request (PR) を、GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。cloud agent は MCP サーバーなどの外部リソースへのアクセスが既定で制限されているため、これは**想定どおり**です。必要であれば、Copilot cloud agent の[ファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択します。
3. **Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付いています。作業が完了するまで待ちます。数分かかることがあるため、休憩したり、学んだことを振り返ったりしてください。

4. 準備ができたら **Files changed** タブを選択し、変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新たに追加された TSDoc コメントなどを確認します。具体的な変更内容は異なります。Exercise 2 の冒頭で確認したカスタム指示によって追加された TSDoc コメント、TypeScript の規約、コメントヘッダーに注目してください。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっていることを示す表示を確認します。
8. 承認待ちの場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが登録され、単一 Astro アプリのチェックが成功することを確認します。完了まで数分かかることがあります。

## GitHub Copilot に変更を依頼する

PR で Copilot とやり取りすることもできます。チームメンバーと同様に PR のコメントやコードのインラインコメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するセッションを開始します。結果は確率的に変わるため、依頼内容を一律に指定することはできません。たとえば、次のような変更を依頼できます。

- 各コードファイルの先頭に、ファイルの内容を説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構造を説明する README を作成する。

1. **@copilot** をメンションし、生成されたドキュメントの変更を依頼するコメントを追加します。上記の例でも、別の依頼でもかまいません。
2. **View Session** を選択して Copilot の作業を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

   ![pull request に戻るボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了したら、新しいコミットが PR にあることを確認します。
5. **Files changed** タブで変更をレビューします。

満足するまで繰り返し改善できます。準備ができたら、ドラフト PR をレビュー可能な状態にして `main` にマージします。

![PR をレビュー可能な状態にする操作](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue を解決するため、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルの PR を開きます。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローが承認待ちになっていることを確認します。
7. 必要であれば **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

8. チェック欄にワークフローが登録され、単一 Astro アプリのチェックが成功することを確認します。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動で試せます。Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えて、ターミナルで次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot は関連ゲーム機能を作成しました。前と同じように cloud agent に追加の更新を依頼できます。たとえば、表示する関連ゲームの数を変えたり、コメントヘッダーや TSDoc コメントを追加したりできます (この作業はカスタム指示を更新する前に割り当てたため)。PR の **Conversation** タブにコメントを追加すると、Copilot が新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、カスタムアクセシビリティエージェントが実装した機能を確認します。この PR には、Exercise 3 で依頼したハイコントラストモードと、Exercise 4 の Mission Control で依頼したライトモードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が付いています。完了するまで待ちます。

4. **Files changed** タブを選択してコードをレビューします。
5. 実装を確認し、特に次の点に注目します。
   - モード切り替え用の UI コンポーネント
   - ユーザー設定を保存する local storage の利用
   - ハイコントラストモードとライトモードの CSS またはスタイル
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっていることを確認します。
8. 必要であれば **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する画面](../../../_images/shared-approve-workflows.png)

9. チェック欄にワークフローが登録され、単一 Astro アプリのチェックが成功することを確認します。
10. **任意:** Copilot が作成したブランチに Codespace から切り替えて、アクセシビリティ機能を手動でテストできます。ブランチ名を置き換えて、次を実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリを起動し、ハイコントラストとライトモードの切り替えが動作し、ページを再読み込みしても設定が保持されることを確認します。

カスタムアクセシビリティエージェントは、アクセシビリティのベストプラクティスに沿うよう Copilot をガイドしました。懸念点や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent は、バックログの実際のタスクを任せて、その間に別の作業を進めると効果的です。リポジトリに Issue をいくつか作成して Copilot に割り当ててみましょう。

- ゲーム詳細ページに支援者向けの関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスの演習を完了しました。次の内容を学びました。

- **リポジトリに用意されたカスタム指示ファイルを確認し**、後で cloud agent の出力に与える影響を確認した。
- **Issue を Copilot cloud agent に割り当て**、環境の準備、計画、非同期の実行を確認した。
- **カスタムエージェントを作成して使用し**、ハイコントラストとライトモードを追加した。
- **Copilot agents ページを Mission Control として使い**、アクセシビリティ作業のセッションを確認して調整した。
- **cloud agent の PR をレビューして反復し**、`@copilot` に変更を依頼して、ワークフローを承認した。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスでは、今回の内容をさらに実践できます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat の agent mode と MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan、Autopilot、agent skills、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルからレビュー済みの変更を2つ作成します。

自分のリポジトリで、次のアイデアも試せます。

- リファクタリングやテストカバレッジの Issue を cloud agent に割り当てる。
- 別の分野のカスタムエージェントを作成する。
- 異なるスタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
