---
name: web-game-replay
description: Records rounds of a browser game and plays them again exactly, in plain JavaScript without an engine or a server. Covers storing only what was pressed so that a round of a minute fits into a short text for a link or message, watching with pause, slow motion, one step back and jumping to any place, racing against the ghost of the best round with "0.4 s ahead", replay codes from other people that are checked before they run, replays from older versions that are recognised instead of showing nonsense, and a check that finds what makes the same round go differently: random numbers, clocks, hidden variables, lost objects, with the step and the value at which it begins. Use for "add a replay", "race against my best run", "ghost car", "share how I did it", "my replay drifts off" or "make the game deterministic". Not for films with sound (`game-trailer`), several players at once over the network, saving the progress (`web-game-save`) or as the only protection against cheating (`game-security`).
---

# Web game replay

A replay is not a film. It is the start of the round and the list of what was pressed. The rules of the game then work out the same round again.
That makes it tiny, and it can be paused, slowed down and raced against. It has one condition: **the same start and the same inputs must always give the same round.** Most games break it in one or two places without anybody noticing. The check in step 5 finds them.

## When to use

- Watch a round again, share it, race against the best one, or reproduce a mistake that a player reported.
- An existing replay leaves the original after a while.

**Not a good fit:** games whose rules run inside a physics or 3D engine that does not promise the same result twice, and games with a server. There store positions instead of inputs: `ghost.js` also works with a list of points that you fill yourself (step 4).

## Step 1: what should it be able to do?

| Wish | Needs | Effort |
|---|---|---|
| Ghost of the own best round | Steps 2, 3, 4 | Small. The best start for racing and time trials |
| Watch the last round | Steps 2, 3 | Small |
| Share a round as text | Steps 2, 3, 6 | Small. Old codes stop working when the rules change |
| Rounds from players that show a mistake | Steps 2, 3 | Small, and worth it for you alone |
| Watching every old round for ever | Keep every old version of the rules | Large. Better not |

## Step 2: rules without picture, clock and keys

Everything that decides how a round goes stands in one file that knows nothing about the screen:

```js
// rules.js: the game without picture, sound and keys. Same start, same inputs, same game: on every computer, at every speed
export const RULES = 1;                                                                     // one more after every change that alters how a round goes, even a tiny one
export const KEY = { left: 1, right: 2, jump: 4 }, GOAL = 1200, WIDE = 300;
export function random(s) { s.r = (s.r + 0x6d2b79f5) | 0; let t = Math.imul(s.r ^ (s.r >>> 15), 1 | s.r); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; }      // dice that live inside the state
export function start(seed, level = 0) {                                                    // the whole state is plain data: numbers, texts, lists, objects. No functions, no classes, no DOM
  const s = { r: seed | 0, n: 0, x: WIDE / 2, y: 0, side: 0, speed: 1, air: 0, wind: 0, hits: 0, over: false, rocks: [] };
  for (let y = 80; y < GOAL - 40; y += 34 - level * 4) s.rocks.push({ x: 20 + random(s) * (WIDE - 40), y: y + random(s) * 12, w: 12 + random(s) * 16, hit: false }); return s;
}
export function step(s, input) {                                                            // one step of 1/60 s. Reads only s and input, changes only s
  if (s.over) return; s.n++; const want = (input.keys & KEY.right ? 1 : 0) - (input.keys & KEY.left ? 1 : 0);
  if (s.n % 90 === 0) s.wind = (random(s) - 0.5) * 0.8; s.side += (want * 2.6 + s.wind - s.side) * 0.14; s.x = Math.max(8, Math.min(WIDE - 8, s.x + s.side));
  if (input.keys & KEY.jump && !s.air && s.speed > 0.8) s.air = 34; if (s.air) s.air--; s.speed = Math.min(2.4, s.speed + (s.air ? 0 : 0.012)); s.y += s.speed;
  if (!s.air) for (const k of s.rocks) if (!k.hit && Math.abs(k.y - s.y) < 6 && Math.abs(k.x - s.x) < k.w / 2 + 6) { k.hit = true; s.speed = 0.4; s.hits++; }
  if (s.y >= GOAL) s.over = true;
}
export const progress = (s) => s.y;                                                         // only ever grows: for "0.4 s ahead"
export const GAME = { rules: RULES, levels: 1, start, step, progress, pick: (s) => [s.x, s.y, s.air] };
```

