# `ed agents folders`

Lists the visible folders inside one folder, to pick where an agent works. It
does not change anything.

```
ed agents folders [<path>] [--machine <name>] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<path>` | absolute path | the home folder | The folder to look in |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | this Mac | Where to look |
| `--json` | flag | off | Emit JSON on stdout |

The JSON has the `path`, whether it is a Git `repository`, and up to 500
`folders` with `name` and `path`. `more` is true when there are further folders that
are not listed. Hidden folders are left out.

## Examples

```
ed agents folders
ed agents folders /srv/work --machine devbox --json
```

## Where to go next

- [`ed agents new`](./new.md), start an agent
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
