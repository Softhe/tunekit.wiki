AMD drivers ship two user-mode drivers for DX9 and two for DX11. The legacy drivers (`atiumd` for DX9, `atidxx` for DX11) are the older ones. The Navi drivers (`amdxn` for DX9, `amdxx` for DX11) are newer and written for RDNA cards. The driver picks one of each, and the other pair stays on disk unused. Switching can fix crashes, rendering errors or poor performance in specific DX9 and DX11 games.

## What TuneKit changes

TuneKit rewrites the 64-bit and 32-bit driver file lists in each AMD driver profile so they point at the pair you choose. It offers four combinations.

| Choice | DX9 driver | DX11 driver |
|---|---|---|
| Regular DX9 + Regular DX11 | `atiumd` (legacy) | `atidxx` (legacy) |
| Regular DX9 + Navi DX11 | `atiumd` (legacy) | `amdxx` (Navi) |
| Navi DX9 + Regular DX11 | `amdxn` (Navi) | `atidxx` (legacy) |
| Navi DX9 + Navi DX11 | `amdxn` (Navi) | `amdxx` (Navi) |

A choice shows **Files missing** when the installed driver doesn't include all four files for it. TuneKit doesn't let you pick it.

After you confirm, TuneKit restarts only the AMD adapters whose profile changed. The screen goes black for a few seconds, so save your work first. No Windows restart is needed. If TuneKit can't find the adapter to restart, it asks you to restart Windows instead.

## Which one to use

- Note the current choice before you change anything, so you can go back to it.
- On RDNA cards (RX 5000 series and newer), try the combinations one at a time with the game that has the problem.
- On GCN cards (Polaris, such as the RX 400 and 500 series, Vega, and APUs older than Ryzen 6000), use **Regular DX9 + Regular DX11**. Don't pick a Navi DX9 driver on these cards.

A driver update or a clean install resets the choice.

## Sources

- [NzDXSwitch](https://nimez-dxswitch.pages.dev/NzDXSwitch) documents the driver file lists.
- [Radeon-DX-Configurator](https://github.com/cbk0313/Radeon-DX-Configurator) was the first tool to switch them.
