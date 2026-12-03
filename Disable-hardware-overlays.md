This turns off every hardware overlay plane, not only the extra planes that [[Disable MPO]] turns off. Use it as a last resort.

## What TuneKit changes

| Key | Value | On | Off |
|---|---|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers` | `DisableOverlays` (DWORD) | `1` | The value that was there before, usually none |

Restart Windows to apply it.

## Try it when

You still get flicker, stutter or driver hangs after you disabled MPO and restarted.

## What you give up

- Some DX12 games run worse or behave oddly, because they expect overlay planes for their swap chain.
- Fullscreen optimizations and independent flip can't use a hardware plane, so presentation goes through DWM more often.

While this is on, [[Disable MPO]] and [[Overlay minimum FPS]] have no effect, and TuneKit marks them **redundant**. You can leave them as they are.

Microsoft doesn't document `DisableOverlays`.
