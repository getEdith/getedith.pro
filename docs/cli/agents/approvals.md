# `ed agents approvals`

Permission requests that Edith holds for your agents, when approvals are on for
that agent in the Agents settings. Answer them on the Mac. This command only shows
them: looking does not make Edith hold a new request.

```
ed agents approvals [ls] [--json]
```

## `--json` shape

```json
{
  "approvals": [
    {
      "agent": "local|default|w1:p2",
      "detail": "swift test",
      "expires": "2026-12-30T10:02:00Z",
      "id": "6F1B2C3D-0000-4000-8000-000000000001",
      "kind": "Claude Code",
      "project": "/work/storefront",
      "tool": "Bash"
    }
  ]
}
```

`agent` is null when Edith cannot tell which pane asked. A
request expires after two minutes and then follows the
agent's own behavior.

## Exit codes

| Code | When |
| --- | --- |
| 0 | Done |
| 2 | Wrong arguments |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents ls`](./ls.md), the agents and their ids
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
