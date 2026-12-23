---
name: daily-challenge
description: Adds a daily challenge to a browser game, where everyone plays the same level on the same day without a server. Covers one shared day boundary, a seeded generator that gives the same result in every browser, wrong device clocks, attempts that a reload cannot reset, runs that cross midnight, streaks, checking upcoming days before players see them, and changing the generator without changing today. Use for a daily level, a daily seed or a reason to come back tomorrow. Not for the save module itself (`web-game-save`), not for login rewards or stopping cheaters (`game-security`).
---

# Daily challenge

One level a day, the same for everyone, is the cheapest reason to come back tomorrow. It
looks like one line (`seed = today`) and then breaks quietly: two friends in different
countries get different levels, a reload gives a free retry, or an update at noon changes
the level half the players already finished. This skill handles those cases up front.

## When to use

- A game with generated or shuffled content, or a pool of at least 60 handmade levels.
- One run takes 1 to 10 minutes and ends in a comparable result (score, time, moves).

**Not a good fit:** story games, idle games, or a game that is not fun twice yet. Say so.

## Decide first

Ask in one message; "OK" accepts the defaults.

| Question | Default | Why it matters |
|---|---|---|
| When does the day change? | One fixed moment for the whole world | "Local midnight" means two levels are live at once, and a shared board is unfair |
| Attempts per day? | 3, best counts | One attempt is tense, but a crash or a phone call costs the whole day |
| What is compared? | The game's existing score | A new measure needs its own tuning |
| Practice after the attempts? | Yes, not counted | Players who enjoy it can go on |
| Missed days? | The streak restarts, the best streak is kept | Never sell or beg for the streak back |

## daily.js

```js
export const dayAt = (ms, offsetMin) => Math.floor((ms + offsetMin * 60000) / 86400000);   // a whole number, +1 each day
export const dayLabel = (day) => new Date(day * 86400000).toISOString().slice(0, 10);       // "2026-12-24"
export const msToNextDay = (ms, offsetMin) => (dayAt(ms, offsetMin) + 1) * 86400000 - offsetMin * 60000 - ms;

// Same text in, same numbers out, in every browser. Whole-number maths only.
export function rngFrom(text) {
  let s = 2166136261;
  for (let i = 0; i < text.length; i++) s = Math.imul(s ^ text.charCodeAt(i), 16777619);
  s = Math.imul(s ^ (s >>> 16), 2246822507); s = Math.imul(s ^ (s >>> 13), 3266489909); s ^= s >>> 16;
  const next = () => { s = (s + 0x6d2b79f5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
  return { next, int: (n) => Math.floor(next() * n), pick: (list) => list[Math.floor(next() * list.length)],
    shuffle(list) { const a = [...list]; for (let i = a.length - 1; i > 0; i--) { const j = Math.floor(next() * (i + 1)); [a[i], a[j]] = [a[j], a[i]]; } return a; } };
}
// One stream per purpose: an extra roll for coins must not move the walls.
export const dayRng = (gameId, day, purpose) => rngFrom(`${gameId}|${day}|${purpose}`);

// Device clocks are often wrong. Our own server's Date header is not.
export async function createClock({ url = location.href, timeoutMs = 3000 } = {}) {
  let skew = 0, trusted = false;
  async function sync() {
    try {
      const t0 = Date.now(), r = await fetch(url, { method: "HEAD", cache: "no-store", signal: AbortSignal.timeout(timeoutMs) });
      const server = Date.parse(r.headers.get("date")) + (Number(r.headers.get("age")) || 0) * 1000;
      if (Number.isFinite(server)) { skew = server - (t0 + Date.now()) / 2; trusted = true; }
    } catch { /* offline: keep the device clock */ }
  }
  await sync();
  document.addEventListener("visibilitychange", () => { if (!document.hidden) sync(); });   // laptop woke up, clock changed
  return { now: () => Date.now() + skew, get trusted() { return trusted; }, sync };
}

export const emptyDaily = () => ({ day: 0, used: 0, best: null, streak: 0, bestStreak: 0, lastDone: 0 });

// get/put read and write that small object in the game's save. better(a, b): is a better than b?
export function createDaily({ clock, offsetMin, attempts = 3, get, put, better = (a, b) => a > b }) {
  const today = () => dayAt(clock.now(), offsetMin);
  function state() {
    const s = { ...emptyDaily(), ...get() }, d = today();
    // Saved while the device clock ran ahead; the server now says otherwise. Do not lock the player out until then.
    if (d < s.day && clock.trusted) return { ...s, day: d, used: 0, best: null, lastDone: Math.min(s.lastDone, d - 1) };
    return d > s.day ? { ...s, day: d, used: 0, best: null } : s;                            // offline, a clock set back reopens nothing
  }
  return {
    today,
    view() {
      const s = state(), d = today();
      return { day: d, label: dayLabel(d), left: s.day === d ? Math.max(0, attempts - s.used) : 0, best: s.day === d ? s.best : null,
        streak: s.lastDone >= d - 1 ? s.streak : 0, bestStreak: s.bestStreak, nextInMs: msToNextDay(clock.now(), offsetMin) };
    },
    // The attempt is spent here, at the start, so closing the page does not give it back.
    start() {
      const s = state(), d = today(), counted = s.day === d && s.used < attempts;
      if (counted) { s.used++; put(s); }
      return { day: d, counted, over: false };
    },
    // Belongs to the day it was STARTED, even after midnight. sameDay: still fair to send to a daily board.
    finish(run, score) {
      if (run.over || !run.counted) return { counted: false, sameDay: false };
      run.over = true;
      const s = { ...emptyDaily(), ...get() };
      if (s.lastDone < run.day) { s.streak = s.lastDone === run.day - 1 ? s.streak + 1 : 1; s.lastDone = run.day; s.bestStreak = Math.max(s.bestStreak, s.streak); }
      const isBest = s.day === run.day && (s.best === null || better(score, s.best));
      if (isBest) s.best = score;
      put(s);
      return { counted: true, isBest, sameDay: today() === run.day };
    },
  };
}
```

