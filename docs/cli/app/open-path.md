# `ed app open-path`

Opens or reveals one path from [`ed app paths`](./paths.md).

```
ed app open-path <app-data|cloud|data|refresh-log|music> [--json]
```

Folders open with the default macOS handler. A present refresh log is revealed
in Finder; a missing one opens its containing data folder. The music
directory is created before opening when needed, matching the UI. The Edith
Cloud backup folder only exists once this Mac is signed in; until then its
containing folder opens.

Plain output names the action and exact path. JSON has `id`, `url`, `mode`, and
`opened`. `mode` is `open` or `reveal`. A parser error exits 2. A directory
preparation or macOS open failure exits 4.

## Where to go next

- [`ed app`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
