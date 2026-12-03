---
title: "Introduction to Model Context Protocol"
type: "schema:Course"
lang: en
tags: [anthropic-courses, mcp]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol'
    hash: sha256:1aee2eb843c1b1d10301cab08d76c2f8aff55f1906f461e53b2f8c1f34905049
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free course on building Model Context Protocol (MCP) servers and clients from scratch with the Python SDK, organised around MCP's three core primitives: tools, resources and prompts."
  coursePrerequisites:
    - "Working knowledge of Python programming"
    - "Basic understanding of JSON and HTTP request-response patterns"
  teaches:
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "Developers looking to create MCP servers"
  url: "https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol"
---

Introduction to Model Context Protocol is a free course on building servers and clients for the [[DefinedTerm/model-context-protocol|Model Context Protocol]] (MCP) using its Python SDK. It is organised around MCP's three core primitives — tools, resources and prompts — and how they work with Claude, so that applications can connect Claude to external services without a large amount of integration code.

## Who it is for and what it assumes

The course is meant for developers who want to create MCP servers. It expects a working knowledge of Python and a basic understanding of JSON and of HTTP request-response patterns.

## What it covers

The curriculum has four parts:

| Part | Lessons |
|---|---|
| Introduction | Welcome to the course; Introducing MCP; MCP clients |
| Hands-on with MCP servers | Project setup; Defining tools with MCP; The server inspector |
| Connecting with MCP clients | Implementing a client; Defining resources; Accessing resources; Defining prompts; Prompts in the client |
| Assessment and wrap up | Final assessment on MCP; MCP review |

The course starts with MCP's architecture: how it moves the work of defining and executing tools away from the developer's own server and onto dedicated MCP servers, its transport-agnostic communication, the message types clients and servers exchange, and the full path of a request from a user's query through an MCP client to an external service and back to Claude.

The hands-on work builds a document-management server. Tools for reading and editing documents are defined with the Python SDK's decorators, using `Field` descriptions and type hints rather than hand-written JSON schemas, and the server is tested and debugged in the built-in MCP Server Inspector, which runs in the browser. Learners then expose read-only data as resources — both direct resources with fixed URIs and templated resources that take parameters — read them from a client while handling MIME types for JSON and text, and write prompts that provide ready-made, high-quality instructions for common workflows such as formatting a document.

## What learners come away with

A central outcome is knowing which primitive to use when:

| Primitive | Who controls it | Used for in the course |
|---|---|---|
| Tools | The model | Actions such as reading and editing documents |
| Resources | The application | Exposing read-only data |
| Prompts | The user | Pre-crafted instructions for common workflows |

The course also looks at practical integration patterns, including autocomplete and injecting context into conversations with Claude. It ends with a final assessment on MCP.
