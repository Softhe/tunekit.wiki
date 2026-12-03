Find your symptom, try one change, and test it before you try the next. Each step says how to undo it.

## 1. Check what TuneKit sees

- [[Overview]] shows a red **Problem code** badge when Device Manager reports the GPU as not working. Fix that first, usually by reinstalling the driver. See [step 4](#4-graphics-problems-that-keep-coming-back).
- A row marked **unreadable** means TuneKit couldn't read the value. Another program may hold the key, or security software may block access.
- Before you change anything on Interrupts, CPU scheduling, Process priorities or Compatibility, use **Export** on that page.

## 2. Find your symptom

Try the first fix in the row. If it doesn't help, undo it before you try the next one.

| Symptom | Try | Undo |
|---|---|---|
| Flicker, brief black screens, stutter on alt-tab | [Disable multi-plane overlay (MPO)](Graphics-fixes#disable-multi-plane-overlay-mpo). If it doesn't help, [Disable hardware overlays entirely](Graphics-fixes#disable-hardware-overlays-entirely). | Turn the fix off and restart. |
| 60 FPS cap or frame drops while an overlay shows | [Remove overlay minimum FPS](Graphics-fixes#remove-overlay-minimum-fps) | Turn the fix off and restart. |
| Frame drops while OBS or a capture tool runs | [Disable hardware-accelerated GPU scheduling](Graphics-fixes#disable-hardware-accelerated-gpu-scheduling) | Turn the fix off and restart. TuneKit restores your previous HAGS setting. |
| Windowed or borderless DX11 game stutters or tears | [Disable optimizations for windowed games](Graphics-fixes#disable-optimizations-for-windowed-games) | Turn the fix off and start the game again. |
| Uneven frame times in fullscreen | [Force fullscreen direct flip](Graphics-fixes#force-fullscreen-direct-flip) | Turn the fix off and start the game again. |
| AMD: black screen after sleep, or a monitor doesn't wake | Turn [ULPS](AMD-driver#ultra-low-power-state-ulps) off. Not on RX 9000 series. | Turn ULPS back on and restart. |
| AMD: stutter after a driver update | Set [Shader cache mode](AMD-driver#shader-cache-mode) to **Always on** | Choose **AMD optimized** and restart. |
| AMD: one DX9 or DX11 game crashes or renders wrong | Another [Direct3D driver selection](AMD-driver#direct3d-driver-selection) | Choose the combination you wrote down. |
| Audio crackle, dropouts or audio-related blue screens | Export on [[Interrupts]], then turn MSI on for the HD Audio controller, if the text under its name lists MSI | Run the export, or set MSI back to **Off**, and restart. |
| Hitches in games when memory is nearly full | Purge the standby list on [[Memory]], or bind the hotkey | Nothing to undo. Windows rebuilds the cache. |
| USB mouse, headset or controller drops out | Turn off USB selective suspend on [[Power plans]] | Set it back to **Enabled**. |
| "Display driver stopped responding and has recovered" | Work through [step 4](#4-graphics-problems-that-keep-coming-back) first. | |

Restart Windows after each change that has a **restart** badge.

## 3. Undo a change

- **Graphics fixes.** Turn the fix off and restart. TuneKit writes back the value from before you turned it on.
- **GPU timeout detection level.** Choose **Windows default**.
- **AMD driver.** Each setting is undone differently. See [Undoing a change](AMD-driver#undoing-a-change).
- **Interrupts and CPU scheduling.** Run the export you made before the change, then restart.
- **Process priorities and Compatibility.** Run the export, then use **Remove** on any program you added after the export. The export doesn't remove those.
- **Windows doesn't boot** after an Interrupts or CPU scheduling change. Start in Safe Mode and run the export, or use a restore point.

## 4. Graphics problems that keep coming back

If GPU crashes, driver resets or flicker continue after step 2:

1. Remove any GPU or CPU overclock or undervolt.
2. Remove the graphics driver with [Display Driver Uninstaller](https://www.wagnardsoft.com/) in Safe Mode.
3. Install the current graphics driver. On NVIDIA, **Get latest NVIDIA drivers** on [[Overview]] opens NVCleanstall, which installs the driver without the extra components.
4. Install the current chipset driver from the motherboard maker. Update the BIOS if the maker lists fixes for your problem.
5. Set [GPU timeout detection level](Graphics-fixes#gpu-timeout-detection-level) to **Windows default**.

If driver resets still happen after a clean install, [Extend GPU timeout (TDR delay)](Graphics-fixes#extend-gpu-timeout-tdr-delay) can show whether the GPU work is slow rather than hung. Microsoft intends this value for testing, so turn it off again if it doesn't stop the resets.

## 5. Report a problem

[Open an issue](https://github.com/Softhe/tunekit/issues) with your GPU, driver version, Windows version and the exact error text. If TuneKit crashed, attach `%LOCALAPPDATA%\TuneKit\crash.log`.
