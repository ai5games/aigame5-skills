---
name: quiz-game-maker
description: Builds quiz and trivia games for the browser whose questions are right, fair and not given away by their own wording. Covers a question format with sources, a check that finds duplicates, dated facts and answers people can guess without knowing (always the longest, always the middle number), a second blind pass that catches wrong answer keys, rounds without repeats, typed answers with accents and typos, time limits by reading length, and finding bad questions from real answers. Use for "make a trivia game", "write 100 quiz questions", "the answer is always the longest one" or "it marked my correct answer wrong". Not for word puzzles (`word-game-maker`).
---

# Quiz game maker

A quiz game is easy to program and hard to get right, because the content is the game. One wrong
answer key costs more trust than ten missing animations. Questions written by an AI look
finished, but some are false, some are out of date, and many can be guessed from their shape.
So most of this skill is about the questions, and only a little about the screen.

## When to use

- Trivia, school and study quizzes, picture or sound quizzes, "which came first", true or false.
- An existing quiz with repeats, disputed answers or players who score well without knowing anything.

**Not a good fit:** personality tests (no right answers), spelling and letter games
(`word-game-maker`), or advice on health, law and money, where a wrong answer does harm.

## Step 1: one format for every question

```js
// Right answer and wrong ones are kept apart. The game mixes them when it shows them.
{ id: "sea-014", topic: "animals", level: 2,
  ask: "Which of these animals has three hearts?",
  right: "Octopus", wrong: ["Shark", "Dolphin", "Sea turtle"],
  why: "Two hearts pump blood through the gills, the third through the rest of the body.",
  source: "https://...", checked: "2026-12-24" }
```

| Field | Rule |
|---|---|
| `id` | Never reused and never changed: it remembers what a player has seen |
| `level` | 1 easy to 3 hard. A guess until people have played (step 6) |
| `why` | One sentence, shown after the answer. This is what players remember |
| `source`, `checked` | Where a person can look it up, and when that was last done |
| `until` | Date after which the fact may be wrong: records, office holders, "largest", prices |
| `accept` | Typed answers only: other spellings that count, such as `["USA", "United States"]` |
| `image` | Picture or sound file, if the question needs one. The same question text with another file is another question |
| `last` | `true` keeps the final wrong answer at the bottom, for "None of these" |

## Step 2: get the facts right

1. **Write** the questions in small groups, one topic at a time, each with a source.
2. **Answer blind.** Give a second person, or a fresh AI session that has not seen the keys, only the
   questions with mixed options. Let it answer, or say "two could be right" or "not sure".
3. **Look up every disagreement** in the source, plus a sample of 1 in 10 where both agree: two sessions of the same
   AI can share the same mistake.
4. **Check every `why` in the source too.** The blind pass cannot see it. In a test set of 35 questions all answers were right, but 2 explanations were wrong.
5. **Delete** what stays in doubt. A smaller, correct set is the better game.

Say in the summary how many were looked up by whom. If nobody opened a source, the status is
"not fact-checked", not "checked by AI".

- Ask for facts that have one answer. "The best", "the most famous" and "the first" need a source and a
  definition: first in what sense?
- Quiz added to an existing game: check the facts the game already shows. One said "2021-Present" about a president who had left office.
- Every wrong answer must be clearly wrong, and still tempting: same kind of thing, same period, same size.
- Do not copy questions from shows, books or websites. Facts are free, their wording is not. Open question sets
  have licences (some require credit and the same licence for your set): read them first.
- Pictures, flags, logos and music clips need rights of their own (`free-game-assets`).

## Step 3: check the set

Three bots answer without knowing anything. If one scores better than chance, players will find the trick too.

