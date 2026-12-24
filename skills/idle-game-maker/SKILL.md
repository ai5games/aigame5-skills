---
name: idle-game-maker
description: Builds the engine of an idle, clicker or incremental game for the browser and checks its pace before anyone plays it. Covers prices and buying many at once, income that is the same whether the tab is open, hidden or closed, wrong device clocks, readable big numbers, upgrades, starting over for a permanent bonus (prestige), and a simulated player that finds dead stretches, useless purchases and the moment the game runs out. Use for "make an idle game", "offline earnings are wrong", "the numbers explode" or "it gets boring after ten minutes". Not for balancing fights or shops in other genres (`game-balance`) and not for the save module itself (`web-game-save`).
---

# Idle game maker

An idle game is a price list with a clock. The drawing is easy; what fails is the arithmetic
(a hidden tab earns nothing, 999,999 shows as "1000K") and the pace: nobody can feel hour
six while building it. So the rules here run without a screen, and a simulated player goes first.

## When to use

- Idle, clicker, incremental or tycoon games, or a slow side economy in another game.
- An existing one with wrong offline income, jumping numbers or a boring middle.

**Not a good fit:** games where skill decides. Adding waiting to a good action game makes it worse.

## Decide first

Ask in one message; "OK" accepts the defaults.

| Question | Default | Why it matters |
|---|---|---|
| How long until everything is bought? | 3 days | Decides every price |
| How do people play? | 10 minutes, 3 times a day | A game for all-day tabs needs other prices |
| Longest paid absence? | 8 hours | One night. Shorter punishes sleep |
| Starting over for a bonus? | Yes, first after 1 to 2 hours of play | Without it the game ends where the list ends |
| Ads or purchases that skip waiting? | No | They reward making the waiting worse |

## Step 1: the rules

```js
// idle.js: no screen, no clock, no random numbers. gold = to spend, total = earned in this run.
export const fresh = (points = 0) => ({ gold: 0, total: 0, owned: {}, upgrades: [], points });
const have = (s, id) => s.owned[id] ?? 0;
// Price of n more: the sum of a growing row, in one step instead of a loop.
export const price = (p, owned, n = 1) => p.cost * p.growth ** owned * (p.growth ** n - 1) / (p.growth - 1);
export function most(p, owned, gold) {                      // how many can I buy?
  let n = Math.max(0, Math.floor(Math.log(1 + gold * (p.growth - 1) / (p.cost * p.growth ** owned)) / Math.log(p.growth)));
  while (price(p, owned, n + 1) <= gold) n++; while (n > 0 && price(p, owned, n) > gold) n--;   // rounding can be off by one
  return n;
}
const times = (game, s, id) => game.upgrades.reduce((m, u) => (u.for === id && s.upgrades.includes(u.id) ? m * u.times : m), 1) * (1 + s.points * game.bonus);
export const tapValue = (game, s) => game.tap * times(game, s, "tap");
export const income = (game, s) => game.producers.reduce((sum, p) => { const n = have(s, p.id);
  return sum + n * p.rate * 2 ** game.milestones.filter((m) => n >= m).length * times(game, s, p.id); }, 0);
export function earn(s, amount) { s.gold += amount; s.total += amount; }
export const advance = (game, s, seconds) => earn(s, income(game, s) * seconds);   // one second or one night: the same line
export function buy(game, s, id, n = 1) {
  const p = game.producers.find((x) => x.id === id), u = game.upgrades.find((x) => x.id === id);
  const cost = p ? price(p, have(s, id), n) : u && !s.upgrades.includes(id) ? u.cost : Infinity;
  if (!(n >= 1) || !(cost <= s.gold)) return false;
  s.gold -= cost; if (p) s.owned[id] = have(s, id) + n; else s.upgrades.push(id); return true;
}
export const pointsFor = (game, s) => Math.floor(Math.sqrt(s.total / game.pointAt));                    // for starting over now
export const startOver = (game, s) => fresh(s.points + pointsFor(game, s));
```

