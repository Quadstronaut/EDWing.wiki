# Installer Scripts

`installer_scripts/` contains standalone PowerShell scripts to download and install each companion app. They are **not** called by `Get-Wing.ps1` — run them manually when you need to install or update a tool.

Edit the user-config variables at the top of each script (paths, pre-release preference) before running.

## rfvgyhn_min-ed-launcher.ps1

Downloads the latest MinEdLauncher `win-x64.zip` release from [rfvgyhn/min-ed-launcher](https://github.com/rfvgyhn/min-ed-launcher) and installs it.

Configure at the top:

| Variable | Purpose |
|---|---|
| `$elitePath` | Path to your Elite Dangerous game folder |
| `$pathExtract` | Where to extract MinEdLauncher (any folder on your machine) |
| `$preRelease` | `$true` to install the latest pre-release instead of stable |

After extraction it copies `MinEdLauncher.exe` **from the Elite game folder** (`$elitePath`) **into the extraction folder** (`$pathExtract`), overwriting any existing file there.

## edcd_edmarketconnector.ps1

Downloads and silently installs the latest ED Market Connector release from [EDCD/EDMarketConnector](https://github.com/EDCD/EDMarketConnector).

Downloads the signed installer by default (index `[0]` in the assets list). Set `$preRelease = $true` to target the latest pre-release.

## edeb.ps1

Downloads the latest EDEB (Elite Dangerous Exploration Buddy) MSI from [panostrede.de](https://www.panostrede.de/EDEB/) by scraping the download link from the project page, then installs it to `$DestinationPath`.

Edit `$DestinationPath` to your preferred install location before running.

## razzafrag_edcopilot-installer.ps1

Downloads the latest ED CoPilot installer MSI from [Razzafrag/EDCoPilot-Installer](https://github.com/Razzafrag/EDCoPilot-Installer).

> **Known issue:** The silent MSI install invocation (`msiexec /i ... TARGETDIR=...`) does not work correctly as written. The download succeeds; the install step requires manual intervention. This is noted in the script source.
