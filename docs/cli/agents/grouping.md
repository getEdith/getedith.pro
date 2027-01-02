# `ed agents grouping`

Groups the list of agents by space, or shows it flat. It is the same switch as
Group by space in the filter of the Agents page. It is off until you turn it on.
The iPhone app follows it and can change it.

```
ed agents grouping (on | off) [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<choice>` | `on`, `off` | required | Group by space, or not |
| `--json` | flag | off | Emit the new state as JSON |

`groupsBySpace` in `ed agents ls --json` holds the current state.

## Examples

```
ed agents grouping on
ed agents grouping off
```

## Exit codes

| Code | When |
| --- | --- |
| 0 | Done |
| 2 | Wrong arguments |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents order`](./order.md), the order of agents and spaces
- [`ed agents ls`](./ls.md), the agents and their ids
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
