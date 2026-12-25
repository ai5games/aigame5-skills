---
name: web-game-engine-sound
description: Makes sounds that follow a value in a browser game, such as an engine that revs up, skidding tyres, wind that grows with speed, a jetpack, gravel under the wheels, a charging weapon or a winch, with plain Web Audio, no engine and no sound files needed. Covers six motors made from code, a gearbox that turns speed into revs so that the engine does not drone at top speed, the difference between gas and no gas, wheels in the air, own recordings at several speeds joined without a seam, sounds that end by themselves in a pause, a hidden tab or a crash instead of ringing on, several cars at once, and a check without ears that measures pitch, clicks, loudness, small phone speakers and sounds that never stop. Use for "add an engine sound", "the car sounds like a mosquito", "the engine keeps running after game over", "wind when falling" or "a charging sound". Not for single effects (`web-game-sound-maker`), playing many effects together (`web-game-sounds`) or the background noise of a place (`web-game-ambience`).
---

# Web game engine sound

Most sounds in a game happen once. An engine, the wind and a jetpack last, and change with a value of the game. Two things usually go wrong: the pitch simply follows the speed, so that the car whines like a mosquito at top speed, and the sound rings on when the game stops.
Here both are solved by the way it is built: **a gearbox stands between speed and sound, and a sound lives only as long as the game keeps calling it.**

## When to use

- Something in the game runs, rolls, slides, flies, burns or charges, and the sound should follow it.
- There is such a sound, but it drones, clicks, or does not stop.

**Not a good fit:** simulators in which people want to recognise a certain engine by ear. That needs recordings of it, step 5.

## Step 1: which value, which sound?

| In the game | Sound | Value from 0 to 1 |
|---|---|---|
| Car, motorbike, tractor | `createMotor` with `createGears` | revs and gas, not the speed |
| Tyres that slide | `skid` | how fast the wheels slide sideways, 0 while they grip |
| Wheels or a ball on the ground | `gravel`, `roll` | speed, 0 in the air |
| Falling, gliding, high speed | `wind` | speed divided by the highest speed |
| Jetpack, rocket | `jet` | thrust, not height |
| Electric car, drone, lift | `electric` | speed |
| Loading a shot | `charge` | how far it is loaded |
| Rope, crane, gate | `winch` | speed of the rope |

Take two or three at most. An engine, some wind and the tyres are a car. With five, one hears only noise.

## Step 2: a sound that cannot get stuck

```js
// held.js: a sound that lives only as long as the game keeps calling set(). No call for 0.3 s: it fades out by itself.
export const unit = (x, or = 0) => Number.isFinite(x) ? Math.min(1, Math.max(0, x)) : or;      // NaN from the game must not stop the sound engine
export const mix = (a, b, t) => a + (b - a) * t;
export const sweep = (a, b, t) => a * (b / a) ** t;                                              // for pitches: equal steps sound equal

// The state may carry loud, from 0 to 1: { value: 0.7, loud: 0.3 } for something farther away.
// build(ctx, gate) makes the nodes, joins them to gate and returns { sources, apply(state, to) }. apply returns the loudness.
export function createHeld(ctx, out, build, { hold = 0.3, fade = 0.06 } = {}) {
  let now = null, last = -1, ends = -1;
  function start(at) {
    const gate = new GainNode(ctx, { gain: 0 }); gate.connect(out);          // not gain.value = 0: the cancelling below would undo it, and every start would click
    now = { gate, fresh: true, ...build(ctx, gate) };
    for (const s of now.sources) s.start(at, s.buffer ? Math.random() * s.buffer.duration : undefined);
    now.sources[0].onended = () => gate.disconnect();
  }
  const to = (at, fresh) => (param, value, slow = 0.03) => {
    if (!Number.isFinite(value)) return;
    param.cancelScheduledValues(at);
    if (fresh) param.setValueAtTime(value, at); else param.setTargetAtTime(value, at, slow);
  };
  return {
    set(state, at = ctx.currentTime) {                       // every frame. at: only for tests that plan ahead
      if (now && at >= last && at < last + 0.02) return;     // 50 changes a second are enough
      if (!now || at > ends - 0.1) start(at);
      last = at; ends = at + hold + fade * 8;
      const level = now.apply(state, to(at, now.fresh)); now.fresh = false;
      const g = now.gate.gain; g.cancelScheduledValues(at);
      g.setTargetAtTime(Number.isFinite(level) ? level * unit(state?.loud, 1) : 0, at, fade / 2);
      g.setTargetAtTime(0, at + hold, fade);                 // the way out is always planned already
      for (const s of now.sources) s.stop(ends);             // the last call counts
    },
    stop(at = ctx.currentTime) {                             // for "engine off". For pause simply do not call set()
      if (!now || at > ends) return;
      now.gate.gain.cancelScheduledValues(at); now.gate.gain.setTargetAtTime(0, at, fade);
      for (const s of now.sources) s.stop(at + fade * 8);
      now = null; last = ends = -1;
    },
  };
}
```

