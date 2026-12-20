---
name: web-game-starter
description: Sets up a new HTML5 game skeleton that runs the same on desktop and phones: folder layout, index.html, fixed-timestep loop with interpolation, pause on tab hide and blur, canvas sized to its container with a devicePixelRatio cap, letterbox or fill, keyboard and pointer input, a scene stack (boot, title, play, pause, game over), asset preloader with progress bar, audio unlock and a clean restart. No build step. Use when starting a web game from zero. Not for adding features to an existing game, not for platform integration (`ai5-platform-ready`).
---

# Web game starter

Small web games break in the same places: speed depends on the monitor, the canvas is
blurry or overflows on phones, sound never starts, a tab switch kills the player, and
restart leaves old enemies or a second loop behind. This skeleton solves those once,
before gameplay is written. Plain JavaScript modules, no build step.

## Step 1: ask first, in one message, with defaults the user can accept with "OK"

| Question | Default |
|---|---|
| Engine: plain Canvas 2D, Phaser, PixiJS, three.js? | Plain Canvas 2D |
| Orientation: landscape, portrait, or both? | Landscape |
| Letterbox (fixed design size) or fill (world grows with the screen)? | Letterbox 640×360 |
| Pixel art (sharp, whole-number scale)? | No |
| Short game id for storage keys (e.g. `rocket-cat`)? | Folder name |

Letterbox suits levels, boards and pixel art (all see the same area; bars on odd screens).
Fill suits runners, arenas, idle games (layout adapts to any ratio). Installing an engine
is the user's call; without npm, save its ES module build in `vendor/`.

## Step 2: files

`index.html`, `style.css`, `src/` (`main.js`, `game.js`, `loop.js`, `display.js`,
`input.js`, `scenes.js`, `assets.js`, `audio.js`), `assets/img/`, `assets/sfx/`.
Every path is relative. ES modules do not load from `file://`; always use a local server.

```html
<!doctype html>
<html lang="en"><head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <title>My Game</title><link rel="icon" href="data:,"><link rel="stylesheet" href="style.css">
</head><body>
  <div id="game"><canvas id="screen" tabindex="0"></canvas></div>
  <script type="module" src="src/main.js"></script>
</body></html>
```

```css
html, body { margin: 0; height: 100%; background: #000; overflow: hidden; }
#game { position: fixed; inset: 0; display: grid; place-items: center; }
#screen { display: block; outline: none; user-select: none; -webkit-user-select: none;
  touch-action: none; } /* no scroll or zoom while the player drags */
```

## Step 3: canvas sizing (display.js)

Backing pixels = CSS size × devicePixelRatio, capped at 2 (above 2 the cost grows fast and
the eye cannot see it). Game code works in world units (`view.width` × `view.height`).

```js
export function createDisplay(canvas, { mode = "letterbox", width = 640, height = 360, pixelArt = false } = {}) {
  const view = { ctx: canvas.getContext("2d"), width, height, scale: 1, sx: 1, sy: 1 };
  function resize() {
    const box = canvas.parentElement.getBoundingClientRect(), dpr = Math.min(window.devicePixelRatio || 1, 2);
    const s = Math.min(box.width / width, box.height / height);
    if (mode === "fill") { view.width = box.width; view.height = box.height; view.scale = 1; }
    else view.scale = pixelArt && s >= 1 ? Math.floor(s) : s;   // whole pixels for pixel art
    const cssW = view.width * view.scale, cssH = view.height * view.scale;
    canvas.style.width = cssW + "px"; canvas.style.height = cssH + "px";
    canvas.width = Math.max(1, Math.round(cssW * dpr));       // this resets context state
    canvas.height = Math.max(1, Math.round(cssH * dpr));
    view.sx = canvas.width / view.width; view.sy = canvas.height / view.height;
    view.ctx.imageSmoothingEnabled = !pixelArt;
  }
  new ResizeObserver(resize).observe(canvas.parentElement); resize();
  return view;
}
```

## Step 4: fixed-timestep loop (loop.js)