```js
// bank.js
export const plain = (t) => String(t).normalize("NFKC").toLowerCase().replace(/[^\p{L}\p{M}\p{N}+#]+/gu, " ").trim();
const SMALL = new Set("the and for are was were did does has have had what which who whom whose when where why how many much this that these those with from into its his her their you called known name".split(" "));
const words = (t) => { const p = plain(t), out = []; for (const w of p.split(" ")) if (/[\p{Script=Han}\p{Script=Hiragana}\p{Script=Katakana}\p{Script=Thai}]/u.test(w)) for (let i = 0; i + 2 <= w.length; i++) out.push(w.slice(i, i + 2)); else if (w.length > 2 && !SMALL.has(w)) out.push(w); return new Set(out); };
export const toNumber = (t) => { const s = String(t).normalize("NFKC").replace(/(\d)[\s,'](?=\d{3}(\D|$))/g, "$1").match(/^\D*?(-?\d+(?:\.\d+)?)(?![\d.]*\d)/); return s ? Number(s[1]) : NaN; };
const DATED = /\b(current(ly)?|latest|newest|today|nowadays|so far|as of|most recent(ly)?|still|this year|record|tallest|richest|most populous)\b|目前|現在|现在|最新|今年|至今|現任|现任/i;

// bots: each returns the options it would choose between
const BOTS = {
  longest: (q, o) => { const n = Math.max(...o.map((x) => x.length)); return o.filter((x) => x.length === n); },
  "same word": (q, o) => { const ask = words(q.ask), hits = o.map((x) => [...words(x)].filter((w) => ask.has(w)).length), n = Math.max(...hits); return n ? o.filter((_, i) => hits[i] === n) : null; },
  "middle number": (q, o) => { const v = o.map(toNumber); if (o.length < 3 || v.some(Number.isNaN)) return null; const lo = Math.min(...v), hi = Math.max(...v); return o.filter((_, i) => v[i] !== lo && v[i] !== hi); },
};
export function checkBank(bank, { today = new Date().toISOString().slice(0, 10) } = {}) {
  const problems = [], say = (q, what) => problems.push({ id: q.id, what }), ids = new Set(), asked = [];
  for (const q of bank) {
    if (!q.id || ids.has(q.id)) say(q, "id missing or used twice"); ids.add(q.id);
    if (!q.ask || !q.right) { say(q, "question or answer missing"); continue; }
    const mine = words(q.ask);
    if (q.image && asked.some(([o]) => o.image === q.image && plain(o.ask) === plain(q.ask))) say(q, "same picture and question twice");
    for (const [other, w] of asked) {                                                // the same question in other words
      if (q.image !== other.image) continue;                                         // "Who is this?" with another picture
      const both = [...mine].filter((x) => w.has(x)).length, alike = plain(q.ask) === plain(other.ask) ? 1 : both / (mine.size + w.size - both || 1), same = plain(other.right) === plain(q.right);
      if (same ? alike >= 0.4 : alike >= 0.75) say(q, same ? "same question as " + other.id : "almost the same as " + other.id + ", other answer: check both");
    }
    asked.push([q, mine]);
    const all = [q.right, ...(q.wrong ?? [])].map(plain);
    if (q.wrong && new Set(all).size !== all.length) say(q, "two options are the same");
    if (q.wrong && !q.wrong.length) say(q, "no wrong answers");
    if (q.wrong?.some((x) => /^(all|both|none) of (the|these)|^以上皆|^以上都/i.test(x) ) && !q.last) say(q, "\"all\" or \"none of these\" needs last: true");
    if (plain(q.right).length > 3 && ` ${plain(q.ask)} `.includes(` ${plain(q.right)} `)) say(q, "the answer is in the question");
    if (!q.source) say(q, "no source");
    if (DATED.test(q.ask) && !q.until) say(q, "can go out of date: add until");
    if (q.until && q.until < today) say(q, "out of date since " + q.until);
    if (/\b(not|never|except)\b/.test(q.ask)) say(q, "write NOT in capitals, or ask the other way round");
  }
  const bots = {};
  for (const [name, choose] of Object.entries(BOTS)) {
    let n = 0, wins = 0, chance = 0, spread = 0;
    for (const q of bank) { if (!q.wrong?.length || !q.right) continue; const o = [q.right, ...q.wrong], c = choose(q, o); if (!c?.length) continue; const p = 1 / o.length; n++; chance += p; spread += p * (1 - p); if (c.includes(q.right)) wins += 1 / c.length; }
    if (n) bots[name] = { questions: n, right: +(wins / n).toFixed(2), chance: +(chance / n).toFixed(2), givesAway: n >= 8 && wins > chance + 2 * Math.sqrt(spread) };
  }
  return { questions: bank.length, problems, bots };
}
```

**Longest gives it away** is the usual fault: writers add detail to the true answer so that nobody can argue. In a normal AI draft
of 48 questions the longest option was right 38% of the time instead of 25%. Move the detail to `why`, or make the wrong answers just
as exact. Do not pad with empty words. After changing 10 questions the same bot was down to 28%.

**Middle number:** wrong years and amounts are often spread around the right one. Let the right one be the
smallest or largest just as often.

## Step 4: a round

