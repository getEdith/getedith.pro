# `ed usage page`

The whole Usage page for one set of filters, together with every filter value.
It runs the page's own calculation, so the numbers match the app.

```
ed usage page [--range <range>] [--from <day> --to <day>] [--source <id>]... [--machine <id>]... [--model <id>]... [--project <path>]... [--json]
```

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

## `--json` shape

One object:

- `filters`: `earliest` day, `sources`, `machines`, `models` and `projects` to choose from. `machines` is empty when usage comes from one machine.
- `metrics`: `title`, `value` and `detail` of each figure, in the page's order.
- `calendar`: `[day, tokens, cost]` for the activity calendar, which the filters do not change.
- `daily`: `id` (first day), `title`, `tokens`, `cost`. Long ranges are grouped by week and `weekly` is true.
- `agents`: `id`, `title`, `machine`, `tokens` and `cost` of each usage source, most expensive first.
- `tokenMix`, `modelsOverTime`, `sourcesOverTime`: `id`, `title` and one of `values` for each entry of `daily`.
- `weekdays`, `hours`: `id`, `title`, `tokens`, `cost`.
- `models`, `projects`: one entry per row of the tables. At most 100 projects; `projectCount` has the full number.
- `notes`: what the charts leave out, or null.

## Examples

```
ed usage page --range last30
ed usage page --from 2026-03-01 --to 2026-03-31 --source claude --json
```

## Behaviour

Reads only. Exit code 4 without collected usage, 3 on a filter value that does
not exist, 2 on a range or sort that does not exist.

## Where to go next

- [`ed usage`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
