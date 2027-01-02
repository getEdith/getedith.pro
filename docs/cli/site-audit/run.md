# `ed site-audit run`

[`ed site-audit`](./README.md)

[The `ed` command line](../README.md)

```bash
ed site-audit run <id> [--run <id>] [--offset <n>] [--severity error|warning|notice] [--query <text>] [--platform facebook|x|linkedin|slack|discord] [--brief] [--json]
```

Reads one saved run. `--offset 0` is the newest and higher offsets step to older runs. `--run` selects a run id and overrides the offset. Omit `--severity` to include every issue. `--query` keeps pages whose URL or title contains the text. `--platform` picks the social card the project screen previews. JSON pages include `id`, `issues`, `scores`, and `social`. `--brief` lists each page with its title, issue counts and average score instead, which stays small for large sites; read one page with [`ed site-audit page`](./page.md).
