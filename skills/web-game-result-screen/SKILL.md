---
name: web-game-result-screen
description: Builds the screen at the end of a round in a browser game and a picture of the result that players can share, in plain JavaScript without a library or server. Covers comparing with the best result before it is overwritten, saying one thing that makes people want to go again ("Only 34 short of your best", "100 more for silver"), times that are not rounded to a wrong record, counting up that can be skipped, a "Play again" button that nobody presses by accident while still hammering keys, a result card as PNG in three shapes with a picture out of the game, long names, big numbers, Arabic, Japanese and joined emoji, sharing, copying and saving with a way out where the browser forbids it, and a check that finds cut, tiny, overlapping or pale writing. Use for "game over screen", "results screen", "share my score", "score card image" or "new record". Not for menus in general (`web-game-menus`), covers for the store (`game-store-art`), replays (`web-game-replay`) or keeping leaderboards honest (`game-security`).
---

# Web game result screen

The end of a round decides whether there is another one. Most games show "Game over, 1200" there: no word on whether that was good, and a button that the player has already pressed by accident.
This skill makes three things out of it: **one true sentence about the round, the next round one press away, and a picture worth sending to somebody.**

## When to use

- A game with rounds has no end screen, or only a number.
- Players should be able to show their result to others.

**Not a good fit:** games without rounds, and stories, where the end needs peace and not numbers.

## Step 1: decide what counts

| Question | Good default |
|---|---|
| Which one number is the result? | The one the player thinks about while playing. Everything else is small |
| Is more better, or less? | Points: more. Time, moves: less |
| What goes with it? | Two or three numbers that explain the result: longest run, missed. Not eight |
| What is the next goal? | Fixed steps (bronze, silver, gold), so that a bad round has a goal as well |
| Which moment belongs in the picture? | The best moment of the round. Not the end: there the player has just lost |

## Step 2: one true sentence

```js
// judge.js: what is there to say about this round? No picture, no storage.
export function judge(value, best, { low = false, unit = 1, goals = [] } = {}) {          // low: less is better (time). unit: the smallest step that is shown
  const seen = (v) => Math.floor(v / unit + 1e-6), v = seen(value), b = best === null || best === undefined ? null : seen(best), better = (x, y) => (low ? x < y : x > y), reached = (g) => !better(seen(g.at), v);
  const kind = b === null ? "first" : better(v, b) ? "record" : v === b ? "equal" : "short", list = goals.slice().sort((x, y) => (low ? y.at - x.at : x.at - y.at)), next = list.find((g) => !reached(g)) ?? null;
  return { value, kind, gap: b === null ? 0 : Math.abs(v - b) * unit, medal: list.filter(reached).at(-1)?.name ?? null, next: next && { name: next.name, need: Math.abs(seen(next.at) - v) * unit }, best: b === null || better(v, b) ? value : best };
}
export const number = (n, lang) => new Intl.NumberFormat(lang).format(n);
export function clock(ms, places = 2) {                                                  // 83456 -> 1:23.45. Cut, never rounded: 59.999 s must not become 60.00
  const step = 1000 / 10 ** places, n = Math.floor(ms / step + 1e-6), per = 10 ** places, s = Math.floor(n / per), h = Math.floor(s / 3600), m = Math.floor(s / 60) % 60, two = (x) => String(x).padStart(2, "0");
  return `${h ? `${h}:${two(m)}` : m}:${two(s % 60)}${places ? `.${String(n % per).padStart(places, "0")}` : ""}`;
}
export const EN = {                                                                      // whole sentences, one function each, so that every language can order them its own way
  first: () => "Your first result. Now beat it!", record: (gap) => `New best! ${gap} better than before`, equal: () => "Exactly your best. Once more?",
  close: (gap) => `Only ${gap} short of your best`, goal: (need, name) => `${need} more for ${name}`, plain: (best) => `Your best is ${best}`,
};
export function headline(j, best, { say = EN, show = String, near = 0.1, low = false } = {}) {
  if (j.kind === "first" || j.kind === "equal") return say[j.kind](); if (j.kind === "record") return say.record(show(j.gap));
  if (j.gap <= Math.abs(best) * near) return say.close(show(j.gap)); if (j.next) return say.goal(show(j.next.need), j.next.name); return say.plain(show(best));
}
```

