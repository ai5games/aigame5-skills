---
name: game-accessibility
description: Practical accessibility for small web games, ranked by impact per effort: remappable keys and one-hand play, hold vs toggle, colour-blind safe palettes and never colour alone, text size and WCAG AA contrast, captions for speech and key sounds, flash limits, screen-shake and motion toggles, assist options, pause anywhere, readable fonts incl. CJK, plus an audit with a report. Use before release, after player complaints, or when adding a settings menu. Not for localization (`game-localization`), not for touch controls (`mobile-touch-controls`).
---

# Game accessibility

Many players have a limit a small game can trip over: colour vision, low vision, one usable
hand, a tremor, photosensitive epilepsy, motion sickness, deafness. Most fixes are cheap if
added early. This skill ranks fixes by impact per hour, gives short code, and ends with an
audit report. Full screen-reader play of a canvas game is out of scope; the report says so.

## When to use

- Before release, when adding a settings or pause menu, or after a complaint such as
  "I can't tell the colours apart", "the text is tiny" or "it made me dizzy".
- The game uses flashing, screen shake, red/green signals, or timed inputs.

**Not this skill:** translating text (`game-localization`); thumb layouts and virtual
sticks on phones (`mobile-touch-controls`).

## Ground rules

- **Ask before** changing the art palette, the core difficulty, or removing an effect the
  author likes. Offer a toggle first; a toggle keeps the author's default intact.
- Keep accessibility settings **on the device**: one `settings` object, loaded from and
  saved to localStorage under a game-specific key. The snippets below read from it.
- Defaults matter more than options: a safe default helps players who never open the menu.

## Fixes ranked by impact per effort

| Rank | Fix | Who it helps | Effort |
|---|---|---|---|
| 1 | Pause anywhere (key, button, tab hidden) | everyone, interrupted players | S |
| 2 | Flash limit (≤ 3 flashes per second) | photosensitive players; legal risk | S |
| 3 | Never colour alone (add shape, icon, text) | ~8% of men (red-green) | S |
| 4 | Text size and contrast (AA 4.5:1) | low vision, small phones, sunlight | S |
| 5 | Screen-shake and motion toggle | motion sickness, vestibular issues | S |
| 6 | Remappable keys, one-hand layout | limb differences, left-handers, AZERTY users | M |
| 7 | Hold vs toggle for held actions | tremor, fatigue, RSI | S |
| 8 | Captions for speech and key sounds | deaf, sound off on a bus | M |
| 9 | Assist options (slow mode, extra lives, skip) | motor and cognitive limits, kids | M |
| 10 | Readable fonts incl. CJK | low vision, dyslexia, Asian players | S |

S = under an hour, M = a few hours. Work top-down; skip rows the game makes irrelevant.

## 1. Pause anywhere

- A visible pause button (at least 44×44 CSS px) plus `Escape` and `P`.
- Auto-pause on `visibilitychange` (hidden) and window `blur`; wait for input to resume.
- Menus have no time limit, and pause stops every game timer.

## 2. Flash limit

WCAG 2.3.1 sets the line at no more than three flashes in any one-second period. Full-screen
flashes and saturated red are the most dangerous. Route every flash through one gate:

```js
const flashLog = [];
export function tryFlash(now = performance.now()) {
  while (flashLog.length && now - flashLog[0] > 1000) flashLog.shift();
  if (settings.reduceFlashing || flashLog.length >= 3) return false;
  flashLog.push(now);
  return true;
}
// usage: if (tryFlash()) startHitFlash(); else startHitTint();
```

- Replace full-screen white or red flashes with a short tint (alpha ≤ 0.3) or a border
  glow; a flash that must stay should cover under about a quarter of the screen.
- Strobes, rapid colour cycling and fast black/white stripes count as flashes too.

## 3. Never colour alone

Every meaning shown by colour also needs a second cue: shape, icon, pattern, label or
position. Red enemy vs green friend becomes spiky vs round. A "correct" tile gets a ✓.

A safe categorical palette (Okabe-Ito), distinguishable by most colour-blind players:
orange `#E69F00`, sky blue `#56B4E9`, bluish green `#009E73`, yellow `#F0E442`,
blue `#0072B2`, vermillion `#D55E00`, reddish purple `#CC79A7`, black `#000000`.

- Avoid pairs that differ only in hue at similar brightness: red/green, green/brown,
  blue/purple. Make the important pair differ in **lightness** as well.
- Keep colours in one palette object, so a "colour-blind mode" is a table swap if needed.

## 4. Text size and contrast

