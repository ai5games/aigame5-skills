---
name: web-game-ambience
description: Gives the places of a browser game their own background sound, such as rain, wind, sea, a fire, a cave, night with crickets or a room with a humming machine, made with plain Web Audio, no engine and no sound files. Covers which sounds a place needs, layers that never repeat audibly, single sounds now and then (birds, drops, crackling, thunder), smooth changes when the player walks from one place to another, weather that gets stronger, the muffled sound indoors, own recordings as a layer, how loud all this may be next to effects and music, and tests that measure clicks, gaps and loudness without ears. Use for "add rain sounds", "make the forest feel alive", "it is too quiet", "background noise for the cave", "the ambient loop is annoying" or "the sound jumps when I enter the house". Not for music (`web-game-music`) or effects of what the player does (`web-game-sounds`).
---

# Web game ambience

Silence sounds like a fault, and one looped recording of a forest sounds like one looped recording after a minute: the same bird, every
twenty seconds. A place comes alive from a quiet bed that keeps moving, and from single sounds that come when nobody expects them.

## When to use

- Walking, exploring, building, fishing, horror, calm puzzles: games in which the player stays in one place for minutes.
- An existing background loop that annoys, clicks at its end or jumps when the place changes.

**Not a good fit:** rounds of under a minute, very fast games (effects fill everything), a place that is meant to be silent. Silence before a fright is ambience too.

## Step 1: list the places

| Place | Bed (always there) | Now and then | Never |
|---|---|---|---|
| Forest | light wind | bird, every 4 to 12 seconds | sea |
| Cave | low rumble, very quiet | drop with echo | wind, birds |

At most two or three layers in a bed and two kinds of single sounds. More of them turn into noise. What belongs to something visible (a waterfall, a radio)
gets louder as one comes closer: `web-game-sounds`, step 6.

## Step 2: noise without a seam

Rain, wind, sea and fire are all noise that goes through a filter. One buffer of each colour is enough for the whole game.

```js
// noise.js
export function noise(ctx, colour = "white", { seconds = 7, random = Math.random } = {}) {
  const n = Math.floor(ctx.sampleRate * seconds), fade = Math.floor(ctx.sampleRate / 2), raw = new Float32Array(n + fade); let a = 0, b = 0, c = 0;
  for (let i = 0; i < raw.length; i++) { const w = random() * 2 - 1; if (colour === "white") raw[i] = w; else if (colour === "brown") raw[i] = a = a * 0.996 + w * 0.06; else { a = 0.99765 * a + w * 0.099; b = 0.963 * b + w * 0.2965; c = 0.57 * c + w * 1.0527; raw[i] = a + b + c + w * 0.1848; } }      // the last case is pink
  const buffer = ctx.createBuffer(1, n, ctx.sampleRate), d = buffer.getChannelData(0); let sum = 0;
  for (let i = 0; i < n; i++) { const k = (i / fade) * Math.PI / 2; d[i] = i < fade ? raw[i] * Math.sin(k) + raw[n + i] * Math.cos(k) : raw[i]; sum += d[i] * d[i]; }      // the end goes over into the beginning
  const g = 0.1 / Math.sqrt(sum / n); for (let i = 0; i < n; i++) d[i] *= g; return buffer;      // all colours equally strong
}
```

## Step 3: beds

