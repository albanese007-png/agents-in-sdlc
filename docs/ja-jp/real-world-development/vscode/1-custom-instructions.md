---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で行う必要がある場合は、Copilot がその指針を参照できるようにします。Copilot に特定のコンテキストを伝える方法はいくつかあります。特に重要なのは[指示ファイル][instruction-files]です。指示ファイルを使うと、コード生成で「何を」するかだけでなく、「どのように」作業するかも伝えられます。

この演習では、次の操作を行います。

- リポジトリのカスタム指示とパスを対象とする指示ファイルを使って、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- 現在の指示を使って、フィルタリング機能の最初のデータスライス（出版社ヘルパー）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じプロンプトをもう一度実行し、生成コードに新しい標準が反映されることを確認します。
- 指示の変更とフィルタリング機能を `main` にコミットし、次の演習で Copilot が更新されたガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合もあります。Copilot の動作は確定的ではありません。この演習では、指示を更新した後の動作の**傾向**を確認します。生成結果が一字一句同じになることを期待する必要はありません。

## 指示ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発プロセスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには必ずユニットテストを用意します。
- UI はダークモードにし、現代的な見た目にします。
- コードには TSDoc のドキュメントコメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使い、Copilot がこれらの開発方針に沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件に関するコンテキストと希望を Copilot に伝えられます。より適切な提案やコードスニペットを得るために、好みのコーディング規約やライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用する指示と、特定のタスクやファイルの種類だけを対象とする指示を作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送られる単一の指示ファイルです。技術スタック、構築中のものの概要、ベストプラクティスなど、Copilot に送る多くのリクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に使う指示ファイルです。TypeScript や Astro などの言語や、UI コンポーネントやユニットテストの作成といったタスクのガイドラインを記載できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat でのコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示ファイルと、`applyTo` フロントマターで対象を指定した `*.instructions.md` ファイルの両方を使ってコードを生成します。
>
> GitHub Copilot は、AGENTS.md や CLAUDE.md など、ほかの規格に基づく指示ファイルにも対応しています。[対応する指示ファイル][custom-instructions-support]を確認してください。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成方法を詳しく説明することは、この演習の範囲外です。ただし、サンプルプロジェクトの例から、一般的な方法を確認できます。

- `copilot-instructions.md` には、構築するものの説明、プロジェクトの構造、全体に適用するコーディング標準など、プロジェクトレベルの指針を記載します。
- `*.instructions.md` には、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイルの種類や、特定のタスクに関する指針を記載します。
- 自然な言葉で、明確な指示を書きます。コードの良い例と悪い例を示してください。

指示ファイルの作り方に決まった正解はありません。AI の使い方と同様に、プロジェクトで試しながら最適な方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルを用意しましょう。このプロジェクトのファイルを確認すると、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの指示が見つかります。
>
> Copilot に指示ファイルを作成してもらうこともできます。利用する画面によって方法は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。詳細は、該当する画面のレッスンで説明します。
>
> テンプレートやひな形を探していますか？指示ファイル、カスタムエージェントなどのリソースをまとめた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、すぐに利用できる指示ファイルがすでに含まれています。変更を加える前に、どのようなファイルがあるか確認しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡単な説明とコーディングガイダンスを確認します。これらの指示は、このリポジトリで Copilot を使うすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開いて、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが glob を設定し、指示の適用先となるファイルを決めます。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルやプロジェクトの既存ファイルへのリンクを確認します。大きな指示セットを小さく再利用可能なファイルに分け、Copilot が参考にできる例を示せます。

## 変更用のブランチを作成する

ここではベストプラクティスに従い、作業用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドを実行して、新しいブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めてください。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム指示の効果を確認するため、まずは現在の指示ファイルを使ってプロンプトを送信します。後で指示を更新したら、同じプロンプトをもう一度送信して違いを確認します。