Every `set()` already plans the end: if no other call follows within 0.3 s, the sound fades out, and its parts are thrown away. That is why **there is nothing to do for pause, game over, a hidden tab, a change of scene or an error in the game**. The game stops calling, and it is quiet. When it calls again, the sound comes back.
Therefore call `set()` in every frame of the running game, also when the value is 0, and never from the pause menu.

**`loud`** makes any of these sounds quieter without changing its character: `roll.set({ value: 0.85, loud: 0.3 })`, `motor.set({ revs, gas, loud })`. It is meant for things that come closer: `loud = 1 / (1 + (distance / 260) ** 2)`, with half the visible width in place of 260.

## Step 3: the engine

```js
// motor.js: engines without sound files. set({ revs, gas }), both from 0 to 1.
import { createHeld, unit, mix } from "./held.js";

// idle, max: turns per minute | cylinders | uneven: 0 smooth to 0.6 rattling | body: the fixed tones of exhaust and bonnet in Hz | two: two-stroke
export const MOTORS = {
  car:     { idle: 850, max: 6500, cylinders: 4, uneven: 0.12, body: [180, 520, 1500], bright: [700, 4200], level: 1 },
  sports:  { idle: 1000, max: 8500, cylinders: 8, uneven: 0.2, body: [140, 620, 2100], bright: [900, 6500], level: 0.9 },
  truck:   { idle: 550, max: 2400, cylinders: 6, uneven: 0.25, body: [110, 340, 900], bright: [500, 2200], level: 1.1 },
  bike:    { idle: 1100, max: 9000, cylinders: 2, uneven: 0.4, body: [220, 780, 2400], bright: [900, 6000], level: 0.95 },
  scooter: { idle: 1600, max: 8000, cylinders: 1, two: true, uneven: 0.3, body: [420, 1200, 3000], bright: [1200, 6000], level: 0.8 },
  tractor: { idle: 450, max: 1800, cylinders: 2, uneven: 0.35, body: [120, 300, 800], bright: [500, 1800], level: 1.2 },
};

const STEP = 2048, CYCLES = 24;
export const bangs = (m, revs) => mix(m.idle, m.max, revs) / 60 * m.cylinders / (m.two ? 1 : 2);   // explosions per second = the pitch one hears

// 24 working cycles, each a little different. One repeated for ever would sound like an organ pipe.
function cycles(ctx, m) {
  const b = ctx.createBuffer(1, STEP * CYCLES, ctx.sampleRate), d = b.getChannelData(0), N = d.length;
  const own = Array.from({ length: m.cylinders }, () => 1 - m.uneven * Math.random());              // every cylinder has its own strength
  const len = STEP / m.cylinders;
  for (let c = 0; c < CYCLES; c++) for (let k = 0; k < m.cylinders; k++) {
    const at = Math.round(c * STEP + (k + m.uneven * 0.12 * (Math.random() - 0.5)) * len), amp = own[k] * (0.9 + 0.2 * Math.random());
    for (let i = 0; i < len * 2; i++) {                                                             // a bang: quick up, slower down, a little noise in it
      const x = i / len, y = amp * (1 - Math.exp(-x * 40)) * Math.exp(-x * 7) * (1 + 0.5 * (Math.random() * 2 - 1));
      d[(at + i + N) % N] += y;
    }
  }
  let mean = 0; for (const x of d) mean += x / N;
  let top = 0; for (let i = 0; i < N; i++) { d[i] -= mean; top = Math.max(top, Math.abs(d[i])); }
  for (let i = 0; i < N; i++) d[i] /= top;
  return b;
}
export function noise(ctx, seconds = 2) {
  const b = ctx.createBuffer(1, seconds * ctx.sampleRate, ctx.sampleRate), d = b.getChannelData(0);
  for (let i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1;
  return b;
}
export const node = (ctx, kind, set = {}) => {
  const n = ctx["create" + kind](); for (const k in set) n[k] instanceof AudioParam ? n[k].value = set[k] : n[k] = set[k]; return n;
};

export function createMotor(ctx, out, kind = "car", options) {
  const m = typeof kind === "string" ? MOTORS[kind] : kind;
  if (!m) throw new Error(`motor: "${kind}" is not in MOTORS`);
  const cyc = cycles(ctx, m), hiss = noise(ctx);
  return createHeld(ctx, out, (ctx, gate) => {
    const src = node(ctx, "BufferSource", { buffer: cyc, loop: true }), air = node(ctx, "BufferSource", { buffer: hiss, loop: true });
    const tone = node(ctx, "BiquadFilter", { type: "lowpass", Q: 0.5 });
    const low = node(ctx, "Gain", { gain: 0.5 }); src.connect(low).connect(tone);
    m.body.forEach((f, i) => {                                                                       // these stay where they are while the pitch moves
      const b = node(ctx, "BiquadFilter", { type: "bandpass", frequency: f, Q: 1.6 }), g = node(ctx, "Gain", { gain: [1.2, 1.5, 1.1][i] ?? 1 });
      src.connect(b).connect(g).connect(tone);
    });
    const suck = node(ctx, "BiquadFilter", { type: "bandpass", frequency: m.body.at(-1), Q: 0.7 }), sg = node(ctx, "Gain", { gain: 0 });
    air.connect(suck).connect(sg).connect(gate); tone.connect(gate);
    return { sources: [src, air], apply(s, to) {
      const r = unit(s.revs), gas = unit(s.gas, 1), turn = mix(m.idle, m.max, r) / 60 / (m.two ? 1 : 2);
      to(src.playbackRate, turn * STEP / ctx.sampleRate, 0.02);
      to(tone.frequency, mix(m.bright[0], m.bright[1], (0.25 + 0.75 * gas) * (0.3 + 0.7 * r)), 0.04);  // gas opens the sound, letting go closes it
      to(sg.gain, 0.12 * gas * r, 0.05);
      return m.level * (0.15 + 0.125 * r) * (0.55 + 0.45 * gas);
    } };
  }, options);
}
```

