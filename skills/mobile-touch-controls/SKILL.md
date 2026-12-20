---
name: mobile-touch-controls
description: Makes a web game play well on phones. Picks a control scheme by genre (tap, swipe, virtual stick, buttons, drag), builds it with Pointer Events and multi-touch, stops page scroll, zoom and long-press, handles safe areas, orientation, visualViewport resize, iOS audio unlock and fullscreen limits in iframes, and keeps low-end phones smooth. Use when a game is hard or impossible to play on a phone. Not for general UI layout (`game-ui-ux`) or accessibility (`game-accessibility`).
---

# Mobile touch controls

Most players open a small web game on a phone. If the page scrolls when they swipe,
zooms when they double-tap, or has no way to jump, they leave in seconds. This skill
adds touch controls that feel native, without breaking keyboard and mouse play.

**Not this skill:** menu and HUD layout in general (`game-ui-ux`), remapping and
assist options (`game-accessibility`).

## Ground rules

- **Ask before changing the feel.** The scheme decides how the game plays; propose
  one and wait for the user's OK. No new packages: all below is plain browser API.
- **Keyboard and mouse keep working.** Touch, keys and mouse all write to one
  `input` object (`input.move.x`, `input.jump`). Game code reads only that object.

## Workflow

1. **Read the input code** (`keydown`, `mouse*`, `touch*`, `click`, engine input)
   and list each action the game needs (move, jump, fire, pause).
2. **Choose the scheme** from the table below and tell the user why.
3. **Lock the page**, build the touch input, place the touch UI.
4. **Handle viewport, orientation, audio, fullscreen and low-end performance**, then
   **verify** at the three sizes and write the report.

## Choose the control scheme

| Genre | Scheme | Notes |
|-------|--------|-------|
| One-button (flappy, runner, timing) | Tap anywhere | React on `pointerdown`, not `click` (click waits for release). |
| Puzzle, match-3, card, board | Tap or drag on objects | Hit areas at least 48 × 48 CSS px, even if the art is smaller. |
| Snake, 2048, lane runner | Swipe | Distance ≥ 30 px, time ≤ 300 ms, pick the larger axis. |
| Platformer | Left: 2 arrow buttons; right: jump (+ action) | Buttons beat a stick for exact left/right. |
| Top-down, twin-stick, arena | Floating stick (left half), buttons or second stick (right) | Stick appears where the thumb lands. |
| Aim and shoot, slingshot, golf | Drag and release | Show the aim line; cancel if released near the start point. |
| Tower defense, strategy | Tap to select, tap to place, two-finger pan | Confirm costly actions with a second tap. |

Keep on-screen buttons to 4 or fewer. Never require two fingers on one side of the
screen. Hover does not exist on touch, so anything shown on hover needs a tap version.

## Stop the page from moving

```css
html, body { margin: 0; height: 100%; overflow: hidden; overscroll-behavior: none; }
#game, #game canvas, .touch-ui {
  touch-action: none;              /* no scroll, pinch or double-tap zoom on these */
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;     /* no iOS long-press callout */
  -webkit-tap-highlight-color: transparent;
}
```

```js
const root = document.getElementById("game");
root.addEventListener("contextmenu", (e) => e.preventDefault()); // long-press menu
document.addEventListener("gesturestart", (e) => e.preventDefault()); // iOS pinch
const GAME_KEYS = new Set(["Space", "ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"]);
window.addEventListener("keydown", (e) => { if (GAME_KEYS.has(e.code)) e.preventDefault(); });
```

`touch-action` must be in CSS before the touch starts; setting it in a handler is too
late. iOS Safari ignores `user-scalable=no`, so the CSS above is what stops zoom. Use
`<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`.

## Pointer Events with multi-touch

One code path for mouse, touch and pen. Track each finger by `pointerId`, and capture
it so the finger keeps reporting even when it slides off the button.

