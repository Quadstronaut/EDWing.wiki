# MinEdLauncher Setup

[MinEdLauncher](https://github.com/rfvgyhn/min-ed-launcher) is a third-party Elite Dangerous launcher that supports multiple named profiles (accounts) and command-line-driven auto-login. EDWing uses it to launch one Elite client per sandbox with a distinct account.

## Placing MinEdLauncher

MinEdLauncher must be in the same directory as `EliteDangerous64.exe` (the game folder). Extract the `win-x64.zip` release to a staging folder (`$pathExtract`), then ensure `MinEdLauncher.exe` is present there.

The `installer_scripts/rfvgyhn_min-ed-launcher.ps1` script automates this: it downloads the latest release zip, extracts it to the extraction folder (`$pathExtract`), and copies `MinEdLauncher.exe` from the Elite game folder (`$elitePath`) into that extraction folder. Edit the path variables at the top before running.

> Important: EDWing uses the Sandboxie-Plus `Start.exe` to launch MinEdLauncher inside a sandbox, not the system `start` command. Make sure `$sandboxieStart` in `wing.conf.ps1` points to the correct `Start.exe` path.

## min-ed-launcher.ini

This is MinEdLauncher's configuration file. It lives in the same directory as `MinEdLauncher.exe`. EDWing calls MinEdLauncher with `/frontier AccountN` to select the profile for each sandbox, so profile names must follow the `Account1`, `Account2`, ... convention.

Template (see `example_configs/min-ed-launcher_min-ed-launcher.ini`):

```ini
[MinEdLauncher]
DefaultProfile=Account1
FrontierExe=%PATH TO edlaunch.exe%
FrontierArgs=

[Profile.Account1]
Email=your-first-account@example.com
Password=YourPasswordHere
AutoLogin=1

[Profile.Account2]
Email=your-second-account@example.com
Password=YourPasswordHere
AutoLogin=1
```

Add one `[Profile.AccountN]` block per account. The `Password` field is read on first launch to create a `.cred` file; once the `.cred` file exists it is used for auth and the plain-text password is no longer needed — remove it from the ini after first run.

## min-ed-launcher settings.json

MinEdLauncher's runtime settings (see `example_configs/min-ed-launcher_settings.json`). The key fields:

| Field | Value | Notes |
|---|---|---|
| `autoUpdate` | `true` | Let MinEdLauncher update the game |
| `checkForLauncherUpdates` | `true` | Check for MinEdLauncher updates |
| `filterOverrides` | see below | Controls which game build to launch |

The `filterOverrides` section maps product SKUs to game filters. The example config targets Odyssey (`edo`) and Horizons 4.0 (`edh4`). Leave as-is for standard installs.

`settings.json` also contains `processes` and `shutdownProcesses` arrays — these control which additional executables MinEdLauncher starts alongside the game and kills when the game exits.

## Credential files

MinEdLauncher creates a `.frontier-accountN.cred` file per profile inside the sandbox's virtualised `AppData\Local\min-ed-launcher\` folder. These files contain auth tokens and persist across sessions — but they are lost if the sandbox is deleted/wiped.

EDWing's credential seeding feature (`SeedCredentials = $true` in config) backs up `.cred` files before launch and restores them into the sandbox filesystem so tokens survive wipes. Backups are stored in `.\cred_backup\` (gitignored).

## Launch flags used by Get-Wing.ps1

`Get-Wing.ps1` starts each sandbox with:

```
Start.exe /box:<SandboxName> "<path>\MinEdLauncher.exe" /frontier Account<N> /edo /autorun /autoquit /skipInstallPrompt
```

- `/frontier Account<N>` — selects the profile
- `/edo` — targets the Odyssey build
- `/autorun` — skip the launcher UI and launch immediately
- `/autoquit` — close MinEdLauncher after the game starts
- `/skipInstallPrompt` — suppress update prompts
