---
title: "Production Engineering, Evals & Security"
type: "schema:Course"
lang: en
tags: [anthropic-courses, claude-certifications]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/production-engineering-evals-security'
    hash: sha256:cdaf6b030509acfb899991fa1ec98e659a5dfc8cbe9ff3d0634070e7b7e6eace
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free course, the fourth of five in the Claude Certified Developer - Foundations Prep Course, on taking an agent that works in development and showing that it holds up under real production traffic."
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/production-engineering-evals-security"
---

Production Engineering, Evals & Security is a free course on what it takes for an agent built with Claude to keep working once it leaves development and meets real production traffic. It is course 4 of 5 in the [[Course/claude-certified-developer-foundations-prep-course|Claude Certified Developer - Foundations Prep Course]].

## The problem it addresses

The course starts from the point that an agent which works in development may still break in production. It names three ways this happens: the system receives an input shape nobody tested, it runs into a rate limit at peak load, or it reads a fetched page that carries an instruction aimed at the agent. The course teaches the engineering judgment to close that gap through evals, tracing, failure handling, cost control and security, so that a working prototype becomes something its builder can defend in a review.

## What learners should be able to do afterwards

The stated learning objectives are to:

- write an eval suite that defines what "done" means for a Claude feature before it is deployed, choose a grading method suited to the task, and calibrate [[DefinedTerm/llm-as-judge|LLM-as-judge]] scoring against human-labeled cases so that the result can be defended;
- build a test and tracing layer that catches regressions at the unit, functional, integration and end-to-end levels;
- make an application resilient to production failures by telling retriable errors apart from terminal ones;
- keep a system within its cost, latency and reliability budget — including when the work is spread across several coordinating agents — by instrumenting each call and using parallel agents only when the task needs them;
- defend an integration against prompt injection, jailbreaks, untrusted input, scoped identity, exposed secrets and data boundaries, so that the deployment survives a security or compliance review.
