Windows runs most "fullscreen exclusive" games as borderless windows with fullscreen optimizations, and lets DWM decide when to flip the game's frames straight to the screen. This setting asks Windows to use the direct flip path for fullscreen games instead.

## What TuneKit changes

| Key | Value | On | Off |
|---|---|---|---|
| `HKCU\System\GameConfigStore` | `GameDVR_FSEBehaviorMode` (DWORD) | `2` | The value that was there before, usually `0` |

The setting is per user. It takes effect the next time a game starts, so you don't need to restart Windows.

## Try it when

- A fullscreen game has uneven frame times or more input lag than it should.
- A game behaves better with "Disable fullscreen optimizations" ticked in its Compatibility properties, and you want the same for every game.

## Notes

- The result depends on the game. Some games feel better, and many show no difference.
- To change fullscreen optimizations for one program only, use the Compatibility page in TuneKit.
