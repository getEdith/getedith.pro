# `ed site-audit picture`

[`ed site-audit`](./README.md)

[The `ed` command line](../README.md)

```bash
ed site-audit picture <id> <page> [--run <id>] [--platform facebook|x|linkedin|slack|discord] [--side <pixels>] [--json]
```

Reads the share picture saved with the audit, scaled down to `--side` pixels, 800 unless you say otherwise. JSON has the picture as base64 text in `picture`, or `null` when the page has none.
