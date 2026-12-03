Two kernel settings that tell the Windows scheduler which CPUs to use. Both are under `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\kernel` and apply after a restart.

**Export** in the page header saves both as a `.reg` file or `.bat` script.

Click a CPU number to select or clear it. **All** selects every CPU, and **None (default)** removes the setting.

## Reserved CPU sets

| | |
|---|---|
| Registry | `ReservedCpuSets` |

Windows keeps ordinary threads off the selected CPUs. Only programs that ask for those CPUs, and interrupts, run there.

Use it to give a latency-sensitive program CPUs of its own. Pair it with interrupt affinity on [[Interrupts]], or with a tool that pins the program to the reserved CPUs. Otherwise the reserved CPUs mostly sit idle.

Don't reserve CPU 0 or most of your CPUs. Windows then has too few CPUs for its own threads and becomes slow or unstable. If that happens, start in Safe Mode and run the export you made first.

## Small processor mask

| | |
|---|---|
| Registry | `KGroups\00\SmallProcessorMask` |

Marks the selected CPUs as efficiency (small) cores for the scheduler. On hybrid Intel CPUs, Windows already knows which cores are small, so this is mainly for testing, or for CPUs the scheduler classifies wrong.

When you set it to **None (default)**, TuneKit also removes the `KGroups` keys it created.
