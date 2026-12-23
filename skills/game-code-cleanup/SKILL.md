---
name: game-code-cleanup
description: Splits a browser game that grew into one huge HTML or JavaScript file into small modules without changing how it plays. Records the game's exact behaviour first (same seed, same clock, same inputs, a fingerprint of every drawn frame), then moves code in small steps and compares after each one. Finds duplicate functions, unused code, scattered globals and inline handlers. Use when AI edits keep breaking other parts, when the file no longer fits in context, or before adding a big feature. Not for new projects (`web-game-starter`), not for bug fixing (`bug-report`) or speed (`web-game-performance`).
---

# Game code cleanup

Games built by prompting tend to become one file of several thousand lines: the same
function defined twice, state in forty globals, a fix here that breaks something there.
Asking for "a refactor" usually produces a rewrite that plays differently. This skill
moves code without rewriting it, and proves after each step that the game is the same.

## Ground rules

1. **Move, do not improve.** No renaming, no new patterns, no bug fixes, no tuning in the
   same step as a move. Write bugs you notice in a list for the user.
2. **One small step, one check, one commit.** If a step fails the check, undo it and take a smaller one.
3. **Never delete the original** until the user has played the result.
4. **No new tools.** Plain `<script>` files and ES modules need no bundler. Do not add
   TypeScript, a framework or a build step unless the user asks for it.
5. **Know when to stop.** The goal is that the next change touches one or two files, not perfect code.

**Skip it** when the file is under about 600 lines and changes go smoothly, or a deadline is
days away (`scope-cut`). Say so instead of doing it anyway.

## Step 1: safety copy and inventory

Use git: check `git status`, commit the working game first. No git: copy the folder and say where. Then run the inventory.

