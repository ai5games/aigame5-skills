---
name: web-game-random-maps
description: Builds random levels for browser games in plain JavaScript, with no engine or library, and proves that every one of them can be finished. Covers dungeons with rooms and corridors, natural caves, platform courses that never ask for a jump the figure cannot make, start and exit, locked doors whose key is never behind them, enemies and treasure in sensible places, seeds that give the same level on every device, getting harder with depth, and a survey of a thousand seeds that finds the bad ones before a player does. Use for "random dungeon", "generate the levels", "endless levels", "sometimes the exit cannot be reached", "the key is behind the door" or "all random levels feel the same". Not for puzzle boards (`puzzle-level-maker`) or a level editor (`level-editor-and-share`).
---

# Web game random maps

A random map is written in an hour and looks fine ten times in a row. The eleventh player starts in a closed room, the twelfth finds the key
behind its own door. Nobody can look at a thousand maps, so the code has to walk through them itself.

## When to use

- Dungeon crawler, roguelike, cave, maze-like shooter, runner or platformer with levels that change every time.
- Existing random levels where some cannot be finished, or that all feel the same.

**Not a good fit:** puzzles (`puzzle-level-maker`), fewer than about ten levels (make them by hand), 3D terrain, story levels in which every place matters.

## Step 1: decide what may be random

Write three short lists before any code:

| Always the same | Random within limits | Never |
|---|---|---|
| Exit exists, size of the figure, rules | Rooms, way, enemies, treasure | Closed start, enemy beside the start, jump that is too wide |

The third list becomes the check in step 7. Keep the map a plain grid of numbers, without pictures: drawing comes last and may be changed at any time.

## Step 2: seeds

```js
// seed.js: the same text gives the same numbers on every device. Math.random() is never used in a map.
export function seeded(text) {
  let h = 2166136261; for (const c of String(text)) h = Math.imul(h ^ c.codePointAt(0), 16777619); let a = h >>> 0;
  const next = () => { a = (a + 0x6d2b79f5) >>> 0; let t = Math.imul(a ^ (a >>> 15), a | 1); t ^= t + Math.imul(t ^ (t >>> 7), t | 61); return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
  const int = (lo, hi) => lo + Math.floor(next() * (hi - lo + 1));                         // both ends included
  return { next, int, chance: (p) => next() < p, pick: (list) => list[int(0, list.length - 1)], shuffle(list) { const l = [...list]; for (let i = l.length - 1; i > 0; i--) { const j = int(0, i); [l[i], l[j]] = [l[j], l[i]]; } return l; }, part: (name) => seeded(`${text}/${name}`) };
}
```

- `part("enemies")` gives each job its own numbers. Otherwise one more flower moves every wall, and old seeds lead to other maps.
- Show the seed on the pause screen. A bug report with a seed can be repeated.
- Changing the generator changes all maps. Put a version into the text: `seeded("v2:" + seed)`.

## Step 3a: rooms and corridors

```js
// rooms.js: map = { w, h, cells, rooms }. cells: 0 wall, 1 floor. A cell is y * w + x
export function makeRooms(rng, { w = 48, h = 32, rooms = 9, min = 4, max = 9, loops = 2 } = {}) {
  const cells = new Uint8Array(w * h), list = [], mid = (r) => [r.x + (r.w >> 1), r.y + (r.h >> 1)], dig = (x, y) => { cells[y * w + x] = 1; };
  for (let i = 0; i < 300 && list.length < rooms; i++) { const r = { w: rng.int(min, max), h: rng.int(min, Math.min(max, 7)) }; r.x = rng.int(1, w - r.w - 1); r.y = rng.int(1, h - r.h - 1); if (list.every((o) => r.x > o.x + o.w + 1 || o.x > r.x + r.w + 1 || r.y > o.y + o.h + 1 || o.y > r.y + r.h + 1)) list.push(r); }      // two walls between rooms, room for a corridor
  for (const r of list) for (let y = r.y; y < r.y + r.h; y++) for (let x = r.x; x < r.x + r.w; x++) dig(x, y);
  const far = (a, b) => { const [ax, ay] = mid(list[a]), [bx, by] = mid(list[b]); return Math.abs(ax - bx) + Math.abs(ay - by); }, inside = new Set([0]), links = [];
  while (inside.size < list.length) { let best = null; for (const a of inside) for (let b = 0; b < list.length; b++) if (!inside.has(b) && (!best || far(a, b) < best[2])) best = [a, b, far(a, b)]; links.push(best); inside.add(best[1]); }      // every room is joined to the nearest one that is already joined
  const more = []; for (let a = 0; a < list.length; a++) for (let b = a + 1; b < list.length; b++) if (!links.some(([p, q]) => (p === a && q === b) || (p === b && q === a))) more.push([a, b, far(a, b)]);
  links.push(...more.sort((p, q) => p[2] - q[2]).slice(0, loops));                          // a few ways round, or the player walks everything twice
  for (const [a, b] of links) { let [x, y] = mid(list[a]); const [tx, ty] = mid(list[b]), first = rng.chance(0.5); const goX = () => { while (x !== tx) { dig(x, y); x += Math.sign(tx - x); } }, goY = () => { while (y !== ty) { dig(x, y); y += Math.sign(ty - y); } }; if (first) { goX(); goY(); } else { goY(); goX(); } dig(x, y); }
  return { w, h, cells, rooms: list };
}
```

