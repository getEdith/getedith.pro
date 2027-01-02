# `ed site-audit site-picture`

[`ed site-audit`](./README.md)

[The `ed` command line](../README.md)

```bash
ed site-audit site-picture <id> [--side <pixels>] [--json]
```

Reads the picture shown beside the project in the list, scaled down to `--side` pixels, 240 unless you say otherwise. JSON has the picture as base64 text in `picture`, or `null` when the project has none. `ed site-audit ls --json` tells in `hasPicture` whether there is one.
