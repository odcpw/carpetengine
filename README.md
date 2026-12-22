# CarpetEngine

CarpetEngine is the Rust engine behind [OpenCarpet2](https://github.com/odcpw/opencarpet2).
Build your own worlds with terrain you can reshape in flight. The SDL2 desktop
player and the browser player share one deterministic simulation.

[Developer preview](https://github.com/odcpw/carpetengine/releases/tag/v0.1.13) ·
[Build your first world](#start-flying) ·
[Play OpenCarpet2](https://opencarpet2.fly/play/)

## How it started

I picked up a magazine to read about *TIE Fighter*. An article about
*Magic Carpet* left me with a question I kept coming back to. How do you
turn a piece of artwork into a landscape someone can fly over?

I loved playing *Magic Carpet* when it came out. I loved the sequel even more.
Years later, AI gave me the chance to explore that question by building
an engine. It’s my tribute to the people at Bullfrog who learned to
program by hand. I hope someone else uses it to bring a picture of
their own to life.

## Engine at a glance

- `sim-core` owns the authoritative simulation, flight, combat and game rules.
- `sim-definition` describes games, missions and content.
- `sim-voxel` provides destructible voxels and structural collapse.
- `sim-net` provides deterministic lockstep networking over TCP and WebSocket.
- `sim-env` provides headless environments for training and evaluation.
- `sim-ai-policy` runs deterministic integer neural policies. The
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

## Thank you, Bullfrog

Thank you for all those lovely games. These are some of the people whose work you can still feel every time the carpet takes off.

| Work | People |
| --- | --- |
| Engine | Glenn Corpes ([@GlennCorpes](https://x.com/GlennCorpes)) |
| *Magic Carpet* | Lead programmers Sean Cooper ([@seantcooper](https://x.com/seantcooper)) and Mark Huntley, and executive producer Peter Molyneux ([@pmolyneux](https://x.com/pmolyneux)) |
| *Magic Carpet II* | Project lead and lead programmer Alan Wright, programmers Mark Adami and Mark Lamport, and producer Sean Cooper |
| Art | Eoin Rogan, lead artist on the sequel, and Findlay McGechie worked on both games. The original also featured artwork by Mark Healey ([@marcoshealey](https://x.com/marcoshealey)). |
| Level design on both games | Barry Meade ([@Fireproof_Barry](https://x.com/Fireproof_Barry)) and Sean Masterson, who also scripted the sequel |
| More level designers on *Magic Carpet* | Jonty Barnes ([@jontyb](https://x.com/jontyb)), Daniel Russell and Alex Trowers |
| More level designers on *Magic Carpet II* | Vince Farquharson ([@vfarquharson](https://x.com/vfarquharson)) and Adrian Moore ([@moore_adrian](https://x.com/moore_adrian)) |
| Sound and music | Russell Shaw ([@\_GoesLikeThis\_](https://x.com/_GoesLikeThis_/)) composed the music and created the sound for both games. Hugo Myatt gave the sequel its voice. |

The full DOS credits for [*Magic Carpet*](https://www.mobygames.com/game/361/magic-carpet/credits/dos/) and [*Magic Carpet II*](https://www.mobygames.com/game/790/magic-carpet-2-the-netherworlds/credits/dos/) name the many other people who made these games possible.

## A few more thank-yous

- **banteg** ([@banteg](https://x.com/banteg)), whose reverse engineering work made me want to try it myself.
- **[Tomáš Veselý](https://github.com/turican0) and the [remc2](https://github.com/turican0/remc2) contributors**, for reverse engineering *Magic Carpet II*. Thanks also to **[Tim Hobbs](https://github.com/thobbsinteractive) and the [Magic Carpet 2 HD](https://github.com/thobbsinteractive/magic-carpet-2-hd) team** for carrying that work forward. Their research helped me check how the original game behaved.
- **[Jeff Emanuel](https://github.com/Dicklesworthstone)** ([@doodlestein](https://x.com/doodlestein)), for the tools I used along the way.
- **Tibo** ([@thsottiaux](https://x.com/thsottiaux)), for the many, many Codex limit resets.

## License

Code is licensed **MIT OR Apache-2.0**. The sample games use original assets.
The [asset manifest](tools/provenance/public-asset-manifest.json) records
their provenance. The engine source archive contains no retail game files.
