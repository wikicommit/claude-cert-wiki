---
title: "Agentic loop"
type: "schema:DefinedTerm"
lang: en
tags: [agents, claude-api]
sources:
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf'
    hash: sha256:6ea829e9b934f4d6ea743a15da1f7176dfd5231e0fefc2840f176cb6fde57c31
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "The control loop of a tool-using Claude agent: send a request, check stop_reason, run the tools Claude asked for, append their results, and repeat until Claude ends its turn."
---

An agentic loop is the control flow that lets a Claude agent carry out a task on its own by calling tools over several turns. Each pass sends the conversation to Claude, inspects why the response stopped, runs any tools Claude asked for, and adds their results to the conversation before the next request. The [[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]] exam guide makes designing and implementing such loops the first task statement of its largest domain, Agentic Architecture & Orchestration.

## How the loop runs

The guide describes the lifecycle in four steps:

1. Send a request to Claude.
2. Inspect `stop_reason` in the response: `"tool_use"` means Claude wants a tool run, `"end_turn"` means it has finished.
3. If tools were requested, execute them.
4. Append the tool results to the conversation history so Claude can reason about its next action, then send the next request.

The loop continues while `stop_reason` is `"tool_use"` and ends when it is `"end_turn"`. Because results are appended between iterations, each new request carries what the tools returned, and the model's next decision takes that information into account.

## Model-driven decisions versus fixed sequences

In an agentic loop, Claude decides which tool to call next based on the context in front of it. The guide contrasts this with pre-configured decision trees or fixed tool sequences, where the order is set in advance. Where the order of steps is a hard business requirement — the guide's example is verifying a customer's identity before any refund — it recommends enforcing that order in code with hooks or prerequisite gates, because prompt instructions alone still fail some of the time.

## Common mistakes

The guide names three anti-patterns for deciding when the loop is done, all of which replace the `stop_reason` check with something else:

- parsing natural-language signals in Claude's reply to decide whether to stop;
- relying on an arbitrary iteration cap as the main way of stopping;
- treating the presence of assistant text as a sign that the task is complete.

The guide's first preparation exercise asks candidates to build a loop that checks `stop_reason` and handles both `"tool_use"` and `"end_turn"` correctly, alongside tools with structured errors and a hook that enforces a business rule.
