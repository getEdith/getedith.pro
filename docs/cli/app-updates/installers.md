# `ed app-updates installers`

[`ed app-updates`](./README.md)

[The `ed` command line](../README.md)

```bash
ed app-updates installers [<folder>] [--json]
```

Lists the newest `.dmg` and `.pkg` files in Downloads and on the Desktop, or in the folder you name, up to 60, for [`install`](./install.md) and [`inspect-package`](./inspect-package.md). Reads names, sizes and dates only.

JSON output is an array with `name`, `path`, `kind` (`diskImage` or `package`), `sizeBytes` and `modifiedAt`.
