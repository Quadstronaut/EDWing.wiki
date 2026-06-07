# Input Broadcast (Experimental — Non-Functional)

`input_broadcast.ps1` and `input_broadcast.py` are experimental scripts that attempt to relay keypresses typed in a console window to all running Elite Dangerous client windows simultaneously.

> **Status: Non-functional on current master.** These scripts are present for reference. Neither approach works reliably with Elite Dangerous. See notes below.

## What they attempt

Both scripts:
1. Find all Elite Dangerous windows by scanning running processes for `EliteDangerous64.exe` with a title containing `"Elite - Dangerous (CLIENT)"`
2. Read characters typed in the console
3. After a configurable idle timeout, send the buffered keystrokes to each found window

## input_broadcast.ps1

PowerShell implementation. Two send modes, selectable via command-line flag:

| Mode | Flag | Method | Notes |
|---|---|---|---|
| Default (focus mode) | (none) | `keybd_event` | Brings each window to the foreground, waits, then sends the key |
| Direct | `-UseDirect` | `PostMessage (WM_KEYDOWN/WM_KEYUP)` | Sends without requiring focus |

The script reads from the console using `[Console]::ReadKey()` in a loop, buffers input, and sends when `TypingTimeout` seconds have elapsed with no new keystrokes (default: 1 second).

## input_broadcast.py

Python implementation using `pywin32`. Uses `PostMessage (WM_KEYDOWN/WM_KEYUP)` exclusively (the focus-free method). Runs two threads: one for console input via `msvcrt.getch()`, one timer thread that fires the send after 2 seconds of idle input.

Uses `win32gui.EnumWindows` to find Elite windows rather than iterating `Get-Process`, which is more reliable for matching by title + process name together.

## Known limitations

Elite Dangerous does not reliably respond to synthetic `WM_KEYDOWN`/`WM_KEYUP` messages or `keybd_event` calls targeting its window. The game uses DirectInput/DirectX input paths that bypass the standard Windows message queue for game inputs. These scripts were developed and tested against the message-queue approach; they do not send inputs through the DirectInput path.

Neither script is called by `Get-Wing.ps1` or integrated into the main workflow.
