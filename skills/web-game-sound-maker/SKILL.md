---
name: web-game-sound-maker
description: Makes the sound effects of a browser game out of code, such as coin, jump, shot, hit, explosion, door, sword, glass, alarm and level done, with no sound files, no packages, no service and no recordings. Covers turning a wish like "a heavy wooden door" into layers and numbers, 18 recipes to start from, small differences between repeats, turning remarks like "deeper", "shorter" or "too sharp" into changes, checks without ears that find sounds which are too much alike, go the wrong way, click or vanish on a phone, a listening page with sliders and a guessing game for people, and saving as WAV. Use for "make me a coin sound", "I need sounds but have no files", "all my sounds are the same beep", "it sounds cheap" or "make the explosion heavier". Not for playing many sounds together and their loudness in the game (`web-game-sounds`), music (`web-game-music`) or background noise (`web-game-ambience`).
---

# Web game sound maker

A sound made by code costs nothing, needs no licence and can be changed by one number. It sounds cheap when it is a single beep. It works
when it has a beginning, a body and an end, and when a player knows with closed eyes what has just happened.

**You cannot hear.** Say so once. Numbers find faults, people decide whether it is good. So every set ends with the listening page of step 5.

## When to use

- A game without sounds, a jam, a prototype, a game that has to stay small.
- One sound is missing in an existing set, or is too much like another.

**Not a good fit:** voices, animals, real engines, a realistic style: recordings are better there (`free-game-assets`).

## Step 1: what the player should hear in it

Write the meaning first, then the sound. Two columns decide almost everything:

| Meaning | Sound |
|---|---|
| good, more, up | rises, clear tones, steps of 4, 5, 7 or 12 semitones |
| bad, less, down | falls, rough, steps of 1 or 6 semitones |
| small, light, near | high, short |
| big, heavy | low **and** a crack above 1500 Hz, longer end |
| mine | always the same family, for example square waves |
| danger | repeated, no other sound does that |

And three layers: a **crack** (noise, 0.02 to 0.05 s) says that something touched something, the **body** (a tone or filtered noise) says what it was, the **end** says how big it was. A button needs only a body.

## Step 2: the maker

