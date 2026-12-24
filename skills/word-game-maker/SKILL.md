---
name: word-game-maker
description: Builds the parts of a browser word game that usually go wrong, with no server. Covers word lists (rights to use them, a small answer list next to a large accepted list, offensive words), accents and letters in languages other than English, colouring guesses with repeated letters, finding every word on a letter grid or from a set of letters, generating boards that always have enough words, shrinking a dictionary, and typing with a real keyboard, an on-screen keyboard or an input method. Use for guess-the-word, letter grid, anagram, spelling and typing games, or for "it says my word does not exist" and "the colours are wrong". Not for translating a game (`game-localization`) or for dialogue.
---

# Word game maker

Word games are small in code and large in details. Players forgive plain graphics. They do
not forgive a real word that is refused, an answer nobody has heard of, or a colour that is wrong.

## When to use

- Guess the word, letter grids, anagrams, word chains, crosswords, hangman, typing games.
- An existing word game with complaints about missing words, odd answers or wrong colours.

**Not a good fit:** games that must judge meaning (word association, "is this a fruit?"). A word list cannot do that.

## Step 1: two lists, not one

| List | Size | Used for | How |
|---|---|---|---|
| **Answers** | 300 to 3000 | What the game asks for or counts on | Common words only, and a person has read every one |
| **Accepted** | As large as possible | What a player may type | Everything in the dictionary, rare words too |

One list for both is the most common mistake: large, and the answer is a word nobody knows; small, and real words are refused.

- **Rights:** a word list can have a licence like any other file. Read the licence text that comes
  with it, today, and note source and terms in the credits. Some free dictionaries are "share-alike"
  and need attribution. Do not copy the list out of another game.
- **Never write the lists from memory.** An AI produces invented words, repeats and wrong lengths. Start from
  a real file, and use the AI only to suggest what to **remove** from the answers.
- **Sort by how common words are** with a frequency list, take the top, then read it. Without one, let the user read the answers.
- **Offensive words:** never as an answer, a hint or on a generated board. When a player types one, accept it quietly or
  say "not in the list", but do not scold.
- Remove from the answers: names, abbreviations, plain plurals and verb forms (`cars`, `asked`), spellings that differ by country.
- A refused word costs no turn. Save refused words on the device and show them to yourself after a test: that is the list of what is missing.

## Step 2: what is a letter?

Compare words only after both went through the same function.

```js
// letters.js: lang is a code like "es". KEEP: marks that make another letter in that language, not only an accent.
const KEEP = { es: "ñ", de: "äöü", sv: "åäö", fi: "åäö", da: "å", nb: "å", pl: "ąćęłńóśźż", tr: "çğıöşü", cs: "áčďéěíňóřšťúůýž", hu: "áéíóöőúüű", vi: null };
export function fold(word, lang = "en") {
  const lower = word.normalize("NFC").toLocaleLowerCase(lang).normalize("NFC"), keep = lang in KEEP ? KEEP[lang] : "";
  if (keep === null) return lower;                                          // null: every mark counts
  return [...lower].map((c) => (keep.includes(c) || !/\p{Script=Latin}/u.test(c) ? c : c.normalize("NFD").replace(/\p{M}/gu, ""))).join("");
}
const cut = typeof Intl !== "undefined" && Intl.Segmenter ? new Intl.Segmenter(undefined, { granularity: "grapheme" }) : null;
export const letters = (word) => (cut ? Array.from(cut.segment(word), (s) => s.segment) : [...word]);   // what a player calls one letter
```

- Fold for comparing, show the original: the player types `cancion`, the game shows `canción`.
- `KEEP` is a starting point. Ask a player of that language what the tiles should be.
- Never use `word.length` or `word[i]` outside plain English; use `letters(word)`.
- `"ß".toUpperCase()` is two letters, and Turkish has two kinds of i. Use `toLocaleUpperCase(lang)` for showing only, never for comparing.
- **Korean:** a syllable block is one letter here. For games with single sounds split it with `normalize("NFD")` on both sides.
- **Japanese:** choose kana only, and decide whether small kana equal large ones. **Chinese:** the letter is a character; guess
  idioms of four characters, or give a set of characters to choose from. Five empty tiles and 5000 possible characters are no game.

