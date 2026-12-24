---
name: web-game-sounds
description: Plays the sound effects of a browser game so that they work together, with plain Web Audio and no engine. Covers which events deserve a sound, bringing files from different sources to one loudness, cutting silence at the start, variation so that a sound heard 500 times does not annoy, limits when twenty coins ring at once, which sound gives way when too many play, engine and rain loops that start and stop without a click, volume sliders, making room for a warning, left and right, rising tones for combos, and a test that renders the busiest second of the game and measures it. Use for "add sound effects", "the sounds crackle when a lot happens", "the coin sound is annoying", "some sounds are much louder than others" or "all sounds come at once when I start". Not for composing music (`web-game-music`), spoken lines (`web-game-voice`) or designing a single sound from nothing.
---

# Web game sounds

Finding a good explosion takes a minute. What makes a game sound cheap comes afterwards: every file has its own loudness, the same coin
rings 500 times without change, twenty at once crackle, and the one warning that matters is lost among them.

## When to use

- A game without sound, or with sounds that were only thrown in.
- Crackling, sounds that cut each other off, or a burst of sounds after the first tap.
- Players who switch the sound off after two minutes.

**Not a good fit:** music (`web-game-music`), speech (`web-game-voice`), games on the beat (`web-rhythm-game`), sound inside an engine with its own mixer.

## Step 1: what gets a sound

Write one row per event before looking for files.

| Role | Examples | Heard | Loudness | Priority |
|---|---|---|---|---|
| `often` | Step, shot, coin, button | Many times a minute | Quiet, short, under 0.2 s | 1 |
| `normal` | Jump, hit, door, enemy down | A few times a minute | Middle | 2 |
| `big` | Explosion, level done, own damage | Now and then | Loud, up to 2 s | 3 |

- First the answer to each action of the player, then dangers, then rewards, last decoration. Many good games have fewer than 15 sounds.
- **Own damage and warnings must differ from everything else** with closed eyes. They carry information, the rest carries mood.
- Nothing may be only a sound: whoever plays muted sees it as well.
- Write down source and licence of each file while you download it, not at the end.

## Step 2: one loudness

Files from five packs differ by 20 dB and more. Measure them, do not trust the eye or the file name.

```js
// levels.js: works on an AudioBuffer. All levels in dB, 0 is the loudest a file can hold.
const db = (x) => (x > 1e-6 ? 20 * Math.log10(x) : -120);
export function measure(buffer) {
  const sr = buffer.sampleRate, n = buffer.length, ch = Array.from({ length: buffer.numberOfChannels }, (_, c) => buffer.getChannelData(c)), w = Math.round(sr * 0.05);
  let peak = 0; for (const d of ch) for (let i = 0; i < n; i++) peak = Math.max(peak, Math.abs(d[i]));
  if (!peak) return { peak: -120, loud: -120, phone: -120, lead: 0, length: buffer.duration };
  const audible = (i) => ch.some((d) => Math.abs(d[i]) > peak * 0.01); let a = 0, b = n - 1; while (a < b && !audible(a)) a++; while (b > a && !audible(b)) b--;
  const loudest = (cut) => { let top = 0; const st = ch.map(() => 0), k = 1 - Math.exp((-2 * Math.PI * cut) / sr); let sum = 0, c = 0; for (let i = a; i < n; i++) { ch.forEach((d, j) => { st[j] += k * (d[i] - st[j]); const h = d[i] - st[j]; sum += h * h; }); if (++c === w || i === n - 1) { top = Math.max(top, sum / (w * ch.length)); sum = 0; c = 0; } } return db(Math.sqrt(top)); };      // the loudest 50 ms, without the lowest tones
  return { peak: +db(peak).toFixed(1), loud: +loudest(100).toFixed(1), phone: +loudest(500).toFixed(1), lead: +(a / sr).toFixed(4), length: +((b - a) / sr).toFixed(3) };      // phone: what a small speaker leaves of it
}
export const TARGET = { often: -26, normal: -21, big: -15 };
export const gainFor = (m, role = "normal") => (m.loud <= -100 ? 0 : 10 ** (Math.min(TARGET[role] - m.loud, -1 - m.peak) / 20));      // never lifted above -1 dB
export function report(all) {                                                          // { coin: measure(...), ... } gives a list of things to do
  const out = []; for (const [k, m] of Object.entries(all)) { if (m.loud <= -100) { out.push(`${k}: silent file`); continue; } if (m.lead > 0.02) out.push(`${k}: ${Math.round(m.lead * 1000)} ms of silence at the start (skipped when playing)`); if (m.loud - m.phone > 12) out.push(`${k}: nearly gone on a phone speaker, add something above 500 Hz`); if (m.peak > -0.1) out.push(`${k}: touches the limit, possibly distorted already`); }
  return out;
}
```

