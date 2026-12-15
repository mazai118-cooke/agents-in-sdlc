---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連のワークフローで GitHub Copilot CLI を使いました。次の操作を行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、用意されている絞り込み Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- 絞り込み Issue から始め、Plan モードで方針を決め、Autopilot モードで構築して、Interactive モードでレビューしました。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックに使いました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーで絞り込み機能を確認しました。
- 品質保証 (QA) のカスタムエージェントを作成して選び、要件、テスト範囲、スキルの結果、ブラウザーの検証結果を評価しました。
- 絞り込み機能全体をレビューし、Agent Merge による PR のマージを許可しました。
- コンテキスト、モデル、共有、任意のクラウド委任に使えるスラッシュコマンドを確認しました。

## 作成したもの

ワークショップでは、更新済みの `main` からそれぞれ別のブランチを作成し、2 つの PR を行います。

1. **星評価**: ゲームカードに既存の `starRating` と、評価がない場合の状態を表示します。
2. **絞り込みと品質確認のワークフロー**: 絞り込み機能を実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズして、QA プロファイルと関連テストを作成します。

絞り込みの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの変更を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルでは、単体テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。QA エージェントは、PR を作成する前に、要件とテスト範囲のレビューをこれらの結果に加えて確認しました。

追加するテストは、実際に不足している部分を補うものである必要があります。QA の実行で新しいテストが不要と判断されることもあります。マージを許可する前に、コードと検証結果を確認し、変更後は影響する検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業の内容を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。指示は規約を定め、スキルは繰り返し実行するタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに応じて**モードとモデル**を選びます。実装前に方針を検討するときは **Plan**、変更に関与し続けたいときは **Interactive**、範囲が明確なタスクには **Autopilot** を使います。通常の編集では高速なモデルを、複雑な作業では高性能なモデルを選びます。

インフラストラクチャと同じように、コンテキストも重要です。*何を*、*なぜ*、*どのように*作るのかを明確に説明すると、結果が大きく変わります。

## さらに試す

主要なワークフローを学びました。Copilot CLI には、ほかにも役立つ機能があります。

- `/review` を使い、コードレビューエージェントに変更を分析してもらいます。
- `/rubber-duck` を使い、問題について相談し、別の視点を得ます。
- `/fleet` を使い、独立したサブタスクを並行して調整します。
- `/worktree` を使い、別のタスクを分離します。
- `/delegate` を使い、タスクを Copilot cloud agent に送信します。

## 次のステップ

ツールの使い方を上達させるには、使い続けるのが一番です。製品コード、趣味のコード、何年も作りたいと思っていた小さなアプリなどで活用してください。チームで学んだことを共有し、他の人からも学びましょう。必要に応じてドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。他の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
