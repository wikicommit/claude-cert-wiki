---
title: "Claude Certified Architect – Professional"
type: "schema:EducationalOccupationalCredential"
lang: en
tags: [claude-certifications, anthropic-partners]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/page/partner-certifications'
    hash: sha256:a4863b5d752c2747c9bdeb776a92b9ccc8b2da26bf2a64887e2001a6640c3ecc
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf'
    hash: sha256:1c1bc243f892aff26f325c693e6ab7d0ff242dcd64cc496445f0e56aebdcf8f2
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "The Professional-level Claude certification for the Architect role. Its exam guide describes it as validating that an individual can design, build and deliver production-grade AI solutions with Claude in an architect role."
  credentialCategory: "certification"
  educationalLevel: "Professional"
  url: "https://anthropic-partners.skilljar.com/claude-certified-architect-professional-certification"
---

Claude Certified Architect – Professional is the Professional-level certification in the Architect role of Claude certifications, a family of credentials built only for Anthropic Partners. According to its exam guide, it attests that the holder can own the whole lifecycle of a Claude solution: designing and prototyping it, choosing models, architectures, deployment surfaces and API patterns, integrating Claude into enterprise systems, assuring quality through evaluation and observability, building in security, compliance and governance, and explaining architectural decisions to stakeholders. It builds on the scope of [[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]], which the guide treats as assumed knowledge. The exam code is CCARP.

## Who it is for

The Anthropic Partner Academy certifications page (retrieved 2026-12-03) describes the Architect role as partners who design Claude solutions from start to finish — choosing deployment platforms, shaping agentic architectures, and planning for evaluation, cost and safety. The exam guide (version 1.1, effective December 7, 2026) aims at mid- to senior-level solution architects, AI/ML engineers, technical leads and senior software engineers who work where business requirements meet technical implementation. Its typical candidate has three or more years in systems architecture or platform engineering and at least six months of hands-on work with Claude in production, leads architectural decisions, advises clients or internal teams, and discusses attack surfaces and risk with security, legal and executive stakeholders.

The guide expects daily work with the Claude Developer Platform, Agent Skills, [[SoftwareApplication/claude-code|Claude Code]] and the Claude Agent SDK, the [[DefinedTerm/model-context-protocol|Model Context Protocol]] and Claude Managed Agents, and an understanding of how the Anthropic API differs from the Amazon Bedrock, Google Vertex AI and Microsoft Foundry deployment surfaces. The certifications page points people outside the partner programme to an application to become a partner first.

## What the exam covers

The exam guide divides the content into seven domains, weighted by the approximate share of scored items:

| Domain | Weight | Examples of what it tests |
|---|---|---|
| 1. Solution Design and Architecture | 18% | Deciding which parts of a process Claude, people or both should handle; choosing among workflow, agentic, augmented-LLM and Skills-based patterns; judging orchestrator/subagent decompositions; choosing a deployment surface and agent runtime under residency, compliance and ownership constraints |
| 2. Claude Models, Prompting, and Context Engineering | 13% | Choosing a model tier; fixing an underspecified system prompt; choosing a prompting technique; token economics and [[DefinedTerm/prompt-caching\|cache breakpoints]]; reasoning effort and context lifecycle strategies such as context editing, the memory tool and compaction |
| 3. Integration | 21% | Least-privilege tool configuration; authentication and authorization risks; choosing between RAG, agentic search and full-corpus context; choosing between MCP, direct API or CLI, and agent-to-agent handoff; reliability controls such as retries, backoff and idempotency |
| 4. Evaluation, Testing, and Optimization | 17% | Finding the metric an evaluation suite was missing; deriving evaluations from business outcomes; [[DefinedTerm/llm-as-judge\|LLM-as-judge]] bias; experiment design; root-cause isolation from logs and traces; cost and latency optimization; model version migration |
| 5. Governance, Safety, and Risk Management | 16% | Guardrail placement; prompt-injection controls for retrieved documents, tool results, MCP responses and third-party Skills; ranking risks; placing human-in-the-loop checkpoints; mapping compliance obligations to controls; identifying sources of bias |
| 6. Stakeholder Communication and Lifecycle Management | 7% | Spotting commitments an architecture cannot meet; revising architecture decision records; completing operational handoff packages |
| 7. Developer Productivity and Operational Enablement | 8% | Packaging and distributing Claude Code workflows across an organisation; configuring permission modes, hooks and subagents; keeping human ownership of AI-generated code |

The guide's sample questions concern choosing a deployment surface when data residency is binding, adding an idempotency key so retried payment calls do not pay twice, and keeping a single approval gate on an irreversible billing change rather than gating every step. It also advises practising on artifacts produced by others — architecture diagrams, configuration files, logs, evaluation results and code — because exam scenarios present them.

## Exam format and registration

As stated in the exam guide (version 1.1, effective December 7, 2026):

| Item | Detail |
|---|---|
| Items | 70, of which 60 are scored; the 10 unscored items are not identified |
| Format | Scenario-based multiple choice; each item says how many responses to select |
| Time limit | 120 minutes |
| Delivery | Proctored, online or at a test center |
| Prerequisites | None; the Architect – Foundations certification is recommended preparation |
| Passing score | Scaled score of 720 on a 100–1,000 scale |
| Fee | $175 USD |

The certifications page also lists the price as $175 USD (retrieved 2026-12-03). The exam is criterion-referenced, and the score report shows pass or fail, the scaled score and the percentage correct per domain. Registration starts on the Anthropic Partner Academy certification page and continues at Pearson; failed attempts are followed by waiting periods of 14, 30 and 90 days, with at most four attempts in a rolling twelve months and the fee charged each time.

## How to prepare

The guide requires no particular course. It recommends self-assessing against the blueprint, reviewing the Architect – Foundations exam guide, studying Anthropic's documentation along with the differences in feature availability and data handling across the four deployment surfaces, and delivering at least one end-to-end Claude solution in production with model and surface selection, prompt and context engineering, retrieval or tool integration, an evaluation suite, observability and layered guardrails. The certifications page links prep courses on the Anthropic Partner Academy, an exam guide and a registration page.

## Validity and renewal

The credential is valid for 12 months from the date it is awarded. On-time renewal is a free, non-proctored assessment on the Anthropic Partner Academy taken after reviewing what has changed; a lapsed credential requires the full exam at the full fee, and Anthropic may require a full retake if the exam content changes significantly.

## Place among Claude certifications

Claude certifications are organised by role — Associate, Developer and Architect — with each role mapped to the work a partner already does. Candidates are directed to begin at the Foundations level and move on to Professional where a role offers it. As listed on the Anthropic Partner Academy certifications page (retrieved 2026-12-03), the four certifications are:

| Certification | Role | Level | Price (USD) |
|---|---|---|---|
| [[EducationalOccupationalCredential/claude-certified-associate-foundations\|Claude Certified Associate – Foundations]] | Associate | Foundations | $99 |
| [[EducationalOccupationalCredential/claude-certified-developer-foundations\|Claude Certified Developer – Foundations]] | Developer | Foundations | $125 |
| [[EducationalOccupationalCredential/claude-certified-architect-foundations\|Claude Certified Architect – Foundations]] | Architect | Foundations | $125 |
| Claude Certified Architect – Professional | Architect | Professional | $175 |

It is the only Professional-level certification in that page's list, and it sits above [[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]].
