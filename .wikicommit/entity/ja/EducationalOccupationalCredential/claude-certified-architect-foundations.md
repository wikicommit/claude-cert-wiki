---
title: "Claude Certified Architect – Foundations"
type: "schema:EducationalOccupationalCredential"
lang: ja
tags: [Claude認定資格, Anthropicパートナー]
review_status: pending
translated_from: ".wikicommit/entity/en/EducationalOccupationalCredential/claude-certified-architect-foundations.md"
source_commit: "6e6144dd408dc5ac01dfeab40c56f0211e2f0d2a"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Architectロールを対象とする、FoundationsレベルのClaude認定資格。試験ガイドでは、実務者がClaudeを用いて現実のソリューションを実装する際に、十分な情報に基づいてトレードオフを判断できることを証明する資格と説明されている。"
  credentialCategory: "certification"
  educationalLevel: "Foundations"
  url: "https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification"
---

Claude Certified Architect – Foundationsは、Anthropicパートナー専用に作られた資格群であるClaude認定資格のうち、ArchitectロールのFoundationsレベルの認定資格です。試験ガイドによれば、この資格は、実務者がClaudeを用いて実際のソリューションを構築する際に、[[SoftwareApplication/claude-code|Claude Code]]、Claude Agent SDK、Claude API、[[DefinedTerm/model-context-protocol|Model Context Protocol]]（MCP）にわたって、適切なトレードオフの判断を下せるかどうかを測ります。受験者には、概念的な知識だけでなく、本番環境におけるアーキテクチャ、設定、トレードオフについての実践的な判断力を示すことが求められます。試験コードはCCARFです。

## 対象者

Anthropic Partner Academyの認定資格ページ（2026-12-03取得）は、Architectロールを、Claudeのソリューションを最初から最後まで設計するパートナー、すなわちデプロイ先のプラットフォームを選び、エージェント型のアーキテクチャを形づくり、評価、コスト、安全性について計画を立てるパートナーと説明しています。試験ガイド（バージョン1.1、2026年11月発効）は、理想的な受験者像を、Claudeを用いて本番アプリケーションを設計・実装するソリューションアーキテクトで、通常はClaude API、Agent SDK、Claude Code、MCPについて6か月を超える実務経験を持つ人物と説明しています。ガイドが挙げる実務経験には、Agent SDKによるマルチエージェントアプリケーションの構築、CLAUDE.mdファイル、Agent Skills、MCPサーバー、プランモードを用いたチーム向けのClaude Codeの設定、MCPのツールとリソースのインターフェース設計、信頼性の高い構造化出力のためのプロンプトエンジニアリング、コンテキストウィンドウの管理、CI/CDパイプラインへのClaudeの統合、エスカレーションとエラー処理に関する判断が含まれます。

認定資格ページは、パートナープログラムに参加していない人に対して、まずパートナーになるための申請を行うよう案内しています。

## 試験の出題範囲

ガイドは出題内容を5つのドメインに分けています。

| ドメイン | 配点比率 | 出題内容の例 |
|---|---|---|
| 1. Agentic Architecture & Orchestration | 27% | `stop_reason`によって駆動される[[DefinedTerm/agentic-loop\|エージェントループ]]、コーディネーターとサブエージェントからなるシステム、サブエージェントへのコンテキストの明示的な受け渡し、ルールを決定論的に強制するフック、タスク分解、セッションの再開とフォーク |
| 2. Tool Design & MCP Integration | 18% | 似たツール同士を区別できるツールの説明文、MCPツールの構造化されたエラーレスポンス、各エージェントのツールの制限と`tool_choice`の使用、Claude CodeでのMCPサーバーの設定、組み込みツールRead、Write、Edit、Bash、Grep、Globの使い分け |
| 3. Claude Code Configuration & Workflows | 20% | CLAUDE.mdの階層構造、カスタムスラッシュコマンドとスキル、パス固有のルール、プランモードと直接実行の比較、反復的な改善、CI/CDでのClaude Codeの実行 |
| 4. Prompt Engineering & Structured Output | 20% | 誤検知を減らすための明示的なレビュー基準、few-shotの例、ツール使用とJSONスキーマによる構造化出力、検証と再試行のループ、Message Batches API、複数パスのレビューと独立したレビュー |
| 5. Context Management & Reliability | 15% | 長いやり取りを通じて重要な事実を損なわずに保つこと、エスカレーションのトリガー、エージェント間のエラーの伝播、大規模なコードベースの探索におけるコンテキスト、較正された確信度に基づく人間によるレビュー、統合時の出典の帰属の保持 |