- **It is built like a real one:** a row of bangs, and a body with fixed tones around them. Only the bangs get faster. If a recording is simply played faster, the body gets smaller too, and that is the mosquito.
- `cylinders` and `uneven` make the character: few and uneven rattles, many and even sings.
- **An own engine:** copy a line of `MOTORS`, change it, and pass the object instead of the name. Heavier: `idle`, `max` and `body` lower. Angrier: `uneven` and `bright` higher.
- `body` needs something above 300 Hz. The deep part of an engine does not come out of a phone.

## Step 4: from speed to revs

```js
// gears.js: turns the speed of the game into revs and gas. Knows nothing about sound.
export function createGears({ top, gears = 5, up = 0.94, down = 0.62, pause = 0.16 } = {}) {
  if (!(top > 0)) throw new Error("gears: top has to be the highest speed of the game");
  const reach = Array.from({ length: gears }, (_, i) => top * 1.12 * ((i + 1) / gears) ** 0.85);     // speed at full revs, per gear. 1.12: the last gear never screams
  let gear = 0, revs = 0, wait = 0;
  return {
    get gear() { return gear + 1; },
    // speed: as in the game, sign does not matter | gas 0..1 | air: wheels off the ground
    update(dt, speed, gas = 1, { air = false } = {}) {
      const v = Math.min(Math.abs(speed) || 0, top * 1.1); gas = Math.min(1, Math.max(0, +gas || 0)); dt = Math.min(Math.max(dt || 0, 0), 0.1);
      wait = Math.max(0, wait - dt); let shifted = 0;
      if (!wait && !air) {
        if (gear < gears - 1 && v / reach[gear] > up) { gear++; shifted = 1; wait = pause; }
        else { const before = gear; while (gear > 0 && v / reach[gear - 1] < down) gear--; if (gear < before) { shifted = -1; wait = pause / 2; } }
      }
      let want = v / reach[gear];
      if (gear === 0) want = Math.max(want, 0.42 * gas * (1 - want));                                // pulling away: the clutch slips, the engine is already louder
      if (air) want = gas ? 1 : 0;
      const step = dt * (want > revs ? (air ? 3 : 5) : 3.5);                                         // a flywheel does not jump
      revs += Math.max(-step, Math.min(step, want - revs));
      return { revs: Math.min(1, Math.max(0, revs)), gas: wait && !air ? 0 : gas, gear: gear + 1, shifted };
    },
    reset() { gear = 0; revs = 0; wait = 0; },
  };
}
```

