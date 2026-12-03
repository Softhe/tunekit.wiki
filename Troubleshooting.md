Start at the top and test after each step, so you know which change helped.

## 1. Start from a clean driver

1. Update the motherboard BIOS and the chipset driver from the motherboard maker.
2. Remove the old graphics driver with [Display Driver Uninstaller](https://www.wagnardsoft.com/) in Safe Mode.
3. Install the current graphics driver. On NVIDIA, **Get latest NVIDIA drivers** on [[Overview]] opens NVCleanstall, which installs the driver without the extra components.
4. Remove any GPU or CPU overclock or undervolt while you test.

## 2. Find your symptom

| Symptom | Try, in this order |
|---|---|
| Flicker, brief black screens, stutter on alt-tab | [Disable multi-plane overlay (MPO)](Graphics-fixes#disable-multi-plane-overlay-mpo), then [Disable hardware overlays entirely](Graphics-fixes#disable-hardware-overlays-entirely) |
| "Display driver stopped responding and has recovered" | [Extend GPU timeout (TDR delay)](Graphics-fixes#extend-gpu-timeout-tdr-delay), and set [GPU timeout detection level](Graphics-fixes#gpu-timeout-detection-level) to Windows default |
| 60 FPS cap or frame drops while an overlay shows | [Remove overlay minimum FPS](Graphics-fixes#remove-overlay-minimum-fps) |
| Frame drops while OBS or a capture tool runs | [Disable hardware-accelerated GPU scheduling](Graphics-fixes#disable-hardware-accelerated-gpu-scheduling) |
| Windowed or borderless DX11 game stutters or tears | [Disable optimizations for windowed games](Graphics-fixes#disable-optimizations-for-windowed-games) |
| Uneven frame times in fullscreen | [Force fullscreen direct flip](Graphics-fixes#force-fullscreen-direct-flip) |
| AMD: black screen after sleep, or a monitor doesn't wake | [Ultra Low Power State (ULPS)](AMD-driver#ultra-low-power-state-ulps) off, except on RX 9000 series |
| AMD: stutter after a driver update | [Shader cache mode](AMD-driver#shader-cache-mode) set to Always on |
| AMD: one DX9 or DX11 game crashes or renders wrong | [Direct3D driver selection](AMD-driver#direct3d-driver-selection) |
| Audio crackle, dropouts or audio-related blue screens | MSI on for the HD Audio controller, on [[Interrupts]] |
| Hitches in games when memory is nearly full | Purge the standby list on [[Memory]], or bind the hotkey |
| USB mouse, headset or controller drops out | USB selective suspend off, on [[Power plans]] |

Restart Windows after each change that has a **restart** badge.

## 3. Check what TuneKit sees

- [[Overview]] shows a red **Problem code** badge when Device Manager reports the GPU as not working. Fix that first, usually by reinstalling the driver.
- [[Displays]] shows whether the driver still offers overlay planes after you disabled MPO.
- A row marked **unreadable** means TuneKit couldn't read the value. Another program may hold the key, or security software may block access.

## 4. Undo a change

- Graphics fixes and AMD settings: turn the setting off, or choose its default, then restart.
- Interrupts, CPU scheduling, process priorities and compatibility: run the `.reg` or `.bat` export you made before the change.
- If Windows doesn't boot after an interrupt or CPU scheduling change, start in Safe Mode and run the export, or use a restore point.

## 5. Report a problem

[Open an issue](https://github.com/Softhe/tunekit/issues) with your GPU, driver version, Windows version and the exact error text. If TuneKit crashed, attach `%LOCALAPPDATA%\TuneKit\crash.log`.
