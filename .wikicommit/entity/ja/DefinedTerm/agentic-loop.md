---
title: "エージェントループ"
type: "schema:DefinedTerm"
lang: ja
tags: [エージェント, Claude API]
translated_from: ".wikicommit/entity/en/DefinedTerm/agentic-loop.md"
source_commit: "6e6144dd408dc5ac01dfeab40c56f0211e2f0d2a"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"
review_status: pending

properties:
  description: "ツールを使う Claude エージェントの制御ループ。リクエストを送信し、stop_reason を確認し、Claude が求めたツールを実行してその結果を追加する、という流れを Claude がターンを終えるまで繰り返す。"
---

エージェントループとは、Claude エージェントが複数のターンにわたってツールを呼び出しながら、タスクを自律的に遂行できるようにする制御フローである。各パスでは、会話を Claude に送信し、応答が停止した理由を調べ、Claude が求めたツールがあれば実行し、次のリクエストの前にその結果を会話に追加する。[[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]] の試験ガイドは、このようなループの設計と実装を、最大のドメインである Agentic Architecture & Orchestration（エージェントアーキテクチャとオーケストレーション）の最初のタスクステートメントとしている。

## ループの進み方

ガイドはこのライフサイクルを 4 つのステップで説明している。

1. Claude にリクエストを送信する。
2. 応答の `stop_reason` を調べる。`"tool_use"` は Claude がツールの実行を求めていることを、`"end_turn"` は Claude が処理を終えたことを意味する。
3. ツールが要求された場合は、それを実行する。
4. Claude が次の行動を推論できるように、ツールの結果を会話履歴に追加し、次のリクエストを送信する。

ループは `stop_reason` が `"tool_use"` である間は続き、`"end_turn"` になると終了する。反復のあいだに結果が追加されるため、新しいリクエストにはそれぞれツールが返した内容が含まれ、モデルの次の判断はその情報を踏まえたものになる。

## モデル主導の判断と固定された手順

エージェントループでは、Claude は目の前のコンテキストに基づいて次にどのツールを呼び出すかを決める。ガイドはこれを、順序があらかじめ決められている事前設定の決定木や固定されたツール手順と対比している。手順の順序が厳格な業務要件である場合 — ガイドの例は、どの返金よりも先に顧客の本人確認を行うこと — には、プロンプトの指示だけではなおときどき失敗するため、フックや前提条件ゲートを使ってその順序をコードで強制することを推奨している。

## よくある誤り

ガイドは、ループがいつ完了したかを判断する際のアンチパターンを 3 つ挙げている。いずれも `stop_reason` の確認を別のものに置き換えてしまうものである。

- Claude の返答に含まれる自然言語の合図を解析して、停止するかどうかを決める。
- 任意の反復回数の上限を、停止の主な手段として頼る。
- アシスタントのテキストが存在することを、タスク完了のしるしとみなす。

ガイドの最初の準備演習では、受験者に `stop_reason` を確認して `"tool_use"` と `"end_turn"` の両方を正しく扱うループを構築させる。あわせて、構造化されたエラーを返すツールと、業務ルールを強制するフックも作成させる。