```js
// make.js: a recipe becomes sound. Only numbers, no browser needed: it runs in Node and in a worker too.
const TAU = 2 * Math.PI, step = (s) => 2 ** (s / 12);
export const seeded = (s) => () => { s = (s + 0x6d2b79f5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
const STRUCK = { wood: [[1, 1, 1], [2.57, 0.5, 0.5], [4.9, 0.25, 0.3]], metal: [[1, 1, 1], [2.76, 0.7, 0.8], [5.4, 0.5, 0.6], [8.93, 0.3, 0.4]], glass: [[1, 0.8, 1], [2.32, 0.7, 0.7], [4.25, 0.5, 0.5], [6.63, 0.3, 0.35]] };      // [pitch, strength, how long] of each tone inside
const blep = (p, d) => (p < d ? 2 * (p / d) - (p / d) ** 2 - 1 : p > 1 - d ? ((p - 1) / d) ** 2 + 2 * ((p - 1) / d) + 1 : 0);      // rounds the edges of square and saw, which otherwise whistle
const lengthOf = (l) => (l.attack ?? 0.002) + (l.hold ?? 0) + (l.decay ?? 0.15);
function layer(out, l, rate, random) {
  const a = l.attack ?? 0.002, h = l.hold ?? 0, d = l.decay ?? 0.15, all = lengthOf(l), n = Math.floor(all * rate), from = Math.floor((l.at ?? 0) * rate), glide = l.glide || all, tones = l.struck ? STRUCK[l.struck] : [[1, 1, 1]], phase = tones.map(() => 0); let mod = 0, f1 = 0, f2 = 0, g = 0, k = 0, hold = 0, left = 0;
  for (let i = 0; i < n; i++) {
    const t = i / rate, u = Math.min(1, t / glide), env = t < a ? t / a : t < a + h ? 1 : Math.exp((-(l.curve ?? 4) * (t - a - h)) / d) * (1 - (t - a - h) / d); let v = 0;
    if (l.wave === "noise") { if (l.grain) { if (left-- <= 0) { left = rate / l.grain; hold = random() * 2 - 1; } v = hold; } else v = random() * 2 - 1; }      // grain: rough noise of old consoles
    else {
      let f = l.from * ((l.to ?? l.from) / l.from) ** u; if (l.steps) f *= step(l.steps[Math.min(l.steps.length - 1, Math.floor(t / (l.each ?? 0.07)))]); if (l.vibrato) f *= step(Math.sin(TAU * l.vibrato[0] * t) * l.vibrato[1]);
      if (l.fm) { mod = (mod + (f * l.fm[0]) / rate) % 1; f *= 1 + Math.sin(TAU * mod) * l.fm[1] * env; }
      for (let j = 0; j < tones.length; j++) { const [r, s, long] = tones[j], dp = Math.abs(f * r) / rate; if (dp > 0.45) continue; const p = (phase[j] = (phase[j] + dp) % 1); v += s * (l.struck ? Math.exp((-6 * t) / (d * long)) : 1) * (l.wave === "square" ? (p < 0.5 ? 1 : -1) + blep(p, dp) - blep((p + 0.5) % 1, dp) : l.wave === "saw" ? 2 * p - 1 - blep(p, dp) : l.wave === "triangle" ? 1 - 4 * Math.abs(p - 0.5) : Math.sin(TAU * p)); }
    }
    if (l.pass) { const [type, x, y = x, q = 0.8] = l.pass; if (i % 16 === 0) { g = Math.tan((Math.PI * Math.min(0.45 * rate, x * (y / x) ** u)) / rate); k = 1 / q; } const hp = (v - (g + k) * f1 - f2) / (1 + g * (g + k)), bp = g * hp + f1, lp = g * bp + f2; f1 = g * hp + bp; f2 = g * bp + lp; v = type === "low" ? lp : type === "high" ? hp : bp * k; }
    if (l.drive) v = Math.tanh(v * l.drive); out[from + i] += v * env * (l.level ?? 1);
  }
}
export function make(recipe, { rate = 44100, seed = 1 } = {}) {
  if (!recipe.layers?.length || recipe.layers.some((l) => l.wave !== "noise" && !(l.from > 0))) throw Error("recipe without layers, or a layer without `from`");
  const random = seeded(seed), e = recipe.echo, tail = e ? e.after * (e.times ?? 3) : 0, end = Math.max(...recipe.layers.map((l) => (l.at ?? 0) + lengthOf(l))), x = new Float32Array(Math.ceil((end + tail) * rate) + 1);
  for (const l of recipe.layers) layer(x, l, rate, random);
  if (e) { const dry = x.slice(), by = Math.floor(e.after * rate); for (let n = 1; n <= (e.times ?? 3); n++) for (let i = by * n; i < x.length; i++) x[i] += dry[i - by * n] * e.level ** n; }
  let b = 0, last = 0, top = 0; const r = Math.exp((-TAU * 25) / rate); for (let i = 0; i < x.length; i++) { b = r * (b + x[i] - last); last = x[i]; x[i] = b; }      // nothing below 25 Hz: no loudspeaker plays it
  const f = Math.min(x.length, Math.round(rate * 0.004)); for (let i = 0; i < f; i++) x[x.length - 1 - i] *= i / f; for (const v of x) top = Math.max(top, Math.abs(v)); if (top) for (let i = 0; i < x.length; i++) x[i] *= 0.8 / top; return x;
}
export function turn(recipe, { pitch = 0, length = 1, bright = 1 } = {}) {                 // pitch in semitones: "deeper", "shorter", "duller" as numbers
  const p = step(pitch), r = structuredClone(recipe); for (const l of r.layers) { for (const k of ["from", "to", "grain"]) if (l[k]) l[k] *= p; for (const k of ["at", "attack", "hold", "decay", "glide", "each"]) if (l[k]) l[k] *= length; l.decay ??= 0.15 * length; if (l.pass) { l.pass[1] *= p * bright; if (l.pass[2]) l.pass[2] *= p * bright; } else if (bright < 1) l.pass = ["low", 9000 * p * bright]; } if (r.echo) r.echo.after *= length; return r;
}
export function takes(recipe, n = 3, o = {}) { const w = recipe.vary ?? 0.4; return Array.from({ length: w ? n : 1 }, (_, i) => { const r = seeded(i * 97 + 5), k = i ? r() * 2 - 1 : 0; return make(turn(recipe, { pitch: k * w, length: 1 + k * 0.12 * Math.min(1, w) }), { ...o, seed: i + 1 }); }); }      // the same thing happening again, not a copy. With vary: 0 one is enough
export function toBuffer(ctx, x, rate = 44100) { const b = ctx.createBuffer(1, x.length, rate); b.copyToChannel(x, 0); return b; }
export function toWav(x, rate = 44100) {                                                  // Uint8Array, 16 bit, one channel
  const d = new DataView(new ArrayBuffer(44 + x.length * 2)), s = (o, t) => [...t].forEach((c, i) => d.setUint8(o + i, c.charCodeAt(0))); s(0, "RIFF"); d.setUint32(4, 36 + x.length * 2, true); s(8, "WAVEfmt "); [[16, 16, 4], [20, 1, 2], [22, 1, 2], [24, rate, 4], [28, rate * 2, 4], [32, 2, 2], [34, 16, 2], [40, x.length * 2, 4]].forEach(([o, v, b]) => (b === 4 ? d.setUint32(o, v, true) : d.setUint16(o, v, true))); s(36, "data"); x.forEach((v, i) => d.setInt16(44 + i * 2, Math.max(-1, Math.min(1, v)) * 32767, true)); return new Uint8Array(d.buffer);
}
```

