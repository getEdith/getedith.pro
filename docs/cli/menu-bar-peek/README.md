# Menu Bar Peek

[CLI reference](../README.md)

Menu Bar Peek shows what a menu bar icon is saying when you hover it, without
clicking it. A small readout drops below the icon:

| Icon | Readout |
| --- | --- |
| Wi-Fi | The network and its live download and upload speed, or the signal and link rate while the first second is measured |
| Battery | Time left or until full, the charge, and on battery the app using the most CPU when it uses at least 20% |
| Sound | The output device and its volume, or Muted |
| Now Playing | The song and artist with previous, play or pause and next |
| Mic Mute | Whether the microphone is on or muted, with a button to switch it |
| Usage | The account or provider, its limits and when the tightest one resets, with a refresh button |
| Network | Download and upload speed, today's total and the last speed test, with a button to run one |
| Menu Bar Stats | CPU and memory |
| System Health | CPU, memory, GPU and temperature |
| Lookout | The item's latest result or its error, with a refresh button |
| Any other app | The app that owns the icon and what its icon says |

Turn it on with the Menu bar peeks toggle, or:

```bash
ed extensions enable menuBarPeek
ed invoke menuBarPeek menuBarPeek.enable
```

Accessibility is required to see which icon is under the pointer. Menu Bar
Peek never clicks an icon or opens its menu, and clicking an icon closes the
readout. macOS shows the Wi-Fi network name only when Edith may use Location
Services; otherwise the readout says Wi-Fi. Song details come from Music; the
playback buttons send the media keys, so they work without it.

## Operations

Every operation takes a JSON object and prints JSON. Errors print a readable
message on stderr and exit non-zero. `kind` is `wifi`, `battery`,
`nowPlaying`, `sound`, `edith` or `app`. Edith's own icons have the ids
`micMute`, `usage`, `network`, `menuBarStats`, `systemHealth` and
`lookout:<item>`.

| Operation | Input | Result |
| --- | --- | --- |
| `menuBarPeek.status` | `{}` | Whether it is on, watching the menu bar, Accessibility, whether Presenter hides it, the open readout and the settings |
| `menuBarPeek.items` | `{}` or `{"kind":"wifi"}` | Every icon it can peek at, left to right, with its app, position and current readout |
| `menuBarPeek.show` | `{"kind":"battery"}` or `{"kind":"edith","id":"usage"}` | Opens the readout under the first icon of that kind, or the one with that id, as if you hovered it |
| `menuBarPeek.hide` | `{}` | Closes the readout |
| `menuBarPeek.act` | `{}` | Presses the button in the open Edith readout |
| `menuBarPeek.control` | `{"command":"playPause"}` | Sends `previous`, `playPause` or `next` |
| `menuBarPeek.enable` | `{}` | Turns Menu Bar Peek on and asks for Accessibility when missing |
| `menuBarPeek.disable` | `{}` | Turns Menu Bar Peek off |
| `menuBarPeek.permission` | `{}` | Asks macOS for Accessibility |

```bash
ed invoke menuBarPeek menuBarPeek.items --json '{"kind":"wifi"}'
ed invoke menuBarPeek menuBarPeek.show --json '{"kind":"nowPlaying"}'
```

## Settings

| Key | Default | Meaning |
| --- | --- | --- |
| `menuBarPeekDelay` | `250` | Milliseconds the pointer rests on an icon before the readout drops, 0 to 2000 |
| `menuBarPeekWiFi` | `true` | Peek at Wi-Fi |
| `menuBarPeekBattery` | `true` | Peek at Battery |
| `menuBarPeekSound` | `true` | Peek at Sound |
| `menuBarPeekNowPlaying` | `true` | Peek at Now Playing |
| `menuBarPeekEdith` | `true` | Peek at Edith's own icons |
| `menuBarPeekApps` | `true` | Peek at other apps' icons |
| `menuBarPeekHideWhilePresenting` | `true` | Stay hidden while Presenter privacy is on |

```bash
ed config set menuBarPeekDelay 0
ed config set menuBarPeekApps false
```
