---
name: first-minute-onboarding
description: Reviews and fixes the first 60 seconds of a web game. Measures time to first input (target under 10 s), teaches one mechanic at a time by doing, uses short prompts that match the player's input device, gets a first success within about 30 s, shows the goal, makes fail-and-restart take under 2 s, and remembers the tutorial for returning players. Includes a timed trace and a blocker report. Use when players quit early or say they did not understand. Not for full playtest reports (`playtest-feedback`) or level design in general.
---

# First-minute onboarding

On a game portal, players decide in under a minute. They do not read rules, and they
leave the first time they feel stuck or bored. This skill traces the first 60 seconds
of a game second by second, finds what slows or confuses the player, and proposes the
smallest changes that fix it.

## When to use

- Players leave in the first minute, or comments say "I don't get it".
- The game opens with a text page of rules, a long intro, or a menu maze.
- A new mechanic or game is about to be published and needs a first-run check.

**Not this skill:** a full report from many playtesters (`playtest-feedback`), the
design of later levels, balance tuning.

## Ground rules

- **Measure first, then change.** Every claim in the report needs a timestamp from a
  real run, or is marked NOT MEASURED.
- **Smallest change wins.** Moving a prompt or shortening a timer beats a new tutorial
  level. Propose changes; the user decides what to build.
- **Ask before cutting content.** Removing an intro, a story scene or a menu is the
  user's call. Offer "skip" or "move later" as options.
- **Returning players are different.** Every fix must keep their path fast too.

## Targets

| Moment | Target | Too slow |
|--------|--------|----------|
| Something visible after load starts | ≤ 1 s | > 3 s blank screen |
| First input that does something in the game | ≤ 10 s | > 20 s |
| First success (point, coin, kill, match, cleared gap) | ≤ 30 s | > 60 s |
| The goal is visible or stated | by the first success | never stated |
| Fail → playing again | ≤ 2 s, one input | menu, loading, or > 5 s |
| Text on screen at once | ≤ 12 words | a paragraph |
| Mechanics introduced in the first minute | 1–2 | 4 or more |

"First input" means the player's input moves something in the game. A "Start" button
counts only if it is the only thing between load and play.

## Workflow