```js
export const input = { move: { x: 0, y: 0 }, jump: false };
const active = new Map(); // pointerId -> { role, startX, startY }

function toLocal(e, el) {            // CSS px inside the element
  const r = el.getBoundingClientRect();
  return { x: e.clientX - r.left, y: e.clientY - r.top, w: r.width, h: r.height };
}
root.addEventListener("pointerdown", (e) => {
  if (e.pointerType === "mouse" && e.button !== 0) return;
  root.setPointerCapture(e.pointerId);
  const p = toLocal(e, root);
  const role = p.x < p.w / 2 ? "stick" : "action";
  active.set(e.pointerId, { role, startX: p.x, startY: p.y });
  if (role === "action") input.jump = true;
  showTouchUI(e.pointerType !== "mouse");
});
root.addEventListener("pointermove", (e) => {
  const a = active.get(e.pointerId);
  if (a && a.role === "stick") updateStick(a, toLocal(e, root));
});
function release(e) {
  const a = active.get(e.pointerId);
  if (!a) return;
  if (a.role === "stick") input.move.x = input.move.y = 0;
  if (a.role === "action") input.jump = false;
  active.delete(e.pointerId);
}
for (const t of ["pointerup", "pointercancel", "lostpointercapture"]) root.addEventListener(t, release);
```

Handle `pointercancel`: the browser sends it when it takes over the touch (call,
system gesture); without it a finger can stay "held" forever. For a letterboxed
canvas, subtract the offset and multiply by `gameWidth / p.w` to get game units.

## Virtual stick with dead zone

```js
const RADIUS = 60;     // CSS px of full deflection
const DEAD = 0.15;     // ignore the first 15 % of travel

function updateStick(a, p) {
  let dx = p.x - a.startX, dy = p.y - a.startY;
  const len = Math.hypot(dx, dy);
  if (len > RADIUS) { dx *= RADIUS / len; dy *= RADIUS / len; } // clamp
  const mag = Math.min(len, RADIUS) / RADIUS;
  if (mag < DEAD) { input.move.x = input.move.y = 0; return; }
  const scale = (mag - DEAD) / (1 - DEAD) / mag;                  // rescale past dead zone
  input.move.x = (dx / RADIUS) * scale;
  input.move.y = (dy / RADIUS) * scale;
  drawStick(a.startX, a.startY, a.startX + dx, a.startY + dy);
}
```

Swipes: on release, if distance ≥ 30 px and time ≤ 300 ms, queue one swipe in the
direction of the larger axis, so a fast swipe between frames is not lost.

## Sizes, thumb zones, safe areas

| Item | Value |
|------|-------|
| Smallest touch target | 48 × 48 CSS px (hit area may be larger than the art) |
| Gap between targets | ≥ 8 px |
| Distance from screen edge | ≥ 16 px plus safe-area inset (insets are often 0 in iframes) |
| Stick radius | 50–70 px |
| Score, timer, important HUD | Top of screen, away from thumbs |

Thumbs rest in the bottom corners (landscape) or the bottom third (portrait); keep
pause and quit buttons away from them.

```css
.touch-ui {
  position: absolute; inset: 0; pointer-events: none;
  padding: env(safe-area-inset-top) env(safe-area-inset-right)
           env(safe-area-inset-bottom) env(safe-area-inset-left);
}
.touch-ui .btn { pointer-events: auto; width: 64px; height: 64px; }
body:not(.touch) .touch-ui { display: none; }
```

## Show touch UI only for touch

Decide by the last input used, not by the device: touch-screen laptops and phones
with keyboards both exist. Prompts follow the same flag ("Tap to jump" or "Press Space").

```js
let touchUI = null;
function showTouchUI(on) {
  if (on === touchUI) return;
  touchUI = on;
  document.body.classList.toggle("touch", on);
}
showTouchUI(matchMedia("(pointer: coarse)").matches); // first guess
window.addEventListener("keydown", () => showTouchUI(false));
```

## Viewport, orientation, rotate hint

The browser bar slides in and out and the on-screen keyboard shrinks the view. Size
from the visible area, and use `height: 100dvh` instead of `100vh` in CSS.

```js
function fit() {
  const vv = window.visualViewport;
  const w = vv ? vv.width : innerWidth, h = vv ? vv.height : innerHeight;
  resizeGame(Math.round(w), Math.round(h));
}
window.visualViewport?.addEventListener("resize", fit);
window.addEventListener("resize", fit);
new ResizeObserver(fit).observe(root);  // the iframe or container can change size too
fit();
```

`screen.orientation.lock()` works only in fullscreen and fails on iPhone and in most
iframes, so do not rely on it. Better, make the layout work in both orientations. If
it cannot, listen to `matchMedia("(orientation: portrait)")` `change` events and, in
the wrong orientation, pause and show a "Rotate your phone" overlay.

## Audio on iOS and Android

