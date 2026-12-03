Windows 11 22H2 added "Optimizations for windowed games". It moves DX10 and DX11 games that run in a window or borderless window to the flip presentation model, which lowers latency and allows Auto HDR and variable refresh rate. Some games stutter, tear or break with overlays and capture tools after the switch.

## What TuneKit changes

| Key | Value | On | Off |
|---|---|---|---|
| `HKCU\Software\Microsoft\DirectX\UserGpuPreferences` | `SwapEffectUpgradeEnable` field of the `DirectXUserGlobalSettings` string | `0` | The value that was there before |

This is the same switch as **Optimizations for windowed games** in **Settings > System > Display > Graphics**. TuneKit edits only that one field and keeps the other fields in the string. The setting is per user and takes effect the next time a game starts.

TuneKit greys the row out on Windows versions older than Windows 11 22H2.

## Try it when

A windowed or borderless DX10 or DX11 game stutters, tears, or misbehaves with an overlay or capture tool.

## Notes

- Auto HDR needs these optimizations. Turning Auto HDR on in Windows Settings turns the optimizations back on.
- DX12 and Vulkan games already use the flip model and aren't affected.

Microsoft: [Optimizations for windowed games in Windows 11](https://support.microsoft.com/topic/3f006843-2c7e-4ed0-9a5e-f9389e535952)
