---
name: web-game-positional-sound
description: Lets players of a browser game hear where something is, with plain Web Audio and no engine, for 2D games seen from above or the side and for first person. Covers left and right, near and far, behind, sounds that come through the open door instead of through the wall, dull sounds from closed rooms, a little echo, engines, streams and monsters that move while they sound, a limit when many things sound at once, headphones, mono for people who hear with one ear, signs on the screen for people who do not hear, a measurement of what reaches each ear, and a "where was it?" test for people. Use for "3D sound", "spatial audio", "hear footsteps from the left", "the sound should get quieter with distance", "I hear the monster through the wall" or "sounds behind the player". Not for the loudness and number of ordinary effects (`web-game-sounds`), making single sounds (`web-game-sound-maker`), rain and wind around the player (`web-game-ambience`) or music (`web-game-music`).
---

# Web game positional sound

Sound tells what the eyes cannot see: something is coming, from the left, behind the door. Usually that fails in small ways: one ear hears nothing,
a monster roars through solid rock, or everything clicks when the player turns round. All of this can be measured without hearing it.

## When to use

- Something outside the picture or in the dark matters: footsteps, a hidden stream, an enemy behind the player.
- Sounds with a place exist already, but they jump, click, come through walls or are only on one side.

**Not a good fit:** everything that happens is on the screen at once (`hear` in `web-game-sounds` is enough), or an engine with its own sound space.

## Step 1: decide

| Question | Usual answer |
|---|---|
| Where is the ear? | At the figure. At the middle of the picture only if there is no figure |
| Which sounds get a place? | Those that tell something: enemies, doors, water, machines. Own steps nearly in the middle. Buttons, music and the speaking voice never |
| How far does it carry? | Threats farther than the picture reaches, the rest about as far as the picture |
| Walls? | Yes, if rooms matter in the game. Then a door is worth hearing |
| Headphones? | A switch in the settings. Without it, left and right as usual |

**Behind and ahead are hardly told apart on speakers.** Never let a game depend on it: something visible must say it too.

## Step 2: the space

