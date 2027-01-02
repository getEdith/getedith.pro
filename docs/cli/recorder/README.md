# `ed recorder`

`ed recorder` runs the Screen Recorder page from the command line, with the same recorder and library. It needs the Screen Recorder extension, macOS 15 and Screen Recording access for Edith.

| Command | What it does |
| --- | --- |
| `ed recorder status` | Shows the recording in progress, the settings, saved recordings and the last export. |
| `ed recorder sources` | Looks for displays, windows and microphones. |
| `ed recorder start --display <id>` | Starts recording. Repeat `--display` or `--window` for several. `--time-lapse`, `--interval`, `--frame-rate`, `--resolution`, `--system-audio on\|off`, `--microphone`, `--cursor on\|off` and `--keep-awake on\|off` change the settings. |
| `ed recorder stop` | Stops and saves the recording. |
| `ed recorder preview` | Reads the last recorded frame. |
| `ed recorder thumbnail --display <id>` | Reads a small picture of one display or window. |
| `ed recorder export <id> --quality high` | Starts exporting a video to Movies. Quality is `compact`, `high`, `original` or `editing`. |
| `ed recorder cancel` | Cancels the running export. |
| `ed recorder picture <file>` | Reads a small preview of an exported video. |
| `ed recorder part <file> --offset 0` | Reads up to 512 KB of an exported video. |

Every command takes `--json`. An export never replaces a file: a second one gets a number. `status --json` shows `export.complete` and `export.file` when it is done.

[Back to the command reference](../README.md)
