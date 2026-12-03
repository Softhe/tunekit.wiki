This page shows how Windows uses physical memory, and releases cached memory when you ask.

## Physical memory

The bar refreshes every two seconds.

| Part | Meaning |
|---|---|
| In use | Memory that programs and Windows are using |
| Modified | Changed pages that Windows must write to disk before it can reuse them |
| Standby (cache) | File data and pages Windows keeps in case they are needed again. Windows hands this memory to programs when they need it. |
| Free | Memory ready to use now, including zeroed pages |

The lines under the bar split the standby list by priority, from 0 to 7. Priority 0 is the cache Windows considers least useful.

A large standby list is normal. Windows uses spare memory as cache instead of leaving it empty.

## Release memory

Each command runs once when you click **Run**. TuneKit then reports how much memory became free.

| Command | What it does |
|---|---|
| Purge standby list | Frees all standby memory, the same as `EmptyStandbyList.exe standbylist`. |
| Purge low-priority standby list | Frees only priority 0 standby memory, and keeps the more useful cache. |
| Flush modified page list | Writes changed pages to disk, which moves them to the standby list. |
| Empty working sets | Takes pages away from every program. Programs read them back as they need them, so the system is slower for a while. |

Purging the standby list helps games that hitch because Windows doesn't free the cache fast enough. It is safe. Windows rebuilds the cache as files are read again, so loading may be slower right afterwards.

## Hotkey

**Bind key…** waits for a key combination. With **Purge standby list on hotkey** on, pressing it purges the standby list, even while a game has focus. TuneKit must stay open for the hotkey to work, but it can be minimized.

**Change key…** replaces the combination, and **Clear** removes it. TuneKit saves the hotkey in `%APPDATA%\TuneKit`.
