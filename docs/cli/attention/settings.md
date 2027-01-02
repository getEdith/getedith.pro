# `ed attention settings`

Show or change the settings of the Attention page.

```
ed attention settings [--json]
ed attention settings set <name> [<value>...] [--json]
```

| Name | Value |
| --- | --- |
| `enabled`, `apps`, `browser`, `agents`, `music`, `titles`, `automatic` | `on` or `off` |
| `detail` | `applications`, `domains` or `detailed` |
| `idle` | minutes without input before time counts as idle, 1 to 60 |
| `deep-work` | shortest deep work block in minutes, 5 to 240 |
| `about` | what you do and what counts as useful |
| `ignored` | the full list of bundle identifiers to ignore |

With `--json` both print `settings`, `categories`, `rules` and `builtInRules`. The
token of the browser extension is never printed.

```
ed attention settings set idle 10
ed attention settings set ignored com.apple.finder
```

## Where to go next

- [`ed attention`](./README.md)
- [`ed attention categories`](./categories/README.md)
- [`ed attention rules`](./rules/README.md)
- [All `ed` commands](../README.md)