```js
// space.js: puts sounds in their place. Without drawing and without knowing the game
export const VIEW = { near: 120, far: 1100, side: 500, turn: null };            // near: full loudness up to here. far: silence. side: this far to the right is fully right. turn: null = seen from above or the side, right is right. A number = direction of the eyes in radians (first person)
export function hear(s, ear, view = VIEW) {                                              // s = { x, y, wall } gives what the nodes need. Pure numbers, so that they can be tested
  const dx = s.x - ear.x, dy = s.y - ear.y, d = Math.hypot(dx, dy), k = Math.max(0, Math.min(1, (d - view.near) / (view.far - view.near))), wall = s.wall ?? 0;
  let pan, back = 0; if (view.turn === null) pan = dx / view.side; else { const a = Math.atan2(dy, dx) - view.turn; pan = Math.sin(a) * Math.min(1, d / (view.near * 0.5)); back = Math.max(0, -Math.cos(a)) * Math.min(1, d / view.near); }
  return { gain: (1 - k) ** 2 * (1 - 0.6 * wall) * (1 - 0.2 * back), pan: Math.max(-1, Math.min(1, pan)) * 0.85, tone: 18000 * (1200 / 18000) ** Math.min(1, 0.55 * k + 0.75 * wall + 0.35 * back), room: 0.15 + 0.5 * k + 0.35 * wall };      // never all on one side: some people hear with one ear only
}
export function createSpace(ctx, out, { view = VIEW, most = 8, ways = null, headphones = false, mono = false, room = 1.2, random = Math.random } = {}) {
  const ear = { x: 0, y: 0 }, loops = new Set(), signs = new Map(), now = () => ctx.currentTime; let V = { ...view }, flat = mono, phones = headphones, map = ways, held = false;
  const echo = ctx.createConvolver(), wet = ctx.createGain(), len = Math.round(ctx.sampleRate * room), ir = ctx.createBuffer(2, len, ctx.sampleRate); for (let c = 0; c < 2; c++) { const d = ir.getChannelData(c); let low = 0; for (let i = 0; i < len; i++) { low += 0.35 * (random() * 2 - 1 - low); d[i] = low * (1 - i / len) ** 3; } } echo.buffer = ir; wet.gain.value = 0.5; echo.connect(wet).connect(out);
  function chain() {                                                                      // source -> tone -> gain -> left/right -> out, and a part of it into the room
    const tone = ctx.createBiquadFilter(), gain = ctx.createGain(), send = ctx.createGain(); tone.type = "lowpass"; tone.Q.value = 0.3; let side; if (phones && !flat) { side = ctx.createPanner(); side.panningModel = "HRTF"; side.rolloffFactor = 0; } else side = ctx.createStereoPanner(); tone.connect(gain).connect(side).connect(out); gain.connect(send).connect(echo); return { tone, gain, send, side, last: new Map() };
  }
  const place = (s) => (map ? { ...s, ...map.find(s, ear) } : s);
  function set(c, h, s, level, soft) {                                                    // soft = 0: at once, for a new sound. Otherwise glide, a jump clicks
    const to = (p, v) => { if (!soft) p.value = v; else if (Math.abs(v - (c.last.get(p) ?? Infinity)) < 0.005 * Math.max(0.2, Math.abs(v))) return; else p.setTargetAtTime(v, now(), soft); c.last.set(p, v); }; to(c.tone.frequency, h.tone); to(c.gain.gain, h.gain * level); to(c.send.gain, h.room * 0.5);
    if (c.side.pan) to(c.side.pan, flat ? 0 : h.pan); else { const a = V.turn === null ? Math.asin(h.pan) : Math.atan2(s.y - ear.y, s.x - ear.x) - V.turn; to(c.side.positionX, Math.sin(a)); to(c.side.positionZ, -Math.cos(a)); to(c.side.positionY, 0); }
  }
  const free = (c) => { for (const n of [c.tone, c.gain, c.send, c.side]) n.disconnect(); };
  return {
    ear, get real() { return [...loops].filter((l) => l.src).length; },
    options(o) { if (o.view) V = { ...V, ...o.view }; if ("ways" in o) map = o.ways; if (o.mono !== undefined) flat = o.mono; if (o.headphones !== undefined) phones = o.headphones; for (const l of loops) stop(l, 0.05); },      // loops come back with the next update. ways: the map of the next level
    play(buffer, x, y, { gain = 1, rate = 1, sign, guide } = {}) {                                     // one sound that stays where it happened
      const s = place({ x, y, guide }), h = hear(s, ear, V); if (h.gain * gain < 0.01) return null; if (sign) signs.set({}, { sign, s, loud: h.gain * gain, until: now() + 1.5 }); const c = chain(), src = ctx.createBufferSource(); src.buffer = buffer; src.playbackRate.value = rate; set(c, h, s, gain, 0); src.connect(c.tone); src.start(); src.onended = () => free(c); return src;
    },
    loop(buffer, source, { gain = 1, rate = 1, sign, guide } = {}) { const l = { buffer, source, gain, rate, sign, guide, src: null, c: null, began: now() - random() * buffer.duration }; loops.add(l); return l; },      // source = the object of the game itself, its x and y are read in update()
    remove(l) { stop(l, 0.08); loops.delete(l); signs.delete(l); },
    get signs() { for (const [k, v] of signs) if (v.until < now()) signs.delete(k); return [...signs.values()].map(({ sign, s, loud, source }) => ({ sign, loud, source, angle: Math.atan2(s.y - ear.y, s.x - ear.x) - (V.turn === null ? 0 : V.turn + Math.PI / 2) })); },      // for the eyes: what can be heard and from where, as an angle on the screen
    pause(v) { held = v; if (v) for (const l of loops) stop(l, 0.08); },                    // pause menu, end of the round: loops are silent, and come back by themselves
    update(x, y, turn) {                                                                  // every frame: where the ear is now
      ear.x = x; ear.y = y; if (turn !== undefined) V.turn = turn; if (held) return; const list = [...loops].map((l) => { const s = place({ x: l.source.x, y: l.source.y, guide: l.guide }), h = hear(s, ear, V); return { l, s, h, loud: h.gain * l.gain * (l.src ? 1.2 : 1) }; }).sort((a, b) => b.loud - a.loud);      // one that already sounds keeps its place a little longer
      list.forEach(({ l, s, h, loud }, i) => {
        if (l.sign) { if (loud < 0.01) signs.delete(l); else signs.set(l, { sign: l.sign, source: l.source, s, loud: h.gain * l.gain, until: Infinity }); }
        if (i >= most || loud < 0.01) return stop(l, 0.08); if (!l.src) { l.c = chain(); l.src = ctx.createBufferSource(); l.src.buffer = l.buffer; l.src.loop = true; l.src.playbackRate.value = l.rate; set(l.c, { ...h, gain: 0 }, s, 1, 0); l.src.connect(l.c.tone); l.src.start(now(), ((now() - l.began) * l.rate) % l.buffer.duration); }
        set(l.c, h, s, l.gain, 0.04);
      });
    },
    stopAll() { for (const l of [...loops]) { stop(l, 0.05); loops.delete(l); } signs.clear(); },
  };
  function stop(l, seconds) { if (!l.src) return; const { src, c } = l; l.src = l.c = null; c.gain.gain.cancelScheduledValues(now()); c.gain.gain.setTargetAtTime(0, now(), seconds / 4); src.onended = () => free(c); src.stop(now() + seconds * 1.5); }
}
```

