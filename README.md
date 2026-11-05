# procwatch

> Which process, whose child, and what it was actually running.

**Status:** 🚧 In development

## Overview

Watch processes against CPU, RSS and file-descriptor thresholds and report the offender with its command line and parent, not just a PID.

## Features

- Thresholds on CPU, RSS, open file descriptors and thread count, expressed absolutely or as a percent of the process rlimit
- Reports full argv, the parent chain, the owning cgroup or systemd unit, and start time
- Sustained-breach windows (`for 5m`), so a compile spike does not wake anyone
- On trigger, captures a snapshot of `/proc/<pid>/status`, `/proc/<pid>/limits` and the top open file descriptors
- Exec hook to run a script or post an alert when a rule fires, with the offender passed as environment
- Reads procfs directly: no agent, no kernel module, no privileged access needed for your own processes

## Stack

Go + cobra, prometheus/procfs, prometheus/client_golang for optional metric export.

## Usage

```bash
procwatch --rule 'rss>2G for 5m' --rule 'fd>80% of limit' --exec /usr/local/bin/notify.sh
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [opsbox](https://github.com/moveeeax/opsbox/issues/6).