- **Read the old best, judge, then save.** The other way round every record is "Exactly your best". This is the most frequent mistake on these screens.
- **`unit` is the smallest step that is shown.** Without it two times that both read 12.34 can be a "record, 0.00 better". For times: `unit: 10` (milliseconds) together with `clock`.
- **Times are cut, not rounded.** 59.999 s is not 1:00.00, and a player with 59.99 has beaten the minute.
- **Order of what is said:** first result, record, equal, close to the best (within a tenth), next goal, otherwise the best. One sentence, not all of them.
- **Never belittle:** no "Too bad!", no "Only 200 points". `record` appears only for a real one, or it is worth nothing.
- **Other languages:** give `headline` a table like `EN` with whole sentences. Do not join pieces: the number stands somewhere else in every language.

## Step 3: the card

```js
// card.js: the result as a picture. Text never lies over the game picture, so it can always be read.
export const SHAPES = { wide: [1200, 630], square: [1080, 1080], tall: [1080, 1920] }, LOOK = { font: "system-ui, sans-serif", panel: "#14213d", text: "#ffffff", strong: "#ffd166", quiet: "#c9d3ea" };
const letters = (s) => (globalThis.Intl?.Segmenter ? [...new Intl.Segmenter(undefined, { granularity: "grapheme" }).segment(s)].map((x) => x.segment) : [...s]);

export function snap(canvas, into = document.createElement("canvas"), width = 1200) {     // call it right after drawing, in the same frame: a WebGL picture is gone afterwards. Quick enough for the middle of a round
  const k = Math.min(1, width / canvas.width); into.width = Math.max(1, Math.round(canvas.width * k)); into.height = Math.max(1, Math.round(canvas.height * k)); const g = into.getContext("2d"); if (k === 1) g.imageSmoothingEnabled = false; g.drawImage(canvas, 0, 0, into.width, into.height); return into;
}
export function blank(art) {                                                             // one single colour: the picture was missed. Slow, so only when the round is over
  const c = document.createElement("canvas"); c.width = c.height = 64; const g = c.getContext("2d", { willReadFrequently: true }); g.drawImage(art, 0, 0, 64, 64); const d = new Uint32Array(g.getImageData(0, 0, 64, 64).data.buffer); return d.every((v) => v === d[0]);
}
export function drawCard(g, w, h, card, look = {}) {
  const c = { ...LOOK, ...look }, art = card.art, side = art && w > h, pad = Math.round(Math.min(w, h) * 0.06), boxes = [], least = w * 0.033;
  const panel = !art ? [0, 0, w, h] : side ? [Math.round(w * 0.46), 0, w - Math.round(w * 0.46), h] : [0, Math.round(h * 0.44), w, h - Math.round(h * 0.44)];
  g.save(); g.fillStyle = c.panel; g.fillRect(0, 0, w, h);
  if (art) { const aw = side ? panel[0] : w, ah = side ? h : panel[1], k = Math.max(aw / art.width, ah / art.height), sw = aw / k, sh = ah / k, f = card.focus ?? { x: 0.5, y: 0.5 }, at = (size, part, p) => Math.min(size - part, Math.max(0, p * size - part / 2)); g.imageSmoothingEnabled = !card.pixels; g.drawImage(art, at(art.width, sw, f.x), at(art.height, sh, f.y), sw, sh, 0, 0, aw, ah); }
  const x = panel[0] + pad, y = panel[1] + pad, width = panel[2] - pad * 2, height = panel[3] - pad * 2; g.textAlign = "center"; g.textBaseline = "alphabetic";
  const set = (size, weight) => { g.font = `${weight} ${size}px ${c.font}`; };
  function write(role, text, cx, top, wide, high, color, weight, big = 1) {              // as large as fits; below the least size it is cut, by whole letters
    text = String(text); let size = Math.max(least, high * 0.78 * big), full = true; set(size, weight); const m = g.measureText(text).width; if (m > wide) { size = Math.max(least, size * wide / m); set(size, weight); while (size > least && g.measureText(text).width > wide) { size = Math.max(least, size * 0.985); set(size, weight); } }
    if (g.measureText(text).width > wide + 0.5) { full = false; const all = letters(text); while (all.length && g.measureText(all.join("") + "…").width > wide) all.pop(); text = all.join("") + "…"; }
    const s = g.measureText(text), up = s.actualBoundingBoxAscent, down = s.actualBoundingBoxDescent, base = top + (high + up - down) / 2; g.fillStyle = color; g.fillText(text, cx, base); boxes.push({ role, text, full, size, color, x: cx - s.width / 2, y: base - up, w: s.width, h: up + down, area: [cx - wide / 2, top, wide, high] });
  }
  function lines(text) {                                                                 // one to three lines of about the same length
    set(least * 1.15, 600); const parts = globalThis.Intl?.Segmenter ? [...new Intl.Segmenter(card.lang, { granularity: "word" }).segment(text)].map((s) => s.segment) : text.split(/(?<= )/), long = (s) => g.measureText(s.trim()).width;
    const fill = (limit) => { const out = [""]; for (const p of parts) if (!out.at(-1) || long(out.at(-1) + p) <= limit || /^[\s\p{P}]+$/u.test(p)) out[out.length - 1] += p; else out.push(p); return out.map((s) => s.trim()); };
    for (let n = 1; n <= 3; n++) for (let k = long(text) / n; k <= width; k += width / 40) { const all = fill(k); if (all.length <= n && all.every((s) => long(s) <= width)) return all; } return fill(width).slice(0, 3);
  }
  const say = card.headline ? lines(card.headline) : [], stats = (card.stats ?? []).slice(0, side ? 2 : 3), rows = [[1, "game"], [2.7, "score"], ...(card.label ? [[0.9, "label"]] : []), ...say.map((t) => [1.1, "say", t]), ...(stats.length ? [[1.9, "stats"]] : []), ...(card.name ? [[1, "name"]] : [])];
  const unit = Math.min(height / rows.reduce((n, r) => n + r[0], 0), w * 0.11); let top = y + (height - unit * rows.reduce((n, r) => n + r[0], 0)) / 2;
  for (const [n, role, text] of rows) {
    const high = n * unit, mid = x + width / 2;
    if (role === "game") write(role, card.game, mid, top, width, high, c.quiet, 700); else if (role === "score") write(role, card.score, mid, top, width, high, c.strong, 800); else if (role === "label") write(role, card.label, mid, top, width, high, c.quiet, 500); else if (role === "say") write(role, text, mid, top, width, high, c.text, 600); else if (role === "name") write(role, card.name, mid, top, width, high, c.quiet, 600);
    else { const part = width / stats.length, even = (n, size, weight) => { set(size * 0.78, weight); return Math.min(1, ...stats.map((s) => part * 0.92 / g.measureText(String(s[n])).width)); }, small = even(0, high * 0.45, 500), large = even(1, high * 0.55, 700); stats.forEach(([label, value], i) => { const cx = x + part * (i + 0.5); write("value", value, cx, top, part * 0.92, high * 0.55, c.text, 700, large); write("stat", label, cx, top + high * 0.55, part * 0.92, high * 0.45, c.quiet, 500, small); }); }
    top += high;
  }
  g.restore(); return { boxes, panel, least, pad };
}
export async function makeCard(card, shape = "wide", look = {}) {
  const [w, h] = SHAPES[shape], c = document.createElement("canvas"); c.width = w; c.height = h; const words = [card.game, card.score, card.headline, card.name, ...(card.stats ?? []).flat()].join(" ");
  await Promise.race([Promise.all([500, 600, 700, 800].map((n) => document.fonts.load(`${n} 40px ${look.font ?? LOOK.font}`, words))), new Promise((r) => setTimeout(r, 2000))]).catch(() => {});      // a web font that is not there yet would be drawn as another one
  let blob; try { drawCard(c.getContext("2d"), w, h, { ...card, art: card.art && !blank(card.art) ? card.art : null }, look); blob = await new Promise((r) => c.toBlob(r, "image/png")); } catch (e) { throw e.name === "SecurityError" ? Error(`picture from another site in the card: ${e.message}`) : e; }
  if (!blob) throw Error("no picture");
  const slug = String(card.game).toLowerCase().normalize("NFKD").replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "") || "result"; return new File([blob], `${slug}-${shape}.png`, { type: "image/png" });
}
```

