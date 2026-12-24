---
name: web-game-dialogue
description: Builds conversations for a browser game in plain JavaScript, with no engine and no story tool, and walks through every possible answer to prove that nobody gets stuck. Covers lines and choices as plain data, conditions and consequences, a text box with typing effect, names, portraits and choice buttons for mouse, touch, keyboard and gamepad, first press shows the whole line and second goes on, no answer chosen by accident, saving in the middle of a talk, translation, texts that are too long for the box, and a check that finds dead ends, endless circles, choices nobody ever sees and misspelled flags. Use for "talk to the villagers", "dialogue with choices", "typewriter text", "visual novel in the browser", "the conversation gets stuck" or "I skipped the answer by accident". Not for recorded voices (`web-game-voice`) or menus (`web-game-menus`).
---

# Web game dialogue

A conversation with six choices has dozens of ways through it. The writer tries three. The players find the one where the guard asks for a pass,
the only answer needs a pass, and the game is over without saying so.

## When to use

- People to talk to, a shop keeper with answers, a visual novel, a quest with consequences.
- Existing dialogue that gets stuck, repeats a reward, skips lines or jumps about while it is typing.

**Not a good fit:** a few hints on the screen (`first-minute-onboarding`), dialogue written in Ink, Yarn or Ren'Py (keep those tools), free chat with an AI.

## Step 1: words before code

- One thought per line, at most 2 to 3 short lines in the box. Spoken aloud it must sound like that person and nobody else.
- Something the player wants to know comes in the first two lines. What is only background goes into an answer that one may ask for.
- Choices say what will happen: "Pay 3 coins", not "OK". Two answers that lead to the same line are not a choice.
- Two to four choices. The last one always lets the player leave.

## Step 2: the talk as data

No functions in it. Only then can a program try every way, and a translator open the file.

```js
// inn.js
export const inn = { start: "hello", nodes: {
  hello: { who: "Mara", say: ["Welcome to the Old Mill.", { if: { night: true }, text: "Late for a walk, isn't it?" }], to: "ask" },
  ask: { who: "Mara", say: "What can I do for you?", ask: [
    { text: "A room, please. (3 coins)", if: { coins: { min: 3 } }, add: { coins: -3 }, set: { room: true }, to: "room" },
    { text: "Heard any news?", once: "heardNews", to: "news" },
    { text: "Nothing, thanks.", to: "bye" } ] },
  news: { who: "Mara", say: ["The bridge is out.", "Old Tom may know a way."], set: { knowsTom: true }, to: "ask" },
  room: { who: "Mara", say: "Second door on the left.", end: true },
  bye: { who: "Mara", say: "Mind the step.", end: true },
} };
```

| Word | Meaning |
|---|---|
| `if` | `{ flag: true }`, `{ flag: false }` (also when never set) or `{ coins: { min: 3, max: 9 } }`. All must hold |
| `set`, `add` | What changes: on a node when it is entered, on a choice when it is taken |
| `once` | Name of a flag: this choice can be taken one time only |
| `to` | The next node, or a list `[{ if: {...}, to: "a" }, { to: "b" }]`: the first that fits |
| `end` | The talk is over here on purpose. Without it a node that leads nowhere is a mistake |

## Step 3: the engine