## Connect it

```js
const GAME = "rocket-cat", OFFSET = 480;                      // the day changes at 00:00 in UTC+8
const GENERATORS = [{ from: 0, make: makeLevelV1 }];          // newest last; see "Changing the generator"
export function dailyLevel(day) {
  const g = GENERATORS.findLast((x) => day >= x.from);
  return g.make({ walls: dayRng(GAME, day, "walls"), coins: dayRng(GAME, day, "coins"), hard: difficulty(day) });
}
// Gentle on Monday, hardest on Sunday: players learn the rhythm.
const difficulty = (day) => ((day + 3) % 7) / 6;              // day 0 was a Thursday; Monday gives 0, Sunday 1

const clock = await createClock();
const daily = createDaily({ clock, offsetMin: OFFSET, attempts: 3, get: () => save.data.daily,
  put: (s) => { save.data.daily = s; save.flush(); } });
```

- On the menu, show `view()`: the date label, attempts left, today's best, the streak, and
  a countdown from `nextInMs`. Refresh it each second and each time the menu opens.
- Do not hold the title screen for `createClock()`: start it at boot, enable the daily button when it is ready.
- Call `start()` when play begins, not when the menu opens; keep the returned `run` and pass it to `finish(run, score)`.
- A practice run uses the same `dailyLevel(day)`; `counted` is already `false`.
- With `web-game-save`: add `daily: emptyDaily()` in a new migration, and merge it with the rule below.

**Merging two devices.** Take `day`, `used` and `best` from the side with the later `day`; on
the same day, the larger `used` and the better `best`. Take `streak` and `lastDone` together
from the side with the later `lastDone` (same day: the longer streak). `bestStreak`: the larger.

## Same level everywhere

