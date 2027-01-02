# Launchweave operations

[CLI reference](../README.md)

Launchweave opens project presets of apps, folders, links, scripts and Edith
actions. Enable `launchweave` first.

| Command | What it does |
| --- | --- |
| `ed launchweave ls` | Lists the presets, the default apps and the last launch. Runs by default. |
| `ed launchweave show <preset>` | Shows the resources, notes and tasks of a preset. |
| `ed launchweave start <preset>` | Opens the start resources. |
| `ed launchweave finish <preset>` | Runs the finish resources after `--yes`. |
| `ed launchweave open <preset> <resource>` | Opens one resource. |
| `ed launchweave retry <preset>` | Opens what did not open in the last launch. |
| `ed launchweave cancel` | Cancels the running launch. |
| `ed launchweave save <json>` | Adds or replaces a preset. |
| `ed launchweave move <preset>` | Moves a preset up, or down with `--down`. |
| `ed launchweave defaults` | Sets the default `--terminal` and `--file-manager`. |
| `ed launchweave actions` | Lists the Edith actions a preset can run. |
| `ed launchweave delete <preset>` | Deletes a preset after `--yes`. |
| `ed launchweave choose [folder]` | Lists the folders and files to choose from. |
| `ed launchweave apps` | Lists the installed apps to choose from. |
| `ed launchweave icon <app>` | Reads the icon of an app as a small picture. |

`start`, `open` and `retry` preview until `--yes` when a resource runs code.
Scripts can also use [ed invoke](../invoke/README.md).

## Save, open and retry a preset

```sh
ed invoke launchweave launchweave.save --json '{"preset":{"id":"demo","name":"Synthetic project","resources":[{"name":"Docs","kind":"url","target":"https://example.com"},{"name":"Repository","kind":"folder","target":"/tmp/synthetic-project"}]}}'
ed invoke launchweave launchweave.launch --timeout 1800 --json '{"presetID":"demo"}'
ed invoke launchweave launchweave.retry --timeout 1800 --json '{"presetID":"demo"}'
ed invoke launchweave launchweave.read
```

Use `--timeout` for presets with delays or scripts; the default is 30 seconds.
`launchweave.cancel` from another shell stops a running launch, and the resources
that did not open stay retryable.

## Operations

| Operation | Payload | Result |
| --- | --- | --- |
| `launchweave.read` | `{}` | `library`, the last `report`, `running`, a `notice` and Crossway `linkProjects` |
| `launchweave.save` | `preset` | Snapshot; adds or replaces the preset by `id` |
| `launchweave.delete` | `presetID` | Snapshot |
| `launchweave.move` | `presetID`, `offset` (`-1` or `1`) | Snapshot |
| `launchweave.settings` | Optional `terminal` and `fileManager` bundle identifiers | Snapshot |
| `launchweave.launch` | `presetID`, optional `phase` (`start` or `finish`) or `resourceID` | Report |
| `launchweave.retry` | `presetID` of the last launch | Report with the earlier results kept |
| `launchweave.cancel` | `{}` | Snapshot |
| `launchweave.export` | `{}` | The library |
| `launchweave.import` | `library` | Snapshot; replaces the library after checking it and opens nothing |
| `launchweave.actions` | `{}` | Actions running extensions offer for action resources |

A resource has `name`, `kind` (`app`, `folder`, `file`, `url`, `terminal`, `ssh`,
`shortcut`, `script`, `action`, `quit` or `separator`), `target`, optional
`application`, `group`, `phase` (`start`, `finish` or `manual`), `delay` in
seconds, `enabled` and, for an action, `argument` (the action id; `target` is
its owner). A report lists each resource's `status`: `opened`, `duplicate`,
`failed` or `cancelled`.

## Errors

Saving checks the whole library first and changes nothing on failure: relative
paths, `file:` links, SSH hosts that start with `-`, unknown icons and delays
outside 0 to 300 seconds are refused. Archived presets and templates do not
open. Saving, importing and deleting wait while a launch runs.
