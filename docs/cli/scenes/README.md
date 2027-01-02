# `ed scenes`

`ed scenes` saves and applies the iOS Simulator setups on the Device scenes page, with the same code. It needs the Device scenes extension to be on. Saving works without Xcode; previewing and applying need it.

| Command | What it does |
| --- | --- |
| `ed scenes ls` | Lists saved scenes, and with `--json` also the Xcode version and its Simulator devices. |
| `ed scenes save --device <udid> <name>` | Saves a scene. `--id` replaces a saved one. `--appearance keep\|light\|dark`, `--locale`, `--app` and `--link` set the rest. |
| `ed scenes remove <id> --yes` | Removes a saved scene. Without `--yes` it only names it. |
| `ed scenes preview <id>` | Checks the scene and prints the steps with a token that works for five minutes. |
| `ed scenes apply <token>` | Boots the device if needed and runs the previewed steps. A token works once. |

Every command takes `--json`. If Xcode or the device changed after the preview, `apply` refuses and asks for a new one. If a step fails, the steps before it stay applied.

[Back to the command reference](../README.md)
