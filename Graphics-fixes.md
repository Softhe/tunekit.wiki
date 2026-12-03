These settings change how Windows composes the desktop, schedules GPU work and handles a GPU that stops responding. They are the usual fixes for flicker, alt-tab stutter, overlay frame drops and driver resets.

Every setting on this page is off by default. Turning one off again restores the value that was there before you turned it on. See [How TuneKit changes settings](Home#how-tunekit-changes-settings).

## Desktop compositor

The Desktop Window Manager (DWM) builds the image you see from all open windows. Overlay planes let the GPU show a window, a video or a game as a separate layer on top of that image, so DWM doesn't have to copy it every frame. This saves power, but on many drivers it is also the cause of flicker and black screens.

The [[Displays]] page shows how many overlay planes each display offers.

### Disable multi-plane overlay (MPO)

| | |
|---|---|
| Registry | `HKLM\SOFTWARE\Microsoft\Windows\DWM`, `OverlayTestMode` = `5` |
| Applies | After a restart |

Limits DWM to one plane, so windows and video no longer use extra overlay planes. Try it first when you see:

- Flicker or brief black screens, often in a browser, Discord or a video player.
- Stutter when you alt-tab out of a game, or when another monitor plays video.
- Driver hangs or resets while you stream, record or use a hardware-accelerated browser.

Video playback and windowed games then use a little more GPU time, and laptops lose some battery life during video.

To check it, look for **Applied** next to this fix on [[Overview]]. After the restart, repeat what caused the flicker or stutter. The plane count on [[Displays]] comes from the driver, and it can stay above one after this fix, because the fix changes what DWM uses, not what the driver offers.

### Remove overlay minimum FPS

| | |
|---|---|
| Registry | `HKLM\SOFTWARE\Microsoft\Windows\DWM`, `OverlayMinFPS` = `0` |
| Applies | After a restart |
| Needs | Windows 11 |

Removes the minimum frame rate Windows 11 sets for overlay planes. Try it when a game is stuck at 60 FPS, or drops frames, only while an overlay such as Discord, Steam or the GPU vendor's overlay is on screen.

### Disable hardware overlays entirely

| | |
|---|---|
| Registry | `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`, `DisableOverlays` = `1` |
| Applies | After a restart |

Turns off every hardware overlay plane. Use it only when flicker or hangs continue after you disabled MPO and restarted.

Some DX12 games run worse with it, because they expect an overlay plane for their output. While it is on, the two settings above do nothing, and TuneKit marks them **redundant**.

## Driver behaviour

### Disable hardware-accelerated GPU scheduling

| | |
|---|---|
| Registry | `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`, `HwSchMode` = `1` |
| Applies | After a restart |
| Needs | A GPU driver that supports GPU scheduling |

Hardware-accelerated GPU scheduling (HAGS) lets the GPU order its own work, instead of a Windows component on the CPU. Windows 11 turns it on when the driver supports it. `HwSchMode=1` turns it off and `2` turns it on. It is the same switch as in **Settings > System > Display > Graphics**.

Try turning it off when frame rate drops or frame times get uneven while OBS, an overlay or another capture tool runs.

NVIDIA DLSS Frame Generation needs HAGS, so games grey out that option while HAGS is off.

### Extend GPU timeout (TDR delay)

| | |
|---|---|
| Registry | `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`, `TdrDelay` = `10` |
| Applies | After a restart |

The Windows GPU scheduler regularly asks the GPU to pause its current work so other work can run. If the GPU doesn't respond within `TdrDelay` seconds, Windows resets the graphics driver. This is timeout detection and recovery (TDR). The screen goes black for a moment, and Windows may report "Display driver stopped responding and has recovered". The default is 2 seconds. This fix raises it to 10.

Microsoft says to change the TDR registry values only for targeted testing or debugging. Treat this as a test, not a permanent fix. Try it only after a clean driver install and with overclocks and undervolts removed. It is mainly useful when long rendering or compute jobs get reset.

A longer delay doesn't help a GPU that is actually hung. If an overclock, an undervolt, a driver bug or a failing card causes the hang, the reset still comes, only later. If the delay doesn't stop the resets, turn the fix off again.

### GPU timeout detection level

| | |
|---|---|
| Registry | `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`, `TdrLevel` |
| Applies | After a restart |

What Windows does once it detects a GPU timeout.

| Choice | Value | Result |
|---|---|---|
| Windows default | none | Same as **Recover** |
| Off, no detection | `0` | Windows never resets the driver. A real hang freezes the screen until you restart. |
| Bugcheck on timeout | `1` | Windows stops with a blue screen and writes a crash dump. |
| Recover to VGA | `2` | Windows doesn't implement this level. |
| Recover (driver default) | `3` | Windows resets the driver and continues. |

Leave it on **Windows default** unless you need a crash dump of a timeout. If the row shows **unrecognised value**, or anything other than the default, another tool set it. Choose **Windows default** to remove it.

Microsoft documents both TDR values, and the advice to change them only for testing, in [TDR registry keys](https://learn.microsoft.com/windows-hardware/drivers/display/tdr-registry-keys).

## Games

These two settings are per user, and take effect the next time a game starts. No restart is needed.

### Force fullscreen direct flip

| | |
|---|---|
| Registry | `HKCU\System\GameConfigStore`, `GameDVR_FSEBehaviorMode` = `2` |

Windows runs most fullscreen games with fullscreen optimizations, as a borderless window that DWM shows directly when nothing covers it. This setting makes fullscreen games skip fullscreen optimizations, the same as ticking **Disable fullscreen optimizations** for every game.

Try it when a fullscreen game has uneven frame times or feels laggy. The effect depends on the game. To change one game only, use [[Compatibility]].

### Disable optimizations for windowed games

| | |
|---|---|
| Registry | `HKCU\Software\Microsoft\DirectX\UserGpuPreferences`, `SwapEffectUpgradeEnable=0` inside the `DirectXUserGlobalSettings` string |
| Needs | Windows 11 22H2 |

Windows 11 can move DX10 and DX11 games that run in a window to a faster presentation model. This is the **Optimizations for windowed games** switch in **Settings > System > Display > Graphics**. TuneKit changes only that field of the string and leaves the others as they are.

Turn the optimizations off when a windowed or borderless DX10 or DX11 game stutters, tears, or breaks with an overlay or capture tool. DX12 and Vulkan games aren't affected.

Auto HDR needs these optimizations. Turning on Auto HDR in Windows Settings turns them back on.

Microsoft describes the feature in [Optimizations for windowed games in Windows 11](https://support.microsoft.com/topic/3f006843-2c7e-4ed0-9a5e-f9389e535952).
