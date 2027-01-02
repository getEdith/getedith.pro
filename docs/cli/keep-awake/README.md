# `ed keep-awake`

[CLI reference](../README.md)

Stops this Mac and its display from going to sleep. To keep it
awake with the lid closed, use [`ed lid-awake`](../lid-awake/README.md).

```
ed keep-awake status [--json]
ed keep-awake on [--json]
ed keep-awake off [--json]
```

`on` is Keep Awake itself. `awake` is also true while another feature holds the
Mac awake; `holders` names those.

```json
{ "awake": true, "holders": ["powerTimer"], "on": false }
```

## Where to go next

- [All `ed` commands](../README.md)