```js
// beds.js: pass = [filter type, lowest and highest Hz]. The filter and the loudness wander between their limits, a new aim every `move` seconds.
export const BEDS = {
  rain: [{ colour: "white", pass: ["highpass", 900, 1300], level: [0.8, 1], move: 4, gain: 0.32 }, { colour: "pink", pass: ["lowpass", 500, 700], level: [0.7, 1], move: 5, gain: 0.25 }],
  wind: [{ colour: "pink", pass: ["bandpass", 220, 750], q: 1.2, level: [0.25, 1], move: 2.5, gain: 1.6 }, { colour: "pink", pass: ["bandpass", 700, 1500], q: 5, level: [0, 0.5], move: 3, gain: 1.2 }],
  sea: [{ colour: "pink", pass: ["lowpass", 350, 1800], level: [0.15, 1], swell: 9, gain: 0.9 }, { colour: "brown", pass: ["lowpass", 160, 200], level: [0.6, 1], move: 6, gain: 0.4 }],
  fire: [{ colour: "brown", pass: ["lowpass", 180, 420], level: [0.5, 1], move: 0.4, gain: 0.8 }, { colour: "pink", pass: ["bandpass", 500, 1100], q: 0.8, level: [0.2, 1], move: 0.3, gain: 0.65 }],
  cave: [{ colour: "brown", pass: ["lowpass", 90, 160], level: [0.6, 1], move: 6, gain: 0.65 }, { colour: "pink", pass: ["bandpass", 380, 620], q: 2.5, level: [0.4, 1], move: 5, gain: 1.05 }],
  room: [{ hum: 60, level: [0.8, 1], move: 5, gain: 0.05 }, { colour: "brown", pass: ["lowpass", 300, 340], level: [0.9, 1], move: 5, gain: 0.4 }, { colour: "pink", pass: ["bandpass", 700, 900], q: 1, level: [0.8, 1], move: 6, gain: 0.35 }],
};
export function startBed(ctx, parts, out, { noises, random = Math.random }) {
  const gain = ctx.createGain(); gain.gain.value = 0; gain.connect(out); const all = parts.map((p) => {
    const g = ctx.createGain(), nodes = [], mid = (p.level[0] + p.level[1]) / 2; let last;
    if (p.hum) { last = ctx.createGain(); [1, 2, 3].forEach((k) => { const o = ctx.createOscillator(), v = ctx.createGain(); o.frequency.value = p.hum * k + (k - 1) * 0.3; v.gain.value = 1 / k; o.connect(v).connect(last); o.start(); nodes.push(o); }); }
    else { const s = ctx.createBufferSource(); s.buffer = p.buffer ?? noises[p.colour]; s.loop = true; s.start(0, random() * s.buffer.duration); nodes.push(s); last = s; }      // each starts somewhere else
    let filter = null; if (p.pass) { filter = ctx.createBiquadFilter(); filter.type = p.pass[0]; filter.Q.value = p.q ?? 0.5; filter.frequency.value = Math.sqrt(p.pass[1] * p.pass[2]); last = last.connect(filter); } last.connect(g).connect(gain); g.gain.value = mid * p.gain; return { p, g, filter, nodes, next: 0, up: random() < 0.5 };
  });
  return { gain,
    tick(now) { for (const x of all) if (now >= x.next) { const { p } = x, time = (p.swell ? p.swell / 2 : p.move) * (0.7 + 0.6 * random()); x.up = !x.up; const k = p.swell ? (x.up ? 0.8 + 0.2 * random() : 0.2 * random()) : random(); x.next = now + time; x.g.gain.setTargetAtTime((p.level[0] + (p.level[1] - p.level[0]) * k) * p.gain, now, time / 3); x.filter?.frequency.setTargetAtTime(p.pass[1] * (p.pass[2] / p.pass[1]) ** k, now, time / 3); } },
    stop(when) { for (const x of all) for (const n of x.nodes) n.stop(when); all[0].nodes[0].onended = () => gain.disconnect(); } };
}
```

The speaker of a phone plays almost nothing below 400 Hz. That is why cave, fire and room have a second, higher part: with the rumble alone they would be silent there.

**Own recording as a bed:** `{ buffer, level: [0.8, 1], move: 5, gain: 1 }`. At least 30 seconds, without a striking single sound in it, and with its end blended into its beginning as in step 2.

## Step 4: now and then

