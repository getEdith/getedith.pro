# `ed windows search`

[`ed windows`](./README.md)

[The `ed` command line](../README.md)

```bash
ed windows search WORDS... [--limit N] [--json]
```

Searches windows and tabs together, the same ranking as typing in the switcher. Every word has to match the app name, the title or the address; exact and leading matches rank first, then matches at a word start, then letters in order. `ed windows find` is the same command. `--limit` caps the results, from 1 to 100, and defaults to 20. JSON output is an array shaped like `ed windows tabs`, with `kind` set to `window` or `tab`.
