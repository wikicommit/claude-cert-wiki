---
title: "Claude Certified Developer – Foundations"
type: "schema:EducationalOccupationalCredential"
lang: ja
tags: [Claude認定資格, Anthropicパートナー]
review_status: pending
translated_from: ".wikicommit/entity/en/EducationalOccupationalCredential/claude-certified-developer-foundations.md"
source_commit: "6e6144dd408dc5ac01dfeab40c56f0211e2f0d2a"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Developerロールを対象とする、FoundationsレベルのClaude認定資格。試験ガイドでは、個人がClaudeを用いて本番品質のアプリケーション、エージェント、ワークフローを構築・提供できることを証明する資格と説明されている。"
  credentialCategory: "certification"
  educationalLevel: "Foundations"
  url: "https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification"
---

Claude Certified Developer – Foundationsは、Anthropicパートナー専用に作られた資格群であるClaude認定資格のうち、DeveloperロールのFoundationsレベルの認定資格です。試験ガイドによれば、この資格は、保有者がClaudeを基盤とする機能、エージェント、ワークフローを、要件定義からリリースされたソフトウェアまで仕上げられることを証明します。具体的には、アーキテクチャとモデルの選択、APIの正しい統合、プロンプトとコンテキストのエンジニアリング、ツールとMCPサーバーの構築、挙動の評価とデバッグ、そして最初からセキュリティを組み込むことです。試験コードはCCDVFです。

## 対象者

Anthropic Partner Academyの認定資格ページ（2026-12-03取得）は、Developerロールを、Claude API、[[SoftwareApplication/claude-code|Claude Code]]、Model Context Protocolを使って、最初の統合から本番環境のエージェントまでを構築するエンジニアと説明しています。試験ガイド（バージョン1.1、2026年12月7日発効）は、Claudeの能力を信頼性の高いデプロイ済みプロダクトへと変えるソフトウェアエンジニア、AI/MLエンジニア、フルスタックおよびバックエンドの開発者、ソリューションエンジニアを挙げており、その業界としてヘルスケア、小売、テクノロジー、フィンテック、エンタープライズSaaSなどを例示しています。

ガイドが想定する典型的な受験者は、1〜5年のソフトウェアエンジニアリング経験と、少なくとも6か月のClaudeの実務経験を持つ人物です。PythonまたはTypeScriptに習熟し、REST API、JSON、コマンドラインツールを使いこなし、LLMの基礎、エージェント、コンテキスト管理、MCPを理解しています。Claude Developer Platform（Messages API、Claude Agent SDK、Claude Managed Agents）、CLI・デスクトップ・IDE・Web・モバイルの各サーフェスにわたるClaude Code、そしてGitやGitHub ActionsなどのツールによるCI/CDパイプラインを扱います。

認定資格ページは、パートナープログラムに参加していない人に対して、まずパートナーになるための申請を行うよう案内しています。

## 試験の出題範囲

試験ガイドは出題内容を8つのドメインに分けており、各ドメインには採点対象問題のおおよその割合に応じた配点比率が付けられています。

| ドメイン | 配点比率 | 問われる内容 |
|---|---|---|
| 1. エージェントとワークフロー | 17% | ワークフローとエージェント型アーキテクチャのどちらを選ぶか、またセルフホスト型のハーネスとマネージドなエージェントランタイムのどちらを選ぶかの判断。必須のアクションが決定論的に実行されるようにAgent SDKのエージェントとフックを書くこと。トレースから不正な挙動をするエージェントを診断すること |
| 2. アプリケーションと統合 | 20% | ツール使用、ストリーミング、ビジョン、思考（thinking）、プロンプトキャッシュ、構造化出力、停止理由（stop reason）といったMessages APIの仕組み。リアルタイム処理とバッチ処理。CLAUDE.md、settings.json、モデルの固定（ピン留め）、CIによる設定。Anthropicのエラークラスへの堅牢な対処 |
| 3. Claude Code | 8% | CLAUDE.mdの階層、パーミッションモード、ヘッドレスモードを含む、各サーフェスにわたるClaude Codeの運用。Skill、プラグイン、Rulesファイル、フック、サブエージェント、スラッシュコマンドなどの拡張機能の選択とパッケージ化 |
| 4. 評価、テスト、デバッグ | 10% | 人間のラベルに対して較正したLLM-as-judgeハーネス、ゴールデンセット、回帰テストによる評価の構築。ハルシネーション、拒否、コンテキストの喪失、フォーマットのずれといった失敗モードの診断 |
| 5. モデルの選択と最適化 | 12% | トークン、コンテキストウィンドウ、サンプリング、適応的思考（adaptive thinking）とエフォートレベル。モデルのティアの選択と、リリース間での挙動の変化に備えた計画。主要なコスト要因を突き止め、[[DefinedTerm/prompt-caching\|プロンプトキャッシュ]]、バッチ処理、トークン予算によって解決すること |
| 6. プロンプトとコンテキストのエンジニアリング | 15% | 長いセッションにおけるコンパクション、プルーニング、サブエージェントによる分離を通じたコンテキスト管理。回帰評価で失敗が示されたプロンプトの改訂。厳格な構造化出力と防御的なパース。提供された文書に回答を根拠づけ、引用と「見つかりません」という回答を用いること |
| 7. セキュリティと安全性 | 8% | プロンプトインジェクションとジェイルブレイクに対する多層防御。決定論的なガードレール、最小権限、フック。APIキーをサーバー側に保持し、スコープを限定し、ローテーションすること |
| 8. ツールとMCP | 10% | ツールのスキーマ、説明、レスポンスの形、エラー処理の設計。MCPサーバーの構築とデプロイ。組み込みツール、カスタムツール、Skills、MCPの中からの選択 |