- Picture and writing lie **side by side**, never on top of each other. Then the writing can be read with every picture, without shadows and outlines.
- `wide` for links and chats, `square` for most networks, `tall` for stories. In the wide shape there is room for two of the numbers, so put the most important first.
- **`snap(canvas)` right after drawing, in the same frame.** A moment later a WebGL picture is empty. `makeCard` notices a picture of one single colour and does without it. For pixel art add `pixels: true` to the card.
- `focus: { x: 0.5, y: 0.8 }` says which part of the picture must stay when it is cut to shape: usually the player.
- Only pictures of your own go into the game canvas. One from another site without permission locks the canvas, and no picture can be saved any more.
- What the card says must be true for a stranger: name of the game, number **with its word** ("1,200 points"). No address in the picture if it could change. Nothing that spoils the solution of a daily puzzle.
- A player's name only if they typed it in for this purpose.

## Step 4: hand it on

```js
// share.js: hand the finished picture on. Make it before the button is pressed: after a wait the browser no longer counts the tap.
export function ways(file) {
  let share = false; try { share = !!navigator.canShare?.({ files: [file] }); } catch { /* not here */ }
  return { share, copy: !!(navigator.clipboard?.write && globalThis.ClipboardItem), save: true };
}
export async function hand(way, file, text = "") {                                       // -> "done", "closed" (changed their mind) or "failed" (offer the next way)
  try {
    if (way === "share") await navigator.share({ files: [file], text }); else if (way === "copy") await navigator.clipboard.write([new ClipboardItem({ [file.type]: file })]);
    else { const a = document.createElement("a"), url = URL.createObjectURL(file); a.href = url; a.download = file.name; document.body.append(a); a.click(); a.remove(); setTimeout(() => URL.revokeObjectURL(url), 60000); }
    return "done";
  } catch (e) { return e.name === "AbortError" ? "closed" : "failed"; }
}
export async function copyText(text) { try { await navigator.clipboard.writeText(text); return "done"; } catch { return "failed"; } }
```

