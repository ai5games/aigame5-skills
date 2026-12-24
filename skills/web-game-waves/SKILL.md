---
name: web-game-waves
description: Builds the waves of enemies in a browser game, such as an arena shooter, a survival game, tower defence or a defended base, in plain JavaScript without an engine. Covers how much a wave may cost, measuring how dangerous each enemy really is, introducing new enemies one at a time, waves that rise and let up, groups from different sides, a spawner that never drops enemies, never leaves the player waiting and never gets stuck on the last hidden one, fair places to appear, endless mode, and a survey that plays every wave many times and finds the ones that are too hard, too easy or too long. Use for "add waves", "spawn enemies", "wave 7 is impossible", "all waves feel the same", "enemies appear on top of me" or "endless mode". Not for bosses, for the way enemies move (`computer-opponent`), or for balancing weapons and prices (`game-balance`).
---

# Web game waves

"Ten more enemies each time" gives waves that differ only in length. Good waves ask something new every time, let the player breathe in
between, and are played by a program before a person has to find out that number 7 cannot be won.

## When to use

- Enemies come in batches: arena, survival, tower defence, defending something, a shooter that scrolls.
- Existing waves are dull, unfair, jump in difficulty or never end because one enemy hides somewhere.

**Not a good fit:** enemies stand in a level that the player walks through (`web-game-random-maps`), or there is a single opponent.

## Step 1: a table of enemies

| Kind | Asks the player to | Threat | From wave | At most in one wave |
|---|---|---|---|---|
| Walker | aim and keep a distance | 1 | 1 | |
| Runner | react at once | measure | 3 | |
| Shooter | keep moving, find cover | measure | 5 | 6 |
| Tank | choose the target | measure | 8 | 3 |

Four kinds that ask for different things are worth more than ten that only differ in health. A kind without an answer in the second column can go.
**Threat** is what one of them costs the player compared with a walker. Guess first, measure in step 5: guesses are often wrong by a factor of two.

## Step 2: make a wave

```js
// waves.js: the same seed and number always give the same wave
export function rng(text) { let h = 1779033703 ^ text.length; for (const c of text) h = Math.imul(h ^ c.charCodeAt(0), 3432918353), h = (h << 13) | (h >>> 19); return () => { h = (h + 0x6d2b79f5) | 0; let t = Math.imul(h ^ (h >>> 15), 1 | h); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; }; }
export const RULES = { base: 6, step: 0.3, beat: [1, 1.15, 1.35, 0.75], pace: 0.9, gap: [0.25, 0.85], sides: 4, crowd: 60 };   // beat: rise, rise, peak, breathe. pace: seconds that one threat takes a player. gap: seconds between two of a group
export function makeWave(n, kinds, seed = "waves", rules = {}) {                              // kinds = { walker: { threat: 1, from: 1 }, tank: { threat: 5, from: 8, most: 3 } }
  const R = { ...RULES, ...rules }, r = rng(`${seed}/${n}`), known = Object.entries(kinds).filter(([, k]) => k.from <= n), fresh = known.find(([, k]) => k.from === n && n > 1)?.[0] ?? null; if (!known.length) throw new Error(`no kind of enemy for wave ${n}`);
  let budget = R.base * (1 + (n - 1) * R.step) * (fresh ? 0.8 : R.beat[(n - 1) % R.beat.length]); const groups = [], used = {}; let at = 0, left = budget, side = Math.floor(r() * R.sides);
  const add = (kind, money, gap) => {
    const k = kinds[kind], room = (k.most ?? Infinity) - (used[kind] ?? 0), count = Math.min(room, Math.max(1, Math.round(money / k.threat))); if (count < 1 || room < 1) return false;
    used[kind] = (used[kind] ?? 0) + count; left -= count * k.threat; groups.push({ at: +at.toFixed(2), kind, count, gap, side }); at += Math.max(2, count * k.threat * R.pace); side = (side + 1 + Math.floor(r() * (R.sides - 1))) % R.sides; return true;
  };
  if (fresh) { add(fresh, kinds[fresh].threat, 0); at += 2; }                                  // a new kind comes first, alone, and once
  const parts = Math.min(4, 2 + Math.floor(n / 4)), share = parts === 2 ? [0.4, 0.6] : parts === 3 ? [0.25, 0.3, 0.45] : [0.2, 0.2, 0.25, 0.35], whole = left;   // the last group is the largest
  let before = null; share.forEach((s, i) => {
    const fit = known.map(([name]) => name).filter((k) => (kinds[k].most ?? Infinity) > (used[k] ?? 0) && kinds[k].threat <= whole * s * 1.5), pool = fit.length > 1 ? fit.filter((k) => k !== before) : fit.length ? fit : [known[0][0]];
    const lead = fresh && i === parts - 1 && pool.includes(fresh) ? fresh : pool[Math.floor(r() * pool.length)]; before = lead; add(lead, whole * s, +(R.gap[0] + r() * (R.gap[1] - R.gap[0])).toFixed(2));
  });
  const cheap = known.reduce((a, b) => (kinds[b[0]].most === undefined && (kinds[a[0]].most !== undefined || kinds[b[0]].threat < kinds[a[0]].threat) ? b : a))[0]; if (left >= kinds[cheap].threat * 0.5) add(cheap, left, R.gap[0]);
  const total = groups.reduce((s, g) => s + g.count, 0); let strength = 1; if (total > R.crowd) { strength = total / R.crowd; for (const g of groups) g.count = Math.max(1, Math.floor(g.count / strength)); }   // late waves: stronger, not endlessly more
  return { n, fresh, strength: +strength.toFixed(2), groups, threat: +(groups.reduce((s, g) => s + g.count * kinds[g.kind].threat, 0) * strength).toFixed(1), count: groups.reduce((s, g) => s + g.count, 0) };
}
```