```js
// talk.js: no screen, no time. state holds the flags and belongs to the game.
export const test = (c, s) => Object.entries(c ?? {}).every(([k, v]) => (v && typeof v === "object" ? (s[k] ?? 0) >= (v.min ?? -Infinity) && (s[k] ?? 0) <= (v.max ?? Infinity) : (s[k] ?? false) === v));
export const change = (e, s) => { const out = { ...s, ...e.set }; for (const [k, n] of Object.entries(e.add ?? {})) out[k] = (out[k] ?? 0) + n; if (e.once) out[e.once] = true; return out; };
const show = (story, id, s) => {
  const n = story.nodes[id]; if (!n) throw Error("no node: " + id);
  return { id, state: s, lines: [n.say ?? []].flat().map((l) => (typeof l === "string" ? { text: l } : l)).filter((l) => test(l.if, s)).map((l) => ({ who: l.who ?? n.who ?? null, face: l.face ?? n.face ?? null, text: l.text })), options: (n.ask ?? []).filter((c) => test(c.if, s) && !(c.once && s[c.once])), to: n.end ? null : typeof n.to === "string" ? n.to : ((n.to ?? []).find((r) => test(r.if, s))?.to ?? null), end: !!n.end };
};
export const enter = (story, id, s) => show(story, id, change(story.nodes[id] ?? {}, s));
export function createTalk(story, { state = {}, saved = null, live = () => ({}), onChange = () => {} } = {}) {      // live and onChange: only for a world that goes on meanwhile, see step 7
  let at, line = 0, over = false; const tell = (e) => { if (e?.set || e?.add || e?.once) onChange({ set: e.set, add: e.add, once: e.once }); };
  const go = (id, s) => { for (let i = 0; i < 100; i++) { at = enter(story, id, { ...s, ...live() }); tell(story.nodes[id]); line = 0; if (at.lines.length || at.options.length || !at.to) { over = !at.lines.length && !at.options.length; return; } id = at.to; s = at.state; } throw Error("goes round without a word: " + id); };      // nodes without words only lead on
  if (saved) { at = show(story, saved.id, saved.state); line = Math.min(saved.line, Math.max(0, at.lines.length - 1)); over = saved.over; } else go(story.start, state);      // loading shows the node, but does not give its reward again
  const last = () => line >= at.lines.length - 1;
  return {
    get view() { return { id: at.id, ...(at.lines[line] ?? { who: null, face: null, text: "" }), options: last() ? at.options : [], over }; }, get state() { return at.state; },
    next() { if (over) return false; if (!last()) { line++; return true; } if (at.options.length) return false; if (at.to) go(at.to, at.state); else over = true; return true; },
    choose(i) { const c = !over && last() ? at.options[i] : null; if (!c) return false; const s = change(c, { ...at.state, ...live() }); tell(c); go(c.to, s); return true; },
    save: () => ({ id: at.id, line, over, state: at.state }),
  };
}
```

## Step 4: walk through everything

```js
// check.js: starts = every state in which the player may begin this talk
import { enter, change } from "./talk.js";
export function check(story, starts = [{}], { maxStates = 20000, long = 110 } = {}) {
  const problems = new Map(), say = (id, what, way = []) => { const k = id + what; if (!problems.has(k)) problems.set(k, { id, what, way }); }, seen = new Map(), list = [], shown = new Set(), read = new Set(), written = new Set(starts.flatMap(Object.keys));
  const flags = (e) => { for (const x of [e.if, ...(Array.isArray(e.to) ? e.to.map((r) => r.if) : [])]) Object.keys(x ?? {}).forEach((k) => read.add(k)); for (const k of [...Object.keys(e.set ?? {}), ...Object.keys(e.add ?? {}), e.once ?? []].flat()) written.add(k); };
  for (const [id, n] of Object.entries(story.nodes)) { flags(n); const lines = [n.say ?? []].flat(); for (const l of [...lines, ...(n.ask ?? [])]) { if (typeof l === "object") flags(l); const t = typeof l === "string" ? l : l.text; if (!t?.trim()) say(id, "empty text"); else if (t.length > long) say(id, `long text (${t.length}): ${t.slice(0, 30)}...`); } for (const c of n.ask ?? []) if (!c.to) say(id, `choice leads nowhere: ${c.text}`); if (n.end && (n.to || n.ask)) say(id, "end, but goes on"); }
  for (const k of read) if (!written.has(k)) say(k, "asked for, but never set: misspelled?");
  const add = (id, s, from, word) => { const way = () => { const w = []; for (let i = from, t = word; i >= 0; i = list[i].from) { if (t) w.unshift(t); t = list[i].word; } return w; }; if (!story.nodes[id]) { say(id, "does not exist", way()); return -1; } const at = enter(story, id, s), key = id + JSON.stringify(Object.entries(at.state).sort()); if (seen.has(key)) return seen.get(key); seen.set(key, list.length); list.push({ at, from, word, out: [], way }); return list.length - 1; };
  for (const s of starts) add(story.start, s, -1, "");
  for (let i = 0; i < list.length; i++) {
    if (list.length > maxStates) return { status: "gave up", states: list.length, problems: [...problems.values()] };      // usually a number that grows for ever: give the choice a max or once
    const { at, out, way } = list[i]; for (const c of at.options) { shown.add(c); if (c.to) out.push(add(c.to, change(c, at.state), i, c.text)); } if (!at.options.length && at.to) out.push(add(at.to, at.state, i, "")); if (!at.options.length && !at.to && !at.end) say(at.id, "stuck here", way());
  }
  const back = list.map(() => []), good = list.flatMap((n, i) => (n.at.end ? [i] : [])), ok = new Set(good); list.forEach((n, i) => n.out.forEach((j) => j >= 0 && back[j].push(i))); for (const i of good) for (const j of back[i]) if (!ok.has(j)) { ok.add(j); good.push(j); }
  list.forEach((n, i) => { if (!ok.has(i) && n.out.some((j) => j >= 0)) say(n.at.id, "no way to an end from here", n.way()); });
  const been = new Set(list.map((n) => n.at.id)); for (const [id, n] of Object.entries(story.nodes)) if (!been.has(id)) say(id, "never reached"); else for (const c of n.ask ?? []) if (!shown.has(c)) say(id, `choice never offered: ${c.text}`);
  return { status: problems.size ? "problems" : "ok", states: list.length, ends: [...new Set(list.filter((n) => n.at.end).map((n) => n.at.id))], problems: [...problems.values()] };
}
```