## Step 3: check the lists

```js
// check-lists.js: run in Node whenever a list changes
import { fold, letters } from "./letters.js";
export function checkLists(answers, accepted, { lang = "en", min = 2, max = 15, alphabet = null, blocked = [] } = {}) {
  const problems = [], all = new Set(accepted.map((w) => fold(w, lang))), bad = new Set(blocked.map((w) => fold(w, lang))), seen = new Map();
  for (const w of answers) {
    const f = fold(w, lang), n = letters(f).length, odd = letters(f).filter((c) => (alphabet ? !alphabet.includes(c) : !/^[\p{L}\p{M}]+$/u.test(c)));
    if (w !== w.trim()) problems.push([w, "space at the edge"]);
    if (n < min || n > max) problems.push([w, `${n} letters`]);
    if (odd.length) problems.push([w, "cannot be typed: " + odd.join(" ")]);
    if (!all.has(f)) problems.push([w, "not in the accepted list"]);
    if (bad.has(f)) problems.push([w, "blocked"]);
    if (seen.has(f)) problems.push([w, "same as " + seen.get(f)]); else seen.set(f, w);
  }
  return problems;                                                          // [] is the only good result
}
```

## Step 4: colour a guess

The classic bug: the answer has one E, the guess has two, and both light up.

```js
// judge.js: both arguments are arrays of letters, of the same length
export function judge(guess, answer) {
  const marks = Array(guess.length).fill("miss"), left = new Map();
  answer.forEach((c, i) => { if (guess[i] === c) marks[i] = "hit"; else left.set(c, (left.get(c) ?? 0) + 1); });   // exact places first
  guess.forEach((c, i) => { if (marks[i] !== "hit" && left.get(c) > 0) { marks[i] = "near"; left.set(c, left.get(c) - 1); } });
  return marks;
}
const RANK = { miss: 1, near: 2, hit: 3 };
export function keyColours(rounds) {                                        // rounds: [{ guess, marks }], for the on-screen keyboard
  const best = {}; for (const { guess, marks } of rounds) guess.forEach((c, i) => { if (!best[c] || RANK[marks[i]] > RANK[best[c]]) best[c] = marks[i]; }); return best;
}
```

Show the three states with a shape or a symbol too, not with colour alone, and announce the row for screen readers.

## Step 5: a dictionary in the browser

```js
// dictionary.js: words must be folded. A sorted list answers "is it a word?" and "does any word start like this?"
export function createDictionary(words) {
  const list = [...new Set(words)].sort(), set = new Set(list);             // plain sort(): never localeCompare here
  const first = (p) => { let lo = 0, hi = list.length; while (lo < hi) { const mid = (lo + hi) >> 1; if (list[mid] < p) lo = mid + 1; else hi = mid; } return lo; };
  return { list, has: (w) => set.has(w), starts: (p) => { const i = first(p); return i < list.length && list[i].startsWith(p); } };
}
// Smaller file: a digit says how many letters to keep from the word before. "0car1ow3s" = car, cow, cows
export function pack(words) {
  let before = "", out = ""; for (const w of [...new Set(words)].sort()) { let n = 0; while (n < 9 && n < w.length && w[n] === before[n]) n++; out += n + w.slice(n); before = w; } return out;
}
export function unpack(text) {
  let before = ""; return Array.from(text.matchAll(/(\d)(\D*)/g), (m) => (before = before.slice(0, Number(m[1])) + m[2]));
}
```

