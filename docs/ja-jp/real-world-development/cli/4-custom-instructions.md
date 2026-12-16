---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を扱うとき、コンテキストは重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスを Copilot が利用できるようにします。[指示ファイル][instruction-files]には、作成してほしいコードだけでなく、その構成方法も記述します。フィルター機能を作成したので、Copilot が参照した指示を確認し、ドキュメント標準を追加して、その指示をコードに適用します。

このレッスンでは、次の作業を行います。

- リポジトリの指示とパス固有の指示ファイルがエージェントに適用される仕組みを確認する。
- コーディング標準に従うよう指示ファイルを更新する。
- 指示ファイルがコードに与える効果を確認する。

## シナリオ

優れた開発組織と同様に、Tailspin Toys にも開発プラクティスのガイドラインと要件があります。内容は次のとおりです。

- コメントはコードを言い換えるのではなく、意図や自明ではない判断を説明する。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で記載し、注入可能な `db` 引数があればそれも説明する。
- 再利用可能な Astro コンポーネントには `Props` の契約を文書化し、関連コードが変わったらコメントも最新に保つ。
- 既存のフォーマットと lint のガイダンスを保持する。

指示ファイルを使うと、示されたプラクティスに沿ってタスクを実行するために必要な情報を Copilot に提供できます。

## 指示ファイル

カスタム指示を使うと、Copilot にコンテキストと設定を提供でき、コーディングスタイルや要件をより正確に理解させることができます。希望するコーディング規約、ライブラリ、コードに含めるコメントの種類などを指定して、関連性の高い提案やコードスニペットを得られます。リポジトリ全体に適用する指示も、特定の種類のファイルに適用する指示も作成できます。

指示ファイルには2つの種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送信される単一の指示ファイルです。Copilot の多くのリクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` ファイルには、特定の言語、ファイル種類、タスクに関するガイドラインを記載します。

> [!NOTE]
> ほかの指示形式やサポート状況は環境によって異なります。特定の形式を利用する前に、[カスタム指示のサポートリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、作業を始めやすいよう指示ファイルがすでに含まれています。変更を加える前に既存の内容を確認し、指示の影響を確認します。

1. Codespace に戻ります。
2. Codespaces エディターでターミナルではなく `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。この指示はリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、指示を適用するファイルを決める glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルとプロジェクトの既存ファイルへのリンクを確認します。

## チームのガイダンスに合わせて指示ファイルを更新する

既存の指示はよい出発点ですが、追加のルールが必要です。新しく生成する TypeScript に TSDoc コメントを追加するため、中心となる `copilot-instructions.md` を編集します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します (35行目付近)。
2. 次の行を最後の箇条書きとして追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。フィルター機能のコンテキストを保ったまま、新しい指示を読み込むため会話をいったん終了し、再開します。

1. フィルター機能の会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動的に保存します。
2. リポジトリの `game-filters-cli` ブランチから保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルター機能の会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に新しいガイダンスを適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントがコードの内容を正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルを読み込む仕組みを確認し、新しい標準を機能に適用しました。具体的には、次の作業を行いました。

- リポジトリの指示とパス固有の指示ファイルを確認した。
- コーディング標準に従うよう指示ファイルを更新した。
- 指示ファイルがコードに与える効果を確認した。

次は、lint とテストを一貫して実行するために、[再利用可能な quality-checks スキルをカスタマイズして実行します][next-lesson]。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート][custom-instructions-support]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot - 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