```js
// picture.js: the window with the finished picture. Works on its own, also from a result screen you already have
import { ways, hand } from "./share.js";
const WORDS = { share: "Share", copy: "Copy picture", save: "Save picture", close: "Close", copied: "Copied", saved: "Look in your downloads. Nothing there? Hold or right-click the picture.", failed: "That did not work here. Hold or right-click the picture to save it.", none: "The picture could not be made.", making: "Making the picture…" };
export function showPicture(file, { alt = "", line = "", words = {}, host = document.body } = {}) {      // file: from makeCard, finished or still on its way
  const t = { ...WORDS, ...words }, from = document.activeElement, make = (tag, text = "") => Object.assign(document.createElement(tag), { textContent: text }), box = make("dialog"), note = make("p", t.making), row = make("div"), close = make("button", t.close); let url;
  box.className = "result-picture"; row.className = "result-row"; note.setAttribute("role", "status"); close.type = "button"; close.autofocus = true; row.append(close); box.append(note, row); host.append(box);
  for (const type of ["keydown", "keyup", "pointerdown", "pointerup", "click"]) box.addEventListener(type, (e) => e.stopPropagation());      // the game behind it hears nothing
  box.addEventListener("close", () => { URL.revokeObjectURL(url); box.remove(); if (from?.isConnected) from.focus({ preventScroll: true }); }); close.onclick = () => box.close(); box.showModal();
  Promise.resolve(file).then((f) => {
    if (!box.isConnected) return; const img = make("img"), can = ways(f); img.src = url = URL.createObjectURL(f); img.alt = alt; box.prepend(img); note.textContent = "";
    for (const w of ["share", "copy", "save"]) if (can[w]) { const b = make("button", t[w]); b.type = "button"; b.onclick = async () => { const r = await hand(w, f, line); note.textContent = r === "failed" ? t.failed : r === "done" ? { copy: t.copied, save: t.saved }[w] ?? "" : ""; if (r === "failed") { b.remove(); close.focus(); } }; close.before(b); }
  }, (e) => { console.warn(e); note.textContent = t.none; }); return box;
}
```

The browser allows sharing and copying only right after a tap. If the picture is made only then, the time may be over. That is why the screen begins with it as soon as the round is over.
What is allowed depends on where the game runs. Inside another page sharing is mostly forbidden, copying often, and saving can be blocked **without any error**. So the picture itself is always visible: holding or right-clicking it works nearly everywhere.
`showPicture(file, { alt, line, words, host })` needs nothing from step 5. `file` may still be on its way.

## Step 5: the screen

