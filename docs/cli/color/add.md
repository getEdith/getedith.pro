# `ed color add`

Adds one colour you already know to the top of the colour history, without
opening the sampler or touching the pasteboard. Edith on an iPhone uses it to
send a colour picked with the phone's camera to your Mac.

```text
ed color add <hex> [--json]
```

| Name | Type / values | What it does |
| --- | --- | --- |
| `<hex>` | six hex digits, with or without `#` | The colour, stored as sRGB. |
| `--json` | flag | Emits `{"added": true, "hex": "#4C6EF5"}`. |

```text
ed color add "#4C6EF5"
```

Anything but six hex digits exits 2 and changes nothing.

## Where to go next

- [`ed color`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
