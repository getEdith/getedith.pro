# `ed http import`

[`ed http`](./README.md)

[The `ed` command line](../README.md)

```bash
ed http import PATH... [--json]
ed http import FILE [--collection NAME] [--name NAME] [--json]
```

Reads files or folders and saves what they hold as collections and environments. The format is found from the contents:

| From | What to pass |
| --- | --- |
| Postman | A v2.0 or v2.1 collection, an environment, globals, or the zip of a full data export |
| Insomnia | A v4 JSON or v5 YAML export |
| Bruno | The collection folder, or an exported YAML file |
| OpenAPI and Swagger | A JSON or YAML document |
| Browser recordings | A HAR file |
| curl | A text file with one curl command |

Folders, auth, variables, headers and bodies are kept. Scripts are left out. Paths of files to upload are never taken from an import, so those are listed to choose again. JSON output reports `action`, `collections` (`id`, `name`, `requests`, `folders`), `environments` and `notes`, which lists everything left out.

A curl command goes into the collection named by `--collection`, which is created when missing, or into `Imported`, and can be named with `--name`. With either option, JSON output reports `action` and the saved `request`.

A path that cannot be read exits with a not found error, and a file in another format exits with a usage error. Nothing is sent.