- `top` is the highest speed of the game in its own unit. The revs climb, fall with every gear and climb again: this is what tells the ear "faster and faster", even though the pitch stays within its range.
- **Gas is what the player presses**, not whether the car gets faster. Letting go has to be heard at once, long before the car is slower.
- `air: true` while the wheels do not touch the ground: the engine howls, and a jump feels twice as high.
- `shifted` is 1 or -1 in the moment of changing: a good place for a small jerk of the picture.
- For a boat, a plane or a kart without gears: `gears: 1`.
- **A game that starts fast and hardly gets faster**, such as an endless runner, stays in one gear and drones. Give it only what comes on top of the start: with speeds from 7 to 11, `createGears({ top: 5 })` and `gears.update(dt, speed - 6.5, 1)`. Now a minute goes through all five gears.
- Cars of the computer: one `createGears` for each. Their gas is what their steering program wants.

## Step 5: the others, and recordings

```js
// follow.js: other sounds that follow one value from 0 to 1. At 0 they are silent.
import { createHeld, unit, mix, sweep } from "./held.js";
import { noise, node } from "./motor.js";

// hiss: noise band in Hz from quiet to full, then its sharpness and share | tone: wave, pitch from quiet to full, share
// shake: trembling per second from quiet to full, depth | level: loudness at full | curve: above 1 = stays quiet for long
export const FOLLOW = {
  wind:     { hiss: [250, 1100, 1.2, 1], shake: [0.3, 0.9, 0.35], level: 0.35, curve: 1.8 },
  skid:     { hiss: [900, 1300, 5, 1], tone: ["sawtooth", 520, 680, 0.25], shake: [17, 26, 0.35], level: 0.25, curve: 0.7 },
  gravel:   { hiss: [500, 1500, 0.8, 1], shake: [9, 34, 0.7], level: 0.3, curve: 0.8 },
  roll:     { hiss: [120, 420, 1.5, 1.4], shake: [3, 14, 0.5], level: 0.45, curve: 0.8 },
  jet:      { hiss: [350, 1600, 0.7, 1], tone: ["sawtooth", 55, 90, 0.3], shake: [11, 17, 0.2], level: 0.35, curve: 0.6 },
  electric: { hiss: [1500, 5000, 1, 0.12], tone: ["triangle", 180, 1500, 0.7], level: 0.15, curve: 0.5 },
  charge:   { tone: ["sawtooth", 110, 660, 0.7], hiss: [600, 3000, 2, 0.4], shake: [6, 24, 0.4], level: 0.175, curve: 0.5 },
  winch:    { tone: ["square", 70, 130, 0.5], hiss: [700, 1300, 3, 0.8], shake: [6, 15, 0.8], level: 0.225, curve: 0.4 },
};

export function createFollow(ctx, out, kind, options) {
  const p = typeof kind === "string" ? FOLLOW[kind] : kind;
  if (!p) throw new Error(`follow: "${kind}" is not in FOLLOW`);
  const buf = p.hiss && noise(ctx, 3);
  return createHeld(ctx, out, (ctx, gate) => {
    const sources = [], moves = [], sum = node(ctx, "Gain", { gain: 1 });
    if (p.hiss) {
      const [a, b, Q, share] = p.hiss, s = node(ctx, "BufferSource", { buffer: buf, loop: true }), f = node(ctx, "BiquadFilter", { type: "bandpass", Q }), g = node(ctx, "Gain", { gain: share * (0.8 + Q * 0.35) });
      s.connect(f).connect(g).connect(sum); sources.push(s); moves.push((v, to) => to(f.frequency, sweep(a, b, v), 0.05));
    }
    if (p.tone) {
      const [type, a, b, share] = p.tone, s = node(ctx, "Oscillator", { type }), f = node(ctx, "BiquadFilter", { type: "lowpass" }), g = node(ctx, "Gain", { gain: share * 0.6 });
      s.connect(f).connect(g).connect(sum); sources.push(s); moves.push((v, to) => { const hz = sweep(a, b, v); to(s.frequency, hz, 0.03); to(f.frequency, hz * 5, 0.05); });
    }
    if (p.shake) {
      const [a, b, depth] = p.shake, s = node(ctx, "Oscillator", { type: "sine" }), g = node(ctx, "Gain", { gain: depth / 2 });
      sum.gain.value = 1 - depth / 2; s.connect(g).connect(sum.gain); sources.push(s); moves.push((v, to) => to(s.frequency, sweep(a, b, v), 0.1));
    }
    sum.connect(gate);
    return { sources, apply(value, to) { const v = unit(value?.value ?? value); for (const m of moves) m(v, to); return p.level * v ** p.curve; } };
  }, options);
}
```

