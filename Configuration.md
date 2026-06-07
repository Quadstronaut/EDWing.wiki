# Configuration

## wing.conf.ps1

`wing.conf.ps1` is the local configuration override file. Copy `example_configs/wing.conf.ps1.example` to the repo root as `wing.conf.ps1` and edit it. This file is gitignored and never committed.

`Get-Wing.ps1` dot-sources this file after setting its own defaults, so any variable assigned in `wing.conf.ps1` overrides the default.

### Required settings

```powershell
# One entry per Elite account/sandbox.
# Order matters: the first entry is the primary monitor; the rest go to alt monitors.
$cmdrNames = @("CMDRFirst", "CMDRSecond", "CMDRThird", "CMDRFourth")

# Path to Sandboxie-Plus Start.exe on your machine
$sandboxieStart = 'C:\Path\To\Sandboxie\Start.exe'

# Path to MinEdLauncher.exe (must be in the Elite Dangerous game folder)
$minEDLauncher  = 'C:\Path\To\Elite Dangerous\MinEdLauncher.exe'
```

### Feature toggles

Set these inside `$config` (uncomment the relevant line in the example file):

| Key | Default | What it controls |
|---|---|---|
| `launchEliteDangerous` | `$true` | Launch Elite clients via Sandboxie |
| `launchEDMC` | `$false` | Also start ED Market Connector inside each sandbox |
| `launchEDEB` | `$false` | Launch EDEB for the first commander |
| `skipIntro` | `$true` | Run `cutscene.ps1` after Elite windows appear |
| `pgEntry` | `$true` | Run `continue-pg.ps1` 20 seconds after cutscene skip |
| `SeedCredentials` | `$true` | Back up and restore MinEdLauncher `.cred` files. **Defaults to `$true` in `Get-Wing.ps1` but is not present in `wing.conf.ps1.example`** — to disable it, add `$config.SeedCredentials = $false` to your `wing.conf.ps1`. |
| `StopCustomServicesAndProcesses` | `$false` | Kill background processes before launch |

### Timing settings

All intervals are milliseconds unless noted:

| Key | Default | Purpose |
|---|---|---|
| `WindowPollInterval` | `3333` | How often to check for Elite windows while waiting |
| `ProcessWaitInterval` | `3333` | Poll interval when waiting for a specific process |
| `WindowMoveRetryInterval` | `3333` | How long to wait between positioning retry passes |
| `MaxRetries` | `3` | Maximum positioning attempts per window before giving up |
| `EliteWindowSettleSeconds` | `7` | Extra seconds to wait after Elite windows are detected before positioning (renderer settle time) |

### Companion app paths

Only needed if the corresponding feature toggle is enabled:

```powershell
$edmc_path    = 'C:\Path\To\EDMarketConnector\EDMarketConnector.exe'
$edebLauncher = 'C:\Path\To\EDEB\Elite Dangerous Exploration Buddy.exe'
```

### Window positions

The alt-monitor Elite clients are positioned at absolute pixel coordinates. Negative X values place windows to the left of the primary monitor.

The defaults in `Get-Wing.ps1` are:

| Commander slot | X | Y | Width | Height |
|---|---|---|---|---|
| Alt 1 (second in `$cmdrNames`) | -1080 | -387 | 800 | 600 |
| Alt 2 (third) | -1080 | 213 | 800 | 600 |
| Alt 3 (fourth) | -1080 | 813 | 800 | 600 |

These are tuned to a specific multi-monitor layout. To change them, add overrides in `wing.conf.ps1` — but note that `$eliteWindows` is constructed after config loads, so you need to rebuild the array after setting `$cmdrNames`:

```powershell
# Example: adjust alt-monitor positions in wing.conf.ps1
# (Run after $cmdrNames is set and $eliteDangerousCmdrs is derived)
# Rebuild happens automatically - just set $cmdrNames and the correct positions
# are applied if you override $eliteWindows in wing.conf.ps1 directly.
```

The clicker scripts (`cutscene.ps1`, `continue-pg.ps1`) use hardcoded pixel coordinates for a specific monitor layout and must be edited to match your setup if it differs. See [Clicker Scripts](Clicker-Scripts).

### Credential seeding

When `SeedCredentials` is `$true` (the default), `Get-Wing.ps1` backs up existing MinEdLauncher `.cred` files from each sandbox before launch, then restores them into the sandbox filesystem before Sandboxie starts. This preserves auth tokens across sandbox wipes.

Backups go into `$config.CredBackupDir` (default: `.\cred_backup\` relative to the script — gitignored). The sandbox root is `$config.SandboxRoot` (default: `C:\Sandbox\<YourUsername>`).

### StopCustomServicesAndProcesses

When enabled, stops a fixed list of processes (`battle.net`, `epic`, `gog`, `steam`, `discord`, `ollama`) and services (`Syncthing`, `Everything`, `Filezilla Server`) before launching Elite. Edit `Get-Wing.ps1` directly if you need a different list.
