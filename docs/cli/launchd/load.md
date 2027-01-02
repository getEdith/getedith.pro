# `ed launchd load`

```
ed launchd load <label> [--yes] [--json]
```

Without `--yes` prints what would happen and changes nothing. With `--yes` it
lets launchd read the agent's file and follow its schedule.
Works only for agents in your own LaunchAgents folder, like `ed launchd disable`.
JSON output reports `applied`, `changed`, `message` and the refreshed `job`.

## Where to go next

- [`ed launchd`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
