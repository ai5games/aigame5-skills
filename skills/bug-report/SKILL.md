---
name: bug-report
description: Turn a vague "it's broken" into a reproducible bug report (steps, expected vs actual, environment, severity and priority), scan game code for the usual bug classes, and walk a small, safe fix-and-verify loop. Use for player bug reports, "the game freezes when…", hunting likely bugs before release, or fixing one bug without breaking others. Not for slow frame rates, memory growth or load time (`performance-optimization`), and not for automated browser QA (`web-game-playtest`).
---

# Bug report

A bug is only fixable once someone else can make it happen on purpose. This skill turns a
fuzzy description into a report that reproduces, finds the code that is probably responsible,
and fixes it with the smallest change that can be verified. It also has a scan mode that looks
for the bug classes small web games hit most often.

## When to use

- A player or tester says something broke and the description is thin.
- You want a list of likely bugs in a file or system before shipping.
- A bug is confirmed and needs a careful fix that does not cause two new ones.

**Not this skill:** frame drops, stutter, memory leaks you can only see in a profiler, slow
loading (`performance-optimization`); scripted browser runs (`web-game-playtest`).

## Modes

| Mode | Trigger | Result |
|---|---|---|
| Report | a description, screenshot or player message | one bug report in the format below |
| Scan | "find bugs in X", a file or folder | ranked list of suspected bugs, each a short report |
| Fix | a report the user wants fixed | minimal patch, regression check, verify note |

If the request does not say which, ask once.

## Report mode

1. **Extract what is known**: what happened, where in the game, what the player did just
   before, how often, on what device and browser. Mark every guess as a guess.
2. **Ask for the missing pieces** that block reproduction, at most 4 questions in one message.
   Most useful, in order: exact steps; does it happen every time; device + browser; did it
   work in an earlier version.
3. **Search the code** for the screen, entity or action named in the report (grep for UI
   text, event names, function names) and list the likely files. Do not change anything yet.
4. **Try to reproduce** if you can run the game. Write the shortest step list that triggers it.
   Remove any step that is not needed; 3 to 6 steps is typical.
5. **Rate severity and priority** with the tables below. Severity is impact; priority is when.
6. **Write the report** in the output format. If the project already keeps bug files or an
   issue tracker, match that format and ask before creating any file.

### Severity

| Level | Meaning | Examples |
|---|---|---|
| S1 Critical | game cannot be played or progress is lost | crash on start, save wiped, stuck with no way out |
| S2 Major | a main feature is broken, game still playable | score not submitted, level 5 unbeatable, no sound on iOS |
| S3 Minor | wrong but has a workaround | button needs two taps, wrong tooltip value |
| S4 Cosmetic | looks off, no gameplay effect | overlapping text, 1 px gap, typo |

### Priority

| Level | Rule of thumb |
|---|---|
| P1 Now | S1, or S2 that hits more than ~10% of players |
| P2 Next update | other S2, S3 on the main path |
| P3 Backlog | S3 off the main path, S4 |
| P4 Won't fix | accepted; record why |

The person decides final priority. Propose it; do not overrule them.

### Frequency words

Always (every attempt), Often (more than half), Sometimes (10 to 50%), Rare (under 10%). For
Rare bugs, write down what was different on the attempts that failed: time played, tab
switches, fast input, slow network.

## Scan mode

Read the target code and check each class below. Report only suspicions you can point to a
line for; skip style issues.

| Class | What to look for |
|---|---|
| Frame-rate dependence | movement or timers that add a fixed amount per frame instead of `speed * dt`; game runs 2x fast on 120 Hz screens |
| Huge delta after a pause | `dt` not clamped after a hidden tab; player tunnels through walls on return |
| State not reset on restart | score, timers, arrays, flags or `setInterval`s that survive "Play again" |
| Listener leaks | `addEventListener` in a scene or restart function with no matching remove; input fires twice after a restart |
| Timers outliving their scene | `setTimeout` / tweens that call into a destroyed object |
| NaN and Infinity | division by a length or count that can be 0; `parseInt` on missing data; one NaN spreads to positions and scores |
| Off-by-one | `<=` on array length, last level unreachable, wave 0 vs wave 1 |
| Save corruption | writing partial state, no version field, `JSON.parse` without try/catch, old saves missing new keys |
| Race on load | using an image, sound or SDK before its promise resolves; works locally, fails on slow networks |
| Audio unlock | audio created before the first user gesture; silent on iOS Safari |
| Float comparison | `===` on accumulated floats; `x === 100` never true |
| Input edge cases | key held through a scene change, touch and mouse both firing, two-finger tap |
| Mutating while iterating | removing enemies from the array being looped forward |

