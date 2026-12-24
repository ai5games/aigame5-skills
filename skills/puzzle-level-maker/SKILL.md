---
name: puzzle-level-maker
description: Generates and checks puzzle levels for a browser game so that every level can be solved, none is a copy and they get harder in a sensible order. Covers a solver for move puzzles (sorting, sliding, pushing, merging), a one-solution check for logic puzzles (number and picture grids), a way to handle big tile-matching boards, four ways to generate, difficulty measured from the solver instead of guessed, duplicate detection, hints and a pack built ahead of time. Use for "make 100 levels", "some levels are impossible", "the difficulty jumps around" or an endless mode. Not for inventing a puzzle idea (`game-ideas`) or for maps in action games.
---

# Puzzle level maker

Asking an AI for "50 levels" gives 50 pictures of levels: some impossible, several the
same, in no real order. A small solver fixes all three. It proves a level can be solved,
measures how hard it is, and gives the game hints for free. So the solver comes first.

## When to use

- A puzzle game that needs many levels, a daily level (`daily-challenge`) or endless play.
- Existing levels that nobody has proved solvable, or that are in the wrong order.

**Not a good fit:** physics puzzles and anything decided by timing (test those with a playing
bot), or fewer than about 10 levels that teach something new each: make those by hand and
only check them with the solver.

## Step 1: which kind

| Kind | The player | Check | Examples |
|---|---|---|---|
| **Move puzzle** | Changes the board step by step until a goal | A way to the goal exists | Colour sorting, sliding blocks, box pushing, lights out |
| **Logic puzzle** | Fills in cells that follow from clues | **Exactly one** solution | Number grids, picture grids, minesweeper-like |

Take the rules from the game itself, as functions without drawing (`game-code-cleanup`).
A second copy of the rules sooner or later disagrees with the game.

## Step 2a: solver for move puzzles

```js
// solve.js: rules = { moves(s), play(s, move) -> new state, done(s), key(s) -> short text }
export function solve(rules, start, { maxStates = 200000 } = {}) {                  // shortest solution
  const seen = new Set([rules.key(start)]); let layer = [{ s: start, from: null, move: null }];
  while (layer.length) {
    const next = [];
    for (const node of layer) {
      if (rules.done(node.s)) { const path = []; for (let n = node; n.from; n = n.from) path.push(n.move); return { status: "solved", path: path.reverse(), states: seen.size }; }
      for (const move of rules.moves(node.s)) {
        const s = rules.play(node.s, move), k = rules.key(s); if (seen.has(k)) continue;
        if (seen.size >= maxStates) return { status: "gave up", states: seen.size };
        seen.add(k); next.push({ s, from: node, move });
      }
    }
    layer = next;
  }
  return { status: "impossible", states: seen.size };
}

// Looks at every reachable position: how long, how narrow, how many traps.
export function measure(rules, start, { maxStates = 100000 } = {}) {
  const index = new Map([[rules.key(start), 0]]), list = [start], out = [], into = [[]];
  for (let i = 0; i < list.length; i++) {
    out[i] = []; if (rules.done(list[i])) continue;
    for (const move of rules.moves(list[i])) {
      const s = rules.play(list[i], move), k = rules.key(s); let j = index.get(k);
      if (j === undefined) { if (list.length >= maxStates) return { status: "gave up" }; j = list.length; index.set(k, j); list.push(s); into.push([]); }
      out[i].push(j); into[j].push(i);
    }
  }
  const left = Array(list.length).fill(Infinity); let layer = [];                   // moves left to the goal, counted backwards
  list.forEach((s, i) => { if (rules.done(s)) { left[i] = 0; layer.push(i); } });
  while (layer.length) { const next = []; for (const j of layer) for (const i of into[j]) if (left[i] === Infinity) { left[i] = left[j] + 1; next.push(i); } layer = next; }
  if (left[0] === Infinity) return { status: "impossible", states: list.length };
  let at = 0, insight = 0, choices = 0;                                             // walk one shortest solution
  while (left[at] > 0) { const good = out[at].filter((j) => left[j] === left[at] - 1); insight += Math.log2(out[at].length / good.length); if (out[at].length > 1) choices++; at = good[0]; }
  return { status: "solved", length: left[0], choices, insight: +insight.toFixed(1), traps: +(left.filter((x) => x === Infinity).length / list.length).toFixed(2), states: list.length };
}
```

- `key` decides the speed. Leave out what does not matter: sort interchangeable tubes or boxes,
  so that equal positions get equal text.
- "Gave up" is not "impossible". Reject such a level, make it smaller or use step 2c; never publish it as fine.
- Moves that cannot matter (pouring a finished colour into an empty tube) can be left out
  of `moves` for the solver, but not if they are the only legal ones in the game.

