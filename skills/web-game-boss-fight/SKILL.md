---
name: web-game-boss-fight
description: Builds a boss fight for a browser game seen from above, in plain JavaScript without an engine, and checks by calculation that it is fair. Covers attacks as a table instead of tangled timers, warnings that show exactly the area that will hurt, circles, cones, rings, beams and shots, phases that cannot be skipped by one strong blow, an order without boring repeats, openings to hit back, a health bar with notches, a quick restart and help after several defeats, a search that tries every way to walk and finds attacks nobody can escape, pairs of attacks that are only unfair together, and a program that fights the boss hundreds of times and tells who wins, how long it takes and which attack does the harm. Use for "add a boss", "my boss is unfair", "the boss is too easy", "I got hit without a chance" or "show where the attack will land". Not for waves of ordinary enemies (`web-game-waves`), board and card opponents (`computer-opponent`) or balancing the whole game (`game-balance`).
---

# Web game boss fight

A boss is an exam in what the game has taught. A player who loses should think "I saw it, I was too slow", never "what was that?".
Most unfair bosses are not meant to be: one circle is 20 pixels too large, or two attacks overlap that are harmless alone. That can be calculated.

## When to use

- One strong opponent with several attacks, in a game seen from above: action, shooter, adventure.
- An existing boss that players call unfair, endless or boring.

**Not a good fit:** turn-based fights. In games seen from the side `boss.js` and the drawing work too, but the search and the program of steps 4 and 5 know no jumping: there, test by hand and write NOT CHECKED.

## Step 1: what does it ask?

| Attack | Asks the player to | Warning | Opening afterwards |
|---|---|---|---|
| Slam | leave the place in time | 0.9 s | long |
| Sweep | get out of its reach, or behind it | 0.95 s | short |
| Fan | find the gap | 0.7 s | none |
| Ring | dash through | 1 s | middle |
| Laser | run ahead of it, or go round | 1 s | longest |

- Three to six attacks. Each one asks for something else, and the player has already learned it in the game before.
- **Two or three phases.** A new phase brings one new attack or a new combination, not just more speed.
- The more an attack hurts or the more it asks, the longer the opening after it.
- Everything that is tuned stands in one file, for the game and for the checks:

```js
// data.js: everything that is tuned, in one place, used by the game and by the checks
export const WORLD = { x: 0, y: 0, w: 960, h: 540 }, BOSS = { health: 100, r: 40, speed: 90, keep: 70 };
export const PLAYER = { speed: 240, r: 14, dash: { speed: 640, time: 0.2, safe: 0.2, again: 1 }, hearts: 5, spare: 1, reach: 60, damage: 2.5, every: 0.45 };      // spare: seconds without harm after a hit
export const ATTACKS = {
  slam: { warn: 0.9, open: 1.4, hits: [{ kind: "circle", on: "you", r: 90, damage: 1 }] },
  sweep: { warn: 0.95, open: 0.8, far: 260, hits: [{ kind: "cone", r: 230, wide: 120, damage: 1 }] },
  fan: { warn: 0.7, hits: [{ kind: "shots", count: 7, wide: 90, start: 40, speed: 360, size: 12, last: 3, damage: 1, stays: true }] },
  ring: { warn: 1, open: 1, hits: [{ kind: "ring", r: 40, speed: 300, width: 30, last: 3, damage: 1 }] },
  laser: { warn: 1, open: 1.8, hits: [{ kind: "beam", length: 1200, width: 50, turn: -60, spin: 60, last: 2, damage: 1 }] },
};
export const PHASES = [{ until: 0.66, use: ["slam", "sweep", "fan"], pause: 0.9 }, { until: 0.33, use: ["ring", "slam", "sweep"], pause: 0.8 }, { until: 0, use: ["laser", "ring", "fan", "slam"], pause: 0.6 }];
```

`until` is the share of the health at which the phase ends. `near` and `far` say at what distance an attack is used. An attack with several hits gets several entries in `hits`, each with its own `at` (seconds later).
`on` can also be a function `(me, you) => ({ x, y })`, and `dir` a fixed angle in degrees (0 right, 90 down) instead of the direction to the player: beams from the upper edge, rings with the gap always at the bottom.
`lead`: how many seconds before the hit it stops following the player, normally half of the warning. `stays: true`: shots and pools that are still there when the next attack begins.

## Step 2: one shape for drawing and for harm

The most frequent injustice is a warning that is not as large as the harm. Here both come from the same description.

