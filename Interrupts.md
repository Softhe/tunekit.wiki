This page shows the interrupt settings of every PCI device and lets you change them. The settings live in each device's registry key under `Device Parameters\Interrupt Management`, and apply after a restart.

**A wrong setting here can stop Windows from booting.** Use **Export** in the page header to save a `.reg` or `.bat` backup before you change anything. If Windows doesn't start, boot into Safe Mode and run the backup.

## Finding a device

Type in the filter box to match a device name, driver service or hardware ID. The buttons next to it narrow the list.

| Button | Shows |
|---|---|
| All | Every PCI device |
| MSI capable | Devices that support message-signaled interrupts |
| Graphics | Display adapters from AMD, NVIDIA and Intel |
| HD Audio | High Definition Audio controllers (`HDAudBus`) |

Under each device name, TuneKit shows the driver service and the interrupt types the device supports. In a narrow window the table shows a summary per device, and **Edit…** opens its settings in a dialog.

TuneKit saves each change as you make it.

## Settings

### MSI

Message-signaled interrupts (MSI) let a device signal the CPU by writing to memory, instead of through a shared interrupt line. Devices on a shared line wait for each other, and that adds latency.

| | |
|---|---|
| Registry | `MessageSignaledInterruptProperties\MSISupported`: `1` on, `0` off |

TuneKit hides **On** only for devices that Windows reports as supporting line-based interrupts alone. When Windows reports nothing about a device's interrupt support, TuneKit still offers **On**, so an available **On** doesn't prove the device supports MSI. The text under the device name shows what Windows reported, such as `Line, MSI`. A dash means Windows reported nothing. If a line-based-only device already has MSI on, the row shows **On (unsupported)** so you can turn it off.

Turning on MSI for an HD Audio controller is a common fix for audio crackle, latency spikes and audio-related blue screens. Export first, and turn it on only when the text under the device name lists MSI.

### Message limit

| | |
|---|---|
| Registry | `MessageSignaledInterruptProperties\MessageNumberLimit` |

The number of interrupt messages the device may use. Tick the box to set a limit, and untick it to let the driver decide. Devices with plain MSI accept 1, 2, 4, 8 or 16. Devices with MSI-X accept any number up to the maximum shown after the slash. A maximum shown in orange means the stored limit isn't valid for the device. TuneKit leaves it alone unless you edit it.

### Priority

| | |
|---|---|
| Registry | `Affinity Policy\DevicePriority`: Undefined `0`, Low `1`, Normal `2`, High `3` |

The priority Windows gives this device's interrupts. Raising one device has an effect only when interrupts compete for the same CPU.

### Policy

| | |
|---|---|
| Registry | `Affinity Policy\DevicePolicy` |

Which CPUs may handle the device's interrupts.

| Choice | Value | CPUs used |
|---|---|---|
| Machine default | `0` | Windows decides |
| All close processors | `1` | CPUs close to the device, on NUMA systems |
| One close processor | `2` | One CPU close to the device |
| All processors in machine | `3` | Any CPU |
| Specified processors | `4` | The CPUs in **Affinity** |
| Spread messages across all processors | `5` | Each message to a different CPU |
| All processors in machine when steered | `6` | Any CPU, chosen by interrupt steering |

### Affinity

| | |
|---|---|
| Registry | `Affinity Policy\AssignmentSetOverride` |

The CPUs used when **Policy** is **Specified processors**. With any other policy, Windows ignores this mask. Click the button in the row, pick CPUs, and click **Apply**. **Cancel** changes nothing.

A common use is to move the GPU's or network adapter's interrupts off CPU 0, which handles many other interrupts by default.

## Export

**Export** saves every device's MSI, message limit, priority, policy and affinity values. Running the file writes those values back, and deletes the values that weren't set at export time.

If a device's `Affinity Policy` or `MessageSignaledInterruptProperties` key didn't exist at export time, running the file deletes the whole key. Any values a driver or another tool added to that key since then are deleted with it.
