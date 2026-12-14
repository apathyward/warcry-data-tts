# Copilot instructions

## SVG to PNG conversion
- Put SVG icons in `images/svgs/`. Use a transparent background (no background rect).
- `convert.py` renders each SVG to a 100x100 transparent PNG in `images/pngs/` (cairosvg).
- The "Convert SVGs to PNGs" workflow (`convert-svg.yml`) runs on pushes touching `images/svgs/*.svg`
  and via `workflow_dispatch`. To run it manually: `gh workflow run convert-svg.yml --ref main`.
- Icon colour follows the existing SVGs: match the colour used for the same faction, grand alliance
  or warband. When adding a new fighter's icon, look at its sibling icons first.

## Warcry data to TTS Lua
- `.github/workflows/auto-update-7-days.yaml` (monthly + manual) runs `python/GH-convert-for-tts-structured.py`,
  which fetches data from https://krisling049.github.io/warcry_data/ and opens a PR updating `lua/*_test.lua`.
- After merging that PR, run `save-test-files-as-official.yaml` to copy the `_test` files to `lua/abilities.lua`
  and `lua/fighters.lua`.
- New fighters need entries in `data/baseSizes.json`.
