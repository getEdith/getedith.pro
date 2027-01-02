# `ed music now`

```
ed music [--json]
```

Every source Edith can control: the local library, Spotify and YouTube Music when
they are connected, and another player such as Apple Music when it is open. The
local library also carries the next ten tracks. Nothing changes.

`--json` shape:

```json
{
  "sources": {
    "selected": "local", "folderChosen": true,
    "spotify": {"connected": false, "connecting": false, "libraryReady": false},
    "youtubeMusic": {"connected": false}
  },
  "players": [{
    "id": "local", "name": "Local library", "track": "0a1b2c", "path": "Mock Garden.m4a",
    "title": "Mock Garden", "artist": "", "playing": true, "elapsedSeconds": 12,
    "durationSeconds": 90, "volume": 0.5, "seekable": true, "shuffle": false,
    "repeat": false, "favourite": true,
    "queue": [{"path": "Quiet Field.m4a", "title": "Quiet Field"}]
  }]
}
```

## Where to go next

- [`ed music`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
