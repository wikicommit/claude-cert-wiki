---
title: "Claude Certified Developer – Professional"
type: "schema:EducationalOccupationalCredential"
lang: en
tags: [claude-certifications, anthropic-partners]
sources:
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794947325/Claude_Certified_Developer-Professional_Exam_Guide.pdf'
    hash: sha256:8393e9e3f8422b175d2e013cefa04a901e37f1c52520c1a7b79fb2de8e05c4f5
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "The Professional-level Claude certification for the Developer role. Its exam guide describes it as validating that an individual can operate Claude-powered applications, agents and workflows in production at scale."
  credentialCategory: "certification"
  educationalLevel: "Professional"
---

Claude Certified Developer – Professional is the Professional-level certification for developers in the Claude certification program. According to its exam guide (version 1.0, effective November 2026), it attests that the holder can run Claude-based systems in production at scale: instrumenting them, diagnosing complex failures, gating releases on evaluations, keeping cost and latency under control across a fleet, and hardening tool-using agents against adversarial input. It builds on the scope of [[EducationalOccupationalCredential/claude-certified-developer-foundations|Claude Certified Developer – Foundations]], whose content the guide treats as assumed knowledge. The exam code is CCDVP.

## Who it is for

The guide describes the shift from Foundations as moving from building and shipping to operating. Its audience is technical professionals who own Claude systems in production: senior and staff software engineers, platform and site reliability engineers extending their practice to LLM systems, and solutions engineers responsible for deployed Claude applications. Such candidates answer for uptime and quality service level objectives (SLOs), respond to incidents, control spend across applications and tenants, and increasingly direct fleets of coding agents that do engineering work under their supervision. The guide names healthcare, financial services, government and enterprise SaaS as typical settings.

The intended candidate works daily with the Messages API, the Agent SDK, Claude Managed Agents, [[SoftwareApplication/claude-code|Claude Code]] and MCP, understands how first-party API deployments differ from cloud-platform deployments, and has built and deployed at least one tool-using agent in production — not only a chatbot or summarizer backed by an LLM.

## What the exam covers

The exam guide divides the content into eight domains, weighted by the approximate share of scored items:

| Domain | Weight | What it tests |
|---|---|---|
| 1. Advanced Agent Architecture and Orchestration | 17% | Supervisor/worker hierarchies, parallel subagents and approval flows; checkpointing and resumable sessions that survive restarts and model changes; when to move a running system between workflow and agentic patterns; context compaction, persistent memory and keeping large tool catalogs out of context |
| 2. Production Integration, Reliability, and Knowledge Grounding | 20% | Retries, circuit breakers and fallbacks that tell rate limits, safety refusals and context-window stops apart; rate-limit, queueing and multi-tenant quota design; remote MCP deployment and progressive rollout of prompt and model changes; retrieval design, including agentic search versus RAG, hybrid search and reranking |
| 3. Observability and Production Monitoring | 12% | Distributed traces for agent loops and tool calls, token and cost metrics, and privacy-aware content capture; service level indicators (SLIs), SLOs, alerting and drift detection; sampling and cohort analysis of high-volume traces |
| 4. Advanced Debugging and Incident Response | 10% | Locating a failure among model output, harness, tools and data, with refusals treated as a failure class; triage, rollback and turning incidents into regression evaluations and postmortems |
| 5. Evaluation Engineering and Quality Assurance | 12% | Offline evaluation systems with golden sets, regression suites and CI/CD gates, kept valid against contamination and saturation; [[DefinedTerm/llm-as-judge\|LLM-as-judge]] calibration and bias; online measurement through live-traffic sampling and A/B tests |
| 6. Cost and Latency Optimization at Scale | 8% | Cost modelling, model routing and cascades, caching strategy, batch-versus-realtime economics and per-tenant budgets; separating time-to-first-token from total latency |
| 7. Runtime Guardrails and Production Security | 11% | Layered guardrails such as filtering, PII redaction, hook-based policy and approval gates; defending tool-using agents against prompt injection, tool and memory poisoning and exfiltration, drawing on the OWASP Top 10 for LLM Applications and the NIST AI Risk Management Framework; agent identity, workload identity federation and audit logging |
| 8. Agent Fleet Operations for Software Delivery | 10% | Parallel agents on isolated worktrees with a merge strategy; introducing AI code review in shadow mode and calibrating it before it gates merges; unattended, scheduled and event-driven agents; organisation-wide coding-agent settings, MCP allowlists and governance |

The guide's three sample questions show the level: splitting a single retry path so that rate limits, length stops and declined requests are each handled differently; fixing an LLM judge with position bias before letting it gate releases; and closing a data-exfiltration path in a support agent with recipient allowlisting or approval and narrower CRM access rather than a stronger prompt.

## Exam format and registration

As stated in the exam guide (version 1.0, effective November 2026):

| Item | Detail |
|---|---|
| Items | 70, of which 60 are scored; the 10 unscored items are not identified |
| Format | Scenario-based multiple-choice and multiple-response; each item says how many responses to select |
| Time limit | 120 minutes |
| Delivery | Proctored, online or at a test center |
| Prerequisites | None; the Developer – Foundations certification is recommended preparation |
| Passing score | Scaled score of 720 on a 100–1,000 scale |
| Fee | $175 USD |

The exam is criterion-referenced, measuring each candidate against a fixed standard rather than against other candidates, and the score report shows pass or fail, the scaled score and the percentage correct per domain. Registration starts from the certification page on the Anthropic Partner Academy and continues at Pearson, where the candidate chooses online proctoring (OnVUE) or a test center. Retakes follow waiting periods of 14, 30 and 90 days after successive failures, with at most four attempts in a rolling twelve months and the fee charged each time.

## How to prepare

The guide names no required course and makes no guarantee about any resource. It recommends self-assessing against the blueprint, reviewing the Developer – Foundations exam guide, reading Anthropic's documentation for the Claude API, Agent SDK, Claude Managed Agents, Claude Code and MCP, and operating at least one tool-using agent in production with distributed tracing, cost telemetry, SLIs and SLOs, a release-gating evaluation suite, layered guardrails and an incident and postmortem practice.

## Validity and renewal

The credential is valid for 12 months from the date it is awarded. Renewal on time is free, through a non-proctored assessment on the Anthropic Partner Academy taken after reviewing what has changed; a lapsed credential means sitting the full exam again at the full fee, and Anthropic may require a full retake if the exam content changes significantly.
