TuneKit's `?` buttons open the page for the setting next to them. Each page says what the setting changes in the registry, when to try it, and how to undo it.

## Before you change anything

- Change one setting at a time, restart if the row has a **restart** badge, and test the game or app that had the problem. If nothing improved, turn the setting back off.
- Turning a graphics fix off restores the value that was there before you turned it on. TuneKit saves that value under `Software\TuneKit\Restore` the first time you turn the fix on.
- Per-user settings apply to the account TuneKit runs as. If you answered the UAC prompt with a different administrator account, the row says so, and the change goes to that account instead of yours.
- Update the graphics driver before you try any of these. The **Get latest drivers** button on the Overview page opens the right download for your GPU.

## Graphics fixes

| Setting | Page |
|---|---|
| Disable Multi-Plane Overlay (MPO) | [[Disable MPO]] |
| Remove overlay minimum FPS | [[Overlay minimum FPS]] |
| Disable hardware overlays entirely | [[Disable hardware overlays]] |
| Disable hardware-accelerated GPU scheduling | [[Hardware-accelerated GPU scheduling]] |
| Extend GPU timeout (TDR delay) | [[TDR delay]] |
| GPU timeout detection level | [[TDR level]] |
| Force fullscreen direct flip | [[Force fullscreen direct flip]] |
| Disable optimizations for windowed games | [[Optimizations for windowed games]] |

## AMD driver

| Setting | Page |
|---|---|
| Ultra Low Power State (ULPS) | [[ULPS]] |
| Shader cache mode | [[Shader cache]] |
| Direct3D driver selection | [[Direct3D driver selection]] |

## Still having problems?

[[Troubleshooting]] lists what to try, in order, when the fixes above don't help.

## Credits

Several of these pages build on the [MPO-GPU-FIX wiki](https://github.com/RedDot-3ND7355/MPO-GPU-FIX/wiki) by RedDot-3ND7355.
