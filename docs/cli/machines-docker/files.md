# `ed machines docker files`

Lists one folder inside a running container, the same way the app's Files tab does.

```
ed machines docker files <machine> <container> [path] [--json]
```

## Arguments

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<machine>` | machine name, ssh alias, id, or unambiguous prefix | required | Which machine to ask. |
| `<container>` | container name or id | required | Which container to look in. |
| `[path]` | path in the container | `/` | Which folder to list. |

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emit `path` and `entries` instead of the table. |
| `--help`, `-h` | flag | off | Print help and exit 0. |

Each entry has the keys [`ed machines files ls`](../machines-files/README.md) uses:
`name`, `path`, `kind`, `sizeBytes`, `modified`, `mode` and `linkTarget`.

## Examples

```
ed machines docker files devbox api
ed machines docker files devbox api /etc --json | jq -r '.entries[].name'
```

## Where to go next

- [`ed machines docker`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