```js
// screen.js: the result on the screen: calm for a moment, counts up, and "Play again" never pressed by accident
import { makeCard } from "./card.js"; import { showPicture } from "./picture.js";
const WORDS = { again: "Play again", picture: "Share picture", back: "Back" };
export function createResult(root, { onAgain, onBack, wait = 600, words = {} }) {
  const t = { ...WORDS, ...words }, el = (tag, props = {}, ...kids) => { const n = Object.assign(document.createElement(tag), props); n.append(...kids); return n; }, held = new Set(); let run = 0, stop = () => {};
  const calm = matchMedia("(prefers-reduced-motion: reduce)");
  addEventListener("keydown", (e) => { held.add(e.code); if (root.hidden || root.querySelector("dialog[open]")) return; if (root.dataset.open !== "yes") { if (["Enter", "Space"].includes(e.code)) e.preventDefault(); stop(); } else if (e.repeat && ["Enter", "Space"].includes(e.code)) e.preventDefault(); else if (e.code === "Escape" && onBack && !e.repeat) { e.preventDefault(); leave(onBack); } }, true);
  addEventListener("keyup", (e) => held.delete(e.code), true); addEventListener("blur", () => held.clear());
  const leave = (then) => { run++; root.hidden = true; then(); };
  function show({ value, show: text, headline = "", stats = [], card, line = "", shape = "wide", look }) {
    const id = ++run, score = el("p", { className: "result-score" }), say = el("p", { className: "result-say", textContent: headline }), again = el("button", { type: "button", textContent: t.again, className: "result-again" }), picture = card && el("button", { type: "button", textContent: t.picture }), back = onBack && el("button", { type: "button", textContent: t.back }), buttons = [again, picture, back].filter(Boolean);
    const list = el("dl", {}, ...stats.map(([k, v]) => el("div", {}, el("dt", { textContent: k }), el("dd", { textContent: v }))));
    root.replaceChildren(el("h2", { textContent: card?.game ?? "" }), score, say, list, el("div", { className: "result-row" }, ...buttons));
    score.setAttribute("aria-hidden", "true"); say.setAttribute("role", "status"); say.setAttribute("aria-label", `${text(value)}. ${headline}`); root.hidden = false; root.dataset.open = "";
    let from = performance.now(), done = calm.matches; stop = () => { if (performance.now() - from > 150) done = true; }; root.onpointerdown = () => stop();
    const count = (now) => { if (id !== run) return; const k = done ? 1 : Math.min(1, (now - from) / 900); score.textContent = text(k === 1 ? value : Math.round(value * (1 - (1 - k) ** 3))); if (k < 1) requestAnimationFrame(count); }; score.textContent = text(done ? value : 0); requestAnimationFrame(count);
    for (const b of buttons) b.setAttribute("aria-disabled", "true");
    const free = () => { if (id !== run) return; if (performance.now() - from < wait || held.has("Enter") || held.has("Space")) return setTimeout(free, 50); root.dataset.open = "yes"; for (const b of buttons) b.removeAttribute("aria-disabled"); again.focus({ preventScroll: true }); }; free();
    const ready = () => root.dataset.open === "yes" && id === run; again.addEventListener("click", () => { if (ready()) leave(onAgain); }); back?.addEventListener("click", () => { if (ready()) leave(onBack); });
    if (!picture) return; const file = makeCard(card, shape, look); file.catch(() => {});       // begins now, so it is finished when somebody asks for it
    picture.addEventListener("click", () => { if (ready()) showPicture(file, { alt: `${card.game}: ${card.score}. ${card.headline ?? ""}`, line, words, host: root }); });
  }
  return { show, hide() { run++; root.hidden = true; } };
}
```

- **"Play again" is the first button, has the focus, and works after 0.6 s**, but only when Enter and Space have been let go. Whoever still hammers the jump button sees their result.
- **Counting up ends with any key or tap** and is left out for people who asked for less motion. It is decoration; nobody waits for it.
- Screen readers get one sentence with the final number, not every step of the counting.
- `onBack` adds a button to the title or the map, and Escape does the same. Without it the only way out of the result is another round.
- `words` holds the labels of all buttons for other languages, those of the picture window as well.

The page and a small game that uses all of it:

```html
<!DOCTYPE html><html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Star catcher</title>
<style>
  body { margin: 0; height: 100dvh; background: #0b1020; color: #fff; font: 16px/1.4 system-ui, sans-serif; overflow: hidden; touch-action: manipulation }
  canvas { position: absolute; inset: 0; width: 100%; height: 100% }
  #result { position: absolute; inset: 0; overflow: auto; display: grid; align-content: safe center; justify-items: center; gap: 10px; padding: 16px; background: #0b1020e6; text-align: center }
  #result[hidden] { display: none } #result > :not(dialog) { margin: 0 } #result h2 { font-size: 18px }
  .result-score { font-size: clamp(40px, 14vmin, 88px); font-weight: 800; line-height: 1; color: #ffd166; font-variant-numeric: tabular-nums }
  .result-say { font-size: 20px } dl { display: flex; flex-wrap: wrap; justify-content: center; gap: 6px 24px } dt { color: #c9d3ea } dd { margin: 0; font-weight: 700; font-size: 20px }
  .result-row { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px } button { min-height: 48px; padding: 0 20px; border: 2px solid #c9d3ea; border-radius: 10px; background: none; color: inherit; font: inherit }
  .result-again { background: #ffd166; border-color: #ffd166; color: #14213d; font-weight: 700 } button[aria-disabled=true] { opacity: .45 } button:focus-visible { outline: 3px solid #fff; outline-offset: 3px }
  dialog { max-width: min(560px, calc(100vw - 32px)); max-height: calc(100dvh - 24px); box-sizing: border-box; padding: 14px; border: 0; border-radius: 12px; background: #1c2742; color: inherit } dialog::backdrop { background: #000a } dialog img { display: block; margin: 0 auto 10px; max-width: 100%; max-height: 50dvh } dialog p:empty { display: none }
</style>
<canvas id="view"></canvas><section id="result" aria-label="Result" hidden></section>
<script type="module" src="game.js"></script></html>
```

```js
// game.js: catch stars for 20 seconds, with the arrow keys or a finger
import { judge, headline, number } from "./judge.js"; import { snap } from "./card.js"; import { createResult } from "./screen.js";
const view = document.querySelector("#view"), g = view.getContext("2d"), KEY = "star-catcher.best", GOALS = [{ name: "bronze", at: 500 }, { name: "silver", at: 1500 }, { name: "gold", at: 3000 }], show = (n) => number(n, "en"), keys = new Set(); let s, last = 0, finger = null, art = null;
const read = () => { try { const v = JSON.parse(localStorage.getItem(KEY)); return Number.isFinite(v) ? v : null; } catch { return null; } }, write = (v) => { try { localStorage.setItem(KEY, JSON.stringify(v)); } catch { /* full or not allowed */ } };
const start = () => { s = { left: 20, score: 0, run: 0, longest: 0, missed: 0, x: 0.5, stars: [], next: 0, over: false }; art = null; }, result = createResult(document.querySelector("#result"), { onAgain: start });
function end() {
  s.over = true; const old = read(), j = judge(s.score, old, { goals: GOALS }), say = headline(j, old, { show }), stats = [["Longest run", show(s.longest)], ["Missed", show(s.missed)]]; write(j.best);      // read the old best, judge, and only then save the new one
  result.show({ value: s.score, show, headline: say, stats, line: `Star catcher: ${show(s.score)}. ${say}`, card: { game: "Star catcher", score: show(s.score), label: "points", headline: say, stats, art } });
}
function step(dt) {
  s.left -= dt; s.x = finger ?? Math.min(1, Math.max(0, s.x + ((keys.has("ArrowRight") ? 1 : 0) - (keys.has("ArrowLeft") ? 1 : 0)) * dt)); if ((s.next -= dt) < 0) { s.next = 0.45; s.stars.push({ x: 0.05 + Math.random() * 0.9, y: 0 }); }
  for (const o of s.stars) { o.y += dt * 0.6; if (o.y > 0.88 && !o.gone) { o.gone = true; if (Math.abs(o.x - s.x) < 0.09) { s.run++; s.longest = Math.max(s.longest, s.run); s.score += 50 + 10 * Math.min(10, s.run); if (s.run === 5) shoot = true; } else { s.run = 0; s.missed++; } } } s.stars = s.stars.filter((o) => !o.gone);
}
let shoot = false;
function draw() {
  const w = (view.width = innerWidth), h = (view.height = innerHeight); g.fillStyle = "#0b1020"; g.fillRect(0, 0, w, h); g.fillStyle = "#ffd166"; for (const o of s.stars) { g.beginPath(); for (let i = 0; i < 10; i++) { const r = i % 2 ? 6 : 14, a = i * Math.PI / 5; g.lineTo(o.x * w + r * Math.sin(a), o.y * h - r * Math.cos(a)); } g.fill(); }
  g.fillStyle = "#7bdff2"; g.fillRect((s.x - 0.08) * w, h * 0.9, w * 0.16, 14); if (shoot || (s.left <= 0 && !art)) { art = snap(view); shoot = false; }      // the picture shows a good moment and not the end
  g.fillStyle = "#fff"; g.font = "700 20px system-ui"; g.fillText(`${show(s.score)}   ${Math.max(0, Math.ceil(s.left))}`, 16, 32);
}
function frame(now) { const dt = Math.min(0.05, (now - last) / 1000); last = now; if (!s.over) { step(dt); draw(); if (s.left <= 0) end(); } requestAnimationFrame(frame); }
addEventListener("keydown", (e) => { if (/^Arrow/.test(e.key) && !s.over) e.preventDefault(); keys.add(e.key); }); addEventListener("keyup", (e) => { keys.delete(e.key); if (/^Arrow/.test(e.key)) finger = null; }); view.addEventListener("pointermove", (e) => { finger = e.clientX / innerWidth; }); view.addEventListener("pointerdown", (e) => { finger = e.clientX / innerWidth; });
start(); requestAnimationFrame(frame); globalThis.demo = { get s() { return s; }, end, result, get art() { return art; } };
```