`way` lists the answers that lead to the problem, so that you can play it yourself. Run the check whenever a text changes. A state the player can really have but that is missing
in `starts` is not checked: with no money, with the quest already done, when coming back a second time.

## Step 5: the typing effect

```js
// typer.js: the whole line is laid out from the start and only uncovered. Otherwise words jump to the next row while they are being typed.
export function createTyper(el, { speed = 40, calm = matchMedia("(prefers-reduced-motion: reduce)").matches } = {}) {
  const on = document.createElement("span"), off = document.createElement("span"); off.style.visibility = "hidden"; el.replaceChildren(on, off); let parts = [], n = 0, wait = 0;
  const put = () => { on.textContent = parts.slice(0, n).join(""); off.textContent = parts.slice(n).join(""); };
  return {
    set(text) { parts = globalThis.Intl?.Segmenter ? [...new Intl.Segmenter().segment(text)].map((s) => s.segment) : [...text]; n = calm || !speed ? parts.length : 0; wait = 0; put(); },      // whole signs, or emoji and accents fall apart
    tick(dt) { if (n >= parts.length) return; wait -= dt; const was = n; while (wait <= 0 && n < parts.length) { const c = parts[n++]; wait += 1 / speed + (n === parts.length ? 0 : /[.!?。！？…]/.test(c) ? 0.25 : /[,;:，、；：]/.test(c) ? 0.1 : 0); } if (n !== was) put(); },
    finish() { n = parts.length; put(); }, get done() { return n >= parts.length; },
  };
}
```

40 signs a second suits English, about 25 Chinese or Japanese. Offer "at once" in the settings: `speed: 0`.

## Step 6: the box

```html
<section id="talk" hidden aria-label="Conversation"><img class="face" alt="" hidden><b class="who"></b><p class="text" aria-hidden="true"></p><i class="more" aria-hidden="true">▼</i><div class="choices"></div><p class="live" aria-live="polite"></p></section>
```

```css
#talk { position: fixed; inset: auto 0 0; margin: 0 auto; max-width: 640px; box-sizing: border-box; padding: 12px 16px max(12px, env(safe-area-inset-bottom)); background: #101628f2; color: #fff; font: 18px/1.5 system-ui, sans-serif; border-radius: 14px 14px 0 0; }
#talk .text { margin: 4px 0; height: 4.5em; overflow-wrap: anywhere; }                         /* always three rows: the box does not jump */
#talk .choices { display: grid; gap: 8px; max-height: 40dvh; overflow: auto; margin: 0 -5px; padding: 5px; } #talk button { min-height: 44px; padding: 8px 14px; font: inherit; text-align: start; color: inherit; background: #2a3763; border: 2px solid #6d7fb8; border-radius: 10px; } #talk button:focus { outline: 3px solid gold; }
#talk .face { float: left; width: 72px; height: 72px; margin-right: 12px; object-fit: cover; } #talk .more { position: absolute; right: 16px; bottom: 10px; }
#talk .live { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); margin: 0; } #talk[hidden], #talk [hidden] { display: none; }
```

