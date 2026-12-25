# Checking like a play-tester

Learned from the play-tests of several arcade ports. Every gate passed, and the player still
found, in minutes, bugs that were obvious on screen:
- stages drawn black or with black bands;
- background layers drifting by themselves, or jittering 2 px;
- fighters drawn over foreground pieces;
- two soundtracks at once, and a doubled, clipping KO sound;
- a camera that didn't follow a jump up;
- pieces that never moved;
- a viewer that hung, and a picture frozen after a tag;
- a combo counter that never reset;
- a 3D game drawing one frame in ten;
- a hitbox overlay a frame late;
- flicker, and a Linux-only drift and crash.

The checks weren't wrong. They looked at the wrong things, under the wrong conditions, against the wrong reference.
The more of the game the agent actually sees and hears, the more of these it catches before the user does.

## Why the checks missed them

| What the check did | What it hid |
| --- | --- |
| Compared the new code against the old code it replaced, or against a reference built with the port's own tools (a viewer, a composer, a board model with the same layering) | Any bug the two share. A stage "matched" a viewer that switched the same objects off. A composed picture matched another composed picture with the same layer order. |
| Read internal variables (camera words, state bytes) instead of the picture | A stage drawn black passed. A camera within its tolerance still overshot by a column and back every frame. |
| Ran narrow conditions: one character, one way in, camera always moving, widescreen only, two tags, fixed seeds, default settings | The camera only went wrong with fighters standing still. Viewers hung only with the user's saved animation. Random was seeded 0 every time. Freezes came on the computer's tag at time-over. |
| Gave the new code inputs the real game never gets (the match's own camera words) | The code never had to work from what play actually gives it. |
| Checked states, not rates | Pieces that never move, and scrolling twice as fast, both look "present". |
| Checked "it ran" | A frozen picture, endless black, and a hang inside one frame all "ran". |
| Used generous or blanket tolerances | An allowance of "every frame" guards nothing, and a 2-column tolerance hid a 1-column oscillation. |
| Hashed frames against the port's own earlier output | A wrong picture that stays stable passes: wide-view stage edges painted black, flicker on BIOS screens. |
| Checked that frame N is reached, not the pace | A 3D game drew one frame in ten (a render-done interrupt raced the game's wait). |
| Checked overlay values in RAM | Boxes correct as values were drawn over the next frame's picture. |
| Compared one host with itself | A NaN bit pattern differed between ARM and x86, so Linux drifted from frame 2835. |
| Ran headless only | The quit crash existed only with the real GPU presenter on the device. |
| Took only the recipe's paths | Untaken paths hid a sound command table read backwards and self-modifying code still interpreted. |

## The rules

1. **Look at the picture and listen to the sound, not the variables.** Anything that changes what's on screen gets a
   pixel-level check, and anything that changes sound gets a sample-level one. Internal values only say where to look.
2. **The ground truth is the original game's own code path, run unmodified.** That means the guest game playing its
   own match on that stage, the board drawing its own fight, the reference build's samples. Never use a reference
   produced by code you wrote for the feature. If a tool of your own must be the reference, check it against real
   play first. A wrong reference is a bug of its own: fix it too.
3. **Compare like with like.** Key comparisons on hardware state (scroll registers, camera position), not frame
   numbers. Accept any colour the real game shows at that spot in some frame, so animation phase doesn't fail you.
4. **Measure rates as well as states:**
   - frame pace: frames drawn per second of game time, against the board;
   - motion per frame with the camera held, against the real game's;
   - scroll speed under the same stick;
   - frame-to-frame jitter with everyone standing still;
   - frame times and stalls (max ms per frame, frames over budget);
   - audio level, clipping, and left equal to right.
5. **Layering and overlay timing are their own checks.** A fighter standing behind a foreground piece must be
   covered in your picture where it is in the real game's. Overlays (hit boxes, HUD readouts) are checked on the
   frame they're drawn on, against that frame's picture. Classify objects by the game's own draw order (its list bins and priorities), not by
   guesses from palettes.
6. **Every check has a time limit and a liveness test.** Each run must:
   - reach its last frame;
   - never be black or nearly one colour for more than about half a second while it should be showing something;
   - never show a frozen picture while the game should be moving;
   - finish every frame within a budget.

   A hung run is a failure ("hung"), not a timeout to retry. Sample the hung process (`sample PID` on macOS) for
   the stack.
7. **Sweep the real-play matrix cheaply.** Short headless runs in parallel (a few jobs, `nice`) over:
   - every stage, character and mode;
   - every way in: from the menu, through arcade, re-entering, changing inside;
   - 4:3 and widescreen;
   - CPU and GPU renderers;
   - idle, walking, jumping, attacking, supers and anything that moves the camera vertically;
   - switches mid-fight;
   - computer and player actions alike;
   - several seeds and long runs.

   Partial coverage hid most bugs. Random sessions beat a single recipe. Also send the command paths a recipe
   never sends: menus, sound off, resets, start-over, quit. **Count what wasn't covered** (interpreted blocks,
   routines never called, options never set) and drive it to zero.
8. **Play with the user's settings.** Read the play-test device's settings file (read-only) and run with it. Saved
   choices (an animation, a menu value, a board setting such as mono or stereo) reached code no default run did.
9. **Drive with what play gives, not what the old path gave.** A replacement for a subsystem gets only the inputs
   real play provides, plus timing and random noise, and is then compared against ground truth.
10. **Every failure writes a picture, and you look at the worst ones.** Make it a strip: real | yours | red diff, or
    a contact sheet over time, or a change mask (red where pixels change) side by side. Open it with Read. You'll
    spot in a second what thresholds argue about. Look at your own headless screenshots of every new feature before
    calling it done, never only the numbers.
11. **Be sceptical of harness failures.** Several were reference bugs: the reference's own banner, a palette on a
    clock, two name lists that didn't line up. Look before fixing.
12. **A reported bug gets a check for its whole class, written first.** Run it on the unfixed build and show that
    it fails. Then fix, show it passes, and wire it into the gates. Run the class check everywhere: in cps2recomp it
    found five more bugs the tester hadn't hit yet. Write down why the old checks missed it.
13. **Other hosts and the real presenter are part of the check.** Run the same recipes on the Linux build (Docker),
    and its hashes must equal the Mac's. Before calling a port done, run the real presenter on each target device:
    the GPU, the window and quitting (exit code plus a screenshot). Headless is necessary but not sufficient.
14. **Tolerances are per case, small and documented.** An allowance names the stage or case, the number of frames
    and the reason, and is reported each run. Never use a blanket tolerance or "every frame".
15. **Say what no person has seen or heard.** Headless-only work is reported as such. The user's play-test is still
    the last test, and each play-test report becomes new checks.

## Tools worth having in every toolkit

- **Picture dumps** (half resolution is enough), each frame keyed by the scroll and camera registers, with per-pixel
  marks: which layer, and in front of or behind the fighters.
- **Scripted input:**
  - stick movies that hold the camera still in the middle and at each end;
  - made-up play (idle, then walk, jump, attack, in turn);
  - `--keys` and `--auto` for menus and modes;
  - fixed seeds for repeatability, varied across runs.
- **A ground-truth runner:** the guest or original program playing the same thing, dumped the same way.
- **Judges** in small scripts that read logs, RAM traces (`--trace A-B:file`), WAVs and picture dumps, and print one
  ok or FAILED line per case. They also write the failure strips.
- **Audio sinks:** WAV dumps of native and reference output. Where pacing matters, a frontend sink drained on a
  device's clock at 48 and 44.1 kHz, never a real sound device.
- **Debug logs behind environment variables** (object lists with draw order, per-frame mode state, HUD lines). They
  change nothing when off.
- **GPU runs one at a time machine-wide:** `lockf -k /tmp/recomp-gpu.lock gtimeout -k 10 180 …`, short. Bulk and
  parallel runs are headless with no GPU device, at most about 6 copies, under `nice -n 20`. Unbounded offscreen GPU
  submissions starved WindowServer and rebooted the Mac: fence-wait every offscreen frame.
- **Each gate script has one runner,** and the full suite runs before every merge. Expect it to grow to an hour or
  more as coverage grows, and say how long when starting it.
