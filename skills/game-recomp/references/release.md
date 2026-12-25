# Release readiness: the audit and preparation before a port goes public

Run this when the user says a port is getting close to public release. It is four parts, done in
this order, and it ends with a report to the user. The first three parts are findings; the fourth
makes files. **Nothing is pushed public, no repo's visibility is changed and no release is
published by this process**: it gets the repo ready and says what is left. The user approves the
public push.

If another session is working in the repo, do the work in a git worktree on its own branch
(`git worktree add ../<repo>-release -b release-prep`) and open a PR. Never commit on a branch
another session is using.

Report each part with a plain verdict first (PASS / BLOCKED and why), then the evidence. A blocker
is emulator code checked in, a platform the user wants that does not run, or a legal problem. Ask the
user at the start which platforms they require and whether anything else would stop them.

## 1. Native against emulated

The aim is **no checked-in code from an emulator**. Answer three separate questions; do not
merge them into one percentage.

**a. Is any emulator's code in the repository?** Check all of:

- `.gitmodules` and `git submodule status`: a submodule pointing at an emulator is a finding even
  though its code is not in this repo's objects (a clone with `--recursive` gets it, and the repo
  advertises the dependency). Say which targets use it.
- `git ls-files` for vendored trees (`vendor/`, `third_party/`, `external/`, `deps/`, `ext/`) and
  for emulator names: mame, mednafen, beetle, ymir, yabause, kronos, dolphin, bsnes, higan, snes9x,
  musashi, fbneo, mgba, ares, libretro, and the names of the system's well-known cores.
- Licence headers and copyright lines that are not the user's:
  `git grep -nIiE 'copyright|SPDX|licen[sc]e|ported from|based on|derived from|taken from|adapted from'`.
  Every hit is either the user's, a listed third party, or a finding.
