# `ed agents snooze`

Moves agents to the Snoozed section of the Agents page. They keep running. A new
question from an agent always wakes it.

```
ed agents snooze <pane>... [--in <delay> | --at <time> | --when-finished] [--machine <name>] [--session <name>] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<pane>...` | pane ids such as `w3:p1N` | required | The agents to snooze |
| `--in <delay>` | `15m`, `90m`, `1h`, or `1h30m` | unset | Wake after this delay. Up to 14 days |
| `--at <time>` | `16:30`, `4:30pm`, `4pm`, or `tomorrow 9:00am` | unset | Wake at this future clock time |
| `--when-finished` | flag | off | Wake each agent when it finishes its turn |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | all hosts | Only this Mac, or only one SSH machine |
| `--session <name>` | Herdr session name | any | Narrow a pane id to one session |
| `--json` | flag | off | Emit JSON on stdout |

Without a time, the agents sleep until you wake them. Pick at most one time.

## Examples

```
ed agents snooze w3:p1N --in 1h
ed agents snooze w3:p1N w3:p2 --when-finished
```

The JSON has `agents`, with the keys of [`ed agents ls`](./ls.md).

A failure ends with a line `reason: <code>` on stderr, so another program can tell
the cases apart without reading the sentence.
The codes are `usage`, `notFound`, `unavailable` and `failed`.

## Exit codes

| Code | When |
| --- | --- |
| 0 | The agents are snoozed |
| 2 | More than one time, a time Edith cannot read, or a terminal pane |
| 3 | No such pane, more than one match, or `--machine` named no configured machine |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents wake`](./wake.md), end the snooze
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
