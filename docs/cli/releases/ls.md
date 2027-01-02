# `ed releases ls`

Lists feeds and cached releases, newest first.

```sh
ed releases ls [--limit <1-2000>] [--json]
```

Prints cached releases without contacting any feed. JSON has `feeds`, `entries`, `total`, `memoryAvailable` and `issue`. A long summary is cut and marked `shortened`; `ed releases show` prints all of it.

[Back to `ed releases`](../README.md)