| In a layer | Meaning |
|---|---|
| `wave` | `sine` soft, `triangle` flute-like, `square` old console, `saw` sharp, `noise` |
| `from`, `to`, `glide` | pitch in Hz at the start, at the end, and how many seconds the way takes |
| `steps`, `each` | little melody: semitones above `from`, seconds per note |
| `at`, `attack`, `hold`, `decay`, `curve` | when it begins, swells, stays, dies away; a larger `curve` dies faster at first |
| `pass` | `["low", 6000, 150]` lets through what lies below, moving from the first number to the second; also `"high"` and `"band"`. A fourth number narrows it |
| `struck` | `"wood"`, `"metal"`, `"glass"`: the tones that such a thing has inside |
| `fm`, `vibrato`, `grain`, `drive` | bells and robots (`[ratio, amount]`), trembling (`[Hz, semitones]`), rough console noise (Hz), dirt (1 to 4) |

`role` is the same as in `web-game-sounds`. `vary` is how many semitones repeats may differ: 1 for steps, 0 for signals and melodies.

## Step 3: recipes

```js
// recipes.js: starting points. Times in seconds, pitches in Hz. says: what the player should hear in it. goes: up, down or level, checked in step 4.
export const RECIPES = {
  coin: { role: "often", goes: "up", says: "got one", layers: [{ wave: "square", from: 990, steps: [0, 5], each: 0.06, decay: 0.28, pass: ["low", 5000] }] },
  jump: { role: "often", goes: "up", says: "off the ground", layers: [{ wave: "triangle", from: 220, to: 620, decay: 0.2 }, { wave: "noise", decay: 0.05, level: 0.25, pass: ["high", 2500] }] },
  land: { role: "often", goes: "down", says: "back on it", layers: [{ wave: "sine", from: 190, to: 80, decay: 0.12 }, { wave: "noise", decay: 0.08, level: 0.7, pass: ["low", 1400, 500] }] },
  step: { role: "often", vary: 1.5, says: "walking", layers: [{ wave: "noise", decay: 0.06, pass: ["band", 900, 500, 1] }, { wave: "sine", from: 140, to: 90, decay: 0.05, level: 0.4 }] },
  shot: { role: "often", goes: "down", says: "my weapon", layers: [{ wave: "saw", from: 1300, to: 180, decay: 0.16, pass: ["low", 6000, 1200] }, { wave: "noise", decay: 0.05, level: 0.6, pass: ["high", 1800] }] },
  hit: { role: "normal", goes: "down", says: "I hit something", layers: [{ wave: "noise", decay: 0.09, pass: ["low", 5000, 700], drive: 2 }, { wave: "square", from: 260, to: 90, decay: 0.12, level: 0.6 }] },
  hurt: { role: "big", vary: 0, goes: "down", says: "I was hit", layers: [{ wave: "saw", from: 520, to: 130, hold: 0.08, decay: 0.3, vibrato: [28, 1.5], pass: ["low", 3000], drive: 1.5 }, { wave: "noise", decay: 0.1, level: 0.5, pass: ["band", 1200] }] },
  boom: { role: "big", goes: "down", says: "gone for good", layers: [{ wave: "noise", decay: 1.3, curve: 4, glide: 0.5, pass: ["low", 6000, 150], drive: 1.6 }, { wave: "sine", from: 120, to: 38, decay: 1, level: 0.9 }, { wave: "noise", decay: 0.03, level: 0.8, pass: ["high", 1500] }] },
  power: { role: "normal", vary: 0, goes: "up", says: "stronger now", layers: [{ wave: "square", from: 262, steps: [0, 4, 7, 12, 16, 19], each: 0.06, hold: 0.3, decay: 0.3, pass: ["low", 1800, 5000] }] },
  click: { role: "often", vary: 0, says: "button", layers: [{ wave: "sine", from: 1100, to: 700, decay: 0.045 }] },
  no: { role: "normal", vary: 0, goes: "down", says: "not possible", layers: [{ wave: "square", from: 200, steps: [0, -4], each: 0.11, hold: 0.16, decay: 0.08, pass: ["low", 1600] }] },
  wood: { role: "normal", vary: 1, says: "a box, a door", layers: [{ wave: "sine", struck: "wood", from: 230, decay: 0.3 }, { wave: "noise", decay: 0.02, level: 0.5, pass: ["low", 3000] }] },
  clang: { role: "normal", vary: 0.6, says: "a sword, armour", layers: [{ wave: "sine", struck: "metal", from: 610, decay: 0.9 }, { wave: "noise", decay: 0.02, level: 0.5, pass: ["high", 3000] }] },
  glass: { role: "normal", vary: 0.6, says: "broken", layers: [{ wave: "sine", struck: "glass", from: 1700, decay: 0.35 }, { wave: "sine", struck: "glass", from: 2300, at: 0.05, decay: 0.25, level: 0.7 }, { wave: "sine", struck: "glass", from: 2900, at: 0.11, decay: 0.2, level: 0.5 }, { wave: "noise", decay: 0.12, level: 0.5, pass: ["high", 4000] }] },
  swing: { role: "often", vary: 1, says: "through the air", layers: [{ wave: "noise", attack: 0.07, decay: 0.14, pass: ["band", 500, 2200, 1.5] }] },
  alarm: { role: "big", vary: 0, says: "do something now", layers: [{ wave: "square", from: 740, steps: [0, 6, 0, 6, 0, 6], each: 0.11, hold: 0.58, decay: 0.08, pass: ["low", 4000] }] },
  won: { role: "big", vary: 0, goes: "up", says: "level done", layers: [{ wave: "triangle", from: 523, decay: 0.35 }, { wave: "triangle", from: 659, at: 0.12, decay: 0.35 }, { wave: "triangle", from: 784, at: 0.24, decay: 0.35 }, { wave: "square", from: 1047, at: 0.36, hold: 0.15, decay: 0.6, level: 0.5, pass: ["low", 4000] }], echo: { after: 0.16, level: 0.3, times: 2 } },
  lost: { role: "big", vary: 0, goes: "down", says: "over", layers: [{ wave: "triangle", from: 392, hold: 0.1, decay: 0.3 }, { wave: "triangle", from: 330, at: 0.25, hold: 0.1, decay: 0.3 }, { wave: "triangle", from: 247, to: 220, at: 0.5, hold: 0.2, decay: 0.8, vibrato: [5, 0.3] }] },
};
```

