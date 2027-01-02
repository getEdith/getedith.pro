# Switchyard

[CLI reference](../README.md)

Switchyard runs local rules: a trigger, optional conditions and a sequence of steps. Rules are written on the Switchyard page; these commands show, run and pause them.

| Command | What it does |
| --- | --- |
| `ed switchyard ls` | Lists the rules and running timers. Runs by default. |
| `ed switchyard history` | Shows what recent runs did, newest first. `--limit` takes 1 to 200. |
| `ed switchyard show [<id>]` | Prints one rule in full with its revision and everything it can choose from, or an empty rule. |
| `ed switchyard save` | Adds the rule object that `show` prints, or saves changes to it with `--revision`, after `--yes`. |
| `ed switchyard try` | Checks a rule object without running its steps or saving it. |
| `ed switchyard actions`, `shortcuts` | Lists the actions and shortcuts a rule can run. |
| `ed switchyard apps`, `app-icon`, `choose` | Lists apps, one app's icon and folders for the rule form. |
| `ed switchyard run <id>` | Runs the steps of a rule after `--yes`. |
| `ed switchyard cancel <id>` | Stops a running rule before its next step. |
| `ed switchyard on <id>`, `off <id>` | Turns a rule on or off. |
| `ed switchyard pause`, `resume` | Pauses or resumes every rule. |
| `ed switchyard cancel-timer <name>` | Cancels a named timer. |
| `ed switchyard delete <id>` | Deletes a rule after `--yes`. |
| `ed switchyard clear` | Clears the run history after `--yes`. |

Every command takes `--json`. Writing, importing and exporting rules goes through [ed invoke](../invoke/README.md). Every payload is a JSON object, and rule operations take an `id` from the `configuration.rules` list in any snapshot.

```sh
ed invoke switchyard switchyard.read
ed invoke switchyard switchyard.export > rules.json
```

## Operations

| Operation | Payload | Result |
| --- | --- | --- |
| `switchyard.read` | `{}` | The snapshot: `configuration`, `history` (newest first), `running`, `timers`, `nextDue`, `issue`, `notices` |
| `switchyard.save` | `rule`, optional `expectedRule` | Adds the rule or replaces the one with the same `id`; with `expectedRule` it fails when the saved rule changed since. Returns the snapshot |
| `switchyard.enable` | `id`, `enabled` | Turns the rule on or off; returns the snapshot |
| `switchyard.delete` | `id` | Deletes the rule; returns the snapshot |
| `switchyard.pause` | `paused` | Pauses or resumes every rule; returns the snapshot |
| `switchyard.run` | `id` | Starts the rule's steps now, skipping its trigger, conditions and cooldown; returns the snapshot |
| `switchyard.cancel` | `id` | Cancels the rule's running sequence at the next step; returns the snapshot |
| `switchyard.timer.cancel` | `id` (the timer name) | Cancels a named timer; returns the snapshot |
| `switchyard.preview` | `rule` | A dry run: checks the conditions and each action without running anything. Returns the run |
| `switchyard.actions` | `{}` | `actions` (each with `owner`, `actionID`, `title`, `subtitle`, `confirms`) from every enabled extension's catalog, and `unavailable` owners that did not answer |
| `switchyard.shortcuts` | `{}` | `shortcuts`, the names from `shortcuts list` |
| `switchyard.export` | `{}` | The rules as pretty-printed JSON (`version`, `paused`, `rules`) |
| `switchyard.import` | `configuration`, optional `replace` | Adds the rules (or replaces every rule with `replace: true`), always turned off. Returns `added` and `snapshot` |
| `switchyard.history.clear` | `{}` | Clears run history unless a rule is running; returns the snapshot |
| `switchyard.dismiss` | `{}` | Clears the storage `issue`; returns the snapshot |

A rule has `id`, `name`, `enabled`, `trigger`, `conditions`, `matchAny`, `steps`, `cooldown` (seconds, 0 to 86400) and `continueOnFailure`. A `trigger` has `kind`, `value`, `seconds` (for `interval`, at least 60), `hour`, `minute` and `weekdays` (1 is Sunday; empty is every day) for `daily`. Trigger kinds are `manual`, `appLaunched`, `appActivated`, `appTerminated`, `appHidden`, `appUnhidden`, `displayConnected`, `displayDisconnected`, `displaysChanged`, `wake`, `sleep`, `screenLocked`, `screenUnlocked`, `volumeMounted`, `volumeUnmounted`, `daily`, `interval`, `timer`, `edith`, `networkChanged`, `powerChanged`, `batteryChanged`, `audioChanged`, `usbConnected`, `usbDisconnected` and `pathChanged`.

A condition has `id`, `field` (`eventValue`, `frontmostApp`, `runningApp`, `display`, `externalDisplay`, `weekday`, `time`, `edith`, `power`, `battery`, `audioOutput`, `usb`), `comparison` (`equals`, `differs`, `contains`, `exists`, `absent`, `atLeast`, `atMost`), `key` (for `edith`, as `owner.key`) and `value`.

A step has `id`, `kind` (`action`, `shortcut`, `wait`, `startTimer`, `cancelTimer`), `owner` and `actionID` for actions, `shortcut` for shortcuts, `seconds` (the wait, the timer length, or the shortcut timeout of at most 600) and `timerName`.

A run has `id`, `ruleID`, `ruleName`, `event` (`kind`, `value`, `detail`, `date`), `manual`, `started`, `finished`, `status` (`running`, `succeeded`, `failed`, `cancelled`, `skipped`, `preview`), `message` and `results`, each with `stepID`, `title`, `status` and `detail`. Dates are ISO 8601.

`actions.catalog` lists `run:<ruleID>`, `pause` and `resume` for Bifrost and Launchweave; run one with `actions.perform` and `{"actionID":"run:<id>"}`. A catalog run finishes when the rule does and fails with the failing step's detail.