Two short examples of the most common pair:

```js
// Frame-rate dependent: speed differs on 60 Hz and 144 Hz screens.
player.x += 5;
// Fixed: pixels per second, with dt clamped so a long pause cannot teleport.
const dt = Math.min((now - last) / 1000, 0.05);
player.x += 300 * dt;
```

```js
// Leak: every restart adds another listener, so one key press acts twice, three times...
function startGame() { window.addEventListener("keydown", onKey); }
// Fixed: remove what you add, or register once outside startGame.
function stopGame() { window.removeEventListener("keydown", onKey); }
```

Godot: the same classes apply; use `delta` in `_process`, disconnect signals in `_exit_tree`
or use `CONNECT_ONE_SHOT`. Unity: use `Time.deltaTime`, unsubscribe events in `OnDisable`.

Rank scan results by severity times likelihood and give at most 10. Say "suspected" until
reproduced.

## Fix mode

1. **Reproduce first.** If you cannot reproduce, say so and ask for more detail rather than
   guessing a fix.
2. **Find the cause, not the symptom.** Explain in one or two sentences why it happens.
3. **Propose the smallest change** that removes the cause. Show the diff before applying it if
   it touches more than one file or more than ~20 lines.
4. **Do not refactor along the way.** Note other problems you saw; fix them separately.
5. **Check for siblings.** Grep for the same pattern elsewhere and list the hits; fix them only
   if the user agrees.
6. **Verify**: run the original steps, then the main path once (start, play a round, restart,
   reload). Run the project's tests if it has any.
7. **Write the verify note** (below). A bug is closed only after verification; "should be
   fixed" stays open.

### Safety rules

- Never delete files, reset saves, force-push, rewrite history or run mass find-and-replace
  without the user's explicit OK.
- If the fix changes the save format, keep old saves loading (add defaults for new keys, bump
  a version field) and say so in the report.
- If the fix changes scoring, flag it: old scores may no longer be comparable.
- For a live game with an S1 bug, prefer the quickest safe fix now and a proper fix later;
  keep the previous build available so it can be rolled back.
- When the cause is in an engine, library or plugin, write a draft issue for their tracker in
  the report and let the user decide whether to file it.

## Output format

Always produce this for each bug:

```markdown
## [Short title: what breaks, where]

Severity: S1-S4 · Priority: P1-P4 · Frequency: Always/Often/Sometimes/Rare · Regression: yes/no/unknown
Environment: game version or commit · device · OS · browser · screen size if relevant

### Steps to reproduce
Preconditions: (save state, level, settings)
1.
2.
3.

Expected: ...
Actual: ...

### Evidence
Console errors, screenshot description, save snippet. Mark guesses as guesses.

### Likely cause
Files and lines, one or two sentences on why. "Unknown" is allowed.

### Fix (if done)
What changed, why it is safe, siblings found.

### Verified
Steps re-run on: (build/date) · Result: fixed / not fixed / could not verify
```

For scan mode, put a ranked table first (title, severity, file:line, confidence), then the
short reports.

## Checklist before handing back

- [ ] Steps are numbered, minimal, and start from a known state.
- [ ] Expected and actual are both written, each in one sentence.
- [ ] Environment names the browser and device, not just "phone".
- [ ] Severity and priority are proposals the user can change.
- [ ] No file was deleted or rewritten without permission.
- [ ] Fixes were re-tested with the original steps.

## Publishing on AI Game5

- Games run inside an iframe on a separate game domain. Bugs that only appear there are often
  about focus (keys ignored until the player clicks the game), audio unlock, or storage being
  unavailable in some private modes. Include "embedded on the site" or "opened directly" in
  the environment line.
- If the SDK script `/sdk/v1/ai5.js` fails to load, the game must still run offline. A crash
  when `AI5` is undefined is an S1.
- Leaderboard submissions must be integers: `AI5.leaderboards.submit(runId, Math.round(score))`.
  A NaN or float score is a bug; so is reusing one `runId` for several runs.
- When the fix ships, mention it in the update notes so players who reported it know.
