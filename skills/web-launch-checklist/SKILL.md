---
name: web-launch-checklist
description: Runs a pre-release check on a browser game and produces a go / no-go report: cold load on mobile and desktop, size budget, console errors, audio unlock, pause on tab hide, touch and keyboard input, saves across reload, store page assets, credits and licences, analytics consent, and a day-one rollback plan. Use before the first public release or a big update of a web game. Not for Steam or itch.io store setup (`steam-publish`, `itch-publish`).
---

# Web game launch checklist

A web game gets one chance per player: if the first tap does nothing, or the page is
white for eight seconds on a phone, they leave and do not come back. This skill walks a
finished build through the checks that most often fail on launch day and ends with a
clear go / no-go and a rollback plan.

The checklist is for the **built output** that players will receive, not the dev server.

## When to use

- The game is "done" and about to go public for the first time.
- A large update is about to replace the live version.
- The user asks "is this ready to ship?" or "what did I forget?".

**Not this skill:** Steam depots and store pages (`steam-publish`), itch.io pages and
upload settings (`itch-publish`), deep frame-rate work (`performance-optimization`),
writing the patch notes themselves (`patch-notes`), cheating and tampering
(`game-security`).

## Ground rules

- **Mark each item PASS, FAIL, or NOT CHECKED.** If you could not run the build or
  could not test on a phone, say NOT CHECKED. Never mark PASS from reading code alone
  when the item needs a real run (audio, touch, load time).
- **Ask the user to test what you cannot.** Phone checks usually need the human. Give
  them a short numbered script and collect their answers.
- **Do not fix silently during the audit.** List failures first. Offer fixes after,
  smallest first, and wait for an OK before changing build settings or deleting files.

## Workflow

1. **Find the build.** Locate the release output (`dist/`, `build/`, `export/web/`,
   or whatever the build script writes). If there is no build, ask the user to run
   their build command, or run it yourself if it is plainly documented in the project.
2. **Measure the build.** Total unpacked size, file count, largest 10 files. Confirm
   `index.html` sits at the root and every path inside it is relative.
3. **Serve it locally** with any static server and open it in a browser with a cold
   cache (private window, or devtools "Disable cache"). Watch the console and network
   tabs from first byte to first playable frame.
4. **Run the checklist below** section by section.
5. **Hand the phone script to the user** for items that need a touch device.
6. **Write the report** in the output format at the end, including the rollback plan.

## Checklist

### 1. Loading

- [ ] Cold load to first interactive screen: **≤ 3 s on desktop broadband, ≤ 6 s on
      a mid-range phone on 4G** (devtools "Fast 4G" throttling is a fair proxy).
- [ ] Something visible within **1 s**: a background colour, title, or progress bar,
      never a blank white page.
- [ ] Loading bar actually moves; it does not sit at 0 % then jump to 100 %.
- [ ] No 404s in the network tab (missing fonts, sprites, `favicon.ico` is fine to skip).
- [ ] Works when served from a sub-path (e.g. `/games/my-game/`), not only from `/`.
      Absolute paths like `/assets/x.png` are the usual cause of failure.
- [ ] No requests to `localhost`, a dev IP, or a dev API.

### 2. Size budget

| Item | Target | Hard warning |
|------|--------|--------------|
| Total download before first play | ≤ 5 MB | > 15 MB |
| Any single image | ≤ 500 KB | > 2 MB |
| Any single audio file | ≤ 1 MB | > 3 MB |
| JS bundle (minified) | ≤ 1 MB | > 3 MB |
| Source maps shipped | none | any `.map` with full source |

If over budget, list the top offenders and their likely saving; deeper asset work
belongs to `asset-audit`.

### 3. Console and errors

- [ ] Zero uncaught errors and zero failed promises from load through one full run.
- [ ] No debug output spam (more than ~5 logs per second is noise).
- [ ] Debug flags off: god mode, level skip, FPS overlay, free currency, test menus.
      Search the code for `debug`, `cheat`, `godMode`, `DEV`, `TODO remove`.
- [ ] A global error handler shows a friendly "something went wrong, reload" message
      instead of freezing on a black canvas.

### 4. Audio

- [ ] No sound plays before the first user gesture, and nothing errors because of it.
- [ ] Audio starts on the **first** tap or key press, not the second.
- [ ] Mute button exists and its state is remembered after reload.
- [ ] Music does not double up after restarting a run or returning to the menu.

```js
// Resume the audio context on the first gesture, once.
const unlock = () => { ctx.resume(); removeEventListener("pointerdown", unlock); removeEventListener("keydown", unlock); };
addEventListener("pointerdown", unlock);
addEventListener("keydown", unlock);
```

### 5. Focus, pause and lifecycle

- [ ] Switching tab or minimising pauses the game and the music.
- [ ] Coming back does not jump the simulation forward (clamp large frame deltas to
      ~100 ms).
