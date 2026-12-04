---
title: "Responsible AI, Safety & Risk for Architects"
type: "schema:Course"
lang: ja
tags: [Anthropicコース, Claude認定資格]
review_status: pending
translated_from: ".wikicommit/entity/en/Course/responsible-ai-safety-risk-for-architects.md"
source_commit: "5d3958d6dc341cb425edd2b3c60e30a0b67e18ca"
translated_at: "2026-12-04"
translated_by: "claude-opus-5-5"
translated_with: "0.12.0"

properties:
  description: "Claude Certified Architect - Professional Prep Courseを構成する5つのコースのうち3番目にあたる無料コースで、稼働中のClaudeシステムに必要な安全制御の全体を設計し、それぞれの制御が機能しなかったときに何が起きるかを決めることを扱う。"
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/responsible-ai-safety-risk-for-architects"
---

Responsible AI, Safety & Risk for Architectsは、本番環境で稼働するClaudeシステムを取り巻く安全制御の設計を扱う無料コースである。[[Course/claude-certified-architect-professional-prep-course|Claude Certified Architect - Professional Prep Course]]の5つのコースのうち3番目にあたり、このプレップコースは[[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]]認定資格に向けて受講者を準備させるものである。コースの軸となる問いは、どの制御によって、Claudeが本来対応すべき依頼を拒否したり、不公平な結果を生み出したり、誰も承認していない行動を取ったりすることを防ぐのか、というものである。

## 安全性へのアプローチ

このコースは、安全性を一つの仕組みとしてではなく、依頼がたどる経路に沿って配置された一連の制御として扱う。それぞれの制御には隙間があり、後段の制御がそれを補わなければならない。コースの説明によれば、アーキテクトの仕事は、各制御をどこに置くか、そしてそのうちの一つが機能しなかったときにシステムがどう振る舞うかを決めることである。コースは、安全設計が破綻する最も一般的な形として、ある一つの失敗を取り上げている。それは、実際には一度も与えられていないルールをClaudeが守ってくれると想定してしまうことである。

## 受講後にできるようになること

掲げられている学習目標は次のとおりである。

- モデルの学習によって低減されるものと、アプリケーション層が依然として強制しなければならないものとを切り分ける。
- 入力のスクリーニング、出力のスクリーニング、ツール呼び出しの認可を依頼の経路上の適切な位置に配置し、モデルベースのチェックと決定論的なチェックのどちらを使うかを選ぶことで、システムがフェイルオープンではなくフェイルクローズになるようにする。
- システムが不平等な結果を生みうる箇所を見つけ、ユーザー、規制当局、チーム自身のデバッグ担当者が必要とする説明を定義することで、公平性と透明性を設計に組み込む。
- 確信度、どの程度取り消しが可能か、誤った答えがどれだけのコストをもたらすかに応じて、各判断を適切なレビュー担当者または意思決定者に回し、レビューの労力が必要な箇所に向かうようにする。
- すべてのコンプライアンス上の義務を、名前の付いた制御、担当者、エビデンスとなる成果物に結び付け、アーキテクチャを正確に監査できるようにする。
