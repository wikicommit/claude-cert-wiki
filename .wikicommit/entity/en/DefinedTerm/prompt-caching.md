---
title: "Prompt caching"
type: "schema:DefinedTerm"
lang: en
tags: [claude-api, cost-optimization]
sources:
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf'
    hash: sha256:521e0ad3e268468fcbbf7514c62559ea5c84c3818076043b0e3c0123777a4f1b
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf'
    hash: sha256:1c1bc243f892aff26f325c693e6ab7d0ff242dcd64cc496445f0e56aebdcf8f2
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A Messages API feature that lets repeated requests reuse a prompt prefix that matches exactly up to a cache breakpoint. Where the breakpoints are placed decides whether anything is reused, and it is one of the optimizations for bringing down cost when input tokens dominate."
---

Prompt caching is a feature of the Claude Messages API that lets a request reuse work already done for an identical earlier prompt prefix. A cache is matched on the exact prefix up to a point marked in the request, called a cache breakpoint, so whether anything is reused depends on where the breakpoints sit relative to the parts of the prompt that change. The [[EducationalOccupationalCredential/claude-certified-developer-foundations|Claude Certified Developer – Foundations]] exam guide treats it both as part of Messages API mechanics and as one of the optimizations for bringing down cost when input tokens dominate.

## How matching works

Because the match is on an exact prefix ending at a breakpoint, anything that differs between requests before the breakpoint prevents reuse. The Developer – Foundations guide's worked example puts it directly: a single breakpoint placed after the user's question makes every request's prefix unique, so the cache is never read. Extending how long cached entries live does not help in that case, because entries that are never matched gain nothing from surviving longer.

## Placing breakpoints

The Developer – Foundations guide distinguishes single, layered and rolling breakpoints and treats checkpoint placement as a skill in its own right. Layering means placing breakpoints according to how often each part of the prompt changes, so that each prefix is reused on its own schedule.

Its example is a document-review service whose every request contains, in order:

| Part of the prompt | How often it changes | Breakpoint |
|---|---|---|
| System prompt and tool definitions (several thousand tokens) | Never | After this part, so the prefix is shared across every customer |
| Per-customer policy document | A few times a day | After this part, so the prefix is shared across that customer's questions |
| User's question | Every request | None |

With the original single breakpoint after the question, usage data showed almost no cache reads and input tokens remained the largest cost. Moving to the two layered breakpoints gives the largest saving without changing what the model sees, which that guide sets against two alternatives: switching to a smaller model tier, which changes behaviour and quality, and trimming the system prompt and tool descriptions, which saves only a little and risks changing behaviour.

## Where it fits in optimization

The Developer – Foundations guide lists prompt caching beside batch processing and token budgets as optimizations to choose once usage or cost data has shown which cost driver dominates, and expects candidates to estimate the effect of the change they choose.

The [[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]] exam guide frames the same idea as packaging: for a repeated sequence of prompts, candidates apply cache breakpoints and modular or Skill-based packaging so that stable content comes before dynamic content and reuse across the call pattern is as high as possible. It also expects them to analyse how a context is composed and how caching behaves against a token budget and call volume, and to read cache hit rates in cost and latency telemetry to see where spend or latency is concentrated.
