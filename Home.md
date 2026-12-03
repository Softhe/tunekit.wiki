TuneKit is a Windows app for the settings that affect graphics stability, latency and responsiveness. This wiki has one page for each page of the app. The `?` buttons in TuneKit open the matching section here.

## Pages

| TuneKit page | What it covers |
|---|---|
| [[Overview]] | Your display adapters, their drivers, and which graphics fixes are on |
| [[Graphics fixes]] | Overlay, GPU scheduling, GPU timeout and game presentation settings |
| [[AMD driver]] | ULPS, shader cache and the DX9/DX11 driver choice on Radeon cards |
| [[Interrupts]] | MSI mode, interrupt priority and CPU affinity for each PCI device |
| [[Displays]] | Resolution, timings and overlay plane support of each active display |
| [[Power plans]] | Every power plan setting, including the ones Control Panel hides |
| [[CPU scheduling]] | CPUs kept free of ordinary threads, and small-core marking |
| [[Process priorities]] | CPU, I/O and memory priority for a program, by file name |
| [[Compatibility]] | The Compatibility tab options for any program, in one place |
| [[Memory]] | Memory list sizes, and purging the standby list by button or hotkey |

When something is still wrong, see [[Troubleshooting]].

## How TuneKit changes settings

- Opening a page reads the current values and writes nothing. TuneKit writes a value only when you change it.
- TuneKit asks for administrator rights when it starts, because most of these settings are system-wide.
- When you first turn on a graphics fix, TuneKit saves the value it replaces under `Software\TuneKit\Restore`, in the same registry hive as the setting. Turning the fix off writes that value back, or deletes the value if there was none.
- Rows with a **restart** badge take effect after Windows restarts. TuneKit lists them in a banner at the top of the window. **Restart Windows…** at the bottom of the sidebar asks before it restarts.
- A greyed-out row says why, for example "Windows 11 22H2" when your Windows is older. If such a setting is already on, you can still turn it off.
- Per-user settings belong to the account TuneKit runs as. If you answered the UAC prompt with a different administrator account, TuneKit marks those rows with the account name.

## Before you change anything

- Change one thing at a time, then test the game or program that had the problem.
- On Interrupts, CPU scheduling, Process priorities and Compatibility, use **Export** in the page header first. It saves the current settings as a `.reg` file or a `.bat` script that writes them back. Each page's Export section says what running the file does and doesn't undo.
- A system restore point covers the settings on the other pages.
