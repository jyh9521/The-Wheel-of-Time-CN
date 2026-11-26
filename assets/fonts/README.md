# Font Inputs

No font files are bundled in this repository. Pass a local font via `--font` and keep its license intact.

The builder checks `cmap` coverage and records the font's SHA-256 hash and TTC index in the build report. For any public release, choose a font whose license explicitly permits redistribution, place its license text here, rebuild, and rerun visual QA. Do not copy Windows system fonts into this directory.