```js
// shapes.js: one description of a danger, used for drawing, for harm and for the check. Angles in degrees, everything else in pixels and seconds
const RAD = Math.PI / 180;
export const times = (a, h) => { const show = h.at ?? 0, land = show + a.warn; return { show, lock: land - (h.lead ?? a.lead ?? a.warn / 2), land, end: land + (h.last ?? 0.12) }; };      // seen from show, follows the player until lock, hurts from land to end
export const lengthOf = (a) => Math.max(...a.hits.filter((h) => !h.stays).map((h) => times(a, h).end), a.warn);
export function place(h, me, aim) { const from = h.on === "you" ? aim : typeof h.on === "function" ? h.on(me, aim) : h.on && h.on !== "me" ? h.on : me; return { x: from.x, y: from.y, a: (h.dir === undefined ? Math.atan2(aim.y - me.y, aim.x - me.x) : h.dir * RAD) + (h.turn ?? 0) * RAD }; }      // on: "me" (the boss), "you" (the player), a fixed { x, y }, or (me, you) => ({ x, y }). Points at the player, or with dir always the same way: 0 right, 90 down
const shots = (h, p, age) => Array.from({ length: h.count }, (_, i) => { const a = p.a + (h.count > 1 ? i / (h.wide >= 360 ? h.count : h.count - 1) - (h.wide >= 360 ? 0 : 0.5) : 0) * h.wide * RAD, d = (h.start ?? 0) + h.speed * age; return { x: p.x + Math.cos(a) * d, y: p.y + Math.sin(a) * d }; });
const off = (a) => Math.abs(Math.atan2(Math.sin(a), Math.cos(a)));
export function inside(h, p, age, x, y, r) {                                              // does it touch a player with radius r at x, y?
  const dx = x - p.x, dy = y - p.y, d = Math.hypot(dx, dy), a = p.a + (h.spin ?? 0) * RAD * age;
  if (h.kind === "circle") return d < h.r + r;
  if (h.kind === "ring") return Math.abs(d - h.r - h.speed * age) < h.width / 2 + r && !(h.gap && off(Math.atan2(dy, dx) - a) < (h.gap / 2) * RAD - Math.asin(Math.min(1, r / Math.max(d, r))));
  if (h.kind === "beam") { const f = dx * Math.cos(a) + dy * Math.sin(a), s = dy * Math.cos(a) - dx * Math.sin(a); return f > -r && f < h.length + r && Math.abs(s) < h.width / 2 + r; }
  if (h.kind === "cone") return d < h.r + r && (d < r || off(Math.atan2(dy, dx) - a) < (h.wide / 2) * RAD + Math.asin(Math.min(1, r / d)));
  if (h.kind === "shots") return Math.abs(d - (h.start ?? 0) - h.speed * age) < h.size + r && shots(h, p, age).some((s) => Math.hypot(x - s.x, y - s.y) < h.size + r);
  throw new Error(`unknown shape ${h.kind}`);
}
export function trace(g, h, p, age) {                                                     // the outline of the same shape as a path on a canvas
  const a = p.a + (h.spin ?? 0) * RAD * age; g.beginPath();
  if (h.kind === "circle") g.arc(p.x, p.y, h.r, 0, 7);
  if (h.kind === "ring") { const R = h.r + h.speed * age, o = ((h.gap ?? 0) / 2) * RAD, w = h.width / 2; g.arc(p.x, p.y, R + w, a + o, a - o + 2 * Math.PI); g.arc(p.x, p.y, Math.max(0, R - w), a - o + 2 * Math.PI, a + o, true); g.closePath(); }
  if (h.kind === "beam") { const c = Math.cos(a), s = Math.sin(a), w = h.width / 2; g.moveTo(p.x - s * w, p.y + c * w); g.lineTo(p.x + c * h.length - s * w, p.y + s * h.length + c * w); g.lineTo(p.x + c * h.length + s * w, p.y + s * h.length - c * w); g.lineTo(p.x + s * w, p.y - c * w); g.closePath(); }
  if (h.kind === "cone") { g.moveTo(p.x, p.y); g.arc(p.x, p.y, h.r, a - (h.wide / 2) * RAD, a + (h.wide / 2) * RAD); g.closePath(); }
  if (h.kind === "shots") for (const s of shots(h, p, age)) { g.moveTo(s.x + h.size, s.y); g.arc(s.x, s.y, h.size, 0, 7); }
}
```

## Step 3: the fight

```js
// boss.js: runs the attacks on the time of the game. No drawing, no sound: on(what, detail) reports
import { times, lengthOf, place, inside } from "./shapes.js";
export function createBoss({ attacks, phases, health, random = Math.random, change = 1.6, first = 1.5, on = () => {} }) {      // phases = [{ until: 0.6, use: ["slam", "fan"], pause: 0.9 }, { until: 0, use: [...] }]: until = share of the health at which it ends
  let hp = health, phase = 0, state = "rest", clock = 0, wait = first, now = null, bag = [], before = null, live = []; const seen = new Set();
  for (const p of phases) for (const n of p.use) if (!attacks[n]) throw new Error(`phase uses unknown attack ${n}`);
  function pick(gap) {                                                                    // a bag: every attack comes once before one comes again, a new one first
    const use = phases[phase].use, fits = (n) => gap >= (attacks[n].near ?? 0) && gap <= (attacks[n].far ?? Infinity);
    if (!bag.some(fits)) { const more = use.filter((n) => !bag.includes(n)); for (let i = more.length - 1; i > 0; i--) { const j = Math.floor(random() * (i + 1)); [more[i], more[j]] = [more[j], more[i]]; } more.sort((a, b) => seen.has(a) - seen.has(b)); if (more.length > 1 && more[0] === before) more.push(more.shift()); bag.push(...more); }
    const i = bag.findIndex(fits); return i < 0 ? null : bag.splice(i, 1)[0];             // null: nothing fits this distance, keep walking
  }
  function start(name) { now = { name, a: attacks[name] }; state = "attack"; clock = 0; before = name; seen.add(name); for (const h of now.a.hits) live.push({ h, t: times(now.a, h), clock: 0, at: null, name, hit: false }); on("warn", name); }
  function enter(s, seconds) { state = s; wait = seconds; on(s, now?.name); }
  return {
    get health() { return hp / health; }, get phase() { return phase; }, get state() { return state; }, get attack() { return state === "attack" ? now.name : null; },      // state: rest (walks), attack, open (can be hit well), change, dead
    get marks() { return live.filter((l) => l.at && l.clock >= l.t.show).map((l) => ({ key: l, h: l.h, at: l.at, name: l.name, live: l.clock >= l.t.land, age: Math.max(0, l.clock - l.t.land), fill: Math.min(1, (l.clock - l.t.show) / (l.t.land - l.t.show)), locks: l.t.lock - l.clock, lands: l.t.land - l.clock, ends: l.t.end - l.clock })); },
    tick(dt, me, you) {
      if (state === "dead") return;
      for (const l of live) { l.clock += dt; if (!l.at || l.clock < l.t.lock) l.at = place(l.h, me, you); if (!l.hit && l.clock >= l.t.land) { l.hit = true; on("hit", l.name); } } live = live.filter((l) => l.clock < l.t.end);
      if (state === "attack") { clock += dt; if (clock >= lengthOf(now.a)) enter(now.a.open ? "open" : "rest", now.a.open || phases[phase].pause); return; }
      wait -= dt; if (wait > 0) return; if (state === "open") return enter("rest", phases[phase].pause); if (state === "change") return enter("rest", 0.4);
      const n = pick(Math.hypot(me.x - you.x, me.y - you.y)); if (n) start(n);
    },
    touches(x, y, r) { return live.find((l) => l.at && l.clock >= l.t.land && inside(l.h, l.at, l.clock - l.t.land, x, y, r)) ?? null; },      // returns what hits: .h.damage, .name
    hurt(n) {
      if (state === "dead" || state === "change") return 0; const floor = phases[phase].until * health, old = hp; hp = Math.max(floor, hp - n);      // one strong blow never skips a phase
      if (hp <= floor) { live = []; now = null; bag = []; if (phase === phases.length - 1) { hp = 0; state = "dead"; on("dead"); } else { phase++; enter("change", change); } }
      return old - hp;
    },
  };
}
```