Logic runs 60 steps per second on any monitor (60, 120, 144 Hz); rendering blends steps.

```js
export function createLoop({ update, render, hz = 60 }) {
  const step = 1 / hz;
  let acc = 0, last = 0, running = false;
  function frame(now) {
    if (!running) return;
    requestAnimationFrame(frame);
    // Clamp to 0.1 s: after a hitch slow down, never jump; also caps work at 6 steps/frame.
    acc += Math.min(Math.max((now - last) / 1000, 0), 0.1);
    last = now;
    while (acc >= step) { update(step); acc -= step; }
    render(acc / step);                    // alpha 0..1 between previous and current step
  }
  return { stop() { running = false; }, resetClock() { last = performance.now(); acc = 0; },
    start() { if (running) return; running = true; last = performance.now(); requestAnimationFrame(frame); } };
}
```

`start()` ignores a second call, so restart cannot create a second loop. Interpolation:
in `update` save `e.px = e.x` before moving; in `render` draw at `e.px + (e.x - e.px) * alpha`.
On teleport set `px` too, or the object streaks across the screen.

## Step 5: input (input.js)

```js
// Gameplay reads actions, not keys, so remapping and touch buttons are easy to add later.
const KEYMAP = { ArrowLeft: "left", KeyA: "left", ArrowRight: "right", KeyD: "right", ArrowUp: "up",
  KeyW: "up", ArrowDown: "down", KeyS: "down", Space: "action", Enter: "confirm", Escape: "pause", KeyP: "pause" };
export function createInput(canvas, view) {
  const held = new Set(), pressed = new Set(), pointer = { x: 0, y: 0, down: false, id: null };
  addEventListener("keydown", (e) => {
    const a = KEYMAP[e.code]; if (!a) return;
    e.preventDefault();                    // Space and arrows would scroll the page
    if (!e.repeat) pressed.add(a); held.add(a); });
  addEventListener("keyup", (e) => held.delete(KEYMAP[e.code]));
  const toWorld = (e) => { const r = canvas.getBoundingClientRect();
    pointer.x = ((e.clientX - r.left) / r.width) * view.width;
    pointer.y = ((e.clientY - r.top) / r.height) * view.height; };
  canvas.addEventListener("pointerdown", (e) => {
    if (pointer.id !== null) return;       // first finger only; use a Map for multi-touch
    pointer.id = e.pointerId; canvas.setPointerCapture(e.pointerId); canvas.focus();
    toWorld(e); pointer.down = true; pressed.add("tap");
  });
  canvas.addEventListener("pointermove", (e) => { if (pointer.id === null || e.pointerId === pointer.id) toWorld(e); });
  const up = (e) => { if (e.pointerId === pointer.id) { pointer.down = false; pointer.id = null; } };
  canvas.addEventListener("pointerup", up); canvas.addEventListener("pointercancel", up);
  canvas.addEventListener("contextmenu", (e) => e.preventDefault());
  return { pointer, held: (a) => held.has(a), pressed: (a) => pressed.has(a),
    endStep() { pressed.clear(); },        // per step, not per frame: at 144 Hz a frame may run no step
    releaseAll() { held.clear(); pressed.clear(); pointer.down = false; pointer.id = null; } };
}
```

## Step 6: scenes, assets, audio

```js
// scenes.js: a stack, so pause sits on top of play and draws over the frozen game.
export function createScenes(defs) {
  const stack = [], top = () => stack[stack.length - 1];
  function push(name, data) { const s = { name, ...defs[name] }; stack.push(s); s.enter?.(data); }
  return { push,
    set(name, data) { while (stack.length) stack.pop().exit?.(); push(name, data); },
    pop() { stack.pop()?.exit?.(); top()?.resume?.(); },
    update(dt) { top()?.update?.(dt); },
    // Scenes under the top are frozen: draw them at alpha 1 so they do not shimmer.
    render(alpha) { stack.forEach((s, i) => s.render?.(i === stack.length - 1 ? alpha : 1)); },
    get current() { return top()?.name; } };
}
```

