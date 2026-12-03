This page reads the active display paths from Windows. It changes nothing.

## Display card

| Field | What it shows |
|---|---|
| Name and badges | The monitor name, the connection type (HDMI, DisplayPort, internal and so on) and the Windows display name, such as `DISPLAY1` |
| Resolution | The current desktop resolution |
| Refresh rate | The exact rate, such as `143.981 Hz`. "Not reported by driver" means the driver didn't give one. |
| Horizontal frequency, pixel clock | The signal timing the GPU sends to the monitor |
| Pixel format | Color depth of the desktop |
| Rotation, scaling | How Windows rotates and scales the image for this output |

The line at the bottom is the monitor's device path.

## Multi-plane overlay

How many overlay planes the driver says it supports on this output. It shows what the driver offers, not whether Windows uses a plane right now.

| Status | Meaning |
|---|---|
| MPO available on this output | The driver offers more than one plane. If you have flicker or stutter, see [Disable multi-plane overlay (MPO)](Graphics-fixes#disable-multi-plane-overlay-mpo). |
| No overlay planes (MPO off or unsupported) | The driver offers one plane only |

**Planes (RGB / YUV)** splits the count by plane type. YUV planes carry video. **Stretch / shrink** shows how far a plane can be scaled. The badges list the plane features the driver reports.

This page can't confirm that disabling MPO worked. The MPO fix stops DWM from using extra planes, and the driver may still report them. To check the fix, look for **Applied** on [[Overview]], restart, and repeat what caused the problem.
