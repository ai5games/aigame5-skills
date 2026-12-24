---
name: level-editor-and-share
description: Adds a level editor to a tile-based browser game and lets players share their levels as a short text code or a link, with no server. Covers painting without gaps, undo by stroke, fill, one-of-a-kind tiles such as the start, checking a level, sharing only after the author has beaten it, a compact code that survives chat apps, safe reading of codes from strangers, copy and paste inside an embedded page, and keeping old codes working after an update. Use for "let players make levels", "share a level by link" or "my level codes broke after the update". Not for generating levels (`puzzle-level-maker`) and not for a public level list, which needs a server and moderation.
---

# Level editor and sharing

Players who build stay longer, and every shared level is an invitation. A whole small level fits into a
line of text, so no server is needed. The two hard parts are quiet ones: a stranger's code is untrusted
input, and a code posted today must still open next year.

## When to use

- Puzzle, platform, maze or tile games whose levels are a grid.
- The game's own levels are fun already, and playing one takes under 5 minutes.

**Not a good fit:** levels made of free shapes or large worlds, or a game with fewer than five kinds of tiles: there is nothing to build with.

## Decide first

| Question | Default | Why it matters |
|---|---|---|
| Largest level | 32 x 18 | Longer codes break in chats; small screens cannot edit more |
| Which tiles? | Those of the first ten levels | Half of the tiles give most of the fun and none of the special cases |
| Texts written by players? | No, not even a title | Every text needs moderation, and it is where attacks come from |
| Must the author beat it first? | Yes | Otherwise most shared levels are impossible |

## Step 1: the code

A level is `{ w, h, cells }`, where `cells` holds one tile number per square, row by row. Values for the whole level,
such as moves, time or the kind of goal, go into `settings`, a list of whole numbers. Look for them in the game's own level data first: a code without them opens as a different level.

```js
// level-code.js: "L1" + letters and digits. Nothing else, because chat apps turn _ * ~ into formatting.
export const LIMITS = { minSize: 3, maxW: 32, maxH: 18, tiles: 64, maxText: 2000 };   // tiles: room for 64 kinds, forever
const ABC = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
const check = (bytes) => { let s = 2166136261; for (const b of bytes) s = Math.imul(s ^ b, 16777619); s ^= s >>> 15; return [(s >>> 8) & 255, s & 255]; };
const toText = (bytes) => { let n = 1n, out = ""; for (const b of bytes) n = n * 256n + BigInt(b); while (n) { out = ABC[Number(n % 62n)] + out; n /= 62n; } return out; };
const toBytes = (text) => { let n = 0n; for (const c of text) n = n * 62n + BigInt(ABC.indexOf(c)); const out = []; while (n > 1n) { out.unshift(Number(n % 256n)); n /= 256n; } return n === 1n ? out : null; };
export function encode({ w, h, cells, settings = [] }) {
  const out = [w, h], number = (v) => { while (v > 127) { out.push((v & 127) | 128); v >>>= 7; } out.push(v); };
  for (let i = 0; i < cells.length;) { let n = 1; while (cells[i + n] === cells[i]) n++; number((n - 1) * LIMITS.tiles + cells[i]); i += n; }   // equal neighbours become one number
  settings.forEach(number);                                 // whole numbers from 0: moves, time, kind of goal
  return "L1" + toText([...out, ...check(out)]);
}
// Never throws and never trusts. Accepts the code alone or inside a message or a link.
// known: how many kinds of tiles this version of the game has. settings: [{ min, max, start }], in a fixed order.
export function decode(text, known, settings = []) {
  const bad = (why) => ({ ok: false, why }), found = String(text).slice(0, 20000).match(/(?<![0-9A-Za-z])L(\d)([0-9A-Za-z]{6,})(?![0-9A-Za-z])/);
  if (!found) return bad("no code"); if (found[1] !== "1") return bad("newer version"); if (found[2].length > LIMITS.maxText) return bad("too long");
  const all = toBytes(found[2]); if (!all || all.length < 5) return bad("damaged");
  const body = all.slice(0, -2), sum = check(body); if (sum[0] !== all.at(-2) || sum[1] !== all.at(-1)) return bad("damaged");
  const [w, h] = body, cells = []; if (w < LIMITS.minSize || h < LIMITS.minSize || w > LIMITS.maxW || h > LIMITS.maxH) return bad("wrong size");
  let i = 2; const number = () => { let v = 0, shift = 0, b; do { b = body[i++]; if (b === undefined || shift > 21) return -1; v |= (b & 127) << shift; shift += 7; } while (b & 128); return v; };
  while (cells.length < w * h) { const v = number(); if (v < 0) return bad("damaged");
    const tile = v % LIMITS.tiles, n = Math.floor(v / LIMITS.tiles) + 1; if (tile >= known) return bad("newer version"); if (cells.length + n > w * h) return bad("damaged");
    for (let k = 0; k < n; k++) cells.push(tile); }
  const given = []; while (i < body.length) { const v = number(); if (v < 0) return bad("damaged"); given.push(v); }
  const values = settings.map((s, k) => given[k] ?? s.start);  // a code from before a setting existed gets its start value
  if (given.length > settings.length || values.some((v, k) => v < settings[k].min || v > settings[k].max)) return bad("newer version");
  return { ok: true, level: { w, h, cells, ...(settings.length ? { settings: values } : {}) } };
}
```