## Step 3b: caves

```js
// caves.js: noise, smoothed five times. Separate caves are joined by a tunnel, tiny ones are filled in.
import { parts, walk } from "./walk.js";
export function makeCave(rng, { w = 48, h = 32, fill = 0.45, passes = 5, tiny = 20 } = {}) {
  let cells = new Uint8Array(w * h); const edge = (x, y) => x < 1 || y < 1 || x >= w - 1 || y >= h - 1; for (let i = 0; i < w * h; i++) cells[i] = edge(i % w, (i / w) | 0) || rng.chance(fill) ? 0 : 1;
  for (let p = 0; p < passes; p++) { const next = new Uint8Array(w * h); for (let y = 1; y < h - 1; y++) for (let x = 1; x < w - 1; x++) { let walls = 0; for (let dy = -1; dy <= 1; dy++) for (let dx = -1; dx <= 1; dx++) if (!cells[(y + dy) * w + x + dx]) walls++; next[y * w + x] = walls >= 5 ? 0 : 1; } cells = next; }
  const map = { w, h, cells, rooms: [] }; let all = parts(map); for (const p of all) if (p.length < tiny) for (const i of p) cells[i] = 0;
  while ((all = parts(map)).length > 1) {                                                   // through the rock to the nearest other cave
    const main = new Set(all[0]), other = new Set(all.slice(1).flat()), { from, order } = walk(map, all[0], (i) => !edge(i % w, (i / w) | 0)); let i = order.find((k) => other.has(k)); while (i !== -1 && !main.has(i)) { cells[i] = 1; i = from[i]; }
  }
  return map;
}
```

## Step 4: walking

Everything else is built on this one function.

```js
// walk.js: steps from one or several cells to all others. can(i) decides where one may walk.
export function walk(map, start, can = (i) => map.cells[i] === 1) {
  const { w, h } = map, dist = new Int32Array(w * h).fill(-1), from = new Int32Array(w * h).fill(-1), order = [];
  for (const s of [start].flat()) { dist[s] = 0; order.push(s); }
  for (let k = 0; k < order.length; k++) { const i = order[k], x = i % w; for (const j of [x > 0 ? i - 1 : -1, x < w - 1 ? i + 1 : -1, i - w, i + w]) if (j >= 0 && j < w * h && dist[j] < 0 && can(j)) { dist[j] = dist[i] + 1; from[j] = i; order.push(j); } }
  return { dist, from, order };                                                         // order: nearest first
}
export function way(map, a, b, can) { const { dist, from } = walk(map, a, can); if (dist[b] < 0) return null; const out = []; for (let i = b; i !== -1; i = from[i]) out.push(i); return out.reverse(); }
export function parts(map) { const seen = new Uint8Array(map.w * map.h), out = []; for (let i = 0; i < seen.length; i++) if (map.cells[i] === 1 && !seen[i]) { const { order } = walk(map, i); for (const j of order) seen[j] = 1; out.push(order); } return out.sort((a, b) => b.length - a.length); }      // the largest first
export const round = (map, i) => { let n = 0; for (const d of [-map.w - 1, -map.w, -map.w + 1, -1, 1, map.w - 1, map.w, map.w + 1]) if (map.cells[i + d] === 1) n++; return n; };      // free neighbours: 8 is the middle of a room, 1 or 2 a corridor
```

## Step 5: start, exit, keys, enemies