The level must depend on the day and nothing else. Inside the generator, avoid:

| Breaks it | Use instead |
|---|---|
| `Math.random()`, also inside helper functions and libraries | The passed stream |
| `Math.sin`, `cos`, `pow`, `exp`, `log` | Their last digits may differ between browsers. Use `+ - * /`, `Math.sqrt`, `Math.floor`, or a table |
| `list.sort(() => rng.next() - 0.5)` | `shuffle`: sorting asks for a different number of rolls in each browser |
| Screen size, device pixel ratio, language, time | Fixed world units and arguments |
| Results that arrive in any order (`Promise.all` callbacks, workers) | Load first, then generate |
| Rolling during play, once per frame | Roll everything at the start, or once per fixed step (`web-game-starter` has the loop) |

`Math.random()` stays fine for sparks and screen shake that change nothing.

## Look at the coming days before players do

A random generator will one day make an impossible or a two-second level, and everyone gets
it on the same morning. In a test page or Node, for the next 60 days:

1. Build the level and run the game's solver, or a simple bot, on it.
2. Print the date, solvable or not, moves or time needed, and a fingerprint of the level.
3. Fail on: not solvable; under half or over twice the median length; two equal fingerprints.
4. Fix it in the generator with a rule that needs no human: retry with `dayRng(GAME, day, "walls#2")`,
   then `#3`, until the check passes. Every browser then lands on the same retry.

Repeat it before the 60 days run out, and after every change to the generator.

## Changing the generator

Any edit changes every day, including today's. Keep the old function, add the new one with
a future start: `{ from: 20815, make: makeLevelV2 }`. Pick `from` at least 2 days ahead, so
that cached copies of the old game are gone. Remove the old function after that date. The
same goes for enemy speed, scoring and other rules that make today's scores incomparable.

## Honest limits

Without a server, the player's device decides. Anyone can read tomorrow's level from the
code, or clear storage for new attempts. That is acceptable for a friendly game: do not add
fingerprinting or punish people with odd clocks. If prizes are involved, a server must hold the seed.

## Verification

1. **Time zones:** run the page as Tokyo, London and Los Angeles at the same moment. Same day, same fingerprint.
2. **Browsers:** the same 60 fingerprints in Chrome and in Safari or Firefox. One engine only: write NOT CHECKED.
3. **Wrong clock:** set the device a day ahead, online. The day does not change. Offline it follows the device.
4. **Reload:** start a run, reload. One attempt fewer.
5. **Midnight:** start at 23:59, finish at 00:01. The result counts for the old day, the streak grows once,
   `sameDay` is `false`, and the new day has all its attempts.
6. **Streak:** play days 1, 2, 3, skip 4, play 5: streaks 1, 2, 3, then 1; best streak 3.
7. **Clock set back, offline:** no attempts come back. **Clock a year ahead offline, then online:** today is playable.
8. **60-day check** passes, with its table in the report.

## Output format

```markdown
# Daily challenge: <game name>
Day changes at: <time, zone> | Attempts: <n> | Compared by: <measure> | Generator from day: <n>

## Next 60 days
Solvable: <n>/60 | Length min / median / max: <...> | Retries used: <n> | Repeats: <n>

## Checks
| # | Check | PASS / FAIL / NOT CHECKED | Evidence |

Next check of coming days due: <date>
```

## Publishing on AI Game5

- Add a second leaderboard with the key `daily` and read it with
  `AI5.leaderboards.entries("daily", { period: "day" })`. Daily boards change at 00:00 in
  Taipei (UTC+8, no summer time), so keep `offsetMin: 480`; another value shows two days on one board.
- The board files a score under the day it is **submitted**. After `finish`, submit only
  when `counted` and `sameDay` are both `true`; otherwise show the result locally.
- Call `AI5.leaderboards.start("daily")` only for counted runs, never for practice.
- The board keeps each player's best score of the day; the attempt limit is only in your game.