```js
// game-data.js: every number of the game in one place
export const GAME = {
  tap: 1, bonus: 0.1, pointAt: 1e6, milestones: [25, 50, 100, 200],                                     // each milestone doubles that producer
  producers: [
    { id: "stall", cost: 10, growth: 1.15, rate: 0.3 }, { id: "bakery", cost: 90, growth: 1.15, rate: 1.8 },
    { id: "mill", cost: 900, growth: 1.15, rate: 11 }, { id: "farm", cost: 5000, growth: 1.15, rate: 75 },
    { id: "factory", cost: 1.2e5, growth: 1.15, rate: 550 }, { id: "harbour", cost: 2e6, growth: 1.15, rate: 4200 },
  ],
  upgrades: [
    { id: "gloves", for: "tap", times: 2, cost: 40 }, { id: "signs", for: "stall", times: 2, cost: 250 },
    { id: "ovens", for: "bakery", times: 2, cost: 1500 }, { id: "sails", for: "mill", times: 2, cost: 1e4 },
    { id: "tractors", for: "farm", times: 2, cost: 2.5e5 }, { id: "robots", for: "factory", times: 2, cost: 3e6 },
    { id: "rails", for: "farm", times: 3, cost: 9e6 }, { id: "cranes", for: "harbour", times: 2, cost: 3e7 },
  ],
};
```

- Income changes only when something is bought, so `income * seconds` is exact for any length of time. Do not add gold in every frame.
- That stops being true when a producer makes other producers, or something is bought automatically. Then cut the
  time into pieces at each change, or into at most 1000 equal steps, and test that a night in one go is within 1% of the same night played live.
- Never round prices or gold. Round only for display: gold **down**, prices **up**. Otherwise a button says 15, the player has 15, and it refuses.

## Step 2: one clock for open, hidden and closed

A hidden tab gets no animation frames and slow timers, and a sleeping computer gets nothing. Do not count
frames. Ask how much time has passed since the last look, always the same way:

```js
// clock.js: last is the saved time of the last look, or null in a new game
export function createIdleClock({ last = null, maxAway = 8 * 3600, awayFrom = 60, now = Date.now } = {}) {
  let at = last ?? now();
  return {
    get at() { return at; },                                // goes into the save together with the gold
    look() { const t = now(), passed = Math.max(0, (t - at) / 1000); at = t;   // clock set back: no loss, no gain, go on from here
      return { seconds: Math.min(passed, maxAway), away: passed >= awayFrom, lost: Math.max(0, passed - maxAway) }; },
  };
}
```

- Call `look()` about four times a second while the game is visible, once on `visibilitychange`, and once after loading. All three then call `advance`.
- When `away` is true, show what was earned, and how long it counted if the limit was reached. One button to close.
- Save gold and `at` in the same write. Saved apart, a crash pays the night twice or not at all.
- Setting the device clock forward gives free gold. In a game against nobody that is the player's own business. Keep such totals off leaderboards.
- Two open tabs both earn, and the last one to save wins. Let the older tab stop (`web-game-save` shows how).

## Step 3: numbers people can read

```js
// format.js: up = true for prices, so that nothing looks affordable too early
const NAMES = ["", "K", "M", "B", "T"];
export function format(n, up = false) {
  if (!Number.isFinite(n)) return "∞"; if (n < 0) return "-" + format(-n, !up);
  const round = up ? (x) => Math.ceil(x - 1e-9 * x) : (x) => Math.floor(x + 1e-9 * x);
  if (n < 1000) { const r = n < 10 && !Number.isInteger(n) ? round(n * 10) / 10 : round(n); if (r < 1000) return String(r); }
  let g = Math.max(1, Math.floor(Math.log10(n) / 3 + 1e-12)), v, digits;
  for (;; g++) { v = n / 1000 ** g; digits = v < 10 ? 2 : v < 100 ? 1 : 0; v = round(v * 10 ** digits) / 10 ** digits; if (v < 1000) break; }   // 999,999 must not become "1000K"
  const name = NAMES[g] ?? String.fromCharCode(97 + Math.floor((g - 5) / 26), 97 + ((g - 5) % 26));       // after T: aa, ab, ac...
  return v.toFixed(v < 10 ? 2 : v < 100 ? 1 : 0) + name;
}
export function duration(seconds) {
  if (!Number.isFinite(seconds)) return "never"; const s = Math.ceil(seconds), h = Math.floor(s / 3600), m = Math.floor(s / 60) % 60;
  return h >= 48 ? Math.floor(h / 24) + " d " + (h % 24) + " h" : h ? h + " h " + m + " min" : m ? m + " min " + (s % 60) + " s" : s + " s";
}
```