Take the nearest one and change it. "A heavy wooden door": `wood` with `from: 110`, `decay: 0.5`, plus noise through `["low", 700, 200]` for the creak of the frame, plus a second, softer knock at `at: 0.09`.

All recipes of one game should be related: keep to two or three waves, and let `power`, `won` and `coin` use notes of the same scale.

## Step 4: what numbers can tell

```js
// judge.js: what can be known about a sound without ears.
import { make, takes, seeded } from "./make.js";
const N = 2048, BANDS = 22, LOW = 80, HIGH = 12000, db = (v) => 10 * Math.log10(v + 1e-12);
function strengths(re) {                                                                  // Fourier transform, returns the energy of every frequency
  const im = new Float64Array(N); for (let i = 1, j = 0; i < N; i++) { let b = N >> 1; for (; j & b; b >>= 1) j ^= b; j ^= b; if (i < j) [re[i], re[j]] = [re[j], re[i]]; }
  for (let s = 2; s <= N; s *= 2) for (let k = 0; k < s / 2; k++) { const a = (-2 * Math.PI * k) / s, c = Math.cos(a), d = Math.sin(a); for (let i = k; i < N; i += s) { const j = i + s / 2, x = re[j] * c - im[j] * d, y = re[j] * d + im[j] * c; re[j] = re[i] - x; im[j] = im[i] - y; re[i] += x; im[i] += y; } }
  return re.subarray(0, N / 2).map((v, i) => v * v + im[i] * im[i]);
}
export function picture(x, rate = 44100, every = 0.04, most = 25) {                       // energy per moment and pitch range, in dB below the loudest spot, floor -45
  let a = 0; while (a < x.length && Math.abs(x[a]) < 0.01) a++; const rows = [], hz = rate / N;
  for (let m = 0; m < most; m++) { const at = a + Math.floor(m * every * rate), re = new Float64Array(N); if (at >= x.length) break; for (let i = 0; i < N; i++) re[i] = (x[at + i] ?? 0) * (0.5 - 0.5 * Math.cos((2 * Math.PI * (i + N * 0.3)) / (N * 1.3))); const p = strengths(re), row = new Array(BANDS).fill(0); let top = 0, best = 0; for (let i = 2; i < N / 2; i++) { const f = i * hz, b = Math.floor((Math.log(f / LOW) / Math.log(HIGH / LOW)) * BANDS); if (b < 0 || b >= BANDS) continue; row[b] += p[i]; if (p[i] > top) { top = p[i]; best = f; } } rows.push({ row, sum: row.reduce((s, v) => s + v, 0), best, top }); }
  const max = Math.max(...rows.flatMap((r) => r.row)); return rows.map((r) => ({ ...r, row: r.row.map((v) => Math.max(-45, db(v / max))) }));
}
export function describe(x, rate = 44100) {
  const p = picture(x, rate), loud = Math.max(...p.map((r) => r.sum)), heard = p.filter((r) => r.sum > loud * 0.003), cent = (r) => { let s = 0, w = 0; r.row.forEach((v, b) => { const e = 10 ** (v / 10); s += e * b; w += e; }); return s / w; };
  const half = Math.max(1, heard.length >> 1), mid = (l, f) => { const s = l.map(f).sort((a, b) => a - b); return s[s.length >> 1]; }, one = heard.length > 1 ? cent(heard.at(-1)) - cent(heard[0]) : 0, clear = mid(heard, (r) => r.top / r.sum) > 0.12, tone = clear && heard.length > 1 ? 12 * Math.log2(mid(heard.slice(-half), (r) => r.best) / mid(heard.slice(0, half), (r) => r.best)) : 0; let end = x.length; while (end && Math.abs(x[end - 1]) < 0.008) end--;
  let low = 0, sum = 0, s = 0; const k = 1 - Math.exp((-2 * Math.PI * 500) / rate); for (const v of x) { s += k * (v - s); low += (v - s) ** 2; sum += v * v; }
  return { seconds: +(end / rate).toFixed(3), hz: Math.round(LOW * (HIGH / LOW) ** ((mid(heard, cent) + 0.5) / BANDS)), goes: Math.abs(tone) >= 2 ? (tone > 0 ? "up" : "down") : Math.abs(one) > 1.5 ? (one > 0 ? "up" : "down") : "level", phone: +(db(low) - db(sum)).toFixed(1), starts: Math.abs(x[0]), ends: Math.abs(x.at(-1)) };
}
export function apart(p, q) { let sum = 0, n = 0; for (let m = 0; m < Math.max(p.length, q.length); m++) for (let b = 0; b < BANDS; b++) { const u = p[m]?.row[b] ?? -45, v = q[m]?.row[b] ?? -45; if (u > -30 || v > -30) { sum += Math.abs(u - v); n++; } } return sum / n; }      // 0: the same. Takes of one sound: mostly below 6
const LONGEST = { often: 0.35, normal: 1, big: 2 };
export function judge(recipes, { rate = 44100, near = 9 } = {}) {
  const all = Object.entries(recipes).map(([name, r]) => { const x = make(r, { rate }); return { name, r, x, d: describe(x, rate), p: picture(x, rate) }; }), problems = [];
  for (const { name, r, d } of all) { const say = (t) => problems.push(`${name}: ${t}`); if (r.goes && r.goes !== d.goes) say(`should go ${r.goes}, goes ${d.goes}`); if (d.seconds > LONGEST[r.role ?? "normal"]) say(`${d.seconds} s is long for a sound of the role "${r.role ?? "normal"}"`); if (d.phone < -12) say("nearly gone on a phone, add something above 500 Hz"); if (d.starts > 0.05 || d.ends > 0.01) say("clicks at the start or the end"); }
  const pairs = all.flatMap((a, i) => all.slice(i + 1).map((b) => ({ a: a.name, b: b.name, apart: +apart(a.p, b.p).toFixed(1) }))).sort((a, b) => a.apart - b.apart); for (const p of pairs) if (p.apart < near) problems.push(`${p.a} and ${p.b} are hard to tell apart (${p.apart})`);
  return { problems, table: all.map(({ name, r, d }) => ({ name, says: r.says, ...d })), pairs };
}
```

