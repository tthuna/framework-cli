<div align="center">

# framework-cli

**Claude Code plugins that make the agent question a plan before writing code, delegate the implementation, and hold the result to a standard.**

[Install](#install) · [Skills](#skills) · [The deleg workflow](#the-deleg-workflow) · [Contributing](CONTRIBUTING.md)

</div>

---

This repository is a [Claude Code plugin marketplace](.claude-plugin/marketplace.json) with two plugins:

| Plugin | Content |
|---|---|
| `framework-cli` | Skills `deleg`, `stressing` and `write-me`, plus the `implementer` subagent |
| `web-artist` | Skill `waving`, a set of animation rules for front-end work |

## Install

You need [Claude Code](https://claude.com/claude-code). Add the marketplace, then install the plugins you want:

```bash
claude plugin marketplace add tthuna/framework-cli
claude plugin install framework-cli@framework-cli
claude plugin install web-artist@framework-cli
```

Restart any open Claude Code session to load them.

To update later:

```bash
claude plugin marketplace update framework-cli
claude plugin update framework-cli@framework-cli
claude plugin update web-artist@framework-cli
```

## Skills

Claude picks a skill up on its own when your request matches its description. You can also call it by name.

| Command | What it does | Written in |
|---|---|---|
| `/framework-cli:deleg` | Plans a feature or refactor, challenges the plan, locks a spec, delegates the code and reviews the result | French |
| `/framework-cli:stressing` | Questions you with multiple-choice prompts until every decision is settled. Also triggered by "grill me" or "stress-moi" | French |
| `/framework-cli:write-me` | Inspects a project and writes or improves its `README.md`, without inventing features or commands | English |
| `/web-artist:waving` | Requires every UI state change to be animated: fades for appearance, `easeOutCubic` for movement, interpolation for continuous values, with `prefers-reduced-motion` handled | French |

For example:

```text
/framework-cli:stressing I want to add offline sync to the app
```

## The deleg workflow

`deleg` splits the work in two: the main session designs and reviews, and the [`implementer`](agents/implementer.md) subagent writes the code.

```mermaid
flowchart TD
    A[1. Read the code and propose a plan] --> B[2. Challenge it with stressing]
    B --> C{You validate?}
    C -- adjust --> B
    C -- yes --> D[3. Locked spec]
    D --> E[4. implementer subagent writes the code]
    E --> F[5. Review the diff and rerun the check]
    F -- major gap or blocker --> D
    F -- conforms --> G[Final report]
```

The spec lists the objective, a closed list of files, the constraints, the exact verification command and the acceptance criteria. The subagent receives the spec and nothing else.

It stops and reports back if the spec is ambiguous, if a file outside the list would have to change, or if the same error survives two fix attempts. It never commits, pushes or deletes outside the spec.

`implementer` runs on the `sonnet` model alias. To use another model, edit the `model` field in [`agents/implementer.md`](agents/implementer.md).

## Repository layout

| Path | Content |
|---|---|
| [`skills/`](skills/) | Skills of the `framework-cli` plugin |
| [`agents/`](agents/) | Subagents |
| [`web-artist/`](web-artist/) | The `web-artist` plugin |
| [`.claude-plugin/`](.claude-plugin/) | Plugin and marketplace manifests |

## Contributing

Bug reports and small fixes are welcome. Open an issue before a large change. To try a local copy:

```bash
claude --plugin-dir .
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the rest.
