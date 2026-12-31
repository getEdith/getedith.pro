# `ed agents order`

Moves an agent or a space to another place in the sidebar of the Agents page.
The iPhone app shows the same order.

```
ed agents order <id> (--before <id> | --after <id>) [--space] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<id>` | an `id` or an entry of `spaces` from `ed agents ls --json` | required | What to move |
| `--before <id>` | the same kind of id | none | Place it before this one |
| `--after <id>` | the same kind of id | none | Place it after this one |
| `--space` | flag | off | The ids name spaces |
| `--json` | flag | off | Emit the new order as JSON |

## Examples

```
ed agents order "local|default|w3:p1N" --before "local|default|w3:p2"
ed agents order --space "local|docs" --after "local|storefront"
```

## Exit codes

| Code | When |
| --- | --- |
| 0 | Done |
| 2 | Wrong arguments |
| 3 | An id that is not in the list |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents ls`](./ls.md), the agents and their ids
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
