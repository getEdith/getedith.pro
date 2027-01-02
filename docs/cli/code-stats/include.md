# `ed code-stats include`

Choose whether forks, archived repositories or one GitHub account are counted.

```
ed code-stats include <forks|archived|account> <on|off> [--json]
```

## Examples

```
ed code-stats include forks off
ed code-stats include octo on
```

## Behaviour

Changes the setting of the Code Stats page. It counts from the next refresh.
Exit code 3 on an account that is not known, 2 when the state is not on or off.

## Where to go next

- [`ed code-stats`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
