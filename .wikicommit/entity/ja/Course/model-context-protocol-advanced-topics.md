---
title: "Model Context Protocol: 発展的なトピック"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, MCP]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/model-context-protocol-advanced-topics.md"
source_commit: "4bc7c722a33c8c8b58bcee3e5fd5d1d01c749fb5"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Model Context Protocol（MCP）の発展的な機能と実装パターン（サンプリング、通知、rootsに基づくファイルアクセス、MCPのJSONメッセージの種類、stdioとStreamableHTTPのトランスポート）を扱う無料のコースで、MCPサーバーを本番環境で運用することにも注意を払っている。"
  coursePrerequisites:
    - "Python開発と非同期プログラミングのパターンの経験"
    - "JSONメッセージ形式とHTTPプロトコルに関する知識"
    - "Server-Sent Events（SSE）の基本的な知識"
  teaches:
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "Model Context Protocolの実装に携わる開発者"
    - "MCPサーバーとクライアントを構築するエンジニア"
  url: "https://anthropic-partners.skilljar.com/model-context-protocol-advanced-topics"
---

Model Context Protocol: Advanced Topics（Model Context Protocol: 発展的なトピック）は、[[DefinedTerm/model-context-protocol|Model Context Protocol]]（MCP）を使った開発のうち、基礎を超えた部分を扱う無料のコースです。MCPのサーバーとクライアントが互いにどのようにやり取りするのか、そのやり取りをどのトランスポートが運ぶのか、そしてサーバーを本番環境にデプロイすると何が変わるのかを取り上げ、その過程でサンプリング、通知、制御されたファイルシステムアクセスといった機能も扱います。

## 対象者と前提

このコースは、MCPの実装に携わる開発者と、MCPのサーバーやクライアントを構築するエンジニアを対象としています。学習者には、非同期プログラミングのパターンを含むPythonの経験があり、JSONメッセージ形式とHTTPに慣れていて、Server-Sent Events（SSE）の基本を知っていることが求められます。

## 扱う内容

カリキュラムは4つのパートに分かれています。

| パート | レッスン |
|---|---|
| Introduction（導入） | Let's get started! |
| Core MCP features（MCPの中核機能） | Sampling; Sampling walkthrough; Log and progress notifications; Notifications walkthrough; Roots; Roots walkthrough; Survey |
| Transports and communication（トランスポートと通信） | JSON message types; The STDIO transport; The StreamableHTTP transport; StreamableHTTP in depth; State and the StreamableHTTP transport |
| Assessment and next steps（評価と次のステップ） | Assessment on MCP concepts; Wrapping up |

学習内容は、終盤にあるMCPの概念に関する評価で確認され、その後にまとめのレッスンが続きます。

### MCPの中核機能

| 機能 | コースで扱う内容 |
|---|---|
| サンプリング | MCPサーバーが、接続しているクライアントに対して、サーバーに代わって言語モデルの呼び出しを行うよう依頼する方法。これはAI呼び出しのコストと複雑さをサーバーからクライアントへ移す仕組みです |
| ログと進捗の通知 | コンテキストオブジェクト、ロギングのコールバック、進捗報告を通じて、時間のかかる処理についてユーザーにリアルタイムのフィードバックを提供すること |
| Roots | サーバーに特定のディレクトリへのアクセスのみを許可すること。これによりセキュリティ境界が設けられる一方で、ユーザーは引き続きファイルを簡単に見つけられます |

### トランスポートと通信

後半は、MCPのメッセージ仕様から始まり、リクエストと結果のペアになるメッセージと一方向の通知とを区別し、通信が双方向に行われることを示します。続いて、トランスポートを比較します。

| トランスポート | コースで扱う内容 |
|---|---|
| stdio | クライアントとサーバーが標準入力と標準出力を通じてメッセージをやり取りする。最初に必須の初期化ハンドシェイクを行う |
| StreamableHTTP | Server-Sent Eventsによって、サーバーがHTTP経由でクライアントにメッセージを送れるようにする。セッション管理と、2つの接続を使うアーキテクチャを伴う |

コースではまた、HTTPトランスポートの設定フラグが、その機能、特にサーバーが開始するリクエストとストリーミングをどのように制限するかも示します。本番環境については、ロードバランサーの背後でサーバーを水平スケールできるようにステートレスなHTTPをいつ使うべきか、ステートフルな構成とステートレスな構成のトレードオフ、そしてデプロイの要件、必要な機能、スケーリングの制約からトランスポートをどのように選ぶかを論じます。