1. 前の演習で使ったエディタータブを閉じ、Copilot に必要なコンテキストだけを渡します。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に知らせます。
3. Chat ビューのエージェント選択メニューで **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択メニューを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   src/lib/publishers.ts を作成または更新し、各出版社の名前と ID を返すデータアクセスヘルパーを追加してください。ファイルを変更してください。
   ```

5. Copilot はプロジェクトを調べてコードを変更します。通常、ヘルパーファイルとそのテストに変更を加えます。
6. 提案されたヘルパーが、最初の引数に `db` クライアントを受け取り、型付きの出版社配列を返す関数であることを確認します。これは `.github/instructions/drizzle.instructions.md`（`src/lib/*.ts` に適用されます）のデータレイヤー規約に基づいています。
7. 提案されたコードに TSDoc のドキュメントコメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot の動作は確定的ではないため、指示がなくてもドキュメントコメントを追加する可能性があります。その場合も問題ありません。この演習では、指示を更新した後に動作が**一貫して改善すること**を確認します。

## チームの新しい標準を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクトレベルの情報を提供します。コードの提案を改善するために、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準は記載されていますが、インラインドキュメントに関するルールがありません。そのため、生成されたヘルパーにドキュメントコメントがありませんでした。
3. 既存の標準の直後に、次の Markdown を追加します。Copilot にファイルコメントヘッダーと TSDoc のドキュメントコメントを追加するよう指示します。

   ```markdown
   - エクスポートする関数には、目的、パラメーター、戻り値を説明する TSDoc コメントを付けてください。
   - import 文やコードの前に、ファイルの目的を説明するコメントブロックを追加してください。
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、指示ファイルはリポジトリレベル（`.github/copilot-instructions.md`）で作成して全体に適用することも、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` として作成することもできます。追加したドキュメントコメントのルールのようなプロジェクト全体の標準には、リポジトリレベルの指示ファイルが適しています。

## 同じプロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をクリアします。
2. `src/lib/publishers.ts` をもう一度開き、Copilot が正しいファイルに注目できるようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   src/lib/publishers.ts を作成または更新し、各出版社の名前と ID を返すデータアクセスヘルパーを追加してください。ファイルを変更してください。
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準を Copilot に伝え、次の演習で利用する実際のコードに適用できました。

## 指示とブランチをコミットしてプッシュする

指示ファイルは、ほかのアセットと同じようにソース管理で管理します。変更をコミットして、ブランチをリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルウィンドウを開きます。
2. ターミナルで次のコマンドを実行し、指示の変更とヘルパーの変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. ターミナルで次のコマンドを実行し、指示の変更とヘルパーの基盤に関して Copilot が変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加変更が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 次のコマンドでブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、指示の標準に関するバックログの Issue と関連付けてプルリクエストを作成します。手動で作成することもできますが、プロジェクトに接続されている GitHub ツールを使い、Copilot に作成してもらいましょう。Issue を検索して、Issue をクローズする PR を作成し、マージするよう依頼します。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、この演習が初めてです。プロジェクトテンプレートには GitHub ツールがすでに設定されているため、追加のセットアップは必要ありません。Copilot が初めてツールを使うときに、VS Code で GitHub へのサインインを求められることがあります。画面の案内に従って許可してください。この接続の仕組み（Model Context Protocol）については、後の演習で学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択メニューで **Agent** が選ばれていることを確認します。
3. 指示ファイルの更新と、新しい出版社ヘルパーの基盤の両方を説明する PR を現在のブランチから作成するよう、Copilot に依頼します。

   ```
   指示ファイルの更新に関する Issue を探してください。現在のブランチから PR を作成し、その Issue をクローズすることを説明に含めてください。また、今後のフィルタリング作業に向けて出版社ヘルパーの基盤も追加したことを記載してください。
   ```

4. Copilot が GitHub の操作を行う許可を求めたら、コマンドを確認して、適切な場合は **Allow** を選択します。
5. PR が作成されたら、Copilot に PR をマージし、ローカルのブランチを `main` に戻すよう、次のプロンプトを送信します。

   ```
   PR を main にマージしてください。その後、ローカルで main に戻り、最新のコードを pull して最新の状態にしてください。
   ```

6. Copilot が GitHub の操作やシェルコマンドを実行する許可を求めたら、コマンドを確認して、適切な場合は **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成してマージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを読み込む方法を確認し、VS Code の Copilot Chat で次の操作を行いました。

- コード生成プロンプトを送信し、*既存の*指示で Copilot が何を生成するかを確認しました。
- `.github/copilot-instructions.md` に新しいリポジトリ標準を追加しました。
- 同じプロンプトをもう一度送信し、提案されたコードに新しい標準が適用される様子を確認しました。
- 指示の変更とヘルパーの基盤を `main` にコミットし、次の演習で利用できるようにしました。

次は [agent mode][next-lesson]で指示を活用し、Copilot にコードベース全体にまたがる新機能を追加してもらいます。

## リソース

- [GitHub Copilot をカスタマイズするための指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