An own sound is one more line in the table. `curve` decides when it is heard: wind with 1.8 stays away for long and then comes with force, a jetpack with 0.6 is there at once.

```js
// recorded.js: an engine from recordings, each held at one speed. Same set({ revs, gas }) as motor.js.
import { createHeld, unit, mix } from "./held.js";

// takes: [{ buffer, rpm }], at least two, seamless loops | idle, max: turns per minute of the engine
export function createRecorded(ctx, out, takes, { idle, max, level = 0.4, ...options } = {}) {
  const t = [...takes].sort((a, b) => a.rpm - b.rpm);
  if (!t.length || t.some((x) => !(x.rpm > 0) || !x.buffer)) throw new Error("recorded: every take needs buffer and rpm");
  idle ??= t[0].rpm; max ??= t.at(-1).rpm * 1.2;
  return createHeld(ctx, out, (ctx, gate) => {
    const tone = ctx.createBiquadFilter(); tone.type = "lowpass"; tone.connect(gate);
    const voices = t.map((x) => { const s = ctx.createBufferSource(), g = ctx.createGain(); s.buffer = x.buffer; s.loop = true; g.gain.value = 0; s.connect(g).connect(tone); return { s, g, rpm: x.rpm }; });
    return { sources: voices.map((v) => v.s), apply(s, to) {
      const rpm = mix(idle, max, unit(s.revs)), gas = unit(s.gas, 1);
      let i = voices.findIndex((v) => v.rpm > rpm); if (i < 0) i = voices.length;                    // i - 1 lies below, i above
      const a = voices[i - 1]?.rpm, b = voices[i]?.rpm, x = !a ? 1 : !b ? 0 : Math.log(rpm / a) / Math.log(b / a);
      voices.forEach((v, k) => {
        to(v.s.playbackRate, rpm / v.rpm, 0.02);                                                    // all run at the right pitch, also the silent ones
        to(v.g.gain, k === i ? Math.sin(x * Math.PI / 2) : k === i - 1 ? Math.cos(x * Math.PI / 2) : 0, 0.04);
      });
      to(tone.frequency, mix(1200, 16000, gas ** 2), 0.05);
      return level * (0.6 + 0.4 * gas);
    } };
  }, options);
}
```

Only needed if you have recordings: at least two, better three, each held at one speed, for example 1000, 2500 and 5000 turns, cut so that they run round without a gap (`web-game-music` shows how). No take is played at more than about double or less than half its speed, or the body gets too small or too big again. Use only recordings that you are allowed to use, and write down where they come from.

## Step 6: put it in

The page and a small game with everything in it:

```html
<!DOCTYPE html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Hill drive</title>
<style>
  html, body { margin: 0; height: 100%; background: #16202b; color: #fff; font: 16px system-ui, sans-serif; overflow: hidden; touch-action: none; user-select: none; -webkit-user-select: none; }
  canvas { display: block; width: 100%; height: 100%; }
  #bar { position: fixed; top: 0; left: 0; right: 0; padding: 8px; display: flex; gap: 8px; flex-wrap: wrap; align-items: center; }
  select, button { font: inherit; min-height: 44px; padding: 0 12px; }
</style>
<canvas id="view"></canvas>
<div id="bar">
  <select id="kind" aria-label="Engine"></select>
  <button id="pause">Pause</button>
  <button id="sound" aria-pressed="true">Sound on</button>
  <span id="info"></span>
</div>
<script type="module" src="game.js"></script>
</html>
```

