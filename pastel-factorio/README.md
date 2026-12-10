# Pastel Factorio

Recolors Factorio's graphics into a brighter, pastel look. See `plan.md` for the full design.

## One-time setup (Mac)

From this folder in Terminal:

    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt

In every new Terminal window afterwards, run `source .venv/bin/activate` first.

## Add the game's graphics

Copy these two folders from the game into this project, so you have:

    data/base/graphics/
    data/core/graphics/
    data/space-age/graphics/     (optional: only if you own Space Age)

On a Mac with Steam, they're in
`~/Library/Application Support/Steam/steamapps/common/Factorio/factorio.app/Contents/data/`
(in Finder: right-click factorio.app → Show Package Contents).
Copy them from a vanilla install, never from one you've already recolored.

## Try it

    python3 -m pastel --preview grass-1.png
    python3 -m pastel --preview iron-ore --bg grass
    python3 -m pastel --preview assembling-machine-1.png --crop 0,0,214,226 --zoom 2
    python3 -m pastel --preview lut-night

Tune colors live: run a preview with `--watch`, edit `config/palette.yaml`, save.
Preview reloads the image by itself.

## Build

    python3 -m pastel build                       # everything
    python3 -m pastel build --only "terrain.*,ore.*,shadow,lut"   # just these; the rest copied as-is

This writes `data/base/updated_graphics` and `data/core/updated_graphics` (and
`data/space-age/updated_graphics` if you added Space Age). Reruns only redo
files whose source or settings changed. Then:

1. Quit Factorio.
2. In the game's `data/base/`, delete or move away `graphics`, copy in `updated_graphics`, rename it to `graphics`.
3. Same for `data/core/`, and for `data/space-age/` if you built it.

To undo, put the vanilla folders back (your copies in `data/*/graphics`, or Steam's
"Verify integrity of game files").

## Space Age

Space Age is optional: copy the game's `data/space-age/graphics` into `data/space-age/graphics`
and the next build covers it too. Its rules are at the bottom of `config/rules.yaml`; its
colors and categories are in the "Space Age planets" part of `config/palette.yaml`:

- Vulcanus and Fulgora ground moves to new pastel colors (`vulcanus_ash`, `fulgora_sand`).
- Gleba and Aquilo ground is lifted but keeps its hues, so Gleba's tiles stay easy to tell apart.
- Each planet's day/night color LUTs (`space-age/graphics/lut`) are softened like Nauvis's.
- Machines, enemies, plants, icons and effects use the same categories as the base game.
- Shader inputs (lava/oil/wetland noise, planet renders in `space/`, asteroid normal and
  roughness maps, plant warp/alpha/effect maps) and the landing cloudscapes are left unchanged.

Space Age files never count toward the base game's color measurements, so adding Space Age
doesn't change the recolored base graphics.

## Water

The game colors water with a shader whose colors live in its Lua data, not in the graphics,
so this pipeline can't change water. The separate **Pastel Water** mod
(`pastel-water_0.1.1.zip`) does that: put the zip as-is in
`~/Library/Application Support/factorio/mods/`. Its own README has the details.

## Other commands

    python3 -m pastel classify     # which category every PNG falls in → build/classification_report.csv
    python3 -m pastel sheets       # before/after contact sheets per category (after a build)
    python3 -m pastel validate     # re-check output against the source
