# `ed studio status`

Shows what the Studio page shows: files, video projects, recent results, workflows
and the work that is running.

```text
ed studio status [--json]
```

JSON holds `work`, `files`, `projects`, `recent` and `workflows`. An entry in `work`
has `id`, `title`, `phase` (`running`, `finished`, `failed` or `cancelled`),
`progress` from 0 to 1, `detail`, `outputs`, `report` and `failures`. Without
`--json` it prints how many there are of each.

- [`ed studio`](./README.md)
- [All command groups](../README.md)
