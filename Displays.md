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

How many overlay planes the driver offers on this output. Windows uses them when a window can benefit, so this shows what is possible, not what is in use right now.

| Status | Meaning |
|---|---|
| MPO available on this output | The driver offers more than one plane. If you have flicker or stutter, see [Disable multi-plane overlay (MPO)](Graphics-fixes#disable-multi-plane-overlay-mpo). |
| No overlay planes (MPO off or unsupported) | One plane only, because MPO is disabled or the driver doesn't support it |

**Planes (RGB / YUV)** splits the count by plane type. YUV planes carry video. **Stretch / shrink** shows how far a plane can be scaled. The badges list the plane features the driver reports.

Use this page to check that disabling MPO worked. After the restart, every output shows **No overlay planes**.