- `tick` gets the time of the game: in the pause menu everything stands still. Limit `dt` and split long frames, as in step 6.
- One strong blow never skips a phase, and during the change the boss cannot be hurt. Everything dangerous disappears at that moment.
- The boss walks only in the state `rest`. In `open` it stands there and looks tired: that has to be seen without reading.
- `on` is the place for sounds: a sound of its own for each warning, so that it is recognised without looking (`web-game-sound-maker`).

## Step 4: can everybody get out?

```js
// escape.js: can a player get out of this attack, from everywhere? Searches all ways to walk, in steps of 0.05 s and with 3 pixels to spare
import { times, lengthOf, place, inside } from "./shapes.js";
const DT = 0.05, DIRS = Array.from({ length: 16 }, (_, i) => [Math.cos((i * Math.PI) / 8), Math.sin((i * Math.PI) / 8)]);
export function escape(attack, { start, boss, player, free = () => true, react = 0.4, noDash = 0, old = [], most = 60000, known = { dead: new Set(), good: new Set(), aims: new Map() } }) {      // player = { speed, r, dash: { speed, time, safe, again } }. old = dangers still lying there: { h, at, t }, t.land and t.end counted from now
  const hits = attack.hits.map((h) => ({ h, t: times(attack, h) })), end = Math.max(...hits.map((x) => x.t.end)), D = player.dash, cell = player.speed * DT * 0.7, r = player.r + 3, seen = new Set(), M = Math.round;
  const hurts = (x, y, t, at) => hits.some(({ h, t: q }, i) => t >= q.land && t < q.end && inside(h, at[i], t - q.land, x, y, r)) || old.some((o) => t >= o.t.land && t < o.t.end && inside(o.h, o.at, t - o.t.land, x, y, r));
  const number = (at) => { const k = at.map((p, i) => (p ? `${i}:${M(p.x)},${M(p.y)},${hits[i].h.kind === "circle" || (hits[i].h.kind === "ring" && !hits[i].h.gap) ? "" : p.a.toFixed(3)}` : "")).join(); if (!known.aims.has(k)) known.aims.set(k, known.aims.size); return known.aims.get(k); };
  const won = (s) => { const way = []; for (let q = s; q; q = q.from) { if (q.key !== undefined) known.good.add(q.key); way.push([+(q.n * DT).toFixed(2), M(q.x), M(q.y)]); } return { ok: true, way: way.reverse() }; };
  const stack = [{ x: start.x, y: start.y, n: 0, at: [], id: number([]), dash: 0, dir: -1, cool: noDash, from: null }];
  while (stack.length) {
    const s = stack.pop(), t = s.n * DT; if (t >= end || known.good.has(s.key)) return won(s); if (seen.size > most) return { ok: false, unsure: true };
    let at = s.at, id = s.id; if (hits.some(({ t: q }, i) => !at[i] && t >= q.lock - 1e-9)) { at = hits.map(({ h, t: q }, i) => s.at[i] ?? (t >= q.lock - 1e-9 ? place(h, boss, s) : undefined)); id = number(at); }      // from now on this hit no longer follows the player
    const go = (d, speed, dash, cool) => {
      let x = s.x, y = s.y; for (let i = 1; i <= 3; i++) { if (d >= 0) { x = s.x + (DIRS[d][0] * speed * DT * i) / 3; y = s.y + (DIRS[d][1] * speed * DT * i) / 3; } if (!free(x, y, player.r)) return; const safe = dash > 0 && D.time - dash + (DT * i) / 3 < D.safe - 1e-9; if (!safe && hurts(x, y, t + (DT * i) / 3, at)) return; }
      const left = dash - DT > 0.001 ? dash - DT : 0, c = Math.max(0, cool - DT), key = t < react ? undefined : ((((id * 128 + s.n) * 512 + M(x / cell) + 128) * 512 + M(y / cell) + 128) * 32 + Math.min(31, M(c / 0.1))) * 128 + (left ? d + 1 : 0) * 7 + Math.min(6, M(left / DT));
      if (key !== undefined) { if (seen.has(key) || known.dead.has(key)) return; seen.add(key); } stack.push({ x, y, n: s.n + 1, at, id, dash: left, dir: d, cool: c, key, from: s });
    };
    if (s.dash > 0) go(s.dir, D.speed, s.dash, s.cool);
    else if (t < react - 1e-9) go(-1, 0, 0, s.cool);                                      // has not understood yet: stands there
    else { if (D && s.cool <= 0) for (let d = 0; d < 16; d++) go(d, D.speed, D.time, D.again); for (let d = 0; d < 16; d++) if (d !== s.dir) go(d, player.speed, 0, s.cool); go(-1, 0, 0, s.cool); if (s.dir >= 0) go(s.dir, player.speed, 0, s.cool); }
  }
  for (const k of seen) known.dead.add(k); return { ok: false };                          // nothing of all this leads out: never look there again
}
const within = (w) => (x, y, r) => x >= w.x + r && y >= w.y + r && x <= w.x + w.w - r && y <= w.y + w.h - r;
function places({ world, player, free, step, stand }) {                                   // where the player may be (edges and corners are among them) and where the boss may be
  const spots = [], along = (from, size) => { const n = Math.max(2, Math.ceil((size - 2 * player.r) / step)); return Array.from({ length: n + 1 }, (_, i) => from + player.r + ((size - 2 * player.r) * i) / n); };
  for (const y of along(world.y, world.h)) for (const x of along(world.x, world.w)) if (free(x, y, player.r)) spots.push({ x, y });
  return { spots, bosses: stand ?? [[0.5, 0.5], [0.5, 0.2], [0.2, 0.5], [0.85, 0.85]].map(([a, b]) => ({ x: world.x + world.w * a, y: world.y + world.h * b })) };
}
const fits = (a, start, boss, player) => { const gap = Math.hypot(start.x - boss.x, start.y - boss.y); return gap >= (a.near ?? 0) && gap <= (a.far ?? Infinity) && gap >= (boss.r ?? 0) + player.r; };
export function checkAttacks(attacks, { world, player, free = within(world), stand = null, react = 0.4, pause = 0.5, step = 90 }) {
  const rows = [], problems = [], { spots, bosses } = places({ world, player, free, step, stand });
  for (const [name, a] of Object.entries(attacks)) {
    let latest = 1.5, worst = null, all = 0, hit = 0, stuck = 0, unsure = 0, asked = 0, dash = 0; const noDash = Math.max(0, (player.dash?.again ?? 0) - pause);      // the dash may just have been used for the attack before
    for (const boss of bosses) { const known = { dead: new Set(), good: new Set(), aims: new Map() }; for (const start of spots) {
      if (unsure > 2) break; if (!fits(a, start, boss, player)) continue; all++;
      const at = (q, no = noDash) => escape(a, { start, boss, player, free, react: q, noDash: no, known }); if (at(99).ok) continue; hit++;      // is hurt when standing still
      if (player.dash && boss === bosses[0] && hit % 3 === 1) { asked++; if (!at(react, 99).ok) dash++; }
      const first = at(react); if (!first.ok) { if (!stuck++) worst = { start, boss }; if (first.unsure) { unsure++; continue; } }
      if (at(latest).ok) continue; let lo = 0, hi = latest; while (hi - lo > 0.05) { const m = (lo + hi) / 2; if (at(m).ok) lo = m; else hi = m; } if (first.ok || lo < react) { latest = lo; worst = { start, boss }; }
    } }
    rows.push({ name, warn: a.warn, starts: all, latest: unsure ? null : +latest.toFixed(2), standing: +(hit / (all || 1)).toFixed(2), dash: +(dash / (asked || 1)).toFixed(2), worst });      // latest: from the worst place it is enough to start moving that many seconds after the warning. dash: share of places from where walking is not enough
    const where = worst && `player at ${Math.round(worst.start.x)},${Math.round(worst.start.y)}, boss at ${Math.round(worst.boss.x)},${Math.round(worst.boss.y)}`;
    if (!all) problems.push(`${name}: near and far leave no place where it can be used`); else if (!hit) problems.push(`${name}: never hits anybody who simply stands there`);
    if (unsure) problems.push(`${name}: found no way out with ${react} s to react, search stopped (${where})`); else if (stuck) problems.push(`${name}: no way out from ${stuck} of ${all} places with ${react} s to react (${where})`);
  }
  return { rows, problems };
}
export function checkPairs(attacks, phases, { world, player, free = within(world), stand = null, react = 0.4, step = 180 }) {      // hits with stays: true still lie or fly there when the next attack begins
  const problems = [], done = new Set(), { spots, bosses } = places({ world, player, free, step, stand });
  for (const p of phases) for (const one of p.use) for (const two of p.use) {
    const a = attacks[one], b = attacks[two], pause = p.pause + (a.open ?? 0), key = [one, two, pause].join(), late = lengthOf(a) + pause, noDash = Math.max(0, (player.dash?.again ?? 0) - pause); if (done.has(key) || (one === two && p.use.length > 1)) continue; done.add(key);
    const rest = a.hits.filter((h) => h.stays && times(a, h).end > late); let bad = 0, all = 0, where = ""; if (!rest.length) continue;
    for (const boss of bosses) for (const aim of spots) { const old = rest.map((h) => { const t = times(a, h); return { h, at: place(h, boss, aim), t: { land: t.land - late, end: t.end - late } }; }), known = { dead: new Set(), good: new Set(), aims: new Map() };
      for (const start of spots) { if (bad >= 10) break; if (Math.hypot(start.x - aim.x, start.y - aim.y) > player.speed * late || !fits(b, start, boss, player) || old.some((o) => o.t.land <= 0 && inside(o.h, o.at, -o.t.land, start.x, start.y, player.r + 3))) continue;  if (!escape({ warn: late, hits: [{ kind: "circle", on: { x: -1e6, y: 0 }, r: 1 }] }, { start, boss, player, free, react, noDash, old }).ok) continue; all++; if (!escape(b, { start, boss, player, free, react, noDash, old, known }).ok) { if (!bad++) where = `player at ${Math.round(start.x)},${Math.round(start.y)}, boss at ${Math.round(boss.x)},${Math.round(boss.y)}`; } } }
    if (bad) problems.push(`${one}, then ${two}: no way out in ${bad} of the first ${all} situations (${where})`);
  }
  return problems;
}
```

