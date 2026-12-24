---
name: computer-opponent
description: Adds a computer player to a turn-based browser game such as a board, card, dice or tile game, with no server and no AI service. Covers writing the rules as plain functions, look-ahead search for open games, playouts for games with luck or hidden cards, difficulty levels that make human-looking mistakes, proof that it never peeks at hidden cards, a worker so the page never freezes, and a tournament that measures whether each level is really stronger. Use for "add an AI opponent", "the bot is too dumb or too hard" or "the game freezes while the computer thinks". Not for enemies in action games.
---

# Computer opponent

A good computer player is not the strongest one. It answers quickly, plays by the rules,
loses to beginners on Easy, and never makes a move that looks broken. This skill builds that
from three small parts: the rules as plain functions, a search, and a choice of level.

## When to use

- Turn-based games for 2 or more players where nobody else is around to play.
- An existing bot that plays random moves, freezes the page, or seems to cheat.

**Not a good fit:** real-time enemies (use state machines and steering), puzzles for one
player, or word and trivia games, where a difficulty is a chance to know the answer.

## Pick the method

| Game | Use | Examples |
|---|---|---|
| Two players, no luck, nothing hidden | `lookAhead` | Connect four, checkers, reversi, gomoku on a small board |
| Luck, hidden cards, or more than two players | `playouts` | Card games, dice games, Ludo, dominoes |
| Two open players, but no idea how to judge a position | `playouts` | New or unusual rules |
| A few plain rules already play well | Write them as `quick`, set `simple: true`; levels differ in what they remember | Memory (pairs), match-and-collect games |

Do not call a language model for moves: it is slow, costs money per turn, and plays illegal moves.

## Step 1: rules as plain functions

The search plays thousands of imaginary games, so the rules must run without the screen.
Pull them out of the drawing and input code first (`game-code-cleanup`), and let the
real game use the same functions.

| Function | Returns |
|---|---|
| `turn(s)` | Whose turn: 0, 1, 2... The same player may move twice in a row |
| `moves(s)` | All legal moves; never empty before the end (add a "pass" move if the rules allow it) |
| `play(s, move, rng)` | A **new** state. Never changes `s`. All luck comes from `rng` |
| `result(s)` | `null`, or one number per player: 1 win, 0.5 draw, 0 loss |
| `estimate(s, me)` | `lookAhead` only: a guess from 0.05 to 0.95 how well `me` stands |
| `deal(s, me, rng)` | Hidden cards only: a copy where everything `me` cannot see is dealt again at random |
| `sees(s)` | Only when a move turns up something unknown in the middle of a turn: short text for what is now visible, such as the first card in a memory game |
| `quick(s, legal, rng)` | A cheap, sensible move from a few rules. Speeds up `playouts`, or is the whole player with `simple: true` |
| `forget(s, memory, rng)` | Games of remembering: a copy where each shown card is still known with chance `memory` |

States and moves are plain data (numbers, strings, arrays, objects), so that they can be sent to a worker.

A complete example, connect four:

```js
// rules.js
const W = 7, H = 6, LINES = [];
for (let y = 0; y < H; y++) for (let x = 0; x < W; x++) for (const [dx, dy] of [[1, 0], [0, 1], [1, 1], [1, -1]])
  if (x + dx * 3 < W && y + dy * 3 < H && y + dy * 3 >= 0) LINES.push([0, 1, 2, 3].map((i) => (y + dy * i) * W + x + dx * i));
export const start = () => ({ cells: Array(W * H).fill(-1), next: 0 });
export const rules = {
  turn: (s) => s.next,
  moves: (s) => [3, 2, 4, 1, 5, 0, 6].filter((x) => s.cells[x] === -1),             // centre first: good moves first make the search faster
  play(s, x) { const cells = s.cells.slice(); let y = H - 1; while (cells[y * W + x] !== -1) y--; cells[y * W + x] = s.next; return { cells, next: 1 - s.next }; },
  result(s) {
    for (const [a, b, c, d] of LINES) { const p = s.cells[a]; if (p !== -1 && p === s.cells[b] && p === s.cells[c] && p === s.cells[d]) return p === 0 ? [1, 0] : [0, 1]; }
    return s.cells.includes(-1) ? null : [0.5, 0.5];
  },
  estimate(s, me) {                                                                 // lines that only one side can still complete
    let sum = 0;
    for (const l of LINES) { let mine = 0, his = 0; for (const i of l) if (s.cells[i] === me) mine++; else if (s.cells[i] !== -1) his++; if (!his) sum += mine * mine; else if (!mine) sum -= his * his; }
    return 0.5 + 0.45 * Math.tanh(sum / 30);
  },
};
```