- Silence at the start is the usual reason for "the sound comes late". MP3 files often have some. The player below skips it.
- An explosion made only of deep rumble is not there on a phone. Add noise or a crack above 500 Hz.
- `.mp3` and `.m4a` play everywhere. Mono, 96 kbit/s is enough for effects. 20 sounds stay below 300 kB.

## Step 3: the player

```js
// sounds.js: defs = { coin: { buffers: [a, b, c], role: "often", vary: 1, limit: 3, gap: 0.05 } }
import { measure, gainFor } from "./levels.js";
const RANK = { often: 1, normal: 2, big: 3 };
export function createSounds(ctx, defs, { out = ctx.destination, max = 16, random = Math.random } = {}) {
  let live = []; const last = new Map(), stats = { played: 0, merged: 0, cut: 0, dropped: 0, unknown: [] }, real = !("startRendering" in ctx);
  for (const d of Object.values(defs)) d.info = (d.buffers ?? []).map((b) => { const m = measure(b); return { b, lead: Math.max(0, m.lead - 0.002), g: gainFor(m, d.role) * (d.gain ?? 1) }; });
  function cut(v, t) { v.g.gain.cancelScheduledValues(t); v.g.gain.setTargetAtTime(0, t, 0.006); v.src.stop(t + 0.04); live = live.filter((x) => x !== v); stats.cut++; }      // a short fade: stopping at once clicks
  function play(name, { gain = 1, rate = 1, pan = 0, at = ctx.currentTime } = {}) {
    const d = defs[name]; if (!d?.info.length) { if (!stats.unknown.includes(name)) { stats.unknown.push(name); console.warn("no sound:", name); } return null; }      // a missing file never stops the game
    if (gain <= 0.01 || (real && ctx.state !== "running")) { stats.dropped++; return null; }      // before the first tap: forget it. Otherwise all of them come at once afterwards
    live = live.filter((v) => v.end > at); const l = last.get(name);
    if (l && at - l.at < (d.gap ?? 0.05) && live.includes(l)) { l.n++; l.level = Math.max(l.level, d.info[l.i].g * gain); l.g.gain.setTargetAtTime(l.level * Math.min(1.5, l.n ** 0.25), at, 0.01); stats.merged++; return l; }      // twenty coins in one frame are one coin, a little louder, and as near as the nearest
    const own = live.filter((v) => v.name === name); if (own.length >= (d.limit ?? 4)) cut(own[0], at);
    const rank = d.priority ?? RANK[d.role] ?? 2; if (live.length >= max) { const weak = live.reduce((a, b) => (b.rank < a.rank ? b : a)); if (weak.rank > rank) { stats.dropped++; return null; } cut(weak, at); }      // the least important gives way, among equals the oldest
    let i = Math.floor(random() * d.info.length); if (d.info.length > 1 && i === l?.i) i = (i + 1) % d.info.length;      // never the same take twice in a row
    const f = d.info[i], r = rate * 2 ** (((random() * 2 - 1) * (d.vary ?? 0.7)) / 12), src = ctx.createBufferSource(), g = ctx.createGain(), level = f.g * gain; src.buffer = f.b; src.playbackRate.value = r; g.gain.value = level; let end = src.connect(g);
    if (pan) { const p = ctx.createStereoPanner(); p.pan.value = Math.max(-1, Math.min(1, pan)); end = end.connect(p); } end.connect(out); src.start(at, f.lead);
    const v = { name, src, g, level, rank, i, n: 1, at, end: at + (f.b.duration - f.lead) / r }; live.push(v); last.set(name, v); stats.played++; return v;
  }
  return { play, stop: (v) => { if (live.includes(v)) cut(v, ctx.currentTime); }, stopAll() { for (const v of [...live]) cut(v, ctx.currentTime); }, stats, get count() { live = live.filter((v) => v.end > ctx.currentTime); return live.length; } };
}
export async function loadSounds(ctx, list, base = "sounds/") {                          // { coin: { files: ["coin1.mp3", "coin2.mp3"], role: "often" } } A file that fails is left out
  await Promise.all(Object.entries(list).map(async ([name, d]) => { d.buffers = (await Promise.all((d.files ?? []).map(async (f) => { try { const r = await fetch(base + f); if (!r.ok) throw Error(r.status); return await ctx.decodeAudioData(await r.arrayBuffer()); } catch (e) { console.warn(`sound ${name}, ${f}:`, e.message); return null; } }))).filter(Boolean); }));
  return list;
}
```

