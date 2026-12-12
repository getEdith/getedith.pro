# `ed lights-out`

`ed lights-out` is the command-line surface for the Lights Out page. It turns the night screen on or off, reports what turns it on by itself, edits the night screen's blocks and sets the automatic triggers.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| `ed lights-out status` | Reports whether the night screen is on, what turned it on, the room light and the automatic triggers. |
| `ed lights-out on` | Covers every display with the night screen and mutes the sound now. |
| `ed lights-out off` | Removes the night screen and puts the volume, mute and screen brightness back as they were. |
| `ed lights-out blocks` | Lists every block, where it comes from, whether it can show now and whether it is on, hidden or off. |
| `ed lights-out block add <id>` | Adds a block at the end, or shows a hidden one. |
| `ed lights-out block remove <id>` | Removes a block. The clock always stays. |
| `ed lights-out block hide <id>` | Hides a block but keeps its place. |
| `ed lights-out block show <id>` | Shows a hidden block again in its place. |
| `ed lights-out block move <id> --before <id>\|--up\|--down` | Moves a block before another block, or one place earlier or later. The clock always stays first. |
| `ed lights-out block reset` | Puts back the default layout. |
| `ed lights-out auto [--dark on\|off] [--idle on\|off] [--after <minutes>]` | Chooses what turns it on by itself and after how many minutes alone (5 to 180). |

The dark room trigger is on by default and the idle trigger is off. It never turns on, and ends a night screen that shows, while Low Power Mode or Edith's battery saver is on, unless Stay off in Low Power Mode is off in Lights Out settings. `on` fails in that case. The night screen shows the time, agent counts and the battery, never agent names, projects or messages. Every command accepts `--json`.

```sh
ed lights-out on
ed lights-out auto --dark on --idle on --after 30
ed lights-out status --json
```
