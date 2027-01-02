# `ed music spotify`

```
ed music home [--json]
ed music browse <kind> [id or words] [--offset <n>] [--cursor <text>] [--json]
ed music play <item> [--at <position>] [--json]
ed music enqueue <item> [--json]
ed music like <item> [--json]
ed music unlike <item> [--json]
ed music new-playlist <name> [--json]
```

Browses and plays the Spotify account connected on the Music page.

`home` reads up to 20 items of each shelf. `browse` reads one list: `playlists`,
`albums`, `artists`, `shows`, `recent`, `topTracks`, `topArtists`, `liked`, `queue`,
or `playlist`, `album`, `artist` and `show` with an id, or `search` with words. Pass
`nextOffset` or `nextCursor` back to read the next page.

`play --at` starts a playlist, album or show at a position counted from zero.

`--json` shape:

```json
{
  "items": [{
    "id": "0000000000000000000000", "uri": "spotify:track:0000000000000000000000",
    "kind": "track", "title": "Sample song", "subtitle": "Sample artist", "cover": null,
    "durationSeconds": 180, "album": "Sample album", "about": null, "position": 0,
    "playable": true, "saved": false
  }],
  "current": null, "nextOffset": 20, "nextCursor": null, "total": 90
}
```

## Where to go next

- [`ed music`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
