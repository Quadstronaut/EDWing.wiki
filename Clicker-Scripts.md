# Clicker Scripts

`clicker_scripts/` contains two post-launch automation scripts and a shared mouse helper. They are called by `Get-Wing.ps1` automatically when the corresponding feature toggles are enabled.

## MouseUtil.ps1

Shared helper dot-sourced by both scripts. Provides:

| Function | Parameters | What it does |
|---|---|---|
| `Invoke-SingleClick` | `X`, `Y`, `HoldMs` (default 50) | Moves cursor to (X, Y) and sends a left button press+release |
| `Invoke-DoubleClick` | `X`, `Y`, `HoldMs` (default 50), `GapMs` (default 100) | Two single clicks with a configurable gap |
| `Invoke-ClickAction` | `X`, `Y`, `ClickType` (`Single`/`Double`), `DelayAfterMs` (default 1000) | Wrapper around the above with a post-click wait |

Uses Win32 `mouse_event` via `Add-Type`. The type definition is guarded with a `PSTypeName` check so the script can be dot-sourced multiple times without a duplicate type error.

## cutscene.ps1

Skips the intro cutscene on all four Elite clients by double-clicking the center of each window. Called by `Get-Wing.ps1` when `skipIntro = $true`.

The script contains a list of absolute pixel coordinates — one per client window. These coordinates are calculated for a specific multi-monitor layout. If your monitor arrangement or resolution differs, edit the X/Y values to match the center of each client window on your setup.

`Get-Wing.ps1` calls this script immediately after all Elite windows are detected and positioned.

## continue-pg.ps1

Navigates each client through the main menu to Private Group and launches the session. Called by `Get-Wing.ps1` when `pgEntry = $true`, 20 seconds after `cutscene.ps1` runs (to allow the menu to fully load).

The script contains a flat array of click actions executed in order. The number of clicks **varies per client window** based on the configured sequences — for example, one commander's window may skip the group-selection step and use 3 clicks (Continue → Private Group → Launch Session), while others use 4 (Continue → Private Group → Select Group → Launch Session). The sequences are defined directly in the script as hardcoded pixel coordinates and must be adjusted for your monitor layout.

## Adjusting coordinates

Both scripts use absolute screen coordinates. To find the correct values for your setup:

1. Run Elite on all clients and let them reach the state the script targets (the cutscene, or the main menu)
2. Use a tool that reports cursor position (e.g., PowerShell: `[System.Windows.Forms.Cursor]::Position`) to find the pixel coordinates of the click targets on each window
3. Update the X/Y arrays in the script

Negative X values address monitors to the left of the primary monitor (standard Windows multi-monitor coordinate space).
