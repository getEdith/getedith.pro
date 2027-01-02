# `ed displays`

[CLI reference](../README.md)

Brightness of every display, plus sound, input and presets on monitors that
support them.

```
ed displays ls [--refresh] [--json]
ed displays set [--display <display>] [--brightness 0-100] [--contrast 0-100] [--volume 0-100] [--mute on|off] [--boost 0-100] [--json]
ed displays input <source> --display <display> [--json]
ed displays save-preset <name> --display <display> [--json]
ed displays apply-preset <preset> [--json]
ed displays delete-preset <preset> --yes [--json]
```

A display is its id or name, or `main`, `pointer` or `all`. Without one, `set`
changes the display under the pointer. An input is a name such as `hdmi1`,
`displayPort1` or `usbC`. The monitor shows whatever is connected to it.

With `--json`, `ls` prints every display with its current values, and the
presets. `set` and `input` print the displays they changed, and the preset
commands print the saved presets.

## Where to go next

- [All `ed` commands](../README.md)
