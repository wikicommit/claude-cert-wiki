---
title: "Claude Platform 101"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Claude API, エージェント]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/claude-platform-101.md"
source_commit: "b19b0817eff05c9cb045598846395ac8324aad24"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "開発者がClaude Platform上でアプリケーションとエージェントを基本原理から構築する方法を教える無料の入門コース。最初のAPI呼び出しから始まり、マネージドエージェントで締めくくられる。各レッスンはTypeScript SDKで書かれた実行可能なデモで終わる。"
  coursePrerequisites:
    - "少なくとも1つの言語でコードを読み書きできること"
    - "コマンドラインの基本的な知識"
    - "Anthropic ConsoleのアカウントとAPIキー、および少額のプリペイドクレジット"
  teaches:
    - "[[DefinedTerm/agentic-loop]]"
    - "[[DefinedTerm/tool-use]]"
    - "[[DefinedTerm/extended-thinking]]"
    - "[[DefinedTerm/model-context-protocol]]"
    - "[[DefinedTerm/context-management]]"
    - "[[DefinedTerm/managed-agents]]"
  url: "https://anthropic-partners.skilljar.com/claude-platform-101"
---

Claude Platform 101は、ブラウザでClaudeとチャットする段階から、自分たちが出荷するソフトウェアにClaudeを組み込む段階へと進みたい開発者のための無料のコースです。APIリクエストに何が含まれるか、エージェントループとは何か、コンテキストウィンドウがClaudeに見えるものをどう制限するか、ツールと権限がClaudeにできることをどう管理するか、といった基本原理から始まり、Anthropicが開発者に代わって実行するエージェントまで段階的に進みます。コースは、プラットフォーム上での構築はプロンプトを書くこととは別のスキルだと主張しています。アプリケーションは構造化されたリクエストを送り、Claudeにツールを与え、実際のシステム上で行動させ、そのループをどんな規模でも実行します。そこから価値を引き出すには、リクエスト、エージェントの判断、コスト、制限を理解する必要がある、というのがコースの主張です。

## 対象者と前提

このコースは、チャットウィンドウでClaudeを使ったことがあり、既存の製品にAI機能を加える場合でも、エージェントを一からプロトタイプする場合でも、Claudeを自分のアプリケーションに組み込みたいと考える開発者に向けて書かれています。何度かAPIを呼び出したことはあるものの、Claudeに自律的に行動させたり、実際のシステムに接続したりするところでつまずいた人を想定しています。LLMやエージェントを使った開発経験は必要ありません。

受講者は、少なくとも1つの言語でコードを読み書きでき、コマンドラインに慣れている必要があります。デモではNodeとnpmとともにTypeScript SDK（`@anthropic-ai/sdk`）を使用します。TypeScriptの専門知識は必要なく、コースはプラットフォームにPython SDKもあることに触れています。サンプルを実行するには、Anthropic Consoleのアカウント、 platform.claude.com で取得したAPIキー、そして少額のプリペイドクレジットが必要です。

## 扱う内容

カリキュラムは5つのセクションと最後のクイズで構成されています。

| セクション | レッスン |
|---|---|
| What is the Claude Platform? | What is the Claude Platform?; Your first API call; Choosing the right model |
| Teaching your Agent | The agent loop explained; What is tool use?; What is thinking? |
| Extending your Agent | Built-in tools; Skills; MCP; Context management |
| Managed Agents | What are managed agents?; Building your first managed agent |
| Building with Claude Code | Building with Claude Code |

コースの説明は、これらのレッスンで何をするかを補足しています。受講者は最初のリクエストを送ってレスポンスを読み、次に自分の例でコストとレイテンシを比較しながらOpus、Sonnet、Haikuの中から選びます。Claudeがどのように行動し、観察し、判断するかを理解するために[[DefinedTerm/agentic-loop|エージェントループ]]を手作業で構築し、その仕組みを理解したうえで、そのループをSDKのTool Runnerに置き換えます。ツール使用はClaudeの手の届く範囲を広げ、拡張思考は難しい問題を推論によって解き進めることを可能にし、ワークスペース、制限、Console Workbenchは支出を予測可能に保ちます。

コースの中盤では、エージェントを開発者自身のコードの外へと拡張します。

| 拡張 | コースが説明するその役割 |
|---|---|
| 組み込みツール（Web検索、コード実行、Webフェッチ） | Anthropicのインフラストラクチャ上で実行される |
| Skills | 手順を一度パッケージ化し、呼び出しをまたいで再利用する |
| [[DefinedTerm/model-context-protocol\|MCP]]サーバー | スキーマを書かずにClaudeをサードパーティのツールに接続する |
| コンテキスト管理のパターン | 長時間実行されるエージェントを、10ターン目を過ぎてもコンテキストウィンドウ内に収め、手頃なコストに保つ |

最後のセクションでは、いつ自前のループを実行し、いつAnthropicにサンドボックス化されたマネージドエージェントを実行させるべきかを扱い、受講者はマネージドエージェントを最初から最後まで構築します。その際、Anthropicがループを実行して結果を報告してくる間、イベントストリームを受け取って処理します。独立したレッスンでは、[[SoftwareApplication/claude-code|Claude Code]]を使ってAPIで構築する方法を示します。エージェントが書いたものをレビューするには、開発者は良いコードとはどのようなものかを知っている必要があるため、コースはこのレッスンを他の教材と関連付けています。

## 教え方と評価

各レッスンは実行可能なデモで終わるため、受講者はどのレッスンも動作するコードを手にして終えます。レッスンは互いに積み上がる構成になっており、コースはClaude Platform 101のクイズで締めくくられます。
