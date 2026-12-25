# `ed windows allow`

[`ed windows`](./README.md)

[The `ed` command line](../README.md)

```bash
ed windows allow BUNDLE_ID [--json]
```

Asks macOS for permission to read the tab addresses of a running Safari or Chromium browser, such as `com.apple.Safari` or `com.google.Chrome`, so tabs can be found by address. macOS shows its own Automation prompt once; nothing asks on its own. Tabs are still listed by title without it. JSON output reports `bundleID` and `access`, which is `allowed`, `denied`, `needsConsent` or `unavailable`.