1. **Trace the first minute** as a new player (clear the game's saved data first).
   Write a timeline: one line per moment, with seconds since the page started loading.
2. **Trace it again as a returning player** (data kept). The returning path should
   reach play in ≤ 5 s with no tutorial text.
3. **Mark each moment** with one tag: `WAIT` (player can do nothing), `READ` (must
   read to continue), `DO` (player acts), `WIN` (success feedback), `FAIL`, `LOST`
   (player does not know what to do).
4. **List blockers.** A blocker is any `WAIT` over 3 s, any `READ` over 12 words, any
   `LOST`, a first `DO` after 10 s, or a first `WIN` after 30 s.
5. **Propose fixes** using the patterns below, smallest first, each with an expected
   time saved.
6. **Apply the fixes the user approves**, then trace again and compare.
7. **Write the report** in the output format.

## Patterns that fix the first minute

### Get to play fast

- Drop splash screens, logos and intro text before play, or make them skippable
  with any input and shorter than 2 s.
- Title screen: one big "Play" target and nothing else required. Settings can wait.
- Load only what the first level needs; load the rest during play.
- If a "Tap to start" is needed (for audio unlock), make it the title screen itself,
  not an extra step.

### Teach by doing

- One mechanic at a time. Introduce the next one only after the player has used
  the current one once.
- The first room is safe: no way to die, no timer, one obvious thing to do.
- Put the obstacle that needs the mechanic right after the prompt. "Jump" appears
  in front of the first gap, not on a page before the level.
- Prompts disappear as soon as the player does the action, not on a timer.
- Show, don't explain: a pulsing arrow, a ghost hand doing the swipe, a key icon on
  the object.

### Contextual prompts by input device

Show the prompt for the input the player is using, and switch if they switch.

```js
let device = matchMedia("(pointer: coarse)").matches ? "touch" : "keys";
addEventListener("pointerdown", (e) => { device = e.pointerType === "mouse" ? "mouse" : "touch"; });
addEventListener("keydown", () => { device = "keys"; });

const PROMPTS = {
  jump: { keys: "Space to jump", touch: "Tap to jump", mouse: "Click to jump" },
  move: { keys: "← → to move", touch: "Drag left side to move", mouse: "A D or ← → to move" },
};
export function prompt(action) { return PROMPTS[action][device]; }
```

Draw prompts in the game world near the thing they refer to, in large text (at least
18 CSS px at 340×600), with an icon where possible. Keep every string in one table
so it can be translated.

### First success early

- Place a coin, an easy enemy or a free match within the first 5–10 seconds of play.
- Make the first success loud: sound, a small particle burst, a score pop.
- If the game has a score, show it from the start, so the player sees it go up.

### Show the goal

- One line at the start of the first run: "Reach the flag", "Survive 60 s",
  "Clear 10 rows". Keep a small goal indicator on the HUD afterwards.
- A progress bar or distance counter tells the player they are getting somewhere.

### Fail fast, restart fast

- Death to playing again in ≤ 2 s. One tap or key restarts; the game-over screen
  appears after a short beat (0.5–1 s) so the player sees what killed them.
- Early deaths restart at the last checkpoint, not at the title screen.
- Show one hint on the game-over screen if the player died the same way twice
  ("Hold to jump higher").

```js
function onDeath(cause) {
  deaths[cause] = (deaths[cause] || 0) + 1;
  setTimeout(() => {
    showGameOver({ hint: deaths[cause] >= 2 ? HINTS[cause] : null });
    const again = () => { removeEventListener("keydown", again); removeEventListener("pointerup", again); restartRun(); };
    addEventListener("keydown", again);
    addEventListener("pointerup", again);
  }, 700);
}
```

`restartRun()` must reset all run state (positions, timers, spawners, score) without
reloading the page or the assets.

### Remember the tutorial, offer a skip

```js
const KEY = "mygame:tutorialDone"; // prefix with your game id
function tutorialDone() { try { return localStorage.getItem(KEY) === "1"; } catch { return false; } }
function markTutorialDone() { try { localStorage.setItem(KEY, "1"); } catch {} }
```

- Mark it done when the player finishes the tutorial goal, not when it starts.
- Returning players start in the real game. Keep a "How to play" entry in the pause
  menu that replays the prompts.
- If the tutorial is longer than 30 s, show a "Skip" button on it.
- Store a version number instead of "1" if the tutorial changes a lot later, so
  returning players see only the new part.

## Engine notes

- **Phaser:** put the tutorial in its own scene, or as flags in the first level's
  scene; use `this.input.on("pointerdown")` and `this.input.keyboard.on("keydown")`
  to switch the prompt device.
- **PixiJS:** prompts are `Text` objects in the world container, so they move with
  the camera.
- **three.js:** draw prompts as HTML elements positioned over the canvas, using the
  object's projected screen position; they stay sharp and are easy to translate.

## Verification

1. Serve the folder: `python -m http.server 8000`, or `npx serve` if already
   installed, or a small Node `http` server.
2. Open it with the browser automation the environment already has, in a fresh
   profile or after clearing the game's storage keys only.
3. Record timestamps with `performance.now()` from the page (or the automation's
   clock): first paint of something visible, first input accepted, first success,
   first death, back in play after death. Add temporary `console.log("[onb]", name,
   performance.now())` lines if the game has no hooks, and remove them afterwards.
4. Take a screenshot at each moment at **1920×1080**, **900×500** and **340×600**.
   Check the prompt text is readable (≥ 18 CSS px at 340×600), not cut off, and
   names the right input (touch emulation at 340×600 must say "Tap", not "Space").
5. Reload with storage kept. The tutorial must not show again, and play must start
   in ≤ 5 s.
6. Die on purpose twice. Restart must take ≤ 2 s and one input.

A failure is any target in the Targets table missed, a prompt for the wrong device,
a tutorial that repeats for returning players, or a console error. If no browser is
available, say so and give the user this script: open the game in a private window,
start a stopwatch, and note the seconds at first move, first point, first death and
back in play.

## Output format

```markdown
# First minute: <game name>

**Verdict:** OK / NEEDS FIXES
**Measured on:** <browser, viewport>, new player and returning player

## Timeline (new player)
| t (s) | Tag  | What happens |
|-------|------|--------------|
| 0.0   | WAIT | blank page |
| 2.4   | READ | rules page, 85 words |
| 9.8   | DO   | first jump |

## Key numbers
| Metric | Target | Measured | Result |
|--------|--------|----------|--------|
| First input | ≤ 10 s | 9.8 s | PASS |
| First success | ≤ 30 s | 41 s | FAIL |
| Restart after death | ≤ 2 s | 4.5 s | FAIL |
| Returning player to play | ≤ 5 s | | NOT MEASURED |

## Blockers
1. <moment> - <why the player stalls> - <smallest fix> - <time saved>

## Proposed changes (await user OK)
1. ...

## Screenshots
- <path> - <moment, size>
```

## Publishing on AI Game5

- Players see the game first in a ~900×500 desktop frame or a ~340×600 phone frame.
  Check that the first screen and every prompt read well at both sizes.
- The SDK's `AI5.ready()` can take a while and fails when testing locally. Never hold
  the title screen waiting for it; race it with a ~3 s timeout and start anyway.
- Use `AI5.lang()` to pick the prompt language (`zh-Hant`, `zh-Hans`, `en`, `ja`,
  `ko`, `es`). English prompts are required; fall back to English when the player's
  language is missing.
- If the game has its own name-entry screen, remove it and use `AI5.player.nickname`.
  It is one less step before play.
- All games share storage on the game domain, so prefix the tutorial key with the
  game's id and never call `localStorage.clear()`.
- `AI5.track(name, props)` can record onboarding moments (for example
  `track("first_success", { t: 12.3 })`) to see where real players stop.
