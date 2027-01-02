# `ed machines files read`

Reads a part of a remote file as base64, so another device can fetch the whole
file part by part.

```
ed machines files read <machine> <path> [--offset <bytes>] [--length <bytes>] [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `machine` | machine name, SSH alias, id or unambiguous prefix | required | Which machine to read from. |
| `path` | remote file path | required | The file. |
| `--offset` | integer | `0` | Where to start. |
| `--length` | integer, 1 to 262144 | `262144` | How many bytes to read. |
| `--json` | flag | off | Emit JSON on stdout. |

```json
{ "data": "SGVsbG8=", "offset": 0, "path": "/srv/hello.txt", "size": 5 }
```

`size` is the size of the whole file. The file is complete once `offset` plus the
decoded length of `data` reaches it. A missing path or a folder exits 1.

## Where to go next

- [`ed machines files receive`](./receive.md) for the other direction
- [`ed machines files`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
