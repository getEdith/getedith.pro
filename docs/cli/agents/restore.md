# `ed agents restore`

Starts agents again that stopped together with their machine or with Herdr, or that
quit in a restart that failed. Each
conversation resumes in its folder with the same account. `ed agents forget`
only removes them from the notice.

```
ed agents restore <id>... [--json]
ed agents forget <id>... [--json]
```

The ids are under `stopped` in [`ed agents ls --json`](./ls.md). The JSON lists the
ids that changed, as `restored` or `forgot`.

## Example

```
ed agents restore 6F1B2C3D-0000-4000-8000-000000000001
```

## Exit codes

| Code | When |
| --- | --- |
| 0 | Done |
| 1 | The change did not work |
| 2 | Wrong arguments |
| 3 | No stopped agent has that id |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents ls`](./ls.md), the agents and their ids
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
