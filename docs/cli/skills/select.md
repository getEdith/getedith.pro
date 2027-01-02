# `ed skills select`

Chooses the agents that skills are installed into.

[`ed skills`](./README.md)

Usage:

```
ed skills select [--on <id> ...] [--off <id> ...] [--json]
```

Options:

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `--on` | agent id, repeatable | none | Selects the agent. |
| `--off` | agent id, repeatable | none | Leaves the agent out. |
| `--json` | flag | off | Emits the changed choices as JSON. |

This is the same saved choice as the switches in the install sheet. Agents you do
not name keep theirs. Nothing is installed. An agent id that is not in the
catalog, or no id at all, ends with exit code 2.

See also:

- [`ed skills install`](./install.md)
- [`ed skills`](./README.md)
- [`ed`](../README.md)
