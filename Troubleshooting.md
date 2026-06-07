# Troubleshooting

## Get-Wing.ps1 exits immediately with "Missing required executables"

The script validates paths before launching. Check the error output — it lists which paths were not found. Fix the corresponding variables in `wing.conf.ps1`:

- Sandboxie: `$sandboxieStart` must point to `Start.exe` in your Sandboxie-Plus installation
- MinEdLauncher: `$minEDLauncher` must point to `MinEdLauncher.exe` in the Elite game folder
- EDMC: `$edmc_path` — only checked if `launchEDMC = $true`

## "Add-Type: Cannot add type. The type name ... already exists."

A Win32 type definition was loaded twice in the same PowerShell session. This happens if you run `Get-Wing.ps1` (or any of the clicker scripts) more than once in the same session without restarting PowerShell.

All type definitions in this repo are guarded with `[System.Management.Automation.PSTypeName]` checks, so this should not occur. If it does, start a new PowerShell window.

## Elite windows detected but not positioned correctly

**Symptom:** Script finds the windows and reports success, but windows end up in wrong positions or are not moved.

Causes:
- The Elite renderer needs time to settle after the process window appears. The `EliteWindowSettleSeconds` config value (default: 7) adds a wait before positioning. Increase it if windows still fail to move.
- The `MaxRetries` limit (default: 3) was hit. The script logs retry counts — look for "Retry N/3" messages.
- Coordinates in `wing.conf.ps1` are wrong for your monitor layout. Verify using `Set-WindowPosition` directly or a cursor-position tool.

## Elite windows detected but window title matching fails

The script matches Elite windows by `ProcessName = "EliteDangerous64"` and `WindowTitle` containing the sandbox/commander name. If a commander name contains characters that break PowerShell `-like` matching, or if the Elite window title format changed, matching fails.

Check the window title by running:
```powershell
Get-Process EliteDangerous64 | Select-Object MainWindowTitle
```

## Credential seeding: "No backed-up credentials for ... - will need manual login"

No `.cred` backup file exists for that commander yet. This is expected on first run — log in manually in the sandbox and the credential file will be created. On subsequent runs, `Get-Wing.ps1` will back it up automatically.

If the backup exists but restore still fails, check that `$config.SandboxRoot` in `wing.conf.ps1` points to the correct Sandboxie data folder (default: `C:\Sandbox\<YourUsername>`).

## MinEdLauncher does not log in automatically

- Verify the `[Profile.AccountN]` section name matches the `/frontier AccountN` argument passed by `Get-Wing.ps1` (they are positional — Account1 for the first entry in `$cmdrNames`, Account2 for the second, etc.)
- On first run: MinEdLauncher reads the plain-text password from `min-ed-launcher.ini` and creates a `.cred` file. If login fails at this step, check the email/password in the ini
- After the first successful login: delete the plain-text password from the ini (the `.cred` file is used from then on)
- Credential seeding must be working correctly — see the section above

## Clicker scripts click in wrong locations

The click coordinates are absolute pixel positions tuned to a specific monitor layout. If your resolution or monitor count/arrangement differs, edit the X/Y arrays in `cutscene.ps1` and `continue-pg.ps1`. See [Clicker Scripts](Clicker-Scripts) for how to find the correct coordinates.

## AutoHonk: key fires but game does not respond

Verify the `--key` value matches the exact key bound to Primary Fire in Elite's controls settings. AutoHonk auto-detects the key from the `.binds` file, but if the binding changed or the auto-detect is wrong, use `--key` to override explicitly.

AutoHonk uses `keybd_event` and requires the Elite window to be in the foreground when it fires. It calls `SetForegroundWindow` on the target window; if Windows focus-assist or another window refuses to yield, the key event may be dropped. No fix is implemented for this case — it is an OS-level constraint.

## Sandboxie: Elite launches but journal files are not found by AutoHonk

Check which journal path Sandboxie is actually using for that box. Run AutoHonk with `--verbose` and look for the "Tailing ..." log line — if it shows the default (non-sandbox) path, neither candidate Sandboxie path was found. The two paths checked are:

- `C:\Sandbox\<User>\<BoxName>\user\current\Saved Games\Frontier Developments\Elite Dangerous`
- `C:\Sandbox\<User>\<BoxName>\drive\C\Users\<User>\Saved Games\Frontier Developments\Elite Dangerous`

If your Sandboxie data root is elsewhere, `autohonk.py` will need to be edited to add the correct candidate path.