```js
// round.js: seen = ids in the order they were asked, oldest first; save it with the player's progress.
export function makeRound(bank, { count = 10, seen = [], rng = Math.random } = {}) {
  const shuffle = (a) => { a = a.slice(); for (let i = a.length - 1; i > 0; i--) { const j = Math.floor(rng() * (i + 1)); [a[i], a[j]] = [a[j], a[i]]; } return a; };
  const when = new Map(seen.map((id, i) => [id, i])), left = shuffle(bank), out = [], topics = {}; let said = "";                         // said = everything this round has already told the player
  for (let i = 0; i < Math.min(count, bank.length); i++) {
    const want = 1 + (2 * i) / Math.max(1, count - 1); let best = 0, low = Infinity;               // from level 1 to level 3
    left.forEach((q, k) => {
      const old = when.has(q.id) ? 100 + when.get(q.id) / seen.length * 100 : 0;                    // new ones first, then those asked longest ago
      const cost = old + 4 * Math.abs((q.level ?? 2) - want) + 2 * (topics[q.topic] ?? 0) + (out.at(-1)?.topic === q.topic ? 3 : 0) + (q.right.length > 2 && said.includes(q.right.toLowerCase()) ? 6 : 0);
      if (cost < low) { low = cost; best = k; }
    });
    const [q] = left.splice(best, 1); topics[q.topic] = (topics[q.topic] ?? 0) + 1; said += ` ${q.ask} ${q.right} ${q.why ?? ""}`.toLowerCase();
    const wrong = q.wrong ?? [], fixed = q.last ? wrong.slice(-1) : [], options = [...shuffle([q.right, ...(q.last ? wrong.slice(0, -1) : wrong)]), ...fixed];
    out.push({ ...q, options, rightIndex: options.indexOf(q.right) });
  }
  return out;
}
// Reading takes longer than thinking on a phone. A start value, not a law: watch how often time runs out.
export function secondsFor(q, { think = 6 } = {}) {
  const text = [q.ask, ...(q.options ?? [])].join(" "), wide = (text.match(/[\p{Script=Han}\p{Script=Hiragana}\p{Script=Katakana}\p{Script=Hangul}]/gu) ?? []).length;
  return Math.ceil(think + wide / 6 + (text.length - wide) / 14);
}
```

In a set about a few people or places, questions give each other away: the explanation of one names the answer of the next. `makeRound` avoids that
as far as the set allows. If you have fewer than about four questions per possible answer, write more, or ask about more things.

A question may be answered **once**, and two things break that rule in practice: a double tap, and a finger that was
already on its way when the next question appeared.

```js
// play.js: states: ask -> shown -> ask ... -> over. Draw from view(); call tick() every frame.
export function createQuiz(questions, { now = () => performance.now(), seconds = () => 20, guardMs = 350, points = (share) => 100 + Math.round(50 * share) } = {}) {
  let i = 0, state = questions.length ? "ask" : "over", since = now(), picked = null, score = 0; const log = [];
  const limit = () => seconds(questions[i]) * 1000, left = () => (limit() === Infinity ? Infinity : Math.max(0, limit() - (now() - since)));
  function close(choice, right = choice === questions[i].rightIndex, said = questions[i].options?.[choice] ?? null) {
    const q = questions[i], share = limit() === Infinity ? 0 : left() / limit(), gained = right ? points(share) : 0;
    picked = choice; score += gained; state = "shown"; log.push({ id: q.id, picked: said, right, ms: Math.round(now() - since), gained }); since = now();
  }
  return {
    answer(choice) { if (state !== "ask" || now() - since < guardMs || !(choice in questions[i].options)) return false; if (left() <= 0) { close(null); return false; } close(choice); return true; },
    settle(right, said) { if (state !== "ask" || now() - since < guardMs) return false; if (left() <= 0) { close(null, false, said); return false; } close(null, right, said); return true; },   // typed answers: after judgeTyped
    overrule() { const a = log.at(-1); if (state !== "shown" || !a || a.right || a.picked === null) return false; a.right = a.overruled = true; a.gained = points(0); score += a.gained; return true; },   // "I was right"
    next() { if (state !== "shown" || now() - since < guardMs) return false; i++; picked = null; since = now(); state = i < questions.length ? "ask" : "over"; return true; },
    tick() { if (state === "ask" && left() <= 0) close(null); },
    view: () => ({ state, number: i + 1, of: questions.length, question: questions[i] ?? null, picked, left: state === "ask" ? left() : 0, share: state === "ask" ? (limit() === Infinity ? 1 : left() / limit()) : 0, score, log }),
  };
}
```

