# `ed music artwork`

```
ed music <source> <track> [--side <pixels>] [--json]
```

Reads the artwork of what a source plays, by the source and track id from
[`ed music now`](./now.md). `picture` is a JPEG as base64 text, or null when there is
none or another track plays now. `--side` goes from 64 to 1024.

`--json` shape:

```json
{"picture": null}
```

## Where to go next

- [`ed music`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
