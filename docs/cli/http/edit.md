# `ed http edit`

Creates or changes one saved item, given as JSON.

```text
ed http edit '<json>' [--json]
```

`operation` is `newCollection`, `renameCollection`, `keepCookies`, `clearCookies`, `saveRequest`, `duplicateRequest`, `saveEnvironment`, `selectEnvironment` or `importCurl`. The other keys are `collection`, `id`, `text`, `on`, `request` and `environment`, as far as the operation needs them. New values of secret variables go into `secrets` by name; a secret that is not named keeps its saved value.

- [`ed http`](./README.md)
- [All command groups](../README.md)
