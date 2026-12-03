---
title: "Claude on Google Cloud"
type: "schema:Course"
lang: en
tags: [anthropic-courses, google-cloud, claude-api]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/claude-with-google-vertex'
    hash: sha256:c2c6cf821be398c9ab1eae33140093c15e9265c2d73561b2220fa30eefa8c121
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free technical course on integrating and deploying Claude models on Google Cloud, from basic API requests through tool use, retrieval augmented generation and the Model Context Protocol to agents and workflows."
  coursePrerequisites:
    - "Proficiency in Python programming"
    - "Experience with Google Cloud Platform"
    - "Understanding of JSON data structures"
  teaches:
    - "[[DefinedTerm/prompt-evaluation]]"
    - "[[DefinedTerm/prompt-engineering]]"
    - "[[DefinedTerm/tool-use]]"
    - "[[DefinedTerm/retrieval-augmented-generation]]"
    - "[[DefinedTerm/prompt-caching]]"
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "Backend developers"
    - "Full-stack engineers"
    - "ML engineers"
    - "DevOps professionals"
    - "Technical architects"
    - "Developers transitioning from other LLM providers"
    - "Engineers working on document processing, code generation or automation workflows"
  url: "https://anthropic-partners.skilljar.com/claude-with-google-vertex"
---

Claude on Google Cloud is a free technical course on working with Anthropic models on Google Cloud. It teaches developers to call Claude through the API on Vertex AI and then to build production-ready applications with it, covering prompt evaluation and engineering, tool use, retrieval augmented generation (RAG), the Model Context Protocol (MCP), Claude Code and computer use, and agent-based workflows, along with performance optimization.

## Who it is for and what it assumes

The course names a broad developer audience:

| Audience | Focus the course page gives |
|---|---|
| Backend developers | AI-powered APIs and services |
| Full-stack engineers | Integrating LLM capabilities into applications |
| ML engineers | Production AI systems |
| DevOps professionals | Deploying and scaling Claude implementations |
| Technical architects | AI-enhanced system architectures |
| Developers moving from other LLM providers | Switching to Claude |
| Engineers in document processing, code generation or automation | Those workflows |

Learners are expected to be proficient in Python, to have experience with Google Cloud Platform, and to understand JSON data structures.

## What it covers

The curriculum is organised into these modules:

| Module | Main topics |
|---|---|
| Introduction | An overview of Anthropic and of the Claude models |
| Accessing Claude with the API | Vertex AI setup; making a request; multi-turn conversations; system prompts; temperature; response streaming; controlling model output; structured data |
| Prompt evaluation | A typical eval workflow; generating test datasets; running the eval; model-based and code-based grading |
| Prompt engineering techniques | Being clear and direct; being specific; structuring with XML tags; providing examples |
| Tool use with Claude | Tool functions and schemas; handling message blocks and sending tool results; multi-turn conversations with tools; using multiple tools; the batch tool; tools for structured data; the text edit tool; the web search tool |
| Retrieval Augmented Generation | Text chunking; embeddings; the full RAG flow; BM25 lexical search; a multi-index pipeline; reranking; contextual retrieval |
| Features of Claude | Extended thinking; image and PDF support; citations; [[DefinedTerm/prompt-caching\|prompt caching]] and its rules |
| Model Context Protocol | MCP clients; defining tools, resources and prompts with MCP; the server inspector; implementing a client |
| Anthropic apps – Claude Code and computer use | Setting up and using [[SoftwareApplication/claude-code\|Claude Code]]; enhancing it with MCP servers; parallelizing it; automated debugging; how computer use works |
| Agents and workflows | Parallelization, chaining and routing workflows; agents and tools; environment inspection; workflows versus agents |

Most modules end in a quiz, and the course closes with a final assessment quiz and a wrap-up.

## What learners come away with

According to the course page, learners should be able to set up and configure Claude models on Google Cloud; handle multi-turn conversations and context; design prompts and evaluate them with systematic testing and automated grading; apply prompt engineering through XML tag structure, examples and output control; build tool-use implementations that let Claude call external functions and APIs; develop RAG pipelines using chunking, embeddings, BM25 search and contextual retrieval; use vision, PDF processing, citation generation and prompt caching; implement the [[DefinedTerm/model-context-protocol|Model Context Protocol]] to create custom tools, resources and prompt templates; configure and deploy Anthropic Apps, including Claude Code for automated development tasks and computer use for UI automation; and design agent-based workflows using parallelization, chaining and routing.