**An existing game** has one of two forms:

- **No result, or only a line of text:** use all of it. Find the one place where a round ends, read the old best, `judge`, save, `result.show`. Start the new round in `onAgain` with the same function as the first one. A game that has its own "press jump to start again" must lose it: while the result is open, jump, tap and gamepad do nothing in the game.
- **A result screen of its own that people like:** keep it. Take `judge` and `headline` for the sentence, begin with `makeCard` when the screen opens, and add one button that calls `showPicture`.

In both cases:

- **Take the picture before the numbers are drawn on it.** Otherwise the card shows the score twice, and the one in the picture is older. In `draw`, that is the line above the one that writes the score.
- **Take one at the start and replace it at better moments,** always into the same canvas: `art = snap(view, art ?? undefined)`. One copy takes about 0.1 ms. "Better" is something the game knows already: most things falling at once, just over an obstacle, a long run. Not at the very end, when the field may have been cleared.
- **Games with levels:** the goals are the points for the stars of this level, the label says which level, and there is a picture only after a win. A best of 0 in the save means "never won", so hand over `null`.
- The style of the page may reach the new window (`dialog button { width: 100% }`). Look at it once.

## Step 6: check the card with the worst texts

```js
// cardcheck.js: draws the card with the worst texts there are and measures what became of them. For testing only.
import { SHAPES, LOOK, drawCard } from "./card.js";
const light = (hex) => { const v = [1, 3, 5].map((i) => parseInt(hex.slice(i, i + 2), 16) / 255).map((x) => (x <= 0.04045 ? x / 12.92 : ((x + 0.055) / 1.055) ** 2.4)); return 0.2126 * v[0] + 0.7152 * v[1] + 0.0722 * v[2]; };
const contrast = (a, b) => { const [x, y] = [light(a), light(b)].sort((p, q) => q - p); return (x + 0.05) / (y + 0.05); };
export const HARD = { plain: {}, "long name": { name: "WWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWW" }, "joined signs": { name: "👨‍👩‍👧‍👦🏳️‍🌈👩🏽‍🚀".repeat(8) }, Arabic: { name: "عبد الرحمن بن محمد", headline: "أفضل نتيجة جديدة! 120 أكثر من قبل" }, Japanese: { headline: "自己ベスト更新！前回より120点アップしました", name: "さくら" }, Chinese: { headline: "新紀錄！比之前多了 1,200 分，再接再厲挑戰下一個目標" }, German: { headline: "Neuer persönlicher Geschwindigkeitsrekord, 12.345 besser als vorher" }, "huge score": { score: "1,234,567,890,123" }, zero: { score: "0" }, below: { score: "-12" }, "long time": { score: "12:59:59.99" }, "nothing extra": { headline: "", name: "", stats: [], label: "" } };
export function checkCard(card, { look = {}, seen = 360, least = 11, cases = HARD } = {}) {
  const c = { ...LOOK, ...look }, rows = [], problems = [], g = document.createElement("canvas").getContext("2d");
  for (const [shape, [w, h]] of Object.entries(SHAPES)) for (const art of [card.art, null]) for (const [name, change] of Object.entries(cases)) {
    if (art === undefined) continue; g.canvas.width = w; g.canvas.height = h; const { boxes, panel } = drawCard(g, w, h, { ...card, ...change, art }, look), at = `${shape}${art ? "" : " without picture"}, ${name}`, bad = (s) => problems.push(`${at}: ${s}`), inside = 0.5;
    for (const b of boxes) {
      if (!b.full && !["name"].includes(b.role)) bad(`"${b.text}" (${b.role}) is cut off`); if (b.x < panel[0] - inside || b.y < panel[1] - inside || b.x + b.w > panel[0] + panel[2] + inside || b.y + b.h > panel[1] + panel[3] + inside) bad(`"${b.text}" leaves its field`);
      if (b.size * seen / w < least - 0.01) bad(`"${b.text}" is only ${(b.size * seen / w).toFixed(1)} px high when the card is ${seen} px wide`); if (contrast(b.color, c.panel) < 4.5) bad(`${b.role}: contrast only ${contrast(b.color, c.panel).toFixed(1)}`);
    }
    for (let i = 0; i < boxes.length; i++) for (let k = i + 1; k < boxes.length; k++) { const a = boxes[i], b = boxes[k]; if (a.w && b.w && Math.min(a.x + a.w, b.x + b.w) - Math.max(a.x, b.x) > 1 && Math.min(a.y + a.h, b.y + b.h) - Math.max(a.y, b.y) > 1) bad(`"${a.text}" and "${b.text}" overlap`); }
    rows.push({ at, smallest: Math.min(...boxes.map((b) => b.size * seen / w)) });
  }
  return { rows, problems };
}
```