- Waves made by hand have the same shape: write `groups` yourself for the first five and let the function make the rest. The first minutes decide who stays.
- **Endless** is the same call with ever larger `n`. `strength` multiplies the health of each enemy: health only, never damage or speed, or a hit suddenly kills without warning.
- In tower defence `side` is the number of the entrance.

## Step 3: let them come

```js
// spawner.js: brings one wave after the other. Runs on the time of the game, so it stands still in the pause menu
export function createSpawner({ wave, spawn, alive, most = 40, rest = 8, impatient = 12, on = () => {} }) {   // spawn(kind, side, strength) returns false when there is no fair place now; alive() = number of living enemies
  let n = 0, now = null, state = "rest", clock = 0, wait = rest, queue = [], few = 0, called = false;
  const begin = () => { now = wave(++n); clock = 0; few = 0; called = false; state = "fight"; queue = now.groups.flatMap((g) => Array.from({ length: g.count }, (_, i) => ({ at: g.at + i * g.gap, kind: g.kind, side: g.side }))).sort((a, b) => a.at - b.at); on("start", now); };
  return {
    get state() { return state; }, get n() { return n; }, get wait() { return state === "rest" ? wait : 0; }, get left() { return queue.length + alive(); },
    next() { if (state === "rest") { on("early", { n: n + 1, saved: wait }); wait = 0; begin(); } },                    // the button "Bring them on"
    from(k) { n = k - 1; now = null; queue = []; state = "rest"; wait = rest; },                                        // after loading: the wave starts again from its beginning
    tick(dt) {
      if (state === "rest") { wait -= dt; if (wait <= 0) begin(); return; }
      clock += dt; let there = alive(); if (!there && queue.length && queue[0].at > clock + 1) clock = queue[0].at - 1;       // all defeated: the next group comes now, not in ten seconds
      for (let i = 0, tries = 0; i < queue.length && queue[i].at <= clock && there < most && tries < 8; ) { tries++; const q = queue[i]; if (spawn(q.kind, q.side, now.strength) === false) i++; else { queue.splice(i, 1); there++; } }   // no room: stays in the queue
      if (queue.length) return; there = alive();
      if (!there) { state = "rest"; wait = rest; on("clear", now); return; }
      if (there <= 3) { few += dt; if (few > impatient && !called) { called = true; on("last", there); } }              // the last ones hide: show or call them
    },
  };
}
```

- `on("last")`: draw arrows to them (`web-game-minimap`, step 4) or let them run straight to the player. Nobody likes to look for the last one for a minute.
- `on("start")` with `fresh`: name and picture of the new kind for two seconds, without stopping the game.
- The rest between waves is for shopping, repairing and breathing: 6 to 12 seconds, with a button to go on earlier.
- Save only the number of the wave, not the middle of a fight.

## Step 4: where they appear

