# `ed agents keys`

Presses named keys in one live agent's terminal, or types text without pressing
Return. Without `--yes` it prints the plan and sends nothing.

```
ed agents keys <pane> [<key>...] [--text <text>] [--machine <name>] [--session <name>] [--yes] [--json]
```

## Arguments and options

| Name | Type / values | Default | What it does |
| --- | --- | --- | --- |
| `<pane>` | a pane id such as `w3:p1N` | required | The agent to type into. Terminals are refused, as in `ed agents send` |
| `<key>...` | see below | none | Keys to press, in order |
| `--text <text>` | one line without control characters | unset | Text to type before the keys. Write `--text=-x` when it starts with a dash |
| `--machine <name>` | machine name, alias, UUID, unique prefix, or `local` | all hosts | Only this Mac, or only one SSH machine |
| `--session <name>` | Herdr session name | any | Narrow a pane id to one session |
| `--yes` | flag | off | Send after the preview |
| `--json` | flag | off | Emit the plan as JSON |

The keys are `enter`, `escape`, `tab`, `shift+tab`, `up`, `down`, `left`,
`right`, `ctrl+c`, `ctrl+d`, `backspace`, `pageup` and `pagedown`. Any other name
is refused before anything is sent. Pass at least one key or `--text`.

## Why it needs `--yes`

`ed agents send` is refused while an agent waits on an approval or a question.
`ed agents keys` is not, because answering is what it is for. A key can approve
a request, and `ctrl+c` or `ctrl+d` can stop the agent.

This command works from the command line and a paired iPhone, not through MCP.
Edith's MCP server does not list it and refuses a call to it.

## Examples

```
ed agents keys w3:p1N down enter --yes
ed agents keys w3:p1N --text "yes, go on" --yes
ed agents keys w3:p1N ctrl+c
```

## `--json` shape

```json
{
  "action": "send keys",
  "applied": true,
  "changed": true,
  "id": "local|default|w1:p2",
  "keys": ["down", "enter"],
  "machineName": "This Mac",
  "pane": "w1:p2",
  "session": "default",
  "targets": ["Refactor the parser"],
  "text": null
}
```

`applied` is false for a preview. True means Herdr sent the keys, not that the
agent acted on them. If Herdr fails partway through a long list, the keys before
the failure were already sent.

## Exit codes

| Code | When |
| --- | --- |
| 0 | The keys were sent, or the plan was printed |
| 1 | Herdr returned an error |
| 2 | An unknown key, nothing to send, text with a line break or control character, or a terminal pane |
| 3 | No such pane, more than one match, or `--machine` named no configured machine |

## Where to go next

- [`ed agents read`](./read.md), see what the pane shows
- [`ed agents send`](./send.md), send a message and press Return
- [`ed agents`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