Average length of codes made by this module: a 10 x 8 box puzzle 58 characters, a 20 x 12 platform level 73, a 32 x 18 platform level 143,
a 15 x 15 maze 176. Pure noise at 32 x 18 with all 64 tiles needs about 760. Of 20,000 codes with one wrong, missing or extra character, not one opened as a different level.

- **Tile numbers are a promise.** Never renumber or reuse one; add new kinds at the end. A tile that is gone stays readable and is replaced by something similar.
- **Rules are a promise too.** When jump height or speed changes, old levels may become impossible. Then write "L2" and play "L1" with the old values.
- **The order of the settings is a promise as well.** Add new ones at the end with a start value, and codes from before keep working.
- Need a direction or a link (a door and its key)? Make them separate tiles (`door red`, `key red`). Extra data per tile makes codes long.
- Keep five codes from each version in a test file, and decode them before every release.

## Step 2: the editor

```js
// editor.js: no drawing in here. single: tiles that exist at most once, such as the start. empty: what they leave behind.
// near and exists: only for other grids than squares, such as hexagons or staggered rows.
const FOUR = (x, y) => [[x + 1, y], [x - 1, y], [x, y + 1], [x, y - 1]];
export function createEditor(level, { single = [], empty = 0, maxUndo = 200, near = FOUR, exists = () => true, onChange = () => {} } = {}) {
  let now = { ...level, cells: [...level.cells] }, stroke = null, last = null; const undo = [], redo = [];
  const copy = (l) => ({ ...l, cells: [...l.cells] }), inside = (x, y) => x >= 0 && y >= 0 && x < now.w && y < now.h && exists(x, y);
  function put(x, y, tile) { if (!inside(x, y)) return; if (single.includes(tile)) now.cells.forEach((t, i) => { if (t === tile) now.cells[i] = empty; }); now.cells[y * now.w + x] = tile; }
  const begin = () => { if (!stroke) stroke = copy(now); };
  function end() { last = null; if (!stroke) return; const before = stroke; stroke = null;
    if (before.w === now.w && before.h === now.h && String(before.settings) === String(now.settings) && before.cells.every((t, i) => t === now.cells[i])) return;      // nothing changed: no empty undo step
    undo.push(before); if (undo.length > maxUndo) undo.shift(); redo.length = 0; onChange(); }
  const swap = (from, to) => { end(); if (!from.length) return false; to.push(copy(now)); now = from.pop(); onChange(); return true; };
  return {
    get level() { return copy(now); }, get canUndo() { return undo.length > 0; }, get canRedo() { return redo.length > 0; },
    paint(x, y, tile) {                                       // call for every pointer move; fast moves are joined by a line
      begin(); let [cx, cy] = last ?? [x, y]; const dx = Math.abs(x - cx), dy = -Math.abs(y - cy), sx = cx < x ? 1 : -1, sy = cy < y ? 1 : -1; let err = dx + dy;
      for (;;) { put(cx, cy, tile); if (cx === x && cy === y) break; const e = 2 * err; if (e >= dy) { err += dy; cx += sx; } if (e <= dx) { err += dx; cy += sy; } }
      last = [x, y];
    },
    end,                                                      // pointerup and pointercancel: the whole stroke is one undo step
    fill(x, y, tile) { if (!inside(x, y) || single.includes(tile)) return; end(); const old = now.cells[y * now.w + x]; if (old === tile) return; begin();
      const todo = [[x, y]]; while (todo.length) { const [a, b] = todo.pop(); if (!inside(a, b) || now.cells[b * now.w + a] !== old) continue;
        now.cells[b * now.w + a] = tile; todo.push(...near(a, b)); } end(); },
    set(k, value) { end(); begin(); const settings = [...(now.settings ?? [])]; settings[k] = value; now = { ...now, settings }; end(); },   // moves, time, kind of goal
    resize(w, h) { end(); begin(); const o = now; now = { ...o, w, h, cells: Array.from({ length: w * h }, (_, i) => { const x = i % w, y = Math.floor(i / w); return x < o.w && y < o.h && exists(x, y) ? o.cells[y * o.w + x] : empty; }) }; end(); },
    load(l) { end(); begin(); now = copy(l); end(); },         // a pasted level can be undone too
    undo: () => swap(undo, redo), redo: () => swap(redo, undo),
  };
}
```