```js
// place.js: a fair place. view = what the player sees, world = the whole field, both { x, y, w, h }. free(x, y) = can an enemy stand there and get to the player?
export function fairPlace({ view, world, player, side, sides = [0, 1, 2, 3], free = () => true, random = Math.random, margin = 40, near = 200 }) {
  const inside = (x, y, b, m = 0) => x >= b.x - m && x <= b.x + b.w + m && y >= b.y - m && y <= b.y + b.h + m, ok = (x, y) => inside(x, y, world) && Math.hypot(x - player.x, y - player.y) >= near && free(x, y);
  for (const s of [side, (side + 1) % 4, (side + 3) % 4, (side + 2) % 4].filter((s) => sides.includes(s))) for (let i = 0; i < 12; i++) {        // 0 top, 1 right, 2 below, 3 left: first the side that was planned
    const out = margin * (1 + random()), a = random(), x = s === 1 ? view.x + view.w + out : s === 3 ? view.x - out : view.x + a * view.w, y = s === 0 ? view.y - out : s === 2 ? view.y + view.h + out : view.y + a * view.h; if (ok(x, y)) return { x, y, warn: 0 };
  }
  if (sides.length === 4) for (let i = 0; i < 40; i++) { const x = world.x + random() * world.w, y = world.y + random() * world.h; if (ok(x, y)) return { x, y, warn: inside(x, y, view) ? 0.9 : 0 }; }   // whole field on the screen: with a mark on the ground first
  return null;                                                                                       // no fair place: try again later
}
```

When `warn` is above 0, draw a mark on the ground for that many seconds and let the enemy appear only then. During that time it counts for `alive()`, or the wave ends too early.
Flying enemies need no `free`. For walkers it has to ask whether there is a way: a flood fill from the player, renewed twice a second, is enough.

## Step 5: let a program play them

The game needs a version without drawing and sound that can be called step by step: move its rules into a module of their own that reports events (`on("hurt")`) instead of drawing. It is the same code as in the game, not a copy with other numbers.

```js
// survey.js: play(wave, { seed, skill }) plays ONE wave with full health and returns { won, seconds, lost }. lost = share of the health, 0 to 1 (1 = defeated). skill = 0 clumsy, 1 good
const mid = (a) => a.slice().sort((x, y) => x - y)[a.length >> 1], mean = (a) => a.reduce((s, x) => s + x, 0) / a.length;
export function threats(kinds, play, { runs = 40, first = Object.keys(kinds)[0], many = 24 } = {}) {   // how much each kind costs, compared with the first
  let gap = 0.8; const cost = (kind, count) => mean(Array.from({ length: runs }, (_, i) => play({ n: 0, strength: 1, groups: [{ at: 0, kind, count, gap, side: i % 4 }] }, { seed: "threat" + i, skill: 0.5 }).lost));
  while (cost(first, many) < 0.3 && gap > 0.02) gap /= 1.4; const goal = cost(first, many), out = {};      // closer together until a group of the first kind hurts. Then: how many of the others, just as close, hurt as much?
  if (goal < 0.1) throw new Error(`${many} x ${first} do no harm however close they come: can the player simply ignore them?`);
  for (const kind of Object.keys(kinds)) { if (kind === first) { out[kind] = 1; continue; } let lo = 0, hi = 1; while (cost(kind, hi) < goal && hi < 200) { lo = hi; hi *= 2; } while (hi - lo > 1) { const m = (lo + hi) >> 1; if (cost(kind, m) < goal) lo = m; else hi = m; } const a = lo ? cost(kind, lo) : 0, b = cost(kind, hi); out[kind] = +(many / (lo + (b > a ? Math.min(1, Math.max(0, (goal - a) / (b - a))) : 1) * (hi - lo) || 1)).toFixed(2); }
  return { threat: out, gap: +gap.toFixed(3) };
}
export function survey(make, play, { waves = 20, runs = 20, longest = 90 } = {}) {
  const rows = [], problems = [];
  for (let n = 1; n <= waves; n++) {
    const w = make(n), at = (skill) => Array.from({ length: runs }, (_, i) => play(w, { seed: `${n}/${i}`, skill })), weak = at(0.2), good = at(0.9), won = (a) => a.filter((x) => x.won).length / runs;
    rows.push({ n, threat: w.threat, count: w.count, fresh: w.fresh ?? "", weakWon: won(weak), goodWon: won(good), weakLost: +mean(weak.map((x) => x.lost)).toFixed(2), goodLost: +mean(good.map((x) => x.lost)).toFixed(2), seconds: Math.round(mid(good.map((x) => x.seconds))) });
  }
  rows.forEach((r, i) => {
    const near = rows.slice(Math.max(0, i - 3), i).map((x) => x.goodLost), usual = near.length ? Math.max(...near) : 0;
    if (r.n <= 3 && r.weakWon < 0.9) problems.push(`wave ${r.n}: beginners lose ${Math.round((1 - r.weakWon) * 100)} % of the time`);
    if (r.goodWon < 0.5) problems.push(`wave ${r.n}: even good players mostly lose`); else if (i && r.goodLost > usual * 2 + 0.1) problems.push(`wave ${r.n}: a jump, costs ${r.goodLost} after at most ${usual}`);
    if (r.weakLost < 0.02 && r.n > 3) problems.push(`wave ${r.n}: harmless even for beginners`); if (r.seconds > longest) problems.push(`wave ${r.n}: lasts ${r.seconds} s`);
  });
  return { rows, problems };
}
```