- `turn: null` for games seen from above or the side: right on the screen is right in the ear. For first person hand over the direction of the eyes: `space.update(x, y, angle)`. Then things behind the player are duller and a little quieter.
- `loop` reads `x` and `y` of the object itself in every frame. Nothing else has to be done when it moves.
- Only the `most` loudest loops really run. The others go on in thought and come back at the right place.
- `out` is the effects bus of your mixer (`web-game-sounds`), or a limiter: eight loops at once are loud. Loops have to run round without a gap.
- **Many short sounds** (shots, coins) go through the player from `web-game-sounds`, which limits them: `const h = hear(ways.find(s, space.ear), space.ear); sounds.play("shot", { gain: h.gain, pan: h.pan })`.

## Step 3: walls and doors

Without this the monster behind the wall sounds as if it stood in the room. With it, its sound comes from the open door, the way it does in a house.

```js
// way.js: how a sound gets to the ear on a map of squares. solid(cx, cy) = wall. After a door has moved call changed()
export function createWays({ cols, rows, size, solid, most = 40 }) {
  const n = cols * rows, dist = new Float64Array(n), from = new Int32Array(n); let at = -1, heap = [];
  const cell = (x, y) => Math.max(0, Math.min(rows - 1, Math.floor(y / size))) * cols + Math.max(0, Math.min(cols - 1, Math.floor(x / size))), mid = (i) => ({ x: ((i % cols) + 0.5) * size, y: (Math.floor(i / cols) + 0.5) * size });
  const put = (d, i) => { let k = heap.push([d, i]) - 1; while (k && heap[(k - 1) >> 1][0] > heap[k][0]) { const p = (k - 1) >> 1; [heap[p], heap[k]] = [heap[k], heap[p]]; k = p; } };
  const take = () => { const top = heap[0], last = heap.pop(); if (heap.length) { heap[0] = last; for (let k = 0; ; ) { let c = 2 * k + 1; if (c >= heap.length) break; if (c + 1 < heap.length && heap[c + 1][0] < heap[c][0]) c++; if (heap[k][0] <= heap[c][0]) break; [heap[c], heap[k]] = [heap[k], heap[c]]; k = c; } } return top; };
  function look(ear) {                                                                   // spreads out from the ear, once per square of the ear
    const s = cell(ear.x, ear.y); if (s === at) return; at = s; dist.fill(Infinity); from.fill(-1); heap = []; dist[s] = 0; put(0, s);
    while (heap.length) { const [d, i] = take(); if (d > dist[i] || d > most) continue; const x = i % cols, y = (i - x) / cols; for (let dy = -1; dy <= 1; dy++) for (let dx = -1; dx <= 1; dx++) { const u = x + dx, v = y + dy; if ((!dx && !dy) || u < 0 || v < 0 || u >= cols || v >= rows || solid(u, v) || (dx && dy && (solid(u, y) || solid(x, v)))) continue; const j = v * cols + u, e = d + (dx && dy ? Math.SQRT2 : 1); if (e < dist[j] - 1e-6) { dist[j] = e; from[j] = i; put(e, j); } } }
  }
  function open(a, b) {                                                                   // nothing solid on the straight line? Walks through the squares it crosses
    let x = Math.floor(a.x / size), y = Math.floor(a.y / size); const X = Math.floor(b.x / size), Y = Math.floor(b.y / size), dx = b.x - a.x, dy = b.y - a.y, sx = Math.sign(dx), sy = Math.sign(dy); let tx = dx ? ((x + (sx > 0)) * size - a.x) / dx : Infinity, ty = dy ? ((y + (sy > 0)) * size - a.y) / dy : Infinity;
    for (let i = 0; i < cols + rows + 2; i++) { if (solid(x, y)) return false; if (x === X && y === Y) return true; if (tx < ty) { x += sx; tx += size / Math.abs(dx); } else { y += sy; ty += size / Math.abs(dy); } } return true;
  }
  return {
    open, find(source, ear) {                                                             // { x, y: where it seems to come from, far: length of the way, wall: 0 free, up to 1 }
      const line = Math.hypot(source.x - ear.x, source.y - ear.y); if (open(ear, source)) return { x: source.x, y: source.y, far: line, wall: 0 }; look(ear);
      let i = cell(source.x, source.y); if (dist[i] === Infinity || (!source.guide && dist[i] * size > line * 2.5 + 2 * size)) return { x: source.x, y: source.y, far: line * 1.5, wall: 1 };      // closed in, or a very long way round: dull, through the wall. With guide: true it always leads along the way
      const far = Math.max(line, dist[i] * size); let p = source; while (i >= 0 && !open(ear, p)) { i = from[i]; if (i >= 0) p = mid(i); }      // back along the way to the first place that the ear can see: the corner or the door
      const a = Math.atan2(p.y - ear.y, p.x - ear.x); return { x: ear.x + Math.cos(a) * far, y: ear.y + Math.sin(a) * far, far, wall: Math.min(0.7, 0.25 + (far - line) / (far + 1)) };
    }, changed() { at = -1; },
  };
}
```

