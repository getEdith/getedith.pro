# `ed attention page`

One section of the Attention page for one set of filters, together with every
filter value. It runs the page's own calculation, so the numbers match the app.

```
ed attention page [--section <section>] [--range <range>] [--from <day> --to <day>] [--productivity <level>] [--sphere <sphere>] [--category <category>] [--search <text>] [--days <days>] [--hours <hours>] [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--section` | `overview`, `timeline`, `breakdown`, `agents`, `focus` | `overview` | Which section to return |
| `--range` | `today`, `yesterday`, `thisWeek`, `last7`, `last30`, `all` and the other ranges of the app | `today` | Which days to include |
| `--from`, `--to` | days such as `2026-03-01` | none | Own dates, both included. Used instead of `--range` |
| `--productivity` | `very_productive`, `productive`, `neutral`, `distracting`, `very_distracting` | all | Only this level |
| `--sphere` | `work`, `personal`, `both` | all | Only this part of life |
| `--category` | category ID or name | all | Only this category |
| `--search` | text | none | Only names and titles with this text |
| `--days` | `1` (Sunday) to `7`, such as `2,3,4,5,6` | all | Only these weekdays |
| `--hours` | hours, such as `9-17` | all day | Only these hours |
| `--source` | `all`, `browser`, `application` | `all` | Kind of activity in the overview |
| `--sort` | `time`, `visits`, `name` | `time` | Order of the overview |
| `--entity` | entity ID | none | Also return every page and window of this one |
| `--by` | as in `ed attention breakdown` | `app` | Grouping of the breakdown |
| `--group-sort` | `time`, `name`, `inputs` | `time` | Order of the breakdown |
| `--skip-days` | number | `0` | Timeline days to skip, newest first |
| `--json` | flag | off | Emit JSON on stdout |

## `--json` shape

Durations are whole seconds. `levels` lists seconds from very productive to very
distracting. Every section has `filters` and `metrics`, with `previous` for the
period before, and `devices` and `allDevicesSeconds` as in
[`ed attention summary`](./summary.md).

- `overview`: `entities`, `days`, `ribbon`, `hours`, `triage`, `inside`, `transitions`, `agents` and `listening`.
- `timeline`: `timeline`, one entry for each day with its `blocks`, newest first. `nextDay` is the `--skip-days` for the days before, or null. A range over eight days has no timeline, and `timelineTooLong` is true.
- `breakdown`: `dimensions`, `total` and `groups`.
- `agents`: `agents` with machines, kinds, projects, sessions and concurrency.
- `focus`: `activeFocus`, `focusBlocks` and `focusSessions`.

At most 80 activities, 200 groups, 150 agent sessions and the last 200 focus blocks
and sessions are listed. One timeline reply holds up to 400 blocks, or one whole day.
Titles and addresses are cut after 300 characters.

Reads only. Exit code 2 on a value that does not exist, 3 on an unknown category.

## Where to go next

- [`ed attention`](./README.md)
- [`ed attention settings`](./settings.md)
- [All `ed` commands](../README.md)