- `vary` is in semitones to either side: 1 for steps and coins, 0.3 for hits, **0 for warnings, melodies and voices**. They have to be recognised.
- Three takes of everything that plays `often`. With one take only, `vary` helps, but not for long.
- Sounds belong to events, not to states: "landed", not "is on the ground". Otherwise they start 60 times a second.
- On restart and on leaving the level: `stopAll()`.

## Step 4: loops

Engine, rain, fire, a beam that keeps going.

```js
// loops.js: call set() every frame with how loud it should be now. 1 is as loud as other sounds of this role, 0 fades out and ends it.
import { measure, gainFor } from "./levels.js";
export function createLoop(ctx, buffer, out, { fade = 0.08, role = "often" } = {}) {
  if (!buffer) return { set() {}, pause() {}, on: false };                               // a missing file never stops the game
  const base = gainFor(measure(buffer), role); let src = null, g = null, lv = 0, rt = 1, held = false, want = [0, 1];
  function set(level, rate = 1) {
    want = [level, rate]; level = held ? 0 : level * base; const t = ctx.currentTime;
    if (level <= 0.001 * base) { if (src) { g.gain.cancelScheduledValues(t); g.gain.setTargetAtTime(0, t, fade / 3); src.stop(t + fade * 2); src = null; lv = 0; } return; }
    if (!src) { src = ctx.createBufferSource(); src.buffer = buffer; src.loop = true; g = ctx.createGain(); g.gain.value = 0; src.connect(g).connect(out); src.playbackRate.value = rate; src.start(t, Math.random() * buffer.duration); rt = rate; lv = 0; }
    if (Math.abs(level - lv) > 0.02 * Math.max(level, 0.05 * base)) { g.gain.setTargetAtTime(level, t, fade / 3); lv = level; } if (Math.abs(rate - rt) > 0.005) { src.playbackRate.setTargetAtTime(rate, t, 0.05); rt = rate; }      // only real changes: 60 orders a second pile up
  }
  return { set, pause(v) { if (v === held) return; held = v; set(...want); }, get on() { return !!src; } };
}
```

- The file itself must run round without a gap, see `web-game-music`. Shorter than two seconds is recognised as a loop, take 4 to 8.
- A loop is heard all the time, so it stays below everything else. An engine gets higher with speed: `loop.set(0.3 + 0.4 * v, 0.8 + 0.7 * v)`, with `v` from 0 to 1.

## Step 5: the mix

