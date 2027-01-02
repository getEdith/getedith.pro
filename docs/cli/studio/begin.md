# `ed studio begin`

Starts a tool, a saved workflow or the export of a video project and returns at once.
The work goes on inside Edith.

```text
ed studio begin <tool> <files...> [--set key=value]... [--output-dir <folder>] [--json]
ed studio begin --workflow <name> <files...> [--output-dir <folder>] [--json]
ed studio begin --project <project> [--json]
```

Results go where the Studio page saves them, unless `--output-dir` names a folder. A
project is exported as H.264 into the Studio folder in Downloads.
[`ed studio status`](./status.md) shows the progress and `ed studio cancel --id <id>`
stops the work. Use [`ed studio run`](./run.md) to wait for the result instead.

- [`ed studio`](./README.md)
- [All command groups](../README.md)