```js
export async function loadAssets(manifest, onProgress, audioCtx) {   // assets.js
  const entries = Object.entries(manifest), out = {}; let done = 0;
  await Promise.all(entries.map(async ([key, url]) => {
    try {
      if (/\.(png|jpe?g|webp|gif|svg)$/i.test(url)) { const img = new Image(); img.src = url; await img.decode(); out[key] = img; }
      else { const res = await fetch(url); if (!res.ok) throw new Error("HTTP " + res.status);
        out[key] = await audioCtx.decodeAudioData(await res.arrayBuffer()); }
    } catch (err) { throw new Error(`Could not load ${url}: ${err.message}`); }
    onProgress(++done / entries.length);
  }));
  return out;
}
```

```js
// audio.js: sound starts only after a gesture, and for touch that is pointerup, not pointerdown.
// Chrome warns "AudioContext was not allowed to start" until then; that warning is expected.
export function createAudio() {
  const ctx = new AudioContext();          // starts "suspended"; decoding still works
  const master = ctx.createGain(); master.connect(ctx.destination);
  const events = ["pointerup", "keydown", "touchend"];
  const unlock = () => ctx.resume().then(() => events.forEach((t) => removeEventListener(t, unlock)));
  events.forEach((t) => addEventListener(t, unlock));
  return { ctx, suspend: () => ctx.suspend(), resume: () => ctx.resume(),
    setMuted(m) { master.gain.value = m ? 0 : 1; },
    play(buffer, volume = 1) {             // keep the result to stop looping music on restart
      if (!buffer || ctx.state !== "running") return null;
      const src = ctx.createBufferSource(), g = ctx.createGain();
      src.buffer = buffer; g.gain.value = volume; src.connect(g).connect(master); src.start();
      return src;
    } };
}
```

## Step 7: main.js (wiring, pause, restart)

```js
import { createDisplay } from "./display.js"; import { createLoop } from "./loop.js";
import { createInput } from "./input.js"; import { createScenes } from "./scenes.js";
import { loadAssets } from "./assets.js"; import { createAudio } from "./audio.js";
import { newRun, updateRun, drawRun, drawLoading, drawText } from "./game.js";
const MANIFEST = { player: "assets/img/player.png", jump: "assets/sfx/jump.ogg" };
const canvas = document.getElementById("screen");
const view = createDisplay(canvas, { mode: "letterbox", width: 640, height: 360 });
const input = createInput(canvas, view), audio = createAudio();
let assets = {}, run = null, progress = 0;
const go = () => input.pressed("confirm") || input.pressed("action") || input.pressed("tap");
const scenes = createScenes({
  boot: { enter() { loadAssets(MANIFEST, (p) => (progress = p), audio.ctx)
      .then((a) => { assets = a; scenes.set("title"); }).catch((e) => { progress = -1; console.error(e); }); },
    render() { drawLoading(view, progress); } },          // -1 → "Loading failed, please reload"
  title: { update() { if (go()) scenes.set("play"); }, render() { drawText(view, "Tap or press Enter"); } },
  play: { enter() { run = newRun(); },
    update(dt) { if (input.pressed("pause")) return scenes.push("pause");
      updateRun(run, dt, input, audio, assets); if (run.dead) scenes.set("over", run.score); },
    render(alpha) { drawRun(view, run, alpha, assets); } },
  pause: { update() { if (go() || input.pressed("pause")) { audio.resume(); scenes.pop(); } },
    render() { drawText(view, "Paused - tap to continue"); } },
  over: { enter(score) { this.score = score; }, update() { if (go()) scenes.set("play"); },
    render() { drawRun(view, run, 1, assets); drawText(view, `Score ${this.score} - tap to retry`); } },
});
const pauseIfPlaying = () => { if (scenes.current === "play") scenes.push("pause"); };
addEventListener("blur", () => { input.releaseAll(); pauseIfPlaying(); });
document.addEventListener("visibilitychange", () => {
  if (document.hidden) { pauseIfPlaying(); audio.suspend(); return; }
  loop.resetClock(); if (scenes.current !== "pause") audio.resume();
});
const loop = createLoop({
  update(dt) { scenes.update(dt); input.endStep(); },
  render(alpha) { view.ctx.setTransform(view.sx, 0, 0, view.sy, 0, 0);
    view.ctx.clearRect(0, 0, view.width, view.height); scenes.render(alpha); },
});
scenes.set("boot"); loop.start();
```