- `size` can be larger than the tiles of the game. 120 x 80 squares took about 0.5 ms on a computer for each new square of the ear.
- `guide: true` in `loop` or `play` for things the player should find (exit, key): then the sound always leads along the way.
- After opening or closing a door, or blowing up a wall: `ways.changed()`.
- If the way round is more than two and a half times as long as the straight line, the sound comes dull through the wall, unless it has `guide: true`.
- Several floors: one map per floor, and other floors like a closed room (`wall: 1`).

## Step 4: put together

```js
// game.js: two rooms, a door, a stream, a machine, footsteps. WASD walks, E opens the door
import { createSpace, VIEW } from "./space.js";
import { createWays } from "./way.js";
import { SOUNDS } from "./sounds.js";
const MAP = ["########################", "#..........#...........#", "#..........#...........#", "#..........D...........#", "#..........#...........#", "#..........#...........#", "########################"], T = 40, cv = document.querySelector("canvas"), g = cv.getContext("2d"), keys = new Set();
let door = false, space = null, ctx = null, step = 0; const you = { x: 120, y: 140 }, stream = { x: 260, y: 80 }, machine = { x: 780, y: 140 }, solid = (x, y) => { const c = MAP[y]?.[x] ?? "#"; return c === "#" || (c === "D" && !door); }, ways = createWays({ cols: 24, rows: 7, size: T, solid });
document.querySelector("button").onclick = () => { if (ctx) return; ctx = new AudioContext(); ctx.resume(); const b = SOUNDS(ctx); space = createSpace(ctx, ctx.destination, { ways, view: { ...VIEW, far: 900 }, headphones: document.querySelector("#phones").checked }); space.loop(b.stream, stream, { gain: 0.3, sign: "water" }); space.loop(b.machine, machine, { gain: 0.4, sign: "machine" }); space.steps = b.step; };      // in the first tap, or nothing sounds
document.querySelector("#phones").onchange = (e) => space?.options({ headphones: e.target.checked }); document.querySelector("#mono").onchange = (e) => space?.options({ mono: e.target.checked });
addEventListener("keydown", (e) => { keys.add(e.code); if (e.code === "KeyE" && !e.repeat) { door = !door; ways.changed(); space?.play(space.steps, 460, 140, { gain: 0.8, sign: "door" }); } }); addEventListener("keyup", (e) => keys.delete(e.code)); addEventListener("blur", () => keys.clear()); document.addEventListener("visibilitychange", () => ctx && (document.hidden ? ctx.suspend() : ctx.resume()));
let before = performance.now(); requestAnimationFrame(function frame(now) {
  const dt = Math.min(0.05, (now - before) / 1000); before = now; const vx = keys.has("KeyD") - keys.has("KeyA"), vy = keys.has("KeyS") - keys.has("KeyW"); if (vx && !solid(Math.floor((you.x + vx * (12 + 200 * dt)) / T), Math.floor(you.y / T))) you.x += vx * 200 * dt; if (vy && !solid(Math.floor(you.x / T), Math.floor((you.y + vy * (12 + 200 * dt)) / T))) you.y += vy * 200 * dt;
  if ((vx || vy) && (step -= dt) <= 0) { step = 0.35; space?.play(space.steps, you.x, you.y, { gain: 0.15 }); } space?.update(you.x, you.y);
  g.fillStyle = "#1c2030"; g.fillRect(0, 0, 960, 280); MAP.forEach((r, y) => [...r].forEach((c, x) => { if (solid(x, y)) { g.fillStyle = c === "D" ? "#a63" : "#667"; g.fillRect(x * T, y * T, T, T); } })); for (const [o, c] of [[you, "#fff"], [stream, "#4af"], [machine, "#fa4"]]) { g.fillStyle = c; g.beginPath(); g.arc(o.x, o.y, 12, 0, 7); g.fill(); }
  g.font = "14px sans-serif"; g.textAlign = "center"; for (const s of space?.signs ?? []) { g.globalAlpha = Math.min(1, 0.35 + 3 * s.loud); g.fillStyle = "#fff"; g.fillText(s.sign, you.x + Math.cos(s.angle) * 52, you.y + Math.sin(s.angle) * 34 + 5); } g.globalAlpha = 1; requestAnimationFrame(frame);
});
```

