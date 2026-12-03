Settings stored in the AMD graphics driver's own registry keys. TuneKit shows this page only when it finds an AMD GPU.

The driver keeps a profile for each installed AMD adapter under `HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\000N`. TuneKit changes every profile at once.

A driver update or clean install resets these settings. Check this page again after you update the driver.

TuneKit's AMD page hasn't been tested on AMD hardware yet. If something on it behaves differently from this page, please [open an issue](https://github.com/Softhe/tunekit/issues).

## Undoing a change

| Setting | How to undo it |
|---|---|
| ULPS | Turn the switch back to where it was. ULPS is on by default, so if you turned it off, turn it on again. Restart. |
| Shader cache mode | Choose **AMD optimized**, the driver default, or the mode you had before. Restart. |
| Direct3D driver selection | Choose the combination you wrote down before you changed it. On GCN cards, that is **Regular DX9 + Regular DX11**. |
| Legacy RadeonSettings.exe | Rename `RadeonSettings.exe.bak` back to `RadeonSettings.exe`. |

A clean driver install also resets all of them.

## Legacy RadeonSettings.exe

An old `RadeonSettings.exe` from a driver before Adrenalin can sit next to `RadeonSoftware.exe`. It overwrites the driver's registry values, including the settings on this page. When TuneKit finds one, it shows a notice and a **Disable legacy RadeonSettings.exe** button. The button closes the old program and renames it to `RadeonSettings.exe.bak`. Rename it back to undo this.

## Power

### Ultra Low Power State (ULPS)

| | |
|---|---|
| Registry | `EnableUlps` in each driver profile, plus the `EnableUlps_NA` copy the driver uses to restore it |
| Applies | After a restart |

ULPS lets an idle AMD GPU power down almost completely. Turning it off can help an older Radeon card when:

- The screen stays black when Windows wakes from sleep or turns the monitor back on.
- A second monitor doesn't come back after it sleeps.
- The driver crashes when the GPU goes from idle to load.

With ULPS off, the idle GPU uses more power and runs warmer.

Turning ULPS off on RDNA4 cards (Radeon RX 9000 series and Radeon AI PRO R9700) causes instability and crashes. TuneKit detects these cards and keeps ULPS on.

**not supported by driver** means no profile has an `EnableUlps` value, so there is nothing to change.

## Shader cache

### Shader cache mode

| | |
|---|---|
| Registry | `ShaderCache` in the `UMD` subkey of each driver profile |
| Applies | After a restart |

The driver stores compiled shaders on disk so games don't compile them again each time they start. This is the same setting as **Shader Cache** in AMD Software.

| Choice | Value | What the driver does |
|---|---|---|
| AMD optimized | `1`, or no value | Decides per game. This is the driver default. |
| Always on | `2` | Caches shaders for every game. |
| Off | `0` | Caches nothing, so games compile shaders on every start. |

- When a game stutters or has uneven frame times after a driver update, try **Always on**.
- To clear a cache you think is corrupt, choose **Off**, restart, start the game once, then choose **Always on** or **AMD optimized** again.
- Don't leave it on **Off**. Loading takes longer and stutter gets worse.

TuneKit keeps the value in the format the driver uses, binary or text. If it can't write every profile, it tries to put back the ones it already changed, and the error says whether that worked. "nothing was changed" means every profile has its old value. "some profiles could not be set back and may differ" means the profiles now have different modes. Choose a mode again, or reinstall the driver.

**unrecognised value** means another tool wrote something TuneKit doesn't know. Choosing a mode replaces it.

## Direct3D driver selection

AMD drivers contain two DX9 drivers and two DX11 drivers. The legacy drivers are `atiumd` for DX9 and `atidxx` for DX11. The Navi drivers, written for RDNA cards, are `amdxn` for DX9 and `amdxx` for DX11. The driver loads one of each, and the others stay on disk.

| Choice | DX9 | DX11 |
|---|---|---|
| Regular DX9 + Regular DX11 | legacy | legacy |
| Regular DX9 + Navi DX11 | legacy | Navi |
| Navi DX9 + Regular DX11 | Navi | legacy |
| Navi DX9 + Navi DX11 | Navi | Navi |

**Current** shows the active combination. A card marked **Files missing** can't be chosen, because the installed driver lacks one of its files.

When you pick a combination, TuneKit rewrites the 64-bit and 32-bit driver file lists in each profile, then restarts the AMD adapter. The screen goes black for a few seconds, so save your work first. Windows doesn't need to restart. If TuneKit can't find the adapter, it asks you to restart Windows instead.

### Which combination to use

- Write down the current combination before you change it.
- On RDNA cards (RX 5000 series and newer), switching can fix crashes, rendering errors or low performance in a particular DX9 or DX11 game. Try one combination at a time with that game.
- On older GCN cards, such as the RX 400 and 500 series, Vega, and APUs before Ryzen 6000, stay on **Regular DX9 + Regular DX11**.

[NzDXSwitch](https://nimez-dxswitch.pages.dev/NzDXSwitch) documents the registry values involved.