```js
// game.js: a car on hills. Right half of the screen or arrow right: gas. Left half or arrow left: brake.
import { createMotor, MOTORS } from "./motor.js";
import { createFollow } from "./follow.js";
import { createGears } from "./gears.js";

const $ = (id) => document.getElementById(id), view = $("view"), g = view.getContext("2d"), TOP = 40;     // metres per second
const ctx = new AudioContext(), out = ctx.createGain(); out.connect(ctx.destination);
const wake = () => { if (ctx.state !== "running") ctx.resume().catch(() => {}); };
for (const e of ["pointerup", "click", "keydown"]) addEventListener(e, wake);

let motor, paused = false; const gears = createGears({ top: TOP }), wind = createFollow(ctx, out, "wind"), skid = createFollow(ctx, out, "skid"), gravel = createFollow(ctx, out, "gravel");
for (const k in MOTORS) $("kind").add(new Option(k));
const choose = (k) => { motor?.stop(); motor = createMotor(ctx, out, k); gears.reset(); };
choose("car"); $("kind").onchange = () => { choose($("kind").value); $("kind").blur(); };
$("pause").onclick = () => { paused = !paused; $("pause").textContent = paused ? "Go on" : "Pause"; };       // nothing about sound here
$("sound").onclick = () => { const on = out.gain.value > 0.5; out.gain.setTargetAtTime(on ? 0 : 1, ctx.currentTime, 0.02); $("sound").textContent = on ? "Sound off" : "Sound on"; $("sound").setAttribute("aria-pressed", !on); };

const held = new Set(), touch = new Map();
addEventListener("keydown", (e) => { if (e.key.startsWith("Arrow")) { held.add(e.key); e.preventDefault(); } });
addEventListener("keyup", (e) => held.delete(e.key));
view.onpointerdown = (e) => { view.setPointerCapture(e.pointerId); touch.set(e.pointerId, e.clientX > innerWidth / 2 ? "ArrowRight" : "ArrowLeft"); };
view.onpointerup = view.onpointercancel = (e) => touch.delete(e.pointerId);
addEventListener("blur", () => { held.clear(); touch.clear(); });
const down = (k) => held.has(k) || [...touch.values()].includes(k);

const ground = (x) => 6 * Math.sin(x / 37) + 3 * Math.sin(x / 13 + 1);
const car = { x: 0, y: ground(0), vx: 0, vy: 0, air: false };
function step(dt) {
  const gas = down("ArrowRight") ? 1 : 0, brake = down("ArrowLeft") ? 1 : 0, slope = (ground(car.x + 0.5) - ground(car.x - 0.5));
  if (!car.air) car.vx += (gas * 14 * (1 - car.vx / TOP) - brake * 22 * Math.sign(car.vx) - slope * 5 - car.vx * 0.03) * dt;
  if (Math.abs(car.vx) < 0.2 && !gas && Math.abs(slope) < 0.3) car.vx = 0;
  car.x += car.vx * dt; car.vy -= 14 * dt; car.y += car.vy * dt;
  const h = ground(car.x); car.air = car.y > h + 0.15;
  if (car.y <= h) { car.y = h; car.vy = Math.min(car.vx * slope, 9); }
  const e = gears.update(dt, car.vx, gas, car), v = Math.abs(car.vx) / TOP;
  motor.set(e); wind.set(v); gravel.set(car.air ? 0 : v * 0.6); skid.set(brake && !car.air ? v : 0);         // every frame, also when the value is 0
  $("info").textContent = `${Math.round(Math.abs(car.vx) * 3.6)} km/h, gear ${e.gear}${car.air ? ", in the air" : ""}`;
  return e;
}
function draw() {
  const w = view.width = innerWidth, h = view.height = innerHeight, s = Math.min(w, h * 1.6) / 60, X = (x) => (x - car.x) * s + w * 0.35, Y = (y) => h * 0.62 - y * s;
  g.fillStyle = "#3d7a4b"; g.beginPath(); g.moveTo(0, h);
  for (let px = 0; px <= w + 6; px += 6) g.lineTo(px, Y(ground(car.x + (px - w * 0.35) / s)));
  g.lineTo(w, h); g.fill(); g.save(); g.translate(X(car.x), Y(car.y)); g.rotate(-Math.atan(ground(car.x + 0.5) - ground(car.x - 0.5)));
  g.fillStyle = "#f2b134"; g.fillRect(-2 * s, -1.7 * s, 4 * s, s); g.fillRect(-s, -2.5 * s, 2 * s, s); g.fillStyle = "#111";
  for (const x of [-1.2, 1.2]) { g.beginPath(); g.arc(x * s, -0.5 * s, 0.55 * s, 0, 7); g.fill(); } g.restore();
}
let last = performance.now();
requestAnimationFrame(function frame(now) { const dt = Math.min(0.05, (now - last) / 1000); last = now; if (!paused) step(dt); draw(); requestAnimationFrame(frame); });
```

