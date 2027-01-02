# `ed http`

`ed http` is the command-line surface for the Parley page under Developer. It lists the saved collections, sends one request or a whole collection, prints a request as a curl command and imports collections from other API clients.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed http ls`](./ls.md) | Lists collections, their requests and the environments. |
| [`ed http send`](./send.md) | Sends one saved request and prints the response. |
| [`ed http run`](./run.md) | Sends every request in a collection or folder and checks its tests. |
| [`ed http curl`](./curl.md) | Prints a saved request as a curl command without sending it. |
| [`ed http import`](./import.md) | Imports from Postman, Insomnia, Bruno, OpenAPI, HAR or curl. |
| [`ed http library`](./library.md) | Prints collections, environments and history as JSON. |
| [`ed http edit`](./edit.md) | Creates or changes one saved item, given as JSON. |
| [`ed http forget`](./forget.md) | Deletes a collection, a request, an environment or the history. |
| [`ed http try`](./try.md) | Sends a request given as JSON without saving it. |
| [`ed http check`](./check.md) | Runs a collection by id and prints its report. |

Collections and environments are JSON files in the Parley data folder. `{{variables}}` are filled from environments marked as always in use, then the collection, then the active environment or the one named by `--env`, then folders, with later ones winning. Secret variables are read from the Keychain when a request is sent and never appear in output or history. Only `send`, `run`, `try` and `check` use the network.
