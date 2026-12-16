---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2つの pull request、再利用可能なカスタマイズ、参考資料を振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローを実践しました。次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、あらかじめ用意されたフィルター機能の Issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果をレビューして、最初の pull request (PR) を手動でマージしました。
- フィルター機能の Issue から開始し、Plan モードでアプローチを定義し、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 品質保証 (QA) 用カスタムエージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの証拠を評価しました。
- フィルター機能の変更全体をレビューし、その PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、オプションの cloud agent への委任に使うスラッシュコマンドを確認しました。

## 作成したもの

このワークショップには、それぞれ更新済みの `main` から作成した別々のブランチで進める、2つの PR の節目があります。

1. **星評価:** 既存の `starRating` と未評価であることを示す表示を、ゲームカードに追加します。
2. **フィルター機能と品質ワークフロー:** フィルター機能を実装し、指示を更新してその内容を機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを作成します。

フィルター機能の計画から PR の作成まで、同じ会話とブランチを使用しました。ワークショップを簡潔に進めるため、すべての作業を1つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザーでの確認、MCP を介した Copilot のブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA は PR の前にこれらの結果と要件、テストカバレッジのレビューをまとめました。

追加するテストは、実際に不足しているカバレッジを補うものである必要があります。QA の実行で追加テストが不要と判断されても問題ありません。マージを許可する前に、コードと検証結果をレビューしてください。変更後は、影響を受ける検証結果を更新します。

## ベストプラクティス

Copilot に与えるコンテキストとツールが作業の内容を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。これらのカスタマイズは複数の会話で再利用し、チームのニーズに合わせて調整できます。指示は標準を定め、スキルは繰り返し実行できるタスクを説明し、カスタムエージェントは専門家の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った**モードとモデル**を選びます。作成前にアプローチを検討するには **Plan**、対象を絞った変更を自分で確認しながら進めるには **Interactive**、範囲が明確なタスクを進めるには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じく、コンテキストも重要です。*何を*作成するのか、*なぜ*必要なのか、*どのように*作るのかを明確に説明すると、結果は大きく変わります。

## さらに確認する機能

中心となるワークフローを学びました。Copilot CLI のほかの機能も確認してみましょう。

- `/review` でコードレビューエージェントに変更を分析させる。
- `/rubber-duck` で問題を相談し、別の視点を得る。
- `/fleet` で独立したサブタスクを並列に進める。
- `/worktree` で別のタスクを分離する。
- `/delegate` でタスクを Copilot cloud agent に送信する。

## 次のステップ

ツールの使い方を上達させるには、実際に使い続けるのが一番です。本番コード、趣味のコード、何年も作りたいと思いながら手を付けていなかった小さなアプリなどで活用してみてください。学んだことをチームで共有し、ほかのメンバーの経験からも学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys をさらに拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。ほかの環境については、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