- `SOUNDS(ctx)` returns your buffers: loaded files, or made by code (`web-game-sound-maker`).
- `ctx.resume()` in the first tap, without `await`: outside of a tap it never comes back.
- Before the first tap `space` does not exist. Therefore `space?.` everywhere, and nothing is made up for afterwards.
- Pause menu, map, end of the round: `space.pause(true)`, later `space.pause(false)`. The loops come back by themselves.
- When a level ends: `space.stopAll()`, and `space.options({ ways })` for the map of the next one. When an enemy dies: `space.remove(loop)`, or it goes on snarling.

**For the eyes:** `space.signs` says what can be heard and from where. Small words or symbols around the figure or at the edge of the picture, stronger when louder. That helps people who do not hear, everybody who plays without sound, and speakers with only one channel. Give a `sign` to everything that matters for playing. Each one also has its `source`: leave out what is in the picture already, and show the same word only once.

## Step 5: measure

```js
// listen.js: runs the real space.js faster than real time and measures what reaches the left and the right ear
import { createSpace } from "./space.js";
const db = (x) => (x > 1e-6 ? 20 * Math.log10(x) : -120);
export function noise(ctx, seconds = 2) { const b = ctx.createBuffer(1, ctx.sampleRate * seconds, ctx.sampleRate), d = b.getChannelData(0); let s = 1; for (let i = 0; i < d.length; i++) { s = (Math.imul(s, 1103515245) + 12345) | 0; d[i] = ((s >>> 16) / 32768 - 1) * 0.5; } return b; }      // contains all heights, so every change can be measured
export async function render(build, { seconds = 1, frames = 60, ...options } = {}) {     // build(space, ctx) sets up and returns step(t), which is called every frame
  const ctx = new OfflineAudioContext(2, Math.round(44100 * seconds), 44100), space = createSpace(ctx, ctx.destination, options), step = build(space, ctx); step?.(0);
  for (let i = 1; i < seconds * frames; i++) { const t = i / frames; ctx.suspend(t).then(() => { step?.(ctx.currentTime); ctx.resume(); }); } return ctx.startRendering();
}
export function levels(buffer, { from = 0, to = buffer.duration, slice = 0.05 } = {}) {   // per slice: loudness left and right in dB, and how bright (share above 3000 Hz, in dB)
  const [L, R] = [0, 1].map((c) => buffer.getChannelData(c)), sr = buffer.sampleRate, n = Math.round(slice * sr), k = 1 - Math.exp((-2 * Math.PI * 3000) / sr), out = []; let a = 0, b = 0;
  for (let i = Math.round(from * sr); i + n <= to * sr; i += n) { let l = 0, r = 0, h = 0; for (let j = i; j < i + n; j++) { l += L[j] ** 2; r += R[j] ** 2; a += k * (L[j] - a); b += k * (R[j] - b); h += (L[j] - a) ** 2 + (R[j] - b) ** 2; } out.push({ left: db(Math.sqrt(l / n)), right: db(Math.sqrt(r / n)), all: db(Math.sqrt((l + r) / n / 2)), bright: db(Math.sqrt(h / (l + r || 1))) }); }
  return out;
}
export const mean = (rows) => Object.fromEntries(Object.keys(rows[0]).map((k) => [k, +(rows.reduce((s, r) => s + r[k], 0) / rows.length).toFixed(1)]));
export async function checkSpace({ view, ...options } = {}) {                             // the four questions, answered with numbers
  const rows = [], problems = [], far = view.far, at = async (x, y, o) => mean(levels(await render((s, ctx) => { s.loop(noise(ctx), { x, y }); return () => s.update(0, 0); }, { seconds: 0.8, view, ...options, ...o }), { from: 0.4 }));
  const ring = await Promise.all(Array.from({ length: 12 }, async (_, i) => { const w = (i / 12) * 2 * Math.PI, m = await at(Math.cos(w) * far * 0.3, Math.sin(w) * far * 0.3); return { from: `${i * 30} deg`, ...m, side: +(m.right - m.left).toFixed(1), want: view.turn === null ? Math.cos(w) : Math.sin(w - view.turn) }; })); rows.push(...ring);
  for (const r of ring) if (Math.abs(r.want) > 0.4 && Math.sign(r.want) * r.side < 2) problems.push(`${r.from}: side not audible (${r.side} dB)`); const most = Math.max(...ring.map((r) => Math.abs(r.side))); if (most > 25) problems.push(`one ear hears nearly nothing (${most} dB)`);
  const way = await Promise.all([0.1, 0.25, 0.4, 0.55, 0.7, 0.85, 1.05].map(async (k) => ({ from: `${Math.round(far * k)} away`, ...(await at(far * k * 0.5, far * k * 0.866)) }))); rows.push(...way); for (let i = 1; i < way.length; i++) if (way[i].all > way[i - 1].all - 1 && way[i - 1].all > -90) problems.push(`${way[i].from}: not quieter than ${way[i - 1].from}`); if (way.at(-1).all > -70) problems.push("still audible beyond far");
  const pass = levels(await render((s, ctx) => { const o = { x: -far, y: far * 0.08 }; s.loop(noise(ctx), o); return (t) => { o.x = -far + (2 * far * t) / 3; s.update(0, 0); }; }, { seconds: 3, view, ...options })); let jump = 0; for (let i = 1; i < pass.length; i++) if (pass[i].all > -60 && pass[i - 1].all > -60) jump = Math.max(jump, Math.abs(pass[i].all - pass[i - 1].all)); if (jump > 6) problems.push(`driving past: jumps by ${jump.toFixed(1)} dB`);
  return { rows, jump: +jump.toFixed(1), problems };
}
```