## Step 2: the search

```js
// search.js: both functions return every legal move with a score from 0 (loses) to 1 (wins), best first.
export function lookAhead(game, state, { depth = 6, timeMs = 1500, now = () => performance.now() } = {}) {
  const me = game.turn(state), stopAt = now() + timeMs, STOP = {}; let nodes = 0, list = null;
  function value(s, left, low, high, ply) {
    if ((++nodes & 127) === 0 && list && now() > stopAt) throw STOP;
    const end = game.result(s);
    if (end) return 0.5 + (end[me] - 0.5) * (1 - ply * 0.001);                      // win soon, lose late
    if (left === 0) return game.estimate(s, me);
    const mine = game.turn(s) === me; let best = mine ? -1 : 2;
    for (const m of game.moves(s)) {
      const v = value(game.play(s, m), left - 1, low, high, ply + 1);
      if (mine) { best = Math.max(best, v); low = Math.max(low, v); } else { best = Math.min(best, v); high = Math.min(high, v); }
      if (low >= high) break;                                                       // the other side would never allow this
    }
    return best;
  }
  for (let d = 1; d <= depth; d++) {                                                // deeper and deeper, keep the last finished round
    try { list = (list ? list.map((x) => x.move) : game.moves(state)).map((move) => ({ move, score: value(game.play(state, move), d - 1, -1, 2, 1) })).sort((a, b) => b.score - a.score); }
    catch (e) { if (e !== STOP) throw e; break; }
  }
  return list;
}

export function playouts(game, state, { count = 2000, timeMs = 1500, rng = Math.random, explore = 0.7, maxTurns = 300, now = () => performance.now() } = {}) {
  const me = game.turn(state), stopAt = now() + timeMs, id = (m) => (typeof m === "object" ? JSON.stringify(m) : m);
  const root = { n: 0, kids: new Map() }, any = (l) => l[Math.floor(rng() * l.length)];
  for (let i = 0; i < count && (i < 50 || (i & 15) || now() < stopAt); i++) {
    let s = game.deal ? game.deal(state, me, rng) : state, node = root, end; const path = [];
    while (!(end = game.result(s))) {                                               // walk down the tree of known moves
      const by = game.turn(s), legal = game.moves(s), fresh = legal.filter((m) => !node.kids.has(id(m)));
      const known = legal.length - fresh.length, wide = node === root || !game.quick || !known || known <= Math.sqrt(node.n); node.n++;   // below the root: sensible moves first, others little by little
      let next = null;
      for (const m of legal) { const k = node.kids.get(id(m)); if (k) k.seen++; }
      if (fresh.length && wide) { const hint = node !== root && game.quick ? game.quick(s, legal, rng) : null, move = hint !== null && !node.kids.has(id(hint)) ? hint : any(fresh); next = { move, by, n: 0, sum: 0, seen: 1, after: new Map() }; node.kids.set(id(move), next); }
      else { let top = -1; for (const m of legal) { const k = node.kids.get(id(m)); if (!k) continue; const u = k.sum / k.n + explore * Math.sqrt(Math.log(k.seen) / k.n); if (u > top) { top = u; next = k; } } }
      s = game.play(s, next.move, rng); path.push(next);
      const shown = game.turn(s) + "|" + (game.sees ? game.sees(s) : "");           // the same move can turn up another card, or give the turn to another player
      node = next.after.get(shown); if (!node) next.after.set(shown, node = { n: 0, kids: new Map() });
      if (next.n === 0) break;
    }
    for (let t = 0; !(end = game.result(s)) && t < maxTurns; t++) { const legal = game.moves(s); s = game.play(s, game.quick ? game.quick(s, legal, rng) : any(legal), rng); }
    for (const k of path) { k.n++; k.sum += end ? end[k.by] : 0.5; }
  }
  return [...root.kids.values()].map((k) => ({ move: k.move, score: k.sum / k.n, visits: k.n })).sort((a, b) => b.visits - a.visits);
}
```