```js
// singles.js: each one makes a short sound at time t into out. Never twice the same.
const tone = (ctx, out, t, f0, f1, long, loud, type = "sine") => { const o = ctx.createOscillator(), g = ctx.createGain(); o.type = type; o.frequency.setValueAtTime(f0, t); o.frequency.exponentialRampToValueAtTime(f1, t + long); g.gain.setValueAtTime(0, t); g.gain.linearRampToValueAtTime(loud, t + Math.min(0.01, long / 4)); g.gain.exponentialRampToValueAtTime(0.0001, t + long); g.gain.linearRampToValueAtTime(0, t + long + 0.01); o.connect(g).connect(out); o.start(t); o.stop(t + long + 0.02); return t + long + 0.02; };
const burst = (ctx, out, t, buffer, type, f, long, loud, attack = 0.002) => { const s = ctx.createBufferSource(), b = ctx.createBiquadFilter(), g = ctx.createGain(); s.buffer = buffer; s.loop = true; b.type = type; b.frequency.value = f; g.gain.setValueAtTime(0, t); g.gain.linearRampToValueAtTime(loud, t + attack); g.gain.exponentialRampToValueAtTime(0.0001, t + long); g.gain.linearRampToValueAtTime(0, t + long + 0.01); s.connect(b).connect(g).connect(out); s.start(t, (f * 7.3) % 5); s.stop(t + long + 0.02); return t + long + 0.02; };
export const SINGLES = {
  bird(ctx, out, t, r) { const f = 2200 + 2200 * r(), n = 2 + Math.floor(4 * r()); for (let i = 0; i < n; i++) t = tone(ctx, out, t + 0.04 + 0.08 * r(), f * (0.9 + 0.3 * r()), f * (0.8 + 0.6 * r()), 0.06 + 0.1 * r(), 0.25); return t; },
  cricket(ctx, out, t, r) { const f = 4000 + 500 * r(), n = 3 + Math.floor(3 * r()); for (let i = 0; i < n; i++) t = tone(ctx, out, t + 0.012, f, f * 0.99, 0.03, 0.14); return t; },
  drop(ctx, out, t, r) { const f = 700 + 900 * r(); let end = t; [1, 0.4, 0.18, 0.08].forEach((k, i) => { end = tone(ctx, out, t + i * 0.23, f * 1.6, f, 0.09, 0.3 * k); }); return end; },      // with its echo
  crackle(ctx, out, t, r, noises) { const n = 1 + Math.floor(5 * r()); let end = t; for (let i = 0; i < n; i++) end = burst(ctx, out, t + 0.25 * r(), noises.white, "bandpass", 1500 + 3500 * r(), 0.01 + 0.03 * r(), 0.5 + 1.2 * r()); return end + 0.3; },
  thunder(ctx, out, t, r, noises) { let end = burst(ctx, out, t, noises.brown, "lowpass", 160 + 120 * r(), 3.5 + 2 * r(), 2.2, 0.15); for (let i = 0; i < 3; i++) burst(ctx, out, t + 0.3 + 1.2 * r(), noises.brown, "lowpass", 200, 1.5, 1.2, 0.1); return end; },
};
```

## Step 5: places

```js
// ambience.js: a place = { beds: { wind: 0.5 }, singles: { bird: [4, 12, 0.6] } }. Numbers: how much (0 to 1), or shortest and longest pause and how much
import { noise } from "./noise.js"; import { BEDS, startBed } from "./beds.js"; import { SINGLES } from "./singles.js";
export function createAmbience(ctx, out, { volume = 0.2, beds = BEDS, singles = SINGLES, random = Math.random } = {}) {
  const noises = Object.fromEntries(["white", "pink", "brown"].map((c, i) => [c, noise(ctx, c, { seconds: 7 + i * 1.3, random })])), door = ctx.createBiquadFilter(), main = ctx.createGain(), live = new Map(); door.type = "lowpass"; door.frequency.value = 20000; main.gain.value = volume; door.connect(main).connect(out);
  let place = { beds: {}, singles: {} }, vol = volume, quiet = 1, wall = 0; const due = new Map(), soft = (param, v, s, now = ctx.currentTime) => param.setTargetAtTime(v, now, Math.max(0.005, s / 4)), loud = (s) => soft(main.gain, vol * quiet * (1 - 0.4 * wall), s);
  return {
    go(next, seconds = 3) {                                                              // call it as often as you like: only the differences count
      const now = ctx.currentTime, want = next.beds ?? {}; place = next;
      for (const [name, v] of Object.entries(want)) { if (!beds[name]) throw Error("no bed: " + name); let b = live.get(name); if (v > 0 && !b) { b = { ...startBed(ctx, beds[name], door, { noises, random }), v: 0, off: 0 }; live.set(name, b); } if (b && (b.v !== v || b.off)) { b.v = v; b.off = 0; soft(b.gain.gain, v, seconds, now); } }
      for (const [name, b] of live) if (!(want[name] > 0) && !b.off) { b.v = 0; b.off = now + seconds * 2.5; soft(b.gain.gain, 0, seconds, now); }
      for (const name of due.keys()) if (!next.singles?.[name]) due.delete(name);
    },
    tick() {                                                                             // every frame
      const now = ctx.currentTime; for (const [name, b] of live) { if (b.off && now > b.off) { b.stop(now); live.delete(name); } else b.tick(now); }
      for (const [name, [least, most, how]] of Object.entries(place.singles ?? {})) {
        if (!due.has(name)) due.set(name, now + most * random()); if (now < due.get(name)) continue; if (!singles[name]) throw Error("no single: " + name);
        const far = random(), g = ctx.createGain(), f = ctx.createBiquadFilter(), pan = ctx.createStereoPanner(); g.gain.value = how * (1 - 0.75 * far); f.type = "lowpass"; f.frequency.value = 12000 * 0.15 ** far; pan.pan.value = random() * 1.6 - 0.8; g.connect(f).connect(pan).connect(door);      // near or far, left or right
        const end = singles[name](ctx, g, now + 0.02, random, noises); due.set(name, end + least + (most - least) * random()); setTimeout(() => pan.disconnect(), (end - now + 1) * 1000);
      }
    },
    inside(amount, seconds = 0.6) { wall = amount; soft(door.frequency, 20000 * (450 / 20000) ** amount, seconds); loud(seconds); },      // 1: behind a closed door, 0.5: at the window
    setVolume(v) { vol = v; loud(0.1); }, hush(on, to = 0.3) { quiet = on ? to : 1; loud(0.5); },
    get beds() { return [...live.keys()]; }, noises,
  };
}
export function blend(list) {                                                                // [[forest, 0.7], [beach, 0.3]] gives one place
  const all = list.reduce((s, [, k]) => s + k, 0) || 1, beds = {}, singles = {}; for (const [p, k] of list) { const part = k / all; for (const [n, v] of Object.entries(p.beds ?? {})) beds[n] = (beds[n] ?? 0) + v * part; if (part > 0.15) for (const [n, [a, b, v]] of Object.entries(p.singles ?? {})) if (!singles[n] || v * part > singles[n][2]) singles[n] = [a, b, v * part]; }
  return { beds, singles };
}
```

