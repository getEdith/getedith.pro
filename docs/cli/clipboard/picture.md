# `ed clipboard picture`

Reads a small picture of an image entry, or the icon of a copied file.

```
ed clipboard picture <index> [--side <pixels>] [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<index>` | integer, from 1, or an id | required | The entry to read. |
| `--side <pixels>` | `64` to `2048` | `160` | The longest side of the picture. |
| `--json` | flag | off | Emit JSON on stdout. |

`--json` prints `id` and `picture`, the picture as base64 text. `picture` is
`null` when the entry is neither an image nor a file. The pasteboard and the
history stay as they are.

Examples:

```
ed clipboard picture 3
ed clipboard picture 3 --side 1024 --json
```

## Where to go next

- [`ed clipboard`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
