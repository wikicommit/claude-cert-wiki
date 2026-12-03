---
title: "Model Context Protocol: Advanced Topics"
type: "schema:Course"
lang: en
tags: [anthropic-courses, mcp]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/model-context-protocol-advanced-topics'
    hash: sha256:986c6c082786d5731422a7b1a882a517f056bdd2a8f7cd61c0aebf8fc463083f
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free course on advanced Model Context Protocol (MCP) features and implementation patterns — sampling, notifications, roots-based file access, MCP's JSON message types and its stdio and StreamableHTTP transports — with attention to running MCP servers in production."
  coursePrerequisites:
    - "Experience with Python development and async programming patterns"
    - "Familiarity with JSON message formats and HTTP protocols"
    - "Basic knowledge of Server-Sent Events (SSE)"
  teaches:
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "Developers working with Model Context Protocol implementations"
    - "Engineers building MCP servers and clients"
  url: "https://anthropic-partners.skilljar.com/model-context-protocol-advanced-topics"
---

Model Context Protocol: Advanced Topics is a free course on the less basic parts of building with the [[DefinedTerm/model-context-protocol|Model Context Protocol]] (MCP). It looks at how MCP servers and clients talk to each other, which transport carries that conversation, and what changes when a server is deployed to production, covering capabilities such as sampling, notifications and controlled file system access along the way.

## Who it is for and what it assumes

The course is aimed at developers who work with MCP implementations and at engineers who build MCP servers and clients. Learners are expected to have experience with Python, including asynchronous programming patterns, to be familiar with JSON message formats and HTTP, and to know the basics of Server-Sent Events (SSE).

## What it covers

The curriculum is split into four parts:

| Part | Lessons |
|---|---|
| Introduction | Let's get started! |
| Core MCP features | Sampling; Sampling walkthrough; Log and progress notifications; Notifications walkthrough; Roots; Roots walkthrough; Survey |
| Transports and communication | JSON message types; The STDIO transport; The StreamableHTTP transport; StreamableHTTP in depth; State and the StreamableHTTP transport |
| Assessment and next steps | Assessment on MCP concepts; Wrapping up |

Learning is checked by an assessment on MCP concepts near the end, followed by a wrap-up lesson.

### Core MCP features

| Feature | What the course covers |
|---|---|
| Sampling | How an MCP server can ask a connected client to make a language model call on its behalf — an arrangement that moves the cost and complexity of AI calls from the server to the client |
| Log and progress notifications | Giving users real-time feedback on long-running operations through context objects, logging callbacks and progress reporting |
| Roots | Granting a server access to specific directories only, which sets a security boundary while still letting users find files easily |

### Transports and communication

The second half starts from MCP's message specification, separating messages that come in request–result pairs from one-way notifications, and showing that communication runs in both directions. It then compares the transports:

| Transport | What the course covers |
|---|---|
| stdio | Client and server exchange messages over standard input and output, beginning with a required initialization handshake |
| StreamableHTTP | Server-Sent Events let the server send messages to the client over HTTP, with session management and an architecture that uses two connections |

The course also shows how configuration flags on the HTTP transport limit what it can do, especially requests the server initiates and streaming. For production, it discusses when to run stateless HTTP so that servers can scale horizontally behind load balancers, the trade-offs between stateful and stateless configurations, and how to choose a transport from deployment requirements, the functionality needed and scaling constraints.

