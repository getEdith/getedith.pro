# `ed attention restore`

Restores the attention library from Edith Cloud.

[`ed attention`](./README.md)

Usage:

```
ed attention restore [--yes] [--partial] [--json]
```

Without `--yes` this prints the plan. `--yes` brings the backup back. A Mac that has already recorded something keeps it and gets only what is missing.

While files of the backup are still arriving on this Mac, the restore stops and says how many are missing. `--partial` restores what is there and names the missing days. Such a restore is not complete. Run `ed attention restore --yes` again once the files have arrived: it adds only the missing days and keeps everything recorded since.

A long restore goes on in the background. The command waits up to 90 seconds, then says how many days are done. [`ed attention status`](./status.md) shows the progress and, at the end, the result. Running the command again while a restore runs does not start a second one.

Examples:

```
ed attention restore
ed attention restore --yes
ed attention restore --yes --partial
```

See also:

- [`ed attention backup`](./backup.md)
- [`ed attention`](./README.md)
- [`ed`](../README.md)