Audio starts only inside a user gesture. On touch, `pointerdown` does **not** count
as one in Safari or Chrome; `pointerup`, `touchend`, `click` and `keydown` do.

```js
const ctx = new AudioContext();
const GESTURES = ["pointerup", "touchend", "keydown"];
function unlockAudio() {
  const src = ctx.createBufferSource();           // one silent sample for older iOS
  src.buffer = ctx.createBuffer(1, 1, 22050);
  src.connect(ctx.destination); src.start(0);
  ctx.resume().then(() => {                       // resume() is async; remove once running
    if (ctx.state === "running") for (const t of GESTURES) removeEventListener(t, unlockAudio, true);
  }, () => {});
}
for (const t of GESTURES) addEventListener(t, unlockAudio, true);
document.addEventListener("visibilitychange", () => { if (!document.hidden && ctx.state !== "running") ctx.resume(); });
if (navigator.audioSession) navigator.audioSession.type = "playback"; // Safari 16.4+: ignore silent switch
```

iOS can set the context to `interrupted` after a call or app switch; the resume on
return plus the next tap fix it. Phaser, PixiJS sound and Howler unlock on their own,
but still only after a tap, so the first screen needs a "Tap to start".

## Fullscreen and low-end phones

- `requestFullscreen()` works only if the embedding iframe allows it. Hide your
  fullscreen button when `document.fullscreenEnabled` is `false`. iPhone Safari has
  no element fullscreen; iPad needs `webkitRequestFullscreen`. Call it from a gesture
  and catch the rejected promise.
- Cap resolution: `dpr = Math.min(devicePixelRatio, 2)`.
- Average the frame time over 2 s. Above 20 ms: halve particles, drop blur, glow and
  shadows, and lower the DPR to 1.5, then 1.
- `pointermove` can fire 120+ times per second: store numbers, do not allocate objects.

Engine notes. **Phaser:** set `input: { activePointers: 3 }` in the config for
multi-touch, and `touch-action: none` on the parent. **PixiJS:** `eventMode = "static"`
on interactive objects; add the CSS yourself. **three.js:** listen on
`renderer.domElement`; disable OrbitControls during gameplay drags.

## Verification

1. Serve the folder: `python -m http.server 8000`, `npx serve` if already installed,
   or a small Node `http` server. Do not install a browser just to test.
2. Open it with the browser automation already available (touch emulation for the
   phone size) and screenshot **1920×1080**, **900×500** and **340×600**. Touch UI is
   hidden at 1920×1080 with keys, visible after a tap at 340×600, never cut off.
3. Tap, drag the stick zone, swipe. Read `input` or the player position before and
   after. Hold stick + tap jump: both register. Dispatch `pointercancel`: movement stops.
4. After swipes `document.scrollingElement.scrollTop` is 0; after the first tap
   `ctx.state` is `"running"`; the console has zero errors.

A failure is: page scroll or zoom, a stuck input, a target under 48 px, touch UI
covering the playfield at 340×600, or a console error. If no browser is available,
say so in the report and give the user a phone script: tap once (sound?), play 1
minute (scroll, zoom, selection?), rotate, switch apps for 10 s and come back.

## Output format

```markdown
# Touch controls: <game name>

**Scheme:** <e.g. floating stick left, jump right> - <one-line reason>
**Files changed:** <path:lines>

| Check | 1920×1080 | 900×500 | 340×600 |
|-------|-----------|---------|---------|
| Layout fits, no cut-off UI | PASS | PASS | FAIL: jump under home bar |
| Touch UI only for touch; no scroll / zoom | | | |
| Multi-touch, cancel, audio on first tap | | | |

**Not checked (needs a real phone):** <item> - <why>
**Follow-ups:** <smallest next fix first>
```

## Publishing on AI Game5

- Players see the game fullscreen, in a ~900×500 desktop frame, or in a ~340×600
  phone frame, always inside an iframe. Test all three.
- Declare the orientation at publish (`portrait`, `landscape` or `auto`) and match it
  to the rotate hint.
- Inline event attributes such as `onclick=` make the publish fail. Attach every
  handler with `addEventListener`.
- `AI5.onAudioState(cb)` reports the platform mute as `{ muted }`. Apply it to the
  same AudioContext you unlock above.
- All games share storage, so prefix saved settings with the game's id
  (for example `mygame:touchUI`).
