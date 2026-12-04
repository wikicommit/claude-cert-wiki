---
title: "Claude Certified Architect – Professional"
type: "schema:EducationalOccupationalCredential"
lang: ja
tags: [Claude認定資格, Anthropicパートナー]
review_status: pending
translated_from: ".wikicommit/entity/en/EducationalOccupationalCredential/claude-certified-architect-professional.md"
source_commit: "6e6144dd408dc5ac01dfeab40c56f0211e2f0d2a"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Architectロールを対象とする、ProfessionalレベルのClaude認定資格。試験ガイドでは、個人がアーキテクトの役割において、Claudeを用いて本番品質のAIソリューションを設計、構築、提供できることを証明する資格と説明されている。"
  credentialCategory: "certification"
  educationalLevel: "Professional"
  url: "https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification"
---

Claude Certified Architect – Professionalは、Anthropicパートナー専用に作られた資格群であるClaude認定資格のうち、ArchitectロールのProfessionalレベルの認定資格です。試験ガイドによれば、この資格は、保有者がClaudeソリューションのライフサイクル全体を担えることを証明します。具体的には、ソリューションの設計とプロトタイピング、モデル、アーキテクチャ、デプロイ先（デプロイメントサーフェス）、APIパターンの選択、エンタープライズシステムへのClaudeの統合、評価とオブザーバビリティを通じた品質保証、セキュリティ、コンプライアンス、ガバナンスの組み込み、そしてアーキテクチャ上の判断をステークホルダーに説明することです。この資格は[[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]]の範囲を土台としており、ガイドはその範囲を前提知識として扱っています。試験コードはCCARPです。

## 対象者

Anthropic Partner Academyの認定資格ページ（2026-12-03取得）は、Architectロールを、Claudeのソリューションを最初から最後まで設計するパートナー、すなわちデプロイ先のプラットフォームを選び、エージェント型のアーキテクチャを形づくり、評価、コスト、安全性について計画を立てるパートナーと説明しています。試験ガイド（バージョン1.1、2026年12月7日発効）は、ビジネス要件と技術的な実装が交わる領域で働く、中堅からシニアレベルのソリューションアーキテクト、AI/MLエンジニア、テクニカルリード、シニアソフトウェアエンジニアを対象としています。典型的な受験者は、システムアーキテクチャまたはプラットフォームエンジニアリングで3年以上、本番環境でのClaudeの実務で6か月以上の経験を持ち、アーキテクチャ上の判断を主導し、クライアントや社内チームに助言し、セキュリティ、法務、経営層のステークホルダーと攻撃対象領域やリスクについて議論する人物です。

ガイドは、Claude Developer Platform、Agent Skills、[[SoftwareApplication/claude-code|Claude Code]]とClaude Agent SDK、[[DefinedTerm/model-context-protocol|Model Context Protocol]]とClaude Managed Agentsを日常的に使っていること、そしてAnthropic APIがAmazon Bedrock、Google Vertex AI、Microsoft Foundryの各デプロイメントサーフェスとどう異なるかを理解していることを求めています。認定資格ページは、パートナープログラムに参加していない人に対して、まずパートナーになるための申請を行うよう案内しています。

## 試験の出題範囲

試験ガイドは出題内容を7つのドメインに分けており、各ドメインの配点比率は採点対象の問題に占めるおおよその割合で示されています。

| ドメイン | 配点比率 | 出題内容の例 |
|---|---|---|
| 1. Solution Design and Architecture | 18% | プロセスのどの部分をClaude、人、またはその両方が担うべきかの判断、ワークフロー型、エージェント型、拡張LLM型、Skillsベースのパターンからの選択、オーケストレーターとサブエージェントへの分解の妥当性の判断、データの所在地（レジデンシー）、コンプライアンス、所有権の制約のもとでのデプロイメントサーフェスとエージェントランタイムの選択 |
| 2. Claude Models, Prompting, and Context Engineering | 13% | モデルのティアの選択、指示が不足したシステムプロンプトの修正、プロンプト手法の選択、トークンの経済性と[[DefinedTerm/prompt-caching\|キャッシュブレークポイント]]、推論の労力（reasoning effort）と、コンテキスト編集、メモリツール、コンパクションといったコンテキストのライフサイクル戦略 |
| 3. Integration | 21% | 最小権限によるツール設定、認証と認可のリスク、RAG、エージェント型検索、コーパス全体をコンテキストに含める方式からの選択、MCP、APIまたはCLIの直接利用、エージェント間のハンドオフからの選択、再試行、バックオフ、冪等性といった信頼性の制御 |
| 4. Evaluation, Testing, and Optimization | 17% | 評価スイートに欠けていた指標の発見、ビジネス成果からの評価の導出、[[DefinedTerm/llm-as-judge\|LLM-as-judge]]のバイアス、実験計画、ログとトレースからの根本原因の切り分け、コストとレイテンシの最適化、モデルバージョンの移行 |
| 5. Governance, Safety, and Risk Management | 16% | ガードレールの配置、取得したドキュメント、ツールの結果、MCPのレスポンス、サードパーティのSkillsに対するプロンプトインジェクション対策、リスクの順位付け、human-in-the-loopのチェックポイントの配置、コンプライアンス上の義務と管理策の対応づけ、バイアスの発生源の特定 |
| 6. Stakeholder Communication and Lifecycle Management | 7% | アーキテクチャでは満たせないコミットメントの発見、アーキテクチャ決定記録の改訂、運用引き継ぎパッケージの完成 |
| 7. Developer Productivity and Operational Enablement | 8% | 組織全体へのClaude Codeワークフローのパッケージ化と配布、権限モード、フック、サブエージェントの設定、AIが生成したコードに対する人間の所有責任の維持 |

