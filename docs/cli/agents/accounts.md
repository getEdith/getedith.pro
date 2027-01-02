# `ed agents accounts`

The Claude accounts of Manage accounts on the Agents page, with their
subscription limits, and the one new agents use. It never prints a login, a token
or a key. Adding an account and signing in happen in Edith.

```
ed agents accounts [ls] [--refresh] [--json]
ed agents accounts default <account> [--json]
ed agents accounts rename <account> --name <name> [--json]
ed agents accounts enable <account> [--json]
ed agents accounts disable <account> [--json]
ed agents accounts sign-out <account> [--yes] [--json]
ed agents accounts remove <account> [--yes] [--json]
```

`list` is an alias for `ls`.

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<account>` | account id, its exact name, or `cli` | required | The account new Claude Code agents use; `cli` is the login the Claude CLI already has on the machine |
| `--refresh` | flag | off | Ask for the current limits first |
| `--json` | flag | off | Emit JSON on stdout |

`default` stores the choice and starts nothing. Agents and Corvo share it, and an
open page follows within about two seconds. A disabled account is refused. While
the stored account is disabled, or after it was removed, new agents use the first
enabled account.

`sign-out` erases the login from this Mac and keeps the entry; `remove` deletes
both. Without `--yes` they print the plan and change nothing.

## `--json` shape

All commands except `sign-out` and `remove` print the same object. No account is `default` when the choice is
`cli`.

```json
{
  "accounts": [
    {
      "default": true,
      "disabled": false,
      "id": "6F1B2C3D-0000-4000-8000-000000000001",
      "limitsAt": "2026-12-30T10:00:00Z",
      "limitsFailed": false,
      "login": "Claude subscription login",
      "name": "Work",
      "session": { "percent": 42, "resets": "2026-12-30T13:00:00Z" },
      "signedOut": false,
      "week": { "percent": 61, "resets": "2027-01-03T08:00:00Z" }
    }
  ]
}
```

`session`, `week` and `limitsAt` are `null` when no limits are known.

## Exit codes

| Code | When |
| --- | --- |
| 0 | Done |
| 1 | The change did not work, or the account is disabled |
| 2 | Wrong arguments |
| 3 | No account, or more than one, has that name |
| 4 | The Agents extension is not running, or the accounts could not be read |

## Where to go next

- [`ed agents options`](./options.md), what a new agent can be started with
- [`ed agents new`](./new.md), start an agent
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
