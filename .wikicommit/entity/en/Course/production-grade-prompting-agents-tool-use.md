---
title: "Production-Grade Prompting, Agents & Tool Use"
type: "schema:Course"
lang: en
tags: [anthropic-courses, claude-certifications]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/production-grade-prompting-agents-tool-use'
    hash: sha256:cde293e9d9e86b8cf3daf75c6235b9b401eec5b5833594550944f56010d1b80f
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free course, the second of five in the Claude Certified Developer - Foundations Prep Course, on building a first production integration on Claude with reliable prompts, tools, context management and agent loops."
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/production-grade-prompting-agents-tool-use"
---

Production-Grade Prompting, Agents & Tool Use is a free course on building a first production integration on Claude: prompts that hold up, tools Claude uses correctly, managed context, and agent loops. It is course 2 of 5 in the [[Course/claude-certified-developer-foundations-prep-course|Claude Certified Developer - Foundations Prep Course]].

## How the course is framed

The course separates writing code that uses Claude from using Claude to write code, and it is about the first. Each topic is tied to a particular way an integration fails: a prompt that seemed solid breaks on real input, a stream fails partway through, an agent runs past its budget, or an action turns out to be irreversible. Its premise is that spotting and avoiding these failures early is what makes an integration reliable and affordable in production.

## What learners should be able to do afterwards

The stated learning objectives cover eight areas:

| Area | What the learner should be able to do |
|---|---|
| Prompting | Write production-ready prompts with system prompts, XML tags, few-shot examples and output constraints, and diagnose why a prompt underperforms when first results miss |
| Extended thinking | Decide when to turn on extended thinking, set a thinking budget, and handle thinking blocks correctly across tool-use turns |
| Tool use | Define a tool schema Claude selects correctly, build the tool-use loop, handle multi-turn message blocks, and tell when a single tool call or several parallel calls fit |
| Streaming | Consume a streamed response, assemble its events into complete content blocks, and recover cleanly when the stream is interrupted |
| Context engineering | Keep multi-turn agent sessions within budget without losing continuity, by managing the context window, compacting, clearing history and handing off to subagents |
| Production agents | Choose between workflow and agent patterns, wire tools and context into a working [[DefinedTerm/agentic-loop\|loop]], pick a wiring path that fits the deployment's constraints, and add human-in-the-loop (HITL) checkpoints where actions cannot be undone |
| Agent memory | Keep agent state across sessions with persistent storage patterns and the right memory scope, without inflating context cost |
| Files and batches | Send images and PDFs with the correct message block structure, use the Files API for reusable assets, and submit high-volume work through the Message Batches API so it completes asynchronously |
