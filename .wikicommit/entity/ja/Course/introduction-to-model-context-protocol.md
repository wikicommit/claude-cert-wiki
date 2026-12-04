---
title: "Model Context Protocol入門"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, MCP]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/introduction-to-model-context-protocol.md"
source_commit: "b19b0817eff05c9cb045598846395ac8324aad24"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Python SDKを使ってModel Context Protocol（MCP）のサーバーとクライアントをゼロから構築することを扱う無料のコースで、MCPの3つの中核的なプリミティブであるツール、リソース、プロンプトを軸に構成されている。"
  coursePrerequisites:
    - "Pythonプログラミングの実務的な知識"
    - "JSONとHTTPのリクエスト・レスポンスのパターンについての基本的な理解"
  teaches:
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "MCPサーバーを作成したい開発者"
  url: "https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol"
---

Introduction to Model Context Protocol（Model Context Protocol入門）は、[[DefinedTerm/model-context-protocol|Model Context Protocol]]（MCP）のサーバーとクライアントを、そのPython SDKを使って構築することを扱う無料のコースです。MCPの3つの中核的なプリミティブであるツール、リソース、プロンプトと、それらがClaudeとどのように連携するかを軸に構成されており、アプリケーションが大量の統合コードを書かずにClaudeを外部サービスに接続できるようにすることを目指しています。

## 対象者と前提

このコースは、MCPサーバーを作成したい開発者を対象としています。Pythonの実務的な知識と、JSONおよびHTTPのリクエスト・レスポンスのパターンについての基本的な理解を前提としています。

## 扱う内容

カリキュラムは4つのパートで構成されています。

| パート | レッスン |
|---|---|
| Introduction（導入） | Welcome to the course; Introducing MCP; MCP clients |
| Hands-on with MCP servers（MCPサーバーの実践） | Project setup; Defining tools with MCP; The server inspector |
| Connecting with MCP clients（MCPクライアントとの接続） | Implementing a client; Defining resources; Accessing resources; Defining prompts; Prompts in the client |
| Assessment and wrap up（評価とまとめ） | Final assessment on MCP; MCP review |

コースはまずMCPのアーキテクチャから始まります。ツールを定義し実行する作業を、開発者自身のサーバーから専用のMCPサーバーへとどのように移すのか、トランスポートに依存しない通信、クライアントとサーバーがやり取りするメッセージの種類、そしてユーザーのクエリからMCPクライアントを経て外部サービスに至り、再びClaudeに戻るまでのリクエストの全経路を扱います。

実践パートでは、ドキュメント管理サーバーを構築します。ドキュメントを読み取り・編集するためのツールは、手書きのJSONスキーマではなく`Field`の説明と型ヒントを使い、Python SDKのデコレーターで定義します。サーバーは、ブラウザ上で動作する組み込みのMCP Server Inspectorでテストおよびデバッグします。その後、学習者は読み取り専用のデータをリソースとして公開し（固定のURIを持つ直接リソースと、パラメーターを受け取るテンプレート化されたリソースの両方）、JSONとテキストのMIMEタイプを処理しながらクライアントからそれらを読み取り、さらにドキュメントの書式設定のような一般的なワークフロー向けに、すぐに使える高品質な指示を提供するプロンプトを作成します。

## 受講後に身につくこと

中心となる成果は、どのプリミティブをいつ使うべきかを理解することです。

| プリミティブ | 制御する主体 | コースでの用途 |
|---|---|---|
| ツール | モデル | ドキュメントの読み取りや編集などのアクション |
| リソース | アプリケーション | 読み取り専用データの公開 |
| プロンプト | ユーザー | 一般的なワークフロー向けにあらかじめ用意された指示 |

コースでは、オートコンプリートや、Claudeとの会話へのコンテキストの注入など、実践的な統合パターンも取り上げます。最後はMCPに関する最終評価で締めくくられます。
