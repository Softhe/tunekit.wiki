The AMD driver keeps compiled shaders on disk so games don't compile them again on each launch. The shader cache mode decides when the driver uses that cache.

## What TuneKit changes

The `ShaderCache` value in the `UMD` subkey of every AMD driver profile under `HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}`. TuneKit keeps the format the driver already uses (binary or string) and writes every profile or none. Restart Windows to apply it.

| Choice | Stored value | What the driver does |
|---|---|---|
| AMD optimized | `1`, or no value | The driver decides per game. This is the default. |
| Always on | `2` | Caches shaders for every game. |
| Off | `0` | Doesn't cache shaders. Games compile them on every launch. |

This is the same setting as **Shader Cache** in AMD Software.

## Try it when

- A game has a good average frame rate but stutters or feels uneven, especially after a driver update. Try **Always on**.
- You suspect a corrupt cache. Set **Off**, restart, launch the game once, then set it back to **Always on** or **AMD optimized**.

## Notes

- **Off** makes loading slower and stutter worse in most games. Don't leave it off.
- A mode that helps one game can make another slightly worse.
- If the row shows **unrecognised value**, a tool wrote a value TuneKit doesn't know. Choosing any mode replaces it.
