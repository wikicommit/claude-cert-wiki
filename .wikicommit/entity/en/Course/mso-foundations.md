---
title: "MSO Foundations"
type: "schema:Course"
lang: en
tags: [anthropic-courses, claude-certifications]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/mso-foundations'
    hash: sha256:9b5a31a0d62507638201de07cc507e22a59f0452a49131f53a29045ae87d94d6
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free course, the first of five in the Claude Certified Developer - Foundations Prep Course, covering the model fundamentals and technical foundations the rest of that prep course builds on."
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/mso-foundations"
---

MSO Foundations is a free course on the vocabulary and technical basics a developer needs before writing code that calls Claude, and on why those basics matter once the code runs in production. It is course 1 of 5 in the [[Course/claude-certified-developer-foundations-prep-course|Claude Certified Developer - Foundations Prep Course]], and the rest of that prep course builds on it.

## What it covers

The course moves from how the model behaves to how a developer reaches it. It looks at how the context window behaves under load, why non-determinism changes the way code is tested, and how the choice of model and of reasoning mode add up to cost and quality decisions that are hard to undo later. It ends with the technical access layer: SDKs, REST, streaming and asynchronous patterns.

## What learners should be able to do afterwards

The stated learning objectives are to:

- explain what a token is, how the context window works as a fixed budget, why sampling makes outputs vary, and what non-determinism means for testing and evals;
- describe the Claude model family and its capability tiers, and tell choosing a model apart from turning on a reasoning mode such as extended thinking;
- choose between zero-shot, one-shot and multi-shot prompting, weighing what adding examples costs against what it gains in quality;
- describe how a developer accesses Claude: an SDK or raw REST, synchronous or streaming responses, and asynchronous patterns for high-volume work.
