# `ed studio picture`, `part` and `browse`

Let another device look at files on this Mac. They read only and never change a file.

```text
ed studio picture <file> [--side <32-2048>] [--json]
ed studio part <file> [--offset <bytes>] [--json]
ed studio browse [<folder>] [--json]
```

`picture` prints a small JPEG as base64. `part` prints up to 512 KiB of the file as
base64 with the `size` of the whole file, so it can be fetched part by part. `browse`
lists the folders and files in a folder, or the usual folders without one.

- [`ed studio`](./README.md)
- [All command groups](../README.md)