- **Fixed steps.** One `step` is always 1/60 of a second. The loop in step 6 does as many as time has passed.
- **Dice live in the state.** `Math.random()` cannot be repeated. For things that are only pretty (sparks, shaking) go on using it, outside of `step`.
- **The state is plain data.** Timers are numbers that count down, not `setTimeout`. Objects refer to each other by number, not directly.
- `RULES` goes up with every change that alters a round, also with a changed speed or size. Pictures, sounds and texts do not count.
- `sin`, `cos`, `atan2`, `pow` and `exp` may differ in the last digit from one browser to another, and after a minute that is another round. `+ - * /` and `Math.sqrt` are the same everywhere. For rules that need angles, use a table of numbers rounded once: `Math.round(Math.sin(a) * 4096) / 4096`.

## Step 3: tape and player

```js
// tape.js: what the player pressed, step by step. That is all a replay needs: the rules work out the rest again
const ABC = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_", MOST = 60 * 60 * 30;      // half an hour at 60 steps a second
export class TapeError extends Error { constructor(why, text) { super(text); this.why = why; } }                   // why: "damaged", "format", "long", "rules", "level"
export const same = (a, b) => !!a && a.keys === b.keys && a.x === b.x && a.y === b.y;
export const clean = (i) => ({ keys: i.keys | 0, x: Math.round(i.x ?? 0), y: Math.round(i.y ?? 0) });              // one bit per button, the pointer in whole units of the game. The game itself gets exactly this too
export function createTape({ rules, seed, level = 0 }) {
  const events = [], marks = []; let steps = 0, last = { keys: 0, x: 0, y: 0 };
  return {
    get steps() { return steps; },
    add(input) { if (!same(last, input)) events.push([steps, input.keys, input.x, input.y]); last = input; steps++; },      // only changes are kept
    mark(n) { marks.push(n & 0xffff); },                                                 // a fingerprint of the game from time to time: tells later whether a replay is still the same game
    done: (result = 0) => ({ rules, seed: seed >>> 0, level, steps, result: Math.round(result), events: events.slice(), marks: marks.slice() }),
  };
}
export function inputAt(tape, step) {                                                       // the input at any step, forwards or backwards
  let a = 0, b = tape.events.length; while (a < b) { const m = (a + b) >> 1; if (tape.events[m][0] <= step) a = m + 1; else b = m; }
  const e = tape.events[a - 1]; return e ? { keys: e[1], x: e[2], y: e[3] } : { keys: 0, x: 0, y: 0 };
}
const zig = (n) => (n < 0 ? -2 * n - 1 : 2 * n), zag = (n) => (n % 2 ? -(n + 1) / 2 : n / 2);
const sum = (b, n) => { let h = 0x811c9dc5; for (let i = 0; i < n; i++) h = Math.imul(h ^ b[i], 0x01000193); return (h ^ (h >>> 16)) & 0xffffff; };
export function encode(t) {                                                                 // a short text for a link, a message, a save
  const b = [1], put = (n) => { while (n > 127) { b.push((n % 128) | 128); n = Math.floor(n / 128); } b.push(n); };
  for (const n of [t.rules, t.seed, t.level, t.steps, zig(t.result), t.events.length]) put(n); let p = [0, 0, 0, 0];
  for (const e of t.events) { const c = (e[1] !== p[1]) | ((e[2] !== p[2]) << 1) | ((e[3] !== p[3]) << 2); put((e[0] - p[0]) * 8 + c); if (c & 1) put(e[1]); if (c & 2) put(zig(e[2] - p[2])); if (c & 4) put(zig(e[3] - p[3])); p = e; }
  put(t.marks.length); for (const m of t.marks) b.push(m & 255, m >> 8); const s = sum(b, b.length); b.push(s & 255, (s >> 8) & 255, s >> 16);
  let out = ""; for (let i = 0; i < b.length; i += 3) { const n = (b[i] << 16) | ((b[i + 1] ?? 0) << 8) | (b[i + 2] ?? 0), k = Math.min(4, b.length - i + 1); for (let j = 0; j < k; j++) out += ABC[(n >> (18 - 6 * j)) & 63]; } return out;
}
export function decode(text, { rules, levels = 1, most = MOST } = {}) {                                 // text can come from anybody: nothing in it is trusted
  const bad = () => new TapeError("damaged", "This replay code is damaged or not complete"), s = String(text).trim(); if (s.length < 8 || s.length > 400000 || s.length % 4 === 1) throw bad();
  const b = []; for (let i = 0; i < s.length; i += 4) { let n = 0; const k = Math.min(4, s.length - i); for (let j = 0; j < 4; j++) { const v = j < k ? ABC.indexOf(s[i + j]) : 0; if (v < 0) throw bad(); n = (n << 6) | v; } for (let j = 0; j < k - 1; j++) b.push((n >> (16 - 8 * j)) & 255); }
  if (b[0] !== 1) throw new TapeError("format", "This replay code is of a kind that this game does not know"); const end = b.length - 3; if (sum(b, end) !== (b[end] | (b[end + 1] << 8) | (b[end + 2] << 16))) throw bad();
  let at = 1; const get = () => { let n = 0, f = 1; for (let i = 0; i < 7; i++) { if (at >= end) throw bad(); const c = b[at++]; n += (c & 127) * f; if (c < 128) return n; f *= 128; } throw bad(); };
  const t = { rules: get(), seed: get() >>> 0, level: get(), steps: get(), result: zag(get()), events: [], marks: [] }, count = get();
  if (rules !== undefined && t.rules !== rules) throw new TapeError("rules", `This replay was made with version ${t.rules} of the rules, the game now has ${rules}`); if (t.steps > most) throw new TapeError("long", "This replay is too long"); if (t.level >= levels) throw new TapeError("level", "This replay belongs to a level that this game does not have"); if (count > t.steps) throw bad();
  let p = [0, 0, 0, 0]; for (let i = 0; i < count; i++) { const n = get(), c = n % 8, e = [p[0] + Math.floor(n / 8), p[1], p[2], p[3]]; if (c & 1) e[1] = get(); if (c & 2) e[2] += zag(get()); if (c & 4) e[3] += zag(get()); if (!c || e[0] >= t.steps || (i && e[0] <= p[0])) throw bad(); t.events.push(e); p = e; }
  const m = get(); if (at + m * 2 !== end) throw bad(); for (let i = 0; i < m; i++, at += 2) t.marks.push(b[at] | (b[at + 1] << 8)); return t;
}
```