```js
// inventory.mjs: node inventory.mjs index.html [more.js ...]     Reads only, changes nothing.
import fs from "node:fs";
const parts = []; let raw = "";
for (const f of process.argv.slice(2)) {
  const text = fs.readFileSync(f, "utf8"); raw += text + "\n";
  const line = (i) => text.slice(0, i).split("\n").length;
  if (!/\.html?$/i.test(f)) { parts.push({ f, code: text, at: 1 }); continue; }
  for (const m of text.matchAll(/<script\b([^>]*)>([\s\S]*?)<\/script>/gi))
    if (!/\bsrc\s*=/i.test(m[1])) parts.push({ f, code: m[2], at: line(m.index + m[0].indexOf(">") + 1) });
  for (const m of text.matchAll(/<[a-z][^>]*?\s(on[a-z]+)\s*=\s*["']([^"']*)/gi)) console.log(`inline handler  ${f}:${line(m.index)}  ${m[1]}="${m[2]}"`);
}
// Blank out comments and strings (same length), so braces and names inside them do not count.
function blank(s) {
  let out = "", i = 0, prev = ""; const braces = [];             // braces: true = opened by ${ inside a template
  const hide = (to) => { out += s.slice(i, to).replace(/[^\n]/g, " "); i = to; };
  const quoted = (q, from) => { let j = from; while (j < s.length && s[j] !== q && !(q === "`" && s.startsWith("${", j))) j += s[j] === "\\" ? 2 : 1; return j; };
  const template = (from) => { const j = quoted("`", from); if (s[j] === "$") { hide(j + 2); braces.push(true); prev = "{"; } else { hide(j + 1); prev = "x"; } };
  while (i < s.length) {
    const c = s[i], two = s.slice(i, i + 2);
    if (two === "//") { const j = s.indexOf("\n", i); hide(j < 0 ? s.length : j); continue; }
    if (two === "/*") { const j = s.indexOf("*/", i + 2); hide(j < 0 ? s.length : j + 2); continue; }
    if (c === '"' || c === "'") { hide(quoted(c, i + 1) + 1); prev = "x"; continue; }
    if (c === "`") { template(i + 1); continue; }
    if (c === "/" && (!prev || /[=(,:;[!&|?{}+\-*%<>~^]/.test(prev) || /\b(return|typeof|case)\s*$/.test(out.slice(-12)))) {   // a regular expression, not a division
      let j = i + 1, set = false; while (j < s.length && s[j] !== "\n" && (set || s[j] !== "/")) { if (s[j] === "\\") j++; else if (s[j] === "[") set = true; else if (s[j] === "]") set = false; j++; }
      hide(j + 1); prev = "x"; continue;
    }
    if (c === "{") braces.push(false);
    if (c === "}" && braces.pop()) { template(i + 1); continue; }
    out += c; i++; if (/\S/.test(c)) prev = c;
  }
  return out;
}
const flat = (s) => { for (let old; old !== s;) { old = s; s = s.replace(/\([^()]*\)|\[[^\[\]]*\]|\{[^{}]*\}/g, " "); } return s.replace(/[(\[{].*/, " "); };
const decls = [];
for (const p of parts) {
  const code = blank(p.code); let depth = 0;
  const wrap = code.match(/^\s*(?:;\s*)?[!(]?\s*(?:async\s*)?(?:function\s*\w*\s*\(\s*\)|\(\s*\)\s*=>)\s*\{/);   // whole file inside (() => { ... })()
  const base = wrap ? (wrap[0].match(/[({]/g).length - wrap[0].match(/\)/g).length) : 0;
  p.scope = wrap ? `${p.f}:${p.at} ` : "";                  // wrapped files cannot clash with each other
  if (wrap) console.log(`wrapped file    ${p.f}:${p.at}  everything is inside one function; names below are local to it`);
  code.split("\n").forEach((l, i) => {
    if (depth === base) {
      const fn = l.match(/^\s*(?:export\s+)?(?:async\s+)?function\s*\*?\s*([\w$]+)/), cl = l.match(/^\s*(?:export\s+)?class\s+([\w$]+)/);
      const v = l.match(/^\s*(?:export\s+)?(const|let|var)\s+(.*)/);
      if (fn) decls.push({ kind: "function", name: fn[1], where: `${p.f}:${p.at + i}`, start: i, p });
      else if (cl) decls.push({ kind: "class", name: cl[1], where: `${p.f}:${p.at + i}`, start: i, p });
      else if (v) for (const n of flat(v[2]).matchAll(/(?:^|,)\s*([A-Za-z_$][\w$]*)\s*(?==|,|;|$)/g)) decls.push({ kind: v[1], name: n[1], where: `${p.f}:${p.at + i}`, start: i, p });
    }
    for (const ch of l) { if (ch === "{" || ch === "(" || ch === "[") depth++; else if (ch === "}" || ch === ")" || ch === "]") depth--; }
    if (depth <= base) for (const d of decls) if (d.p === p && d.end === undefined) d.end = i;
  });
  if (depth !== 0) console.log(`warning: brackets did not balance in ${p.f} (part at line ${p.at}); names after that point may be missing`);
}
const by = new Map(); for (const d of decls) { const id = d.p.scope + d.name; by.set(id, [...(by.get(id) || []), d]); }
const esc = (n) => n.replace(/\$/g, "\\$&"), uses = (n) => (raw.match(new RegExp(`(?<![\\w$])${esc(n)}(?![\\w$])`, "g")) || []).length;
for (const l of by.values()) if (l.length > 1) console.log(`defined ${l.length} times  ${l[0].name}  ${l.map((d) => d.where).join("  ")}   (the LAST one is what runs)`);
for (const l of by.values()) if (uses(l[0].name) === l.length) console.log(`maybe unused    ${l[0].name}  ${l[0].where}`);
for (const d of decls) if (d.kind === "function" && d.end - d.start > 80) console.log(`long function   ${d.name}  ${d.where}  ${d.end - d.start + 1} lines`);
const count = (k) => decls.filter((d) => d.kind === k).length;
console.log(`total: ${parts.reduce((n, p) => n + p.code.split("\n").length, 0)} script lines, ${count("function")} functions, ${count("class")} classes, ${count("let") + count("var")} changeable globals, ${count("const")} constants`);
```

It reads text, not meaning. "Maybe unused" still needs a search for names built as
strings (`window["on" + type]`). Odd formatting can confuse the bracket count; it warns then.

## Step 2: record how the game behaves now

The recorder replaces the clock, timers, animation frames and random numbers, so a run is
exactly repeatable, and fingerprints everything drawn on 2D canvases in each frame. Load it
**before** the game's scripts, in a test copy of the page or through browser automation.

```js
// recorder.js: rec.play(script, frames) → one fingerprint per frame
(() => {
  let now = 0, seq = 0, seed = 12345, h = 0, log = []; const frames = new Map(), timers = new Map(), T0 = 1.7e12, RealDate = Date;
  Math.random = () => { seed = (seed + 0x6d2b79f5) | 0; let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
  performance.now = () => now;
  window.Date = class extends RealDate { constructor(...a) { if (a.length) super(...a); else super(T0 + now); } static now() { return T0 + now; } };
  window.requestAnimationFrame = (f) => (frames.set(++seq, f), seq); window.cancelAnimationFrame = (id) => frames.delete(id);
  const timer = (every) => (f, ms = 0, ...a) => (timers.set(++seq, { f, a, due: now + Math.max(+ms || 0, 1), every: every ? Math.max(+ms || 0, 1) : 0 }), seq);
  window.setTimeout = timer(false); window.setInterval = timer(true); window.clearTimeout = window.clearInterval = (id) => timers.delete(id);
  const note = (s) => { log.push(s); for (let i = 0; i < s.length; i++) h = Math.imul(h ^ s.charCodeAt(i), 16777619); };
  const show = (v) => typeof v === "number" ? String(Math.round(v * 1000) / 1000) : v && typeof v === "object" ? v.src?.split("/").pop() || (Array.isArray(v) ? v.join() : v.constructor.name) : String(v);
  const P = CanvasRenderingContext2D.prototype;
  for (const k of Object.getOwnPropertyNames(P)) {
    const d = Object.getOwnPropertyDescriptor(P, k);
    if (typeof d.value === "function" && k !== "constructor") P[k] = function (...a) { note(`${k}(${a.map(show).join()})`); return d.value.apply(this, a); };
    else if (d.set) Object.defineProperty(P, k, { ...d, set(v) { note(`${k}=${show(v)}`); d.set.call(this, v); } });
  }
  function step(ms = 1000 / 60) {
    const end = now + ms;
    for (;;) { let id = 0, t = null; for (const [i, x] of timers) if (x.due <= end && (!t || x.due < t.due)) { id = i; t = x; }
      if (!t) break; now = Math.max(now, t.due); if (t.every) t.due += t.every; else timers.delete(id); t.f(...t.a); }
    now = end; const due = [...frames.values()]; frames.clear(); for (const f of due) f(now);
  }
  const fire = { key: (type, code, key = code) => (document.activeElement || document.body).dispatchEvent(new KeyboardEvent(type, { code, key, bubbles: true, cancelable: true })),
    mouse: (type, x, y) => { const el = document.elementFromPoint(x, y) || document.body, o = { clientX: x, clientY: y, bubbles: true, cancelable: true, pointerId: 1, isPrimary: true };
      el.dispatchEvent(type.startsWith("pointer") ? new PointerEvent(type, o) : new MouseEvent(type, o)); } };
  window.rec = {
    // script: { frameNumber: [["key","keydown","ArrowRight"], ["mouse","click",450,250]] }   keepLogOf: a frame to return in full
    play(script, count, { watch = () => "", keepLogOf = -1 } = {}) {
      const prints = []; let kept = null;
      for (let i = 0; i < count; i++) {
        h = 0x811c9dc5 | 0; log = []; for (const [kind, ...a] of script[i] || []) fire[kind](...a);
        step(); note(JSON.stringify(watch()) ?? ""); prints.push((h >>> 0).toString(16)); if (i === keepLogOf) kept = log;
      }
      return { prints, kept };
    },
  };
})();
```

1. Load the page, wait (in **real** time, from the automation) until images are loaded, then call `rec.play`.
2. Write a script that starts the game, plays, dies and restarts: 1,000 to 2,000 frames.
   Look at a screenshot at the end: it must show real play, not a title screen.
   Count the different fingerprints too: a handful in 1,000 frames means the game never started.
3. **Run it twice on the untouched game, each in a fresh page with empty storage.** The two
   lists must be identical. If not, find what is still random (a worker, a CSS animation,
   a video, network data) before going on.
4. **Check that it notices:** change one speed by 1% in a copy. The lists must differ.
5. Save the list as the baseline. Keep recorder, script and baseline outside the shipped folder.

After each step, compare lists. At the first different frame `n`, run old and new with
`keepLogOf: n` and compare the two logs: the first differing draw call names the culprit.

**WebGL games** (three.js, PixiJS, most Phaser): drawing is not recorded. Pass `watch`, a
function that returns the state that matters (`() => [score, lives, player.x, enemies.length]`).
Sound is not recorded either: list the sounds and listen, or ask the user to.

## Step 3: split into plain script files first

Do not jump to ES modules. Plain scripts share one global scope, so code moves without edits.

0. **File wrapped in `(() => { ... })()`?** Splitting it as it is would hide the parts from each
   other. Remove the wrapper first, as its own step. Names that clash with the browser (`name`,
   `top`, `status`, `event`) must be renamed then: the one exception to rule 1. If the wrapper began with `'use strict'`,
   repeat that line at the top of every new file. Check.
1. CSS → `style.css`. Same position in `<head>`.
2. The one `<script>` → `js/game.js`, loaded from the same place in the page. Check.
3. Cut pieces off the **top of the dependency order**, one per step, each with a check:

| Order | File | What goes in |
|---|---|---|
| 1 | `config.js` | Constants, level tables, enemy stats, text |
| 2 | `util.js` | Pure helpers: clamp, distance, random |
| 3 | `audio.js` | Sound setup and play functions |
| 4 | `input.js` | Listeners and key state |
| 5 | `render.js` | Everything that draws and changes nothing |
| 6 | `entities.js`, `levels.js` | Player, enemies, bullets, spawning |
| 7 | `main.js` | State, loop, start and restart. Loaded last |

**What goes wrong here:**

- **A function defined twice.** In one file the last definition wins from the very start.
  Keep that one, confirm with the check, delete the others. Do this **before** splitting:
  across files, code that runs between the two loads would get the earlier one.
- **Code that runs while loading.** In one file, a call can come before its function. Across
  files it cannot. Move startup calls to the end of `main.js`.
- **`const` or `let` used before its file has loaded** gives a ReferenceError. Fix the script order.
- **The same `let` or `const` name in two files** is a SyntaxError and the whole second file does not run.

For many games this is enough: small files, no edits. Ask the user whether to go on.

## Step 4: ES modules, when it is worth it

Worth it when several people or agents edit, or globals keep colliding. One file per step
is not possible for tangled files, so untangle state first, still as plain scripts:

1. Gather changeable globals into **one object**: `const G = { score: 0, lives: 3, enemies: [] }`
   in `state.js`, and replace `score` with `G.score` a few names per step. Watch for local
   variables and parameters with the same name, `{ score }` shorthand, and text in strings.
2. Then add `export` and `import` to all files in one step, with `<script type="module" src="js/main.js">`.

| Difference in a module | Symptom | Fix |
|---|---|---|
| Imported names are read-only | `Assignment to constant variable` | Change state through `G`, or a function in its own file |
| Nothing is global | `onclick="start()"` says `start is not defined` | `addEventListener` |
| Always strict mode | A forgotten `let` becomes a ReferenceError; `this` is `undefined` in plain functions | Declare it |
| Runs after the page is parsed | `DOMContentLoaded` still works; `document.write` does not | Usually nothing |
| Files importing each other | `Cannot access 'X' before initialization` | Move the shared part into a third file |
| Duplicate function names | SyntaxError | Should be gone since step 3 |
| Opened by double-click (`file://`) | Blocked, blank page | Use a local server, tell the user |

## Step 5: remove what is dead, then leave a map

- Delete an unused function only when the inventory says so, a search of all files
  (including HTML and strings) finds nothing, and the check passes without it.
- Do not delete unused images or sounds here; that is `asset-audit`.
- Write `CODEMAP.md`, at most 30 lines: each file, what it owns, where to change common
  things (speed, levels, text), and how to run the check. Future AI sessions read this
  instead of the whole game.

## Verification

1. Fingerprints equal to the baseline for the full script, at the final step and each step before.
2. A second script the refactoring did not use (another level, losing on purpose, pause) also matches.
3. Without the recorder, in a real browser: title → play → die → retry; zero console errors;
   screenshots at 900×500 and 340×600 match the original.
4. An old save from before the cleanup still loads (same storage keys).
5. Every file in the page loads (no 404), all paths relative.

**Failure:** "should behave the same" without fingerprints; a baseline that never left the
title screen; any gameplay change, even a better one. No browser: do the inventory and
step plan only, and write NOT CHECKED.

## Output format

```markdown
# Cleanup report: <game name>
Before: <files, lines, changeable globals> | After: <files, longest file, changeable globals>
Safety copy: <commit or folder> | Stage reached: plain scripts / modules

| Step | What moved | Frames compared | Result |
|---|---|---|---|

Duplicates removed: <name, which one was kept> | Dead code removed: <names>
Not covered by the check: <sound, WebGL drawing, ...>
Bugs noticed, not fixed: <file:line, what>
Code map: CODEMAP.md
```

## Publishing on AI Game5

- Inline `onclick=` attributes fail the publish check; step 4's `addEventListener` fix also solves that.
- Upload only the game: not the recorder, baseline, safety copy or `inventory.mjs`.
- Keep `index.html` at the root and the storage keys unchanged, so players keep their progress.