**The skill of the bot** is its reaction time and its aim: 0.5 seconds and 15 degrees off at 0, 0.12 seconds and 2 degrees at 1. It must not know anything that a player cannot see.

The threat of a kind depends on how many come at once, so the number is an average, not a law: with it, waves that cost the same are roughly equally hard. If health is carried over from wave to wave, let `play` start with what is usually left.

**Upgrades:** give the bot in wave `n` the weapon that an average player owns by then. Without it every late wave looks impossible.

**The bot has to be as bad as people are.** A program that only reacts late still dodges perfectly. Let it overlook something now and then (at skill 0 every second danger, at 1 none). Then play wave 5 yourself three times: if you lose twice as much as the bot at 0.5, make it worse.

In order: measure `threats`, put them into the table, run `survey`, change `base` and `step` (and `pace` and `gap`, see below) until the beginners' curve starts gently and good players lose between a third and two thirds of their health at the peaks. Then play it yourself: the program finds what is unfair, not what is dull.

**Scrolling shooters and every game in which enemies pass by:** what counts there is how close together they come, not how many there are. With the usual rules everything is harmless. Take `{ sides: 1, pace: 0.2, gap: [0.08, 0.3] }`, `sides: [0]` in `fairPlace`, a `world` that reaches beyond the picture, and remove enemies that have flown past, or the wave never ends.

## Step 6: put together

```js
const make = (n) => byHand[n] ?? makeWave(n, KINDS, seed);
const spawner = createSpawner({ wave: make, alive: () => enemies.length + marks.length,
  spawn(kind, side, strength) { const p = fairPlace({ view: camera, world, player, side, free: reachable }); if (!p) return false; if (p.warn) marks.push({ ...p, kind, strength }); else enemies.push(newEnemy(kind, p, strength)); },
  on(what, w) { if (what === "start") hud.say(`Wave ${w.n}`, w.fresh); if (what === "clear") save(w.n); if (what === "last") enemies.forEach((e) => (e.shown = true)); } });
function update(dt) { if (paused) return; spawner.tick(dt); /* marks count down and turn into enemies */ }
```

## Verification

1. **Every wave** from 1 to 200 for 20 seeds: at least one group, no kind before its time, `most` kept, never more than `crowd` enemies, a new kind first and alone.
2. **The curve:** `threat` goes up and down with the beat, and every peak is higher than the one before (a wave that introduces a new kind is lower on purpose). Two waves with the same seed are equal.
3. **Nothing lost:** as many `spawn` calls succeed as the wave has enemies, also with `most: 3` and with a `spawn` that refuses half of the time.
4. **No waiting, no getting stuck:** when all are defeated the next ones come within 1.5 seconds. The wave ends when the last one is gone, and `last` is reported once.
5. **Fair places:** 1000 of them: none closer than `near`, none inside the picture without a warning, none in a wall. In a corner of the world too.
6. **Pause:** while `tick` is not called nothing moves on, and after a hidden tab the whole wave does not arrive at once (limit `dt` to 0.1).
7. **Survey** has no problems left, or each one is wanted and explained. The table belongs in the report.
8. **People:** three players, which wave did they lose in, and did they know why? NOT CHECKED if nobody played.

## Output format

```markdown
# Waves: <game>
| Kind | Asks for | Threat (measured) | From | At most in one wave |
|---|---|---|---|---|
| Wave | Threat | Enemies | New | Beginner lost | Good player lost | Seconds |
|---|---|---|---|---|---|---|
Changed after the survey: <...>. Bot: <reaction, aim, weapon by wave>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- A leaderboard for endless mode: the number of the wave first, the time second. Use the same seed for everybody on one day (`daily-challenge`).
- On a phone the picture is smaller, so there is less time to react: run `fairPlace` with the size of the phone and lower `most`.
