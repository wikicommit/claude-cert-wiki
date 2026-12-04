---
title: "Claude on Google Cloud"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Google Cloud, Claude API]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/claude-on-google-cloud.md"
source_commit: "b19b0817eff05c9cb045598846395ac8324aad24"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Google Cloud上でClaudeモデルを統合・デプロイする方法を、基本的なAPIリクエストからツール使用、検索拡張生成、Model Context Protocolを経て、エージェントとワークフローまで扱う無料の技術コース。"
  coursePrerequisites:
    - "Pythonプログラミングに習熟していること"
    - "Google Cloud Platformの使用経験"
    - "JSONデータ構造の理解"
  teaches:
    - "[[DefinedTerm/prompt-evaluation]]"
    - "[[DefinedTerm/prompt-engineering]]"
    - "[[DefinedTerm/tool-use]]"
    - "[[DefinedTerm/retrieval-augmented-generation]]"
    - "[[DefinedTerm/prompt-caching]]"
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "バックエンド開発者"
    - "フルスタックエンジニア"
    - "MLエンジニア"
    - "DevOpsの専門家"
    - "テクニカルアーキテクト"
    - "他のLLMプロバイダーから移行する開発者"
    - "ドキュメント処理、コード生成、自動化のワークフローに取り組むエンジニア"
  url: "https://anthropic-partners.skilljar.com/claude-with-google-vertex"
---

Claude on Google Cloudは、Google Cloud上でAnthropicのモデルを扱うための無料の技術コースです。開発者がVertex AI上のAPIを通じてClaudeを呼び出し、さらにそれを使って本番運用に耐えるアプリケーションを構築する方法を教えます。扱う内容は、プロンプトの評価とエンジニアリング、ツール使用、検索拡張生成（RAG）、Model Context Protocol（MCP）、Claude Codeとコンピューター使用（computer use）、エージェントベースのワークフロー、そしてパフォーマンスの最適化です。

## 対象者と前提

このコースは幅広い開発者層を対象として挙げています。

| 対象者 | コースページが示す重点 |
|---|---|
| バックエンド開発者 | AIを活用したAPIとサービス |
| フルスタックエンジニア | アプリケーションへのLLM機能の統合 |
| MLエンジニア | 本番環境のAIシステム |
| DevOpsの専門家 | Claudeを用いた実装のデプロイとスケーリング |
| テクニカルアーキテクト | AIで強化されたシステムアーキテクチャ |
| 他のLLMプロバイダーから移行する開発者 | Claudeへの切り替え |
| ドキュメント処理、コード生成、自動化に携わるエンジニア | それらのワークフロー |

受講者には、Pythonに習熟していること、Google Cloud Platformの使用経験があること、JSONデータ構造を理解していることが求められます。

## 扱う内容

カリキュラムは次のモジュールで構成されています。

| モジュール | 主なトピック |
|---|---|
| Introduction | Anthropicの概要とClaudeモデルの概要 |
| Accessing Claude with the API | Vertex AIのセットアップ、リクエストの送信、マルチターンの会話、システムプロンプト、temperature、レスポンスのストリーミング、モデル出力の制御、構造化データ |
| Prompt evaluation | 典型的な評価（eval）のワークフロー、テスト用データセットの生成、評価の実行、モデルベースとコードベースの採点 |
| Prompt engineering techniques | 明確かつ直接的であること、具体的であること、XMLタグによる構造化、例の提示 |
| Tool use with Claude | ツール関数とスキーマ、メッセージブロックの処理とツール結果の送信、ツールを使ったマルチターンの会話、複数のツールの使用、バッチツール、構造化データのためのツール、テキスト編集ツール、Web検索ツール |
| Retrieval Augmented Generation | テキストのチャンク分割、埋め込み、RAGの全体的な流れ、BM25による字句検索、マルチインデックスのパイプライン、リランキング、コンテキスト検索（contextual retrieval） |
| Features of Claude | 拡張思考、画像とPDFのサポート、引用、[[DefinedTerm/prompt-caching\|プロンプトキャッシュ]]とそのルール |
| Model Context Protocol | MCPクライアント、MCPによるツール・リソース・プロンプトの定義、サーバーインスペクター、クライアントの実装 |
| Anthropic apps – Claude Code and computer use | [[SoftwareApplication/claude-code\|Claude Code]]のセットアップと使用、MCPサーバーによる拡張、並列化、自動デバッグ、コンピューター使用の仕組み |
| Agents and workflows | 並列化・チェイニング・ルーティングのワークフロー、エージェントとツール、環境の確認、ワークフローとエージェントの比較 |

ほとんどのモジュールはクイズで終わり、コースは最終評価のクイズとまとめで締めくくられます。

## 受講者が身につけること

コースページによると、受講者は次のことができるようになるとされています。Google Cloud上でClaudeモデルをセットアップし設定すること。マルチターンの会話とコンテキストを扱うこと。プロンプトを設計し、体系的なテストと自動採点で評価すること。XMLタグによる構造、例、出力の制御を通じてプロンプトエンジニアリングを適用すること。Claudeが外部の関数やAPIを呼び出せるようにするツール使用の実装を構築すること。チャンク分割、埋め込み、BM25検索、コンテキスト検索を用いたRAGパイプラインを開発すること。画像認識（vision）、PDF処理、引用の生成、プロンプトキャッシュを活用すること。[[DefinedTerm/model-context-protocol|Model Context Protocol]]を実装して独自のツール、リソース、プロンプトテンプレートを作成すること。自動化された開発タスクのためのClaude Codeや、UI自動化のためのコンピューター使用を含むAnthropic Appsを設定しデプロイすること。そして、並列化、チェイニング、ルーティングを用いたエージェントベースのワークフローを設計すること。
