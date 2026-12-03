Set the CPU, I/O and memory priority a program gets every time it starts. Windows applies them by file name, so they also work for programs that a launcher starts.

| | |
|---|---|
| Registry | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\<file name>\PerfOptions` |
| Applies | The next time the program starts |

## Adding a program

Type the file name, such as `game.exe`, and click **Add** or press Enter. Use the file name only, not the full path. The priorities then apply to every program with that file name, wherever it is.

## Priorities

Each column starts at **Default**, which means no value is stored.

| Column | Value | Choices |
|---|---|---|
| CPU priority | `CpuPriorityClass` | Idle, Below normal, Normal, Above normal, High |
| I/O priority | `IoPriority` | Very low, Low, Normal, High, Critical |
| Memory priority | `PagePriority` | Very low, Low, Medium, Below normal, Normal |

- **CPU priority** decides which threads run first when the CPU is busy. **High** helps a game against background work, but a program stuck in a loop at High can make the desktop unresponsive. TuneKit doesn't offer Realtime.
- **I/O priority** orders disk reads and writes.
- **Memory priority** decides whose pages Windows removes from memory first when memory runs short. Lower values go first.

Lowering background programs, such as a backup tool or a browser, is usually safer than raising the program you care about.

## Removing a program

**Remove** deletes the `PerfOptions` key for that file name. Other Image File Execution Options for the program, such as a debugger setting, stay in place.

## Export

**Export** saves the list as a `.reg` file or `.bat` script. Running it writes back the priorities of every program that was listed at export time.

It doesn't remove programs you added after the export. Remove those with **Remove** in their row.