```js
// box.js
import { createTyper } from "./typer.js";
export function createBox(root, { speed = 40, wait = 350, behind = [], fill = (t) => t, onLine = () => {} } = {}) {
  const $ = (c) => root.querySelector(c), typer = createTyper($(".text"), { speed }), held = new Set(), log = []; let talk = null, done = null, offered = false, since = 0, opener = null;
  const buttons = () => [...root.querySelectorAll(".choices button")], early = () => performance.now() - since < wait, covered = () => !!document.querySelector("dialog:modal");      // a menu lies over the talk: the keys belong to the menu
  function close() { talk = null; root.hidden = true; for (const el of behind) el.inert = false; if (opener?.isConnected) opener.focus({ preventScroll: true }); opener = null; }
  function draw() {
    const v = talk.view; offered = false; $(".choices").replaceChildren(); $(".more").hidden = true; if (v.over) { const t = talk, f = done; close(); f(t.state); return; }
    const text = fill(v.text); root.hidden = false; $(".who").textContent = v.who ?? ""; $(".face").hidden = !v.face; if (v.face) $(".face").src = v.face; typer.set(text); $(".live").textContent = v.who ? `${v.who}: ${text}` : text; log.push([v.who, text]); onLine(v);
  }
  function offer() { offered = true; const o = talk.view.options; $(".more").hidden = o.length > 0; $(".choices").replaceChildren(...o.map((c) => Object.assign(document.createElement("button"), { type: "button", textContent: fill(c.text) }))); since = performance.now(); buttons()[0]?.focus({ preventScroll: true }); }
  function choose(i) { if (!talk || !offered || !buttons()[i]) return; if (early()) { since = performance.now(); return; } log.push([null, "> " + buttons()[i].textContent]); talk.choose(i); draw(); }      // whoever hammers Enter must stop for a moment first, or answers by accident
  function press() { if (!talk || covered()) return; if (!typer.done) { typer.finish(); offer(); } else if (talk.view.options.length) { const i = buttons().indexOf(document.activeElement); if (i >= 0) choose(i); else buttons()[0]?.focus(); } else { talk.next(); draw(); } }
  function move(d) { const b = buttons(); if (b.length) b[(b.indexOf(document.activeElement) + d + b.length) % b.length].focus(); }
  root.addEventListener("click", (e) => { if (!talk) return; const i = buttons().indexOf(e.target.closest("button")); if (i >= 0) choose(i); else if (!talk.view.options.length || !typer.done) press(); });
  addEventListener("keydown", (e) => {                                                      // a key that belongs to the talk never reaches the game, not even its repeats afterwards
    if (held.has(e.code) && e.repeat) { e.preventDefault(); e.stopImmediatePropagation(); return; } if (!talk || covered() || e.ctrlKey || e.metaKey || e.altKey) return; const n = /^Digit([1-9])$/.exec(e.code), go = e.code === "Enter" || e.code === "Space", dir = { ArrowUp: -1, ArrowDown: 1 }[e.code]; if (!n && !go && !dir) return;
    e.preventDefault(); e.stopImmediatePropagation(); held.add(e.code); if (e.repeat) return; if (go) press(); else if (dir) move(dir); else choose(n[1] - 1);
  }, true);
  addEventListener("keyup", (e) => { if (held.delete(e.code)) e.preventDefault(); }, true); addEventListener("blur", () => held.clear());
  return { press, move, log, get open() { return !!talk; }, run(t) { talk = t; opener = document.activeElement; for (const el of behind) el.inert = true; return new Promise((f) => { done = f; draw(); }); }, tick(dt) { if (!talk || covered()) return; typer.tick(dt); if (typer.done && !offered) offer(); }, stop() { if (talk) close(); } };
}
export function tooLong(root, texts) {                                                       // with the real font, at the smallest size: which texts do not fit?
  const el = root.querySelector(".text"), was = root.hidden, old = [...el.childNodes]; root.hidden = false; const bad = texts.filter((t) => { el.textContent = t; return el.scrollHeight > el.clientHeight + 1; }); el.replaceChildren(...old); root.hidden = was; return bad;
}
```