- After an answer show three things: what was picked, what was right, and `why`. Let the player go on with a tap; an
  automatic jump after one second hides the interesting part.
- That needs room: in a test game the button for the next question was pushed off a 360 x 640 screen, and off every phone held sideways. After
  the answer, remove the options that were neither picked nor right, and keep the button stuck to the bottom edge. Sideways, put the options in two columns.
- Mark right and wrong with a sign and a word as well as a colour (`game-accessibility`).
- The clock runs on while the page is hidden. Otherwise a pause is time to look the answer up.
- Offer a mode without a clock (`seconds: () => Infinity`). Many people like quizzes and hate the timer.
- Speed is worth at most half of the answer itself. Otherwise fast guessing beats knowing.
- Options are buttons, at least 48 px high, one below the other on phones, and the text may wrap to three lines. Number
  keys 1 to 4 on a keyboard.

## Step 5: typed answers

"It marked my correct answer wrong" is the most common complaint. Be generous with spelling and strict with meaning.

```js
// typed.js: returns "right", "close" (let the player try again, without a penalty) or "wrong"
import { plain, toNumber } from "./bank.js";
const bare = (t) => plain(t).normalize("NFD").replace(/(\p{Script=Latin})\p{M}+/gu, "$1").normalize("NFC").replace(/[æœøłđß]/g, (c) => ({ æ: "ae", œ: "oe", ø: "o", ł: "l", đ: "d", ß: "ss" })[c]).replace(/^(the|a|an|el|la|los|las|le|les|der|die|das) (?=.)/, "").replace(/ /g, "");
export function typos(a, b) {                                                       // one swap of neighbours counts as one
  const d = Array.from({ length: a.length + 1 }, (_, i) => [i, ...Array(b.length).fill(0)]); for (let j = 1; j <= b.length; j++) d[0][j] = j;
  for (let i = 1; i <= a.length; i++) for (let j = 1; j <= b.length; j++) {
    d[i][j] = Math.min(d[i - 1][j] + 1, d[i][j - 1] + 1, d[i - 1][j - 1] + (a[i - 1] === b[j - 1] ? 0 : 1));
    if (i > 1 && j > 1 && a[i - 1] === b[j - 2] && a[i - 2] === b[j - 1]) d[i][j] = Math.min(d[i][j], d[i - 2][j - 2] + 1);
  }
  return d[a.length][b.length];
}
// others: the other questions (or plain names) whose answers must not count as a typo, such as every other country in a quiz about countries
export function judgeTyped(input, q, others = []) {
  const said = bare(input); if (!said) return "wrong";
  const good = [q.right, ...(q.accept ?? [])], number = toNumber(q.right);
  if (/^\D{0,3}-?\d[\d.,'\s]*\D{0,12}$/.test(q.right) && !Number.isNaN(number)) return toNumber(input) === number || good.some((g) => bare(g) === said) ? "right" : "wrong";   // 1912 is not a typo of 1812
  if (good.some((g) => bare(g) === said)) return "right";
  const rivals = others.filter((o) => typeof o === "string" || (o !== q && (!o.id || o.id !== q.id))).flatMap((o) => (typeof o === "string" ? [o] : [o.right, ...(o.accept ?? [])])).map(bare).filter((o) => !good.some((g) => bare(g) === o));
  if (rivals.includes(said)) return "wrong";
  const digits = (x) => x.replace(/\D/g, ""), slack = (b) => (/[^\p{Script=Latin}\p{Script=Cyrillic}\p{Script=Greek}\d]/u.test(b) ? 0 : b.length > 8 ? 2 : b.length > 4 ? 1 : 0);
  const off = Math.min(...good.map((g) => { const b = bare(g); if (digits(b) !== digits(said)) return 2; const allowed = slack(b), t = typos(said, b); return t <= allowed ? 0 : t <= allowed + 1 && b.length > 4 ? 1 : 2; }));
  const near = Math.min(...good.map((g) => typos(said, bare(g))));
  if (off === 0 && rivals.some((o) => typos(said, o) <= Math.min(slack(o), near + 1))) return "close";          // fits another answer just as well: ask for more
  return ["right", "close", "wrong"][off];
}
```

- Pass `others`: Iran is one letter from Iraq, Slovakia is close to Slovenia. Pass all questions of the same topic, so that their `accept` lists count too:
  in a test game "Bush Sr" was taken for a typo of "Bush Jr", and "George Bush" was right for both. Now the first is wrong and the second asks for more.