Measured with 204,000 English words: 2.1 MB as plain text and 620 KB after gzip; packed 880 KB and 410 KB
after gzip. Unpacking and building took about 60 ms together on a desktop computer; count on several times that
on a cheap phone, so do it behind the title screen. Under 20,000 words a plain text file is good enough. Leave out words that are longer than the game allows.

## Step 6: boards that always have enough words

```js
// board.js: cells are strings, so "qu" can share one tile
export function findWords(cells, width, dict, { min = 3 } = {}) {           // letter grid: neighbours in 8 directions, each tile once
  const found = new Map(), used = Array(cells.length).fill(false), path = [];
  const near = cells.map((_, i) => { const x = i % width, y = Math.floor(i / width), out = []; for (let dy = -1; dy < 2; dy++) for (let dx = -1; dx < 2; dx++) {
    const j = (y + dy) * width + x + dx; if ((dx || dy) && x + dx >= 0 && x + dx < width && j >= 0 && j < cells.length) out.push(j); } return out; });
  (function go(options, word) {
    for (const i of options) { if (used[i]) continue; const w = word + cells[i]; if (!dict.starts(w)) continue;
      used[i] = true; path.push(i); if (w.length >= min && dict.has(w) && !found.has(w)) found.set(w, [...path]); go(near[i], w); path.pop(); used[i] = false; }
  })(cells.map((_, i) => i), "");
  return found;                                                             // word -> tiles, also good for hints
}
export function fromLetters(tiles, words, { min = 3 } = {}) {               // anagram games: each tile once, any order
  const have = {}; for (const c of tiles) have[c] = (have[c] ?? 0) + 1;
  return words.filter((w) => { if (w.length < min || w.length > tiles.length) return false; const n = {}; for (const c of w) if ((n[c] = (n[c] ?? 0) + 1) > (have[c] ?? 0)) return false; return true; });
}
// common: a dictionary of words most people know. The board is judged by those, but every accepted word counts for the player.
export function makeBoard({ width = 4, height = 4, common, blocked = [], rng, wanted = [25, 80], longest = 6, tries = 2000 }) {
  const bag = common.list.join(""), bad = { has: (w) => blocked.includes(w), starts: (p) => blocked.some((w) => w.startsWith(p)) };
  const tile = () => bag[Math.floor(rng() * bag.length)];                   // letters as frequent as in real words
  const faults = (cells, words) => Math.max(0, wanted[0] - words.size) + Math.max(0, words.size - wanted[1])
    + 5 * Math.max(0, longest - Math.max(0, ...[...words.keys()].map((w) => w.length))) + 20 * findWords(cells, width, bad, { min: 1 }).size;
  let cells = Array.from({ length: width * height }, tile), words = findWords(cells, width, common), worst = faults(cells, words);
  for (let n = 1; worst > 0 && n <= tries; n++) {                           // change one tile, keep it when the board is no worse
    const next = [...cells]; next[Math.floor(rng() * next.length)] = tile();
    const w = findWords(next, width, common), f = faults(next, w); if (f <= worst) { cells = next; words = w; worst = f; }
  }
  if (worst > 0) throw new Error("no board after " + tries + " changes: lower wanted or longest, or use a bigger common list");
  return { cells, words };
}
```

- `rng` is seeded, so a board can be made again (`daily-challenge` has one). Keep the list in the same version, or old seeds give other boards.
- **Anagrams have more than one answer.** `listen` is also `silent`. Accept every word that fits, not only the one the game picked.
- For a set of letters start from a common word of 6 or 7 letters, then keep the set if `fromLetters` finds 8 to 25 common words.
- Show progress in common words ("18 of 32"), and count rare ones as a bonus. "You found 12%" of a full dictionary only discourages.

Measured on 4 x 4 tiles with 1,600 common words: 200 of 200 boards succeeded, 2 ms each on average. With 16 plainly random
letters 156 of 200 boards had fewer than 5 common words. Boards end up close to the lower number in `wanted`, so set that to what you really want.

## Step 7: typing