A complete example, colour sorting:

```js
// sort-rules.js: tubes are arrays from bottom to top, 4 units each
const SIZE = 4, top = (t) => t[t.length - 1], run = (t) => { let n = 0; while (n < t.length && t[t.length - 1 - n] === top(t)) n++; return n; };
const full = (t) => t.length === SIZE && run(t) === SIZE;
export const sortRules = {
  moves(s) {
    const m = []; s.forEach((a, i) => { if (!a.length || full(a)) return; let emptyUsed = false;
      s.forEach((b, j) => { if (i === j || b.length === SIZE || (b.length && top(b) !== top(a))) return;
        if (!b.length) { if (emptyUsed || run(a) === a.length) return; emptyUsed = true; }          // one empty tube is as good as another
        m.push([i, j]); }); });
    return m;
  },
  play(s, [i, j]) { const n = Math.min(run(s[i]), SIZE - s[j].length); return s.map((t, k) => (k === i ? t.slice(0, t.length - n) : k === j ? [...t, ...Array(n).fill(top(s[i]))] : t)); },
  done: (s) => s.every((t) => !t.length || full(t)),
  key: (s) => s.map((t) => t.join()).sort().join("|"),
};
```

## Step 2b: one-solution check for logic puzzles

```js
// logic.js: cells hold a value or null. options(cells, i) -> values the rules still allow in empty cell i.
export function solutions(cells, options, { limit = 2, maxSteps = 200000, rng = null } = {}) {
  const found = [], work = cells.slice(); let steps = 0, guesses = 0;
  (function fill() {
    if (found.length >= limit || steps > maxSteps) return; steps++;
    let at = -1, best = null;
    for (let i = 0; i < work.length; i++) if (work[i] === null) { const o = options(work, i); if (!best || o.length < best.length) { at = i; best = o; if (o.length < 2) break; } }
    if (at < 0) { found.push(work.slice()); return; }
    if (best.length > 1) guesses++;
    if (rng) { best = best.slice(); for (let i = best.length - 1; i > 0; i--) { const j = Math.floor(rng() * (i + 1)); [best[i], best[j]] = [best[j], best[i]]; } }
    for (const v of best) { work[at] = v; fill(); } work[at] = null;
  })();
  return { count: found.length, found, guesses, gaveUp: steps > maxSteps };          // count 1 and not gaveUp: exactly one solution
}
// Start from a finished grid and remove clues while the solution stays the only one.
export function carve(full, options, rng, { keep = 0 } = {}) {
  const cells = full.slice(), order = cells.map((_, i) => i); let clues = cells.length;
  for (let i = order.length - 1; i > 0; i--) { const j = Math.floor(rng() * (i + 1)); [order[i], order[j]] = [order[j], order[i]]; }
  for (const i of order) { if (clues <= keep) break; const v = cells[i]; cells[i] = null; const r = solutions(cells, options); if (r.count !== 1 || r.gaveUp) cells[i] = v; else clues--; }
  return cells;
}
```

A full random grid is `solutions(emptyCells, options, { limit: 1, rng }).found[0]`.
`options` may only rule out values that are really impossible: too strict, and the check
misses second solutions.

`guesses: 0` means one simple rule solves the whole puzzle: easy. People should never have to
guess, so list the techniques the game teaches and keep levels that those techniques solve.

## Step 2c: boards too big to search completely

Tile-matching games with 100 or more pieces have more positions than any computer can visit: `solve`
and `measure` give up on every level. Three things replace them: a search that keeps only the most
promising positions, a bot that plays many games, and a deal built along its own solution (step 3).

```js
// big.js: for boards with too many positions to look at all of them. rules also has cost(s): a guess, lower is closer to the goal.
export function findWay(rules, start, { width = 200, maxSteps = 2000 } = {}) {      // finds a way, not the shortest one
  let layer = [{ s: start, from: null, move: null }], states = 1;
  for (let step = 0; step <= maxSteps && layer.length; step++) {
    const seen = new Set(), next = [];
    for (const node of layer) {
      if (rules.done(node.s)) { const path = []; for (let n = node; n.from; n = n.from) path.push(n.move); return { status: "solved", path: path.reverse(), states }; }
      for (const move of rules.moves(node.s)) { const s = rules.play(node.s, move), k = rules.key(s); if (!seen.has(k)) { seen.add(k); next.push({ s, from: node, move, cost: rules.cost(s) }); } }
    }
    states += next.length; layer = next.sort((a, b) => a.cost - b.cost).slice(0, width);   // only the most promising go on
  }
  return { status: "gave up", states };                                             // never "impossible": the way may be among those left out
}
// How often a playing bot wins. bot(s, moves, rng) -> move
export function winRate(rules, start, bot, games, rng, maxTurns = 5000) {
  let wins = 0;
  for (let g = 0; g < games; g++) { let s = start, m, t = 0; while (!rules.done(s) && t++ < maxTurns && (m = rules.moves(s)).length) s = rules.play(s, bot(s, m, rng)); if (rules.done(s)) wins++; }
  return wins / games;
}
```