## Step 6: put together

```js
const PLACES = {
  forest: { beds: { wind: 0.5 }, singles: { bird: [4, 12, 0.6] } }, night: { beds: { wind: 0.25 }, singles: { cricket: [0.4, 1.6, 0.5] } },
  beach: { beds: { sea: 0.8, wind: 0.2 } }, camp: { beds: { fire: 0.7, wind: 0.2 }, singles: { crackle: [0.15, 1.2, 0.5] } },
  cave: { beds: { cave: 0.7 }, singles: { drop: [2, 8, 0.6] } }, storm: { beds: { rain: 1, wind: 0.8 }, singles: { thunder: [12, 40, 0.9] } },
};
const air = createAmbience(ctx, ctx.destination, { volume: settings.ambience });               // ctx: the one that effects and music use
startButton.addEventListener("click", () => { ctx.resume(); air.go(PLACES.forest); });
// every frame:  air.tick();
// when walking:  air.go(blend([[PLACES.forest, 1 - nearSea], [PLACES.beach, nearSea]]), 1);
// into the house:  air.inside(1);     pause menu:  air.hush(true);
```

- **Weather that grows:** `go({ beds: { rain: strength, wind: 0.3 + strength / 2 } }, 2)` with `strength` from 0 to 1. Rain is seen first and heard at the same moment, thunder comes 1 to 3 seconds after its flash.
- Going on foot from place to place: 2 to 4 seconds. Through a door: under one second. A new level: fade out with the picture.
- Tab hidden: `ctx.suspend()`, and `resume()` when it comes back, together with music and effects.
- An own slider "Surroundings" in the settings, apart from music and effects. Some people hear badly in noise, others play only for the rain.
- Nothing that the player must know may be heard only here. A roar that warns is an effect and needs a sign on the screen too.

## Step 7: measure

