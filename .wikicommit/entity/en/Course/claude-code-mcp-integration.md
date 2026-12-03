---
title: "Claude Code, MCP & Integration"
type: "schema:Course"
lang: en
tags: [anthropic-courses, claude-certifications]
sources:
  - type: url
    url: 'https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/claude-code-mcp-integration'
    hash: sha256:ce8cfae4e175c57a3759f63fd3c28769aaffd8159effe362c045bd0ee21bc493
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A free course, the third of five in the Claude Certified Developer - Foundations Prep Course, on making a working Claude integration configurable, shareable and safe to connect to real systems, using Claude Code and MCP."
  teaches:
    - "[[SoftwareApplication/claude-code|Claude Code]]"
    - "[[DefinedTerm/model-context-protocol|Model Context Protocol]]"
  url: "https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations/claude-code-mcp-integration"
---

Claude Code, MCP & Integration is a free course about taking a Claude integration that already works and making it configurable, shareable with a team, and safe to connect to real systems. It is course 3 of 5 in the [[Course/claude-certified-developer-foundations-prep-course|Claude Certified Developer - Foundations Prep Course]] and builds on the API foundations covered earlier in that course.

## What it covers

The course introduces [[SoftwareApplication/claude-code|Claude Code]] as a development partner that works natively in the terminal. It first adds a permission layer, a configuration system and features for sharing with a team, and then turns to the [[DefinedTerm/model-context-protocol|MCP]] protocol for connecting Claude securely to external and enterprise systems. The course frames each topic around a configuration decision that can seem safe on a developer's own machine but may turn into a failure once someone else runs it.

## What learners should be able to do afterwards

The stated learning objectives are to:

- run Claude Code through its explore, plan and code loop, and pick a permission mode that fits how risky the work is, so the agent stays productive without more authority than the task needs;
- read AI-generated code, review output with calibrated trust, and put a human review gate where a wrong call would be costly;
- give Claude Code lasting project context with CLAUDE.md, rules instruction files, hooks and subagents;
- package a workflow as Skills, custom commands and a plugin, writing a Skill once so that it runs the same way across Claude Code, the Messages API and the Agent SDK;
- build an MCP server that offers tools, resources and prompts to Claude, choose the transport that suits how the client and server communicate, and set the configuration scope that decides who loads it;
- connect Claude to enterprise systems, authenticate those connections with patterns a regulated customer will accept, and scope a code modernization engagement so that the work holds up in a security review.
