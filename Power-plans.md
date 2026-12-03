This page shows every setting of a power plan, including the settings Control Panel hides, with separate values for **Plugged in** and **On battery**.

## Choosing a plan

The **Plan** list shows every plan on the system and marks the active one. Pick a plan to see and edit its settings. **Make active** switches Windows to it.

Changes to the active plan apply at once. Changes to another plan apply when you make it active.

## Settings

Settings appear in groups, such as Processor power management, as in the advanced settings in Control Panel. Type in **Search settings** to filter by name. Hover a setting for its description and GUID.

Each setting has a plugged-in and an on-battery value. Desktops use only the plugged-in value. A setting is either a list of choices or a number with a unit and range.

If some settings of a plan can't be read, an orange line says so. Hover it for the list. The rest of the plan still shows.

## Export .pow

**Export .pow** in the page header saves the selected plan as a `.pow` file. To import it on this or another PC, run:

```
powercfg /import "C:\path\plan.pow"
```

## Settings worth knowing

| Setting | Group | Effect |
|---|---|---|
| Processor performance core parking min cores | Processor power management | The share of cores Windows keeps unparked. 100% stops core parking. |
| Minimum processor state | Processor power management | The lowest CPU speed, as a percentage of maximum |
| Processor idle disable | Processor power management | Keeps CPUs out of idle states. Wake-up latency drops, but power use and heat rise a lot. |
| USB selective suspend setting | USB settings | Lets Windows power down idle USB devices. Turn it off if a mouse, headset or controller drops out. |
| Link State Power Management | PCI Express | Power saving on PCIe links. Turn it off if a GPU or NVMe drive has latency spikes. |

Change one setting at a time, and note the old value first.
