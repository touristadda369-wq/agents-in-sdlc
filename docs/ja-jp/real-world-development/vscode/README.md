---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段のコードエディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で Copilot Chat の agent mode を使い、MCP を通じて外部ツールに接続し、カスタム エージェントを活用します。IDE を離れずに作業でき、Copilot はファイル、ターミナル、問題の全体を確認できます。

まずカスタム指示を追加し、Copilot がその指示に従うことを確認します。次に agent mode を使って、UI、データ層、テストにまたがるフィルタリング機能を構築します。続いて Playwright MCP サーバーを接続し、プルリクエストを作成する前に Copilot にブラウザーで機能をテストしてもらいます。最後に、アクセシビリティ作業向けのカスタム エージェントをレビューして活用し、エディターを離れずに Copilot の変更を監視、誘導しながら改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成します |
| [1. カスタム指示][ex1] | コンテキスト | VS Code でカスタム指示を追加して確認します |
| [2. Agent mode][ex2] | コード生成 | agent mode でフィルタリング機能を構築します |
| [3. Playwright を使った MCP][ex3] | 外部ツール | Playwright MCP サーバーを使って、ブラウザーで機能をテストします |
| [4. カスタム エージェント][ex4] | 特化型エージェント | カスタム エージェントを確認して活用します |
| [5. エージェントの管理][ex5] | 監視 | エージェント セッションを監視し、誘導します |
| [6. 反復][ex6] | レビュー | Copilot の作業をローカルでレビューし、次の手順を選びます |
| [省略可能: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit を使う 3 つのモジュールで、モデルを準備し、エージェントをデプロイしてサイトに接続します |

## 前提条件

このワークショップを始める前に、次の項目を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを利用できる GitHub アカウント
- [ ] GitHub Codespaces を利用できること

> [!TIP]
> 有料プランを利用していない場合、認定を受けた学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使うエージェント、MCP、コードレビュー、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

[callout-student-plan-education]: https://github.com/education/students

## はじめに

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
