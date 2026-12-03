Hardware-accelerated GPU scheduling (HAGS) moves the job of ordering GPU work from a Windows driver running on the CPU to a scheduler on the GPU. Windows 10 2004 added it, and Windows 11 turns it on by default when the driver supports it.

## What TuneKit changes

| Key | Value | On | Off |
|---|---|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers` | `HwSchMode` (DWORD) | `1` (HAGS off) | The value that was there before |

`HwSchMode=1` turns HAGS off and `2` turns it on. Turning the TuneKit fix off restores the previous value, so HAGS goes back to the state it was in. This is the same switch as **Hardware-accelerated GPU scheduling** in **Settings > System > Display > Graphics**. Restart Windows to apply it.

TuneKit greys the row out when the GPU driver doesn't support HAGS.

## Try it when

- Frame rate drops or frame times get uneven while an overlay, OBS or another capture tool is running.
- Games stutter in a way that stops when you turn HAGS off in Windows Settings.

## What you give up

NVIDIA DLSS Frame Generation needs HAGS. With HAGS off, the game greys out the Frame Generation option.

Results depend on the GPU, driver and game. Test the same scene before and after.