- Plain numbers reach about 1.8e308 and then become `Infinity`, which a JSON save turns into `null`. Keep the end of the game
  under 1e300; larger only with a library made for it. Check for it before saving.
- Use digits of equal width (`font-variant-numeric: tabular-nums`) and a fixed place for the unit, or the line dances.
- K, M, B differ between languages. For Chinese, Japanese and Korean group by 10,000 (萬, 億, 兆).

## Step 4: let a simulated player go first

```js
// pace.js: always buys what pays back soonest, like a careful player. Run in Node after every change of a number.
import { fresh, price, income, tapValue, earn, advance, buy, pointsFor, startOver } from "./idle.js";
export function simulate(game, { hours = 24, visit = null, maxAway = 8 * 3600, taps = 3, tapSeconds = 300, prestige = false } = {}) {
  let s = fresh(), t = 0, runStart = 0, lastBuy = 0; const log = [], runs = [], end = hours * 3600;
  const here = (x) => !visit || x % visit.every < visit.length, next = (x) => (here(x) ? x : (Math.floor(x / visit.every) + 1) * visit.every);
  const tapping = () => (t - runStart < tapSeconds ? taps * tapValue(game, s) : 0);
  function pass(to) { while (t < to) { let stop = Math.min(to, end); if (t - runStart < tapSeconds) stop = Math.min(stop, runStart + tapSeconds); if (stop <= t) break;
    const present = here(t); if (visit) stop = Math.min(stop, present ? Math.floor(t / visit.every) * visit.every + visit.length : next(t)); if (stop <= t) break;
    if (present) { earn(s, tapping() * (stop - t)); advance(game, s, stop - t); } else advance(game, s, Math.min(stop - t, maxAway)); t = stop; } }
  while (t < end) {
    const now = income(game, s) + tapping();
    const options = [...game.producers.map((p) => ({ id: p.id, cost: price(p, s.owned[p.id] ?? 0) })), ...game.upgrades.filter((u) => !s.upgrades.includes(u.id))].map(({ id, cost }) => {
      const after = structuredClone(s); after.gold = cost; buy(game, after, id); const gain = income(game, after) + (t - runStart < tapSeconds ? taps * tapValue(game, after) : 0) - now;
      return { id, cost, back: gain > 0 ? Math.max(0, cost - s.gold) / now + cost / gain : Infinity }; }).sort((a, b) => a.back - b.back);
    const want = options[0]; if (!(want.back < Infinity)) break;
    if (s.gold < want.cost) { const rate = income(game, s) + tapping(); if (!rate) break; pass(Math.min(t + Math.max(1e-3, (want.cost - s.gold) / rate), t + 600)); if (s.gold < want.cost) continue; }
    if (!here(t)) { pass(next(t)); continue; }
    buy(game, s, want.id); log.push({ t, id: want.id, wait: t - lastBuy, run: runs.length }); lastBuy = t;
    if (prestige && pointsFor(game, s) >= Math.max(10, s.points)) { runs.push({ hours: (t - runStart) / 3600, points: pointsFor(game, s) }); s = startOver(game, s); runStart = t; }
  }
  const first = {}; for (const e of log) first[e.id] ??= e.t; const news = [0, ...Object.values(first).filter((x) => x < 3600), Math.min(end, 3600)].sort((a, b) => a - b), wait = (a, b) => Math.max(0, ...log.filter((e) => e.t > a && e.t <= b).map((e) => e.wait));
  return { purchases: log.length, first, firstBuy: log[0]?.t ?? Infinity, waitFirst10min: wait(0, 600), waitFirstHour: wait(0, 3600), noNewsFirstHour: Math.max(...news.slice(1).map((x, i) => x - news[i])), longestWait: wait(0, end), runs,
    neverBought: [...game.producers, ...game.upgrades].map((x) => x.id).filter((id) => !(id in first)), lastNew: Math.max(0, ...Object.values(first)), state: s, log };
}
```

