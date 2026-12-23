---
name: puzzle-level-maker
description: Generates and checks puzzle levels for a browser game so that every level can be solved, none is a copy and they get harder in a sensible order. Covers a solver for move puzzles (sorting, sliding, pushing, merging), a one-solution check for logic puzzles (number and picture grids), three ways to generate, difficulty measured from the solver instead of guessed, duplicate detection, hints and a pack built ahead of time. Use for "make 100 levels", "some levels are impossible", "the difficulty jumps around" or an endless mode. Not for inventing a puzzle idea (`game-ideas`) or for maps in action games.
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
- "Gave up" is not "impossible". Reject such a level or make it smaller; never publish it as fine.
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

## Step 3: generate

| Way | How | Good for |
|---|---|---|
| **Random, then check** | Shuffle the pieces, run `solve` | Sorting, small boards. Most candidates pass |
| **Backwards** | Start at the goal, make random reverse moves | Pushing, sliding. Always solvable, often shorter than it looks: measure anyway |
| **Carve** | Finished grid, remove clues | Logic puzzles |

Every generator takes a seeded `rng`, so a level can be made again from its number:

```js
// make.js
export const seeded = (n) => () => { n = (n + 0x6d2b79f5) | 0; let t = Math.imul(n ^ (n >>> 15), 1 | n); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
// make(rng, i) -> level | rate(level) -> { status, score } | sameAs(level) -> text equal for levels that feel the same
export function makePack({ make, rate, sameAs, count, tries = count * 20, seed = 1 }) {
  const seen = new Set(), pool = [], rejected = { impossible: 0, "gave up": 0, copy: 0 };
  for (let i = 0; i < tries; i++) {
    const level = make(seeded(seed * 1000003 + i), i), k = sameAs(level); if (seen.has(k)) { rejected.copy++; continue; } seen.add(k);
    const r = rate(level); if (r.status !== "solved") { rejected[r.status]++; continue; }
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
"impossible", say that this position is lost and offer undo. That is more useful than a hint.

**Stars or par:** the shortest solution is par. Three stars at par + 20%, not at exactly par.

## Verification

1. **Solver is right:** three levels solved by hand, one that is known to be impossible, one already solved (0 moves).
2. **Replay:** play every stored solution through the **game's own** rules. Each one ends in the win screen's condition.
3. **All levels:** 0 impossible, 0 "gave up", 0 copies, and for logic puzzles exactly 1 solution each.
4. **Same seed, same level,** twice in a row.
5. **Curve:** print the scores in order. Rising overall, with the breathers visible.
6. **Look at 10 levels** in the game, from start, middle and end. Play three to the end.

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