`game.js` holds the gameplay. `drawLoading` draws a moving bar from the first frame (a
black screen while loading looks like a crash). **Restart rules:** all run state (score,
lives, enemies, speed, seed) lives in the object `newRun()` returns; timers are counters in
the run (`run.spawnIn -= dt`), not `setTimeout`, so they die with it; listeners are added
once at startup, never in `enter()`; stop the old looping music before starting new music.

## Engine notes

- **Phaser:** use its scenes, `this.load` `progress` event, `scale.mode` `FIT` (letterbox) or
  `RESIZE` (fill), resolution ≤ 2, `this.scene.pause()` on `visibilitychange`.
- **PixiJS:** `app.init({ resizeTo: container, resolution: Math.min(devicePixelRatio, 2),
  autoDensity: true })`; run the fixed-step loop inside `app.ticker`; `Assets.load(list, onProgress)`.
- **three.js:** `renderer.setPixelRatio(Math.min(devicePixelRatio, 2))`; on resize
  `renderer.setSize(w, h, false)` and update the camera aspect; render inside `render(alpha)`.
- **Vite later** (installs packages, so ask first): `npm create vite@latest` (vanilla), move
  files in, `assets/` under `public/`, `vite.config.js`: `export default { base: "./" }`.

## Verification

1. Serve: `python -m http.server 8000 --bind 127.0.0.1` (or `npx serve` if installed). If
   Windows reports a module MIME type error, use a Node `http` server sending `text/javascript`.
2. Open `http://127.0.0.1:8000/` with the available browser automation. If there is none,
   ask the user to open it and write "not checked in a browser" in the report.
3. At **1920×1080**, **900×500**, **340×600**: screenshot; no scrollbars; bars even; text
   sharp; `canvas.width === Math.round(parseFloat(canvas.style.width) * Math.min(devicePixelRatio, 2))`.
4. Walk: loading → title → play → Escape → continue → die → game over → retry ×3; no leftovers.
5. Wrap `requestAnimationFrame` in the test page; count calls per second before and after
   the retries. It must not change (double means a second loop).
6. During play, hide the tab (or override `document.hidden` and dispatch `visibilitychange`).
   On return the game is paused and has not jumped forward.
7. Console: zero errors; only the AudioContext autoplay warning is allowed.

**Failure:** any console error, blank or cut-off canvas, blurry output, speed that changes
with the monitor, a stuck key after a tab switch, or leftovers after retry. A check not
run in a browser is reported as NOT CHECKED, never PASS.

## Output format

```markdown
# Starter: <game name>
Engine: <...>  Mode: <letterbox W×H | fill>  Orientation: <...>  Files: <list>
| Check | 1920×1080 | 900×500 | 340×600 |
|---|---|---|---|
| Fits, sharp, no scrollbars | PASS/FAIL | | |
| Scene walk + 3 retries, one loop (rAF/s before → after) | | | |
| Pause on hidden tab, console errors | | | |
Screenshots: <paths>   Not checked: <item - reason>   Next step: <one suggestion>
```

## Publishing on AI Game5

- `index.html` at the root, other files by relative path. Engines go in the game folder
  (`vendor/`), not a CDN: external scripts and `onclick=` attributes fail the publish.
- Players see it fullscreen, in a ~900×500 desktop frame and a ~340×600 phone frame.
  Orientation (`portrait`, `landscape`, `auto`) is declared at publish.
- The SDK tag `<script src="/sdk/v1/ai5.js"></script>` goes before `src/main.js`; the game
  must start without waiting for it. Prefix storage keys with the game id (`my-game:save`),
  since all games on the game domain share storage, and never call `localStorage.clear()`.
