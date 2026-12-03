---
title: "Claude Certified Architect – Foundations"
type: "schema:EducationalOccupationalCredential"
lang: en
tags: [claude-certifications, anthropic-partners]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/page/partner-certifications'
    hash: sha256:a4863b5d752c2747c9bdeb776a92b9ccc8b2da26bf2a64887e2001a6640c3ecc
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf'
    hash: sha256:6ea829e9b934f4d6ea743a15da1f7176dfd5231e0fefc2840f176cb6fde57c31
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "The Foundations-level Claude certification for the Architect role. Its exam guide describes it as validating that practitioners can make informed trade-off decisions when implementing real-world solutions with Claude."
  credentialCategory: "certification"
  educationalLevel: "Foundations"
  url: "https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification"
---

Claude Certified Architect – Foundations is the Foundations-level certification in the Architect role of Claude certifications, a family of credentials built only for Anthropic Partners. According to its exam guide, it tests whether practitioners can make sound trade-off decisions when building real solutions with Claude, across [[SoftwareApplication/claude-code|Claude Code]], the Claude Agent SDK, the Claude API and the [[DefinedTerm/model-context-protocol|Model Context Protocol]] (MCP). Candidates must show practical judgment about architecture, configuration and trade-offs in production, not only conceptual knowledge. The exam code is CCARF.

## Who it is for

The Anthropic Partner Academy certifications page (retrieved 2026-12-03) describes the Architect role as partners who design Claude solutions from start to finish — choosing deployment platforms, shaping agentic architectures, and planning for evaluation, cost and safety. The exam guide (version 1.1, effective November 2026) describes the ideal candidate as a solution architect who designs and implements production applications with Claude and typically has more than six months of practical experience with the Claude APIs, Agent SDK, Claude Code and MCP. Its list of hands-on experience includes building multi-agent applications with the Agent SDK, configuring Claude Code for teams with CLAUDE.md files, Agent Skills, MCP servers and plan mode, designing MCP tool and resource interfaces, engineering prompts for reliable structured output, managing context windows, integrating Claude into CI/CD pipelines, and deciding on escalation and error handling.

The certifications page points people outside the partner programme to an application to become a partner first.

## What the exam covers

The guide divides the content into five domains:

| Domain | Weight | Examples of what it tests |
|---|---|---|
| 1. Agentic Architecture & Orchestration | 27% | [[DefinedTerm/agentic-loop\|Agentic loops]] driven by `stop_reason`; coordinator–subagent systems; passing context to subagents explicitly; hooks that enforce rules deterministically; task decomposition; resuming and forking sessions |
| 2. Tool Design & MCP Integration | 18% | Tool descriptions that tell similar tools apart; structured error responses for MCP tools; limiting each agent's tools and using `tool_choice`; configuring MCP servers in Claude Code; choosing among the built-in tools Read, Write, Edit, Bash, Grep and Glob |
| 3. Claude Code Configuration & Workflows | 20% | The CLAUDE.md hierarchy; custom slash commands and skills; path-specific rules; plan mode versus direct execution; iterative refinement; running Claude Code in CI/CD |
| 4. Prompt Engineering & Structured Output | 20% | Explicit review criteria to cut false positives; few-shot examples; structured output through tool use and JSON schemas; validation and retry loops; the Message Batches API; multi-pass and independent review |
| 5. Context Management & Reliability | 15% | Keeping key facts intact over long interactions; escalation triggers; error propagation between agents; context in large codebase exploration; human review with calibrated confidence; preserving source attribution in synthesis |

Each domain is broken into numbered task statements, each listing the knowledge and skills it measures. The guide also lists topics that will not appear, among them fine-tuning, API authentication and billing, hosting MCP servers, Claude's internal architecture and training, computer use, vision, streaming implementation, rate limits and pricing, cloud-provider configuration, and prompt caching details beyond knowing that it exists.

## Exam format and scenarios

As stated in the exam guide (version 1.1, effective November 2026):

| Item | Detail |
|---|---|
| Items | 60 |
| Format | Multiple-choice and multiple-response; each item says how many responses to select |
| Structure | 4 scenarios drawn from a bank of 6 |
| Time limit | 120 minutes |
| Delivery | Proctored, online or at a test center |
| Passing score | Scaled score of 720 on a 100–1,000 scale |
| Fee | $125 USD |

The certifications page also lists the price as $125 USD (retrieved 2026-12-03). Questions are grouped under production scenarios, each of which frames a set of items. The six scenarios are a customer support resolution agent, code generation with Claude Code, a multi-agent research system, developer productivity tools, Claude Code in continuous integration, and structured data extraction. The guide's twelve sample questions are grouped under four of these scenarios.

The exam is criterion-referenced, with the cut score set through a standard-setting study, and scaled scoring is used to equate forms of slightly different difficulty. The score report gives pass or fail, the scaled score and the percentage correct per domain. Registration starts on the Anthropic Partner Academy certification page and continues at Pearson VUE; failed attempts are followed by waiting periods of 14, 30 and 90 days, with at most four attempts in a rolling twelve months.

## How to prepare

The guide recommends building an agent with the Claude Agent SDK, configuring Claude Code for a real project, designing and testing MCP tools, building a structured data extraction pipeline, practising prompt engineering, and studying context management and escalation patterns. It adds four hands-on exercises: a multi-tool agent with escalation logic, a Claude Code setup for a team, an extraction pipeline with validation and batch processing, and a multi-agent research pipeline with error propagation and source tracking. The certifications page links prep courses on the Anthropic Partner Academy, an exam guide and a registration page.

## Validity and renewal

The credential is valid for 12 months from the date it is awarded. Holders renew on time with a free, non-proctored assessment on the Anthropic Partner Academy after reviewing what has changed; a lapsed credential requires the full exam at the full fee, and Anthropic may require a full retake if the exam content changes significantly.

## Place among Claude certifications

Claude certifications are organised by role — Associate, Developer and Architect — with each role mapped to the work a partner already does. Candidates are directed to begin at the Foundations level and move on to Professional where a role offers it. As listed on the Anthropic Partner Academy certifications page (retrieved 2026-12-03), the four certifications are:

| Certification | Role | Level | Price (USD) |
|---|---|---|---|
| [[EducationalOccupationalCredential/claude-certified-associate-foundations\|Claude Certified Associate – Foundations]] | Associate | Foundations | $99 |
| [[EducationalOccupationalCredential/claude-certified-developer-foundations\|Claude Certified Developer – Foundations]] | Developer | Foundations | $125 |
| Claude Certified Architect – Foundations | Architect | Foundations | $125 |
| [[EducationalOccupationalCredential/claude-certified-architect-professional\|Claude Certified Architect – Professional]] | Architect | Professional | $175 |

On that page the Architect role is the only one with two levels. This certification is its first step; [[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]] is the level above it.