- WCAG AA: 4.5:1 for normal text, 3:1 for large text (24 CSS px, or 18.66 px bold) and for
  important UI shapes such as health bars and buttons.
- Minimum sizes: 16 CSS px for body text and instructions, 12 px only for short labels.
  Measure at the 340×600 phone frame, where canvas text often shrinks to 8–10 px.
- Text over busy art needs a backing panel (black at 60–75% alpha) or a 2 px outline.

```js
function lum(hex) {
  const n = parseInt(hex.slice(1), 16);
  const [r, g, b] = [n >> 16, (n >> 8) & 255, n & 255].map((v) => {
    v /= 255;
    return v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4;
  });
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}
export function contrast(a, b) {             // contrast("#ffffff", "#767676") → about 4.54
  const [hi, lo] = [lum(a), lum(b)].sort((x, y) => y - x);
  return (hi + 0.05) / (lo + 0.05);
}
```

On a canvas scaled by CSS, the size players see is `fontPx * canvas.clientWidth /
canvas.width`. Keep that at 16 or more for instructions, at every frame size.

## 5. Motion and screen shake

```js
const reduceMotion = matchMedia("(prefers-reduced-motion: reduce)").matches;
settings.shake ??= reduceMotion ? 0 : 1;    // 0 = off, 0.5 = half, 1 = full
function shakeOffset(strength) {
  const s = strength * settings.shake;
  return { x: (Math.random() - 0.5) * s, y: (Math.random() - 0.5) * s };
}
```

- Also gate camera bob, strong parallax, zoom punches and spinning backgrounds. Keep the
  camera still when the player stops; a drifting camera causes nausea.
- Phaser: `this.cameras.main.shake(ms, intensity * settings.shake)`. three.js: same idea.

## 6. Remappable keys and one-hand play

Read actions, not keys. Use `e.code` (physical position) so AZERTY and QWERTZ layouts work.

```js
const DEFAULT_KEYS = { left: ["ArrowLeft", "KeyA"], right: ["ArrowRight", "KeyD"],
  jump: ["Space", "ArrowUp", "KeyW"], pause: ["Escape", "KeyP"] };
const STORE = "mygame:keys";                 // prefix with your game id
let keys = { ...structuredClone(DEFAULT_KEYS), ...JSON.parse(localStorage.getItem(STORE) || "{}") };
const down = new Set();
addEventListener("keydown", (e) => { down.add(e.code); if (Object.values(keys).flat().includes(e.code)) e.preventDefault(); });
addEventListener("keyup", (e) => down.delete(e.code));
export const held = (action) => keys[action].some((c) => down.has(c));

export function rebind(action, onDone) {     // call from the settings menu
  addEventListener("keydown", function grab(e) {
    e.preventDefault(); e.stopPropagation();   // the key must not also trigger an action
    removeEventListener("keydown", grab, true);
    if (e.code !== "Escape") {
      for (const a in keys) keys[a] = keys[a].filter((c) => c !== e.code); // no duplicates
      keys[action] = [e.code];
      localStorage.setItem(STORE, JSON.stringify(keys));
    }
    onDone(keys);
  }, true);
}
```

- Show key names in prompts from the same table; offer "Reset to default".
- One-hand play: every action reachable from one side of the keyboard, or by mouse alone.
  Avoid required chords (two keys at once) and button mashing; offer "hold to repeat".

## 7. Hold vs toggle

```js
settings.holdMode ??= "hold";               // "hold" or "toggle"
let aimOn = false;
function onAimPressed() { aimOn = settings.holdMode === "toggle" ? !aimOn : true; }
function onAimReleased() { if (settings.holdMode === "hold") aimOn = false; }
```

Apply this to sprint, aim, charge, crouch and shield.

## 8. Captions

Caption all speech and any sound that carries information (an enemy behind you, a timer
about to end). Tie captions to the sound call so they never drift apart:

```js
const CAPTIONS = { alarm: "[Alarm ringing]", boss_roar: "[Boss roars, left]" };
export function playSfx(name, opts) {
  sound.play(name, opts);                    // your existing audio call
  if (settings.captions && CAPTIONS[name]) showCaption(CAPTIONS[name], 2500);
}
```

Style: 16 px minimum, white on black at 70% alpha, bottom centre, at most 2 lines. Keep
caption strings in the UI text table so they get translated. On by default if there is speech.

## 9. Assist options