- **Too much alike** is the most useful finding: with `near: 9` the takes of one sound are never reported against each other, but a coin and the same coin one semitone higher are. The 18 recipes lie at least 9.5 apart. A game with 8 sounds should aim for 12.
- Alike in different ways of use is fine (`step` and `land`). Alike for "I hit" and "I was hit" is not.
- "Goes the wrong way" also catches typing errors in `steps` and `to`.

**From remarks to numbers**, with `turn(recipe, { pitch, length, bright })`:

| Somebody says | Do |
|---|---|
| too sharp, hurts | `bright: 0.5`, or `square` to `triangle` |
| dull, muffled | `bright: 1.6`, or add a crack |
| deeper, bigger | `pitch: -5, length: 1.3` |
| no punch | crack louder, `attack: 0.001`, a sine falling from 150 to 45 Hz below it |
| a cheap beep | second layer, `to` instead of an even tone, a moving `pass` |
| gets on my nerves | shorter, softer, `vary` up; look at how often it plays (`web-game-sounds`) |

One change at a time, and play old and new directly after each other.

## Step 5: ears

```js
// page.js: a page for ears. listenPage(document.body, RECIPES, new AudioContext())
import { make, takes, turn, toBuffer } from "./make.js";
const LOUD = { often: 0.25, normal: 0.45, big: 0.8 }, el = (tag, o = {}, ...kids) => { const e = Object.assign(document.createElement(tag), o); e.append(...kids); return e; };
export function listenPage(box, recipes, ctx) {
  const now = {}, set = {}, answers = [], play = (x, r, wait = 0) => { const s = ctx.createBufferSource(), g = ctx.createGain(); s.buffer = toBuffer(ctx, x); g.gain.value = LOUD[r.role ?? "normal"]; s.connect(g).connect(ctx.destination); s.start(ctx.currentTime + 0.02 + wait); }, out = el("textarea", { readOnly: true, rows: 6, cols: 60 });
  const show = () => { out.value = JSON.stringify(now, null, 1); };
  for (const [name, r] of Object.entries(recipes)) {
    set[name] = { pitch: 0, length: 1, bright: 1 }; now[name] = r; const once = () => { ctx.resume(); play(make(now[name]), r); }, slider = (k, min, max, by) => { const i = el("input", { type: "range", min, max, step: by, value: set[name][k] }); i.addEventListener("change", () => { set[name][k] = Number(i.value); now[name] = turn(r, set[name]); show(); once(); }); return el("label", {}, ` ${k} `, i); };
    const b = el("button", { textContent: `${name}: ${r.says ?? ""}` }), ten = el("button", { textContent: "10 times" }); b.addEventListener("click", once); ten.addEventListener("click", () => { ctx.resume(); const t = takes(now[name]); for (let i = 0; i < 10; i++) play(t[i % 3], r, i * 0.25); }); box.append(el("p", {}, b, " ", ten, slider("pitch", -12, 12, 1), slider("length", 0.5, 2, 0.1), slider("bright", 0.3, 2, 0.1)));
  }
  const quiz = el("p"), result = el("p"), ask = el("button", { textContent: "What was that?" }), names = Object.keys(recipes);
  ask.addEventListener("click", () => {                                                   // for somebody who has not seen the names
    ctx.resume(); const name = names[Math.floor(Math.random() * names.length)], others = names.filter((n) => n !== name).sort(() => Math.random() - 0.5).slice(0, 3), sound = make(now[name]); play(sound, recipes[name]); quiz.replaceChildren(); const again = el("button", { textContent: "once more" }); again.addEventListener("click", () => play(sound, recipes[name])); quiz.append(again);
    for (const n of [name, ...others].sort(() => Math.random() - 0.5)) { const b = el("button", { textContent: recipes[n].says ?? n }); b.addEventListener("click", () => { answers.push([name, n]); quiz.replaceChildren(); const wrong = answers.filter(([a, c]) => a !== c); result.textContent = `${answers.length - wrong.length} of ${answers.length} right. ${wrong.map(([a, c]) => `${a} taken for ${c}`).join(", ")}`; }); quiz.append(" ", b); }
  });
  show(); box.append(ask, quiz, result, out); return { now, answers };
}
```

