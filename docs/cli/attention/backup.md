# `ed attention backup`

Starts an upload of the attention library to Edith Cloud.

[`ed attention`](./README.md)

Usage:

```
ed attention backup [--json]
```

This starts the same backup Attention runs every 15 minutes while Edith Cloud backup is on in
Settings. It continues in the background and sends only what changed.

Examples:

```
ed attention backup
ed attention backup --json
```

See also:

- [`ed attention restore`](./restore.md)
- [`ed attention`](./README.md)
- [`ed`](../README.md)
