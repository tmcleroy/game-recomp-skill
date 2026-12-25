---
name: game-recomp
description: Reverse engineer a game binary into a native port — static recompilation, decompilation, readable rewrites, launcher, in-game menu, features (widescreen, hi-res, training mode, remapping). Use when the user wants to start or continue a recomp/decomp/port of a game, add a feature to one, lift or rewrite game routines into readable code, check a port against the original hardware, or prepare a port's repo for public release.
---

# Game recomp / decomp / native port

The goal: take a game binary and reverse engineer it into code that compiles for any system.
It starts as C or C++ that mirrors the machine code and is hard to change. Parts of it are then
rewritten by hand into readable code, and features are added on top.

**The end state is a 100% native, readable implementation** that ports to the common operating
systems and architectures. Emulation is allowed as a stepping stone and as a comparison tool,
never as the product. Never ship an emulator wrapper as "the port".

Open source toolkits and ports to build on, and which piece to take from which, are in
[references/repos.md](references/repos.md). Read it before starting a new game or writing a
piece another project already has.

## Before starting a new game

1. **Search for existing work first** and report it to the user before writing any code:
   decomps, recomps, ports, disassemblies, symbol maps, RAM maps, TAS/hacking notes, and
   recomp toolkits for the same system. Check GitHub, the system's decomp communities, and
   the ROM hacking sites. If a project exists, say so and let the user decide whether to
   build on it, contribute to it, or go on separately.
2. Check the user's own projects, then references/repos.md, for a toolkit for the same system.
   If one exists, the new game goes in that toolkit's `games/<id>/`, not in a new toolkit.
3. Check the licence of anything to be vendored or copied. Take facts, not code, from
   sources whose licence does not fit (for example old non-commercial MAME).
4. The user supplies the game file, from their own copy of the game. Never download one or tell
   the user where to find one. Check it against the known hashes.

## Hard rules

- **Never commit game data or anything derived from it**: ROMs, discs, BIOS, keys,
  disassembly, generated code, block/entry lists, symbol lists produced from the binary.
  They stay gitignored and are regenerated locally from the user's file. Keys never go in
  the repo, docs, commits or memory.
- **Input lag is never acceptable.** A port never has more lag than the original hardware, and aims for less. Read
  input as late as possible before the game's own read; present with no queued or extra buffered
  frames; no feature (training tools, overlays, widescreen, filters, online) may delay input. Measure
  it for every game, not only when in doubt: frames from a press to the game's reaction and to the
  picture, against the original's own figure, as a check in the gate. Where the original hardware
  itself buffers frames between the game and the screen, removing that is a feature to offer.
- **Accuracy to the original comes first, and it is the default.** Above all for arcade ports, and above all fighting games and shoot-'em-ups, where players
  count frames and know the board's speed and slowdown. A port's default run is the board's: its speed, its
  slowdown, its timing. Model the board's CPU timing (bus waits, video DMA, clocks; cps2recomp's `slowdown`
  feature, docs/TIMING.md) and turn it on by default; anything faster or "smoother" (every clock, overclock, no
  slowdown) is the opt-in choice, never the default. Prove it against a cycle-exact reference (a simulated FPGA
  core: jtcores with Verilator, frame-by-frame work RAM plus DMA/wait counts) before calling it accurate, and when
  players report a speed difference, treat it as a bug in the default, not a setting to point them at. (Two CPS-1
  and CPS-2 fighting games ran ~13% fast because board timing was opt-in.)
  "Proven" means proven for the work that matters: a match in an attract intro does not prove a fight's speed
  (SFA2's intro matched, yet Super Turbo's turbo fights still ran 3-5% fast). Compare CPU-bound
  stretches of the very game and mode players care about (turbo fights, busy shmup screens), at every speed
  setting, before telling the user it is accurate.
