---
title: "Claude with Amazon Bedrock"
type: "schema:Course"
lang: en
tags: [anthropic-courses, amazon-bedrock, claude-api]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/claude-in-amazon-bedrock'
    hash: sha256:4b975f5ec4ac298c13945c12b1899b8402c4ada60617cc1acdfb2f96b6b30168
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free Anthropic technical course, hosted on Skilljar, that teaches developers to integrate and deploy Claude models through Amazon Bedrock. Anthropic first created it as training for AWS employees, as part of an accreditation programme created for AWS, and publishes the full course for anyone to follow."
  provider: "Anthropic"
  coursePrerequisites:
    - "Proficiency in Python programming"
    - "Basic understanding of AWS services and Amazon Bedrock"
  teaches:
    - "[[DefinedTerm/prompt-engineering]]"
    - "[[DefinedTerm/prompt-evaluation]]"
    - "[[DefinedTerm/tool-use]]"
    - "[[DefinedTerm/retrieval-augmented-generation]]"
    - "[[DefinedTerm/extended-thinking]]"
    - "[[DefinedTerm/prompt-caching]]"
    - "[[DefinedTerm/model-context-protocol]]"
  audience:
    - "Backend developers"
    - "ML engineers"
    - "DevOps engineers"
    - "Full-stack developers"
    - "Technical architects"
    - "Automation engineers"
  url: "https://anthropic-partners.skilljar.com/claude-in-amazon-bedrock"
---

Claude with Amazon Bedrock is an Anthropic technical course, hosted on the Skilljar learning platform, on building applications with Claude models accessed through Amazon Bedrock on AWS. Anthropic launched it, as part of an accreditation programme created for AWS, as what the course page calls a first-of-its-kind training for AWS employees, and offers the full course publicly with free registration. It takes developers from making their first requests to Claude on Bedrock through to tool use, retrieval augmented generation (RAG) and autonomous agents, within the AWS ecosystem.

## Who it is for and what it assumes

The course is aimed at engineers building or running AI systems on AWS:

| Audience | Focus the course page gives |
|---|---|
| Backend developers | AI-powered applications that need advanced language model integration |
| ML engineers | Production RAG systems and conversational AI pipelines |
| DevOps engineers | Deploying and optimizing Claude models in AWS infrastructure |
| Full-stack developers | Applications with complex tool use and agent capabilities |
| Technical architects | Scalable AI systems with retrieval, caching and performance requirements |
| Automation engineers | Autonomous agents for code generation, debugging and task automation |

Learners are expected to be proficient in Python and to have a basic understanding of AWS services and Amazon Bedrock. The opening module also lists making API requests as a needed skill.

## What it covers

The curriculum runs through the following modules. Each is made up of lessons, most end with a quiz, and the first three technical modules (the API, prompt evaluations and prompt engineering) also include exercises:

| Module | Main topics |
|---|---|
| Course introduction | Course structure, from AI fundamentals to advanced techniques such as RAG and fine-tuning; prerequisites; technical setup; an overview of Claude models |
| Working with the API | Requests to Bedrock with the boto3 client and model IDs; multi-turn conversations by managing message history; system prompts, temperature and message pre-filling; streaming; structured data using stop sequences |
| Prompt evaluations | An evaluation workflow; generating test datasets; model-based and code-based grading; improving prompts from the results |
| Prompt engineering | Clear and direct instructions; specific guidelines; structuring prompts with XML tags; providing examples |
| Tool use | Writing tool functions and their JSON Schema; handling tool-use responses and sending results back; multiple tools and batch tool use; structured data with tools; the text editor tool |
| Retrieval Augmented Generation | Text chunking strategies; embeddings; BM25 lexical search; a multi-search pipeline; reranking; contextual retrieval |
| Features of Claude | Extended thinking; image and PDF support; citations; [[DefinedTerm/prompt-caching\|prompt caching]] and its rules |
| Model Context Protocol | MCP servers and clients; defining tools, resources and prompts; the server inspector |
| Agents | Agent fundamentals; setting up and using [[SoftwareApplication/claude-code\|Claude Code]], extending it with MCP servers and running several instances in parallel; automated debugging; computer use; the qualities of effective agents |
| Wrap up | A recap of model families, API usage, parameters and prompt engineering; the importance of testing before deployment; trends in LLM orchestration and agentic workflows |

The course describes the [[DefinedTerm/model-context-protocol|Model Context Protocol]] (MCP) as a communication layer that gives Claude context and tools without developers writing tedious integration code. In its framing, tools are functions the model controls, resources are data the application controls, and prompts are instructions the user triggers.

## What learners come away with

The course page lists the skills a learner should gain: using Anthropic models on Bedrock for multi-turn conversations with system prompts; building and evaluating prompts in a structured way; designing custom tools with JSON Schema for function calling and batch processing; building RAG pipelines; configuring extended thinking, vision and prompt caching; using Claude Code for automated debugging and task execution; implementing MCP tools, resources and prompts in client applications; tuning inference through streaming, temperature and structured data extraction; and building prompt evaluation frameworks with model-based and code-based grading.

Learning is checked with a quiz at the end of most modules and a final assessment quiz before the wrap-up.
