# `ed agents new`

Starts an agent in an existing space, in a new space, or in a new Git worktree,
and can give it its first task. The open Edith window keeps showing what it
shows.

```
ed agents new <kind> [--space <space> | --new-space <title>] [--folder <path>]
  [--worktree <branch>] [--message <text>]... [--account <id>] [--model <id>]
  [--effort <level>] [--fast on|off] [--machine <name>] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<kind>` | `claude`, `codex`, `opencode`, `cursor`, `copilot`, `pi`, `gemini`, `grok`, `cline`, `amp`, `fx`, or the display name | required | Which agent to start |
| `--space <space>` | a space id or title | none | Start in this existing space |
| `--new-space <title>` | text | none | Create a space with this title |
| `--folder <path>` | absolute path | the space's folder, or home | The folder to work in |
| `--worktree <branch>` | a new branch name | none | Create a Git worktree in its own space; the repository comes from `--folder`, else from `--space` |
| `--message <text>` | text, repeatable | none | The first task; repeated parts are joined as they are |
| `--account <id>` | account id, `cli`, or `default` | the default account | Claude Code only: which account to use |
| `--model <id>` | model id or alias, or `none` | the last choice | The model |
| `--effort <level>` | effort level, or `none` | the last choice | The effort or thinking level |
| `--fast <on\|off>` | `on` or `off` | the last choice | Fast mode |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | this Mac | Where to start it |
| `--json` | flag | off | Emit JSON on stdout |

The model, effort, fast mode and account you pass become the choice for the next
agent, as on the Agents page. `amp` and `fx` cannot be started with a task.

## Examples

```
ed agents new codex --space storefront --message "Fix the failing test"
ed agents new "Claude Code" --new-space docs --folder ~/work/docs
ed agents new codex --folder ~/work/shop --worktree fix-login --json
```

The JSON has one `agent` with the same fields as in [`ed agents ls`](./ls.md).
The agent may still be starting when the command returns, and shows up in the
list a moment later. Its `pane` already works with `ed agents read`.

## Exit codes

| Code | When |
| --- | --- |
| 0 | The pane exists and the agent is starting |
| 1 | Herdr could not add the pane or the worktree |
| 2 | An agent kind Edith cannot start, or options that do not go together |
| 3 | No such space, or `--machine` named no configured machine |
| 4 | The machine cannot be reached, or the Agents extension is not running |

## Where to go next

- [`ed agents options`](./options.md), what you can choose from
- [`ed agents defaults`](./defaults.md), the choices every launch uses
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
