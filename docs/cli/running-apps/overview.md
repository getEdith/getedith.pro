# `ed running-apps overview`

```
ed running-apps overview [--json]
```

Lists the same apps as `ed running-apps ls`, says which ones Edith keeps open and
which ones quit at once, and adds the state of Quit Guard. Changes nothing.

`--json` shape:

```json
{
  "apps": [
    {
      "active": true,
      "bundleID": "com.example.editor",
      "cpuPercent": 2.4,
      "memoryMB": 412.5,
      "name": "Editor",
      "pid": 4821,
      "protected": false,
      "quitsAtOnce": false
    }
  ],
  "quitGuard": {
    "active": true,
    "enabled": true,
    "excluded": [],
    "message": null,
    "needsAccessibility": false
  }
}
```

## Where to go next

- [`ed running-apps`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
