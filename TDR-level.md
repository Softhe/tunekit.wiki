`TdrLevel` decides what Windows does when the GPU stops responding for longer than the [[TDR delay]].

## What TuneKit changes

`HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers\TdrLevel` (DWORD). Restart Windows to apply it.

| Choice in TuneKit | Stored value | What Windows does |
|---|---|---|
| Windows default | No value | Same as 3 |
| Off | `0` | Never checks for a hung GPU. A real hang freezes the screen until you restart. |
| Bugcheck on timeout | `1` | Stops with a blue screen. Useful only to collect a crash dump. |
| Recover to VGA | `2` | Not implemented by Windows. |
| Recover (driver default) | `3` | Resets the driver and keeps running. |

## When to change it

Leave it on **Windows default**. Change it only when you are diagnosing TDR crashes and need a crash dump, and set it back afterwards.

If the row shows a value that isn't on this list, or **Off**, a tool or guide set it earlier. Choose **Windows default** to remove it.

Microsoft: [TDR registry keys](https://learn.microsoft.com/windows-hardware/drivers/display/tdr-registry-keys)
