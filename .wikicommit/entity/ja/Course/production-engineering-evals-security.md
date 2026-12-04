---
title: "本番環境のエンジニアリング、評価、セキュリティ"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Claude認定資格]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/production-engineering-evals-security.md"
source_commit: "d2596fcf1b76ad0ea592bd9ed072fb7b3c417a96"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Claude Certified Developer - Foundations Prep Courseを構成する5つのコースのうち4つ目にあたる無料のコースで、開発環境で動作するエージェントを、実際の本番トラフィックの下でも持ちこたえることを示せるようにすることを扱う。"
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/production-engineering-evals-security"
---

Production Engineering, Evals & Security（本番環境のエンジニアリング、評価、セキュリティ）は、Claudeで構築したエージェントが開発環境を離れて実際の本番トラフィックにさらされた後も動作し続けるために何が必要かを扱う無料のコースです。[[Course/claude-certified-developer-foundations-prep-course|Claude Certified Developer - Foundations Prep Course]]を構成する5つのコースのうち4つ目にあたります。

## このコースが取り組む問題

このコースは、開発環境で動作するエージェントであっても本番環境では壊れることがある、という点から出発します。そうなる経緯として3つを挙げています。誰もテストしていなかった形の入力をシステムが受け取る場合、ピーク負荷時にレート制限に突き当たる場合、そしてエージェントに向けた指示を含む取得済みのページを読み込む場合です。このコースは、評価（eval）、トレーシング、障害への対処、コスト管理、セキュリティを通じてこのギャップを埋めるためのエンジニアリング上の判断力を教え、動作するプロトタイプを、構築した本人がレビューの場で正当性を説明できるものへと仕上げることを目指します。

## 受講後にできるようになること

掲げられている学習目標は次のとおりです。

- Claudeの機能について、デプロイする前に何をもって「完了」とするかを定義する評価スイートを書き、タスクに適した採点方法を選び、結果の正当性を説明できるよう、人間がラベル付けしたケースに照らして[[DefinedTerm/llm-as-judge|LLM-as-judge]]による採点を較正する。
- ユニット、機能、結合、エンドツーエンドの各レベルでリグレッションを検出するテストとトレーシングの層を構築する。
- リトライ可能なエラーと終端的なエラーを見分けることで、アプリケーションを本番環境の障害に対して回復力のあるものにする。
- 各呼び出しを計装し、タスクが必要とする場合にのみ並列エージェントを使うことで、作業が協調する複数のエージェントに分散されている場合も含め、システムをコスト、レイテンシ、信頼性の予算内に収める。
- プロンプトインジェクション、ジェイルブレイク、信頼できない入力、スコープを限定したアイデンティティ、露出したシークレット、データ境界に関して統合を防御し、デプロイがセキュリティやコンプライアンスのレビューを乗り越えられるようにする。