`await checkSpace({ view })` in the page answers four questions: is the side audible, does every step away get quieter, is there silence beyond `far`, does driving past stay smooth? For the usual `VIEW`:

| From | Left to right | Loudness |
|---|---|---|
| Right, a third of the way | 8.9 dB | -19 dB |
| Above or below | 0 dB | -19 dB |
| First person, from the side | 18.4 dB | -19 dB |
| First person, from behind | 0 dB | -24.5 dB and duller |

- Under 3 dB nobody notices the side. Above 25 dB one ear hears nothing: unpleasant with headphones, and lost for people who hear with that one.
- If far things are too quiet, raise `near`, not the volume of the file.
- Your own walls: `render` with `ways`, once in the same room, once next door. Next door at least 6 dB quieter, and duller.

## Step 6: people

```js
// page.js: "Where was it?" for people. sounds = { step: AudioBuffer, ... }
import { createSpace, VIEW } from "./space.js";
export function earTest(root, ctx, sounds, { view = VIEW, rounds = 24, random = Math.random, ...options } = {}) {
  const el = (tag, text, to = root) => { const e = document.createElement(tag); e.textContent = text; to.append(e); return e; }, space = createSpace(ctx, ctx.destination, { view, ...options }), names = view.turn === null ? ["right", "below right", "below", "below left", "left", "above left", "above", "above right"] : ["ahead", "ahead right", "right", "behind right", "behind", "behind left", "left", "ahead left"];
  const log = [], start = el("button", "Start"), again = el("button", "Hear it again"), say = el("p", "Close your eyes while it plays, then choose. Once with headphones, once with the speaker."), field = el("div", ""), done = el("pre", ""); let now = null; say.setAttribute("role", "status"); again.disabled = true;
  function sound() { const w = (now.dir * Math.PI) / 4 + (view.turn ?? 0), d = view.near + (view.far - view.near) * (now.far ? 0.55 : 0.05); space.update(0, 0); space.play(sounds[now.name], Math.cos(w) * d, Math.sin(w) * d); }
  function next() { if (log.length >= rounds) { now = null; again.disabled = true; say.textContent = "Finished"; done.textContent = JSON.stringify(result(log, view), null, 2); return; } const keys = Object.keys(sounds); now = { dir: Math.floor(random() * 8), far: random() < 0.5, name: keys[Math.floor(random() * keys.length)] }; again.disabled = false; sound(); }
  names.forEach((n, i) => { for (const far of [false, true]) el("button", `${n}, ${far ? "far" : "near"}`, field).onclick = () => { if (!now) return; log.push({ ...now, said: i, saidFar: far }); say.textContent = `${log.length} of ${rounds}`; now = null; setTimeout(next, 500); }; });
  start.onclick = () => { ctx.resume(); log.length = 0; done.textContent = ""; next(); }; again.onclick = () => now && sound(); return { log, get asked() { return now; } };
}
export function result(log, view = VIEW) {                                              // guessing alone gives about 0.4, 0.4 and 0.5
  const side = (d) => Math.sign(Math.round((view.turn === null ? Math.cos((d * Math.PI) / 4) : Math.sin((d * Math.PI) / 4)) * 10)), front = (d) => Math.sign(Math.round((view.turn === null ? Math.sin((d * Math.PI) / 4) : Math.cos((d * Math.PI) / 4)) * 10)), share = (f, ok) => { const a = log.filter(f); return a.length ? +(a.filter(ok).length / a.length).toFixed(2) : null; };
  return { asked: log.length, side: share((l) => side(l.dir), (l) => side(l.said) === side(l.dir)), [view.turn === null ? "aboveBelow" : "frontBack"]: share((l) => front(l.dir) && !side(l.dir), (l) => front(l.said) === front(l.dir)), distance: share(() => true, (l) => l.far === l.saidFar) };
}
```

