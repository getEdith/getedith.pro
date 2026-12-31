# `ed agents options`

Lists what a new agent can be started with: machines, agent kinds, Claude
accounts, and the spaces of one machine. It does not change anything.

```
ed agents options [--machine <name>] [--json]
```

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | this Mac | Whose spaces to list |
| `--json` | flag | off | Accepted for symmetry; the output is always JSON |

## `--json` shape

| Field | What it holds |
| --- | --- |
| `machine` | The id of the machine the spaces belong to |
| `account` | The id of the account a new Claude Code agent uses, or `cli` for the login the Claude CLI already has |
| `machines` | `id`, `name`, `local`, `available`, and a `reason` when it is not available |
| `kinds` | `name`, `installed`, `takesTask`, `choosesModel`, and the remembered `model`, `effort` and `fast` |
| `accounts` | Claude accounts: `id`, `name`, `default`, `available` on this machine |
| `spaces` | `id`, `title`, `panes` |

`installed` is only checked on this Mac. It is true for every kind on other
machines.

## Exit codes

| Code | When |
| --- | --- |
| 0 | The choices were printed |
| 3 | `--machine` named no configured machine |
| 4 | The Agents extension is not running, or has not heard from the machine yet |

## Where to go next

- [`ed agents accounts`](./accounts.md), change the account new agents use
- [`ed agents new`](./new.md), start an agent
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
