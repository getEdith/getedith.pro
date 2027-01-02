# `ed running-apps icon`

```
ed running-apps icon <bundle-id> [--side <pixels>] [--json]
```

Draws the icon of an installed app as a PNG, 96 pixels wide unless `--side` says
otherwise (32 to 512). `picture` is null when the app is not installed. Changes
nothing.

`--json` shape:

```json
{
  "bundleID": "com.example.editor",
  "picture": "iVBORw0KGgo..."
}
```

## Where to go next

- [`ed running-apps`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