```js
import { checkCard, HARD } from "./cardcheck.js";
const { problems } = checkCard({ game: "Star catcher", score: "12,450", label: "points", headline: "New best! 1,200 better than before", stats: [["Longest run", "14"], ["Missed", "3"], ["Time", "1:23.45"]], name: "Robin", art });
```

It draws every shape with and without a picture, twelve times each: a name of 40 W, joined emoji, Arabic, Japanese, Chinese, a long German sentence, thirteen digits, zero, below zero, twelve hours, nothing extra. It reports what is cut off, leaves its field, overlaps, is paler than 4.5 to 1, or is smaller than 11 px when the card is seen 360 px wide in a chat. Only a player's name may be cut. Add the longest sentences of your own languages to `cases`.

It measures boxes, not beauty. **Look at one card of every shape yourself**, once at the size of a thumb.

## Common problems

| Symptom | Cause | Repair |
|---|---|---|
| Always "Exactly your best" | Saved before judged | Read, judge, save |
| "New record" with the same time | Compared finer than shown | `unit` |
| The result flashes by | A held key presses the button | The wait of step 5, also in your own buttons |
| The card has no picture | WebGL canvas read too late, `blank` has sorted it out | `snap` directly after drawing |
| "Tainted canvases may not be exported" | A picture from another site | Put it next to the game |
| The writing has another font than the game | Font not loaded yet | `makeCard` waits for it; give the name of the font in `look.font` |
| "Share" is missing | Not allowed there, or a computer without it | Right so: only what works is offered |
| Saved, but no file | The page around the game forbids downloads | Not noticeable for the game. The text under the picture says what to do |
| Boxes instead of letters | The font lacks these letters | Add `system-ui, sans-serif` behind it |

## Verification

1. **All five sentences:** first round, record, equal, just below, far below. Reload in between: the best is still there.
2. **Two times that look the same** are equal, not a record.
3. **Hammering and holding:** end a round with Enter held down, once while pressing Space ten times a second. The result stays.
4. **Enter after a second** starts a new round, and nothing of the old one is left: time, points, objects.
5. **`checkCard`:** no problems, with your own texts and languages.
6. **Share, copy, save:** each one once, and look at what arrives. Closing the share window is not an error.
7. **Inside a frame** without rights (`<iframe sandbox="allow-scripts">`): the picture is seen, no error.
8. **Storage blocked:** the screen works and says "first result".
9. **320 x 480, 640 x 320 and a computer:** every button is visible without scrolling, or can be reached by scrolling.
10. Real phones, sharing to a real app: NOT CHECKED if there was none.

## Output format

```markdown
# Result screen: <game>
Result: <number, more / less is better, unit> | Goals: <...> | Moment for the picture: <...>
| Case | Sentence shown |
|---|---|
Card: <shapes, languages> | checkCard: <n> drawn, <n> problems
Handing on: | Way | Offered | Arrived | |
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Inside the site copying and saving the picture work, the "Share" button of the phone does not appear. That is as it should be.
- Leaderboard: send the result after the judging and without waiting for the answer. The screen must not hang on it (`ai5-platform-ready`).
- Give your storage key the name of the game, all games there share one storage.
