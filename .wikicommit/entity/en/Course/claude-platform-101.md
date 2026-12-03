---
title: "Claude Platform 101"
type: "schema:Course"
lang: en
tags: [anthropic-courses, claude-api, agents]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/claude-platform-101'
    hash: sha256:49f18d2d0737d221fe2160f468dd61824968b2011c54ab06519bd4797e8c5b80
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free introductory course that teaches developers to build applications and agents on the Claude Platform from first principles, starting from a first API call and ending with managed agents. Every lesson ends with a runnable demo, written with the TypeScript SDK."
  coursePrerequisites:
    - "Comfort reading and writing code in at least one language"
    - "Basic command-line familiarity"
    - "An Anthropic Console account and API key, with a small amount of prepaid credit"
  teaches:
    - "[[DefinedTerm/agentic-loop]]"
    - "[[DefinedTerm/tool-use]]"
    - "[[DefinedTerm/extended-thinking]]"
    - "[[DefinedTerm/model-context-protocol]]"
    - "[[DefinedTerm/context-management]]"
    - "[[DefinedTerm/managed-agents]]"
  url: "https://anthropic-partners.skilljar.com/claude-platform-101"
---

Claude Platform 101 is a free course for developers who want to move from chatting with Claude in a browser to building Claude into software they ship. It starts from first principles — what goes into an API request, what an agent loop is, how the context window limits what Claude can see, and how tools and permissions govern what it can do — and works up to agents that Anthropic runs on the developer's behalf. The course argues that building on the platform is a different skill from prompting: an application sends structured requests, gives Claude tools, lets it act on real systems and runs that loop at any scale, and getting value from it means understanding requests, agent decisions, costs and limits.

## Who it is for and what it assumes

The course is written for developers who have used Claude in a chat window and want to put it into their own applications, whether adding AI features to an existing product or prototyping an agent from scratch. It is pitched at people who have made a few API calls but got stuck on making Claude act on its own or connecting it to real systems. No experience building with LLMs or agents is needed.

Learners should be comfortable reading and writing code in at least one language and with the command line. The demos use the TypeScript SDK (`@anthropic-ai/sdk`) with Node and npm; expertise in TypeScript is not required, and the course notes that the platform also has a Python SDK. Running the examples needs an Anthropic Console account, an API key from platform.claude.com and a small amount of prepaid credit.

## What it covers

The curriculum is divided into five sections and a closing quiz:

| Section | Lessons |
|---|---|
| What is the Claude Platform? | What is the Claude Platform?; Your first API call; Choosing the right model |
| Teaching your Agent | The agent loop explained; What is tool use?; What is thinking? |
| Extending your Agent | Built-in tools; Skills; MCP; Context management |
| Managed Agents | What are managed agents?; Building your first managed agent |
| Building with Claude Code | Building with Claude Code |

The course description fills in what these lessons do. Learners send a first request and read the response, then choose between Opus, Sonnet and Haiku by weighing cost and latency on their own examples. They build the [[DefinedTerm/agentic-loop|agent loop]] by hand to see how Claude acts, observes and decides, and then replace that loop with the SDK's Tool Runner once they understand what it does. Tool use gives Claude reach, extended thinking lets it reason through hard problems, and workspaces, limits and the Console Workbench keep spending predictable.

The middle of the course extends an agent beyond the developer's own code:

| Extension | What the course says it does |
|---|---|
| Built-in tools (web search, code execution, web fetch) | Run on Anthropic's infrastructure |
| Skills | Package a procedure once and reuse it across calls |
| [[DefinedTerm/model-context-protocol\|MCP]] servers | Connect Claude to third-party tools without writing a schema |
| Context-management patterns | Keep a long-running agent inside the context window and affordable past turn ten |

The final section covers when to run your own loop and when to let Anthropic run a sandboxed, managed agent, and has learners build one end to end, consuming the event stream as Anthropic runs the loop and reports back. A standalone lesson shows how to build with the API using [[SoftwareApplication/claude-code|Claude Code]]; the course links it to the rest of the material, since a developer needs to know what good code looks like to review what an agent writes.

## How it is taught and assessed

Each lesson ends with a runnable demo, so learners finish every lesson with working code. The lessons build on one another, and the course closes with the Claude Platform 101 quiz.
