---
title: "Model Context Protocol"
type: "schema:DefinedTerm"
lang: en
tags: [mcp, agents]
aliases: [MCP]
sources:
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf'
    hash: sha256:6ea829e9b934f4d6ea743a15da1f7176dfd5231e0fefc2840f176cb6fde57c31
  - type: url
    url: 'https://anthropic-partners.skilljar.com/introduction-to-model-context-protocol'
    hash: sha256:1aee2eb843c1b1d10301cab08d76c2f8aff55f1906f461e53b2f8c1f34905049
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A protocol through which MCP servers expose tools, resources and prompts to Claude agents and Claude Code, used to connect them to backend systems and external services. It is one of the four core technologies the Claude Certified Architect – Foundations exam covers."
---

The Model Context Protocol (MCP) is the protocol through which Claude agents and [[SoftwareApplication/claude-code|Claude Code]] reach outside systems. An MCP server offers **tools**, which an agent calls to take actions, and **resources**, which expose content for the agent to see. The [[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]] exam guide counts MCP among the four core technologies used to build production applications with Claude, alongside Claude Code, the Claude Agent SDK and the Claude API, and devotes a domain, Tool Design & MCP Integration, largely to it.

Anthropic's course [[Course/introduction-to-model-context-protocol|Introduction to Model Context Protocol]] also names a third primitive, **prompts**, and describes MCP's architecture as moving the job of defining and executing tools off an application's own server and onto dedicated MCP servers, so that Claude can be connected to external services without much integration code.

## Tools, resources and prompts

The exam guide separates the two parts of an MCP server it discusses by purpose:

| Part | What it is for | Example in the guide |
|---|---|---|
| MCP tools | Actions the agent invokes | `get_customer`, `lookup_order`, `process_refund` and `escalate_to_human` for a support agent |
| MCP resources | Content catalogs the agent can see without making exploratory tool calls | Issue summaries, documentation hierarchies, database schemas |

Tool descriptions matter because they are what the model uses to choose a tool. The guide recommends describing an MCP tool's capabilities and outputs in detail, partly so the agent does not fall back on a built-in tool such as Grep when a more capable MCP tool is available.

The course treats tools, resources and prompts as MCP's three core primitives and distinguishes them by who controls each:

| Primitive | Controlled by | What the course uses it for |
|---|---|---|
| Tools | The model | Functions Claude calls, such as reading and editing documents |
| Resources | The application | Read-only data, exposed either as direct resources with fixed URIs or as templated resources that take parameters |
| Prompts | The user | Ready-made, high-quality instructions for common workflows, such as formatting a document |

## How clients and servers communicate

According to the course, MCP's communication is transport-agnostic: clients and servers exchange a defined set of message types, and a request travels from a user's query through an MCP client to the external service and back to Claude. With the Python SDK, a server can define tools with decorators, using field descriptions and type hints instead of hand-written JSON schemas, and the MCP Server Inspector lets a developer test and debug a server in the browser. A client reading a resource handles its MIME type, for example JSON or plain text.

## Errors from MCP tools

MCP tools report failures back to the agent with the `isError` flag. The guide recommends returning structured error metadata rather than a generic message such as "Operation failed", so that the agent can decide how to recover. It distinguishes transient errors such as timeouts, validation errors from bad input, business errors from policy violations, and permission errors, and suggests fields such as an error category, an `isRetryable` flag and a readable description. It also stresses telling an access failure apart from a query that succeeded but found nothing.

## Configuring MCP servers in Claude Code

| Scope | Where it is configured | Intended for |
|---|---|---|
| Project | `.mcp.json` in the project | Tooling shared by the team |
| User | `~/.claude.json` | Personal or experimental servers |

A project's `.mcp.json` supports environment-variable expansion, for example `$GITHUB_TOKEN`, so credentials can be supplied without committing secrets. Tools from all configured servers are discovered when Claude Code connects and are available to the agent at the same time. For standard integrations such as Jira, the guide favours existing community servers over custom ones, keeping custom servers for workflows specific to a team.

Deploying and hosting MCP servers — infrastructure, networking and container orchestration — is listed among the topics outside the Architect – Foundations exam.