`earTest(document.body, ctx, { steps, growl })`. 24 sounds, once with headphones and once with the speaker. `side` should reach 0.9. If `distance` stays below 0.7, only near and far differ too little: lower `far`.
`frontBack` is often no better than guessing even with good headphones. That is normal and the reason for the signs.

## Verification

1. `checkSpace` for the view of the game, once more with `headphones: true`: no problems. The table belongs in the report.
2. **No clicks:** a plain tone that drives past, is switched off, jumps from left to right: the largest jump between neighbouring samples stays below twice that of the resting tone.
3. **Ways:** a program that walks only towards the place `ways.find` names reaches every goal in at least ten levels of the game.
4. **Walls:** same room, next room with an open door, with a closed door, closed box: loudness, brightness and side for each.
5. **Limits:** 30 loops, `most: 6`: never more than 6 run, all 30 have their sign.
6. **Mono:** both sides are equal, nothing gets lost.
7. **Turning on the spot** (first person): sounds wander the other way round. Something ahead is in the middle.
8. **Before the first tap, pause, hidden tab, end of the level:** nothing sounds on, nothing comes all at once, no error.
9. **Without sound:** the game can be won by the signs alone.
10. **People:** `earTest` with two persons. NOT CHECKED if nobody listened. Do not write that it sounds real, write what was measured.

## Output format

```markdown
# Positional sound: <game>
| Sound | Tells | Carries (near / far) | Loop | Sign |
|---|---|---|---|---|
| From | Left to right | Loudness | Brightness |
|---|---|---|---|
People: <headphones: side, front and back, distance / speaker: the same> or NOT CHECKED
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Many play on a phone with one speaker or without sound: the signs are part of the game, not an extra.
- Say "better with headphones" on the title screen only if it is true, and put the switch next to it.
