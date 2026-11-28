# Grind Converter

Convert a grind setting range on the **Fellow Ode Gen 2** to the equivalent range on the **Turin DF64 Gen 2** or **KINGrinder K6**.

Single static `index.html`, no dependencies or build step. Dark by default, responsive.

## How it works

Each grinder's settings are mapped to microns using the per-brew-method ranges published by [Honest Coffee Guide](https://honestcoffeeguide.com/coffee-grind-size-chart/), then mapped back to the target grinder. Results are approximate, so use them as a starting point and dial in by taste.

- Ode Gen 2: 1–11 with `.1`/`.2` steps (31 positions)
- DF64 Gen 2: 0–90
- K6: `rotations.clicks` (60 clicks per rotation)

## Run locally

Open `index.html` in a browser.
