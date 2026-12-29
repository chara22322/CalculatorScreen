# CalculatorScreen
HTML calculator for balancing display geometry, pixel density, viewing distance, and field of view (FOV) with multi-unit conversion and dependency locking

## Variables & Units

* **Length / Distance** (diagonal, viewing distance): `inch`, `cm`, `m`, `foot`, `mm`
* **Angle** (FOV H, FOV V): `degree`, `radian`
* **Density** (pixel density, PPD): `PPI`, `PPCM`, `pitchmm` (and PPD)
* **Resolution & Ratio**: base dropdown (`360`, `480`, `600`, `720`, `1080`, `1440`, `4k`, `8k`) combined with aspect ratio (`1:1`, `3:4`, `5:4`, `4:3`, `3:2`, `16:9`, `24:9`, `32:9`)

## Modes

1. **100 PPD Target**: computes the resolution needed at 65 cm and 80 cm (high-contrast pixel-blending threshold) and shows impacts on other metrics.
2. **Immersion Distance**: calculates viewing distance (in cm) for `30° H`, `40° H`, and `60° H`.
3. **Minimum Size by Distance & Immersion**: finds the diagonal needed to stay beyond 65 cm and 100 cm at `30° H`, `40° H`, and `60° H` with `100+ PPD`, showing `"impossible"` in a red box when unachievable.
4. **Locking Calculator**: locks variables and recalculates dependents (e.g., locked diagonal + changing FOV H updates viewing distance; locked diagonal and distance block direct FOV edits) across all lock combinations.
