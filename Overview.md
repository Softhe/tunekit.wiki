The Overview page shows every display adapter Windows reports, and whether each graphics fix is on. It changes nothing.

## Adapter cards

Each card shows one adapter.

| Field | What it shows |
|---|---|
| Name and badges | **Primary** marks the adapter TuneKit treats as the main GPU. The vendor badge and **Discrete**, **Integrated** or **Virtual** follow. A red **Problem code** badge means Device Manager reports the device as not working. |
| Driver version | For NVIDIA, the release number NVIDIA's own tools show, such as `591.74`, followed by the Windows form that Device Manager shows. |
| Dedicated memory | Video memory reserved for this GPU. Integrated GPUs show little or none. |
| PCI ID | Vendor and device ID, such as `10DE:2786`. Use it to look up the exact card. |
| Instance | The device instance path. Click it or **Copy** to copy the full path. |

## Get latest drivers

The button opens the driver download for the vendor of the primary adapter.

- NVIDIA opens [NVCleanstall](https://www.techpowerup.com/nvcleanstall/). It downloads the current NVIDIA driver and lets you leave out components such as telemetry and the NVIDIA app before it installs.
- AMD opens AMD's driver support page.
- Intel opens Intel's download center.

## Troubleshooting guide

Opens [[Troubleshooting]].

## Fix status

One line for each setting on [[Graphics fixes]].

| Badge | Meaning |
|---|---|
| Windows default | The fix is off. |
| Applied | The fix is on. |
| Applied, no effect | The fix is on, but this Windows version or driver ignores it. Hover for the reason. |
| Not supported | The fix is off and can't be turned on here. Hover for the reason. |
| Unreadable | TuneKit couldn't read the value. |

## AMD Radeon detected

This section appears only when TuneKit finds an AMD GPU. Its button opens [[AMD driver]], which is hidden from the sidebar on systems without one.
