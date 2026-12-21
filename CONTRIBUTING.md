# Contributing to framework-cli

Bug reports and small fixes are welcome. Before starting a large change (a new skill, agent or plugin, or a change in how an existing one behaves), [open an issue](https://github.com/tthuna/framework-cli/issues) so we can agree on it first.

## Layout

| Path | Content |
|---|---|
| `skills/<name>/SKILL.md` | Skills of the `framework-cli` plugin |
| `agents/` | Subagents |
| `web-artist/` | The `web-artist` plugin |
| `.claude-plugin/` | Plugin and marketplace manifests |

## Trying your changes

Load your local copy in Claude Code, then run the skill you changed:

```sh
claude --plugin-dir .
```

Use `claude --plugin-dir ./web-artist` for the `web-artist` plugin. There is no automated test suite.

## Pull requests

- One topic per pull request.
- Keep each file in the language it is already written in.
- A `SKILL.md` needs a `name` and a `description` that says when the skill applies.
- Say what changed, why, and how you tried it.
