# game-recomp

A [Claude Code](https://claude.com/claude-code) skill for turning a game binary into a native port: static
recompilation, replacing the hardware, readable rewrites, features, checking against the original, and
preparing the repo for release. It is the working method behind
[cps2recomp](https://github.com/tmcleroy/cps2recomp), [satrecomp](https://github.com/tmcleroy/satrecomp) and
the other ports listed in [repos.md](skills/game-recomp/references/repos.md).

It is guidance for the agent, not a tool that ports a game by itself. You supply your own copy of the game.
It contains no game files.

## Install

```sh
git clone https://github.com/tmcleroy/game-recomp-skill
mkdir -p ~/.claude/skills
cp -R game-recomp-skill/skills/game-recomp ~/.claude/skills/
```

Then start Claude Code and ask for a port, or type `/game-recomp`.

## What's in it

- `SKILL.md`: the rules, the repo shape, the path from binary to native, features and working habits
- `references/repos.md`: open source toolkits to build on, and what to take from each
- `references/harness.md`: checking a port the way a play-tester would
- `references/release.md`: the audit and preparation before a port goes public (an engineer's checklist,
  not legal advice)

The rules are opinionated: original accuracy by default, no added input lag, every gameplay change
opt-in. Edit them to suit your project.

## License

GPL-3.0. See [LICENSE](LICENSE).
