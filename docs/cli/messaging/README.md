# `ed messaging`

`ed messaging` runs the Messaging Downloads page from the command line, with the same rules, list and history. It needs the Messaging Downloads extension to be on.

| Command | What it does |
| --- | --- |
| `ed messaging status` | Shows the last list and the history. Looks at no folder. |
| `ed messaging check` | Looks through Downloads and lists what the rules would move. Moves nothing. |
| `ed messaging apply --plan <number> --items 1-4,7 --yes` | Moves the chosen files to the Trash or their folder. Without `--yes` it only names them. |
| `ed messaging undo <run> --yes` | Puts the files of one run back. |

Every command takes `--json`. The list prints its plan number and numbers its files; `apply` refuses when a newer check replaced that list. Files already removed from the Trash cannot come back. `status --json` lists the 50 newest runs, the first 2,000 files to move and the first 300 kept files, with the full totals.

[Back to the command reference](../README.md)
