---
title: "Claude Code"
type: "schema:SoftwareApplication"
lang: ja
tags: [Claude Code, コーディングエージェント]
review_status: pending
translated_from: ".wikicommit/entity/en/SoftwareApplication/claude-code.md"
source_commit: "6e6144dd408dc5ac01dfeab40c56f0211e2f0d2a"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "開発者がClaudeとともにコードベースを近代化し拡張するために使うツール。CLI、デスクトップ、IDE、Web、モバイルの各サーフェスで動作し、CLAUDE.mdファイルと設定によって構成され、Skills、プラグイン、ルール、フック、サブエージェント、スラッシュコマンドで拡張できる。"
  featureList:
    - "CLAUDE.mdの階層"
    - "settings.json"
    - "パーミッションモード"
    - "ヘッドレスモードとストリーミングモード"
    - "組み込みコマンド"
    - "Skills"
    - "プラグイン"
    - "ルールファイル"
    - "フック"
    - "サブエージェント"
    - "スラッシュコマンド"
    - "プランモード"
    - "MCPサーバーとの統合"
---

Claude Codeは、開発者がClaudeとともにコードベースに取り組むために使うツールです。[[EducationalOccupationalCredential/claude-certified-developer-foundations|Claude Certified Developer – Foundations]]の試験ガイドの言葉を借りれば、コードベースを「近代化し拡張する（modernize and extend）」ためのものです。コマンドラインインターフェース、デスクトップアプリ、IDE統合、Web、モバイルといった複数のサーフェスで利用でき、CLAUDE.mdやsettings.jsonなどのファイルによって構成されます。Developer – Foundations試験ではClaude Code単独のドメインが設けられており、[[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]]の試験ガイドは、Claudeで本番アプリケーションを構築するための4つの中核技術の1つにClaude Codeを数え、その構成とワークフローに関するドメインを設けています。

## 構成方法

Developer – Foundationsのガイドは、開発者が扱うことを期待される構成要素を挙げています。

- **CLAUDE.mdファイル**。階層を形成し、レベル間に優先順位があります。
- **settings.json**。モデルバージョンの固定（ピン留め）、プロンプトのバージョン管理、プラグインの依存関係、CI統合と並んで、システムの構成の一部をなします。ガイドは、これらの成果物への変更が各環境にどう影響するかを受験者が見極められることを期待しています。
- **パーミッションモード**。[[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]]の試験ガイドは、`default`、`acceptEdits`、`plan`、`auto`、`dontAsk`、`bypassPermissions`を挙げています。
- **セッション管理**。ヘッドレスモードとストリーミングモード、組み込みコマンドとあわせて挙げられています。

Architect – Foundationsのガイドは、CLAUDE.mdファイルの置き場所を具体的に示しています。

| レベル | 場所 |
|---|---|
| ユーザー | `~/.claude/CLAUDE.md` |
| プロジェクト | `.claude/CLAUDE.md`、またはリポジトリのルートにある`CLAUDE.md` |
| ディレクトリ | サブディレクトリ内の`CLAUDE.md`ファイル |

ユーザーレベルの指示はそのユーザーにのみ適用され、バージョン管理を通じてチームメイトと共有されることはありません。一方、プロジェクトレベルの指示はチーム全体に適用されます。

ガイドが挙げるよくある問題は、指示がプロジェクトレベルではなくユーザーレベルに置かれていたために、新しいチームメンバーがその指示を受け取れないというものです。CLAUDE.mdファイルは`@import`で他のファイルを取り込むことができ、これによってモジュール化を保てます。また、1つの大きなCLAUDE.mdの代わりに、トピック別のルールファイルを`.claude/rules/`ディレクトリに置くこともできます。ルールファイルはYAMLフロントマターに`**/*.test.tsx`のようなglobパターンを指定した`paths`フィールドを持つことができ、これによってClaude Codeが一致するファイルを編集しているときにだけ読み込まれます。コードベース全体に散らばったファイルに適用される規約については、ガイドはサブディレクトリのCLAUDE.mdファイルよりもこの方法を推奨しています。`/memory`コマンドを使うと、どのメモリファイルが読み込まれているかを確認できます。

## 拡張方法

繰り返し行われるチームのワークフローについて、Developer – Foundationsのガイドは、Skill、プラグイン、Rulesファイル、フック、サブエージェント、スラッシュコマンドの中から適切な拡張の仕組みを選び、それを作成して配布用にパッケージ化することを受験者に求めています。Skillsは、同じガイドの中で別に行われている機能提供の仕組みの比較にも登場し、そこでは、その機能をどこに置く必要があるか、誰が保守するか、Claudeがそれをどのように見つけて呼び出すかという観点から、組み込みツール、カスタムツール、MCPサーバーと比較されています。

