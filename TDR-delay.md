Timeout detection and recovery (TDR) is how Windows handles a GPU that stops responding. If the GPU doesn't finish a piece of work within the TDR delay, Windows resets the driver. You see a black screen for a moment, and often the message "Display driver stopped responding and has recovered". The default delay is 2 seconds.

## What TuneKit changes

| Key | Value | On | Off |
|---|---|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers` | `TdrDelay` (DWORD) | `10` (seconds) | The value that was there before, usually none |

Restart Windows to apply it.

## Try it when

- You get "Display driver stopped responding and has recovered", or games crash with a device-removed or device-hung error.
- Rendering, compute or AI workloads get reset during long GPU jobs.

## What it doesn't fix

A longer delay only gives slow GPU work more time. If the GPU is truly hung because of an unstable overclock, a failing card or a driver bug, the reset still happens, 8 seconds later. Remove overclocks and undervolts before you rely on this.

## Related

- [[TDR level]] controls what Windows does once it detects a timeout.
- Microsoft: [TDR registry keys](https://learn.microsoft.com/windows-hardware/drivers/display/tdr-registry-keys)
