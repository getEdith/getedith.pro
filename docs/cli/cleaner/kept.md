# Kept results and places

A kept result lets you scan once, look at it, and clean exactly that. Edith on iPhone works this way. Results stay on this Mac for 30 minutes.

```sh
ed cleaner places
ed cleaner places --add ~/code
ed cleaner scan --places --limit 50 --json
ed cleaner clean --report <result> --pick npm --skip npm:4 --yes
ed cleaner clean --report <result> --pick downloads:0,3 --yes
ed cleaner review ~/Downloads --keep --json
ed cleaner map ~/Documents --keep --json
ed cleaner trash <result> --items 0,4 --yes
```

| Command | Purpose |
| --- | --- |
| `places [--on <id>] [--off <id>] [--add <folder>] [--remove <folder>]` | Show or change the drives, folders and machines Cleaner searches. The app uses the same choice. |
| `folders [path]` | List the usual folders, or the folders in one. |
| `scan --places [--limit <n>]` | Scan the chosen places and keep the result. JSON lists the largest items of each category, with the item number in `index` and all of them in `itemCount`. |
| `clean --report <result> --pick <category>[:<items>] [--skip <category>:<items>]` | Clean a whole category or some of its items. Worktrees are always picked by number. |
| `clean --report <retry> --pick <cause>` | Try failed items again. After a run, each problem that can be retried has a `cause` and a `retry` result id in the JSON. |
| `review --keep`, `map --keep` | Keep the result and print a short JSON with item numbers. |
| `trash <result> --items <numbers> [--yes]` | Move items of a kept review or map to the Trash. |
| `reveal <path>` | Show an item in Finder. |

Without `--yes`, `clean` and `trash` only preview. Items that changed since the scan, protected items and the last copy of a duplicate are left alone and reported.

[Back to Cleaner](./README.md).

[All commands](../README.md).
