---
title: "Claude with Amazon Bedrock"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Amazon Bedrock, Claude API]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/claude-with-amazon-bedrock.md"
source_commit: "b19b0817eff05c9cb045598846395ac8324aad24"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Skilljar上でホストされている、Anthropicによる無料の技術コースで、Amazon Bedrockを通じてClaudeモデルを統合・デプロイする方法を開発者に教えます。Anthropicはこのコースを、AWS向けに作成された認定プログラムの一環として、まずAWS社員向けのトレーニングとして作成し、コース全体を誰でも受講できるように公開しています。"
  provider: "Anthropic"
  coursePrerequisites:
    - "Pythonプログラミングに習熟していること"
    - "AWSのサービスとAmazon Bedrockについての基本的な理解"
  teaches:
    - "[[DefinedTerm/prompt-engineering]]"
    - "[[DefinedTerm/prompt-evaluation]]"
    - "[[DefinedTerm/tool-use]]"
    - "[[DefinedTerm/retrieval-augmented-generation]]"
    - "[[DefinedTerm/extended-thinking]]"
    - "[[DefinedTerm/prompt-caching]]"
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "バックエンド開発者"
    - "MLエンジニア"
    - "DevOpsエンジニア"
    - "フルスタック開発者"
    - "テクニカルアーキテクト"
    - "自動化エンジニア"
  url: "https://anthropic-partners.skilljar.com/claude-in-amazon-bedrock"
---

Claude with Amazon Bedrockは、学習プラットフォームSkilljar上でホストされているAnthropicの技術コースで、AWS上のAmazon Bedrockを通じて利用するClaudeモデルを使ったアプリケーションの構築を扱います。Anthropicはこのコースを、AWS向けに作成された認定プログラムの一環として、コースページが「この種のものとしては初めて」と呼ぶAWS社員向けトレーニングとして立ち上げ、無料登録でコース全体を一般に提供しています。開発者は、Bedrock上のClaudeへの最初のリクエストから、ツール使用、検索拡張生成（RAG）、自律型エージェントまでを、AWSエコシステムの中で学びます。

## 対象者と前提

このコースは、AWS上でAIシステムを構築・運用するエンジニアを対象としています。

| 対象者 | コースページが示す重点 |
|---|---|
| バックエンド開発者 | 高度な言語モデル統合を必要とするAI搭載アプリケーション |
| MLエンジニア | 本番環境のRAGシステムと対話型AIパイプライン |
| DevOpsエンジニア | AWSインフラストラクチャでのClaudeモデルのデプロイと最適化 |
| フルスタック開発者 | 複雑なツール使用とエージェント機能を備えたアプリケーション |
| テクニカルアーキテクト | 検索、キャッシュ、パフォーマンスの要件を伴うスケーラブルなAIシステム |
| 自動化エンジニア | コード生成、デバッグ、タスク自動化のための自律型エージェント |

受講者には、Pythonに習熟していることと、AWSのサービスとAmazon Bedrockについての基本的な理解があることが求められます。冒頭のモジュールでは、APIリクエストを行えることも必要なスキルとして挙げています。

## 扱う内容

カリキュラムは以下のモジュールで構成されています。各モジュールは複数のレッスンから成り、ほとんどのモジュールはクイズで終わります。また、最初の3つの技術モジュール（API、プロンプト評価、プロンプトエンジニアリング）には演習も含まれます。

| モジュール | 主なトピック |
|---|---|
| コースの紹介 | AIの基礎からRAGやファインチューニングなどの高度な手法までのコース構成、前提条件、技術的なセットアップ、Claudeモデルの概要 |
| APIの利用 | boto3クライアントとモデルIDを使ったBedrockへのリクエスト、メッセージ履歴の管理によるマルチターン会話、システムプロンプト、temperature、メッセージのプリフィル、ストリーミング、停止シーケンスを使った構造化データ |
| プロンプト評価 | 評価ワークフロー、テストデータセットの生成、モデルベースとコードベースの採点、結果に基づくプロンプトの改善 |
| プロンプトエンジニアリング | 明確で直接的な指示、具体的なガイドライン、XMLタグによるプロンプトの構造化、例の提示 |
| ツール使用 | ツール関数とそのJSON Schemaの記述、ツール使用レスポンスの処理と結果の返送、複数ツールとバッチでのツール使用、ツールを使った構造化データ、テキストエディタツール |
| 検索拡張生成 | テキストのチャンク分割戦略、埋め込み、BM25による語彙検索、マルチ検索パイプライン、リランキング、コンテキスト検索 |
| Claudeの機能 | 拡張思考、画像とPDFのサポート、引用、[[DefinedTerm/prompt-caching\|プロンプトキャッシュ]]とそのルール |
| Model Context Protocol | MCPサーバーとクライアント、ツール・リソース・プロンプトの定義、サーバーインスペクター |
| エージェント | エージェントの基礎、[[SoftwareApplication/claude-code\|Claude Code]]のセットアップと利用、MCPサーバーによる拡張と複数インスタンスの並列実行、自動デバッグ、コンピュータ使用、効果的なエージェントの特性 |
| まとめ | モデルファミリー、APIの使い方、パラメータ、プロンプトエンジニアリングの振り返り、デプロイ前のテストの重要性、LLMオーケストレーションとエージェント型ワークフローの動向 |

このコースは[[DefinedTerm/model-context-protocol|Model Context Protocol]]（MCP）を、開発者が面倒な統合コードを書かなくても、Claudeにコンテキストとツールを提供する通信レイヤーとして説明しています。その位置付けでは、ツールはモデルが制御する関数、リソースはアプリケーションが制御するデータ、プロンプトはユーザーが起動する指示です。

## 受講者が身につけること

コースページは、受講者が身につけるべきスキルとして次のものを挙げています。Bedrock上のAnthropicモデルを使い、システムプロンプトを伴うマルチターン会話を行うこと。プロンプトを構造化された方法で構築・評価すること。関数呼び出しとバッチ処理のためにJSON Schemaでカスタムツールを設計すること。RAGパイプラインを構築すること。拡張思考、ビジョン、プロンプトキャッシュを設定すること。Claude Codeを自動デバッグとタスク実行に使うこと。クライアントアプリケーションでMCPのツール、リソース、プロンプトを実装すること。ストリーミング、temperature、構造化データ抽出を通じて推論を調整すること。そして、モデルベースとコードベースの採点を備えたプロンプト評価フレームワークを構築することです。

学習の確認は、ほとんどのモジュールの最後にあるクイズと、まとめの前の最終評価クイズで行われます。
