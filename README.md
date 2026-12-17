# CarpetEngine

CarpetEngine is a deterministic Rust engine for making flying-carpet games.
Build original worlds, simulate their rules once, and play through the SDL2
desktop or browser client.

[Developer preview](https://github.com/odcpw/carpetengine/releases/tag/v0.1.0) ·
[OpenCarpet2](https://github.com/odcpw/opencarpet2) ·
[Play the browser demo](https://opencarpet2.fly/play/)

## Engine at a glance

- `sim-core` owns the authoritative simulation, flight, combat and game rules.
- `sim-definition` describes games, missions and content.
- `sim-voxel` provides destructible voxels and structural collapse.
- `sim-net` provides deterministic lockstep networking over TCP and WebSocket.
- `sim-env` provides headless environments for training and evaluation.
- `sim-ai-policy` runs deterministic integer neural policies; the
  [Neural Wizards mod](mods/neural-wizards/) includes rivals and a co-op wingman.

## Start flying

[The Five Gates](clients/browser/FIVE_GATES.md) is a standalone WebAssembly
game with five islands, solo challenges and two-to-four player co-op and PvP.
It works on a static host for solo play. Use the included room server for friends.

Install Python 3, the pinned Rust toolchain and SDL2 development headers.
Install the browser dependencies with Node 24 or later and pnpm.
From the repository root, build and launch either sample game.

```sh
pnpm --dir clients/browser install --frozen-lockfile
python3 games/salt-meadow/build_sample.py
./play desktop --game games/salt-meadow/game-manifest.json
./play browser --game games/salt-meadow/game-manifest.json

python3 games/sky-citadel/build_vertical_slice.py
./play desktop --game games/sky-citadel/game-manifest.json
./play browser --game games/sky-citadel/game-manifest.json
```

See [Salt Meadow](games/salt-meadow/README.md) and
[Sky Citadel](games/sky-citadel/README.md) for game details.
Use `pnpm --dir clients/browser build:players` to check and bundle the
browser players. The separate Flight Lab entry point needs its own generated
WebAssembly package and is checked with `typecheck:lab`.

```sh
cargo check --workspace --locked
cargo build --release --locked -p sim-env --bin sim_ai_eval
target/release/sim_ai_eval eval --mod-dir mods/neural-wizards --episodes 8 --seed 42
```

## Testing the preview

Run `python3 tools/provenance/check_public.py` for the checks that run on a
fresh checkout. Maintainers with game data and development fixtures can
run `python3 tools/provenance/check_public.py --compatibility` for the full
workspace and browser suites. See the release notes for known test failures.

Code is licensed **MIT OR Apache-2.0**. The sample games use original assets.
The [asset manifest](tools/provenance/public-asset-manifest.json) records
their provenance. The engine source archive contains no retail game files.
