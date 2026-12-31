# `ed agents restart`

Quits an agent and starts it again in the same place with the same conversation.
A running turn stops. Without `--yes` it prints the plan and changes nothing.

```
ed agents restart <pane> [--machine <name>] [--session <name>] [--account <account>] [--kind <agent>] [--yes] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<pane>` | a pane id such as `w3:p1N` | required | The agent. Terminals are refused, as in `ed agents send` |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | all hosts | Only this Mac, or only one SSH machine |
| `--session <name>` | Herdr session name | any | Narrow a pane id to one session |
| `--account <account>` | an account id or name from `ed agents accounts ls`, or `cli` | the account in use | Resume Claude Code in this account. A disabled account is refused |
| `--kind <agent>` | an agent from `continuesIn` in `ed agents ls --json` | the same agent | Another agent reads the conversation and continues it |
| `--yes` | flag | off | Restart after the preview |
| `--json` | flag | off | Emit the plan as JSON |

Only agents that `ed agents ls --json` marks `restartable` can resume a
conversation. The agent gets a new pane id. The plan names the agent and the
account it goes to, and the messages that wait to be sent. In JSON these are
`kind`, `accountID` and `accountName` (null for agents other than Claude Code,
`cli` for the CLI login) and `waitingMessages`, each with `id` and `message`.

After `--yes`, the command answers when the new agent runs, and only then closes the
old pane. That usually takes less than a minute, and 5 minutes at most. The JSON has
the new id as `replacement`, next to the old `id`. Waiting messages move to the new
agent. A message that could not move is cancelled and listed in `lostMessages`.

Once the agent was asked to quit, the restart finishes even when you stop the command
or it runs out of time. `ed agents ls` then shows the agent with its new pane id.

A failure ends with a line `reason: <code>` on stderr, so another program can tell
the cases apart without reading the sentence. After `sessionUnknown`,
`transcriptMissing` and `startFailed` the agent has quit. The Agents page and
[`ed agents restore`](./restore.md) can then start it again with its session and
account. Its waiting messages are cancelled.

| Reason | When |
| --- | --- |
| `stillRunning` | The agent did not quit |
| `paneGone` | Its terminal is gone |
| `sessionUnknown` | It quit without naming a session to resume |
| `transcriptMissing` | It quit, but the conversation file was not found |
| `startFailed` | It quit, but could not be started again. No empty pane is left |
| `alreadyRestarting` | Another restart of this agent is still running |
| `accountUnavailable` | The account is unknown, disabled or made on another machine. The agent keeps running |
| `accountNeedsDefaultSession` | Accounts only start in the default Herdr session |
| `machineUnavailable` | The machine is not connected or no longer in Edith |
| `unsupported` | Edith cannot restart this agent |
| `usage`, `notFound`, `unavailable`, `failed` | Exit codes 2, 3, 4 and any other failure |

## Exit codes

| Code | When |
| --- | --- |
| 0 | The new agent runs, or the plan was printed |
| 1 | The agent did not quit, is already restarting, or could not be started again, or the account cannot be used |
| 2 | An agent Edith cannot restart, a `--kind` it cannot continue in, `--account` without Claude Code, or a terminal pane |
| 3 | No such pane, more than one match, or `--machine` named no configured machine |
| 4 | The Agents extension is not running |

## Where to go next

- [`ed agents close`](./close.md), quit an agent for good
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
