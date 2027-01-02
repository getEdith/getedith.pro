# `ed site-audit show`

[`ed site-audit`](./README.md)

[The `ed` command line](../README.md)

```bash
ed site-audit show <id> [--json]
```

Reads one project, its latest run summary, and the saved page selection. It does not crawl. Use `ed site-audit run` for page results. JSON includes `draft.discoveredPageURLs`, `draft.selectedPageURLs`, and `draft.includePageScores`, a summary of every saved run in `runs`, the work in progress in `activity`, whether pages can be scored in `pageScoresAvailable`, and the last certificate check of an HTTPS site in `certificate.check`.