`checkAttacks` puts the player into every part of the arena and the boss into four places, and searches. **`latest`** is the important number: that many seconds after the warning it is still enough to start moving, from the worst place.

| `latest` | Meaning |
|---|---|
| under 0.4 | People cannot do it, or only by knowing it in advance |
| 0.4 to 0.6 | Hard. For the last phase |
| 0.6 to 0.9 | Fair |
| above 1 | Gentle. For the first phase and for children |

- `dash`: the share of places from which walking is not enough. If it is above 0, the player must have learned the dash before. The check takes into account that it may just have been used. A dash that protects carries the player through nearly everything, even through a circle as large as the arena: so read this column, not only the problems.
- "Never hits anybody who simply stands there": the attack can go, or its aim is broken.
- `checkPairs` lets the next attack begin while things from the last one are still in the air.
- Pillars and pits: hand over your own `free(x, y, r)`, and `stand` with the places where your boss really stands (`{ x, y, r }`, `r` = its body).
- The search knows the way through in advance, people do not. So it finds what is **impossible**, but does not show that something is easy. That is what step 5 is for.

## Step 5: let a program fight

```js
// fights.js: a program fights the whole boss many times. It sees only the marks, late, and overlooks some
import { createBoss } from "./boss.js";
import { inside, place } from "./shapes.js";
export const rng = (n) => () => { n = (n + 0x6d2b79f5) | 0; let t = Math.imul(n ^ (n >>> 15), 1 | n); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
const hold = (p, w, r) => { p.x = Math.max(w.x + r, Math.min(w.x + w.w - r, p.x)); p.y = Math.max(w.y + r, Math.min(w.y + w.h - r, p.y)); return p; };
export function createFighter({ world, player, skill = 0.5, dodge = true, random = Math.random, off, body = 0 }) {      // decides like a person: call it in every step of your own game too. off(p, me, state, skill) = how far p is from where it likes to be. body = radius of the boss if touching it hurts
  const react = 0.55 - 0.35 * skill, miss = 0.4 * (1 - skill) ** 2, marked = new WeakMap(), D = player.dash, dirs = [null, ...Array.from({ length: 16 }, (_, i) => [Math.cos((i * Math.PI) / 8), Math.sin((i * Math.PI) / 8)])]; let due = 0, dir = null;
  const harm = (marks, you, me, d, speed, quick) => { let bad = 0; const at = marks.map((m) => (m.locks > 0 ? null : m.at));      // one that still follows will land where the player is at that moment
    const p = { x: you.x, y: you.y }, close = Math.hypot(p.x - me.x, p.y - me.y); for (let t = 0.05; t <= 1.5; t += 0.05) { const v = quick && t > D.time ? 0 : speed; if (d) { p.x += d[0] * v * 0.05; p.y += d[1] * v * 0.05; hold(p, world, player.r); } if (body && !(quick && t <= D.safe) && t < 0.6) { const d = Math.hypot(p.x - me.x, p.y - me.y); if (d < body + player.r + 8 && d < close) bad++; } marks.forEach((m, i) => { if (!at[i] && t >= m.locks) at[i] = place(m.h, me, p); if (!(quick && t <= D.safe) && t >= m.lands && t < m.ends && inside(m.h, at[i], t - m.lands, p.x, p.y, player.r + 7)) bad++; }); } return bad; };
  return (t, marks, you, me, state, canDash = false, busy = false) => {                                 // t = seconds of the game. busy: in the middle of a dash. Returns { dir: [x, y] or null, dash }
    for (const m of marks) if (!marked.has(m.key)) marked.set(m.key, { from: t + react * (0.75 + 0.5 * random()), miss: random() < miss }); if (busy) due = t; if (busy || t < due) return { dir, dash: false }; due = t + 0.07 + 0.06 * random();      // about ten decisions a second, never quite the same: otherwise 200 fights are one fight
    const known = dodge ? marks.filter((m) => !marked.get(m.key).miss && t >= marked.get(m.key).from) : [], rate = (d, speed, quick) => { const p = { x: you.x + (d ? d[0] * speed * 0.2 : 0), y: you.y + (d ? d[1] * speed * 0.2 : 0) }; return harm(known, you, me, d, speed, quick) * 1000 + off(p, me, state, skill); };
    const best = (list, speed, quick) => list.map((d) => [rate(d, speed, quick), d]).sort((a, b) => a[0] - b[0])[0], walk = best(dirs, player.speed, false); dir = walk[1];
    if (walk[0] >= 1000 && D && canDash) { const jump = best(dirs.slice(1), D.speed, true); if (jump[0] < walk[0]) return { dir: (dir = jump[1]), dash: true }; } return { dir, dash: false };
  };
}
const near = (B, player) => (p, me, state, skill) => Math.abs(Math.hypot(p.x - me.x, p.y - me.y) - B.r - (state === "attack" ? player.reach + 40 * (1 - skill) + 20 : player.reach * 0.8));
const follow = (B) => (me, you, state, dt) => { const d = Math.hypot(you.x - me.x, you.y - me.y); if (state === "rest" && d > B.keep) { me.x += ((you.x - me.x) / d) * B.speed * dt; me.y += ((you.y - me.y) / d) * B.speed * dt; } };
export function fight({ attacks, phases, health, world, player, boss: B, from, off = near(B, player), move = follow(B), hits = (you, me) => Math.hypot(you.x - me.x, you.y - me.y) <= player.reach + B.r }, { seed = 1, skill = 0.5, dodge = true, longest = 400 } = {}) {      // player: also { hearts, spare, reach, damage, every }. boss: { r, speed, keep, body: true if touching it hurts }. For other rules hand over off, move and hits(you, me)
  const random = rng(seed * 7919 + 13), out = { won: false, seconds: 0, lost: {}, seen: {}, phases: phases.map(() => 0), dry: 0, left: 0 }, D = player.dash, dt = 1 / 60;
  const me = { x: world.x + world.w / 2, y: world.y + world.h * 0.3, ...from }, you = { x: world.x + world.w / 2, y: world.y + world.h * 0.8 }, think = createFighter({ world, player, skill, dodge, random, off, body: B.body ? B.r : 0 });
  let hearts = player.hearts, spare = 0, swing = 0, cool = 0, dash = 0, dir = null, dry = 0; const boss = createBoss({ attacks, phases, health, random, on: (w, n) => { if (w === "warn") out.seen[n] = (out.seen[n] ?? 0) + 1; } });
  while (out.seconds < longest) {
    out.seconds += dt; dry += dt; out.phases[boss.phase] += dt; swing -= dt; spare -= dt; cool -= dt; move(me, you, boss.state, dt); boss.tick(dt, me, you);
    const go = think(out.seconds, boss.marks, you, me, boss.state, cool <= 0, dash > 0); if (dash > 0) dash -= dt; else { dir = go.dir; if (go.dash) { dash = D.time; cool = D.again; } }
    if (dir) { const v = dash > 0 ? D.speed : player.speed; you.x += dir[0] * v * dt; you.y += dir[1] * v * dt; hold(you, world, player.r); }
    if (swing <= 0 && hits(you, me) && boss.hurt(player.damage)) { swing = player.every; out.dry = Math.max(out.dry, dry); dry = 0; }
    const hit = spare <= 0 && !(dash > 0 && D.time - dash <= D.safe) && (boss.touches(you.x, you.y, player.r) ?? (B.body && Math.hypot(you.x - me.x, you.y - me.y) < B.r + player.r ? { h: {}, name: "body" } : null)); if (hit) { hearts -= hit.h.damage ?? 1; spare = player.spare; out.lost[hit.name] = (out.lost[hit.name] ?? 0) + (hit.h.damage ?? 1); }
    if (boss.state === "dead") { out.won = true; break; } if (hearts <= 0) break;
  }
  out.left = Math.max(0, hearts); return out;
}
export function survey(game, { runs = 60, longest = 150, dry = 12 } = {}) {
  const mid = (a) => a.slice().sort((x, y) => x - y)[a.length >> 1] ?? null, problems = [], rows = [], many = (o) => Array.from({ length: runs }, (_, i) => fight(game, { seed: i + 1, ...o }));
  for (const [who, skill] of [["beginner", 0.1], ["usual", 0.5], ["good", 0.95]]) {
    const all = many({ skill }), won = all.filter((f) => f.won), lost = {}; for (const f of all) for (const [k, v] of Object.entries(f.lost)) lost[k] = (lost[k] ?? 0) + v; const sum = Object.values(lost).reduce((a, b) => a + b, 0);
    rows.push({ who, won: +(won.length / runs).toFixed(2), seconds: Math.round(mid((won.length ? won : all).map((f) => f.seconds))), left: mid(won.map((f) => f.left)), reached: +(all.reduce((s, f) => s + f.phases.filter((p) => p > 0).length, 0) / runs).toFixed(1), dry: +mid(all.map((f) => f.dry)).toFixed(1), lost: Object.fromEntries(Object.entries(lost).sort((a, b) => b[1] - a[1]).map(([k, v]) => [k, +(v / sum).toFixed(2)])), phases: game.phases.map((_, i) => +mid(all.map((f) => f.phases[i])).toFixed(0)), unseen: Object.keys(game.attacks).filter((k) => won.length && won.filter((f) => !f.seen[k]).length > won.length / 2) });
  }
  const [b, u, g] = rows, still = many({ skill: 0.5, dodge: false }).filter((f) => f.won).length / runs; if (still > 0.1) problems.push(`won ${Math.round(still * 100)} % without ever dodging`);
  if (g.won < 0.7) problems.push(`good players win only ${Math.round(g.won * 100)} %`); if (u.won < 0.1) problems.push(`usual players win only ${Math.round(u.won * 100)} %`); if (b.won > 0.9) problems.push("beginners nearly always win"); if (g.seconds > longest) problems.push(`lasts ${g.seconds} s`);
  for (const r of [u, g]) { if (r.dry > dry) problems.push(`${r.who}: ${r.dry} s without a chance to hit`); for (const k of r.unseen) problems.push(`${r.who}: ${k} is mostly not seen before the end`); }
  const [k, v] = Object.entries(u.lost)[0] ?? []; if (v > 0.5 && Object.keys(game.attacks).length > 2) problems.push(`${k} does ${Math.round(v * 100)} % of all harm`);
  return { rows, still, problems };
}
```