ガイドのサンプル問題は、データの所在地に関する要件が拘束力を持つ場合のデプロイメントサーフェスの選択、再試行された支払い呼び出しで二重に支払いが行われないようにするための冪等性キーの追加、そして取り消しのきかない請求の変更について、すべての手順に承認を設けるのではなく単一の承認ゲートを維持すること、を扱っています。またガイドは、他者が作成した成果物、すなわちアーキテクチャ図、設定ファイル、ログ、評価結果、コードを使って練習することを勧めています。試験のシナリオではそうした成果物が提示されるためです。

## 試験形式と受験登録

試験ガイド（バージョン1.1、2026年12月7日発効）の記載は次のとおりです。

| 項目 | 詳細 |
|---|---|
| 問題数 | 70問。うち60問が採点対象で、採点対象外の10問はどれかが明示されない |
| 形式 | シナリオベースの多肢選択式。各問題に選択すべき回答の数が示される |
| 制限時間 | 120分 |
| 実施方法 | 監督付き、オンラインまたはテストセンター |
| 受験資格 | なし。準備としてArchitect – Foundations認定資格の取得が推奨される |
| 合格点 | 100～1,000の尺度でスケールスコア720 |
| 受験料 | 175米ドル |

認定資格ページにも価格は175米ドルと記載されています（2026-12-03取得）。この試験は目標準拠型で、スコアレポートには合否、スケールスコア、ドメインごとの正答率が示されます。受験登録はAnthropic Partner Academyの認定資格ページから始まり、Pearsonで続けて行います。不合格の後には14日、30日、90日の待機期間が設けられ、受験回数は直近12か月間で最大4回まで、受験料は毎回かかります。

## 準備の方法

ガイドは特定のコースの受講を求めていません。ガイドが推奨しているのは、ブループリントに照らした自己評価、Architect – Foundationsの試験ガイドの確認、Anthropicのドキュメントと、4つのデプロイメントサーフェス間での機能の提供状況やデータの取り扱いの違いの学習、そして、モデルとサーフェスの選択、プロンプトとコンテキストのエンジニアリング、検索またはツールの統合、評価スイート、オブザーバビリティ、多層的なガードレールを備えたエンドツーエンドのClaudeソリューションを、少なくとも1つ本番環境で提供することです。認定資格ページには、Anthropic Partner Academyの準備コース、試験ガイド、登録ページへのリンクがあります。

## 有効期間と更新

この資格は、授与された日から12か月間有効です。期限内の更新は、変更点を確認したうえでAnthropic Partner Academyで受ける、無料かつ監督なしのアセスメントによって行います。失効した資格には正規の受験料での本試験の受験が必要であり、試験内容が大きく変わった場合、Anthropicは本試験の再受験を求めることがあります。

## Claude認定資格における位置づけ

Claude認定資格は、Associate、Developer、Architectというロール別に構成されており、各ロールはパートナーがすでに行っている業務に対応づけられています。受験者はFoundationsレベルから始め、ロールにProfessionalレベルがある場合はそちらへ進むよう案内されています。Anthropic Partner Academyの認定資格ページ（2026-12-03取得）に掲載されている4つの認定資格は次のとおりです。

| 認定資格 | ロール | レベル | 価格（米ドル） |
|---|---|---|---|
| [[EducationalOccupationalCredential/claude-certified-associate-foundations\|Claude Certified Associate – Foundations]] | Associate | Foundations | $99 |
| [[EducationalOccupationalCredential/claude-certified-developer-foundations\|Claude Certified Developer – Foundations]] | Developer | Foundations | $125 |
| [[EducationalOccupationalCredential/claude-certified-architect-foundations\|Claude Certified Architect – Foundations]] | Architect | Foundations | $125 |
| Claude Certified Architect – Professional | Architect | Professional | $175 |

このページの一覧でProfessionalレベルの認定資格はこれだけであり、[[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]]の上に位置づけられています。
