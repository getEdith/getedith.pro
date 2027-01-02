# `ed agents hooks`

Messages waiting to go out, from `ed agents send --when-finished`, `--in`,
`--at`, or the Agents page, plus the result of the ones that already went out.
The background agent owns them, so they keep working while the Edith window
is closed.

```
ed agents hooks [ls] [--json]
ed agents hooks edit <id> <message> [--json]
ed agents hooks move <id> (--before <id> | --after <id>) [--json]
ed agents hooks rm <id> [--yes] [--json]
```

`ed agents hooks` runs `ed agents hooks ls`. `list` is an alias for `ls` and
`remove` for `rm`.

`edit` replaces the text of a message that is still waiting. `move` changes the
order of the messages for one agent: those that wait for it to finish go out one
after the other. Both print the list as `ls` does, and exit 2 when a message is
no longer waiting.

## `rm` arguments

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<id>` | a hook id, or a unique prefix of it | required | Cancel a waiting message, or forget a finished one |
| `--yes` | flag | off | Remove it after the preview |
| `--json` | flag | off | Emit JSON on stdout |

## `--json` shape

`ls` prints `{"hooks": [...]}`.

```json
{
  "hooks": [
    {
      "agent": "local|default|w1:p2",
      "at": null,
      "detail": null,
      "finishedAt": null,
      "id": "1F0C2A9B-3C1D-4E2F-8A7B-6C5D4E3F2A1B",
      "machine": "local",
      "message": "Now run the full test suite.",
      "pane": "w1:p2",
      "session": "default",
      "state": "armed",
      "title": "Refactor the parser",
      "when": "Sends when it finishes"
    }
  ]
}
```

`state` is `armed` while it waits, `sending` for the moment it goes out, then
`sent`, `skipped` (Herdr refused it, see `detail`) or `cancelled` (the agent
closed or was replaced). When the agent is restarted, its waiting messages move to
the new pane and stay `armed`. `when` says whether it is waiting for the agent to
finish or for a clock time, such as `Sends today at 4:30 PM`. `at` is that
clock time as a date, or `null`. `finishedAt` is when the message went out or was
dropped, or `null` while it waits. Finished entries are kept for a day.

Without `--yes`, `rm` prints the plan and changes nothing. After `--yes` the plan has
`applied` true and the id in `removed`. An id that matches nothing, or more than one
hook, exits 3. Both commands exit 4 when the background agent is not running.

## Where to go next

- [`ed agents send`](./send.md), send now, when an agent finishes, or at a time
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
