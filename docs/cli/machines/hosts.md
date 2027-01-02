# `ed machines hosts`

Lists the hosts named in `~/.ssh/config`, so one can be added as a machine.
Patterns such as `Host *` are left out.

```
ed machines hosts [--json]
```

```json
[{ "alias": "devbox", "target": "you@192.0.2.12" }]
```

Reads that file only. Add one with
`ed machines add Devbox --host devbox --alias devbox`.

## Where to go next

- [`ed machines add`](./add.md)
- [`ed machines`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
