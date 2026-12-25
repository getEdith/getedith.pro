# `ed windows tabs`

[`ed windows`](./README.md)

[The `ed` command line](../README.md)

```bash
ed windows tabs [--app TEXT] [--json]
```

Lists the tabs of every window that has them, grouped by window in the order you used the windows. Tabs come from browsers, code editors, Finder, Terminal and other apps with a tab bar; turn on Read tabs in every app to look at the rest. Each row has the tab id, app, title, and its address when the browser has allowed it. `--app` keeps tabs of apps whose name contains the text. Ids look like `t1234.2`, the window number then the tab position. JSON output is an array of objects with the fields of `ed windows ls` plus `kind`, `tabIndex`, `url`, `activeTab` and `windowID`.