```js
// player.js: plays a tape: faster, slower, paused, to any place
import { inputAt } from "./tape.js"; import { print } from "./print.js";
export const MARK = 600;                                                                    // a fingerprint every ten seconds
export function record(game, tape, state, input) { tape.add(input); game.step(state, input); if (tape.steps % MARK === 0) tape.mark(print(state)); }      // one step of a live game. input comes from clean()
export function finish(tape, state, result) { tape.mark(print(state)); return tape.done(result); }                                      // and one at the very end
export function createPlayer(game, tape, { every = 300 } = {}) {
  let state = game.start(tape.seed, tape.level), at = 0, rest = 0, wrong = null; const saved = [structuredClone(state)];      // a copy every five seconds, for jumping back
  const test = (i) => { if (wrong === null && tape.marks[i] !== undefined && tape.marks[i] !== (print(state) & 0xffff)) wrong = at; };
  const one = () => { game.step(state, inputAt(tape, at)); at++; if (at % every === 0 && saved.length === at / every) saved.push(structuredClone(state)); if (at % MARK === 0) test(at / MARK - 1); if (at === tape.steps) test(Math.floor(at / MARK)); };
  return {
    speed: 1, playing: true,
    get state() { return state; }, get at() { return at; }, get steps() { return tape.steps; }, get done() { return at >= tape.steps; }, get wrong() { return wrong; },      // wrong: the step at which it was found to be another game, or null
    seek(n) { n = Math.max(0, Math.min(tape.steps, Math.round(n))); const k = Math.min(saved.length - 1, Math.floor(n / every)); if (n < at || k * every > at) { state = structuredClone(saved[k]); at = k * every; } while (at < n) one(); rest = 0; },
    tick(dt) { if (!this.playing || at >= tape.steps) return; rest += Math.min(dt, 0.25) * 60 * this.speed; while (rest >= 1 && at < tape.steps) { rest--; one(); } },
  };
}
```

