# `ed agents close`

Makes an agent exit and closes its terminal pane. This is Delete agent on the
Agents page. Without `--yes` it prints the plan and changes nothing.

```
ed agents close <pane> [--machine <name>] [--session <name>] [--yes] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<pane>` | a pane id such as `w3:p1N` | required | The agent. Terminals are refused, as in `ed agents send` |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | all hosts | Only this Mac, or only one SSH machine |
| `--session <name>` | Herdr session name | any | Narrow a pane id to one session |
| `--yes` | flag | off | Close after the preview |
| `--json` | flag | off | Emit the plan as JSON |

The space stays, even when this was its last pane.

A failure ends with a line `reason: <code>` on stderr, so another program can tell
the cases apart without reading the sentence.
The codes are `machineUnavailable`, `paneGone`, `usage`, `notFound`, `unavailable`
and `failed`.

## Exit codes

| Code | When |
| --- | --- |
| 0 | The agent closed, or the plan was printed |
| 1 | Herdr returned an error |
| 2 | A terminal pane |
| 3 | No such pane, more than one match, or `--machine` named no configured machine |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents close-tab`](./close-tab.md), close only the tab in Edith
- [`ed agents restart`](./restart.md), resume the conversation instead
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
