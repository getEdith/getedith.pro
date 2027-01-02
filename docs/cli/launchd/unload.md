# `ed launchd unload`

```
ed launchd unload <label> [--yes] [--json]
```

Without `--yes` prints what would happen and changes nothing. With `--yes` it
stops the agent until it is loaded again or you log in again.
Works only for agents in your own LaunchAgents folder, like `ed launchd disable`.
JSON output reports `applied`, `changed`, `message` and the refreshed `job`.

## Where to go next

- [`ed launchd`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
