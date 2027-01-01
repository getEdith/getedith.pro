# `ed usage restore`

Adds the usage history saved in Edith Cloud to this Mac.

```
ed usage restore [--json]
```

Edith does this by itself on a Mac that has never backed up its usage. Run it
when a Mac should also have the history of your other Macs. It reads every
copy in the backup, adds only what this Mac does not have, and never removes or
replaces anything here. Machines you dropped with
[`ed usage machines forget`](./machines.md) stay out. The Usage settings have the
same action as **Restore usage history**.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit JSON on stdout |

## `--json` shape

```json
{
  "damaged": 0,
  "merged": true,
  "missing": 0,
  "rows": 25302
}
```

`rows` counts the saved rows that were read, also those this Mac already had.
`missing` counts parts that have not arrived on this Mac yet, which are added
later by themselves. `damaged` counts parts that could not be read. `merged` is
`false` when the numbers still wait for the next `ed usage refresh`.

Exit code 4 means that nothing is saved in Edith Cloud, that Edith Cloud is off,
or that a backup is running at the moment.

## Where to go next

- [`ed usage`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