```js
// print.js: a fingerprint of a state, and the first difference between two
const f = new Float64Array(1), u = new Uint32Array(f.buffer);
export function print(state) {
  let h = 0x811c9dc5; const mix = (n) => { h = Math.imul(h ^ n, 0x01000193); h ^= h >>> 13; };
  const walk = (v) => { if (typeof v === "number") { f[0] = v; mix(u[0]); mix(u[1]); } else if (typeof v === "string") { mix(v.length); for (let i = 0; i < v.length; i++) mix(v.charCodeAt(i)); } else if (Array.isArray(v) || ArrayBuffer.isView(v)) { mix(v.length); for (const x of v) walk(x); } else if (v && typeof v === "object") { if (v instanceof Map || v instanceof Set) return walk([...v]); for (const k of Object.keys(v).sort()) { walk(k); walk(v[k]); } } else mix(v === true ? 1 : v === false ? 2 : 3); };
  walk(state); return h >>> 0;
}
export function differ(a, b, path = "") {                                                   // "rocks.3.x: 12 / 13", or null
  if (Object.is(a, b) || (typeof a === "function" && String(a) === String(b))) return null; if (!a || !b || typeof a !== "object" || typeof b !== "object") return `${path || "state"}: ${String(a)} / ${String(b)}`;
  if (a instanceof Map || a instanceof Set) return differ([...a], b instanceof Map || b instanceof Set ? [...b] : b, path);
  for (const k of new Set([...Object.keys(a), ...Object.keys(b)])) { const d = differ(a[k], b[k], path ? `${path}.${k}` : k); if (d) return d; } return Object.getPrototypeOf(a) === Object.getPrototypeOf(b) ? null : `${path || "state"}: ${a.constructor?.name} / ${b.constructor?.name}`;
}
```

- Only **changes** are kept. The example with 13 seconds and somebody pressing wildly takes about 370 characters, five minutes about 7700.
- `clean` is for the live game too: it must get exactly the rounded numbers that go onto the tape, not finer ones.
- A fingerprint of the state every ten seconds and at the end. `player.wrong` then says that this is not the same round any more, instead of showing a figure that runs against a wall.
- Jumping back uses copies made every five seconds. Five minutes were worked out in 2 ms in the example. If your step is slow, measure it, and make the copies less often if they are large.

## Step 4: the ghost

