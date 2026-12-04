---
title: "Claude Code, MCP & Integration"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Claude認定資格]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/claude-code-mcp-integration.md"
source_commit: "6f3b2d72153bff5b3851ebf6cb581814c8868fb8"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Claude Certified Developer - Foundations Prep Courseを構成する5つのコースのうち3つ目にあたる無料のコースで、Claude CodeとMCPを使い、すでに動作しているClaudeとの統合を設定可能にし、共有できるようにし、実際のシステムに安全に接続できるようにする方法を扱う。"
  teaches:
    - "[[SoftwareApplication/claude-code|Claude Code]]"
    - "[[DefinedTerm/model-context-protocol|Model Context Protocol]]"
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/claude-code-mcp-integration"
---

Claude Code, MCP & Integrationは、すでに動作しているClaudeとの統合を取り上げ、それを設定可能にし、チームで共有できるようにし、実際のシステムに安全に接続できるようにすることを扱う無料のコースです。[[Course/claude-certified-developer-foundations-prep-course|Claude Certified Developer - Foundations Prep Course]]の5つのコースのうち3つ目にあたり、同コースの前半で扱ったAPIの基礎の上に成り立っています。

## 扱う内容

このコースでは、ターミナル上でネイティブに動作する開発パートナーとして[[SoftwareApplication/claude-code|Claude Code]]を紹介します。まず権限レイヤー、設定システム、チームで共有するための機能を加え、その後、Claudeを外部システムやエンタープライズシステムに安全に接続するための[[DefinedTerm/model-context-protocol|MCP]]プロトコルへと進みます。コースは各トピックを、開発者自身のマシン上では安全に見えても、別の人が実行した途端に障害に変わりうる設定上の判断を軸に組み立てています。

## 受講後にできるようになること

コースが掲げる学習目標は次のとおりです。

- Claude Codeを探索・計画・コーディングのループで動かし、作業のリスクの大きさに見合った権限モードを選ぶことで、エージェントがタスクに必要な以上の権限を持たずに生産性を保てるようにする。
- AIが生成したコードを読み、適切に調整された信頼度で出力をレビューし、判断を誤ると代償が大きい箇所に人間によるレビューのゲートを置く。
- CLAUDE.md、ルールの指示ファイル、フック、サブエージェントを使って、Claude Codeに永続的なプロジェクトのコンテキストを与える。
- ワークフローをSkills、カスタムコマンド、プラグインとしてパッケージ化し、Skillを一度書けばClaude Code、Messages API、Agent SDKのどこでも同じように動作するようにする。
- Claudeにツール、リソース、プロンプトを提供するMCPサーバーを構築し、クライアントとサーバーの通信方法に合ったトランスポートを選び、誰がそれを読み込むかを決める設定スコープを設定する。
- Claudeをエンタープライズシステムに接続し、規制対象の顧客が受け入れる方式でそれらの接続を認証し、セキュリティレビューに耐えられるようにコードモダナイゼーションの案件の範囲を定める。
