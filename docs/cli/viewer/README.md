# `ed viewer`

`ed viewer` drives the Viewer page from the command line. It needs the Viewer extension to be on.

| Command | What it does |
| --- | --- |
| `ed viewer status` | Shows the open file, playback, a running conversion and recent files. |
| `ed viewer open <file>` | Opens a file in Viewer and shows Edith's window. |
| `ed viewer control <control>` | Controls the open file, for example `togglePlay`, `seek --value 90`, `nextFile`, `pageNext`, `subtitleFile --text ~/Movies/Film.srt` or `search --text budget`. `ed viewer control --help` lists them all. |
| `ed viewer tracks <file>` | Lists audio tracks and chapters. |
| `ed viewer prepare <file>` | Converts a video or song into one that plays anywhere. The original stays. |
| `ed viewer cancel` | Cancels the running conversion. |
| `ed viewer forget <file>` | Removes one file from the recent files. |
| `ed viewer clear --yes` | Clears the recent files. The files themselves are not touched. |
| `ed viewer browse [folder]` | Lists the folders and files in one folder. |
| `ed viewer picture <file> --side 320` | Reads a small preview. |
| `ed viewer part <file> --offset 0` | Reads up to 512 KB of a file. |

Every command takes `--json`.

[Back to the command reference](../README.md)