```js
// listen.js: plays a place faster than real time and returns numbers. script = [[0, (a) => a.go(place)], [5, (a) => a.inside(1)]]
import { createAmbience } from "./ambience.js";
export async function listen(script, { seconds = 20, rate = 44100, phone = false, ...options } = {}) {
  const ctx = new OfflineAudioContext(2, seconds * rate, rate), shelf = ctx.createBiquadFilter(), high = ctx.createBiquadFilter(), both = ctx.createChannelMerger(2), out = ctx.createGain(); out.channelCount = 1; out.channelCountMode = "explicit";
  shelf.type = "highshelf"; shelf.frequency.value = 1500; shelf.gain.value = 4; high.type = "highpass"; high.frequency.value = phone ? 400 : 60; out.connect(both, 0, 0); out.connect(shelf).connect(high).connect(both, 0, 1); both.connect(ctx.destination);      // left: as it is, right: roughly as the ear weighs it
  const air = createAmbience(ctx, out, { volume: 1, ...options }), todo = [...script]; const step = () => { while (todo.length && todo[0][0] <= ctx.currentTime + 0.001) todo.shift()[1](air); air.tick(); };
  step(); for (let t = 0.1; t < seconds; t += 0.1) ctx.suspend(t).then(() => { step(); ctx.resume(); }); const buffer = await ctx.startRendering(), x = buffer.getChannelData(0), ear = buffer.getChannelData(1), db = (v) => +(20 * Math.log10(v + 1e-9)).toFixed(1), loud = [];
  for (let s = 0; s + 0.5 <= seconds; s += 0.5) { let sum = 0; for (let i = s * rate; i < (s + 0.5) * rate; i++) sum += ear[i | 0] ** 2; loud.push(db(Math.sqrt(sum / (rate / 2)))); }
  const sorted = [...loud].sort((a, b) => a - b); return { usual: sorted[sorted.length >> 1], quietest: sorted[0], loudest: sorted.at(-1), peak: db(x.reduce((m, v) => Math.max(m, Math.abs(v)), 0)), loud, buffer, air };
}
```

**How loud:** the bed belongs 12 to 20 dB below a usual effect and about 6 to 10 dB below the music. If you notice it without paying attention to it, it is too loud. If nobody notices when it is switched off, it is too quiet.

No number fits every game, because music and effects have levels of their own. So measure in the running game, with ambience, music and effects each going through a gain node of its own:

```js
// weigh.js: the usual loudness in dB of what passes a node, weighed like in listen.js
export async function weigh(node, ms = 4000) {
  const c = node.context, shelf = c.createBiquadFilter(), high = c.createBiquadFilter(), a = c.createAnalyser(), d = new Float32Array(8192), all = []; shelf.type = "highshelf"; shelf.frequency.value = 1500; shelf.gain.value = 4; high.type = "highpass"; high.frequency.value = 60; a.fftSize = 8192; node.connect(shelf); shelf.connect(high).connect(a);
  for (const end = performance.now() + ms; performance.now() < end; await new Promise((r) => setTimeout(r, 120))) { a.getFloatTimeDomainData(d); all.push(d.reduce((s, v) => s + v * v, 0) / d.length); }
  node.disconnect(shelf); all.sort((x, y) => x - y); return 10 * Math.log10(all[all.length >> 1] + 1e-12);
}
// volume that puts the ambience 8 dB below the music:  volume * 10 ** ((await weigh(musicOut) - 8 - await weigh(airOut)) / 20)
```

Do this in the place where the music is quietest and in the one where the ambience is loudest (storm, fire).

## Verification

1. **Every place** through `listen` for 60 seconds, once more with `phone: true` (at most 12 dB less, or it cannot be heard there): `peak` below -6, and with `weigh` in the running game the distance to effects and music as above.
2. **No gap** while changing: in the 10 seconds around `go`, no half second is more than 6 dB below the quieter of both places.
3. **No click:** noise hides clicks, so test with an even tone: `listen(script, { beds: { a: [{ hum: 50, level: [1, 1], move: 5, gain: 0.3 }], b: ... } })`. During a change, a door and the end of a bed no two neighbouring samples are further apart than while nothing changes.
4. **No pattern:** the bird does not come at equal intervals. Sort the pauses between at least 30 of them: the longest is at least twice the shortest.
5. **Does not grow:** 200 changes of place, wait until all have faded, `air.beds` holds only the present ones, and the game still runs smoothly.
6. **Hidden tab, pause menu, slider at 0:** silent, or quieter, and back again.
7. **Ears:** a person listens to each place for three minutes with closed eyes, on headphones and on a phone, and says where they are. NOT CHECKED if nobody did. Numbers cannot tell whether rain sounds like rain.

## Output format

```markdown
# Ambience: <game>
| Place | Beds | Now and then | Usual loudness | Peak |
|---|---|---|---|---|
Volume: <ambience, music, effects>. Changes: <from, to, seconds>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Nothing sounds before the first tap: the browser forbids it, inside the frame of the platform too.
- Everything here is made by code, so there is no licence to state. For own recordings name the source (`free-game-assets`).