First a person moves the sliders. The text field below then holds the changed recipes: copy it back into `recipes.js`. Then **somebody else**, who has not seen the page, presses "What was that?" twenty times. Sounds
that are often mistaken for one another get changed, however good each of them is.

## Step 6: into the game

```js
import { takes, toBuffer } from "./make.js"; import { RECIPES } from "./recipes.js"; import { createSounds } from "./sounds.js";      // sounds.js and levels.js: web-game-sounds
const defs = {};
for (const [name, r] of Object.entries(RECIPES)) { defs[name] = { role: r.role, vary: 0, buffers: takes(r).map((x) => toBuffer(ctx, x)) }; await new Promise((go) => setTimeout(go)); }      // a breath after each, so that the title screen keeps moving
const sounds = createSounds(ctx, defs); sounds.play("coin");
```

- `vary: 0` here, because `takes` already differ. Loudness is set by `createSounds` from `role`.
- Without that skill: `const s = ctx.createBufferSource(); s.buffer = buffers[i]; s.connect(volume); s.start();`, with the volume at 0.2 to 0.3.
- Make them once at the start, never while playing. The 40 sounds from these 18 recipes took 0.2 seconds on a computer; a phone needs several times as long.
- **As files** for an engine: `new Blob([toWav(make(recipe))])`. In Node: `fs.writeFileSync("coin.wav", toWav(make(recipe)))`.

## Verification

1. `judge(recipes).problems` is empty, or each one is wanted and explained.
2. The same recipe gives the same numbers twice, and every sound begins and ends at zero.
3. **Takes:** three of each sound whose `vary` is above 0, all different, still the same thing.
4. **In the game:** every sound comes at its event, once. The busiest second as in `web-game-sounds`.
5. **Muted:** everything a sound says can also be seen.
6. **People:** two persons, one with the sliders, one with the guessing game: at least 16 of 20 right. On a phone speaker and on headphones. NOT CHECKED if nobody listened. Do not write that a sound is good, write what was measured.

## Output format

```markdown
# Sounds: <game>
| Name | Says | Seconds | Goes | Nearest other sound |
|---|---|---|---|---|
Remarks and changes: <who said what, what was turned>
Guessing game: <right of asked, mistaken pairs> or NOT CHECKED
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Nothing sounds before the first tap: create the `AudioContext` early, call `resume()` in the start button.
- Sounds made this way are your own. Do not rebuild the known sounds of other games.