- [ ] Phone lock / unlock and rotating the device do not break the layout or input.

```js
document.addEventListener("visibilitychange", () => {
  if (document.hidden) game.pause(); else game.resumeAfterFocus(); // resume can wait for a tap
});
```

Godot web exports: handle `NOTIFICATION_APPLICATION_FOCUS_OUT`. Unity WebGL: set
`Application.runInBackground = false` or handle `OnApplicationPause`.

### 6. Input

- [ ] Playable with touch alone, keyboard alone, and mouse alone, or the page says
      clearly which one it needs.
- [ ] Touch targets ≥ **44 × 44 CSS px**; nothing important hides under a thumb.
- [ ] Page does not scroll, zoom, or show a text-selection bubble while playing
      (`touch-action: none` on the canvas, prevent default on game keys like Space and arrows).
- [ ] Keys still work after clicking outside and back into the game.
- [ ] Layout fits portrait and landscape at 360 × 640 and 1920 × 1080 without cut-off UI.

### 7. Saves and progress

- [ ] Progress survives a hard reload.
- [ ] A corrupted or old-version save does not crash the game; it falls back to defaults
      and keeps a backup if possible.
- [ ] Private browsing or blocked storage does not crash the game (wrap storage in try/catch).
- [ ] "Reset progress" asks for confirmation.

### 8. Store page and presentation

- [ ] Title, one-line hook, and a description of **2–4 short paragraphs** that says
      what you do in the first minute.
- [ ] Cover image that reads at thumbnail size (try it at 200 px wide).
- [ ] 3–5 screenshots of real gameplay, not menus.
- [ ] Controls listed for each input method.
- [ ] `<title>` and favicon set in `index.html`.

### 9. Credits, licences, privacy

- [ ] Every third-party asset (art, audio, fonts, code) has a source and licence
      recorded; CC-BY items are credited in game or on the page.
- [ ] No assets with "non-commercial" or unknown licences if the game earns money.
- [ ] AI-generated assets are labelled if the platform or the tool's terms require it.
- [ ] Analytics or ads: off until the player consents where the law requires it, and
      the game still works if they say no or a blocker removes the script.
- [ ] No API keys or private tokens in the shipped JS (search for `key`, `secret`, `token`).

### 10. Day-one plan

- [ ] The previous build is kept and labelled, so rollback is one upload, not a rebuild.
- [ ] Rollback trigger agreed with the user in advance, for example: game will not load
      for any player, saves are wiped, or a crash in the first 2 minutes for many players.
- [ ] Where players will report bugs is known (comments, a form, an email).
- [ ] A hotfix rule: day-one fixes touch only the broken thing, with no new features
      and no balance changes unless that is the bug.
- [ ] If the update resets saves or leaderboards, that is said up front in the notes.

## Phone test script for the user

Hand this over when you cannot test a touch device yourself:

1. Open the game link on your phone with Wi-Fi off (mobile data). Count seconds until you can play.
2. Tap once. Did sound start on that tap?
3. Play for one minute. Did the page scroll or zoom by accident?
4. Switch to another app for 10 seconds, then come back. Was the game paused?
5. Rotate the phone. Does everything still fit?
6. Close the tab, open the link again. Is your progress still there?

## Output format

```markdown
# Launch check: <game name> <version> (<date>)

**Verdict:** GO / GO WITH KNOWN ISSUES / NO-GO
**Build:** <path>, <size> MB, <file count> files

## Blockers (must fix before release)
1. <item> - <what happens> - <suggested fix>

## Should fix (release is OK, fix in first patch)
1. ...

## Checklist results
| Section | Pass | Fail | Not checked |
|---------|------|------|-------------|
| Loading | 4 | 1 | 1 |
| ...     |   |   |   |

## Not checked (needs the user)
- <item> - <why>

## Rollback plan
- Previous build: <where it is>
- Roll back if: <agreed triggers>
- Player message if rolled back: <one sentence>
```

A **blocker** is anything that stops a player starting, loses their progress, or
breaks a licence. Everything else is "should fix". The user decides the final GO.

## Publishing on AI Game5

- Build limits: unpacked build **≤ 12 MB and ≤ 500 files**, with `index.html` at the
  root. Check these numbers in step 2; going over is an automatic blocker.
- The game runs in an iframe on a separate game domain, so keep every asset path
  relative and do not assume the page owns the top window.
- Load the SDK with `<script src="/sdk/v1/ai5.js"></script>` and `await AI5.ready()`.
  Test once with the SDK missing (open the build locally): the game must still start and play.
- If you use leaderboards, confirm a run calls `AI5.leaderboards.start("main")` at
  the start and `AI5.leaderboards.submit(runId, score)` with an integer at the end.
- If you use cloud saves, check both a signed-in player and a guest (guest saves fall
  back to local storage).
- Write the update notes once in the game's original language; translations are optional.