各ドメインは番号付きのタスクステートメントに分けられ、それぞれに測定対象となる知識とスキルが列挙されています。ガイドは出題されないトピックも挙げており、その中にはファインチューニング、APIの認証と課金、MCPサーバーのホスティング、Claudeの内部アーキテクチャと学習、コンピューターユース、ビジョン、ストリーミングの実装、レート制限と料金、クラウドプロバイダーの設定、そしてプロンプトキャッシュについては存在を知っていること以上の詳細が含まれます。

## 試験形式とシナリオ

試験ガイド（バージョン1.1、2026年11月発効）の記載は次のとおりです。

| 項目 | 詳細 |
|---|---|
| 問題数 | 60 |
| 形式 | 多肢選択式と複数回答式。各問題に選択すべき回答の数が示される |
| 構成 | 6つのシナリオのバンクから選ばれる4つのシナリオ |
| 制限時間 | 120分 |
| 実施方法 | 監督付き、オンラインまたはテストセンター |
| 合格点 | 100～1,000の尺度でスケールスコア720 |
| 受験料 | 125米ドル |

認定資格ページにも価格は125米ドルと記載されています（2026-12-03取得）。問題は本番環境のシナリオごとにまとめられており、各シナリオが一連の問題の枠組みとなります。6つのシナリオは、カスタマーサポートの問題解決エージェント、Claude Codeによるコード生成、マルチエージェントのリサーチシステム、開発者の生産性向上ツール、継続的インテグレーションにおけるClaude Code、構造化データの抽出です。ガイドの12問のサンプル問題は、これらのうち4つのシナリオに分けて掲載されています。

この試験は目標準拠型で、合格基準点は基準設定調査によって定められ、難易度がわずかに異なる試験フォームを等化するためにスケールスコアが用いられます。スコアレポートには、合否、スケールスコア、ドメインごとの正答率が示されます。受験登録はAnthropic Partner Academyの認定資格ページから始まり、Pearson VUEで続けて行います。不合格の後には14日、30日、90日の待機期間が設けられ、受験回数は直近12か月間で最大4回までです。

## 準備の方法

ガイドは、Claude Agent SDKでエージェントを構築すること、実際のプロジェクトに合わせてClaude Codeを設定すること、MCPツールを設計してテストすること、構造化データ抽出のパイプラインを構築すること、プロンプトエンジニアリングを練習すること、コンテキスト管理とエスカレーションのパターンを学ぶことを推奨しています。さらに4つの実践演習を加えています。エスカレーションのロジックを備えた複数ツールのエージェント、チーム向けのClaude Codeのセットアップ、検証とバッチ処理を備えた抽出パイプライン、エラーの伝播と出典の追跡を備えたマルチエージェントのリサーチパイプラインです。認定資格ページには、Anthropic Partner Academyの準備コース、試験ガイド、登録ページへのリンクがあります。

## 有効期間と更新

この資格は、授与された日から12か月間有効です。保有者は、変更点を確認したうえでAnthropic Partner Academyで無料かつ監督なしのアセスメントを受けることで、期限内に更新できます。失効した資格には正規の受験料での本試験の受験が必要であり、試験内容が大きく変わった場合、Anthropicは本試験の再受験を求めることがあります。

## Claude認定資格における位置づけ

Claude認定資格は、Associate、Developer、Architectというロール別に構成されており、各ロールはパートナーがすでに行っている業務に対応づけられています。受験者はFoundationsレベルから始め、ロールにProfessionalレベルがある場合はそちらへ進むよう案内されています。Anthropic Partner Academyの認定資格ページ（2026-12-03取得）に掲載されている4つの認定資格は次のとおりです。

| 認定資格 | ロール | レベル | 価格（米ドル） |
|---|---|---|---|
| [[EducationalOccupationalCredential/claude-certified-associate-foundations\|Claude Certified Associate – Foundations]] | Associate | Foundations | $99 |
| [[EducationalOccupationalCredential/claude-certified-developer-foundations\|Claude Certified Developer – Foundations]] | Developer | Foundations | $125 |
| Claude Certified Architect – Foundations | Architect | Foundations | $125 |
| [[EducationalOccupationalCredential/claude-certified-architect-professional\|Claude Certified Architect – Professional]] | Architect | Professional | $175 |

このページで2つのレベルを持つロールはArchitectだけです。この認定資格はその最初の段階であり、[[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]]がその上のレベルです。
