# `ed agents wake`

Brings snoozed agents back to the list on the Agents page.

```
ed agents wake <pane>... [--machine <name>] [--session <name>] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<pane>...` | pane ids such as `w3:p1N` | required | The agents to wake |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | all hosts | Only this Mac, or only one SSH machine |
| `--session <name>` | Herdr session name | any | Narrow a pane id to one session |
| `--json` | flag | off | Emit JSON on stdout |

An agent that is not snoozed stays as it is. The JSON has `agents`, with the keys
of [`ed agents ls`](./ls.md).

## Exit codes

| Code | When |
| --- | --- |
| 0 | The agents are awake |
| 2 | A terminal pane |
| 3 | No such pane, more than one match, or `--machine` named no configured machine |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents snooze`](./snooze.md), hide agents until later
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
