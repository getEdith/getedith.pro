# `ed machines files receive`

Puts a file from another device on a machine. The file arrives in parts, so a
phone can send it over a connection that only carries small messages.

```
ed machines files receive <machine> <folder> <name> --id <uuid> --offset <bytes>
                          --size <bytes> --data <base64>... [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `machine` | machine name, SSH alias, id or unambiguous prefix | required | Which machine to write to. |
| `folder` | remote folder | required | Where the file goes. |
| `name` | plain file name | required | What to call it. |
| `--id` | UUID | required | The same value for every part of one file. |
| `--offset` | integer | required | Where this part starts. The first part starts at 0. |
| `--size` | integer, up to 20971520 | required | The size of the whole file. |
| `--data` | base64, repeatable | none | The bytes of this part. |
| `--json` | flag | off | Emit JSON on stdout. |

Every part answers with how much has arrived. `path` is null until the last part
is there and the file is on the machine:

```json
{ "path": "/srv/photos/photo 2.jpg", "received": 48213 }
```

A file with the same name is kept and the new one gets a number, the way
[`put`](./put.md) does it. Parts wait in a private temporary folder on this Mac,
which is removed once the file is delivered. A part that does not follow the last
one exits 2.

## Where to go next

- [`ed machines files read`](./read.md) for the other direction
- [`ed machines files`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
