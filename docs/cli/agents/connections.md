# `ed agents connections`

How Edith watches agents: the choices of Agent connections on the Agents page.

```
ed agents connections [show] [--json]
ed agents connections set [--discover on|off] [--inspect on|off]
  [--stalled-after <minutes>] [--quiet-after <minutes>] [--json]
ed agents connections provider <provider> [--hooks on|off] [--observe on|off]
  [--approvals on|off] [--json]
```

## Options

| Name | Type / values | What it does |
| --- | --- | --- |
| `--discover` | `on` or `off` | Find agents in local and remote terminals |
| `--inspect` | `on` or `off` | Tell questions, approvals, errors and missing progress apart |
| `--stalled-after` | 2 to 120 | Minutes without progress before an agent counts as stalled |
| `--quiet-after` | 2 to 120 | Minutes without an event before a connection counts as quiet |
| `<provider>` | `claude`, `codex`, `opencode`, `gemini`, `cursor` | Which agent kind |
| `--hooks` | `on` or `off` | Write Edith's hooks to the agent's settings, or remove only them |
| `--observe` | `on` or `off` | Follow session activity |
| `--approvals` | `on` or `off` | Answer permission requests in Edith |
| `--json` | flag | Emit the choices as JSON |

`--hooks on` keeps a backup of the settings file and also turns observing on.
Start or resume a session afterwards.

## Exit codes

| Code | When |
| --- | --- |
| 0 | Done |
| 1 | The change did not work |
| 2 | Wrong arguments |
| 3 | Not used |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents ls`](./ls.md), the agents and their ids
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