```js
// place.js: returns null if this map does not suit. The caller then takes the next one.
import { walk, way, round } from "./walk.js";
export function place(map, rng, { locks = 1, enemies = 6, loot = 4, safe = 8, fight = true, length = (map.w + map.h) * 0.3 } = {}) {
  const floor = []; map.cells.forEach((c, i) => { if (c === 1) floor.push(i); }); if (floor.length < map.w * map.h * 0.04) return null;
  const roomy = floor.filter((i) => round(map, i) === 8); if (roomy.length < 2) return null; const end = (i) => { const { dist } = walk(map, i); return roomy.reduce((a, b) => (dist[b] > dist[a] ? b : a)); }, start = end(rng.pick(roomy)), exit = end(start), path = way(map, start, exit); if (!path || path.length < length) return null;      // the two ends of the map
  const cuts = path.filter((c, k) => k > 4 && k < path.length - 3 && round(map, c) <= 4 && walk(map, start, (i) => map.cells[i] === 1 && i !== c).dist[exit] < 0), doors = [], keys = [];      // cells without a way round
  for (let n = 0; n < locks; n++) {
    const part = cuts.slice(Math.floor((n * cuts.length) / locks), Math.floor(((n + 1) * cuts.length) / locks)); if (!part.length) return null; doors.push(rng.pick(part)); }
  const used = new Set([start, exit, ...doors]);
  for (let n = 0; n < locks; n++) {                                                         // key n lies before door n, off the way and far from the door
    const reach = walk(map, start, (i) => map.cells[i] === 1 && !doors.slice(n).includes(i)).dist, off = walk(map, path).dist, door = walk(map, doors[n]).dist, near = n ? walk(map, start, (i) => map.cells[i] === 1 && !doors.slice(n - 1).includes(i)).dist : null;
    const spots = floor.filter((i) => reach[i] > 3 && door[i] >= (map.w + map.h) / 8 && !used.has(i) && (!near || near[i] < 0)).sort((a, b) => 2 * off[b] + door[b] - 2 * off[a] - door[a]); if (!spots.length) return null; const key = spots[rng.int(0, Math.min(5, spots.length - 1))]; keys.push(key); used.add(key);
  }
  const steps = walk(map, start).dist, spread = (n, ok, apart) => { const out = []; for (const i of rng.shuffle(floor)) { if (out.length === n) break; if (!used.has(i) && ok(i) && out.every((j) => Math.abs((i % map.w) - (j % map.w)) + Math.abs(((i / map.w) | 0) - ((j / map.w) | 0)) >= apart)) { out.push(i); used.add(i); } } return out; };
  return { ...map, start, exit, doors, keys, enemies: spread(enemies, (i) => steps[i] >= safe && (fight || round(map, i) === 8), 4), loot: spread(loot, (i) => round(map, i) <= 5 && steps[i] > 5, 6) };
}
```

- Solid things (rocks, tables) only where `round` is 8, at least two cells apart. There they can never close a way.
- Can the player not fight or jump over them? Then `fight: false`: enemies stand only where one can walk round them.
- One cell of the grid must be wider than the figure. Otherwise it gets stuck in corridors that the check calls free. Too narrow, or the figure cannot turn round on the spot (snake, car, tank)? Use `grow` from step 8.
- Small maps: from about 16 x 12 cells. Below about 20 x 16 they start to repeat.
- With `loops` there are fewer cells without a way round. For two or more locks use `loops: 0` or `1`.

## Step 6: platform courses

Take the numbers from the game itself, not from memory.

```js
// jumps.js: figure = { speed, jump, gravity, jumps } in pixels and seconds (jumps: 2 = double jump), dt = the fixed step of the game
export function reach({ speed, jump, gravity, jumps = 1 }, rise = 0, dt = 1 / 60) {                    // how wide a gap can be when the other side is `rise` higher. -1: too high
  let x = 0, y = 0, v = jump, best = -1, left = jumps - 1; for (let i = 0; i < 2000; i++) { if (v <= 0 && left > 0) { left--; v = jump; } v -= gravity * dt; x += speed * dt; y += v * dt; if (y >= rise) best = x; else if (v < 0) break; } return best;
}
export function makeCourse(rng, who, { after = null, length = 6000, until = length, ground = 400, top = 140, bottom = 560, from = 0.45, to = 0.85, wide = [90, 260], runner = false, dt } = {}) {
  const out = [after ?? { x: 0, y: ground, w: 400 }];      // y points down, as on a canvas. The first one is long and safe
  for (let hard = 0; ; ) {
    const p = out.at(-1), at = Math.min(1, p.x / length); if (p.x + p.w >= until) return after ? out.slice(1) : out;
    const figure = typeof who === "function" ? who(p.x + p.w) : who, high = ((figure.jumps ?? 1) * figure.jump * figure.jump) / (2 * figure.gravity);
    const rest = hard >= 3, use = rest ? from : from + (to - from) * at * (0.6 + 0.4 * rng.next()); hard = rest ? 0 : hard + 1;      // after three jumps an easy one with a long landing
    let y = p.y + rng.int(-Math.floor(high * use), Math.floor(high)); y = Math.max(top, Math.min(bottom, y)); let most = reach(figure, p.y - y, dt); if (most < 0) { y = p.y; most = reach(figure, 0, dt); } const gap = Math.max(30, Math.round(most * use));
    let w = rng.int(...wide) * (rest ? 1.5 : 1); if (runner) w = Math.max(w, most - gap + 40);      // who cannot brake in the air must not fly over it
    out.push({ x: p.x + p.w + gap, y, w: Math.round(w) });
  }
}
```