```js
// ghost.js: an earlier round runs along beside the player
import { inputAt } from "./tape.js";
export function trackOf(game, tape, { every = 3 } = {}) {                                   // the way of a tape: worked out once, before the round starts
  const s = game.start(tape.seed, tape.level), points = [game.pick(s)], reach = [game.progress(s)]; for (let i = 1; i <= tape.steps; i++) { game.step(s, inputAt(tape, i - 1)); if (i % every === 0 || i === tape.steps) points.push(game.pick(s)); reach.push(Math.max(reach[i - 1], game.progress(s))); }
  return { every, steps: tape.steps, points, reach };
}
export function ghostAt(track, step) {                                                      // numbers to draw at any time, also between two steps
  const last = track.points.length - 1, t = Math.max(0, Math.min(track.steps, step)), i = Math.min(last, Math.floor(t / track.every)), from = i * track.every, to = Math.min(track.steps, from + track.every), k = to > from ? (t - from) / (to - from) : 0, a = track.points[i], b = track.points[Math.min(last, i + 1)];
  return a.map((v, n) => v + (b[n] - v) * k);
}
export function lead(track, step, reached) {                                                // seconds: above 0 = the player is ahead of the ghost, null = the ghost never got that far
  let a = 0, b = track.reach.length; while (a < b) { const m = (a + b) >> 1; if (track.reach[m] < reached) a = m + 1; else b = m; } return a >= track.reach.length ? null : (a - step) / 60;
}
```

- Only the tape of the best round is stored. The way of the ghost is worked out once before the start.
- `lead` compares **when** both reached the same place. A distance in pixels says little when the speed changes.
- Draw the ghost pale, behind the player, without a shadow on the rules: it never touches anything. In narrow games let it fade when it covers the player.
- For the first round there is no ghost. Offer one of your own as a medal: a tape that you have played.
- **Without repeatable rules:** fill `{ every, steps, points, reach }` yourself during the round, with rounded numbers. Then only the ghost works, no jumping about and no sharing as a short text.

## Step 5: is it always the same round?