`playouts` with purely random play is weak in games where most moves are silly. Add `quick`:
one cheap rule, such as "take a win, otherwise random".

**Do not search when a rule will do.** With 16 cards and a new shuffle in every playout, a search
sees each position too rarely to learn from it. In a memory game with 8 pairs, 600 playouts per move did no
better than the plain rule "take a known pair, otherwise turn a new card" (45% of 400 games, plus or minus 5)
and took hundreds of times longer. So write `quick` first and let the search play against it in the
arena. If it does not win clearly, set `simple: true` and drop the search.

## Step 3: levels that lose like a person

Random blunders feel fake: the bot plays perfectly, then gives a piece away. Instead limit
how far it sees, and let it choose among moves that are **nearly** as good.

```js
// levels.js
import { lookAhead, playouts } from "./search.js";
// depth / count: how far it sees. slack: the most it may give away in one move. spread: how evenly it picks among those.
export const LEVELS = {
  easy: { depth: 1, count: 30, slack: 0.25, spread: 0.12, memory: 0.3 },
  normal: { depth: 2, count: 120, slack: 0.12, spread: 0.06, memory: 0.55 },
  hard: { depth: 3, count: 600, slack: 0.05, spread: 0.02, memory: 0.8 },
  expert: { depth: 6, count: 4000, slack: 0, spread: 0, memory: 1 },
};
export function choose(list, { slack, spread }, rng = Math.random) {
  const best = list[0].score, near = list.filter((x) => best - x.score <= slack + 1e-9 && (x.visits === undefined || x.visits >= list[0].visits * 0.05));
  if (!spread || best > 0.99) return list[0].move;                                 // a win in sight is always taken
  const weight = near.map((x) => Math.exp(-Math.max(0, best - x.score) / spread)); let r = rng() * weight.reduce((a, b) => a + b, 0);
  for (let i = 0; i < near.length; i++) if ((r -= weight[i]) <= 0) return near[i].move;
  return near[0].move;
}
export const think = (game, state, level, rng = Math.random) => {
  const s = game.forget ? game.forget(state, level.memory, rng) : state;           // what this level still remembers
  if (game.simple) return game.quick(s, game.moves(s), rng);                       // one good rule is enough: see "Pick the method"
  return choose(game.estimate ? lookAhead(game, s, level) : playouts(game, s, { ...level, rng }), level, rng);
};
```

- Set a level by `depth` or `count`, not by time: otherwise Hard is weaker on a cheap phone.
  `timeMs` is only the emergency brake.
- `slack` keeps the mistakes believable: Easy misses a threat, but it never hands over half the game in one move.
- Easy should lose to a new player in most games. Start the first match on Easy or Normal and
  offer the next level after two wins. Do not quietly change the level in the middle of a game.
- **Memory games:** seeing further means nothing there; people differ in what they still remember. Keep a
  list `seen` of shown cards in the state, let `forget` drop some of it (never the card that is face up now),
  and let `quick` use only what is left. `memory` in `LEVELS` does the rest.
- Personality comes from `estimate`: value attack higher for one character, safety for another.

## Step 4: think without freezing

```js
// ai.worker.js
import { rules } from "./rules.js";
import { think, LEVELS } from "./levels.js";
onmessage = ({ data }) => postMessage({ id: data.id, move: think(rules, data.state, LEVELS[data.level]) });
```

```js
// opponent.js
export function createOpponent(url = new URL("./ai.worker.js", import.meta.url), minMs = 500) {
  let worker = null, id = 0, waiting = null;
  function cancel() { if (waiting) { worker.terminate(); worker = null; waiting.resolve(null); waiting = null; } }
  function move(state, level) {                                                     // resolves to a move, or null when cancelled
    cancel();
    if (!worker) {
      worker = new Worker(url, { type: "module" });
      worker.onmessage = ({ data }) => { const w = waiting; if (!w || data.id !== w.id) return; setTimeout(() => { if (waiting === w) { waiting = null; w.resolve(data.move); } }, Math.max(0, minMs - (performance.now() - w.t))); };
      worker.onerror = (e) => { const w = waiting; waiting = null; worker = null; w?.reject(new Error(e.message || "the opponent's worker failed")); };
    }
    return new Promise((resolve, reject) => { waiting = { id: ++id, resolve, reject, t: performance.now() }; worker.postMessage({ id, state, level }); });
  }
  return { move, cancel };
}
```

