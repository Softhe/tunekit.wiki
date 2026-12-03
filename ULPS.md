Ultra Low Power State (ULPS) is an AMD driver feature that powers an idle GPU down almost completely. It mainly helps the second card in a CrossFire setup and laptops. On some desktop systems the GPU wakes from it too slowly or not at all.

## What TuneKit changes

`EnableUlps` (DWORD) in every AMD driver profile under `HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\000N`, plus the `EnableUlps_NA` string that AMD uses to restore it. `1` turns ULPS on and `0` turns it off. Restart Windows to apply it.

If no profile has an `EnableUlps` value, the row shows **not supported by driver** and the switch is greyed out.

## Try it when

On an older Radeon card (RX 5000 series or earlier):

- The screen stays black when Windows wakes from sleep or turns the monitor back on.
- A second monitor doesn't come back after it goes to sleep.
- The driver crashes when the GPU goes from idle to load.

## Don't turn it off on RDNA4

Turning ULPS off on RDNA4 cards (Radeon RX 9000 series and Radeon AI PRO R9700) causes instability and crashes. TuneKit detects these cards and refuses to turn ULPS off.

## What you give up

An idle GPU uses more power and runs warmer. Laptops lose battery life.

A driver update or a clean install resets the value. Check the row again after you update the driver.
