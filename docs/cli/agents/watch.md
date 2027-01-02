# `ed agents watch`

Follows what one live agent's terminal draws, so another program can draw the
same screen. The iPhone app uses it. Many programs may watch one pane. Watching
never types, never resizes the pane and never takes it over.

```
ed agents watch open <pane> [--machine <name>] [--session <name>] [--json]
ed agents watch read <view> [--after <offset>] [--machine <name>] [--json]
ed agents watch close <view> [--machine <name>] [--json]
```

## Following a pane

1. `open` starts a view at the pane's own size and prints its id.
2. `read` waits up to 8 seconds and hands out the bytes after `--after`. Pass
   the last `next` as the next `--after`, starting at 0.
3. `close` ends the view. A view that nobody reads for 30 seconds closes itself.

When `full` is true the bytes begin with a whole screen: clear the drawing, take
`columns` and `rows`, then draw the bytes. This happens on the first read, after
the pane changes its size, and for a reader that has fallen behind. Otherwise
draw the bytes on top of what is there.

When `ended` is true the agent's terminal is gone.

`read` and `close` accept `--machine` with the name given to `open`, so that a
request from an iPhone reaches a linked server directly.

## `--json` shapes

`open`:

```json
{ "columns": 120, "rows": 40, "watch": "91b6ccf2-a6a0-4b3f-af4e-9f90c4308343" }
```

`read`:

```json
{
  "bytes": "G1tIaGVsbG8=",
  "columns": 120,
  "ended": false,
  "full": true,
  "next": 8,
  "rows": 40
}
```

`close`:

```json
{ "done": true }
```

At most 16 views are open at once. Agents on Windows machines cannot be watched
live; use [`ed agents read`](./read.md) there.

## Exit codes

| Code | When |
| --- | --- |
| 0 | The view was opened, read or closed |
| 1 | The agent cannot be watched live, or too many views are open |
| 2 | `--after` is negative, or the pane is a terminal |
| 3 | No such pane, more than one match, or the view is closed |

## Where to go next

- [`ed agents read`](./read.md), read the text once
- [`ed agents keys`](./keys.md), press keys in the pane
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