```js
// check.js: run with node
import { checkAttacks, checkPairs } from "./escape.js";
import { survey } from "./fights.js";
import { WORLD, PLAYER, BOSS, ATTACKS, PHASES } from "./data.js";
const o = { world: WORLD, player: PLAYER }, one = checkAttacks(ATTACKS, { ...o, pause: Math.min(...PHASES.map((p) => p.pause)) }), all = survey({ attacks: ATTACKS, phases: PHASES, health: BOSS.health, boss: BOSS, ...o }, { runs: 200 });
console.table(one.rows.map(({ worst, ...r }) => r)); console.table(all.rows.map((r) => ({ ...r, lost: JSON.stringify(r.lost), phases: r.phases.join(" "), unseen: r.unseen.join(" ") })));
console.log([...one.problems, ...checkPairs(ATTACKS, PHASES, o), ...all.problems]);
```

It sees only the marks, late, and overlooks some of them: beginner, usual, good. For the example:

| | Won | Seconds | Hearts left of 5 | Most harm by |
|---|---|---|---|---|
| Beginner | 64 % | 38 | 2 | sweep, ring |
| Usual | 98 % | 38 | 4 | sweep, ring |
| Good | 100 % | 34 | 5 | ring |

That is a boss for the first third of a game. For a later one, aim at 10 to 30 % for the beginner and 40 to 70 % for the usual one.

