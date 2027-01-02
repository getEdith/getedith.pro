# `ed calendar preferences`

Reads or changes the choices from Calendar settings: which calendars and events
show, meeting reminders, what happens when you join, and your saved links.

```text
ed calendar preferences [--set <json>] [--json]
```

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--set <json>` | JSON object | none | Changes the named preferences. Missing keys keep their value, `null` clears `calendarIDs` |
| `--json` | flag | off | Emit JSON on stdout |

The JSON holds the current values under `preferences` and the calendars they can
name under `calendars`:

```json
{
  "calendars": [{ "id": "synthetic", "title": "Work" }],
  "preferences": {
    "bookmarks": {},
    "creationURL": "https://meet.google.com/new",
    "endReminder": false,
    "joinAction": "none",
    "reminderMinutes": 0,
    "requireLink": false,
    "showAllDay": true,
    "showDeclined": false,
    "showPending": true,
    "showTentative": true,
    "targets": {}
  },
  "presenterAvailable": true
}
```

Every value is checked like in settings. A refused value exits 2 and changes
nothing. The calendar itself is never changed.

- [`ed calendar`](./README.md)
- [All command groups](../README.md)
