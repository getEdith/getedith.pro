# `ed code-stats page`

The whole Code Stats page for one set of filters, together with every filter
value. It runs the page's own calculation, so the numbers match the app.

```
ed code-stats page [--range <range>] [--from <day> --to <day>] [--repository <name>]... [--owner <name>]... [--language <name>]... [--exclude <name>]... [--category <kind>]... [--json]
```

## Options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--range` | `today`, `yesterday`, `thisWeek`, `lastWeek`, `last7`, `last14`, `thisMonth`, `lastMonth`, `last30`, `last90`, `thisYear`, `lastYear`, `last12Months`, `all`, `month:2026-03` | `last90` | Which days to include |
| `--from`, `--to` | days such as `2026-03-01` | none | Own dates, both included. Used instead of `--range` |
| `--repository`, `--owner`, `--language` | name, repeatable | everything | Only these |
| `--exclude` | repository, repeatable | none | Leave these repositories out |
| `--category` | `code`, `markup`, `data`, `docs`, repeatable | code, markup and docs | Which lines count |
| `--bulk`, `--formatting` | flag | off | Count bulk or formatting commits |
| `--without-agents`, `--without-co-authors` | flag | off | Leave out agent-assisted or co-authored commits |
| `--json` | flag | off | Emit JSON on stdout |

## `--json` shape

One object:

- `filters`: `earliest` day and `repositories`, `owners`, `languages` with their commits and lines.
- `metrics`: the figures at the top, with `commitChange` and `lineChange` against the period before.
- `calendar`: `[day, commits, lines, level]`. `days` has the repositories and languages of each active day in the calendar and of the top days.
- `trend`: `unit` and `points` with `at`, `commits`, `lines` and their rolling averages.
- `repositoriesOverTime`, `languagesOverTime`: `starts` and `series` with one value for each start, in `stackUnit`.
- `bars`, `repositories`, `languages`, `punchcard`, `topDays`, `strip`, `years`, `weekdays`, `hours`, `owners`, `repositoryShares`, `newRepositories`, `dominant`, `audit`, `largest`: the cards of the page.

At most 150 repositories are listed.

## Examples

```
ed code-stats page --range last30
ed code-stats page --language Swift --exclude me/archive --json
```

## Behaviour

Reads only. Exit code 3 before the first refresh or on a filter value that does
not exist, 2 on a range or category that does not exist.

## Where to go next

- [`ed code-stats`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