- **Too hard:** first look at `lost`. If one attack does most of the harm, lengthen its warning. Leave the health alone.
- **Too long** (more than two minutes) or `dry` above 12 seconds: longer openings, not more damage for the player.
- **Too easy:** less pause, or a second hit. More health only makes it longer.
- `unseen`: the fight is over before this attack has come. Put it into an earlier phase or give the phase more health.
- The program is steadier than people and never gets nervous. Fight ten times yourself: if you lose much more often than "usual", go by your own numbers.
- **Other rules** (here: a sword and a boss that follows): hand them over in `survey({ ... })`, otherwise it judges a different game. `hits(you, me)`: does the player hit from here? `off(p, me, state, skill)`: how far is `p` from where the player likes to be? `move(me, you, state, dt)`: how the boss walks. `boss.body: true`: touching it hurts. A ship that shoots upwards: `hits: (you, me) => Math.abs(you.x - me.x) < 50`.
- **Compare it with the real game.** `createFighter` gives the same program for your own game loop: `const go = think(seconds, boss.marks, you, me, boss.state, canDash, dashing)` in every step, then `go.dir` and `go.dash` instead of the keys. Let both fight 200 times. If the shares of victories are far apart (34 % and 1 % in one trial, partly because touching the boss hurt only in the real game), a rule is missing in `survey`.

