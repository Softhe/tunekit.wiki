Work through these steps in order. Test after each one, so you know which change fixed the problem.

## 1. Clean up drivers and firmware

1. Update the motherboard BIOS.
2. Reset CMOS, from the BIOS menu or by removing the motherboard battery for 15 to 20 seconds with the power cable unplugged. Turn XMP, EXPO or DOCP back on afterwards.
3. Run [Display Driver Uninstaller (DDU)](https://www.wagnardsoft.com/) in Safe Mode to remove the old graphics driver.
4. Install the latest chipset driver from the motherboard maker, then the latest graphics driver. For NVIDIA, [NVCleanstall](https://www.techpowerup.com/nvcleanstall/) installs the driver without the extra components. For AMD and Intel, use the button on the Overview page.

## 2. Apply the main fixes

1. On Graphics fixes, turn on [[Disable MPO]].
2. AMD cards up to the RX 7000 series: on AMD driver, turn [[ULPS]] off if you see black screens or wake problems. Never turn ULPS off on RX 9000 series cards.
3. Restart Windows.

## 3. Match the symptom

| Symptom | What to try |
|---|---|
| "Display driver stopped responding and has recovered" | [[TDR delay]], and set [[TDR level]] to Windows default |
| Frame drops while an overlay, OBS or capture tool runs | [[Hardware-accelerated GPU scheduling]] off |
| Game stuck at 60 FPS while an overlay shows | [[Overlay minimum FPS]] |
| Good average FPS but uneven frame times (AMD) | [[Shader cache]] set to Always on |
| Windowed or borderless DX11 game stutters or tears | [[Optimizations for windowed games]] off |
| Crashes or rendering errors in one DX9 or DX11 game (AMD) | [[Direct3D driver selection]] |
| Still flickering or stuttering after all of the above | [[Disable hardware overlays]], as a last resort |

## 4. Flicker on AMD with MPO already off

FreeSync can cause flicker on some monitors.

1. Turn FreeSync off in the monitor's on-screen menu.
2. In AMD Software, open **Settings > Display** and turn **AMD FreeSync** off for every display.
3. If the flicker stops, try a certified DisplayPort or HDMI 2.1 cable before you turn FreeSync back on.

## 5. Windows settings to test

Turn these off one at a time:

- Variable refresh rate, in **Settings > System > Display > Graphics**.
- Game Mode, in **Settings > Gaming > Game Mode**.
- Background recording, in **Settings > Gaming > Captures**.

## 6. Stutter at high refresh rates

With several monitors at 240 Hz or more, lower the refresh rate of every monitor to 120 or 144 Hz in **Settings > System > Display > Advanced display**. If the stutter stops, raise one monitor at a time to find the limit.

## Report a problem

If TuneKit shows an error or a wrong value, [open an issue](https://github.com/Softhe/tunekit/issues). Include your GPU, driver version, Windows version and the text of the error.