```js
// mixer.js: every sound goes through one bus. The limiter at the end catches the busiest moments.
export function createMixer(ctx, names = ["music", "effects", "ui", "voice"]) {
  const trim = ctx.createGain(), lim = ctx.createDynamicsCompressor(), top = ctx.createGain(), bus = {}, set = {}, low = {};
  lim.threshold.value = -9; lim.knee.value = 0; lim.ratio.value = 20; lim.attack.value = 0.001; lim.release.value = 0.12; top.gain.value = 10 ** (-(9 - 9 / 20) * 0.6 / 20);      // browsers raise the level after compressing. This takes it back
  trim.connect(lim).connect(top).connect(ctx.destination);
  for (const n of names) { const vol = ctx.createGain(), duck = ctx.createGain(); duck.connect(vol).connect(trim); bus[n] = duck; set[n] = vol; }
  return {
    bus, top, volume(n, v) { (n === "all" ? trim : set[n]).gain.setTargetAtTime((v / 100) ** 2, ctx.currentTime, 0.015); },      // squared: 50 sounds like half
    duck(n, { by = 0.4, hold = 0.6, back = 0.4, at = ctx.currentTime } = {}) { const g = bus[n].gain; if (at + hold < (low[n] ?? 0)) return; low[n] = at + hold; g.cancelScheduledValues(at); g.setTargetAtTime(by, at, 0.02); if (hold < Infinity) g.setTargetAtTime(1, at + hold, back / 3); },      // make room, then come back
    release(n, { back = 0.4 } = {}) { low[n] = 0; const g = bus[n].gain, t = ctx.currentTime; g.cancelScheduledValues(t); g.setTargetAtTime(1, t, back / 3); },      // ends duck(n, { hold: Infinity })
  };
}
```

- When the player is hit or a warning comes: `mixer.duck("music")` and `mixer.duck("effects")`, and play the warning on `ui`.
- Sliders for music and effects, separate. Muted stays muted after a reload. If the page goes into the background, `ctx.suspend()`.
- While somebody speaks (`web-game-voice`): `onBusy: (v) => (v ? mixer.duck("effects", { hold: Infinity }) : mixer.release("effects"))`. A fixed time ends in the middle of a sentence.
- During a pause the effects stop and the loops hold, but the menu still clicks. Therefore **not** `ctx.suspend()` for the pause menu.

## Step 6: where it is, and combos

```js
// place.js
export function hear(x, y, ear, { near = 200, far = 900, side = 600 } = {}) {             // ear: the middle of the picture or the figure, all in game units
  const d = Math.hypot(x - ear.x, y - ear.y); return { gain: d >= far ? 0 : d <= near ? 1 : (1 - (d - near) / (far - near)) ** 2, pan: Math.max(-0.7, Math.min(0.7, ((x - ear.x) / side) * 0.7)) };      // never fully to one side: some players hear with one ear only
}
export function createCombo({ hold = 1.2, now = () => performance.now() / 1000 } = {}) {   // each coin a step higher, on a scale that always sounds right
  const STEPS = [0, 2, 4, 7, 9, 12, 14, 16, 19, 21, 24]; let n = -1, t = -Infinity;
  return { next() { const at = now(); n = at - t > hold ? 0 : Math.min(n + 1, STEPS.length - 1); t = at; return 2 ** (STEPS[n] / 12); }, reset() { n = -1; t = -Infinity; } };
}
```

`sounds.play("coin", { rate: combo.next() })` with `vary: 0` on the coin. Two octaves are enough, after that it only squeaks.

## Step 7: measure the busiest second

You cannot hear crackling in the code. Let the browser render the worst moment and count.

