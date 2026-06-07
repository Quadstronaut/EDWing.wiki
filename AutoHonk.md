# AutoHonk

`autohonk/autohonk.py` monitors the Elite Dangerous journal files and automatically holds the Primary Fire key when the ship jumps to a new star system, releasing it when the Full System Scan completes (or after a configurable maximum duration).

## How it works

1. Watches the Elite journal folder for changes using `watchdog`
2. On `FSDJump` — waits `--delay` seconds, then starts holding the configured key
3. On `FSSDiscoveryScan` — releases the key immediately
4. On timeout (`--max-duration`) — releases regardless

The Primary Fire key is read automatically from the most recent `.binds` file in Elite's Options/Bindings folder. If it cannot be detected (or if it is not bound to a keyboard key), it defaults to `1`. Use `--key` to override.

**Foreground window requirement:** `keybd_event` only sends keystrokes to the foreground window. Before each honk, AutoHonk calls `SetForegroundWindow` to bring the correct Elite client to the front. If focus cannot be acquired (e.g. another application holds exclusive focus), the honk is **silently skipped** — no key is sent and no error is raised. If honks are inconsistently missing, confirm nothing else is stealing focus at jump time.

## Prerequisites

```powershell
pip install -r requirements.txt
```

Requires `pywin32` and `watchdog`.

## Usage

Run one instance per Elite client:

```powershell
# Sandboxed commander — resolves the virtualised journal path automatically
python autohonk/autohonk.py --sandbox CMDRYourBoxName

# Primary (unsandboxed) commander
python autohonk/autohonk.py
```

`Get-Wing.ps1` does **not** start AutoHonk automatically — launch it separately in additional terminal windows after the main launcher runs.

## CLI Reference

| Flag | Short | Default | Description |
|---|---|---|---|
| `--sandbox` | `-s` | none | Sandboxie box name. When set, AutoHonk looks for the journal under `C:\Sandbox\<User>\<BoxName>\user\current\Saved Games\...` (or the `drive/C` virtualisation path) instead of the default location |
| `--window-filter` | `-w` | same as `--sandbox` | Substring matched against the Elite window title to select which window receives the key event. Useful if `--sandbox` alone is ambiguous |
| `--delay` | | `2.0` | Seconds to wait after `FSDJump` before pressing the key |
| `--max-duration` | | `7.0` | Maximum seconds to hold the key before releasing unconditionally |
| `--key` | | auto | Override the key: a name from the built-in map (`space`, `enter`, `tab`, `numpad_add`, `numpad_subtract`, `numpad_multiply`, `numpad_divide`, `F1`–`F12`), **or any single character** (e.g. `1`, `q`) — resolved as `ord(char.upper())` |
| `--verbose` | `-v` | off | Enable debug-level logging |

## Journal folder resolution

| Condition | Journal path searched |
|---|---|
| No `--sandbox` | `%USERPROFILE%\Saved Games\Frontier Developments\Elite Dangerous` |
| `--sandbox <BoxName>` | `C:\Sandbox\<User>\<BoxName>\user\current\Saved Games\...` first; falls back to `drive/C/Users/<User>/Saved Games/...`; warns and falls back to default if neither exists |

## Key detection

AutoHonk parses the `PrimaryFire` binding from the most recent `.binds` file in:

```
%LOCALAPPDATA%\Frontier Developments\Elite Dangerous\Options\Bindings\
```

When `--sandbox` is set, it first checks the sandbox-virtualised Bindings folder; bindings are often not virtualised and the fallback to the real path covers the common case.

If the key is not bound to a keyboard device (e.g. it is on a HOTAS axis), detection returns nothing and the default `1` is used — override with `--key`.

## Troubleshooting AutoHonk

**"Journal folder not found"** — Elite has not been run at least once in this sandbox, so the Saved Games path does not exist. Launch Elite in that sandbox first.

**"Could not detect Primary Fire key; defaulting to '1'"** — Either no `.binds` file was found, or the binding is not on a keyboard device. Use `--key` to specify the correct key manually.

**"Elite window not found — skipping honk"** — The Elite window could not be located with the current `--window-filter`. Make sure Elite is running and the filter substring matches something in the window title. Use `--window-filter` explicitly if the sandbox name alone is not unique in the title.

**Key fires but nothing happens in-game** — The key sent may not match what Elite is actually listening for. Verify with `--key` and the exact key name Elite shows in its bindings UI.
