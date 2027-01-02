# `ed mic-mute`

[CLI reference](../README.md)

Mutes every microphone of the Mac, including ones that connect later. It is the
same state as the Mic Mute shortcut and menu bar icon.

```
ed mic-mute status [--json]
ed mic-mute on [--json]
ed mic-mute off [--json]
```

`off` restores the microphones Mic Mute changed. `incomplete` is true when some
microphones could not be changed.

```json
{ "incomplete": false, "muted": true }
```

## Where to go next

- [All `ed` commands](../README.md)
