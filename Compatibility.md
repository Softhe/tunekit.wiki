The options from a program's **Properties > Compatibility** tab, for every program on one page.

| | |
|---|---|
| Registry, current user | `HKCU\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers` |
| Registry, all users | The same path under `HKLM` |
| Applies | The next time the program starts |

Each value is named after the program's full path, and holds its options as a list of flags.

## Adding a program

Click **Choose program…** and pick the `.exe`. Tick **For all users** first to store the options for every account. TuneKit saves nothing until you turn an option on.

If TuneKit runs as a different administrator account than the one signed in, current-user entries belong to that other account. TuneKit says so above the list. Tick **For all users** to reach the signed-in user.

## Options

Open **Options** on a program's card to change them.

| Option | Flag | Effect |
|---|---|---|
| Disable fullscreen optimizations | `DISABLEDXMAXIMIZEDWINDOWEDMODE` | The game uses real fullscreen instead of a borderless window. [Force fullscreen direct flip](Graphics-fixes#force-fullscreen-direct-flip) does this for every game. |
| Run as administrator | `RUNASADMIN` | The program always asks for administrator rights. |
| 640 × 480 resolution | `640X480` | Starts the program at 640 × 480. |
| Program DPI | `PERPROCESSSYSTEMDPIFORCEOFF`, `PERPROCESSSYSTEMDPIFORCEON` | Uses the display scaling from when the program started, or from when you signed in. |
| High DPI scaling override | `HIGHDPIAWARE`, `DPIUNAWARE`, `GDIDPISCALING DPIUNAWARE` | **Application** lets the program scale itself. **System** has Windows stretch it, which can look blurry. **System (Enhanced)** keeps text sharp in older programs. |
| Reduced color (8-bit or 16-bit) | `256COLOR`, `16BITCOLOR` | Runs in reduced color, for very old programs. |
| Use legacy display ICC color management | `TRANSFORMLEGACYCOLORMANAGED` | Applies the display's color profile the way older Windows versions did. |
| Compatibility mode | `WIN95` to `WIN8RTM` | Reports an older Windows version to the program. |

TuneKit keeps flags it doesn't show, such as flags other tools set, and lists them under **Other flags kept as-is**.

## Removing a program

**Remove** clears every compatibility option for that program.

## Export

**Export** saves all entries as a `.reg` file or `.bat` script. Running it writes back the options of every program that was listed at export time.

It doesn't remove programs you added after the export. Remove those with **Remove** on their card.