Architect – Foundationsのガイドは、置き場所と選択肢を次のように示しています。

- チームで共有する**スラッシュコマンド**はリポジトリ内の`.claude/commands/`に置き、バージョン管理によって全員が使えるようにします。個人用のものは`~/.claude/commands/`に置きます。
- **Skills**は`.claude/skills/`に`SKILL.md`ファイルとして置き、そのフロントマターは`context: fork`（スキルを分離されたサブエージェントのコンテキストで実行し、その出力がメインの会話を圧迫しないようにする）、`allowed-tools`（スキルが使えるツールを制限する）、`argument-hint`（不足している引数の入力を促す）をサポートします。個人用のバリエーションは、チームメイトに影響しないよう、別の名前で`~/.claude/skills/`に置きます。ガイドは、特定のタスクのためにオンデマンドで呼び出されるスキルと、常に読み込まれ全体共通の標準に適したCLAUDE.mdとを対比しています。
- **MCPサーバー**は、プロジェクトごとに`.mcp.json`で、またはユーザーごとに`~/.claude.json`で構成します。[[DefinedTerm/model-context-protocol|Model Context Protocol]]を参照してください。

1つのチームで実績を上げたワークフローを組織全体に展開する方法として、Architect – Professionalのガイドは、それをプラグイン（スキル、フック、サブエージェント、コマンド、MCP構成を含めることができる）としてパッケージ化し、マーケットプレイスとマネージド設定を通じて配布すること、そしてどの制御を中央で強制し、どれをチームに任せるかを決めて、ワークフローが無人で実行されても安全であり続けるようにすることを説明しています。

## 作業モード

Architect – Foundationsのガイドは、**プランモード**と**直接実行**を区別しています。プランモードは、大規模な変更や複数ファイルにわたる変更、複数の妥当なアプローチがある場合、アーキテクチャ上の判断といった複雑な作業のためのもので、Claude Codeが何かを変更する前にコードベースを調査し、アプローチを設計できるようにします。直接実行は、明確なスタックトレースのある単一ファイルのバグ修正のような、単純で範囲の明確な変更に適しています。両者は組み合わせることができ、たとえばライブラリの移行を計画してから、その計画を実行するといった使い方ができます。ガイドはまた、冗長な調査出力を分離して要約を返す**Exploreサブエージェント**と、長いセッションでコンテキストの使用量を減らすための`/compact`コマンドについても説明しています。セッションは`--resume <session-name>`で名前を指定して再開でき、ガイドはこれを、共通の出発点から分岐するための`fork_session`と組み合わせて説明しています。

## CI/CDでの実行

自動化されたパイプライン向けに、Architect – Foundationsのガイドは、Claude Codeを非対話的に実行してジョブが入力待ちで止まらないようにする`-p`（または`--print`）フラグと、プルリクエストのインラインコメントとして投稿できる、機械可読でスキーマに準拠した出力を得るための`--output-format json`および`--json-schema`フラグを挙げています。テスト基準やレビュー基準といったプロジェクトのコンテキストは、CLAUDE.mdを通じてCI上のClaude Codeに伝えられます。ガイドはまた、コードを生成したセッションは、独立したレビュー用インスタンスに比べて、自らの変更をレビューする効果が低いことにも触れています。

## 利用される場面

Architect – Professionalのガイドは、アーキテクトが選択できるエージェントランタイムの1つとして、Messages APIのループ、セルフホストのAgent SDK、Claude Managed Agentsと並んでヘッドレスのClaude Codeを挙げています。また、開発者の生産性に関する同ガイドのドメインは、安全性と自動化のガードレールの範囲内で、ヘッドレス運用やCI運用を含むチームのワークフロー向けにClaude Codeを構成することを扱っています。

Developer – Foundationsのガイドは、受験者がClaude Codeで成果を出し、GitやGitHub Actionsなどのツールを用いる本番のコードベースやCI/CDパイプライン（制限の厳しいITポリシーを持つエンタープライズ環境を含む）に精通していることを期待しています。Architect – Foundationsのガイドの試験シナリオには、Claude Codeによるコード生成と、継続的インテグレーションのためのClaude Codeが含まれています。Developer – Foundationsのガイドは受験者にClaude Codeに関するAnthropicのドキュメントを案内しており、Architect – Foundationsのガイドは準備として実際のプロジェクトでClaude Codeを構成することを推奨しています。