Run it three ways: tab always open, short visits (`visit: { every: 8 * 3600, length: 600 }`), and with `prestige: true`.
Read the rows about the first hour from the first way only: with short visits nobody is there most of that hour.

The example data above, over 72 hours: first purchase after 13 seconds, at most 56 seconds of waiting in the first 10 minutes, at most
12 minutes without anything new in the first hour. A second run takes 27 minutes instead of 54. But the last new thing comes after 52 minutes, and
near the end one purchase takes 6 hours: a good first hour, not yet a game for three days. It needs more entries, and this is how you find out. One run of the simulation takes well under a second.

| Look at | Wanted | If not |
|---|---|---|
| First purchase | Under 15 seconds | Cheaper first producer, or a stronger tap |
| Longest wait in the first 10 minutes | Under 60 seconds | Smaller step in price between two producers |
| `noNewsFirstHour`: longest time without a new producer or upgrade | Under 12 minutes | Move upgrades into the gap |
| `neverBought` | Empty at the planned length | That entry costs too much for what it gives |
| `lastNew` against the planned length | At least 60% of it | The list is too short: the game is over early |
| Second run | Reaches the same point in half the time or less | Raise `bonus` |

The wanted values are starting points, not laws. What real players do counts more.

- `growth` from 1.07 (buy hundreds) to 1.15 (buy dozens). Change this last: a small change moves everything late in the game.
- A next producer that costs 10 to 15 times more and earns 7 to 8 times more keeps the older one useful for a while.
- The simulated player never forgets, never hesitates and taps evenly. People are slower: expect 1.5 to 3 times as long, and watch one.

## Step 5: the screen

- Change text only when it is different, about 10 times a second. Animate the counter from `income`, not by adding small amounts to the real gold.
- Show for each entry: price, what it adds per second, and the time until it is affordable (`duration`).
- Show a producer when the player has half its price. The next one after that as a dark shape: a goal without spoiling.
- Buttons for 1, 10 and "max" (`most`). Do not move or re-create buttons under the finger when prices change.
- Tapping must be optional after the first minutes: offer hold to repeat, so that nobody hurts their hand (`game-accessibility`).
- Starting over: say exactly what is lost, what stays and what the bonus gives, before the player agrees. Offer it when it doubles the points, not at the first possible moment.
- Leave without guilt: no crying characters, no streaks that break overnight.

## Verification

1. **Night = live:** 8 hours in one `advance` equal the same 8 hours in 0.25-second pieces (difference under one millionth).
2. **Buying:** `price` for 10 equals ten single prices; `most` never leaves gold below zero and one more is never affordable.
3. **Clock:** hide the tab for a minute, close it for a minute, set the clock back an hour. Income is right, right, and zero.
4. **Double pay:** load the same save twice in a row. The absence is paid once.
5. **Numbers:** 999, 999.99, 1000, 999999, 1e15, 1e300. No "1000K", no "NaN", and a price never shows less than it is.
6. **Pace:** the table above, for all three ways of playing.
7. **Ten real minutes** by hand from an empty save. Was there a moment with nothing to do or to look forward to?

## Output format

```markdown
# Idle pace: <game name>
Planned length: <n> | Paid absence: up to <n> h
| Way of playing | First purchase | Longest wait, 10 min | Longest wait, 1 h | Last new thing | Never bought |
|---|---|---|---|---|---|
Runs until <n> h: <n>, lengths <list>
Night = live: yes / no | Played by a person: <minutes> / no
Not checked: <item, reason>
```

## Publishing on AI Game5

- Idle games need saves that last: connect the cloud save (`ai5-platform-ready`), and merge by the higher `total` in the same run, never by adding.
- Leaderboard: time to a goal while the game is open, or none. Totals can be reached by changing the clock.