## Step 6: put together

```js
// game.js
import { createBoss } from "./boss.js";
import { trace } from "./shapes.js";
import { WORLD, PLAYER, BOSS, ATTACKS, PHASES } from "./data.js";
const cv = document.querySelector("canvas"), g = cv.getContext("2d"), say = document.querySelector("#say"), keys = new Set(), calm = matchMedia("(prefers-reduced-motion: reduce)").matches;
let S, lost = 0; const slower = (all, f) => Object.fromEntries(Object.entries(all).map(([k, a]) => [k, { ...a, warn: a.warn * f }]));      // the help after several defeats: longer warnings, the same fight
function start() { const help = lost >= 3 ? 1.25 : 1; S = { you: { x: 480, y: 430 }, me: { x: 480, y: 170 }, hearts: PLAYER.hearts, spare: 0, swing: 0, cool: 0, dash: 0, dir: [0, 1], end: null, boss: createBoss({ attacks: slower(ATTACKS, help), phases: PHASES, health: BOSS.health, first: lost ? 0.8 : 2, on: (what, name) => { if (what === "change") say.textContent = `Phase ${S.boss.phase + 1}`; if (what === "dead") finish(true); /* sounds and shaking belong here: warn, hit, open, change, dead */ } }) }; say.textContent = help > 1 ? "The warnings are longer now" : "The Warden"; }
function finish(won) { if (S.end) return; S.end = won ? "won" : "lost"; lost = won ? 0 : lost + 1; say.textContent = won ? "The Warden is beaten!" : `Down to ${Math.ceil(S.boss.health * 100)} %. Enter: again`; }
function update(dt) {
  if (S.end) return; const { you, me, boss } = S, D = PLAYER.dash, k = (...n) => n.some((x) => keys.has(x)); S.spare -= dt; S.swing -= dt; S.cool -= dt;
  const v = [k("ArrowRight", "KeyD") - k("ArrowLeft", "KeyA"), k("ArrowDown", "KeyS") - k("ArrowUp", "KeyW")], n = Math.hypot(...v); if (n && S.dash <= 0) S.dir = [v[0] / n, v[1] / n];
  if (k("Space") && S.cool <= 0) { S.dash = D.time; S.cool = D.again; } const speed = S.dash > 0 ? D.speed : n ? PLAYER.speed : 0; you.x = Math.max(PLAYER.r, Math.min(WORLD.w - PLAYER.r, you.x + S.dir[0] * speed * dt)); you.y = Math.max(PLAYER.r, Math.min(WORLD.h - PLAYER.r, you.y + S.dir[1] * speed * dt)); const safe = S.dash > 0; S.dash -= dt;
  const gap = Math.hypot(you.x - me.x, you.y - me.y); if (boss.state === "rest" && gap > BOSS.keep) { me.x += ((you.x - me.x) / gap) * BOSS.speed * dt; me.y += ((you.y - me.y) / gap) * BOSS.speed * dt; }
  boss.tick(dt, me, you); if (k("KeyJ", "KeyX") && S.swing <= 0 && gap <= PLAYER.reach + BOSS.r) { S.swing = PLAYER.every; boss.hurt(PLAYER.damage); }
  const hit = !safe && S.spare <= 0 && boss.touches(you.x, you.y, PLAYER.r); if (hit) { S.hearts -= hit.h.damage; S.spare = PLAYER.spare; S.by = hit.name; if (S.hearts <= 0) finish(false); }
}
function draw() {
  const { you, me, boss } = S; g.fillStyle = "#1c2030"; g.fillRect(0, 0, cv.width, cv.height);
  for (const m of boss.marks) {
    if (m.live) { trace(g, m.h, m.at, m.age); g.fillStyle = "#ff5a3c"; g.fill(); g.strokeStyle = "#fff"; g.lineWidth = 3; g.stroke(); continue; }
    if (m.h.speed || m.h.spin) { trace(g, m.h, m.at, m.fill * Math.min(m.h.last, 0.7)); g.strokeStyle = "#ffd23c77"; g.lineWidth = 2; g.stroke(); }      // a pale copy runs ahead: this way it will move
    trace(g, m.h, m.at, 0); g.save(); g.setLineDash([10, 6]); g.strokeStyle = "#ffd23c"; g.lineWidth = 3; g.stroke(); g.clip(); g.globalAlpha = 0.45; g.fillStyle = "#ffd23c"; const R = 1300 * m.fill ** 2; if (m.h.r) { g.beginPath(); g.arc(m.at.x, m.at.y, m.h.r * m.fill, 0, 7); g.fill(); } else { g.beginPath(); g.arc(m.at.x, m.at.y, R, 0, 7); g.fill(); } g.restore();      // fills up to the moment it hurts
  }
  g.fillStyle = boss.state === "open" ? "#7fd1ff" : boss.state === "change" ? "#888" : "#b04cff"; g.beginPath(); g.arc(me.x, me.y, BOSS.r, 0, 7); g.fill(); if (boss.state === "open") { g.strokeStyle = "#fff"; g.lineWidth = 4; g.stroke(); }
  g.globalAlpha = S.spare > 0 && !calm && Math.floor(S.spare * 6) % 2 ? 0.4 : 1; g.fillStyle = "#fff"; g.beginPath(); g.arc(you.x, you.y, PLAYER.r, 0, 7); g.fill(); g.globalAlpha = 1;
  g.fillStyle = "#000a"; g.fillRect(180, 16, 600, 18); g.fillStyle = "#e33"; g.fillRect(182, 18, 596 * boss.health, 14); g.fillStyle = "#fff"; for (const p of PHASES) if (p.until) g.fillRect(180 + 600 * p.until, 14, 3, 22);      // notches: where something new begins
  g.font = "24px sans-serif"; g.fillText("\u2665".repeat(Math.max(0, S.hearts)), 20, 34);
}
addEventListener("keydown", (e) => { if (["Space", "ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"].includes(e.code)) e.preventDefault(); if (!e.repeat) keys.add(e.code); if (e.code === "Enter" && !e.repeat && S.end) start(); }); addEventListener("keyup", (e) => keys.delete(e.code)); addEventListener("blur", () => keys.clear());
start(); let before = performance.now(); requestAnimationFrame(function frame(now) { let dt = Math.min(0.1, (now - before) / 1000); before = now; while (dt > 0) { update(Math.min(dt, 1 / 60)); dt -= 1 / 60; } draw(); requestAnimationFrame(frame); });
```