- Lock the board while it thinks and show whose turn it is. After `await`, stop when the move is `null`.
- Call `cancel()` on undo, restart and leaving the screen. Otherwise an old answer lands in a new game.
- The pause of about half a second is wanted: an instant answer feels like a machine. Add a way to skip it.
- Play the move through the same function as the player's move, with the same animation and legality check.
- The same side may move again (a pair found, a double six): ask `turn` after every move instead of
  switching sides yourself, and ask the bot again if it is still its turn.
- What the bot turns over is information for the player too. Leave it visible for about a second.

## Fair play

- With hidden cards the bot gets the full state, so `deal` is what keeps it honest. It must
  deal again **everything** `me` cannot see: hands, face-down cards and the order of the deck.
  Keep what is known (cards already shown, a suit a player could not follow).
- Keep hidden values out of the page as well: a card's picture in a `data-` attribute can be read by anyone who opens the browser tools. Write it when the card is turned.
- Players will still say it cheats. Shuffle once at the start, never adjust luck to help
  or hurt, and offer a replay or a list of moves if the game has room.

## Step 5: measure it

```js
// arena.js: plays two levels against each other, changing who starts.
export function arena(game, start, botA, botB, games, rng) {
  let points = 0, longest = 0;
  for (let g = 0; g < games; g++) {
    let s = start(rng), end, turns = 0; const a = g % 2;                            // player number of bot A
    while (!(end = game.result(s))) {
      const m = (game.turn(s) === a ? botA : botB)(s), key = JSON.stringify(m);
      if (!game.moves(s).some((x) => JSON.stringify(x) === key)) throw new Error("illegal move " + key);
      s = game.play(s, m, rng); if (++turns > 5000) throw new Error("the game never ends");
    }
    points += end[a]; longest = Math.max(longest, turns);
  }
  const rate = points / games; return { rate, plusMinus: 1.96 * Math.sqrt(rate * (1 - rate) / games), longest };
}
```

| Match | Wanted result for the first | Measured with the code above, connect four |
|---|---|---|
| Easy against random moves | 70% or more, or players see nonsense | 89% |
| Each level against the one below | 65 to 90% | Normal 93%, Hard 83%, Expert 83% |
| Hard against Hard, as first player | Shows how much starting is worth; over 60%: swap sides each round | 59% |

Use at least 100 games, 400 when two levels are close. Too big a gap: add a level in between. The
step from "does not see threats" to "sees them" is always large. Too small a gap: change `depth` or `count` first, then `slack`.

**Games with much luck** hardly separate levels: in a card game of only five tricks the same settings
gave 55% for Normal against Easy and 50% for Hard against Normal. Offer two levels there, or
play to a total over several rounds, instead of four names that mean the same.

Remembering separates levels well. Memory game, 8 pairs, 1000 games each: Easy beats random moves 93%, Normal
beats Easy 79%, Hard beats Normal 77%, Expert beats Hard 75%.

## Verification

1. **Legal:** 200 games in the arena without "illegal move" or "never ends".
2. **Tactics:** set up five positions: win in one, block a win in one. Every level takes the wins; all except Easy also block.
3. **Levels:** the table above, with real numbers.
4. **No peeking:** same visible state, same seed, but different hidden cards: the bot chooses the same move.
5. **Rules stay pure:** `JSON.stringify(state)` is the same before and after a search.
6. **No freeze:** in the browser, no frame over 50 ms while the top level thinks. Slowest answer on a cheap phone under 2 s. The browser's CPU slowdown may not reach workers: without a phone, measure the search alone on the computer and multiply by 5.
7. **Cancel:** restart while it thinks. No old move appears on the new board.
8. Play one game on each level yourself, or ask the user to. Numbers do not show whether it is fun.

## Output format

```markdown
# Computer opponent: <game name>
Method: look-ahead / playouts | Hidden information: <what, how `deal` handles it>
| Level | Depth or count | Slack | Against the level below | Average / slowest answer |
|---|---|---|---|---|
Advantage of starting: <n>%
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Workers must be files inside the upload; use relative paths, no CDN.
- If a leaderboard counts wins, use one board per level or count only one level, and say which in the game.
