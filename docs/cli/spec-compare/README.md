# Spec compare

[The `ed` command line](../README.md)

`ed spec-compare compare BASE REVISION` compares two absolute local OpenAPI file
paths. The Spec compare page offers the same comparison through file pickers.

| Command | Purpose |
| --- | --- |
| [compare](./compare.md) | Review operations and source locations as Markdown or JSON. |
| `ed spec-compare markdown BASE REVISION` | Prints the same comparison as Markdown. |
| `ed spec-compare status` | Shows whether oasdiff is installed. |
| `ed spec-compare choose [folder]` | Lists the folders, JSON and YAML files to choose from. |

Both contracts are read from local files only; nothing is uploaded.
