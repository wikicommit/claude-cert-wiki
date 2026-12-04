---
title: "Building with the Claude API"
type: "schema:Course"
lang: ja
tags: [Anthropicのコース, Claude API]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/building-with-the-claude-api.md"
source_commit: "b19b0817eff05c9cb045598846395ac8324aad24"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Anthropic APIを使ってClaudeをアプリケーションに組み込む方法を開発者に教える無料のビデオコース。基本的なリクエストやプロンプト評価から、ツール使用、検索拡張生成（RAG）、Model Context Protocolを経て、エージェントベースのアーキテクチャまでを扱う。"
  coursePrerequisites:
    - "Pythonプログラミングに習熟していること"
    - "JSONデータの扱いに関する基本的な知識"
  teaches:
    - "[[DefinedTerm/prompt-evaluation]]"
    - "[[DefinedTerm/prompt-engineering]]"
    - "[[DefinedTerm/tool-use]]"
    - "[[DefinedTerm/retrieval-augmented-generation]]"
    - "[[DefinedTerm/extended-thinking]]"
    - "[[DefinedTerm/prompt-caching]]"
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "バックエンド開発者"
    - "フルスタックエンジニア"
    - "データエンジニア"
    - "DevOps担当者"
    - "テクニカルアーキテクト"
    - "AI/MLアプリケーション開発へ移行するソフトウェアエンジニア"
    - "チャットボット、バーチャルアシスタント、コンテンツ生成ツールに取り組む開発者"
  url: "https://anthropic-partners.skilljar.com/claude-with-the-anthropic-api"
---

Building with the Claude APIは、Anthropic APIを通じてClaudeをアプリケーションに組み込む方法を扱う無料のビデオコースである。基本的なAPI操作やプロンプトの技法から、ツール統合、AIを活用したシステムのアーキテクチャパターンまでを、実践的な演習と具体例を用いて学ぶ。その過程で、対話型AI、検索拡張生成（RAG）、自動化されたワークフロー、そしてテキスト・画像・ドキュメントを処理するClaudeの能力を取り上げる。

## 対象者と前提知識

| 対象者 | コースページが示す重点 |
|---|---|
| バックエンド開発者 | AIを活用したAPIとサービス |
| フルスタックエンジニア | Webアプリケーションにおける対話型AI |
| データエンジニア | ドキュメント処理とナレッジ検索システム |
| DevOps担当者 | AIの支援によるワークフローの自動化 |
| テクニカルアーキテクト | スケーラブルなAI統合システム |
| ソフトウェアエンジニア | AI/MLアプリケーション開発への移行 |
| 開発者 | チャットボット、バーチャルアシスタント、コンテンツ生成ツール |

受講者は、Pythonに習熟しており、JSONデータの扱いについて基本的な知識を持っている必要がある。

## 扱う内容

| モジュール | 主なトピック |
|---|---|
| Introduction | Anthropicの概要とClaudeモデルの概要 |
| Accessing Claude with the API | APIキーの取得、リクエストの送信、マルチターン会話、システムプロンプト、temperature、レスポンスのストリーミング、構造化データ |
| Prompt evaluation | 典型的な評価（eval）ワークフロー、テストデータセットの生成、評価の実行、モデルベースおよびコードベースの採点 |
| Prompt engineering techniques | 明確かつ直接的に書く、具体的に書く、XMLタグによる構造化、例の提示 |
| Tool use with Claude | ツール関数とスキーマ、メッセージブロックの処理とツール結果の送信、ツールを使ったマルチターン会話、複数ツールの使用、きめ細かなツール呼び出し、テキスト編集ツール、Web検索ツール |
| RAG and Agentic Search | テキストのチャンク分割、埋め込み、RAGの全体フロー、BM25による語彙検索、マルチインデックスパイプライン |
| Features of Claude | 拡張思考、画像とPDFのサポート、引用、[[DefinedTerm/prompt-caching\|プロンプトキャッシュ]]とそのルール、コード実行とFiles API |
| Model Context Protocol | MCPクライアント、MCPによるツール・リソース・プロンプトの定義、サーバーインスペクター、クライアントの実装 |
| Anthropic apps – Claude Code and computer use | [[SoftwareApplication/claude-code\|Claude Code]]のセットアップと使用、MCPサーバーによる拡張 |
| Agents and workflows | 並列化・チェイニング・ルーティングのワークフロー、エージェントとツール、環境の調査、ワークフローとエージェントの比較 |

ほとんどのモジュールは小テストで締めくくられ、いくつかのモジュールには演習が含まれる。コースの最後には最終評価とまとめがある。

## 受講者が身につけること

コースページは次の成果を挙げている。APIキーの管理やリクエストの設定を含む、APIのセットアップと認証。正しいメッセージ形式とコンテキスト処理によるシングルターンおよびマルチターンの会話。システムプロンプト、temperature、レスポンスのストリーミング、構造化された出力形式によるモデルの制御。生成したテストデータセットと自動採点を用いたプロンプト評価ワークフローの設計と実行。XMLタグ、例、明確な指示によるプロンプトエンジニアリングの実践。カスタムツール、バッチ処理、Web検索によるClaudeの拡張。チャンク分割、埋め込み、BM25検索、コンテキスト検索（contextual retrieval）を用いたRAGシステムの構築。拡張思考、画像分析、PDF処理、引用生成の活用。API利用を効率化しレイテンシを削減するためのプロンプトキャッシュの活用。ツールとリソースの標準化された統合のための[[DefinedTerm/model-context-protocol|Model Context Protocol]]（MCP）サーバーとクライアントの開発。自動化された開発タスクのためのClaude CodeやUI自動化のためのcomputer useを含む、Anthropic Appsのデプロイ。そして、並列化・チェイニング・ルーティングのワークフローを用いたエージェントベースのシステムの設計。
