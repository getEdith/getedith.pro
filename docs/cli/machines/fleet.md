# `ed machines fleet`

Shows this Mac and every saved machine with its state, load and disks. It is
the text form of the overview on the Machines page.

```
ed machines fleet [--json]
```

It opens the shared SSH connection of every machine that is switched on, four at
a time, and reads one sample from each. A machine that does not answer never
fails the command: its row says why.

## `--json` shape

```json
[
  {
    "attention": ["Disk 93% full"],
    "canWake": true,
    "cores": 20,
    "cpuPercent": 12.4,
    "containersRunning": 4,
    "containersTotal": 6,
    "diskPercent": 93.1,
    "disks": [{ "mount": "/", "totalKB": 488378368, "usedKB": 454680260 }],
    "id": "4303DCF1-52D8-4075-AE9B-C2FD86D3821A",
    "load": 0.31,
    "local": false,
    "memoryPercent": 41.2,
    "memoryTotalKB": 65452140,
    "memoryUsedKB": 26966281,
    "name": "Devbox",
    "os": "Ubuntu 24.04.4 LTS",
    "reason": null,
    "state": "online",
    "updates": 12,
    "uptimeSeconds": 33029
  }
]
```

`state` is one of `online`, `signIn` when the user name, key or password was
refused, `asleep` when a machine with a wake address did not answer in time,
`unreachable`, and `off` for a machine that is disabled in Edith. `reason` is a
sentence for people. Every number is null while a machine is not online.
`containersRunning` and `containersTotal` are null on a machine without Docker,
and `updates`, the package updates that wait, is null when the machine does not
say in time and always for this Mac.

## Where to go next

- [`ed machines metrics`](./metrics.md) for one machine in detail
- [`ed machines`](./README.md), the rest of this group
- [All `ed` commands](../README.md)
