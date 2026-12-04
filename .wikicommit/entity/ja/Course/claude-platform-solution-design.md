---
title: "Claude Platform & Solution Design"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Claude認定資格]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/claude-platform-solution-design.md"
source_commit: "4bc7c722a33c8c8b58bcee3e5fd5d1d01c749fb5"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Claude Certified Architect - Professional Prep Courseを構成する5つのコースのうち1つ目にあたる無料のコースで、漠然としたビジネス上の要望を、有力な代替案に対して正当性を主張できるClaudeソリューションアーキテクチャへと変える設計上の判断を扱う。"
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/claude-platform-solution-design"
---

Claude Platform & Solution Designは、曖昧なビジネス上の課題から、精査に耐えるClaudeソリューションアーキテクチャにたどり着く方法を扱う無料のコースです。[[Course/claude-certified-architect-professional-prep-course|Claude Certified Architect - Professional Prep Course]]の5つのコースのうち1つ目にあたり、このプレップコースは[[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]]認定資格に向けて受講者を準備するものです。コースの出発点は、Claudeを使った設計はモデルを選ぶことだけにとどまらない、という考え方です。

## 軸となる4つの判断

このコースは、何かを構築する前に決めておくべき4つの判断を特定し、それらの判断を下し、漠然とした要望をソリューションの提案へと変え、その結果を有力な代替案に対して擁護するためのフレームワークを組み立てます。

| 判断 | それが答える問い |
|---|---|
| 担当範囲（Ownership） | どの作業をClaudeが引き受けるか |
| 形態（Form） | その作業がどのような形をとるか |
| リファレンスアーキテクチャ | どのアーキテクチャパターンを採用するか |
| モデルとコンテキストの戦略 | どのモデルとコンテキストへのアプローチによって、ソリューションの正確さと手頃なコストを保つか |

## 受講後にできるようになること

コースが掲げる学習目標は次のとおりです。

- 生成AIの4つの特性に照らして判断しながら、ステークホルダーの要望を、Claudeが担う部分、既存のシステムが担う部分、人が担う部分に切り分ける。
- 各選択肢のコストを明示することで、拡張された呼び出し（augmented call）、ワークフロー、エージェントの中から選ぶ。
- 問題の形にリファレンスアーキテクチャのパターンを合わせ、本来はライブな状態（live state）が担うべき役割に検索（retrieval）が使われている場合に気づく。
- モデルの変更の前に評価をゲートとして機能させながら、モデル、コンテキストウィンドウ、コンテキスト戦略について正当性を主張できる判断を下す。
- Claude.ai、API、SDK、[[SoftwareApplication/claude-code|Claude Code]]、[[DefinedTerm/model-context-protocol|MCP]]サーバーという各プラットフォームのエントリーポイントに、どのカスタマイズがふさわしいかを知る。
- ユーザーが目にするエントリーポイント、エンジニアがそれに対してコードを書くビルド時のインターフェース、企業が購入する際の提供経路を区別し、他のトレードオフを検討する前に、ガバナンスや規制業界の制約によってそれらのうちどれが除外されるかを見極める。
