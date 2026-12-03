---
title: "Claude Platform & Solution Design"
type: "schema:Course"
lang: en
tags: [anthropic-courses, claude-certifications]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/claude-platform-solution-design'
    hash: sha256:9f4bf0574ec08ce3da91ee62cc5caae9a24f2233719bac59f643d2215ac992c1
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free course, the first of five in the Claude Certified Architect - Professional Prep Course, on the design decisions that turn a vague business request into a Claude solution architecture that can be defended against credible alternatives."
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-architect-professional/claude-platform-solution-design"
---

Claude Platform & Solution Design is a free course on how to get from an ambiguous business problem to a Claude solution architecture that holds up under scrutiny. It is course 1 of 5 in the [[Course/claude-certified-architect-professional-prep-course|Claude Certified Architect - Professional Prep Course]], which prepares learners for the [[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]] certification. Its starting point is that designing with Claude involves more than picking a model.

## The four decisions it is built around

The course identifies four decisions to settle before anything is built, and develops a framework for making them, for turning a vague request into a proposed solution, and for defending the result against credible alternatives:

| Decision | The question it answers |
|---|---|
| Ownership | Which work Claude takes on |
| Form | What shape that work takes |
| Reference architecture | Which architectural pattern to commit to |
| Model and context strategy | Which model and approach to context keep the solution accurate and affordable |

## What learners should be able to do afterwards

The stated learning objectives are to:

- split a stakeholder's request into the parts Claude handles, the parts existing systems handle and the parts people handle, judging this through the four properties of generative AI;
- choose between an augmented call, a workflow and an agent by naming the cost of each option;
- match a reference architecture pattern to the shape of the problem, and notice when retrieval is being used for a job that live state should do;
- make model, context-window and context-strategy decisions that can be defended, with evaluations acting as the gate before any change of model;
- know which customization belongs at each platform entry point — Claude.ai, the API, an SDK, [[SoftwareApplication/claude-code|Claude Code]] or an [[DefinedTerm/model-context-protocol|MCP]] server;
- tell apart the entry points a user sees, the build-time interfaces engineers code against and the delivery routes an enterprise buys through, and recognise which of them governance or regulated-industry constraints rule out before any other trade-off is weighed.
