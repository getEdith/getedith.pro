# `ed attention status`

Shows whether native and browser tracking are enabled, the privacy level, events in
the last 24 hours, imported history inventory size, helper state, and active focus
session.

```
ed attention status [--json]
```

The JSON object contains the master `enabled` state, `trackingEnabled`, `browserTrackingEnabled`,
`privacyLevel`, `windowTitlesEnabled`,
`phoneTrackingEnabled`, `phone`, `eventsLast24Hours`, `historySites`,
`helperRunning`, `backup`, `restore`, and `focus`. The focus value is `null` when no
session is active. `backup` has `available`, `lastBackupAt`, `uploading`, `problem` and
`gap`. The gap is `null` unless files of the backup are still missing on this Mac. It has a
`message`, `partlyRestored` says whether the rest was already restored, and `arrived`
counts the missing files that are here since then. `restore` is `null` until a restore starts, then it has `running`, `days`,
`allDays` and a `message`.
`phone.state` is `off`, `needsAccess` (Full Disk Access is missing), `notSharing` (no
iPhone or iPad usage arrived in the last three days), `unsupported` or `active`, and
`phone.lastUsedAt` is the end of the latest session received.

## Where to go next

- [CLI index](../README.md)
- [`ed attention doctor`](./doctor.md)
