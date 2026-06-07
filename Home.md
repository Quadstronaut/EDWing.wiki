# EDWing

A collection of PowerShell and Python scripts for managing multiple Elite Dangerous clients on Windows using [Sandboxie-Plus](https://sandboxie-plus.com/) for isolation and [MinEdLauncher](https://github.com/rfvgyhn/min-ed-launcher) for multi-profile startup.

## What it does

- Launches multiple Elite Dangerous clients, each in its own Sandboxie sandbox
- Positions each client window at configurable coordinates across multiple monitors
- Optionally also launches companion apps (ED Market Connector, EDEB) inside their respective sandboxes
- Backs up and restores MinEdLauncher credential files across sandbox wipes
- Runs post-launch click scripts to dismiss the intro cutscene and navigate to Private Group
- Provides AutoHonk — a Python watcher that reads Elite journal files and holds the Primary Fire key after FSD jumps until the Full System Scan completes

## Pages

- [Installation](Installation) — prerequisites and setup
- [Configuration](Configuration) — `wing.conf.ps1`, feature flags, window positions
- [MinEdLauncher Setup](MinEdLauncher-Setup) — profile configuration and credential seeding
- [AutoHonk](AutoHonk) — journal-watching fire-key automation
- [Clicker Scripts](Clicker-Scripts) — cutscene skip and Private Group entry helpers
- [Installer Scripts](Installer-Scripts) — one-shot companion app downloaders
- [Input Broadcast](Input-Broadcast) — experimental keypress relay (non-functional on current master)
- [Troubleshooting](Troubleshooting)

## Get-Wing.ps1 launch sequence

`Get-Wing.ps1` runs in this order:

1. **Validate required paths** — checks that `$sandboxieStart`, `$minEDLauncher`, and (if enabled) `$edmc_path` exist on disk. Aborts immediately with an error if any are missing.
2. **Stop custom services and processes** *(optional)* — if `StopCustomServicesAndProcesses` is `$true`, kills background apps (Steam, Discord, etc.) and stops services (Syncthing, Everything, Filezilla Server).
3. **Credential seeding** — if `SeedCredentials` is `$true` (the default), backs up existing `.cred` files from each sandbox, then restores them into the sandbox filesystem before launch.
4. **Launch loop** — starts each Elite client (and optionally EDMC) via Sandboxie, then waits for windows to appear and positions them.

## Status

Active personal project. No build step, no test suite. Scripts run directly with PowerShell 5.1 and Python 3.x.

Not affiliated with or endorsed by Frontier Developments plc.
