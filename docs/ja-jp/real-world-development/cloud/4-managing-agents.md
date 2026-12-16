---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、Copilot cloud agent にユーザー体験の改善と機能追加に関する3つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[agents ページ][agents-page]など、複数のツールで管理できます。この mission control では、オープンな pull request (PR) があるすべてのエージェントタスクを確認できます。実行された操作を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次の作業を行います。

- agents ページを使って cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加するよい機会だと気付きました。サイトのスタイル更新と切り替え機能を追加しているため、同時に実装するのが合理的です。ハイコントラストに加えてライトモードも追加するよう、エージェントの作業を方向付けます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。割り当てたタスクとして、次の項目が表示されます。
    - コードベースのドキュメントの更新
    - ゲームを変更する API の生成
    - Web サイトへのハイコントラストモードの追加
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。たとえば、リポジトリのチェックアウト、作業環境の作成、MCP サーバーのセットアップ、割り当てられたタスクを完了するための各種操作が表示されます。

> [!NOTE]
> 表示される具体的な手順は、Copilot の作業状況と採用した方法によって異なります。

4. 右側に表示される PR ペインも確認してください。PR と変更されたファイルを見て、さらに作業を監視できます。

## cloud agent に指示を追加する

実行中のタスクを確認したので、ハイコントラストモードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![Mission control にあるアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが表示されるまで数分間セッションを確認します。作業開始後は、次の手順で追加の指示を送れます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Agents ページで、作業中の cloud agent に指示を送るダイアログを強調表示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が指示を受け取り、作業計画に追加したことを確認します。

## Copilot に作業を続けてもらう

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で作業していた手順が終わった後に、新しい要件を計画に組み込みます。

これにも数分かかります。その間に、これまでに学んだことや確認したことを振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視して方向付けるための中心的な場所、Copilot agents ページについて学びました。ここでは、進行中と完了済みのタスクを追跡し、実行中の作業を確認して、進行中のタスクに追加の指示を送れます。

このレッスンでは、次のことを学びました。

- mission control と agents ページを使って cloud agent のタスクを監視した。
- 進行中のセッションに追加の機能を依頼した。

Copilot がアクセシビリティ機能を実装したら、次は Copilot が作成した pull request を[反復的に改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
