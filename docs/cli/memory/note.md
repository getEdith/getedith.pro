# `ed memory note`

Remembers a note you type, exactly as Write does in Memory's Capture page.

Usage:

```
ed memory note <text>... [--json] [--endpoint <url>]
```

Arguments:

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<text>` | text | required | What to remember. Several words are joined with a space. |

Options:

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--json` | flag | off | Emits one JSON document on stdout. |
| `--endpoint` | URL | resolution order | Uses this Memory API base URL. |

`--json` shape:

```json
{
  "episodeId": "5d4c0ebf-1086-46fb-ab93-dd325ed197f3",
  "name": "note-20260809-063000.md",
  "occurredAt": "2026-08-09T06:30:00.000Z",
  "status": "ingested"
}
```

`status` is `duplicate` when the same text was remembered before. An empty note
exits 2 and nothing is stored. Put `--` before text that starts with a dash.

## Where to go next

- [`ed memory`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
