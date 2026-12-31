# `ed agents upload`

Receives one file in parts, as another device sends it, and answers with its path
on the agent's machine. Put that path in a message to show the file to an agent.

```
ed agents upload <name> --id <uuid> --offset <bytes> --size <bytes>
  --data <base64>... [--machine <name>] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<name>` | a file name without a folder | required | What to call the file |
| `--id <uuid>` | UUID | required | The same for every part of one file |
| `--offset <bytes>` | number | required | Where this part starts; 0 starts over |
| `--size <bytes>` | up to 8388608 | required | The size of the whole file |
| `--data <base64>` | Base64 text, repeatable | required | The part itself |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | this Mac | The agent's machine |
| `--json` | flag | off | Emit JSON on stdout |

Send the parts in order. The JSON has `received`, and `path` once the last part
is there; until then `path` is null. The file goes into a temporary folder.

## Example

```
ed agents upload note.txt --id 6F1B2C3D-0000-4000-8000-000000000001 \
  --offset 0 --size 3 --data YWJj --json
```

## Where to go next

- [`ed agents new`](./new.md), start an agent
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