```js
// check.js: is it always the same game? And if not: at which step, and what is different?
import { inputAt, encode, decode } from "./tape.js"; import { print, differ } from "./print.js"; import { createPlayer, record, finish } from "./player.js"; import { createTape } from "./tape.js";
const OUT = [[Math, "random", "Math"], [Date, "now", "Date"], [performance, "now", "performance"]], VARY = ["sin", "cos", "tan", "atan2", "atan", "asin", "acos", "exp", "log", "pow", "hypot", "cbrt", "tanh", "log2", "log10"];
export function strict(run) {                                                               // what does the step use that is not in the state?
  const found = new Map(), undo = []; const spy = (o, k, name, kind) => { const real = o[k]; o[k] = function (...a) { found.set(`${name}.${k}`, kind); return real.apply(this, a); }; undo.push(() => { o[k] = real; }); };
  for (const [o, k, name] of OUT) spy(o, k, name, "outside"); for (const k of VARY) spy(Math, k, "Math", "varies"); const D = globalThis.Date; globalThis.Date = new Proxy(D, { construct(T, a) { if (!a.length) found.set("new Date()", "outside"); return new T(...a); } }); undo.push(() => { globalThis.Date = D; });
  try { run(); } finally { for (const f of undo.reverse()) f(); } return found;
}
export const RUNS = { again: "played twice in a row", copied: "copied in every step (what jumping back does)", crowd: "while another round runs in between" };
export function firstSplit(game, tape, how = "again") {                                     // { step, what } or null
  let a = game.start(tape.seed, tape.level), b = game.start(tape.seed, tape.level), c = how === "crowd" ? game.start(tape.seed + 1, tape.level) : null, d = differ(a, b); if (d) return { step: 0, what: d };
  if (how === "again") { const all = [print(a)]; for (let i = 0; i < tape.steps; i++) { game.step(a, inputAt(tape, i)); all.push(print(a)); } for (let i = 0; i < tape.steps; i++) { game.step(b, inputAt(tape, i)); if (print(b) !== all[i + 1]) { a = game.start(tape.seed, tape.level); for (let k = 0; k <= i; k++) game.step(a, inputAt(tape, k)); return { step: i + 1, what: differ(a, b) ?? "different every time" }; } } return null; }
  for (let i = 0; i < tape.steps; i++) { const n = inputAt(tape, i); game.step(a, n); if (how === "copied") { try { b = structuredClone(b); } catch (e) { return { step: i, what: `cannot be copied: ${e.message}` }; } } if (c) game.step(c, inputAt(tape, tape.steps - i)); try { game.step(b, n); } catch (e) { return { step: i + 1, what: `error after copying: ${e.message}` }; } d = print(a) === print(b) ? null : differ(a, b) ?? "fingerprints differ"; if (d) return { step: i + 1, what: d }; } return null;
}
export function bot(game, { seed = 1, level = 0, most = 7200, keys = 7 } = {}) {             // somebody who presses anything: makes tapes to test with
  let r = seed * 7919; const dice = () => ((r = Math.imul(r ^ (r >>> 15), 2246822519) + 0x9e3779b9 | 0) >>> 0) / 4294967296, tape = createTape({ rules: game.rules, seed, level }), s = game.start(seed, level); let now = { keys: 0, x: 0, y: 0 };
  while (!s.over && tape.steps < most) { if (dice() < 0.06) now = { keys: Math.floor(dice() * (keys + 1)) & keys, x: Math.floor(dice() * 300), y: Math.floor(dice() * 300) }; record(game, tape, s, now); } return { tape: finish(tape, s, tape.steps), state: s };
}
export function checkReplay(game, { rounds = 20, ...o } = {}) {
  const problems = [], split = [], add = (t) => { if (!problems.includes(t)) problems.push(t); }; let steps = 0, chars = 0;
  for (let i = 1; i <= rounds; i++) {
    let made; const used = strict(() => { made = bot(game, { seed: i, ...o }); }); for (const [k, kind] of used) add(kind === "outside" ? `${k} is used in the rules: a replay cannot repeat it` : `${k} is used in the rules: the last digits can differ between browsers`);
    const { tape, state } = made, code = encode(tape), back = decode(code, game); steps += tape.steps; chars += code.length; if (print(back) !== print(tape)) add("the code does not give back the same tape");
    for (const how of Object.keys(RUNS)) { const d = firstSplit(game, tape, how); if (d) { split.push(i); add(`seed ${i}, ${RUNS[how]}: another game from step ${d.step} on, ${d.what}`); break; } }
    if (split.length > 2) break; if (split.includes(i)) continue;                          // jumping about in it makes no sense then
    const p = createPlayer(game, back); p.seek(tape.steps); if (print(p.state) !== print(state)) add(`seed ${i}: the replay ends differently: ${differ(state, p.state)}`); p.seek(tape.steps >> 1); p.seek(tape.steps); if (print(p.state) !== print(state)) add(`seed ${i}: ends differently after jumping back`); if (p.wrong !== null) add(`seed ${i}: fingerprint wrong at step ${p.wrong}`);
    if (problems.length > 8) break;
  } return { rounds, seconds: Math.round(steps / 60 / rounds), chars: Math.round(chars / rounds), problems };
}
```

`checkReplay(GAME)` lets somebody press wildly for 20 rounds and compares. It runs in Node and in the page. For your keys: `keys` = all bits that exist, 7 for three buttons.

| Message | Cause |
|---|---|
| `Math.random is used in the rules` | Use the dice of the state |
| `Date.now`, `new Date()`, `performance.now` | Count steps |
| `Math.sin is used in the rules` | Works in one browser, may differ in another: table, or accept it and do not share |
| `played twice in a row: another game from step 385 on, x: ...` | A variable outside the state that is not set back |
| `while another round runs in between` | The same, or two rounds share a list |
| `copied in every step ... error after copying` | An object with functions of its own, which a copy loses |
| `cannot be copied` | A function or a page element in the state |

The step and the value lead to the place. Look at what that value depends on **one step earlier**.

## Step 6: put together

