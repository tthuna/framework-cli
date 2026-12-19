<div align="center">

# framework-cli

**A reusable harness template for agentic development workflows.**

A centralized foundation for organizing AI coding-agent instructions, skills, MCP integrations, and supporting tooling.

[Overview](#overview) · [Architecture](#architecture) · [Getting started](#getting-started) · [Customization](#customization)

</div>

---

> [!NOTE]
> This README is an initial project-specific draft based on the repository description provided. The GitHub repository could not be inspected during generation. Items marked `TODO` must be checked against the actual source tree before this README is treated as authoritative.

## Overview

`framework-cli` is a template for assembling a reusable AI development harness.

Rather than configuring each coding agent and project from scratch, the goal is to bring the main parts of an agentic development environment into one coherent structure:

- **Skills** — reusable instructions and workflows that teach agents how to perform specific tasks.
- **MCP integrations** — connections that expose external tools, services, and context to compatible agents.
- **Agent instructions** — shared project-level rules, conventions, and operating principles.
- **Supporting configuration** — the files and tooling needed to make these components work together.

The repository is intended to be adapted to a project's needs. Its exact components, supported clients, and setup process are defined by the files present in this repository.

## Why a harness?

An AI coding agent is only one part of a productive development environment. Its behavior also depends on the instructions it receives, the tools it can access, and the workflows available to it.

A harness provides a place to organize those pieces consistently.

| Layer | Responsibility |
|---|---|
| Agent instructions | Define shared context, conventions, and constraints |
| Skills | Package repeatable workflows into reusable instructions |
| MCP servers | Expose tools and external context to compatible agents |
| Configuration | Connect the components to the intended agent clients |
| Scripts and utilities | Automate setup, validation, or maintenance where provided |

This separation helps keep reusable workflows distinct from project-specific implementation details.

## Architecture

<!-- TODO: Replace this conceptual overview with the actual repository architecture. -->

```mermaid
flowchart TD
    A[Developer] --> B[framework-cli harness]
    B --> C[Agent instructions]
    B --> D[Skills]
    B --> E[MCP integrations]
    B --> F[Configuration and utilities]
    C --> G[AI coding agent]
    D --> G
    E <--> G
    F --> G
    G --> H[Project workspace]
```

The diagram represents the intended conceptual model, not a verified runtime execution flow.

### Core components

#### Skills

Skills are reusable, task-oriented instruction sets. A skill should describe when it applies, what context it needs, the workflow to follow, and what a successful result looks like.

TODO: Document the actual skill format, discovery mechanism, included skills, and how to add a new one.

#### MCP integrations

Model Context Protocol (MCP) servers allow compatible agents to interact with external tools and data sources through a standardized interface.

TODO: List the MCP servers configured by this repository, the capabilities they expose, their prerequisites, and the clients they support.

Never commit API keys, access tokens, or other credentials. Use the environment-variable or secret-management mechanism supported by each integration.

#### Agent instructions

Shared instruction files establish the conventions and boundaries that should apply across tasks.

TODO: Identify the instruction files included in this repository (for example, `AGENTS.md`, `CLAUDE.md`, or client-specific rules) and explain which clients load them automatically.

#### Configuration and tooling

Configuration connects skills, MCP servers, and agent clients. Supporting scripts may help install, validate, or maintain the harness.

TODO: Document the actual configuration files and available scripts.

## Repository structure

The structure below is illustrative. Replace it with the real output of `tree -a -I '.git|node_modules|.venv'` and explain the directories that actually exist.

```text
framework-cli/
├── skills/              # Reusable agent workflows
├── mcp/                 # MCP server definitions or configuration (if present)
├── agents/              # Agent-specific instructions or profiles (if present)
├── scripts/             # Setup and maintenance utilities (if present)
├── templates/           # Reusable configuration templates (if present)
├── AGENTS.md            # Shared agent instructions (if present)
└── README.md
```

## Getting started

### Prerequisites

TODO: List the required runtime, package manager, CLI tools, supported operating systems, and compatible agent clients. Do not list optional dependencies as mandatory.

### Installation

TODO: Add the verified installation or cloning instructions.

```bash
git clone https://github.com/tthuna/framework-cli.git
cd framework-cli
```

### Setup

TODO: Document the real setup command(s), required configuration, and any interactive steps.

If the harness uses environment variables, provide a safe example file such as `.env.example` containing variable names and placeholder values only. Keep real secrets outside version control.

### Verify the setup

TODO: Add a command or checklist that confirms the harness is correctly configured. State which integrations are optional and how to verify each one independently.

## Using the harness

### With an AI coding agent

TODO: Explain how to open or reference this repository from each supported client. Include only clients that have been tested or are explicitly supported.

### Using a skill

A typical skill workflow should make clear:

1. When the skill should be used.
2. Which files or context the agent must inspect.
3. Which tools or MCP capabilities are required.
4. What steps the agent should perform.
5. How the result should be validated.

TODO: Add real examples using skills included in this repository.

### Using MCP integrations

For each configured server, document:

| MCP server | Purpose | Required configuration | Status |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

Do not publish credentials or assume every MCP server is available in every agent client.

## Customization

The harness is a starting point. Adapt it to the project and the agent clients actually in use.

Common extension points may include:

- Adding a skill for a recurring development workflow.
- Adding or changing an MCP server.
- Defining shared coding conventions and repository instructions.
- Adding client-specific configuration.
- Writing scripts to validate configuration or automate repetitive setup.

TODO: Link to the actual contribution guide or provide the repository's conventions for adding each component.

## Security considerations

- Keep API keys, tokens, passwords, and private configuration out of Git.
- Prefer environment variables or a dedicated secret manager for credentials.
- Review MCP server permissions before enabling them.
- Grant tools only the access required for their intended workflows.
- Treat external tool output and retrieved content as untrusted input.
- Review agent-generated changes before running commands that modify files, infrastructure, or external services.

These are general recommendations, not claims that the repository currently implements specific security controls.

## Development

TODO: Document the actual development workflow.

| Task | Command |
|---|---|
| Install dependencies | TODO |
| Validate configuration | TODO |
| Run tests | TODO |
| Format / lint | TODO |

Do not list a command until it has been confirmed in the repository.

## Contributing

Contributions should preserve the harness's modularity and keep shared instructions, skills, integrations, and project-specific configuration clearly separated.

TODO: Add the actual contribution process, coding conventions, issue tracker, and pull request requirements.

## Roadmap

TODO: Add a link to the project's roadmap or remove this section if no roadmap is maintained.

## License

TODO: Specify the license after checking the repository's `LICENSE` file.