- `cost` is a few lines. For a game where three equal tiles clear from a basket of 7: 2 points per tile in
  the basket, less for a pair, plus how deep the missing partners are buried. Try it on 20 levels and
  raise `width` until the number of solved levels stops growing.
- When `findWay` gives up, nothing is proven either way: reject the level, but do not call it impossible.
- Two bots tell more than one. **Casual** takes the obvious move and picks at random otherwise; **careful** tries each
  move and takes the lowest `cost`. If careful rarely wins, the level is luck. If casual always wins, it is a warm-up.

## Step 3: generate

| Way | How | Good for |
|---|---|---|
| **Random, then check** | Shuffle the pieces, run `solve` | Sorting, small boards. Most candidates pass |
| **Backwards** | Start at the goal, make random reverse moves | Pushing, sliding. Always solvable, often shorter than it looks: measure anyway |
| **Carve** | Finished grid, remove clues | Logic puzzles |
| **Along a way out** | Clear the empty layout, hand out pictures on the way | Tile matching, mahjong-like boards |

**Along a way out.** For tile games, do not shuffle and hope. Take the empty layout, clear it in a random
order, and hand out the pictures in that order so that the basket never overflows. Every deal can then be won, and `way`
is the proof: play it through the game's own rules.

```js
// deal.js: clears a tile board in a random order and hands out the pictures on the way, so that a way out exists.
// free(gone) -> tiles that can be taken; gone[i] is true for taken tiles. pictures: one entry per set of 3.
export function dealAlongWay({ count, free, pictures, basket = 7, rng }) {
  if (pictures.length * 3 !== count) throw new Error("needs one picture for every 3 tiles");
  const gone = Array(count).fill(false), picture = Array(count).fill(null), way = [], left = new Map(), held = new Map(), any = (l) => l[Math.floor(rng() * l.length)];
  for (const p of pictures) left.set(p, (left.get(p) || 0) + 3);
  for (let i = 0; i < count; i++) {
    const tiles = free(gone); if (!tiles.length) throw new Error("no free tile: check the layout");
    const n = [...held.values()].reduce((a, b) => a + b, 0), pair = [...held].filter(([, k]) => k === 2).map(([p]) => p), fresh = [...left.keys()].filter((p) => left.get(p) && !held.has(p));
    const mayStart = fresh.length && (n + 1 < basket - 1 || (n + 1 === basket - 1 && pair.length)), mayWait = n + 1 < basket;   // always keep room to finish a set
    const p = !held.size || (mayStart && rng() < 0.5) ? any(fresh) : any(mayWait ? [...held.keys()] : pair);
    const t = any(tiles); gone[t] = true; picture[t] = p; way.push(t); left.set(p, left.get(p) - 1);
    const k = (held.get(p) || 0) + 1; if (k === 3) held.delete(p); else held.set(p, k);
  }
  return { picture, way };
}
```

Measured on a real game (105 to 240 tiles, basket of 7), average of 8 deals per level:

| Deal | Careful bot wins, levels 1 to 6 | Casual bot wins |
|---|---|---|
| Shuffled, 20 to 40 pictures (the original) | 50, 10, 10, 6, 0, 8% | 26, 0, 0, 1, 0, 0% |
| Along a way out, same pictures | 94, 73, 58, 65, 79, 71% | 43, 27, 16, 17, 10, 8% |
| Along a way out, 12 pictures | 98, 96, 100, 96, 92, 98% | 64, 67, 73, 73, 57, 78% |

**The number of different pictures sets the difficulty**, far more than the number of tiles or layers.

Every generator takes a seeded `rng`, so a level can be made again from its number:

```js
// make.js
export const seeded = (n) => () => { n = (n + 0x6d2b79f5) | 0; let t = Math.imul(n ^ (n >>> 15), 1 | n); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
// make(rng, i) -> level | rate(level) -> { status, score } | sameAs(level) -> text equal for levels that feel the same
export function makePack({ make, rate, sameAs, count, tries = count * 20, seed = 1 }) {
  const seen = new Set(), pool = [], rejected = { impossible: 0, "gave up": 0, copy: 0 };
  for (let i = 0; i < tries; i++) {
    const level = make(seeded(seed * 1000003 + i), i), k = sameAs(level); if (seen.has(k)) { rejected.copy++; continue; } seen.add(k);
    const r = rate(level); if (r.status !== "solved") { rejected[r.status] = (rejected[r.status] || 0) + 1; continue; }   // own reasons, such as "too hard", are counted too
    pool.push({ level, ...r, seed: seed * 1000003 + i });
  }
  if (pool.length < count) throw new Error(`only ${pool.length} good levels in ${tries} tries`);
  pool.sort((a, b) => a.score - b.score);
  const levels = Array.from({ length: count }, (_, n) => {                           // easy to hard, every 5th level a breather
    const p = count > 1 ? n / (count - 1) : 0, rest = n % 5 === 4 && n < count - 1 ? 0.15 : 0;
    return Math.round(Math.max(0, p - rest) * (pool.length - 1));
  });
  const used = new Set(); return { rejected, pool: pool.length, levels: levels.map((i) => { let j = i; for (let d = 1; used.has(j); d++) j = !used.has(i - d) && i - d >= 0 ? i - d : i + d < pool.length && !used.has(i + d) ? i + d : j; used.add(j); return pool[j]; }) };
}
```

`sameAs`: rename colours in the order they appear, and take the smallest text among the
rotations and mirror images that the rules treat as equal.

## Step 4: difficulty

`score` for a move puzzle, as a start: `insight + 0.5 * choices + 10 * traps`.

| Number | Meaning | Feels like |
|---|---|---|
| `length` | Moves in the shortest solution | Long, not necessarily hard |
| `insight` | How rarely the right move is among the possible ones, summed up | The real difficulty |
| `traps` | Share of positions from which the level is lost | Frustration, unless undo is free |
| `guesses` (logic) | Places where the simple rule is not enough | Needs a new technique |

For big boards `score` is `1 - winRate(casual)`. Give each level a band, such as 70 to 90% for the first and
15 to 30% for the last, and let `rate` return `{ status: "too hard" }` or `"too easy"` outside it.
A time limit is difficulty as well: divide it by the number of moves. Under 2 seconds per move is a race, not a puzzle.

The formula is a guess until people have played. Let 5 people play 10 levels, note time and
restarts, and compare the order. Where they disagree, people are right: change the weights.

- The first 5 levels teach: one new idea each, made by hand, solvable in under 30 seconds.
- Add one thing at a time: more colours **or** fewer empty tubes, not both.
- If the top 10% of the pool is not harder than the middle, the board is too small. Grow it.

## Step 5: ship a pack, not a generator

Run the maker in Node or a test page, look at the result, and save the levels as JSON with
`seed`, `length` and `score`. Players get checked levels at once, and an edit to the
generator cannot change a level someone is playing. For endless mode generate the next level in a
worker while the current one is played, with a finished pack as the fallback.

**Hints:** run `solve` from the player's current position and show the first move. If it says
"impossible", say that this position is lost and offer undo. That is more useful than a hint. `findWay` can only say
"no hint found", never "lost".

**Stars or par:** the shortest solution is par. Three stars at par + 20%, not at exactly par.

## Verification

1. **Layout does not depend on the screen.** Store rows, columns and layers, not pixels measured from the page: otherwise a phone gets another puzzle than the one that was checked. Open the biggest level at 360 pixels wide and count the pieces outside the board: one piece nobody can reach makes a proven level impossible. Shrink the whole board instead of cutting it off.
2. **Solver is right:** three levels solved by hand, one that is known to be impossible, one already solved (0 moves).
3. **Replay:** play every stored solution through the **game's own** rules. Each one ends in the win screen's condition.
4. **All levels:** 0 impossible, 0 "gave up", 0 copies, and for logic puzzles exactly 1 solution each.
5. **Same seed, same level,** twice in a row.
6. **Curve:** print the scores in order. Rising overall, with the breathers visible.
7. **Look at 10 levels** in the game, from start, middle and end. Play three to the end.

## Output format

```markdown
# Level pack: <game name>
Kind: move / logic | Generator: <way> | Seed: <n> | Tried: <n> | Rejected: impossible <n>, gave up <n>, copies <n>
| Level | Size | Shortest | Insight | Traps | Score |
|---|---|---|---|---|---|
Difficulty checked with people: yes (<n>) / no
Not checked: <item, reason>
```

## Publishing on AI Game5

- Put the pack in the upload as a `.json` or `.js` file with a relative path.
- For a leaderboard use one measure for the whole pack, such as total stars, or one fixed level per board.