`use` is the share of the possible jump: 0.45 is easy, 0.85 needs care, above 0.9 only luck. The generator never asks for more than `to`.

- **Endless:** `length` is where the course is hardest, `until` where this piece ends. The next piece: `makeCourse(rng.part("piece" + n), who, { after: last, until: last.x + 3000 })`.
- **It gets faster while running?** Give a function instead of the figure: `(x) => ({ speed: 420 + x / 50, jump, gravity })`. It must return the speed the game really has at that place.
- A double jump counts with the second jump at the highest point. Whoever jumps later gets further, so there is always something in hand.

Set `runner: true` when the figure runs by itself. The platforms are meant to be open from below: with solid blocks a runner hits the edge of a higher one.

## Step 7: walk through a thousand

```js
// check.js
import { walk } from "./walk.js";
export function finish(level) {                                                         // plays the level: takes every key it can reach, opens doors, until nothing changes
  const has = new Set(); for (;;) { const { dist } = walk(level, level.start, (i) => level.cells[i] === 1 && (!level.doors.includes(i) || has.has(level.doors.indexOf(i)))); const found = level.keys.findIndex((k, n) => !has.has(n) && dist[k] >= 0); if (found < 0) return { ok: dist[level.exit] >= 0, keys: has.size, steps: dist[level.exit], dist }; has.add(found); }
}
export function survey(make, { count = 1000, rules = {} } = {}) {
  const bad = [], stats = { floor: [], steps: [], tries: [], ms: [] }, seen = new Set(); let same = 0;
  for (let n = 0; n < count; n++) {
    const t = performance.now(), level = make(n); stats.ms.push(performance.now() - t); if (!level) { bad.push([n, "nothing made"]); continue; } const f = finish(level), key = level.cells.join("");
    if (!f.ok) bad.push([n, "exit cannot be reached"]); if (f.keys < level.keys.length) bad.push([n, "a key cannot be reached"]); const open = walk(level, level.start).dist; for (const [name, list] of [["enemy", level.enemies], ["loot", level.loot]]) if (list.some((i) => open[i] < 0)) bad.push([n, name + " cannot be reached"]);
    for (const [name, ok] of Object.entries(rules)) if (!ok(level, f)) bad.push([n, name]); if (seen.has(key)) same++; seen.add(key); stats.floor.push(level.cells.reduce((a, b) => a + b, 0) / level.cells.length); stats.steps.push(f.steps); stats.tries.push(level.tries ?? 1);
  }
  const line = (l) => { const s = [...l].sort((a, b) => a - b), q = (p) => +(s[Math.min(s.length - 1, Math.floor(p * s.length))] ?? 0).toFixed(2); return { least: q(0), usual: q(0.5), most: q(1) }; };
  return { count, bad: bad.length, first: bad.slice(0, 5), same, ...Object.fromEntries(Object.entries(stats).map(([k, v]) => [k, line(v)])) };
}
```

The survey must also be able to fail: move one key behind its door and see it reported.

- **Locks without a point?** Measure the steps from each key to its door. A key beside its door is no task.
- **All feel the same?** Look at `least` and `most`: if `steps` runs only from 48 to 55, the settings are too narrow. Mix kinds: rooms, then a cave, then few large rooms.
- Look at twelve maps side by side (step 8). Numbers do not see ugliness.

## Step 8: put together