```js
// typing.js: letters by event.key (what is printed on the key), unlike action games, which use event.code (where it is)
export function createTyping({ onLetter, onDelete, onEnter, lang = "en" }) {
  const act = (key) => (key === "Enter" ? onEnter() : key === "Backspace" ? onDelete() : /^\p{L}$/u.test(key) && onLetter(key.toLocaleLowerCase(lang)));
  const down = (e) => {
    if (e.ctrlKey || e.metaKey || e.altKey || e.isComposing || e.target.closest?.("input, textarea, select, dialog, a")) return;
    if (e.key !== "Enter" && e.key !== "Backspace" && !/^\p{L}$/u.test(e.key)) return;
    e.preventDefault(); if (!e.repeat || e.key === "Backspace") act(e.key);               // otherwise Enter also clicks the button that has focus
  };
  addEventListener("keydown", down);
  return { press: act, destroy: () => removeEventListener("keydown", down) };             // press: for the on-screen keyboard
}
// Languages typed with an input method (Chinese, Japanese, Korean) need a real <input>. Enter first confirms the characters, then sends.
export function submitOnEnter(input, send) {
  input.addEventListener("keydown", (e) => { if (e.key !== "Enter" || e.isComposing || e.keyCode === 229) return;   // 229: Safari reports the confirming Enter this way
    e.preventDefault(); const text = input.value.trim(); if (text) send(text); });
}
```

- Phones: draw your own keyboard for alphabets. A focused `<input>` covers half the screen. Keys at least 44 px high and as wide as fits; three rows.
- Never listen to `input` events to check a word while an input method is composing.
- Take the letters of the on-screen keyboard from the answers, so none is missing (`ñ`, `ß`).
- A typing game measures `(correct characters / 5) / minutes` and compares character by character, with typographic quotes and dashes replaced by plain ones.

## Difficulty

Rank by how common the word is, not by its length: short rare words are harder than long common ones.
For guess-the-word, words with many one-letter neighbours (`light`, `night`, `might`, `fight`) are unfair with few guesses. Count
the answers that differ in one place, and leave out those with more than 5 neighbours or allow one more guess.

The answers are in the files the player downloads. Do not fight that; do not print them in the console, and
keep prizes away from boards that can be solved by a program.

## Verification

1. **Lists:** `checkLists` returns `[]`. Read 100 random answers aloud: every one is known.
2. **Colours:** these five give exactly these marks:

| Answer | Guess | Marks |
|---|---|---|
| `apple` | `allee` | hit near miss miss hit |
| `allee` | `apple` | hit miss miss near hit |
| `crane` | `eerie` | miss miss near miss hit |
| `level` | `belle` | miss hit near near near |
| `abbey` | `babes` | near near hit hit miss |

3. **Accents:** a word typed without accents, in capitals, and pasted in decomposed form is accepted.
4. **Boards:** 200 boards, 0 errors, 0 blocked words; retrace every found word on the tiles.
5. **Real words:** ask someone for 30 words they would try. More than 1 refused: the accepted list is too small.
6. **Typing:** on-screen key, then Enter on the real keyboard: exactly one submit. With an input method, the confirming Enter does not send.
7. **Size:** file size and loading time of the dictionary, measured.

## Output format

```markdown
# Word game check: <game name>
Type: <guess / grid / anagram / typing> | Language: <code> | Letters that count as their own: <list>
| List | Words | Source | Licence | Read by a person |
|---|---|---|---|---|
List problems: <n> | Colour cases: <n> of <n> | Boards: <n> made, <n> failed
Refused real words: <n> of 30
Not checked: <item, reason>
```

## Publishing on AI Game5

- Put the dictionary in the upload as a file with a relative path; load it once, and show the game before it has arrived.
- Name the word list and its licence in the credits. State the language of the words in the description.
- For a daily word use `daily-challenge`; for a leaderboard use one measure, such as guesses or words found.
