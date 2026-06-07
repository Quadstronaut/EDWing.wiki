# Installation

## Prerequisites

All of these must be in place before running EDWing.

| Requirement | Notes |
|---|---|
| Windows | Win32 API is required for window management |
| PowerShell 5.1+ | Ships with Windows 10/11 |
| [Sandboxie-Plus](https://sandboxie-plus.com/) | Creates isolated sandbox environments for each Elite client |
| [MinEdLauncher](https://github.com/rfvgyhn/min-ed-launcher) | Third-party launcher enabling separate Elite accounts per process |
| Elite Dangerous (Steam) | Must have been launched at least once so journal folders exist |
| Python 3.x | Required for AutoHonk only |
| pywin32 and watchdog | `pip install -r requirements.txt` |

Optional companion apps (disabled by default in config):
- [ED Market Connector](https://github.com/EDCD/EDMarketConnector)
- [Elite Dangerous Exploration Buddy (EDEB)](https://www.panostrede.de/EDEB/)
- [ED CoPilot](https://github.com/Razzafrag/EDCoPilot-Installer)

## Sandboxie Setup

Create one Sandboxie sandbox box per Elite account. The box name is used throughout EDWing — it must match both the `$cmdrNames` entries in `wing.conf.ps1` and the MinEdLauncher profile names you configure.

Sandboxie-Plus is available as a standalone installer or via Scoop (`sandboxie-plus-np`). The exact path to `Start.exe` varies by installation method; set `$sandboxieStart` in `wing.conf.ps1` to the correct path for your machine.

## MinEdLauncher Setup

See the [MinEdLauncher Setup](MinEdLauncher-Setup) wiki page for full profile and credential configuration.

Quick summary:
1. Download the latest `win-x64.zip` from [rfvgyhn/min-ed-launcher releases](https://github.com/rfvgyhn/min-ed-launcher/releases) and extract it
2. Place or symlink `MinEdLauncher.exe` into your Elite Dangerous game folder (alongside `EliteDangerous64.exe`)
3. Configure `min-ed-launcher.ini` with one `[Profile.AccountN]` section per account — see `example_configs/min-ed-launcher_min-ed-launcher.ini` in the repo

The `installer_scripts/rfvgyhn_min-ed-launcher.ps1` script can automate the download and extraction step; edit the path variables at the top before running.

## Cloning and Local Config

```powershell
git clone https://github.com/Quadstronaut/EDWing.git
cd EDWing

# Create your local config from the example template
Copy-Item example_configs\wing.conf.ps1.example wing.conf.ps1
```

Edit `wing.conf.ps1` — at minimum set `$cmdrNames`, `$sandboxieStart`, and `$minEDLauncher`. See the [Configuration](Configuration) page for full details.

## Python Dependencies (AutoHonk only)

```powershell
pip install -r requirements.txt
```

This installs `pywin32` (Windows API bindings) and `watchdog` (filesystem event monitoring).
