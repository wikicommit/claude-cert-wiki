---
title: "本番品質のプロンプティング、エージェント、ツール使用"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Claude認定資格]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/production-grade-prompting-agents-tool-use.md"
source_commit: "d2596fcf1b76ad0ea592bd9ed072fb7b3c417a96"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Claude Certified Developer - Foundations Prep Courseを構成する5つのコースのうち2つ目にあたる無料のコースで、信頼できるプロンプト、ツール、コンテキスト管理、エージェントループを備えた、Claude上での最初の本番統合を構築することを扱う。"
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/production-grade-prompting-agents-tool-use"
---

Production-Grade Prompting, Agents & Tool Use（本番品質のプロンプティング、エージェント、ツール使用）は、Claude上で最初の本番統合を構築することを扱う無料のコースです。その内容は、持ちこたえるプロンプト、Claudeが正しく使うツール、管理されたコンテキスト、そしてエージェントループです。[[Course/claude-certified-developer-foundations-prep-course|Claude Certified Developer - Foundations Prep Course]]を構成する5つのコースのうち2つ目にあたります。

## コースの位置づけ

このコースは、Claudeを使うコードを書くことと、Claudeを使ってコードを書くこととを区別しており、扱うのは前者です。各トピックは、統合が失敗する特定のパターンに結びつけられています。しっかりしているように見えたプロンプトが実際の入力で壊れる、ストリームが途中で失敗する、エージェントが予算を超えて動き続ける、あるいはある操作が取り消せないものだと判明する、といったものです。このコースの前提は、こうした失敗を早い段階で見つけて回避することこそが、統合を本番環境で信頼でき、かつ費用を抑えられるものにする、というものです。

## 受講後にできるようになること

掲げられている学習目標は、次の8つの領域にわたります。

| 領域 | 学習者ができるようになるべきこと |
|---|---|
| プロンプティング | システムプロンプト、XMLタグ、few-shotの例、出力の制約を用いて本番で使えるプロンプトを書き、最初の結果が期待に届かないときに、プロンプトの性能が振るわない理由を診断する |
| 拡張思考 | 拡張思考をいつ有効にするかを判断し、思考の予算を設定し、ツール使用のターンをまたいで思考ブロックを正しく扱う |
| ツール使用 | Claudeが正しく選択するツールスキーマを定義し、ツール使用のループを構築し、マルチターンのメッセージブロックを扱い、単一のツール呼び出しと複数の並列呼び出しのどちらが適しているかを見分ける |
| ストリーミング | ストリーミングされたレスポンスを受け取り、そのイベントを完全なコンテンツブロックへと組み立て、ストリームが中断されたときにきれいに復旧する |
| コンテキストエンジニアリング | コンテキストウィンドウの管理、コンパクション、履歴の消去、サブエージェントへの引き継ぎによって、継続性を失うことなく、マルチターンのエージェントセッションを予算内に収める |
| 本番環境のエージェント | ワークフローパターンとエージェントパターンのどちらにするかを選び、ツールとコンテキストを結びつけて動作する[[DefinedTerm/agentic-loop\|エージェントループ]]を組み上げ、デプロイの制約に合った結線の方法を選び、操作を取り消せない箇所にヒューマンインザループ（HITL）のチェックポイントを加える |
| エージェントのメモリ | 永続ストレージのパターンと適切なメモリのスコープを用いて、コンテキストのコストを膨らませることなく、セッションをまたいでエージェントの状態を保持する |
| ファイルとバッチ | 正しいメッセージブロック構造で画像やPDFを送信し、再利用可能なアセットにはFiles APIを使い、大量の処理はMessage Batches APIを通じて投入して非同期に完了させる |