- **Every comparison is documented in the game's repo.** Whenever a port is compared with an FPGA
  core, an emulator or a real board (its recordings, videos or published figures), the results go in the repo's docs in the same
  work, good or bad, unasked: a "Measured against ..." section in the board's or the game's document (example: cps2recomp's
  docs/ARCADE_ACCURACY.md). Say the date, what it was compared with and its version or commit, the scenes
  and how many frames, the numbers, what was found and fixed, what was changed in the reference, and what was not measured
  or is still not known. Commit the harness too (tools/reference/<board>/), never game data. Results only in the chat, a PR
  or memory don't count.
- **A new game ends with an offer of such a comparison.** When a new game is implemented, the agent
  looks for what there is to compare it with (an FPGA core first, then recordings or figures of a real board, an emulator
  last and never as the proof), and offers it to the user in its final message: which reference, what it would and would not
  prove, roughly how long. If there is none, say that. If it was already measured, say so and link the document.
- **Making the reference runs fast.** A Verilator simulation of an FPGA core runs on the order of a frame a
  second, so never simulate from power-on twice:
  - Build it savable once (Verilator's `--savable`, -O3) and save states just before every stretch you will
    probe (the round start, the demo fight). A state only loads into the build that made it, so run later
    probes with that same binary. Check once that a resumed run matches an unbroken one.
  - Probe with logs, not guesses: every bus access with its clock, wait and DMA counts; on the port, the
    matching block-cycle trace. Line both up over a few frames where the two runs are in the same state to
    find the routine whose time differs.
  - Turn picture output off when it isn't needed, and run a few independent simulations in parallel, watching
    memory and process counts.
- **Never degrade performance.** Any change to timing, frame pacing, input polling, audio
  buffering or presentation must be at least as fast and as responsive as before. Measure
  (headless fps, frames from input to reaction).
- **Every change to gameplay or controls is opt-in** behind a feature flag. With all
  features off the game runs exactly as the original.
- **Gamepad and keyboard support are both required.**
- **Repos stay private** until a full legal audit and the preparation for a public open
  source project are done (see "Going public").
- **Everything is tracked in git.** Commit as work lands. Agree with the user once on where the repo
  lives and when to push, then keep to it. A second game on a toolkit keeps the toolkit's history so
  that fixes merge both ways.
- The player's game file is only read. Never copy, move or change it.
- Check each repo's own instructions (AGENTS.md, CLAUDE.md, CONTRIBUTING.md) before committing. They
  override the defaults here, including on AI attribution.

## Platforms

Start with the system the user develops on. Write everything so that macOS, Linux (including Steam
Deck) and Windows all follow, and probably Android: SDL3 for window, input and audio; SDL_GPU for
rendering (Metal, Vulkan, D3D12); no platform calls outside a platform layer; no assumptions about
byte order or pointer size in generated code.

Do not make device builds (Steam Deck, Android, other systems) after each
change. Build for the development machine while iterating, and offer the others when the features settle or
when the user asks.

## Repo shape

One repo per first game of a system, split from day one into a reusable toolkit and the game:

```
<system>recomp/        toolkit: tools/ (recompiler, analysis), runtime/, machine/ or hw/,
                       video/, sound/, port/ (frontend, menu, HUD, save states), launcher/, docs/
games/<id>/            game.cfg, src/ (names header, lifts, rewrites, features), movies/,
                       PROGRESS.md, check scripts
work/<id>/             generated files (gitignored)
build/<id>/            builds (gitignored)
```

**Reuse code between games wherever possible**: look for the piece in the other games first,
move what two games would write alike into the toolkit, and copy (keeping the shape) only a game's own facts.

**The second game for a system must be easier than the first.** Anything that is about the
system (CPU translation, hardware, video, sound, save states, the lift and rewrite
mechanism, the checkers, the launcher, the menu) goes in the toolkit. Only facts and code
about this one game go in `games/<id>/`. When a game needs a special case, put it in
`game.cfg` or a game hook, not as an `if` in the toolkit.

Share across systems too. The in-game menu and its text, the launcher, the settings rules and the
bindings format live in the `recomp-common` library, and each repo keeps a synced copy
(references/repos.md). For other pieces, copy from the newest project that has them and keep the
interfaces the same so that fixes can be carried over. Those projects are GPL-3: a port that takes
code from them must be GPL-3 compatible and keep their notices.

Keep `games/<id>/PROGRESS.md` current: what is native, what is still emulated or
interpreted, the game facts found (addresses, record layouts, state bits), gotchas, and
what has not been tested by hand.

## The path from binary to native

Do these roughly in order. Each step is checked against the one before it.

1. **Reference.** Get the original running in a reference (an emulator core used only as a
   development tool, or the toolkit's own interpreter). Add deterministic input movies,
   state hashes per frame, headless runs and screenshots.
2. **Translate the code.** Static recompilation of the game's CPU code to C or C++. Find
   code by static analysis plus recording what runs (explorers with made-up input,
   recorded entries and blocks). Rare instructions may fall back to an interpreter; count
   the fallbacks and drive them to zero.
3. **Replace the hardware.** The toolkit's own machine: memory map, video, sound, timers,
   input, storage, BIOS calls. Piece by piece, each with a `check` mode that runs own and
   reference side by side and reports differences. The default build ends with no emulator
   linked; the reference stays only in a separate build target.
4. **Go native at the edges: high priority, ahead of more readable rewrites.** Input, saves,
   file loading, video and audio at the level of the game's library calls, not the hardware
   registers. The game's drawing and sound code is rewritten to hand a native interface its
   frames (objects, tile layers, scrolls, palettes) and its sound events, drawn on SDL_GPU and
   mixed natively. A port whose game code still drives a register-level model of the video and
   sound chips is mostly an emulator, and is not shipped as the finished port. The board model stays only as the reference build. The check runs both side by
   side every frame: the interface decoded from the model's memories against the one the
   rewrites produce, then pixels and samples. That is how "arcade perfect" is asserted.
   Models: cps2recomp's sound/driver.cpp (the QSound driver as code, checked write-for-write
   against the Z80) and its docs/NATIVE_VIDEO.md. Memories the game reads back stay plain RAM, and
   the timing the game waits on (DMA done, slowdown) is kept.
5. **Readable rewrites.** See below.
6. **Features.**

Checks that every project has, and a new one needs early:

- Translated code against the interpreter, per block or per call (registers, flags,
  cycles, memory writes).
- Two runs of the same movie give the same hashes.
- Own hardware against the reference (`check` modes), pixel and sample exact where possible.
- A gate script that runs the lot, used before every commit that touches translation or
  the machine.
- Play-tester checks: the picture and the sound, as the player gets them, against the original
  game's own output, over real-play conditions. See the next section.

Movies replay only in the timing they were recorded in. Record them again when timing changes.

## Checking like a play-tester

Code-against-code checks prove the translation. They don't prove the game looks, sounds and plays
right. Several ports have passed every gate, and a player still found obvious bugs in
minutes: black stages, drifting or jittering layers, fighters over foreground pieces, two soundtracks
at once, one frame drawn in ten, hangs and frozen pictures. **The more the agent can see and hear the game, the more of
those it catches first.** Read [references/harness.md](references/harness.md) before building
or changing a feature's checks. In short:

- **Judge the picture and the samples, not internal variables**, against the **original game's own code
  path** (never a reference made by your own feature code). Key comparisons on hardware state.
- **Measure rates and liveness as well as states:** frame pace against the board, motion, scroll speed,
  jitter, frame times, frozen or black pictures, hangs (every run gets a time limit), clipping, mono where
  stereo is expected.
- **Check layering** against the game's own draw order.
- **Sweep the real-play matrix:** every stage, character and mode, every way in, 4:3 and widescreen,
  CPU and GPU, idle and moving, several seeds. Also run with the user's own saved settings.
- **Every failure writes a real | yours | diff picture, and you open the worst ones.** Look at the
  headless screenshots of each new feature yourself before calling it done.
- **Other hosts and the device count:** Linux hashes must equal the Mac's, and the real GPU presenter
  runs on each target (window, quit) before a port is called done.
- **Each play-test report becomes a check for the whole class of bug, written first.** Show it fails on
  the unfixed build, then fix, then wire it into the gates. Write down why the old checks missed it.

For a 3D game, build a free camera early: find the game's camera (eye, angles or target, field of view) and
the function that builds the view from it, and wrap that build. A camera that can be flown, and driven by
test flags (take it up at a frame, drift and turn, aim at a fighter), shows models, attachments and effects
from any side, where the game's own camera hides them, and makes headless screenshot checks far more
telling. Keep the flying model shared between games; each game supplies only an adapter.
The players get it as a feature too.

## Readable code

Readable rewrites come after going native at the edges (step 4): rewrite first the code that
touches the hardware, then what features need. Whenever the effort is reasonable, rewrite game routines by hand into ordinary named C or
C++, and above all the routines that current or likely features touch: input, the main and
round state machines, damage and hit tests, camera, HUD, menus, file loading. Do not aim
for a full decompile for its own sake; let features decide where to go.

The mechanism, the same in every toolkit (`docs/READABLE.md` in satrecomp and cps2recomp):

- A names header for the game (for example `game_ram.h`): addresses, record fields,
  state bits, with what each was found from.
- A rewrite replaces one routine at its address. It must leave the same memory, the same
  registers (except those declared free) and the same hardware writes as the original.
- It may call routines not yet rewritten through the guest call helper, so work can go
  top down.
- A checker runs the original and the rewrite on every call during movies and compares.
  A rewrite is done when the check script reports zero differences and the coverage report
  shows the rare paths were reached (force them with pokes if needed).
- Features then live inside the rewritten routine as plain code, not as memory pokes
  from outside.

Finding things: RAM dumps and diffs between known situations, write watches, traces
limited to an address range, call graphs, live-register analysis. Print only changes; per
frame traces are huge.

## Launcher and in-game menu

Both are shared code: `recomp-common` holds the launcher and the menu, and a toolkit adds only a
description (see references/repos.md).

- **Launcher** (SDL + Dear ImGui, embedded fonts; `recomp-common/launcher`, a toolkit supplies
  `launcher/src/description.cpp`): a Game page (drop or browse the
  player's file, checked by hash, location remembered, file only read), a Features page
  (presets Pure / Enhanced / Custom plus a switch per feature; Enhanced is the default
  selection), a Controllers page, and Play. Settings in the per-game data folder
  (`~/Library/Application Support/<Game>/` on macOS), passed to the game with `--settings`.
  A `--screenshot` flag and a `<GAME>_HOME` variable for tests.
- **In-game overlay menu**: the shared `recomp-common` library, copied into
  the toolkit by `tools/sync-common.sh` (never edited in a game repo; see references/repos.md).
  `port/menu.*` is only an adapter: the first page's rows, the buttons, the speeds. Pages per
  feature category, save states, reset, quit, resume, and the game's own needs (coin, player 2
  joins). Esc, F1 and a gamepad button open and close it; only its "Quit game" row ends the
  game. A `--menu FRAME:KEYS[:shot.png]` flag to test it headless.
- **Features** are declared once (name, category, exclusive or choice, preset) and show up
  in the launcher, the menu and `settings.ini` from that one list.

## Features, in the usual order

- **3D games:** widescreen first, then higher internal resolution. Then the HUD moved to
  the screen edges in widescreen.
- **All games:** save states, cheats and difficulty options, skipping of intros and
  notices, button remapping.
- **Arcade games:** always free play, where the game has it (its own free-play setting,
  or the credits counter kept topped up), on in the Enhanced preset; where it cannot be
  done, a coin button (keyboard, gamepad and the in-game menu). No arcade port may need
  the player to find a coin switch to start.
- **Fighting games:** see the next section.

## Online play: every project has its own service

A project that gets online play by copying cps2recomp's `port/netplay.*` also needs its **own**
introduction service: copy cps2recomp's `online/` into the repo, name it `<project>-online` in
`online/wrangler.toml` (and in the stats page's title and the redirect), and point
`Netplay::kService` at it. Deploying needs the user's own Cloudflare account and their go-ahead;
its `STATS_KEY` stays out of the repo. Never leave `kService` naming another project's service: a
copied netplay.h still points at cps2recomp's, and sharing it mixes the projects' lobbies and numbers.

## Fighting games

A comprehensive training mode is always a top priority, most of all for a game with no
training mode on modern consoles or PC. **Button remapping in the launcher is always
required** for a fighting game (keyboard and gamepad, per player).

What a full training mode has:

- Direct entry into training from the menu, stage choice, player 2 joins.
- Health and gauge refill, infinite time.
- Dummy: stand, crouch, jump, guard (all, after first hit, low/high as the attack needs),
  record and replay, recovery and wake-up options, reversal action.
- Input display with frame counts, in numpad notation relative to facing.
- Damage and combo readout using the game's own "cannot act" state, not a timer.
- Frame data: startup, active, recovery, advantage, from the game's state bits.
- Hit box and hurt box overlay, drawn through the game's own camera.
- Position reset point, pause, frame advance, slow motion.
- Game specific state (armour, for example).

Each of these needs the game's rules understood, so they drive the readable rewrites:
input reading, the round state machine, damage, hit tests. Compare frame data with
published tables when they exist.

## Working habits

- Test without a window: headless runs, dummy SDL drivers, screenshots through flags. Look at those
  screenshots (Read the PNGs, or contact sheets of many frames): numbers alone miss what a player sees.
  Never take full-screen screenshots (they capture the user's other apps), and never pop
  windows on the user's screen from a test.
- In zsh a variable holding several options is not split; use `${=VAR}`.
- Builds and gates of about ten minutes run at normal priority. Hour-long sweeps run
  under `nice -n 20` with fewer workers than cores, limited with `xargs -P`. Say the
  expected run time when starting anything over about 15 minutes.
- If several sessions may work in one repo, use a git worktree per session.
- Work on a branch and open a PR when the user asks for unattended work.
- Say plainly what has not been checked by a person: sound not listened to, window-only
  code never seen in a window, nobody has hand-played. The user's hand-play is the last test.

## Going public

**When the user says a port is getting close to release, or asks for a release audit, follow
[references/release.md](references/release.md) step by step.** It has four parts: how much is
native against emulated (no emulator code may be checked in), which platforms it really runs on
(macOS, Linux/SteamOS and Windows), the legal audit, and the open source
project files with a tagged release process. It ends with a report of blockers and decisions.

[muscle-march-recomp](https://github.com/tmcleroy/muscle-march-recomp) and
[fighting-vipers-recomp](https://github.com/tmcleroy/fighting-vipers-recomp) are templates.
Nothing goes public before all of this, and the user approves the push:

- A written legal audit (kept outside git):
  licences of everything vendored or copied, what the release binaries contain, how the
  player supplies the game, wording that never encourages finding game files or keys online.
- `tools/audit.sh` (no game file types, no keys, no home paths, no generated code, no
  large files), run before every push and in CI.
- README, LICENSE (GPL-3), THIRD_PARTY_NOTICES, CONTRIBUTING, CODE_OF_CONDUCT, CHANGELOG,
  VERSION, issue and PR templates, CI workflow, `docs/` (BUILDING, FEATURES, ROADMAP, PORT).
- Release scripts per platform in `tools/release/`.
- A fresh public repo from one squashed commit; the private history stays in a private
  archive repo.
