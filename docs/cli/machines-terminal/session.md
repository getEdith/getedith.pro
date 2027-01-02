# Terminals for other programs

These commands start a terminal and carry its bytes. The iPhone app uses them to
draw a machine's Terminal tab. To work in a terminal yourself, use the Terminal
tab in Edith or `ed machines exec <machine> --tty`.

```
ed machines terminal open <machine> [--columns <n>] [--rows <n>]
                                    [--container <id>] [--directory <path>] [--json]
ed machines terminal read <machine> <terminal> [--after <offset>] [--json]
ed machines terminal type <machine> <terminal> <base64> [--json]
ed machines terminal resize <machine> <terminal> --columns <n> --rows <n> [--json]
ed machines terminal close <machine> <terminal> [--json]
```

`<machine>` accepts `local` for this Mac. `open` returns the terminal's id:

```json
{ "machine": "Devbox", "terminal": "0B4F6C1E-0C3E-4A8B-9B57-2E1B6E6D9F10" }
```

`read` waits up to eight seconds for new output and returns it as base64, with
the offset to pass to `--after` next time. `exitCode` is null while the shell
runs:

```json
{ "bytes": "JCA=", "exitCode": null, "next": 2 }
```

Edith keeps the last 256 KB of a terminal. Ten seconds after the last read,
the terminal closes and its shell stops.

## Where to go next

- [`ed machines terminal`](./README.md)
- [All `ed` commands](../README.md)
