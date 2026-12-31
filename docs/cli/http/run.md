# `ed http run`

[`ed http`](./README.md)

[The `ed` command line](../README.md)

```bash
ed http run COLLECTION[/FOLDER] [--env NAME] [--json]
```

Sends every request in the collection, or in one folder of it, in order and reports which passed. WebSocket requests are skipped, and a request that signs in through the browser needs one send in Edith first. A request passes when it gets a response and all of its tests pass. JSON output reports `collection`, `environment`, `passed`, `failed` and `requests`, each with `request`, `method`, `status`, `error`, `durationMs`, `passed` and `assertions`. The command exits non-zero when any request fails, and an unknown collection exits with a not found error.