- Give `out` the effects channel of your mixer, if there is one (`web-game-sounds`), so that the volume slider counts here too.
- **Loudness:** these sounds are always there, so they stay below everything else. They come out at about -21 dB at full revs. An explosion should be clearly louder.
- **Several cars:** the own one and the two or three nearest. For the rest do not call `set()`. Eight engines cost about 1.3 % of one computer core in the measurement, so the ear is the limit, not the machine. Direction and distance: use the node of `web-game-positional-sound` as `out`.
- **Loudness in an existing game:** the effects there may be much quieter than -21 dB. Put a gain in front, `out.gain.value = 0.5`, and compare with the quietest effect that people must hear.
- **The game makes its `AudioContext` only at the first tap:** then make the sounds there too, `winch ??= createFollow(ctx, out, "winch")`. That took under 4 ms in the measurement. If the game has a switch for the sound, do not call `set()` while it is off.
- **Take the old sound out:** the timer that played a click every 0.1 s, the loop with its own `pause()`. Otherwise both play.
- **No game loop**, for example a car in a garage that revs once when tapped: a short loop of its own, `requestAnimationFrame` for 1.6 s, revs up with `gas: 1` for 0.45 s and then down with `gas: 0`. A new tap ends the old loop, and another car calls `stop()` on the one before.
- The countdown before a race: `gears.update(dt, 0, gas)` and the player can already play with the gas.
- A switch for the engine alone is worth it. Some people love it and others turn off all the sound because of it.

## Step 7: measure without ears

```js
// enginecheck.js: measures every sound without ears, in the browser console: await engineCheck()
import { createMotor, MOTORS, bangs } from "./motor.js";
import { createFollow, FOLLOW } from "./follow.js";

const RATE = 44100, db = (x) => 20 * Math.log10(Math.max(x, 1e-6));
const rms = (d, a, b) => { let s = 0; a = Math.floor(a * RATE); b = Math.floor(b * RATE); for (let i = a; i < b; i++) s += d[i] ** 2; return Math.sqrt(s / (b - a)); };
const top = (d, a = 0, b = d.length / RATE) => { let m = 0; for (let i = Math.floor(a * RATE); i < b * RATE; i++) m = Math.max(m, Math.abs(d[i])); return m; };

// plan(t) gives the value for set() at that moment, or undefined for "the game does not call"
export async function render(make, seconds, plan, highpass = 0) {
  const ctx = new OfflineAudioContext(1, seconds * RATE, RATE); let out = ctx.destination;
  if (highpass) { const a = ctx.createBiquadFilter(), b = ctx.createBiquadFilter(); a.type = b.type = "highpass"; a.frequency.value = b.frequency.value = highpass; a.connect(b).connect(out); out = a; }
  const s = make(ctx, out);
  for (let t = 0; t < seconds; t += 1 / 60) { const v = plan(t); if (v !== undefined) s.set(v, t); }
  return (await ctx.startRendering()).getChannelData(0);
}
// How well does the sound repeat after this many seconds? 1 = exactly
function repeats(d, from, period) {
  const L = Math.round(period * RATE), a = Math.floor(from * RATE), n = Math.min(RATE / 2, d.length - a - L * 1.1 | 0); let best = -1, at = 0;
  for (let lag = Math.floor(L * 0.92); lag <= L * 1.08; lag++) { let x = 0, y = 0, z = 0; for (let i = a; i < a + n; i += 2) { x += d[i] * d[i + lag]; y += d[i] ** 2; z += d[i + lag] ** 2; } const r = x / Math.sqrt(y * z); if (r > best) { best = r; at = lag; } }
  return { same: best, off: at / L - 1 };
}

export async function checkSound(name, make, value, hz) {
  const bad = [], steps = [], play = (v) => (t) => t < 1.2 ? value(v) : undefined;
  for (const v of hz ? [0, 0.5, 1] : [0.25, 0.6, 1]) {
    const d = await render(make, 2.2, play(v)), phone = await render(make, 1.2, play(v), 300);
    const loud = rms(d, 0.4, 1.1), small = db(rms(phone, 0.4, 1.1)) - db(loud); steps.push(db(loud));
    if (!(loud > 0.001)) bad.push(`silent at ${v}`);
    if (top(d) > 1) bad.push(`above full scale at ${v}`);
    if (small < -14) bad.push(`at ${v} a phone hears almost nothing (${small.toFixed(0)} dB above 300 Hz)`);
    if (rms(d, 0, 0.004) > 0.35 * loud) bad.push("clicks at the start");
    let end = d.length - 1; while (end > 0 && Math.abs(d[end]) < 0.0005) end--; end /= RATE;       // the last moment one hears anything
    if (end > 2.1) bad.push("goes on although the game no longer calls"); else if (end > 0.01 && rms(d, end - 0.004, end) > 0.1 * loud) bad.push("clicks at the end");
    if (hz) { const r = repeats(d, 0.5, hz(v)); if (r.same < 0.25 || Math.abs(r.off) > 0.03) bad.push(`pitch at ${v} is wrong (${(r.off * 100).toFixed(0)} %, ${r.same.toFixed(2)})`); }
  }
  if (steps[2] < steps[0]) bad.push("quieter at full than at the start");
  if (hz && steps[2] - steps[0] > 14) bad.push("idling is lost beside full revs");
  const nan = await render(make, 1, (t) => value(t < 0.5 ? 0.6 : NaN)); if (nan.some((x) => !Number.isFinite(x))) bad.push("breaks on NaN");
  return { name, "dB low": +steps[0].toFixed(1), "dB mid": +steps[1].toFixed(1), "dB full": +steps[2].toFixed(1), problems: bad.join("; ") || "none" };
}

export async function engineCheck() {
  const rows = [];
  for (const k in MOTORS) rows.push(await checkSound(k, (c, o) => createMotor(c, o, k), (v) => ({ revs: v, gas: 1 }), (v) => MOTORS[k].cylinders / bangs(MOTORS[k], v)));
  for (const k in FOLLOW) rows.push(await checkSound(k, (c, o) => createFollow(c, o, k), (v) => v));
  console.table(rows); return rows;
}
```

