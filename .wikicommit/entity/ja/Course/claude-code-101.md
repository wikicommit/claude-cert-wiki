---
title: "Claude Code 101"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Claude Code]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/claude-code-101.md"
source_commit: "befbef99cef7c2fc795030fe638ec129b82a78ae"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "開発者が日々の開発ワークフローの中でClaude Codeを効果的に使えるよう、インストールから高度なカスタマイズまでを教える無料のコース。"
  coursePrerequisites:
    - "コードエディタとコマンドラインの基本的な扱いに慣れていること"
    - "Claudeアカウント（Pro、Max、またはEnterprise）またはAPIキー"
  teaches:
    - "[[DefinedTerm/agentic-loop]]"
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "ソフトウェアエンジニアリングを始めたばかりの開発者"
    - "AIコーディングエージェントをまだ試していない経験豊富なエンジニア"
  url: "https://anthropic-partners.skilljar.com/claude-code-101"
---

Claude Code 101は、Anthropicのパートナー向け学習プラットフォームで提供されている無料のコースで、開発者が日常の開発の一部として[[SoftwareApplication/claude-code|Claude Code]]を使いこなす方法を教えます。AIコーディングエージェントとは何か、そしてClaude CodeがチャットベースのAIツールとどう違うのかから始まり、ツールのインストールからカスタマイズまでを学習者に案内します。

## 対象者と前提

このコースは2つのグループを対象としています。一つは、ソフトウェアエンジニアリングを始めたばかりで、最初からAIを活用した働き方を身につけたい人、もう一つは、コーディングエージェントに関心はあるものの、まだ使い始めていない経験豊富なエンジニアです。学習者はコードエディタとコマンドラインの扱いにすでに慣れている必要があり、Pro、Max、EnterpriseのいずれかのプランのClaudeアカウント、またはAPIキーが必要です。

## 扱う内容

カリキュラムは4つの学習セクションと、その後のクイズで構成されています。

| セクション | レッスン |
|---|---|
| What is Claude Code? | Claude Codeとは何か、Claude Codeの仕組み |
| Your first prompt | Claude Codeのインストール、最初のプロンプト |
| Daily workflows | 探索 → 計画 → コーディング → コミットのワークフロー、コンテキスト管理、コードレビュー |
| Customizing Claude Code | CLAUDE.mdファイル、サブエージェント、Skills、MCP、フック |
| Quiz | コースのクイズ |

## 修了後にできるようになること

コースでは次の学習目標が挙げられています。

- AIコーディングエージェントとは何か、そしてClaude CodeがチャットベースのAIツールとどこが違うのかを説明する。
- [[DefinedTerm/agentic-loop|エージェントループ]]、コンテキストウィンドウ、ツール、権限がどのように組み合わさっているかを理解する。
- ターミナル、VS Code、JetBrains、Claude Desktop、またはWeb上でClaude Codeをインストールしてセットアップする。
- 承認モード、自動承認（auto-accept）、Plan Modeを使って効果的にプロンプトを書く。
- 探索 → 計画 → コーディング → コミット（Explore → Plan → Code → Commit）のワークフローを、あらゆる機能やタスクに適用する。
- `/compact`、`/clear`、`/context`を使ってコンテキストウィンドウを管理する。
- Claudeにプロジェクトの永続的な記憶を与えるCLAUDE.mdファイルを作成・維持する。
- カスタムサブエージェントを構築してタスクを任せ、メインのコンテキストをすっきり保つ。
- [[DefinedTerm/model-context-protocol|MCP]]サーバーを通じて外部ツールやデータソースを接続する。
- フォーマット、コマンドのブロック、通知を決定論的に制御するフックを書く。

## 受講方法と評価

登録は無料で、コースの最後にはクイズがあります。コースはSkilljar上でホストされているため、受講にはSkilljarアカウントが必要です。コース自体の受講にAnthropicアカウントは必要ありません。