- **Warning and harm look different:** dashed and filling up, then solid with a bright edge. Not only yellow and red. A pale copy shows where a ring, beam or shot will move.
- **Defeat:** say how far it got, one key, and the fight runs again within a second. No walk back, no speech twice, no pause between waves that the game makes elsewhere. In a game with a score, practice against the boss alone gives no record.
- **Help after three defeats:** longer warnings, the same fight. Say so, and offer to switch it off.
- The notches in the health bar tell that something new is coming. Save before the boss, never in the middle.
- Flashes and shaking: at most three flashes a second, and a switch for both (`game-accessibility`).

## Verification

1. `checkAttacks` and `checkPairs` report nothing, or each finding is explained. The table with `latest` belongs in the report.
2. **Same shape:** the drawn area and `inside` agree for every kind of shape: compare pixels of a filled `trace` with `inside(..., 0)`.
3. **Never without a warning:** in 100 seconds of fight, whenever `touches` answers there is a live mark on the screen.
4. **Phases:** `hurt(9999)` in every phase: none is skipped, `change` and `dead` come once each.
5. **Order:** no attack twice in a row, each once before one repeats, a new one first after the change.
6. **Speed:** 30, 60 and 144 frames give the same fight. Pause and hidden tab: nothing moves on.
7. **In the real game,** with real keys, won once and lost four times. The restart works at once, and the help appears.
8. `survey` with at least 200 fights has no problems left, or each one is wanted.
9. **People:** three players. After each defeat ask: "What hit you, and what would you do now?" If they do not know, the warning is at fault. NOT CHECKED if nobody played.

## Output format

```markdown
# Boss: <name>
| Attack | Asks for | Warning | Latest start | Needs dash | Opening |
|---|---|---|---|---|---|
| Player | Won | Seconds | Hearts left | Most harm by |
|---|---|---|---|---|
Phases: <what is new in each>. Changed after the checks: <...>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- A leaderboard for bosses: the time of the victory. Fights with help get no entry, or one of their own.
- On a phone a thumb covers part of the picture: warnings 20 % longer, and `react: 0.5` in the check.