- Tables and constants that came from an emulator (opcode tables, sound chip ROM tables, DSP
  coefficient tables, lookup tables with an emulator's variable names). Facts about hardware are
  free; a copied table with the source's layout and names is copied code.
- **Measure it, do not judge by eye.** With the emulator's source at hand, compare every source line
  of the project (comments and spacing removed, 18 characters or more) with the set of all such
  lines in the emulator, and list per file how many are the same and which emulator file they are
  from. A copied file shows as 70% and more; a model "written beside" the emulator shows as 5 to
  20% (the same names for state, some identical statements), which is worth saying plainly: under
  the GPL it should be treated and credited as derived in part. Under 3% is shared vocabulary.
  A model that was checked "state by state" against an emulator has that emulator's state layout.
- Patches to an emulator (for a reference build) quote its lines as context: count them.
- Comments that say where a piece was learned from ("as MAME does", "like Ymir"). They are fine as
  credit for a fact, and are the places to look for code that was taken rather than rewritten.
- `git log --all --diff-filter=A --name-only` for emulator files that were once in the history.
  The public repo starts from one fresh commit, so old history is not published, but say so.

**Getting a copied file out** (a copied video chip counter model, for example): write a new file with its
own structure and names that follows the same hardware rules, change its callers to the new
interface, and prove it three ways before deleting the old one: a differential test in the
scratchpad that compiles the old file (from `git show`, in another namespace) beside the new and
compares every output over random and edge inputs (millions of cases run in seconds; print
progress unbuffered, and expect the old code to have inputs it never finishes on); the game's
per-frame hashes unchanged; the reference build's own check. Say in the notices that it was written
by someone who had read the original: it is not clean-room. A patch to the emulator moves to a
separate repository beside the port, found through a make
variable, and the audit then fails on any patch file.

**b. What does the shipped program run?** For the default build target, with numbers:

- Is any emulator linked? Read the build files for the default target, and check the built binary
  (`nm`/`otool -L`/`strings`) for emulator symbols. A reference build target (`make ref`) may link
  one as a development tool, but it must be optional, off by default, fetched by the developer
  (not a submodule the public repo needs) and absent from release binaries.
- Game CPU code: how much is translated ahead of time, how much falls back to an interpreter at
  run time (count the fallbacks in a full movie run; the count and the instruction list), how much
  is hand-written readable code (routines and lines).
- Hardware: for each part (CPUs, video, sound, timers, input, storage, BIOS calls, coprocessors),
  one of **native** (the game's library call replaced, no hardware modelled), **own model**
  (hardware modelled in the project's own code), **interpreted** (a CPU run by an interpreter at
  run time, for example a sound CPU), or **emulator** (someone else's code).
- BIOS and firmware: does the program need the system's BIOS or any firmware file? If it does,
  say so plainly; it is a second file the player must supply and a legal point.

Present it as a table of parts with those four words, plus the line counts by directory
(`git ls-files | xargs wc -l` grouped). "Own model" is not emulator code but it is not the end
state either; say which parts are still own-model or interpreted and what going native would take.
Take the figures from the build and a run, and check PROGRESS.md against them rather than
copying it.

**c. What is still wrong against the stated end state** ("100% native, readable")? A short list,
ordered by what a public reader would object to first.

## 2. Platforms

The usual target is **macOS, Linux (SteamOS included) and Windows**.
"Runs" means built and started, not "should build".

For each of: macOS arm64, macOS x86_64, Linux x86_64 (SteamOS: Steam Deck, Steam Machine), Windows
x86_64 (and Android, Linux arm64 if the project has them), report one of:

- **Runs, played by hand** (by whom, when)
- **Runs** (built, and a headless movie run gives the same hashes as the Mac)
- **Builds** (never started)
- **Not built** (and what stops it)

How to find out, cheapest first:

1. Read the build files and `git grep` for what ties the code to one system: `__APPLE__`, `_WIN32`,
   `__linux__`, `<unistd.h>`, `<sys/mman.h>`, `mmap`, `fork`, `dlopen`, `/Users/`, `~/Library`,
   Metal or CoreAudio used directly, compiler flags only clang takes, `-march`/NEON/SSE intrinsics
   without a fallback, assumptions about byte order and pointer size in generated code, computed
   goto, `__int128`, very large generated files that MSVC cannot compile.
2. Build Linux in a container: x86_64 Ubuntu 24.04 (`docker build --platform linux/amd64`, the
   Dockerfile in fighting-vipers-recomp's or muscle-march-recomp's `tools/release/`). Then **run it there** with the disc
   mounted read-only (`-v <disc folder>:/disc:ro`, `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy`):
   the same input movie with `--hash-log`, and `cmp` the log with the Mac's. Equal hashes for
   thousands of frames (state, picture and sound) is what "Runs" means.
3. Build Windows in the same container by cross-compiling with MinGW-w64 (`windows.sh`,
   `mingw-w64.cmake`), and run it under Wine in a container
   (`wine64 game.exe --disc 'Z:\disc\...' ...`). Its hash log has CR LF line ends: compare with
   `tr -d '\r'`. What breaks first: POSIX-only calls (`gmtime_r`, `posix_spawn`), DLLs that were
   meant to be static (pass `-DZLIB_USE_STATIC_LIBS=ON` and delete the CMake cache, which remembers
   the DLL; the script should fail on any DLL it does not ship).
4. Also run, with no game: the launcher's `--screenshot` in the Linux container, and the game's
   `--list-features` on each. These are what CI can run.
5. CI on all three (GitHub's `macos-14`, `ubuntu-24.04`, and `windows-latest` with MSYS2 MINGW64)
   is the lasting proof. The game file is never in CI, so CI builds the program with no translated
   code, the launcher and every test that needs no game, and starts both.

**The GPU renderer on Vulkan, with no window, on a Steam Deck** (over ssh, nothing
appears on its screen): SDL's `offscreen` video driver gives SDL_GPU its Vulkan backend where
`dummy` gives none (`SDL_VIDEODRIVER=offscreen SDL_AUDIODRIVER=dummy game --headless --video gpu
--shot-every N:prefix`). Bring the pictures back and compare them with the Mac's Metal pictures of
the same movie (the toolkit's `pngdiff.py`): a fraction of a percent of pixels differing is two GPUs
drawing edges; look at one picture as well. **Measure the speed there too**, because the Deck is the
slowest machine the port must hold 60 on: time a whole movie in software and on the GPU. A
headless GPU run reads the picture back every frame and waits for it, which a window never does,
so time it with the read-back off (`SATRECOMP_GPU_NO_READ=1` in satrecomp; add such a switch where
there is none) and report frames a second with the features on as well.

macOS: build the app for both `arm64` and `x86_64` (`CMAKE_OSX_ARCHITECTURES="arm64;x86_64"`, SDL
static built the same way) and run the Intel half under Rosetta (`arch -x86_64`) against the hashes.

What this still cannot show, and is reported as not checked: the picture watched in a window,
sound heard, a gamepad, a real Windows PC, an Intel Mac.

A recomp's generated code needs the player's game file, so find out and state **what a release
binary holds**. Measure it: the program's size with and without the translated code, and how fast
the build without it runs (the interpreter alone).

**What the release holds is the user's decision, so ask.** It is the largest legal question a recomp
has. Put it in one plain paragraph with the figures, naming the rights holder (the risk is not the
same for every one), and record the answer in the legal audit. The forms are:

- binaries with the translated code: easiest for players, and many published recompilations do it,
  but it distributes a derivative of the game's code;
- binaries with no game code (interpreter only, or translating on the player's machine): nothing
  of the game's is distributed, slower, and a different timing to test;
- source only.

The binaries are built by someone with the game, on their machine, never by CI. CI builds the
program with no translated code only to prove it compiles and starts on each system.

**Putting a build on the Steam Deck for the user to play** (over ssh, if they have
set it up): `scp` the Linux archive to `/home/deck/Applications/`, unpack, and run the
headless hash check there against the user's own copy of the game on the Deck.
Then make it appear in Game Mode, which unpacking alone does not: write the launcher's
`launcher.ini` in `~/.local/share/<Game>/` with the game file's path if there is none, write the two
desktop entries the launcher's "Add to Steam" writes (`<id>.desktop` with `--play`,
`<id>-launcher.desktop`), and run `steamos-add-to-steam <entry>` for each with `DISPLAY`,
`XDG_RUNTIME_DIR` and `DBUS_SESSION_BUS_ADDRESS` taken from the running `steam` process's
environment. Check `shortcuts.vdf` has them. In Game Mode a port starts full screen by default
(the toolkit's launcher description: `XDG_CURRENT_DESKTOP=gamescope`, `SteamGamepadUI`, `SteamDeck`).

The device checks the Mac cannot do (a real Steam Deck, a real Windows PC, a gamepad on each) are
listed as "not checked by a person".

## 3. Legal audit

Written to a notes folder **outside git**, with these parts (verdict, what the repo contains, where the
code came from, names and trademarks, the history, licence, checks added, decisions for the owner
to confirm, not done). This is an engineer's audit, not legal advice; say so in it, and name the
points where the user should decide or ask a lawyer.

Check, and record what was run:

- **Game data in the tree or the history.** `git ls-files` by type and by size (anything over
  about 500 KB is looked at), `file` on every binary file, `git log --all` for files that were
  ever added then removed (`--diff-filter=D`). ROMs, discs, BIOS, save states (a save state
  holds the game's RAM and often its code), memory dumps, screenshots and recordings of the game,
  sound rips, fonts and graphics taken from the game, text tables copied from the game.
- **Things derived from the game.** Disassembly, generated C, block and entry lists, symbol maps,
  input movies (a movie is the user's key presses and is fine; a movie file that embeds a save
  state is not), names headers (addresses and field names found by the user are facts and fine;
  long runs of the game's own strings or tables are not), hashes of the game file (fine).
  Readable rewrites of game routines are the hard case: they are the user's code expressing the
  game's behaviour. Decomp projects publish these routinely, and it is the accepted practice, but
  it is not settled law. State it as a known risk the user accepts, not as cleared.
- **BIOS, keys, firmware.** No BIOS file, no key, no key-derived constant, no hash that is itself
  a key. If the program needs a BIOS, the README says the player supplies it from their own
  console, and nothing replaces it with a copy.
- **Proprietary SDKs and debug tools.** No headers, libraries, sample code or documentation from
  a console maker's SDK (Sega SGL/SBL, Nintendo SDK, Xbox XDK, Capcom or arcade service tools),
  no leaked source, no symbols or debug files from a leak, no names taken from a leaked symbol
  map. `git grep` for the SDK's function prefixes and file names, and ask where every name in the
  names header came from. Comments that name a BIOS or library call by its public name are a small
  thing: list them and let the user choose. Function names found in the game binary itself (strings, symbols the
  shipped binary carries) are facts from the user's file; names from a leak are not.
- **Circumvention.** Does the program break a copy protection or encryption (DMCA 1201 and its
  equivalents)? Reading an unencrypted disc image or ROM is not circumvention. Decrypting with a
  key is the question (CPS-2, Wii, Xbox): the key must come from the player's own file or device,
  never from the repo. Record what the game's medium has (Saturn's ring check is a property of
  the disc, not of an image).
- **Every third party piece**: name, where from, licence, whether it is compatible with GPL-3,
  whether its notice is in THIRD_PARTY_NOTICES, and whether it is in the source tree, fetched at
  build time, or only in binaries. Include fonts (embedded fonts are distributed in binaries),
  icons, shaders, build scripts and code copied from other ports (which carry their own
  third party notices: recomp-common's wiiparty-recomp credit, SDL 3, Dear ImGui, Inter).
  Emulators used as references during development are credited for the facts, and their licence
  matters only if code was taken (part 1).
- **Release binaries.** List exactly what is inside each (`unzip -l`, `tar tf`, `strings`): no
  game data, no BIOS, translated game code only if the user chose that (part 2), no absolute paths with the user's name, no debug files that hold
  them, the licences of everything linked statically, and the offer of source GPL-3 requires
  (the tag's source on GitHub satisfies it).
- **Names and trademarks.** The game's and the maker's names are used only to say what the
  program works with. A disclaimer in the README and the launcher: not affiliated, the game is
  not included, the player needs their own copy. No logos, box art or title-screen art used as
  the project's own branding. Screenshots of the game in the README are the usual practice and
  are a small risk; say so and keep them few.
- **Wording.** Nothing in the README, docs, issue templates, commit messages or code comments
  tells a reader where to find game files, BIOS or keys online, or names a ROM site. It says how
  to dump one's own copy, or links to a neutral dumping guide.
- **Personal data.** Home paths (`/Users/<name>`), machine names, e-mail addresses other than
  the commit author's, tokens, the user's device addresses (Steam Deck IP), private repo names
  of ports that are not yet public.
- **Authorship.** The code was written with AI assistance, if it was; say so in the audit,
  and whether the commit trailers do.
- **The history.** The public repo is one fresh commit; the private history goes to a private
  `<repo>-archive`. So problems that are only in old commits are closed by that, and are listed.

End with: verdict, the blockers, the decisions the user must make, and what was not checked.

## 4. The open source project

`tmcleroy/muscle-march-recomp`, `tmcleroy/recomp-common` and `tmcleroy/fighting-vipers-recomp`
(the fullest set: `tools/audit.sh`, `tools/ci_smoke.sh`, `tools/release/`,
`.github/`, `docs/BUILDING.md`, `docs/RELEASING.md`) are the templates. They are GPL-3; copy their files
and change them rather than writing these from nothing.

Files, at the repo root unless said:

- A license line (`SPDX-License-Identifier`) and a copyright line at the top of every source file
  (after a `#!` or `#version` first line; the generator of a generated file writes it too), and an
  audit check that none is without. Rebuild and compare the hashes afterwards.
- `README.md`: what it is in two sentences, the disclaimer, screenshots, a status line (what
  works, what does not), download and the three steps to play (get the release, supply your own
  game, press Play), features, controls, building in brief with a link, how it works in brief
  with a link, licence and credits. Screenshots in `docs/screenshots/`: the launcher's pages
  (taken with `--screenshot`, no window), and three to five of the game showing the features
  (widescreen against original, training mode with its displays, the in-game menu), taken with
  the game's own screenshot flags from a movie, never a screen grab. PNG for the launcher, JPEG
  for game pictures, each under about 300 KB.
- `LICENSE` (GPL-3), `THIRD_PARTY_NOTICES.md`, `CONTRIBUTING.md` (how to build, the gate, the
  hard rules a contributor must follow: no game data, no SDK or leaked material, clean-room
  expectations, features opt-in, no added input lag, both gamepad and keyboard), `CODE_OF_CONDUCT.md`
  (Contributor Covenant), `SECURITY.md` (how to report; short), `CHANGELOG.md` (Keep a Changelog),
  `VERSION`.
- `.github/`: `ISSUE_TEMPLATE/bug_report.md`, `feature_request.md`, `config.yml` (blank issues
  off; a note that requests for game files are closed), `PULL_REQUEST_TEMPLATE.md` with the
  no-game-data tick box, `workflows/ci.yml` (audit, build and tests on macOS, Linux and Windows),
  `workflows/release.yml`.
- `docs/`: `BUILDING.md` (each platform), `FEATURES.md`, `ROADMAP.md`, `PORT.md` or the toolkit's
  docs (how it works), `STEAM_DECK.md` when there is something to say, `RELEASING.md`.
- `tools/audit.sh` and `make audit`: no game file types, no keys, no home paths, no generated
  code, no large files, no pictures outside `docs/screenshots/`, no SDK names, no submodules, no
  emulator's sources, no words that point to game files, every file marked as another project's
  is listed in THIRD_PARTY_NOTICES. Run it while writing it: its first run finds real things. Run before every push and in CI.
- `tools/release/`: `common.sh` (the two builds, SDL 3 built static once into a prefix that both
  the game and the launcher find, the license texts), `macos.sh` (an app bundle, SDL static, ad-hoc
  signed; say that Gatekeeper will warn; pass `-DSDL3_DIR` so Homebrew's SDL is not found),
  `linux.sh` (in the container; static libstdc++; tarball or AppImage), `windows.sh` (zip with
  `SDL3.dll`), `all.sh`, `notes.sh` (a version's section of the changelog), and
  `check_archive.sh`, which every script runs on what it is about to pack: no game data, no
  emulator's name and no home path in any program (`strings`), the license texts present.
- The existing README of a private port is usually the toolkit's description: move it to
  `docs/TOOLKIT.md` and write the player's README new. Take out the names of ports that are still
  private.

The tagged release process, written in `docs/RELEASING.md`:

1. `VERSION` and `CHANGELOG.md` are updated in a PR; the gate and the audit pass.
2. `git tag -a vX.Y.Z` on main and push the tag.
3. `release.yml` runs on `v*` tags: checks the tag against `VERSION`, runs the audit, and makes a
   **draft** GitHub release with the changelog's section as its notes (it fails if there is none).
   A tag with `-beta`/`-rc` is marked pre-release. It builds nothing: CI has no game.
4. The maintainer builds the downloads from the tagged, clean commit (`tools/release/all.sh`),
   tries each one, uploads them with `SHA256SUMS.txt` (`gh release upload`), and publishes the
   draft (`gh release edit --draft=false`). A published release's files are never replaced.

Versions start at `0.1.0-beta.1` and stay pre-release until someone has played every platform's
build by hand.

Going public itself (the last step, only on the user's word): a fresh repo from one squashed
commit, the private history pushed to a private `<repo>-archive`, the audit run on the fresh
tree, then the visibility change or the new repo, then the first tag. After that the repo follows
the public rules: gate and audit before every push, and it does not name ports that are still
private.

Before the PR, build a fresh clone of the branch in the scratchpad the way CI will (`make`,
`make launcher`, the smoke script, the audit): it has no game data, so it shows what a stranger
gets.

## The report

One message, in the four parts, each starting with its verdict. Then one list of **blockers**
(what stops a public release today), one list of **decisions for the user**, and one of **not
checked by a person**. Say what was changed in the repo (branch, PR) and where the legal audit
file is.
