<p align="center">
  <a href="https://www.livive.net/">
    <img src="docs/assets/livive-banner.png" alt="Livive — interactive portfolio of games, AI/ML, vision, language, and dev tools" width="100%">
  </a>
</p>

# gm-livive-net

Gem Miner is a 3D geode-claim minesweeper played on the 488-voxel outer shell of
a 10×10×10 cube. Rotate the geode, read face-local scanner numbers, and stake
or crack all 60 gems before the pick gives out.

[![CI](https://github.com/jpeckenpaugh/gm-livive-net/actions/workflows/ci.yml/badge.svg)](https://github.com/jpeckenpaugh/gm-livive-net/actions/workflows/ci.yml)
[![Web build](https://github.com/jpeckenpaugh/gm-livive-net/actions/workflows/web.yml/badge.svg)](https://gm.livive.net/)

**▶ [Play in the browser](https://gm.livive.net/)** — excavate a face, read the
scanner, stake suspected gems, and watch the whole-cube mother-lode finale.

<p align="center">
  <a href="https://gm.livive.net/">
    <img src="docs/assets/gem-miner.png" alt="Gem Miner in play: excavated rock with scanner numbers, a cracked gem, and the unfolded cube-net survey panel" width="100%">
  </a>
</p>
<p align="center"><sub>Face-local scanner numbers, cracked gems, and the cube-net survey · <a href="https://gm.livive.net/">Play live</a> · <a href="https://www.livive.net/p/gm-livive-net/">Livive project page</a></sub></p>

## What it is

- **488-cell shell, shared edges.** The board is the surface of a 10×10×10
  geode — 428 rock and 60 gems — with edge and corner cells belonging to two or
  three faces.
- **Face-local scanner numbers.** Numbers count adjacent gems on the face you
  are viewing; rotate the cube in 90° steps to read another face.
- **Stakes, cracks, and pick integrity.** Right-click to stake or un-stake a
  cell; left-clicking a gem cracks it, costs integrity, and auto-stakes it.
  Satisfied numbers chord their face-local neighbors. Easy / Medium / Hard allow
  9 / 3 / 0 strikes.
- **Read-only survey panel.** An unfolded cube net tracks per-face progress
  without confirming which stakes are correct, so wrong stakes stay recoverable
  but can block progress.
- **Procedural Godot 4.7 build.** GDScript-only geometry and UI exported to
  WebAssembly/WebGL for the browser; no imported meshes or textures.

## Quick start

Requires Godot **4.7.x** (developed with 4.7.2). The default macOS path is
`/Applications/Godot.app/Contents/MacOS/Godot`; override it with
`make GODOT=/path/to/godot <target>`.

```sh
make import   # once per fresh checkout: generates the global class cache
make run      # play the game
make check    # headless smoke test (boots the main scene for 120 frames)
make test     # headless rules/topology suite at fixed 60 fps
make all      # check + test
```

Web export (requires matching Web export templates):

```sh
make web         # export release build to build/web/index.html
make serve-web   # serve it at http://localhost:8000
```

## Documentation

| Doc | Contents |
| --- | --- |
| [Player & developer guide](docs/GUIDE.md) | controls, rules, configuration, web export, live test checklist |
| [Architecture](docs/ARCHITECTURE.md) | scene tree, voxel coordinates, face mapping, controller flow |
| [Gem Miner plan](docs/GEM_MINER_PLAN.md) | design decisions and implementation history |
| [Agent guide](AGENTS.md) | repository invariants, first commands, known traps |

## Project layout

```
volumetric_minesweeper.tscn  main scene: HUD, cube-net panel, camera, lights
volumetric_cube_controller.gd  game state, input, excavation, staking, victory
volumetric_grid.gd           shell topology, face mapping, gem placement
volumetric_tile_3d.gd        per-voxel mesh, labels, stakes, crystals
claim_net.gd                 read-only unfolded cube-net survey panel
excavation_finale.gd         whole-cube extraction and mother-lode reveal
ui_panels.gd                 collapsible HUD and survey panels
tests/                       headless topology and controller suites
docs/                        guide, architecture, plan, and assets
config/                      default game configuration
docker/                      container build and compose files
```

Legacy prototypes (`main.tscn`, `player.*`, `minesweeper_3d.*`,
`dodecahedron_planet.gd`, `face_camera_controller.gd`) are kept for reference
and are not loaded by the main scene.

## License

No `LICENSE` file is present in this repository, so no license is granted.
Contact the repository owner for reuse terms.

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/gm-livive-net)](https://getaiatlas.com/projects/jpeckenpaugh/gm-livive-net)
