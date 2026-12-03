---
title: "Claude Code"
type: "schema:SoftwareApplication"
lang: en
tags: [claude-code, coding-agents]
sources:
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf'
    hash: sha256:521e0ad3e268468fcbbf7514c62559ea5c84c3818076043b0e3c0123777a4f1b
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf'
    hash: sha256:6ea829e9b934f4d6ea743a15da1f7176dfd5231e0fefc2840f176cb6fde57c31
  - type: url
    url: 'https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946420/Claude_Certified_Architect_-_Professional_Exam_Guide_Updated_Dec_7.pdf'
    hash: sha256:1c1bc243f892aff26f325c693e6ab7d0ff242dcd64cc496445f0e56aebdcf8f2
review_status: pending
generated_at: "2026-12-03"
generated_by: "claude-opus-5-5"
generated_with: "0.12.0"

properties:
  description: "A tool that developers use with Claude to modernize and extend codebases. It runs on CLI, desktop, IDE, web and mobile surfaces, is configured through CLAUDE.md files and settings, and can be extended with Skills, plugins, rules, hooks, subagents and slash commands."
  featureList:
    - "CLAUDE.md hierarchy"
    - "settings.json"
    - "Permission modes"
    - "Headless and streaming modes"
    - "Built-in commands"
    - "Skills"
    - "Plugins"
    - "Rules files"
    - "Hooks"
    - "Subagents"
    - "Slash commands"
    - "Plan mode"
    - "MCP server integration"
---

Claude Code is a tool that developers use with Claude to work on codebases — in the words of the [[EducationalOccupationalCredential/claude-certified-developer-foundations|Claude Certified Developer – Foundations]] exam guide, to "modernize and extend" them. It is available on several surfaces — a command-line interface, a desktop app, IDE integrations, the web and mobile — and is configured through files such as CLAUDE.md and settings.json. The Developer – Foundations exam gives it a domain of its own, and the [[EducationalOccupationalCredential/claude-certified-architect-foundations|Claude Certified Architect – Foundations]] exam guide counts it among the four core technologies for building production applications with Claude, with a domain on its configuration and workflows.

## How it is configured

The Developer – Foundations guide names the parts of configuration a developer is expected to handle:

- **CLAUDE.md files**, which form a hierarchy with an order of precedence between levels.
- **settings.json**, alongside model version pinning, prompt versioning, plugin dependencies and CI integration as part of a system's configuration. The guide expects candidates to work out how a change to these artifacts affects each environment.
- **Permission modes**. The [[EducationalOccupationalCredential/claude-certified-architect-professional|Claude Certified Architect – Professional]] exam guide names them: `default`, `acceptEdits`, `plan`, `auto`, `dontAsk` and `bypassPermissions`.
- **Session management**, together with headless and streaming modes and the built-in commands.

The Architect – Foundations guide spells out where CLAUDE.md files live:

| Level | Location |
|---|---|
| User | `~/.claude/CLAUDE.md` |
| Project | `.claude/CLAUDE.md` or a `CLAUDE.md` at the repository root |
| Directory | `CLAUDE.md` files in subdirectories |

Instructions at the user level apply only to that user and are not shared with teammates through version control, while project-level instructions apply across the team.

A common problem the guide describes is a new team member missing instructions because they were put at the user level instead of the project level. A CLAUDE.md file can pull in other files with `@import`, which keeps it modular, and topic-specific rule files can go in a `.claude/rules/` directory instead of one large CLAUDE.md. A rule file can carry a `paths` field in its YAML frontmatter with glob patterns, such as `**/*.test.tsx`, so that it loads only when Claude Code is editing matching files; the guide prefers this over subdirectory CLAUDE.md files for conventions that apply to files spread across the codebase. The `/memory` command shows which memory files are loaded.

## How it is extended

For a team workflow that repeats, the Developer – Foundations guide asks candidates to choose the extension mechanism that fits — a Skill, a plugin, a Rules file, a hook, a subagent or a slash command — and then to author it and package it for distribution. Skills also appear in that guide's separate comparison of capability mechanisms, where they are weighed against built-in tools, custom tools and MCP servers by where the capability must live, who maintains it, and how Claude finds and invokes it.

The Architect – Foundations guide gives the locations and options:

- **Slash commands** shared with the team go in `.claude/commands/` in the repository, where version control makes them available to everyone; personal ones go in `~/.claude/commands/`.
- **Skills** go in `.claude/skills/` as `SKILL.md` files whose frontmatter supports `context: fork` (run the skill in an isolated sub-agent context so its output does not crowd the main conversation), `allowed-tools` (restrict which tools the skill may use) and `argument-hint` (prompt for a missing argument). Personal variants go in `~/.claude/skills/` under different names so they do not affect teammates. The guide contrasts skills, invoked on demand for particular tasks, with CLAUDE.md, which is always loaded and suits universal standards.
- **MCP servers** are configured per project in `.mcp.json` or per user in `~/.claude.json`; see [[DefinedTerm/model-context-protocol|Model Context Protocol]].

For rolling a workflow that has proven itself on one team out to a whole organisation, the Architect – Professional guide describes packaging it as a plugin — which can contain skills, hooks, subagents, commands and MCP configuration — and distributing it through a marketplace and managed settings, deciding which controls are enforced centrally and which are left to teams so that the workflow stays safe when it runs unattended.

## Working modes

The Architect – Foundations guide distinguishes **plan mode** from **direct execution**. Plan mode is meant for complex work — large-scale or multi-file changes, several valid approaches, architectural decisions — and lets Claude Code explore the codebase and design an approach before changing anything. Direct execution suits simple, well-scoped changes such as a single-file bug fix with a clear stack trace. The two can be combined, planning a library migration and then executing the plan. The guide also describes an **Explore subagent** that isolates verbose discovery output and returns a summary, and the `/compact` command for reducing context use in long sessions. Sessions can be resumed by name with `--resume <session-name>`, and the guide pairs this with `fork_session` for branching from a shared starting point.

## Running it in CI/CD

For automated pipelines, the Architect – Foundations guide names the `-p` (or `--print`) flag, which runs Claude Code non-interactively so the job does not hang waiting for input, and the `--output-format json` and `--json-schema` flags for machine-readable, schema-conforming output that can be posted as inline pull-request comments. CLAUDE.md is how project context such as testing standards and review criteria reaches Claude Code in CI. The guide also notes that a session that generated code is less effective at reviewing its own changes than an independent review instance.

## Where it is used

The Architect – Professional guide lists headless Claude Code as one of the agent runtimes an architect can choose, alongside a Messages API loop, a self-hosted Agent SDK and Claude Managed Agents, and its domain on developer productivity covers configuring Claude Code for team workflows, including headless or CI operation, within safety and automation guardrails.

The Developer – Foundations guide expects candidates to deliver work with Claude Code and to be at home in production codebases and CI/CD pipelines using tools such as Git and GitHub Actions, including enterprise settings with restrictive IT policies. The Architect – Foundations guide's exam scenarios include code generation with Claude Code and Claude Code for continuous integration. The Developer – Foundations guide points candidates to Anthropic's documentation for Claude Code, and the Architect – Foundations guide recommends configuring Claude Code for a real project as preparation.
