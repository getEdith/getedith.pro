# `ed agents read`

Prints what one live agent's terminal shows: the visible text and the scrollback
above it, with colors as ANSI escape sequences. It does not change anything.

```
ed agents read <pane> [--lines <n>] [--after <revision>] [--machine <name>] [--session <name>] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<pane>` | a pane id such as `w3:p1N` | required | The agent or plain terminal to read |
| `--lines <n>` | 1 to 1000 | 200 | How many of the latest lines to show |
| `--after <revision>` | a `revision` from an earlier read | unset | Wait up to 5 seconds for something newer |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | all hosts | Only this Mac, or only one SSH machine |
| `--session <name>` | Herdr session name | any | Narrow a pane id to one session |
| `--json` | flag | off | Emit JSON on stdout |

## Following a pane

Pass the last `revision` back with `--after`, with the same `--lines`. The
command answers as soon as the text, title, status or height differs from that
revision. If nothing changes for 5 seconds it answers with `unchanged` true and
no text. Run it again to keep following. Without `--json`, an unchanged pane
prints a note on stderr.

Add `--machine` when following. Without it, every call first asks every
configured machine for its panes.

## `--json` shape

```json
{
  "columns": 62,
  "id": "local|default|w1:p2",
  "machineName": "This Mac",
  "pane": "w1:p2",
  "revision": "5f2b0c9e4d7a11836ab0c2de94f7710b",
  "rows": 40,
  "session": "default",
  "status": "blocked",
  "text": "\u001b[0m\u001b[32mAll tests pass\u001b[0m\nCommit this? (y/n)",
  "title": "Refactor the parser",
  "truncated": false,
  "unchanged": false
}
```

`rows` is the height of the pane, or null when Herdr does not report one. Herdr
does not report a reliable width, so `columns` is the width of the widest line
in `text`. `text` is at most 256 KB. When there is more, the oldest lines are
dropped and `truncated` is true. When `unchanged` is true, `text` is null.

An agent that draws a full-screen interface keeps its history to itself, so
only the visible screen is available for it.

## Exit codes

| Code | When |
| --- | --- |
| 0 | The pane was read, changed or not |
| 1 | Herdr returned an error |
| 2 | `--lines` is out of range |
| 3 | No such pane, more than one match, or `--machine` named no configured machine |

## Where to go next

- [`ed agents watch`](./watch.md), follow the pane live
- [`ed agents keys`](./keys.md), press keys in the pane
- [`ed agents send`](./send.md), send a message
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
