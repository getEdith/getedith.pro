# `ed usage history`

Rate limit readings over time, the points behind the rate limit history chart.

```
ed usage history [--provider <provider>] [--account <id>] [--range <range>] [--json]
```

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--provider` | `claude`, `codex`, `cursor`, `grok` | `claude` | Whose limits to show |
| `--account` | account id or `unassigned` | the first account | Which Claude account. `unassigned` shows older readings without one |
| `--range` | `24h`, `7d`, `30d`, `all` | `7d` | How far back to look |
| `--json` | flag | off | Emit JSON on stdout |

## `--json` shape

`provider`, `account`, `providers` and `accounts` to choose from, `unassigned`,
`points` with `at`, `session` and `weekly` percentages, and `resets` with the times a
window started again. At most about 400 points.

## Behaviour

Reads only.

## Where to go next

- [`ed usage`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
