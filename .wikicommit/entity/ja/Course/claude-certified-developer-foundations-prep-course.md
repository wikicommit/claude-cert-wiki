---
title: "Claude Certified Developer - Foundations Prep Course"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Claude認定資格]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/claude-certified-developer-foundations-prep-course.md"
source_commit: "d2596fcf1b76ad0ea592bd9ed072fb7b3c417a96"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Anthropicのパートナー向け学習プラットフォームで提供される、5つのコースからなる無料のコース群。Claude認定資格試験の準備コースの一つとして掲載されており、Claude Certified Developer – Foundations試験の準備を目的とする。実際に手を動かして構築する開発者が、Claudeを信頼性が高く、コストを抑えられ、制御可能な本番システムとして運用できるようにすることを教える。"
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations"
  coursePrerequisites:
    - "[[Course/claude-101|Claude 101]]"
    - "[[Course/claude-code-101|Claude Code 101]]"
    - "[[Course/claude-platform-101|Claude Platform 101]]"
    - "[[Course/claude-code-in-action|Claude Code in Action]]"
    - "[[Course/ai-fluency-framework-foundations|AI Fluency: Framework & Foundations]]"
    - "[[Course/building-with-the-claude-api|Building with the Claude API]]"
    - "[[Course/introduction-to-model-context-protocol|Introduction to Model Context Protocol]]"
    - "[[Course/model-context-protocol-advanced-topics|Model Context Protocol: Advanced Topics]]"
    - "[[Course/ai-capabilities-and-limitations|AI Capabilities and Limitations]]"
---

Claude Certified Developer - Foundations Prep Courseは、AnthropicがClaude認定資格試験向けにパートナー向け学習プラットフォームで掲載している試験準備コースの一つで、[[EducationalOccupationalCredential/claude-certified-developer-foundations|Claude Certified Developer – Foundations]]を対象としています。無料で、5つのコースで構成されており、パートナーイネーブルメントと、FoundationsレベルのDeveloperトラックのタグが付けられています。その目的は、Claudeのプロトタイプを、デプロイ後も信頼性が高く、コストを抑えられ、制御可能な本番システムへと仕上げるためのエンジニアリング上の判断力を開発者に身につけさせることです。

## 存在理由と対象者

このコースは、多くの開発者にとってClaudeの使い方が不十分になる地点から出発します。チャットウィンドウで作業したり、いくつかのAPI呼び出しを送ったりするだけのやり方は、コードが本番環境に耐えなければならなくなるまでは通用します。コースでは、そのときに起こる問題として、誰もテストしていなかった入力でプロンプトが失敗する、ツール呼び出しが途中で壊れる、ストリームが中断される、エージェントが予算を超過する、といった例を挙げています。そして、プロンプト、ツール、コンテキスト、エージェントをどう構成するかによって、プロトタイプが厳しい経営層のレビューでも正当性を示せるシステムになるかどうかが決まると主張しています。

対象は実際に手を動かして構築する開発者、すなわち本番コードを書き、エージェントを構築し、評価（eval）を実行し、顧客のコードを本番環境に出すかどうかを判断する人です。

## 受講前に

このコースでは、事前に次の9つのコースを修了しておくことが推奨されています：[[Course/claude-101|Claude 101]]、[[Course/claude-code-101|Claude Code 101]]、[[Course/claude-platform-101|Claude Platform 101]]、[[Course/claude-code-in-action|Claude Code in Action]]、[[Course/ai-fluency-framework-foundations|AI Fluency: Framework & Foundations]]、[[Course/building-with-the-claude-api|Building with the Claude API]]、[[Course/introduction-to-model-context-protocol|Introduction to Model Context Protocol]]、[[Course/model-context-protocol-advanced-topics|Model Context Protocol: Advanced Topics]]、[[Course/ai-capabilities-and-limitations|AI Capabilities and Limitations]]。

## 5つのコース

| # | コース | 主な内容 | 所要時間 |
|---|---|---|---|
| 1 | [[Course/mso-foundations\|MSO Foundations]] | 他のコースの土台となる、モデルの基礎と技術的な基盤 | 57分 |
| 2 | [[Course/production-grade-prompting-agents-tool-use\|Production-Grade Prompting, Agents & Tool Use]] | 信頼性の高いプロンプト、ツール、コンテキスト管理、エージェントループを備えた最初の本番インテグレーション | 209分 |
| 3 | [[Course/claude-code-mcp-integration\|Claude Code, MCP & Integration]] | 動作するインテグレーションを、設定可能で共有でき、実際のシステムに安全に接続できるものにすること | 142分 |
| 4 | [[Course/production-engineering-evals-security\|Production Engineering, Evals & Security]] | 開発環境で動作するエージェントが、実際の本番トラフィックにも耐えることを示すこと | 211分 |
| 5 | [[Course/accelerators-ip-contribution\|Accelerators & IP Contribution]] | 動作するビルドを、それを生み出した案件を超えて、再利用、レビュー、デプロイに耐えるものへと仕上げること | 155分 |

5つすべてが英語で提供されると記載されています。4つには製品としてClaude Developer Platformのタグが付けられており、3つ目には[[SoftwareApplication/claude-code|Claude Code]]のタグも付いています。5つ目には代わりに「Partner practice」というトピックのタグが付けられています。

## 修了後にできるようになること

掲げられている学習目標は次のとおりです。

- エンジニアリング上の判断に影響するレベルでClaudeの仕組みを説明する：トークン、固定の予算としてのコンテキストウィンドウ、サンプリングと非決定性、モデルの階層、SDKとRESTによるアクセスの違い。
- システムプロンプト、XML、few-shotの例、制約を用いて本番対応のプロンプトを書き、最初の結果が期待に届かないときにプロンプトの性能が低い理由を診断する。
- ツールスキーマを定義・実装し、ツール使用ループを構築し、マルチターンの作業にわたって拡張思考（extended thinking）を管理する。
- 適切なオーケストレーション、メモリのスコープ、取り消せない操作に対するヒューマン・イン・ザ・ループのチェックポイントを備えた本番エージェントを構築する。
- 権限モデルのもとでClaude Codeを実行し、持続的なプロジェクトコンテキストを与え、ワークフローをSkillsやプラグインとしてパッケージ化し、認証情報を漏らすことなく[[DefinedTerm/model-context-protocol|MCP]]を通じてClaudeをエンタープライズシステムに接続する。
- 「完了」を定義する評価スイートを構築し、リグレッションを検出するテスト層とトレーシング層を作り、システムをコスト、レイテンシ、信頼性の予算内に保つ。
- プロンプトインジェクション、信頼できない入力、露出したシークレットに対してインテグレーションを保護し、デプロイがセキュリティやコンプライアンスのレビューに耐えられるようにする。
- 動作するビルドを再利用可能なアクセラレーターとしてパッケージ化し、プラットフォーム間でワークロードを実行する場所を選び、資産を共有インフラストラクチャに還元する。