```js
// editor-input.js: toCell({ clientX, clientY }) -> [x, y] in tiles, also outside the grid. One finger paints; a second finger ends the stroke, so two can pan.
export function connectEditor(el, editor, { toCell, tile, tool = () => "paint", redraw, step = Infinity }) {
  const fingers = new Set(); let painting = null, from = null; el.style.touchAction = "none";
  el.addEventListener("pointerdown", (e) => { if (e.button > 0) return; fingers.add(e.pointerId); if (fingers.size > 1) { editor.end(); painting = null; redraw(); return; }
    el.setPointerCapture(e.pointerId); const [x, y] = toCell(e); if (tool() === "fill") editor.fill(x, y, tile()); else { painting = e.pointerId; from = e; editor.paint(x, y, tile()); } redraw(); });
  el.addEventListener("pointermove", (e) => { if (e.pointerId !== painting) return;
    const dx = e.clientX - from.clientX, dy = e.clientY - from.clientY, n = Math.max(1, Math.ceil(Math.hypot(dx, dy) / step));      // step: 6 on hexagons or staggered rows, or a fast stroke has gaps
    for (let k = 1; k <= n; k++) editor.paint(...toCell({ clientX: from.clientX + dx * k / n, clientY: from.clientY + dy * k / n }), tile()); from = e; redraw(); });
  const up = (e) => { fingers.delete(e.pointerId); if (e.pointerId === painting) { painting = null; editor.end(); redraw(); } };
  el.addEventListener("pointerup", up); el.addEventListener("pointercancel", up);
  addEventListener("keydown", (e) => { if (!(e.ctrlKey || e.metaKey) || e.target.closest?.("input, textarea")) return; const k = e.key.toLowerCase();
    if (k === "z" || k === "y") { e.preventDefault(); if (k === "y" || e.shiftKey) editor.redo(); else editor.undo(); redraw(); } });
}
```

- **Hexagons or staggered rows** (bubble shooters): pass `near` (the neighbours of a square) and `exists` (false where a short row ends) to `createEditor`, and `step: 6` to
  `connectEditor`. `toCell` then returns the nearest square that exists. Without this, 6 of 10 fast strokes had gaps in a real bubble game, and fill stopped after 2 of 9 bubbles.
- Start with a small level that can be won, never with an empty grid. Changing something is easier than starting.
- "Play" is one button and takes under a second. After dying or pressing it again you are back in the editor, at the same place.
- Phones: tiles of at least 32 px. If the level is wider, pan with two fingers; the palette stays at the bottom under the thumb.
  "Play" and "Share" must be visible without scrolling at 360 x 640; a palette of 18 tiles pushes them out if nobody looks.
- Store the draft on the device after every stroke (`web-game-save`). A closed tab must not cost an evening.

## Step 3: only levels that work