| Option | Typical values | Notes |
|---|---|---|
| Game speed | 100% / 75% / 50% | scale the simulation step, not the frame rate |
| Extra lives / health | +2 lives, 2× health | simple multiplier |
| Invincibility | on / off | the strongest assist; label it plainly |
| Skip level / puzzle | after 3 failures, offer skip | never force it |
| Aim / timing help | wider hit windows (+50 ms) | rhythm and precision games |

- Game speed: keep the fixed step and feed it `realDelta * settings.speed`; physics stays stable.
- Use neutral names like "Assist", never shaming text.
- With a leaderboard, ask the user what an assisted run does. A simple rule: runs with
  score-changing assists do not submit, and the game says so once.

## 10. Fonts, including CJK

- Plain sans-serif for anything longer than a label; pixel fonts for titles and numbers.
- Most pixel fonts have no CJK glyphs; the browser then falls back to a system font at an
  odd size. Set an explicit stack: `"YourFont", "PingFang TC", "Microsoft JhengHei",
  "Noto Sans CJK TC", "Hiragino Sans", "Malgun Gothic", sans-serif` (adjust per language).
- CJK needs 1–2 px more than Latin text and a line height of about 1.5. Avoid all-caps
  paragraphs and italics for instructions.

## What is out of scope (say so in the report)

- Full screen-reader play of a canvas action game. Canvas pixels have no text a reader can
  follow. What is realistic: build menus and settings as real DOM `<button>` elements with
  visible focus, give the canvas `role="img"` and an `aria-label` with the game name, and
  announce key events (score, game over) through one `aria-live="polite"` region.

## Audit procedure

1. **Inventory.** Read the input code, the effect code (flash, shake, particles), the text
   rendering, colours, and the audio calls. Note file:line for each finding.
2. **Play keyboard-only**, mouse-only, then one hand only. Note actions you cannot reach.
3. **Pause test.** Press Escape mid-action, switch tabs, come back. Nothing should advance.
4. **Colour test.** Emulate protanopia, deuteranopia and achromatopsia (Chrome DevTools →
   Rendering → "Emulate vision deficiencies", or the DevTools Protocol command
   `Emulation.setEmulatedVisionDeficiency`). Can you still tell every game object apart?
5. **Contrast and size.** Measure the 3–5 most important text and background pairs with
   `contrast()`. Measure the rendered text height at 340×600.
6. **Flash count.** Log `tryFlash` calls in the busiest moment; over 3 in a second fails.
7. **Sound off.** Play muted for a minute. List information you missed.
8. **Rank and propose** with the table above. Apply only the fixes the user approves.

## Verification

Serve the folder locally (`python -m http.server 8000`, `npx serve` only if installed, or
Node's built-in `http`). Use the browser automation the environment already has; do not
install one without the user's OK.

At **1920×1080**, **900×500** and **340×600**:

- Screenshot the title, gameplay, pause and settings screens. Fail if any text is under
  12 CSS px, is cut off, or sits on busy art without a backing panel.
- With reduced motion emulated (Playwright `page.emulateMedia({ reducedMotion: "reduce" })`),
  start the game and trigger a hit. Fail if the screen still shakes.
- Rebind "jump" to another key, reload, and press it. Fail if it does not jump or the
  binding is lost.
- Open and front another tab for 3 s, then return; game time must not have advanced.
- Read the console. Any error from the settings code is a failure.

If no browser is available, say so in the report and list the checks as "not run".

## Output format

```markdown
# Accessibility review: <game name>
Scope: <genre, input methods, has speech? has leaderboard?>
Not checked: <items and why>

## Findings
| # | Rank | Area | Where (file:line) | Problem | Fix | Effort | Status |
|---|---|---|---|---|---|---|---|
| 1 | 2 | Flash | src/fx.js:41 | White full-screen flash 6×/s on boss hit | tryFlash gate + tint | S | fixed |

## Settings added
- <setting>: <values>, default <value>, stored at <key>

## Evidence
- <check>: pass / fail / not run, screenshot path

## Out of scope
- <e.g. screen-reader play of the canvas gameplay, with one-line reason>
```

## Publishing on AI Game5

- localStorage is shared by every game on the game domain: prefix keys
  (`mygame:a11y`, `mygame:keys`) and never call `localStorage.clear()`.
- Accessibility settings are device settings: keep them local, not in the cloud save.
- Read the player's language with `AI5.lang()` (or `?lang=` without the SDK) so captions
  and settings labels match; English text is required, so caption strings need English.
- `AI5.onAudioState(cb)` reports the platform mute (`{ muted }`); muted players rely on captions.
- Store screenshots must be real, with no debug panels. One of the settings menu shows
  players that the options exist.
