---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残り続ける機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加といったタスクを自律的に実行できます。エージェントの作業が完了すると、人間の開発者がレビューできるドラフトのプルリクエストが作成されます。面倒な作業を任せて開発プロセスを加速し、開発者がより大きな課題に集中できるようになります。

この演習では、Copilot cloud agent を使って次のことを行います。

- コードを生成する環境をカスタマイズする。
- 操作を安全に行う方法を確認する。
- 範囲を明確にした Issue が重要であることを理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを開発した委託先は、ドキュメントを適切に整備しませんでした。実際、ドキュメントはまったくありません。まず、アプリケーションのすべてのエクスポート関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、閲覧を続けられるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使えるものを求めています。このタスクは現在ブロッカーですが、優先度がより高い Issue もあります。

どちらも、優先度が下がりやすいタスクの例です。GitHub Copilot cloud agent に割り当てれば、開発者がほかの作業を進める間に非同期で処理できます。後で戻って、Copilot の作業をレビューし、期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドでタスクを実行できます。人間の開発者に作業を依頼する場合と同様に、[GitHub Issue を Copilot に割り当てる][assign-issue]方法など、いくつかの方法で依頼できます。割り当てられると、Copilot は進捗を追跡するドラフトのプルリクエストを作成し、環境をセットアップしてタスクに取りかかります。実行中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストであなたに通知します。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える手順を省略できるわけではありません。一見簡単な作業でも、詳しく調べると複雑なことがあります。[Copilot cloud agent にタスクを依頼する際は、範囲を慎重に定めてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整しましょう。生成 AI が加わっても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と、それが Copilot をどう導くかを確認しました。カスタム指示を実際に試した方は `.github/copilot-instructions.md` の効果を見たと思います。まだの場合は、ここで簡単に確認しましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認してください。後でその影響を確認できます。

GitHub の Web UI でリポジトリ内の次のファイルを開くか、Codespace を起動済みの場合はそちらで確認します。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターが `**/*.test.ts` ファイルにこれらの指示を適用することを確認します。

次のセクションで cloud agent に `Code lacks documentation` Issue を割り当てたら、作成されたプルリクエストに TSDoc のドキュメントコメント、TypeScript の規約、コメントヘッダーが反映されているか確認してください。後の演習でプルリクエストをレビューするときにも取り上げます。

## GitHub Copilot cloud agent の開発環境をセットアップする

コードの作成には、誰が作業する場合でも、適切な環境と初期セットアップが必要です。Copilot にタスクを割り当てる場合も同じで、Copilot はソフトウェアエンジニアのように作業します。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` で設定する[専用のセットアップワークフロー][setup-workflow]を作成すると、作業を始める前に環境をカスタマイズできます。必要な開発ツールや依存関係を利用できるようになります。演習の進行をスムーズにするため、ここではすでに設定済みです。単一の Astro アプリ用に、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザー、移行とシードが済んだ SQLite データベースを Copilot が利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot は操作用の独自トークンを受け取ります。セットアップ手順に必要な最小限の権限を設定してください。
    permissions:
      # セットアップ手順でリポジトリをクローンする場合（依存関係のインストールなど）は、`contents: read` 権限が必要です。クローンしない場合は、手順の完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js（アプリは Astro + Drizzle/libSQL に統合されています）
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

      # ビルドとテストにデータが必要なため、ローカルの SQLite データベースを移行してシードします。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub ワークフローと同じ形式ですが、いくつか重要な点があります。

- `copilot-setup-steps` というジョブが 1 つあります。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot の実行を待たずに、正常に動作するかテストするのに便利です。

## ドキュメントを追加する

ドキュメントが重要であることは誰もが理解していますが、多くのプロジェクトでは情報が古かったり、まったくなかったりします。このような技術的負債は放置されやすく、生産性を落とし、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成を得意としているため、cloud agent に任せるのに適した Issue です。バックグラウンドで必要なドキュメントを生成してもらい、後の演習で作業をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して Issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次のテキストを入力します。

    ```plaintext
    関数やメソッドには、必要に応じて TSDoc のドキュメントコメントを付けるという要件があります。しかし、最近の更新ではこの標準が守られていません。動作を明確にするドキュメントコメントが含まれるよう、既存のコードを更新してください。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエストを開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。プルリクエストが一覧に表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後に、Copilot が ToDo リストを作成したことを確認できます。

> [!NOTE]
> Copilot の ToDo リストがプルリクエストに表示されるまで、数分かかることがあります。Copilot は環境を作成して（前述のワークフローを実行し）、プロジェクトを分析して、問題に対処する方法を決めています。

13. リストと、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッションを表示する画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するために、ブラウザーを更新する必要がある場合があります。

16. セッションをリアルタイムでスクロールし、Copilot が問題を解決する様子を確認します。コードを調べて状態を理解し、適切な計画を考えて決定し、コードを作成するまでの流れを確認できます。

これには数分かかることがあります。Copilot cloud agent の主な目的は、ほかの作業に集中できるよう、タスクを非同期で実行することです。この利点を活用して、もう 1 つのタスクを cloud agent に割り当てた後、アプリケーションに機能を追加するコードを作成します。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の大きな利点は作業を分けられることです。デザインチームのために関連ゲームを追加するのに時間がかからないとしても、その時間をほかの作業に使えます。GitHub Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択して空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次のテキストを入力します。

    ```markdown
    ゲーム詳細ページに関連ゲームを表示し、ほかのゲームを見つけやすくしたいと考えています。デザインチームは UX を検討し、受け入れテストを行いたいと考えています。要件は次のとおりです。

   - `src/lib/` にデータアクセスヘルパーを追加し、指定したゲームを除いて、同じカテゴリに属するゲームを返す
   - ヘルパーを使って、ゲーム詳細ページに「関連ゲーム」セクションを表示する
   - 関連ゲームがない場合に対応する
   - 新しいヘルパーのユニットテストを作成する
   - PR を作成する前に、すべてのテストが成功することを確認する
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Copilot が作業を始めたことを示す 👀 が Issue の最初のコメントに表示されます。

![Copilot が Issue の作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組み始めました。GitHub Copilot cloud agent はソフトウェアエンジニアのように動作するため、常に監視する必要はありません。完了後にレビューできます。次はカスタムエージェントの作成と使用を確認します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。Cloud agent に Issue を割り当て、非同期で処理させることができます。技術的負債への対処、新機能の作成、コードの別フレームワークへの移行などに利用できます。

次の内容を学びました。

- コードを生成する環境をカスタマイズする。
- 操作を安全に行う方法を確認する。
- 範囲を明確にした Issue が重要であることを理解する。
- Issue を Copilot に割り当てる。

Cloud agent がバックグラウンドで作業する間に、カスタムエージェントの作成と利用に進みましょう。[Copilot cloud agent は MCP サーバーも利用できます][cloud-agent-mcp]。前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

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