ガイドに載っている3つのサンプル問題が、試験のレベルを示しています。最初の`content_block_stop`イベントをメッセージの終わりとして扱ってしまうストリーミングハンドラーの修正、プロンプトの各部分がどれくらいの頻度で変わるかに応じたプロンプトキャッシュのブレークポイントの配置、そしてモデルが顧客名ではなく注文IDを渡すように曖昧なツール説明を書き直すこと、の3つです。

## 試験形式と申し込み

試験ガイド（バージョン1.1、2026年12月7日発効）の記載は次のとおりです。

| 項目 | 詳細 |
|---|---|
| 問題数 | 70問。うち60問が採点対象で、採点対象外の10問はどれかが明示されない |
| 形式 | シナリオ型の多肢選択式。各問題で選ぶべき回答の数が示される |
| 制限時間 | 120分 |
| 実施方法 | 監督付き。オンラインまたはテストセンター |
| 前提条件 | なし |
| 合格点 | 100〜1,000のスケールでスケールスコア720 |
| 受験料 | 125米ドル |

認定資格ページも価格を125米ドルとしています（2026-12-03取得）。この試験は目標準拠型（criterion-referenced）であり、受験者同士を比較するのではなく、対象分野の専門家が定めた固定の基準に照らして評価されます。スコアレポートには、合否、スケールスコア、ドメインごとの正答率が示されます。

受験者はAnthropic Partner Academy上の自分の認定資格ページから申し込み、Pearsonに進んで、オンライン監督（OnVUE）かテストセンターかを選び、支払いを行います。不合格になった受験者は、次の受験までにそれぞれ14日、30日、90日の待機期間を置く必要があり、同じ試験の受験は直近12か月間で最大4回までです。受験料は受験のたびに課金されます。

## 準備の方法

ガイドは特定のコースの受講を求めておらず、Anthropicはどのリソースについても合格を保証しないと述べています。推奨されているのは、出題範囲の設計図（ブループリント）に照らした自己評価、Claude Developer Platform、Claude Code、MCPに関するAnthropicのドキュメントを読むこと（ファーストパーティのAPIデプロイとクラウドプラットフォーム経由のデプロイの違いを含む）、そしてカスタムツールまたはMCPサーバー、構造化出力、プロンプトキャッシュ、ゴールデンセットに対する評価、決定論的なガードレールを備えた、ツールを使うエージェントまたはワークフローを少なくとも1つ構築してリリースすることです。認定資格ページには、Anthropic Partner Academy上の準備コース、試験ガイド、申し込みページへのリンクがあります。

## 有効期間と更新

この資格の有効期間は、授与日から12か月です。保有者は期限内であれば、変更点を確認したうえで、Anthropic Partner Academy上で無料・監督なしのアセスメントを受けて更新します。失効した資格の場合は、正規の受験料で完全な試験を受け直す必要があります。また、試験内容が大きく変わった場合、Anthropicは完全な再受験を求めることがあります。

## Claude認定資格における位置づけ

Claude認定資格はロール別（Associate、Developer、Architect）に構成されており、各ロールはパートナーがすでに行っている業務に対応づけられています。受験者はFoundationsレベルから始め、ロールにProfessionalが用意されている場合はそこへ進むよう案内されています。Anthropic Partner Academyの認定資格ページ（2026-12-03取得）に掲載されている4つの認定資格は次のとおりです。

| 認定資格 | ロール | レベル | 価格（米ドル） |
|---|---|---|---|
| [[EducationalOccupationalCredential/claude-certified-associate-foundations\|Claude Certified Associate – Foundations]] | Associate | Foundations | $99 |
| Claude Certified Developer – Foundations | Developer | Foundations | $125 |
| [[EducationalOccupationalCredential/claude-certified-architect-foundations\|Claude Certified Architect – Foundations]] | Architect | Foundations | $125 |
| [[EducationalOccupationalCredential/claude-certified-architect-professional\|Claude Certified Architect – Professional]] | Architect | Professional | $175 |

このページには、DeveloperロールについてはFoundationsレベルしか掲載されていません。
