# `ed windows close`

[`ed windows`](./README.md)

[The `ed` command line](../README.md)

```bash
ed windows close ID [--json]
```

Closes the window or tab with that id without switching to it, the same as Command-W in the switcher. The app may still ask to save changes. Ids come from `ed windows ls` and `ed windows tabs`. JSON output reports `action`, `closed` and `window`.