```js
// game.js: down the hill, with the best round as a ghost, and every round to watch again
import { createTape, clean, encode, decode, TapeError } from "./tape.js"; import { GAME, KEY, WIDE } from "./rules.js"; import { record, finish as end, createPlayer } from "./player.js"; import { trackOf, ghostAt, lead } from "./ghost.js";
const $ = (id) => document.getElementById(id), cv = $("view"), c = cv.getContext("2d"), KEYS = { ArrowLeft: KEY.left, KeyA: KEY.left, ArrowRight: KEY.right, KeyD: KEY.right, Space: KEY.jump, ArrowUp: KEY.jump }, SAVE = "hill-best";
let mode = "menu", state = GAME.start(1), tape = null, player = null, last = null, best = null, ghost = null, held = 0, rest = 0, before = 0;
const read = () => { try { const code = localStorage.getItem(SAVE); return code ? decode(code, GAME) : null; } catch { return null; } };      // made with older rules, or damaged: no ghost, no error
const say = (t) => { $("text").textContent = t; }, time = (n) => (n / 60).toFixed(2) + " s";
export function race(seed = best?.seed ?? 1) { mode = "race"; state = GAME.start(seed); tape = createTape({ rules: GAME.rules, seed }); ghost = best && best.seed === seed ? trackOf(GAME, best) : null; held = rest = 0; $("bar").hidden = true; say("Arrow keys, space to jump"); }
function finish() {
  last = end(tape, state, state.n); mode = "menu"; const record = !best || last.seed !== best.seed || last.steps < best.steps; if (record) { best = last; try { localStorage.setItem(SAVE, encode(best)); } catch {} } say(`${time(last.steps)}${record ? ", the best so far" : `, best ${time(best.steps)}`}`); $("watch").disabled = false;
}
export function watch(t = last) { player = createPlayer(GAME, t); mode = "watch"; state = player.state; $("bar").hidden = false; $("place").max = t.steps; say("Replay"); }
export function open(text) { try { watch(decode(text, GAME)); return true; } catch (e) { if (!(e instanceof TapeError)) throw e; say(e.message); return false; } }
addEventListener("keydown", (e) => { const k = KEYS[e.code]; if (!k || mode !== "race") return; e.preventDefault(); held |= k; }); addEventListener("keyup", (e) => { held &= ~(KEYS[e.code] ?? 0); }); addEventListener("blur", () => { held = 0; });
const touch = (e) => { if (mode !== "race") return; const b = cv.getBoundingClientRect(); held = 0; for (const f of e.touches) held |= f.clientY < b.top + b.height * 0.4 ? KEY.jump : f.clientX < b.left + b.width / 2 ? KEY.left : KEY.right; e.preventDefault(); }; for (const n of ["touchstart", "touchmove", "touchend", "touchcancel"]) cv.addEventListener(n, touch, { passive: false });
$("start").onclick = () => { race(); cv.focus(); }; $("watch").onclick = () => watch(); $("play").onclick = () => { if (player.done) player.seek(0); player.playing = !player.playing || player.at === 0; };
$("speed").onchange = (e) => { player.speed = +e.target.value; }; $("place").oninput = (e) => { player.playing = false; player.seek(+e.target.value); }; $("back").onclick = () => { player.playing = false; player.seek(player.at - 1); };
$("copy").onclick = async () => { if (!last && !best) return say("Play a round first"); $("code").value = encode(last ?? best); try { await navigator.clipboard.writeText($("code").value); say("Copied"); } catch { $("code").select(); say("Press Ctrl+C or Cmd+C"); } }; $("open").onclick = () => open($("code").value);      // the clipboard is often shut inside a frame: then the text stands there, selected
function draw() {
  const y0 = state.y - 90, at = (y) => (y - y0) * 1; c.fillStyle = "#eef4fb"; c.fillRect(0, 0, WIDE, cv.height); c.fillStyle = "#5b6b80"; for (const k of state.rocks) if (at(k.y) > -20 && at(k.y) < cv.height + 20) c.fillRect(k.x - k.w / 2, at(k.y) - 5, k.w, 10);
  const who = (x, y, air, colour) => { c.fillStyle = "#0002"; c.fillRect(x - 6, at(y) + 6, 12, 3); c.fillStyle = colour; c.fillRect(x - 5, at(y) - 8 - Math.min(air, 34 - air), 10, 14); }, n = mode === "race" ? tape.steps : 0;
  if (mode === "race" && ghost) { c.globalAlpha = 0.45; who(...ghostAt(ghost, n + rest), "#7a3cff"); c.globalAlpha = 1; const s = lead(ghost, n, GAME.progress(state)); c.fillStyle = "#123"; c.font = "16px system-ui"; if (n > 30) c.fillText(s === null ? "" : `${s >= 0 ? "+" : "-"}${Math.abs(s).toFixed(1)} s`, 10, 22); }      // a sign as well as a colour
  who(state.x, state.y, state.air, "#e0452c");
}
function frame(now) {
  const dt = Math.min(0.1, (now - before) / 1000 || 0); before = now;
  if (mode === "race") { rest += dt * 60; while (rest >= 1 && mode === "race") { rest--; record(GAME, tape, state, clean({ keys: held })); if (state.over) finish(); } }
  if (mode === "watch") { player.tick(dt); state = player.state; if (document.activeElement !== $("place")) $("place").value = player.at; $("play").textContent = player.playing && !player.done ? "Pause" : "Play"; if (player.wrong !== null) say("This replay no longer fits the game"); }
  draw(); requestAnimationFrame(frame);
}
best = read(); say(best ? `Best ${time(best.steps)}` : "Down the hill"); requestAnimationFrame(frame);
```