For every sound at three values it reports: silent, too loud, pitch wrong, clicks at the start or end, does not stop, almost nothing left on a phone, quieter at full than at the start, broken by `NaN`. Check own sounds with `checkSound(name, make, value, hz)`, where `hz(v)` is the length of one round of the engine in seconds and is left out for noises.

It measures mistakes, not beauty. **Whether it sounds like a tractor only a person can say.** Play it to somebody without naming it, and ask what it is.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Sounds like a mosquito | The pitch follows the speed | `createGears` between them, `body` stays fixed |
| Sounds like an organ | Every bang is the same | `uneven` above 0.1, 24 different rounds as in `cycles` |
| Drones at top speed | The last gear reaches the end of the revs | 1.12 in `reach`, a little higher if needed |
| Jumps between two gears | The same speed for up and down | `down` clearly below `up`, 0.62 and 0.94 |
| Rings on after game over | `set()` is still called by a loop behind the screen | Call it only where the rules of the game run |
| One tone for minutes | The speed hardly changes | Only the part above the start speed, step 4 |
| Stutters | Fewer than four calls a second | A game this slow: `{ hold: 0.6 }` as the last value |
| Clicks at every start | Volume set and then cancelled in the same moment | `new GainNode(ctx, { gain: 0 })` as in `held.js` |
| Nothing at all | The sound is asleep until the first tap | `web-game-no-sound` |

## Verification

1. **`engineCheck()`:** no problems, also for your own sounds.
2. **Break it on purpose:** take the line with "the way out" out of `held.js`. The check must report it. If not, it is measuring something else.
3. **Gears:** from standing to top speed one hears every gear once. At any constant speed it does not keep changing.
4. **Pause, game over, another tab, restart:** quiet within half a second each time, and back again afterwards.
5. **Stop the game for a second** (a breakpoint, or a loop that waits): no ringing, and it comes back.
6. **Change the car ten times:** the old engine is gone, only one is heard.
7. **Everything at once at full strength:** the highest value stays below 1.
8. **A phone loudspeaker:** the engine is recognisable. NOT CHECKED if there was none.
9. **Somebody listened** for five minutes without being annoyed. NOT CHECKED if nobody did. Say so plainly.

## Output format

```markdown
# Sounds that follow: <game>
| Thing | Sound | Value | Called where |
|---|---|---|---|
Engine: <kind, own numbers> | Gears: <n>, top <...> | Recordings: <none / source and licence>
engineCheck: <n> sounds, <n> problems | Highest value, all together: <...>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- The sound needs a first tap inside the game. A start button is enough.
- Players can leave the page of the game open in a tab. With `held.js` it is quiet there without any further work.
- Everything here is made from code, so there are no files to load and no licences to name. For recordings name the source in the description.
