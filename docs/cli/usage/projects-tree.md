# `ed usage projects tree`

One project's folders, worktrees and chats for one set of filters.

```
ed usage projects tree <id> [the filters of ed usage page] [--json]
```

`<id>` is the `id` of a project in `ed usage page --json`.

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--range` | `today`, `yesterday`, `thisWeek`, `lastWeek`, `last7`, `last14`, `thisMonth`, `lastMonth`, `last30`, `last90`, `thisYear`, `lastYear`, `last12Months`, `all`, `month:2026-03` | `all` | Which days to include |
| `--from`, `--to` | days such as `2026-03-01` | none | Own dates, both included. Used instead of `--range` |
| `--source` | source id, repeatable | the default sources | Only these agents |
| `--machine` | machine id or `local`, repeatable | every machine | Only the agents of these machines. Joined with `--source` |
| `--model` | model id, repeatable | every model | Only these models |
| `--project` | folder path, repeatable | every folder | Only this folder and everything in it |
| `--sort-models` | `model`, `cost`, `share`, `tokens`, `input`, `output`, `cacheRead`, `days` | `cost` | Order of the models |
| `--models-ascending` | flag | off | Models from low to high |
| `--sort-projects` | `name`, `tokens`, `cost`, `share`, `days`, `dur`, `lastActive` | `cost` | Order of the projects |
| `--projects-ascending` | flag | off | Projects from low to high |
| `--json` | flag | off | Emit JSON on stdout |

## Behaviour

Reads only. Lists at most 100 chats for each folder and worktree and 500 in all; `chatCount` has
the full number. Exit code 3 when the project has no usage with these filters.

## Where to go next

- [`ed usage`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
