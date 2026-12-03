---
title: "Claude Certified Developer – Foundations"
type: "schema:EducationalOccupationalCredential"
lang: en
tags: [claude-certifications, anthropic-partners]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/page/partner-certifications'
    hash: sha256:a4863b5d752c2747c9bdeb776a92b9ccc8b2da26bf2a64887e2001a6640c3ecc
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf'
    hash: sha256:521e0ad3e268468fcbbf7514c62559ea5c84c3818076043b0e3c0123777a4f1b
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "The Foundations-level Claude certification for the Developer role. Its exam guide describes it as validating that an individual can build and deliver production-grade applications, agents and workflows with Claude."
  credentialCategory: "certification"
  educationalLevel: "Foundations"
  url: "https://anthropic-partners.skilljar.com/claude-certified-developer-foundations-certification"
---

Claude Certified Developer – Foundations is the Foundations-level certification in the Developer role of Claude certifications, a family of credentials built only for Anthropic Partners. According to its exam guide, it attests that the holder can take a Claude-based feature, agent or workflow from requirement to shipped software: choosing the architecture and model, integrating the API correctly, engineering prompts and context, building tools and MCP servers, evaluating and debugging behaviour, and building security in from the start. The exam code is CCDVF.

## Who it is for

The Anthropic Partner Academy certifications page (retrieved 2026-12-03) describes the Developer role as engineers who build with the Claude API, [[SoftwareApplication/claude-code|Claude Code]] and Model Context Protocol, from a first integration to agents in production. The exam guide (version 1.1, effective December 7, 2026) names software engineers, AI/ML engineers, full-stack and backend developers, and solutions engineers who turn Claude's capabilities into reliable deployed products, in industries such as healthcare, retail, technology, fintech and enterprise SaaS.

The guide's typical candidate has one to five years of software engineering experience and at least six months of hands-on work with Claude. They are proficient in Python or TypeScript, comfortable with REST APIs, JSON and command-line tools, and understand LLM fundamentals, agents, context management and MCP. They work with the Claude Developer Platform (the Messages API, the Claude Agent SDK and Claude Managed Agents), with Claude Code across its CLI, desktop, IDE, web and mobile surfaces, and with CI/CD pipelines using tools such as Git and GitHub Actions.

The certifications page points people outside the partner programme to an application to become a partner first.

## What the exam covers

The exam guide divides the content into eight domains, weighted by the approximate share of scored items:

| Domain | Weight | What it tests |
|---|---|---|
| 1. Agents and Workflows | 17% | Choosing between a workflow and an agentic architecture and between a self-hosted harness and a managed agent runtime; writing Agent SDK agents and hooks so required actions run deterministically; diagnosing a misbehaving agent from a trace |
| 2. Applications and Integration | 20% | Messages API mechanics such as tool use, streaming, vision, thinking, prompt caching, structured output and stop reasons; realtime versus batch processing; configuration through CLAUDE.md, settings.json, model pinning and CI; resilient handling of Anthropic's error classes |
| 3. Claude Code | 8% | Operating Claude Code across its surfaces, including the CLAUDE.md hierarchy, permission modes and headless mode; choosing and packaging an extension such as a Skill, plugin, Rules file, hook, subagent or slash command |
| 4. Eval, Testing, and Debugging | 10% | Building evaluations with LLM-as-judge harnesses calibrated against human labels, golden sets and regression tests; diagnosing failure modes such as hallucination, refusal, context loss and format drift |
| 5. Model Selection and Optimization | 12% | Tokens, context windows, sampling, adaptive thinking and effort levels; choosing a model tier and planning for behaviour change across releases; finding the main cost driver and fixing it with [[DefinedTerm/prompt-caching\|prompt caching]], batching or token budgets |
| 6. Prompt and Context Engineering | 15% | Managing context in long sessions through compaction, pruning or subagent isolation; revising prompts that regression evaluations show to be failing; strict structured output and defensive parsing; grounding answers in supplied documents with citations and a "not found" answer |
| 7. Security and Safety | 8% | Layered defences against prompt injection and jailbreaks; deterministic guardrails, least privilege and hooks; keeping API keys server-side, scoped and rotated |
| 8. Tools and MCP | 10% | Designing a tool's schema, description, response shape and error handling; building and deploying MCP servers; choosing among built-in tools, custom tools, Skills and MCP |

The guide's three sample questions illustrate the level: fixing a streaming handler that treats the first `content_block_stop` event as the end of the message, placing prompt-cache breakpoints by how often each part of the prompt changes, and rewriting a vague tool description so the model passes an order identifier rather than a customer name.

## Exam format and registration

As stated in the exam guide (version 1.1, effective December 7, 2026):

| Item | Detail |
|---|---|
| Items | 70, of which 60 are scored; the 10 unscored items are not identified |
| Format | Scenario-based multiple choice; each item says how many responses to select |
| Time limit | 120 minutes |
| Delivery | Proctored, online or at a test center |
| Prerequisites | None |
| Passing score | Scaled score of 720 on a 100–1,000 scale |
| Fee | $125 USD |

The certifications page also lists the price as $125 USD (retrieved 2026-12-03). The exam is criterion-referenced: candidates are measured against a fixed standard set by subject matter experts, not against each other. The score report shows pass or fail, the scaled score and the percentage correct in each domain.

Candidates register through their certification page on the Anthropic Partner Academy and continue to Pearson to choose online proctoring (OnVUE) or a test center and to pay. A candidate who fails waits 14, 30 and then 90 days between successive attempts, with at most four attempts at the same exam in a rolling twelve months, and the fee is charged for each attempt.

## How to prepare

The guide requires no particular course and says Anthropic guarantees no resource will lead to a pass. It recommends self-assessing against the blueprint; reading Anthropic's documentation for the Claude Developer Platform, Claude Code and MCP, including how first-party API deployments differ from cloud-platform ones; and building and shipping at least one tool-using agent or workflow that has custom tools or an MCP server, structured outputs, prompt caching, an evaluation against a golden set and deterministic guardrails. The certifications page links prep courses on the Anthropic Partner Academy, the exam guide and a registration page.

## Validity and renewal

The credential is valid for 12 months from the date it is awarded. Holders renew on time with a free, non-proctored assessment on the Anthropic Partner Academy after reviewing what has changed; a lapsed credential requires the full exam at the full fee, and Anthropic may require a full retake if the exam content changes significantly.

## Place among Claude certifications

Claude certifications are organised by role — Associate, Developer and Architect — with each role mapped to the work a partner already does. Candidates are directed to begin at the Foundations level and move on to Professional where a role offers it. As listed on the Anthropic Partner Academy certifications page (retrieved 2026-12-03), the four certifications are:

| Certification | Role | Level | Price (USD) |
|---|---|---|---|
| [[EducationalOccupationalCredential/claude-certified-associate-foundations\|Claude Certified Associate – Foundations]] | Associate | Foundations | $99 |
| Claude Certified Developer – Foundations | Developer | Foundations | $125 |
| [[EducationalOccupationalCredential/claude-certified-architect-foundations\|Claude Certified Architect – Foundations]] | Architect | Foundations | $125 |
| [[EducationalOccupationalCredential/claude-certified-architect-professional\|Claude Certified Architect – Professional]] | Architect | Professional | $175 |

That page lists only a Foundations level for the Developer role.