```js
// draft.js: rules(level) -> list of problems, [] when fine. The author has to win exactly this version.
import { encode } from "./level-code.js";
export function createDraft(editor, rules) {
  let beaten = null;
  return { won(level) { beaten = encode(level); },             // call with the level that was played, not with the one in the editor
    state() { const level = editor.level, problems = rules(level), code = encode(level);
      return { problems, beaten: beaten === code, code: !problems.length && beaten === code ? code : null }; } };
}
export const basicRules = ({ start, goal }) => ({ cells }) => {
  const n = (t) => cells.filter((c) => c === t).length, out = []; if (n(start) !== 1) out.push("needs exactly one start"); if (n(goal) < 1) out.push("needs a goal"); return out;
};
```

A win counts only without bought helpers, extra moves or continues: switch them off in players' levels, or the level may be impossible for everyone else.
In a game that deals at random, a win shows that the level is possible, not that it is fair: suggest a few moves more than the author needed.
`rules` also refuses tiles on squares that do not exist, and things the game would drop or remove at the start.

Say what is missing next to the greyed-out share button ("Win your level to share it"). The game cannot prove to
others that a level was won: anyone can write a code by hand. So run `rules` again on every code that
comes in, and give the player a way out of every level.

## Step 4: sharing

```js
// share.js
export async function copyText(text) {
  try { await navigator.clipboard.writeText(text); return true; } catch { /* not allowed here: old way */ }
  const box = document.createElement("textarea"); box.value = text; box.readOnly = true; box.style.cssText = "position:fixed;top:0;opacity:0"; document.body.append(box); box.select();
  let ok = false; try { ok = document.execCommand("copy"); } catch { /* shown for copying by hand */ } box.remove(); return ok;
}
export const linkFor = (code, page = location.href) => page.split("#")[0] + "#level=" + code;   // after #: it is not sent to the server
export const codeFromAddress = () => new URLSearchParams(location.hash.slice(1)).get("level");
```

- The code itself always stays visible in a field that can be selected. If copying fails, the player still has it.
- **Reading the clipboard** asks for permission and is usually blocked in embedded pages. Offer a text field and use its
  `input` event: paste, and the level appears. `decode` finds the code in a whole message.
- **Links work only on your own page.** In a page embedded by a portal the address bar belongs to the portal, and the game never sees what is behind `#`. Use codes there.
- Listen for `hashchange` too: a second link opened in the same tab does not reload the page.
- Never open a level from a link right away over a running game. Show "Play shared level?" first, with a small picture drawn from the cells.
- Tell people what went wrong: "newer version" (reload the page), "damaged" (part of the code is missing), "no code".

## What not to build without a server

- **A public list of levels, likes, or authors' names.** These need storage, reports and somebody who looks at them. People draw rude things with tiles too.
- **Rankings on players' levels.** Anyone can build a level that is won in one second. Keep them out of the game's leaderboard and give no currency, statistics or achievements for them.

A good middle way: collect codes that players send, play them yourself and put the best ones into the game, with thanks to the author.

## Verification

1. **Round trip:** 1000 random levels of all sizes, encoded and decoded: identical.
2. **Damage:** change, remove or add one character in 1000 codes. Every one is refused or, in very rare cases, gives another valid level; nothing crashes.
3. **Hostile text:** empty, 5 MB of letters, `<img onerror>`, a size of 255 x 255, unknown tiles. An answer within 50 ms each, no error in the console.
4. **Chat:** send a code through the chat app your players use, in the middle of a sentence. Copy the whole message back in.
5. **Old codes:** the test file from earlier versions decodes to the same levels.
6. **Editor:** a fast diagonal stroke has no gaps; one undo removes all of it; a second start removes the first; undo brings the first one back.
7. **Beaten:** win, change one tile, then one setting: sharing is locked each time. Undo: open again.
8. **Reachable:** press every button at its real place on the screen, at 360 x 640 and in landscape. A test that calls `click()` does not notice a hidden one.
9. **Another device:** copy, paste, win, on a phone.

## Output format

```markdown
# Level sharing: <game name>
Grid up to <w> x <h> | Kinds of tiles: <n> | Code version: L<n>
| Level | Size | Code length |
|---|---|---|
Damage test: <n> refused, <n> other valid level, <n> crashes | Old codes: <n> of <n>
Sharing needs a win: yes / no | Shares by: code / link
Not checked: <item, reason>
```

## Publishing on AI Game5

- Share codes, not links: the game page does not pass its address on to the game. Copying is allowed there, reading the clipboard is not.
- Do not offer a text field for titles or messages. Keep the leaderboard to the game's own levels.
