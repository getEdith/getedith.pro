# `ed app-updates review-image`

[`ed app-updates`](./README.md)

[The `ed` command line](../README.md)

```bash
ed app-updates review-image <disk image> [--system] [--json]
```

Mounts the image read-only, checks the signature and Gatekeeper, prints what [`install`](./install.md) would do and ejects the image. Installs nothing. `--system` reviews an install in `/Applications` instead of `~/Applications`.

JSON output is the same preview as `install` without `--yes`. An image that does not pass exits with an error.
