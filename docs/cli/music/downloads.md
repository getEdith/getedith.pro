# `ed music downloads`

```
ed music ls [--json]
ed music add <link>... [--prefix <text>] [--json]
ed music cancel <id> | --all [--json]
ed music retry <id> | --all [--json]
ed music forget <id> [--json]
ed music clear --yes [--json]
```

Saves the audio of links to the music library, in the same queue as the download
sheet of the Music page. `forget` and `clear` only change the list; saved files stay.

`--json` shape:

```json
{
  "ready": true,
  "downloads": [{
    "id": "00000000-0000-0000-0000-000000000000", "title": "Sample song",
    "link": "https://example.com/song", "state": "downloading", "detail": "40%",
    "created": "2026-01-01T10:00:00Z", "canRetry": false, "finished": false
  }]
}
```

## Where to go next

- [`ed music`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
