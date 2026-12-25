# `ed windows`

`ed windows` is the command-line surface for the Window Switcher page under Mac Utilities. It lists every window the switcher can reach in the order you last used them, lists and searches their tabs, and brings a window or tab to the front or closes it by id.

[The `ed` command line](../README.md)

| Command | What it does |
| --- | --- |
| [`ed windows ls`](./ls.md) | Lists windows, most recently used first. |
| [`ed windows recent`](./recent.md) | Shows the windows you used most recently. |
| [`ed windows tabs`](./tabs.md) | Lists the tabs of every window. |
| [`ed windows search`](./search.md) | Searches windows and tabs by app, title and address. |
| [`ed windows focus`](./focus.md) | Brings one window or tab to the front. |
| [`ed windows close`](./close.md) | Closes one window or tab. |
| [`ed windows allow`](./allow.md) | Lets the switcher read a browser's tab addresses. |

Window titles and focusing need Accessibility. Window order comes from app activation and window focus notifications; nothing is polled. Ids look like `w1234` for windows macOS numbers, `a<pid>-<index>` for the few it does not, and `t1234.2` for the second tab of window 1234.
