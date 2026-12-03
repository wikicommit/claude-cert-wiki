---
title: "Claude Certified Developer - Foundations Prep Course"
type: "schema:Course"
lang: en
tags: [anthropic-courses, claude-certifications]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/page/claude-certification-exam-prep-courses'
    hash: sha256:f629974f19807fa6c671bafe33649ef1b77683855e3c6e033ba4ed4b8c61e09d
  - type: url
    url: 'https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations'
    hash: sha256:3ac7362a5f6340076a6d018bd52e3169cce1d332b93865ff79b6b36990463e23
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free set of five courses on Anthropic's partner learning platform, listed among the Claude certification exam prep courses, for preparing for the Claude Certified Developer – Foundations exam. It teaches hands-on builders to run Claude as a production system that is reliable, affordable and controllable."
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations"
  coursePrerequisites:
    - "[[Course/claude-101|Claude 101]]"
    - "[[Course/claude-code-101|Claude Code 101]]"
    - "[[Course/claude-platform-101|Claude Platform 101]]"
    - "[[Course/claude-code-in-action|Claude Code in Action]]"
    - "[[Course/ai-fluency-framework-foundations|AI Fluency: Framework & Foundations]]"
    - "[[Course/building-with-the-claude-api|Building with the Claude API]]"
    - "[[Course/introduction-to-model-context-protocol|Introduction to Model Context Protocol]]"
    - "[[Course/model-context-protocol-advanced-topics|Model Context Protocol: Advanced Topics]]"
    - "[[Course/ai-capabilities-and-limitations|AI Capabilities and Limitations]]"
---

Claude Certified Developer - Foundations Prep Course is one of the exam prep courses Anthropic lists on its partner learning platform for the Claude certification exams, in this case for [[EducationalOccupationalCredential/claude-certified-developer-foundations|Claude Certified Developer – Foundations]]. It is free, is made up of five courses, and is tagged for partner enablement and the Developer track at Foundations level. Its aim is to give developers the engineering judgment to turn a Claude prototype into a production system that is reliable, affordable and controllable once deployed.

## Why it exists and who it is for

The course starts from the point at which most developers' use of Claude stops being enough: working in a chat window or sending a few API calls holds up until the code has to survive production. It lists what goes wrong then — a prompt fails on an input nobody tested, a tool call breaks halfway, a stream is interrupted, an agent overruns its budget — and argues that the way prompts, tools, context and agents are structured decides whether a prototype becomes a system that can be defended in a demanding leadership review.

It is aimed at the hands-on builder: someone who writes production code, builds agents, runs evals and decides whether a customer's code makes it to production.

## Before starting

The course recommends completing nine courses first: [[Course/claude-101|Claude 101]], [[Course/claude-code-101|Claude Code 101]], [[Course/claude-platform-101|Claude Platform 101]], [[Course/claude-code-in-action|Claude Code in Action]], [[Course/ai-fluency-framework-foundations|AI Fluency: Framework & Foundations]], [[Course/building-with-the-claude-api|Building with the Claude API]], [[Course/introduction-to-model-context-protocol|Introduction to Model Context Protocol]], [[Course/model-context-protocol-advanced-topics|Model Context Protocol: Advanced Topics]] and [[Course/ai-capabilities-and-limitations|AI Capabilities and Limitations]].

## The five courses

| # | Course | Focus | Length |
|---|---|---|---|
| 1 | [[Course/mso-foundations\|MSO Foundations]] | The model fundamentals and technical foundations the other courses build on | 57 minutes |
| 2 | [[Course/production-grade-prompting-agents-tool-use\|Production-Grade Prompting, Agents & Tool Use]] | A first production integration, with reliable prompts, tools, context management and agent loops | 209 minutes |
| 3 | [[Course/claude-code-mcp-integration\|Claude Code, MCP & Integration]] | Making a working integration configurable, shareable and safe to connect to real systems | 142 minutes |
| 4 | [[Course/production-engineering-evals-security\|Production Engineering, Evals & Security]] | Showing that an agent that works in development holds up under real production traffic | 211 minutes |
| 5 | [[Course/accelerators-ip-contribution\|Accelerators & IP Contribution]] | Turning a working build into one that survives reuse, review and deployment beyond the engagement that produced it | 155 minutes |

All five are listed in English. Four are tagged with the Claude Developer Platform as their product, and the third also with [[SoftwareApplication/claude-code|Claude Code]]; the fifth is tagged with the topic "Partner practice" instead.

## What learners should be able to do afterwards

The stated learning objectives are to:

- explain how Claude works at the level that affects engineering decisions: tokens, the context window as a fixed budget, sampling and non-determinism, model tiers, and SDK versus REST access;
- write production-ready prompts with system prompts, XML, few-shot examples and constraints, and diagnose why a prompt underperforms when first results miss;
- define and implement tool schemas, build the tool-use loop, and manage extended thinking across multi-turn work;
- build a production agent with the right orchestration, memory scope and human-in-the-loop checkpoints for irreversible actions;
- run Claude Code under a permission model, give it lasting project context, package workflows as Skills and plugins, and connect Claude to enterprise systems through [[DefinedTerm/model-context-protocol|MCP]] without leaking credentials;
- build eval suites that define "done", create test and tracing layers that catch regressions, and keep a system within its cost, latency and reliability budget;
- secure an integration against prompt injection, untrusted input and exposed secrets so that a deployment survives a security or compliance review;
- package a working build into a reusable accelerator, choose where a workload runs across platforms, and contribute assets back into shared infrastructure.