```js
// busy.js: script = [[0, "boom"], [0.01, "coin"], ...], seconds and names. Runs the real player and the real mixer, faster than real time.
import { createSounds } from "./sounds.js";
import { createMixer } from "./mixer.js";
import { measure } from "./levels.js";
export async function renderBusy(defs, script, { seconds = 3, max = 16, rate = 44100 } = {}) {
  const ctx = new OfflineAudioContext(2, seconds * rate, rate), mix = createMixer(ctx), copy = Object.fromEntries(Object.entries(defs).map(([k, d]) => [k, { ...d }])), s = createSounds(ctx, copy, { out: mix.bus.effects, max });
  for (const [t, name, o] of [...script].sort((a, b) => a[0] - b[0])) s.play(name, { ...o, at: t }); const b = await ctx.startRendering(); let over = 0; for (let c = 0; c < 2; c++) for (const x of b.getChannelData(c)) if (Math.abs(x) >= 1) over++;
  return { ...measure(b), over, ...s.stats };                                          // over: samples that would crackle. Must be 0
}
```

## Step 8: put together

```js
const ctx = new AudioContext({ latencyHint: "interactive" }), mixer = createMixer(ctx);
for (const type of ["pointerup", "keydown"]) addEventListener(type, () => { if (ctx.state !== "running" && !document.hidden) ctx.resume(); }, true);      // before loading: the first tap may come early
let sounds, clicks, engine; const file = (f) => loadSounds(ctx, { x: { files: [f] } }).then((l) => l.x.buffers[0]);
Promise.all([loadSounds(ctx, LIST), loadSounds(ctx, UI_LIST), file("engine.mp3")]).then(([a, b, c]) => { sounds = createSounds(ctx, a, { out: mixer.bus.effects }); clicks = createSounds(ctx, b, { out: mixer.bus.ui }); engine = createLoop(ctx, c, mixer.bus.effects); });      // no await: the title must not wait for files
document.addEventListener("visibilitychange", () => (document.hidden ? ctx.suspend() : ctx.resume()));
function emit(event, o) { sounds?.play(event, o); }                                     // the game says what happened: emit("coin", hear(x, y, player)). It knows nothing about files. In the game loop: engine?.set(...)
function click(name = "click") { if (ctx.state === "running") return clicks?.play(name); const t = performance.now(); ctx.resume().then(() => { if (performance.now() - t < 300) clicks?.play(name); }); }      // the very first tap wakes the sound and must be heard itself
function onMenu(open, paused) { if (open && paused) sounds?.stopAll(); engine?.pause(open); }      // paused: false for the end screen, or it cuts off the last explosion and the final tune
```

## Verification

1. `report` lists nothing that is not known and wanted.
2. **Same loudness:** after `gainFor`, all sounds of one role are within 3 dB of each other. Exceptions are files with very sharp peaks.
3. **Busiest second:** 30 coins, 10 shots and 3 explosions within one second: `over` is 0, `played` stays small and the explosion is still the loudest thing.
4. **First tap:** trigger 50 events, then tap a button: this one click is heard, not a burst. With files that take 3 s to load, the title is there at once.
5. **500 times:** the same event every 0.2 s: never the same take twice in a row, `count` does not grow.
6. **Missing file:** delete one, also a loop: a warning in the console, the game goes on.
7. **Pause, hidden tab, restart:** nothing rings on, the engine comes back at the right loudness. The sound of the end is heard to its end behind the end screen.
8. **Ears:** a person plays for ten minutes with headphones and with a phone speaker. Which sound annoyed first? Mark NOT CHECKED if nobody listened.

## Output format

```markdown
# Sounds: <game>
| Event | Role | Files (takes) | Gain (dB) | Vary | Source and licence |
|---|---|---|---|---|---|
Busiest second: peak <dB>, over <n>, played / merged / cut / dropped <n>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
Listened by: <who, with what, or nobody>
```

An AI cannot hear. The numbers prove that nothing crackles and nothing sticks out, not that it sounds good.

## Publishing on AI Game5

- The game runs in a frame. Sound starts only after a tap **inside** the frame, so the title screen needs a button.
- Name the authors of CC BY sounds in the description of the game. "Free download" is no licence.
- Load effects before the first level, longer ones afterwards. A game that waits for sounds loses players.