- The page needs the elements that `$()` asks for: `view` (canvas), `text` with `role="status"`, `start`, `watch`, `copy`, `open`, `code` (text field), and `bar` with `play`, `back`, `place` (slider), `speed` (list).
- **While watching, the keys of the game do nothing.** Say clearly that it is a replay.
- **Codes from others:** `decode` refuses everything damaged, too long, from other rules or for a level that does not exist. Set `levels` in `GAME` to your real number. Show the text with `textContent`, never as HTML. A name next to it has to be checked as well.
- `result` in the code is only what somebody claims. Play it to the end and read the state. Even then a program may have pressed the keys: a replay shows that a round is **possible**, not that a person played it.
- **Mistakes of players:** keep the tape of the running round and offer "copy report" after an error. With the code you see the mistake on your own screen.
- Update with new rules: old best rounds have no ghost any more. Keep the time, drop the tape, and say so once.

## Verification

1. `checkReplay` with your rules: no problems, or each one explained.
2. **Real round:** played with real keys, then replayed: the final states are the same, character for character.
3. **Jumping:** 100 random places, forwards and back: the same state as running straight there.
4. **Speed of the screen:** 30, 60 and 144 frames a second give the same tape for the same inputs per step.
5. **Damaged codes:** change each character once, cut it off at each place: always a readable message, never an error in the console.
6. **Sabotage:** put `Math.random()` into one rule. The check must find it. Change one speed without raising `RULES`: `player.wrong` must not stay `null`.
7. **Ghost against itself:** same place, 0.0 s all the way.
8. **Two browsers:** a tape from Chrome played in Firefox and Safari. NOT CHECKED if there was only one.
9. **Broken or full storage, clipboard not allowed:** the game goes on.

## Output format

```markdown
# Replay: <game>
Can do: <watch / ghost / share>. Rules version: <n>
| Round | Seconds | Characters | Same end |
|---|---|---|---|
Found and removed from the rules: <random, clock, ...>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- The platform allows its frame to write to the clipboard. Other pages that embed the game may not: always show the code in a text field too.
- The ghost of the best round fits into the save: a few hundred characters. Check the size limit before you store more than one.
- A leaderboard entry stays a number. Do not write "verified by replay" unless a server really plays it again.