```js
// level.js: tries again with the next part of the seed until a map suits. Same seed, same number of tries, same map.
import { seeded } from "./seed.js"; import { makeRooms } from "./rooms.js"; import { makeCave } from "./caves.js"; import { place } from "./place.js"; import { finish } from "./check.js";
export function makeLevel(seed, depth = 1, { w = 48, h = 32, ...more } = {}) {                // more: settings for place, such as fight: false
  const hard = Math.min(1, (depth - 1) / 10), kind = depth % 3 === 0 ? "cave" : "rooms";
  for (let tries = 1; tries <= 60; tries++) {
    const rng = seeded(`v1:${seed}:${depth}:${tries}`), easy = tries > 40, map = kind === "cave" ? makeCave(rng.part("map"), { w, h }) : makeRooms(rng.part("map"), { w, h, rooms: Math.max(3, Math.round(((7 + 5 * hard) * w * h) / 1536)), max: Math.min(9, h >> 2), loops: depth % 2 });
    const level = place(map, rng.part("things"), { locks: easy || kind === "cave" ? 0 : hard > 0.4 ? 2 : 1, enemies: 4 + Math.round(8 * hard), loot: 4, ...more }); if (level && finish(level).ok) return { ...level, kind, depth, seed, tries };
  }
  return null;                                                                          // the survey shows whether this ever happens
}
export function grow(m, k = 2) {                                                          // every cell becomes k x k cells: wide corridors. Always the last step, after finish
  const w = m.w * k, block = (i) => Array.from({ length: k * k }, (_, n) => (((i / m.w) | 0) * k + ((n / k) | 0)) * w + (i % m.w) * k + (n % k)), one = (i) => block(i)[0], cells = new Uint8Array(w * m.h * k); m.cells.forEach((c, i) => { if (c) for (const j of block(i)) cells[j] = c; });
  return { ...m, w, h: m.h * k, cells, start: one(m.start), exit: one(m.exit), keys: m.keys.map(one), enemies: m.enemies.map(one), loot: m.loot.map(one), doors: m.doors.map(block) };      // a door is now a list of cells
}
export function drawMap(c, m, size = 8, ox = 0, oy = 0) {                                    // for looking at many maps, not for the game
  c.fillStyle = "#1b2238"; c.fillRect(ox, oy, m.w * size, m.h * size); const dot = (i, col, k = 1) => { c.fillStyle = col; c.fillRect(ox + (i % m.w) * size + ((1 - k) * size) / 2, oy + Math.floor(i / m.w) * size + ((1 - k) * size) / 2, size * k, size * k); };
  m.cells.forEach((v, i) => { if (v) dot(i, "#cdd6ee"); }); for (const i of m.loot) dot(i, "#e0a800", 0.7); for (const i of m.enemies) dot(i, "#d33", 0.7); m.doors.forEach((d, n) => { dot(d, ["#7a3cff", "#008f7a"][n % 2]); dot(m.keys[n], ["#7a3cff", "#008f7a"][n % 2], 0.6); }); dot(m.start, "#1b9e3e"); dot(m.exit, "#111");
}
```

- Make the next level while the current one is still being played, or behind the fade between them.
- **Harder** means one thing at a time: more enemies, then a second lock, then longer ways. Not everything with each depth.
- Give something certain: on the first level an easy enemy near the way, every third level a rest.

## Verification

1. **Survey:** 1000 seeds at depth 1, 5 and 10: `bad` is 0 and `same` is 0. Say how many `tries` were needed at most.
2. **It can fail:** a key behind its own door and a closed exit are both reported.
3. **Same everywhere:** seed 42 gives the same map twice, after a reload and in another browser.
4. **Time:** `ms` at most 50 on a slow computer, or make it ahead of time.
5. **In the game:** a simple bot walks the way of `finish` with the real figure and the real collisions, 20 levels. Being stuck in a corridor shows up only here.
6. **Courses:** the bot jumps through 200 courses with the real physics.
7. **Looked at:** twelve maps side by side, for each kind.
8. **Played:** a person plays five in a row and says what was different. NOT CHECKED if nobody did.

## Output format

```markdown
# Random maps: <game>
| Kind | Settings | Seeds | Bad | Steps to the exit (least, usual, most) | Time |
|---|---|---|---|---|---|
Never allowed: <list from step 1, each with its rule in the survey>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- For a level that everybody gets on the same day, use the date as the seed (`daily-challenge`).
- A leaderboard is fair only among players of the same seed.
- Save seed, depth and what was taken, not the whole map (`web-game-save`).
