# `ed clipboard capture`

Says whether new copies are recorded, and pauses or resumes it.

```
ed clipboard capture [on|off] [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<mode>` | `on`, `off` | none | `off` pauses recording, `on` resumes it. Without it nothing changes. |
| `--json` | flag | off | Emit JSON on stdout. |

`--json` prints `{"capturing": true}` or `{"capturing": false}`. The history
stays as it is, and pausing survives a restart.

Examples:

```
ed clipboard capture
ed clipboard capture off
```

## Where to go next

- [`ed clipboard`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