## Step 7: put together

```js
const box = createBox(document.querySelector("#talk"), { fill: (t) => t.replace(/\{(\w+)\}/g, (_, k) => state[k] ?? k) });
async function talkTo(story) { if (box.open) return; keys.clear(); state = await box.run(createTalk(story, { state })); save(state); }      // the consequences count when the talk is over
function frame(dt) { box.tick(dt); if (!box.open) update(dt); draw(); }                       // the world waits while somebody talks
```

- **Does the world go on meanwhile** (idle game, online, a clock)? Then the state at the end is old, and storing it would delete what was earned during the talk. Leave the result of `run` alone and give two functions:
  `createTalk(story, { state, live: () => ({ coins: game.coins }), onChange: (e) => { game = change(e, game); save(game); } })`. `live` is read again at every node, `onChange` takes only the difference.
- Game made of buttons and other elements? `createBox(root, { behind: [document.querySelector("#game")] })` makes them unusable during the talk. The box itself must not be inside.
- To save in the middle: keep the talk in a variable, store `talk.save()`, and load it with `createTalk(story, { saved })`.
- Gamepad: A calls `box.press()`, up and down call `box.move(-1)` and `box.move(1)`, each once per press (`web-game-menus`).
- `log` is everything said so far. A long story needs a screen to read it again.
- With voices: `onLine` starts the clip, going on stops it (`web-game-voice`).

**Translation:** take all texts out by their place, give back the same places. Conditions and nodes stay the same in every language.

```js
// texts.js
export function texts(story) { const out = {}; for (const [id, n] of Object.entries(story.nodes)) { [n.say ?? []].flat().forEach((l, i) => { out[`${id}.say.${i}`] = typeof l === "string" ? l : l.text; }); (n.ask ?? []).forEach((c, i) => { out[`${id}.ask.${i}`] = c.text; }); } return out; }
export function translate(story, map) { const t = (k, old) => map[k] ?? old; return { ...story, nodes: Object.fromEntries(Object.entries(story.nodes).map(([id, n]) => [id, { ...n, say: [n.say ?? []].flat().map((l, i) => (typeof l === "string" ? t(`${id}.say.${i}`, l) : { ...l, text: t(`${id}.say.${i}`, l.text) })), ...(n.ask && { ask: n.ask.map((c, i) => ({ ...c, text: t(`${id}.ask.${i}`, c.text) })) }) }])) }; }
```

## Verification

1. **`check` with all real starts:** status `ok`, and `ends` holds every ending you wrote.
2. **It can fail:** take the way out of one node, misspell one flag. Both are reported.
3. **Hammering:** press Enter ten times a second, and hold it down. No answer is chosen by accident, and the hero does not jump afterwards.
4. **Without a mouse, and with taps only:** one whole talk each.
5. **Nothing lost:** earn or lose something in the game during a talk, pay in the talk: both count. Open the pause menu over a talk: Enter belongs to the menu.
6. **Rewards once:** save on the line after a gift, load, go on: one gift.
7. **`tooLong`** at 360 px width is empty, for every language.
8. **Rows stay:** compare the line breaks at the start and at the end of typing.
9. **Screen reader:** the live text holds the whole line once, not letter by letter.
10. **Read aloud** by a person, once through every ending. NOT CHECKED if nobody did.

## Output format

```markdown
# Dialogue: <game>
| Talk | Nodes | States walked | Endings | Starts checked |
|---|---|---|---|---|
Flags: <name, set where, asked where>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Give the texts in the languages of your players (`game-localization`), at least the first conversation.
- Words written by players do not belong in a talk unless they are checked first.
