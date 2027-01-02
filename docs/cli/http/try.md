# `ed http try`

Sends a request given as JSON without saving it.

```text
ed http try '<json>' [--collection <id>] [--again] [--json]
```

With `--again` the argument is the id of a history entry. Uses the active environment. A request that fails is reported as `error` in the output. Text bodies are cut at 500,000 characters.

- [`ed http`](./README.md)
- [All command groups](../README.md)
