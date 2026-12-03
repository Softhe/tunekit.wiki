Windows 11 sets a minimum frame rate for overlay planes. On some systems this caps games at 60 FPS, or makes them run worse, while an overlay such as Discord, Steam or the GPU vendor's overlay is on screen.

## What TuneKit changes

| Key | Value | On | Off |
|---|---|---|---|
| `HKLM\SOFTWARE\Microsoft\Windows\DWM` | `OverlayMinFPS` (DWORD) | `0` | The value that was there before, usually none |

Restart Windows to apply it. The setting needs Windows 11. TuneKit greys it out on Windows 10.

## Try it when

- A game is stuck at 60 FPS, but only while an overlay is showing.
- Frame rate drops when you open an in-game overlay and stays low after you close it.

## Notes

If you turned on [[Disable hardware overlays]], this setting does nothing and TuneKit marks it **redundant**.
