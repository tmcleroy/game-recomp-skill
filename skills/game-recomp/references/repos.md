# Open source toolkits and ports to build on

All public, on GitHub, and GPL-3: code taken from them keeps its notices, and the port that takes it must
be GPL-3 compatible. They move fast, so clone the repo and check that a path still exists before relying
on it. Read each one's `README.md`, `CONTRIBUTING.md` and `docs/` first. None contains game files.

| Repo | System | What it is |
|---|---|---|
| [recomp-common](https://github.com/tmcleroy/recomp-common) | any | Shared in-game menu, settings rules, button bindings and launcher (`docs/USING.md`) |
| [cps2recomp](https://github.com/tmcleroy/cps2recomp) | Capcom CPS-1 / CPS-2 (68000 + Z80) | Toolkit and a collection of games (`docs/TOOLKIT.md`, `docs/ADDING_A_GAME.md`) |
| [satrecomp](https://github.com/tmcleroy/satrecomp) | Sega Saturn (2x SH-2 + 68000) | Toolkit (`docs/NEXT_GAME.md`) |
| [fighting-vipers-recomp](https://github.com/tmcleroy/fighting-vipers-recomp) | Saturn | A 3D fighting game on satrecomp |
| [fighters-megamix-recomp](https://github.com/tmcleroy/fighters-megamix-recomp) | Saturn | A second game on satrecomp |
| [mare](https://github.com/tmcleroy/mare) | Sega NAOMI, Atomiswave, ST-V and Model 2, Sony ZN, Taito G-Net, Namco System 11/12 | Translators and games for several boards, with one launcher |
| [sf3comp](https://github.com/tmcleroy/sf3comp) | Capcom CPS-3 (SH-2) | Toolkit and games (`docs/ADDING_A_GAME.md`) |
| [neogecomp](https://github.com/tmcleroy/neogecomp) | Neo Geo (68000 + Z80) | Toolkit and games |
| [spelunkomp](https://github.com/tmcleroy/spelunkomp) | Several shoot-'em-up arcade boards | Toolkit and games |
| [soulcalibur2-recomp](https://github.com/tmcleroy/soulcalibur2-recomp) | Xbox (x86) | A 3D fighting game |
| [muscle-march-recomp](https://github.com/tmcleroy/muscle-march-recomp) | WiiWare (PowerPC) | A game on an engine vendored from [wiiparty-recomp](https://github.com/arelkair/wiiparty-recomp) |

For any other system, search for an existing toolkit before writing one.

## Where to take a piece from

| Piece | Take it from |
|---|---|
| Toolkit + game layout | cps2recomp (no emulator at all), satrecomp with fighting-vipers-recomp |
| Launcher | recomp-common `launcher/`. What a toolkit writes is `launcher/CMakeLists.txt` and `launcher/src/description.cpp`, as in cps2recomp and satrecomp |
| In-game menu, text | recomp-common `src/menu.*`, `src/text.h` (`menu_c.*` for C hosts). The adapter to copy is `port/menu.*` in cps2recomp or satrecomp |
| Settings and features | recomp-common `src/settings.*`; `runtime/game.*` in cps2recomp and satrecomp |
| Button remapping | recomp-common `launcher/src/bindings.h`; a toolkit's own table in `port/bindings.h` |
| HUD panels | cps2recomp `port/hud.*` |
| Lifts, readable rewrites, their checker | `runtime/lift.h` and `docs/READABLE.md` in cps2recomp and satrecomp; satrecomp `tools/liveout.py`, `callgraph.py`, `liftcoverage.py` |
| Save states | `runtime/state.h` in cps2recomp and satrecomp |
| Training mode and other fighting game modes | cps2recomp `fight/`, `docs/TRAINING.md`, `docs/FIGHT.md` |
| Online play | cps2recomp `port/netplay.*`, `online/`, `docs/ONLINE.md` |
| SDL_GPU rendering and shader generation | satrecomp `video/gpu.cpp`, `tools/gen_shaders.py`; for a 2D picture, cps2recomp `port/present.*` |
| 68000 / Z80 translators | cps2recomp `tools/recomp.py`, `m68k.py`, `recompz80.py`, `z80.py` |
| SH-2 translator | satrecomp `tools/recomp.py`, `sh2emit.py`, `sh2dis.py` |
| Board timing and accuracy | cps2recomp `docs/TIMING.md`, `docs/ACCURACY.md`, `docs/ARCADE_ACCURACY.md` |
| Verification | `docs/VERIFYING.md` in cps2recomp and satrecomp |
| Release scripts (macOS, Linux, Windows, Android) | `tools/release/` in fighting-vipers-recomp, cps2recomp and muscle-march-recomp |
| Public repo files, audit, CI | fighting-vipers-recomp, muscle-march-recomp: root files, `.github/`, `tools/audit.sh` |

## Using recomp-common

- Each toolkit keeps a committed copy in `recomp-common/` (not a submodule), made by its
  `tools/sync-common.sh`. Never edit the copy: change the library, then sync, so that every port can take
  the same fix. Changes that others would want can go to the library as a pull request.
- The library knows nothing of any game or system. The host describes itself: the menu's first page and
  buttons through the adapter, the launcher's words, game file check, switches and bindings through
  `description.cpp`. Something only one port wants goes there, not as an `if` on the game.
- Esc, F1 and a gamepad button open and close the menu, and only its "Quit game" row (or closing the
  window) ends the game.
- Use the library's settings code on both sides. Never write a second parser of `[features]`. With every
  feature off, a game must run exactly as the original.
- Read the bindings once at start into a table, and read input from the table: no lookups by name per
  frame, no added input lag.
- A port's THIRD_PARTY_NOTICES carries recomp-common's own notices and, for binaries, the licences of
  everything linked in.

## Approaches, for choosing one for a new system

- **Translate to C, write the hardware fresh** (zelda3 style): a reference emulator only in the tracer,
  frame-exact comparison, and hand lifting only of what features need.
- **Static recompilation on an existing engine, with the SDK's libraries replaced at the API level**
  (input, storage, audio, graphics) and checked against the emulated path: muscle-march-recomp.
- **Start on an emulator core as hardware and reference, then replace every part** until the default build
  links no emulator: fighting-vipers-recomp.
- **No emulator from the start:** own machine model and interpreter, with the translator checked block by
  block against the interpreter: cps2recomp.

When a second game starts on a toolkit that is still inside the first game's repository, split the toolkit
out first (`git subtree split -P <toolkit>` on a fresh clone).