- `accept` needs what people really type: last names, initials, short forms. If a name fits two answers, put it in neither list.
- Remove words that anybody may add before you judge, such as "President" or "the city of".
- Do not judge while an input method is still composing (`event.isComposing`), or Enter sends half a Chinese or Japanese word.
- With `createQuiz`: "close" shows "almost, try again" and changes nothing; otherwise `quiz.settle(result === "right", text)`. Give more time, such as
  `secondsFor(q, { think: 15 })`: typing on a phone is slow. Focus the field without scrolling, and check the page with the keyboard open.
- Add a button "I was right" after a "wrong" (`quiz.overrule()`). It costs nothing in a solo game and shows which spellings are missing.

## Step 6: let the answers judge the questions

```js
// review.js: log = [{ player, id, right }], first answer of each player to each question only
export function reviewQuestions(bank, log, { least = 30 } = {}) {
  const by = new Map(), players = new Map();
  for (const a of log) { if (!by.has(a.id)) by.set(a.id, []); by.get(a.id).push(a); const p = players.get(a.player) ?? { n: 0, right: 0 }; p.n++; p.right += a.right ? 1 : 0; players.set(a.player, p); }
  return bank.map((q) => {
    const list = by.get(q.id) ?? [], n = list.length, chance = q.wrong?.length ? 1 / (q.wrong.length + 1) : 0; if (n < least) return { id: q.id, n, note: "too few answers" };
    const share = list.filter((a) => a.right).length / n, rest = (a) => { const p = players.get(a.player); return p.n > 1 ? (p.right - (a.right ? 1 : 0)) / (p.n - 1) : 0.5; };
    const mean = list.reduce((s, a) => s + rest(a), 0) / n; let up = 0, vx = 0;                     // do good players get it right more often?
    for (const a of list) { const x = rest(a) - mean; up += x * ((a.right ? 1 : 0) - share); vx += x * x; }
    const vy = n * share * (1 - share), link = vx && vy ? up / Math.sqrt(vx * vy) : 0, known = Math.max(0, (share - chance) / (1 - chance));
    const note = link < -2 / Math.sqrt(n) || (share < chance * 0.8 && link < 0.1) ? "answer key may be wrong" : share > 0.97 ? "everybody knows it" : Math.abs(link) < 1 / Math.sqrt(n) && share < 0.9 ? "does not tell good players from weak ones: unclear wording?" : "";
    return { id: q.id, n, share: +share.toFixed(2), link: +link.toFixed(2), level: known > 0.7 ? 1 : known > 0.4 ? 2 : 3, note };
  });
}
```

The strongest sign of a wrong key is that **good players** miss it more than weak ones. A question that
is simply hard does not look like that. With simulated players and 3 wrong keys among 48 questions, this found 68% of them with 60 players and 84% with 200, with
about one false alarm in 20 sets. So a note means "look it up", and no note proves nothing. With fewer than 30 players, look by hand at
what your best three testers missed, and add a "report this question" link.

## Honest limits

Everything the browser can show, a player can read, including the answers. Do not promise prizes for a leaderboard that is
checked only in the browser, and do not call mixed-up letters protection (`game-security`).

## Verification

1. **Set:** `checkBank` lists no problems, or each one is explained. No bot has `givesAway: true`.
2. **Facts:** blind pass done, number of disagreements and how each was settled. Sources opened: how many of how many.
3. **Position:** in 1000 rounds the right answer stands equally often in every place (except with `last`).
4. **No repeats** until the set is used up, then the oldest first. Save, reload, and play on.
5. **Typed:** for 5 answers try capitals, accents left out, one typo, an accepted other name, and the most similar wrong answer.
6. **Once only:** double tap on an option, tap through quickly, answer in the last instant, let the time run out.
7. **Screen:** the longest question with the longest options at 360 x 640 and 844 x 390, **before and after** answering: nothing cut off, options and the next button in reach without scrolling.
8. Play 10 questions with someone who did not write them. Every "but actually..." is a bug.

## Output format

```markdown
# Quiz: <name>
Questions: <n> | Topics: <n> | Levels 1/2/3: <n>/<n>/<n> | Fact check: <n> opened at the source, <n> blind pass only, <n> not checked
| Bot | Right | Chance | Gives it away |
|---|---|---|---|
Removed or corrected: <id, reason>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Ship the questions as a `.js` or `.json` file with a relative path. A game in several languages needs a set per language, checked by someone who
  reads it: puns, spellings and "well known" differ.
- Mark a set that was not fact-checked by a person as such in the game description.
