Multi-plane overlay (MPO) lets the GPU scan a window, a video or a game straight to the screen as its own layer, so the Desktop Window Manager (DWM) doesn't have to copy it into the desktop image first. When the driver handles it well, this saves power. On many NVIDIA and AMD cards it is the cause of flicker, black screens and stutter.

## What TuneKit changes

| Key | Value | On | Off |
|---|---|---|---|
| `HKLM\SOFTWARE\Microsoft\Windows\DWM` | `OverlayTestMode` (DWORD) | `5` | The value that was there before, usually none |

`OverlayTestMode=5` tells DWM not to use more than one plane. Restart Windows to apply it.

## Try it when

- The screen flickers or goes black for a moment, often in a browser, Discord or a video player.
- Games stutter when you alt-tab, or when a second monitor plays video.
- The driver hangs or resets while a hardware-accelerated browser is open, or while you stream or record.

These problems are most often reported on NVIDIA GTX 16, RTX 20, 30, 40 and 50 series cards and on AMD RX 5000, 6000, 7000 and 9000 series cards.

## What you give up

Without MPO, DWM composites every frame itself. Video playback and windowed games use a little more GPU time and power. On a laptop, battery life during video playback can drop.

## Check that it worked

1. Press `Win + R`, type `dxdiag` and press Enter.
2. Click **Save All Information** and open the text file.
3. Search for `MPO`. With MPO off, `MPO MaxPlanes` shows `1` or MPO shows as not supported.

The Displays page in TuneKit also shows the overlay plane support of each display.

## Related

- [[Disable hardware overlays]] goes further and turns off every hardware overlay.
- Microsoft: [Multiplane overlay support](https://learn.microsoft.com/windows-hardware/drivers/display/multiplane-overlay-support)
