---
name: web-game-level-select
description: Builds the level select screen of a browser game without an engine, as pages of numbered buttons or as a path across a map, with stars, locks, best scores and a "next level" button after each win. Covers which levels are open and why, not getting stuck at one hard level, worlds behind a number of stars, progress that survives when levels are added, removed or moved, a check that finds levels nobody can reach, opening at the level that is due, swiping between worlds, keyboard, gamepad and screen reader, and locked levels that say what is missing. Use for "add a level select", "make a world map with a path of levels", "unlock levels one by one", "players lose their stars after my update" or "how many stars should world 2 need". Not for making the levels (`puzzle-level-maker`, `web-game-random-maps`), for the other menus (`web-game-menus`) or a map during play (`web-game-minimap`).
---

# Web game level select

A player who comes back sees this screen first. It has to say in one second: here you are, this is next. The usual faults: it always opens
at level 1, level 23 is too hard and everything behind it is locked for ever, and an update that inserts a level gives everybody the wrong stars.

## When to use

- A game with 8 or more separate levels that can be played again.
- Existing progress that is stored by number, gets lost or stands in the wrong place.

**Not a good fit:** under 8 levels (a "Continue" button is enough), endless games, one connected world.

## Step 1: decide

| Question | Usual answer |
|---|---|
| What opens the next level? | Finishing one, with any number of stars |
| What if somebody is stuck? | Two unfinished levels are open at once (`ahead: 2`), so that one can be passed by |
| What are stars for? | Playing again, and bonus levels. As a gate for a world only with a wide margin, see step 3 |
| Pages or a map? | Pages: found at once, fits everywhere. A map: more mood, more scrolling, needs a picture |

Three stars must mean something that can be said in a few words ("no hit", "under 40 moves"), and the player sees it **before** playing.

## Step 2: progress

Give each level an `id` that never changes and is never used again for another one. The number on the button is only its place in the list.

```js
// progress.js: LEVELS = [{ id: "cave-1", world: "Cave", stars: 10, needs: ["meadow-3"], bonus: true }]. All but id may be missing. The order of the list is the order of play. The number on the button is its place, the id never changes.
export function createProgress(levels, { key = "levels", store, ahead = 1, best = "high" } = {}) {      // ahead: how many unfinished levels of a world are open at once
  try { store ??= globalThis.localStorage; } catch { /* in a sandboxed frame even looking at it throws */ }
  const clean = (r) => { const o = {}; for (const [id, v] of Object.entries(r ?? {})) if (v && typeof v === "object" && Number.isFinite(v.stars)) o[id] = { stars: Math.max(0, Math.min(3, Math.floor(v.stars))), ...(Number.isFinite(v.score) && { score: v.score }) }; return o; };
  const better = (a, b) => ({ stars: Math.max(a?.stars ?? 0, b?.stars ?? 0), ...((a?.score ?? b?.score) !== undefined && { score: a?.score === undefined ? b.score : b?.score === undefined ? a.score : best === "high" ? Math.max(a.score, b.score) : Math.min(a.score, b.score) }) });
  let done = {}, last = null; const read = () => { try { const d = JSON.parse(store.getItem(key)); return { done: clean(d?.done), last: typeof d?.last === "string" ? d.last : null }; } catch { return { done: {}, last: null }; } }; ({ done, last } = read());
  const merge = (other) => { for (const [id, v] of Object.entries(clean(other))) done[id] = better(done[id], v); };
  const save = () => { merge(read().done); try { store.setItem(key, JSON.stringify({ done, last })); } catch { /* plays on, only not saved */ } };      // looks first: another tab may have finished something
  const by = new Map(levels.map((l) => [l.id, l])), finished = (id) => id in done, total = () => levels.reduce((s, l) => s + (done[l.id]?.stars ?? 0), 0);      // levels that were removed keep their entry, but no longer count
  const open = (id) => why(id) === null;
  function why(id) {                                                                      // null: open. Otherwise what is missing
    const l = by.get(id); if (!l) return { unknown: true }; if (finished(id)) return null; const stars = (l.stars ?? 0) - total(), needs = (l.needs ?? []).filter((n) => !finished(n)); if (stars > 0 || needs.length) return { stars: Math.max(0, stars), needs };
    if (l.needs) return null; const before = levels.slice(0, levels.indexOf(l)).filter((x) => x.world === l.world && !x.bonus && !finished(x.id)); return before.length < ahead && before.every((x) => open(x.id)) ? null : { stars: 0, needs: [before[0].id] };
  }
  const all = () => levels.filter((l) => open(l.id)).map((l) => l.id);
  function next(after = null) { const i = levels.findIndex((l) => l.id === after), order = [...levels.slice(i + 1), ...levels.slice(0, i + 1)]; return order.find((l) => open(l.id) && !finished(l.id) && l.id !== after)?.id ?? null; }      // the next open one that is not finished yet, null when there is none
  return {
    levels, why, open, finished, next, total, most: levels.length * 3, get: (id) => done[id] ?? null, get done() { return structuredClone(done); },
    now: () => (last && open(last) && !finished(last) ? last : next(last) ?? (by.has(last) ? last : levels[0]?.id)),      // where the picture opens and the focus lies
    start(id) { if (!open(id)) return false; last = id; save(); return true; },
    finish(id, { stars = 1, score } = {}) { if (!by.has(id)) throw Error("no level: " + id); const was = all(), old = done[id], first = !old; done[id] = better(old, clean({ x: { stars, score } }).x); last = id; save(); return { first, best: !old || done[id].stars > old.stars || done[id].score !== old.score, opened: all().filter((x) => !was.includes(x)), next: next(id), complete: levels.every((l) => finished(l.id)) }; },
    merge(other) { merge(other); save(); }, reset() { done = {}; last = null; try { store.removeItem(key); } catch { /* nothing was saved */ } },
  };
}
```

- Only the end of a level calls `finish`. Losing calls nothing.
- `opened` tells you what is new: show it ("Cave is open!"), or nobody notices.
- **Old saves with numbers:** once, on loading, while `done` is still empty, turn number 7 into the id that level 7 had in the version that wrote the save, then `merge`.
- Old saves that only say "open up to world 4": `merge` the levels listed in `needs` of worlds 2 to 4, with one star each, then `start` the first level of world 4. Without that `start` the player is sent back to level 1.
- The same level always has the same content. If it is drawn at random each time, stars and best scores compare different things: give every drawn version an id of its own.
- Cloud saves: `merge(saveFromCloud.done)` keeps the better result of each level. More in `web-game-save`.
- For games against the clock `best: "low"`.

## Step 3: check the list

```js
// check.js: finds levels that nobody can ever reach, and where a weak player gets stuck.
import { createProgress } from "./progress.js";
export function checkLevels(levels, { ahead = 1 } = {}) {
  const out = [], ids = levels.map((l) => l.id), none = { getItem: () => null, setItem() {}, removeItem() {} }; for (const id of new Set(ids.filter((id, i) => ids.indexOf(id) !== i))) out.push(`${id}: twice in the list`);
  for (const l of levels) { if (typeof l.id !== "string" || !l.id) out.push("a level without an id"); for (const n of l.needs ?? []) if (!ids.includes(n)) out.push(`${l.id}: needs ${n}, which does not exist`); }
  if (out.length) return { problems: out };                                                // mend these first, the rest would only mislead
  const reach = {}; for (const stars of [3, 2, 1]) { const p = createProgress(levels, { store: none, ahead }); let id, n = 0; while (n++ < levels.length && (id = levels.find((l) => p.open(l.id) && !p.finished(l.id))?.id)) p.finish(id, { stars }); reach[stars] = levels.filter((l) => !p.finished(l.id)).map((l) => l.id); }
  if (reach[3].length) out.push(`cannot be reached at all: ${reach[3].join(", ")}`); const only = reach[1].filter((id) => !reach[3].includes(id)); if (only.length) out.push(`with one star per level the game ends before: ${only.join(", ")}`);
  const early = createProgress(levels, { store: none, ahead }), n = levels.filter((l) => early.open(l.id)).length; if (!n) out.push("nothing is open at the start"); return { problems: out, openAtStart: n, stuck: { oneStar: reach[1], twoStars: reach[2] } };
}
```

Run it in a test or at the start while you develop: `checkLevels(LEVELS, { ahead: 2 }).problems`. **"With one star per level the game ends before"** is the important one: a gate that a weak player can never pass.
If a world should cost stars, ask for at most 1.5 times the number of levels before it. Then an average of one and a half stars is enough, and bonus levels help on top.

## Step 4: the buttons

```js
// grid.js: real buttons, one page per world or per `size` levels. Pages lie side by side and scroll: swipe, wheel, arrow keys and focus all work by themselves.
const el = (tag, o = {}, ...kids) => { const e = Object.assign(document.createElement(tag), o); e.append(...kids); return e; };
export const WORDS = { level: (n, name) => `Level ${n}${name ? `, ${name}` : ""}`, stars: (n) => `${n} of 3 stars`, fresh: "not played yet", locked: "locked", needStars: (n) => `${n} more star${n === 1 ? "" : "s"} needed`, needLevel: (list) => `First finish level ${list}`, page: (n, of, name) => `${name ?? "Page"} ${name ? "" : n}`.trim() + ` (${n} of ${of})` };
export function createLevelSelect(box, progress, { size = 20, onPlay = () => {}, words = WORDS, scrollTo = "smooth" } = {}) {
  const { levels } = progress, pages = []; for (const l of levels) { const p = pages.at(-1); if (!p || p.world !== l.world || p.list.length >= size) pages.push({ world: l.world, list: [l] }); else p.list.push(l); }
  const strip = el("div", { className: "lv-strip" }), dots = el("div", { className: "lv-dots" }), note = el("p", { className: "lv-note", role: "status" }), buttons = new Map(), number = (id) => levels.findIndex((l) => l.id === id) + 1; let page = 0;
  const calm = () => scrollTo !== "smooth" || matchMedia("(prefers-reduced-motion: reduce)").matches;
  pages.forEach((p, i) => {
    const grid = el("div", { className: "lv-grid" }); p.el = el("section", { className: "lv-page" }, ...(p.world ? [el("h3", { textContent: p.world })] : []), grid); strip.append(p.el);
    for (const l of p.list) { const b = el("button", { type: "button", className: "lv" }, el("b", { textContent: number(l.id) }), el("span", { className: "lv-stars" })); b.dataset.level = l.id; b.addEventListener("click", () => choose(l.id)); b.addEventListener("focus", () => { page = i; mark(); }); buttons.set(l.id, b); grid.append(b); }
    p.dot = el("button", { type: "button", className: "lv-dot" }); p.dot.setAttribute("aria-label", words.page(i + 1, pages.length, p.world)); p.dot.addEventListener("click", () => go(i)); dots.append(p.dot);
  });
  function mark() { pages.forEach((p, i) => p.dot.setAttribute("aria-current", i === page)); }
  function go(i, how = calm() ? "instant" : "smooth") { page = Math.max(0, Math.min(pages.length - 1, i)); strip.scrollTo({ left: pages[page].el.offsetLeft - strip.offsetLeft, behavior: how }); mark(); }
  function choose(id) { const w = progress.why(id); if (!w) { note.textContent = ""; onPlay(id); return true; } note.textContent = w.stars ? words.needStars(w.stars) : words.needLevel(w.needs.map(number).join(", ")); const b = buttons.get(id); b.classList.remove("lv-no"); void b.offsetWidth; b.classList.add("lv-no"); return false; }      // a locked one says what is missing
  function update() {
    const now = progress.now(); note.textContent = "";
    for (const [id, b] of buttons) { const r = progress.get(id), open = progress.open(id), l = levels[number(id) - 1]; b.classList.toggle("lv-locked", !open); b.classList.toggle("lv-now", id === now); b.autofocus = id === now; b.setAttribute("aria-disabled", !open); b.lastChild.textContent = !open ? "🔒" : r ? "★".repeat(r.stars) + "☆".repeat(3 - r.stars) : ""; b.setAttribute("aria-label", `${words.level(number(id), l.name)}: ${!open ? words.locked : r ? words.stars(r.stars) : words.fresh}`); }
    dots.hidden = pages.length < 2; go(pages.findIndex((p) => p.list.some((l) => l.id === now)), "instant");
  }
  strip.addEventListener("keydown", (e) => {                                               // for games without web-game-menus, whose nav.js has already done it otherwise
    const by = { ArrowLeft: [-1, 0], ArrowRight: [1, 0], ArrowUp: [0, -1], ArrowDown: [0, 1] }[e.code], b = e.target.closest(".lv"); if (!by || !b || e.defaultPrevented) return; e.preventDefault(); const all = [...buttons.values()], r = b.getBoundingClientRect();
    if (by[0]) return all[all.indexOf(b) + by[0]]?.focus(); let to = null, least = Infinity; for (const c of b.parentElement.querySelectorAll(".lv")) { const q = c.getBoundingClientRect(), y = (q.top - r.top) * by[1], cost = y + Math.abs(q.left - r.left) * 2; if (y > 4 && cost < least) { least = cost; to = c; } } to?.focus();
  });
  let timer = 0; strip.addEventListener("scroll", () => { clearTimeout(timer); timer = setTimeout(() => { const m = strip.scrollLeft + strip.clientWidth / 2, i = pages.findIndex((p) => { const x = p.el.offsetLeft - strip.offsetLeft; return m >= x && m < x + p.el.offsetWidth; }); if (i >= 0) { page = i; mark(); } }, 80); });
  box.append(strip, dots, note); update(); new ResizeObserver(() => go(page, "instant")).observe(strip);      // after turning the phone the same page stays in view
  return { update, go, choose, focus() { buttons.get(progress.now())?.focus(); }, get page() { return page; }, pages: pages.length, buttons };
}
```

```css
.lv-strip { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; overscroll-behavior-x: contain; scrollbar-width: none; }
.lv-page { flex: 0 0 100%; box-sizing: border-box; padding: 6px; scroll-snap-align: start; scroll-snap-stop: always; }
.lv-page h3 { margin: 0 0 8px; text-align: center; }
.lv-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(56px, 1fr)); gap: 10px; }
button.lv { display: grid; place-content: center; justify-items: center; width: auto; min-height: 56px; margin: 0; padding: 4px; border: 2px solid #0000; border-radius: 12px; background: #2f6fd6; color: #fff; font: inherit; cursor: pointer; }
.lv b { font-size: 20px; line-height: 1.1; } .lv-stars { min-height: 15px; font-size: 12px; line-height: 15px; letter-spacing: 1px; }
button.lv-locked { background: #4a5163; color: #d5d9e4; } button.lv-now { border-color: #ffd24a; } .lv:focus { outline: 3px solid gold; outline-offset: 2px; }
.lv-dots { display: flex; flex-wrap: wrap; justify-content: center; } .lv-dots[hidden] { display: none; }
button.lv-dot { width: 44px; min-height: 44px; margin: 0; padding: 0; border: 0; background: none; display: grid; place-content: center; } .lv-dot::before { content: ""; width: 12px; height: 12px; border-radius: 50%; background: #8a93a8; } .lv-dot[aria-current="true"]::before { background: gold; }
.lv-note { min-height: 1.4em; margin: 4px 0; text-align: center; }
.lv-no { animation: lv-no 0.25s; } @keyframes lv-no { 25% { translate: -5px; } 75% { translate: 5px; } } @media (prefers-reduced-motion: reduce) { .lv-no { animation: none; } }
.lv-map { position: relative; display: block; margin: 0 auto; } .lv-map svg { position: absolute; inset: 0; } .lv-map button.lv { position: absolute; width: 56px; height: 56px; border-radius: 50%; }
.lv-way, .lv-gone { fill: none; stroke: #0005; stroke-width: 10; stroke-linecap: round; stroke-dasharray: 2 18; } .lv-gone { stroke: #ffd24a; }
```

- Locked buttons are not `disabled`: they can be reached and answer with what is missing. Otherwise a tap on them feels like a broken game.
- The lock and the stars are signs, not only colours.
- Other languages: hand over `words`, with the same functions as `WORDS`.
- No tiny pictures of all levels: they cost time, and with 20 on a page nobody recognises them.

**A path across a map** uses the same buttons:

```js
// path.js: the same buttons as a way across a map. Give levels a place yourself, { at: [x, y] } in pixels of a picture `width` wide, or let them wind upwards.
export function layPath(select, progress, { width = 320, step = 84, sway = 0.32 } = {}) {
  const NS = "http://www.w3.org/2000/svg";
  for (const page of new Set([...select.buttons.values()].map((b) => b.parentElement))) {
    const list = [...page.querySelectorAll("button")], levels = list.map((b) => progress.levels.find((l) => l.id === b.dataset.level)), own = levels.every((l) => l.at), high = own ? Math.max(...levels.map((l) => l.at[1])) + 50 : list.length * step + 30;
    const at = own ? levels.map((l) => l.at) : list.map((_, i) => [width / 2 + Math.sin(i * 0.9) * width * sway, high - 50 - i * step]); page.classList.add("lv-map"); page.style.cssText = `width:${width}px;height:${high}px`;
    const svg = document.createElementNS(NS, "svg"); svg.setAttribute("width", width); svg.setAttribute("height", high); svg.setAttribute("aria-hidden", "true");
    const line = (points, name) => { const p = document.createElementNS(NS, "path"); p.setAttribute("class", name); p.setAttribute("d", points.map(([x, y], i) => { if (!i) return `M${x} ${y}`; const [u, v] = points[i - 1]; return `C${u} ${(v + y) / 2} ${x} ${(v + y) / 2} ${x} ${y}`; }).join("")); svg.append(p); };
    const shut = levels.findIndex((l) => !progress.open(l.id)), open = shut < 0 ? levels.length : shut; line(at, "lv-way"); if (open > 1) line(at.slice(0, open), "lv-gone"); page.querySelector("svg")?.remove(); page.prepend(svg);
    list.forEach((b, i) => { b.style.left = at[i][0] - 28 + "px"; b.style.top = at[i][1] - 28 + "px"; });
  }
}
```

Call `layPath(select, progress)` after creating and after each `update()`. For your own map put its picture behind `.lv-map` with the same width and give every level `at`. At least 60 px between two places, or fingers hit the wrong one.

## Step 5: put together

```js
// game.js
// game.js
import { createMenus } from "./menus.js"; import { createNav } from "./nav.js"; import { createProgress } from "./progress.js"; import { createLevelSelect } from "./grid.js";      // the first two: web-game-menus
import { LEVELS } from "./list.js";
const progress = createProgress(LEVELS, { ahead: 2 }), $ = (q) => document.querySelector(q); let playing = null;
const menus = createMenus({ actions: { levels: toLevels, next: () => play(progress.next(playing)), again: () => play(playing) } }), nav = createNav(menus);
const select = createLevelSelect($("#levels-box"), progress, { onPlay: play });
function toLevels() { menus.closeAll(); select.update(); $("#total").textContent = `★ ${progress.total()} of ${progress.most}`; menus.open("levels"); }      // update first: the focus goes to the level that is due
function play(id) { if (!progress.start(id)) return toLevels(); playing = id; menus.closeAll(); startLevel(id); }
export function levelDone(stars, score) {
  const r = progress.finish(playing, { stars, score }); $("#done-stars").textContent = "★".repeat(stars) + "☆".repeat(3 - stars); $("#done-news").textContent = r.complete ? "That was the last one. All levels finished!" : r.best && !r.first ? "New best" : "";
  $("#done [data-do=next]").hidden = !r.next; menus.open("done");
}
```

```html
<dialog id="levels" data-root aria-labelledby="levels-t"><h2 id="levels-t">Levels</h2><p id="total"></p><div id="levels-box"></div></dialog>
<dialog id="done" data-wait="400" data-on-back="levels" aria-labelledby="done-t"><h2 id="done-t">Level done</h2><p id="done-stars"></p><p id="done-news"></p>
  <button data-do="next" autofocus>Next level</button><button data-do="again">Play again</button><button data-do="levels">All levels</button></dialog>
```

- From one level to the next in **one** press, without passing the level select.
- After losing: "Again" first, "All levels" second. Never back to the map by force.
- "Play" on the title screen starts `progress.now()` directly. The level select is a second button.
- With a title screen: take `data-root` away, so that "back" leads there.
- Without `web-game-menus`: show and hide the box yourself and call `select.update()`, then `select.focus()`. Arrow keys work all the same, a gamepad does not.
- Opened in the middle of a level: stop the clock, and let it go on from there if the player closes the screen without choosing. Opened from the result: closing leads back to the result.
- During play show the same number as on the button (the place in the list plus one), not the number of the world.

## Verification

1. **`checkLevels`** has no problems, or each is explained. The report says how many levels are open at the start and where one star per level ends.
2. **New player:** opens at level 1, the focus is on it, one press plays.
3. **Comes back:** finish 26 levels, reload: the right page, focus on the level that is due.
4. **All the way:** a program finishes every level with keyboard or gamepad only, through "Next level". At the end no "Next level", but a proper ending.
5. **The list changes:** save, insert a level at the front, take one away, change the order. Every star is still at its level.
6. **Worse result:** 3 stars stay after a round with 1. Two tabs do not delete each other's results. Nonsense in the storage gives a fresh start, not an error.
7. **Locked:** a tap says what is missing and starts nothing. Swiping starts nothing either.
8. **Sizes:** 320 x 568, 390 x 844, 844 x 390, 1280 x 800: no button under 44 px, none on top of another, no sideways scrolling of the page. Turning the phone stays on the same world.
9. **Screen reader:** each button says number, stars or "locked". NOT CHECKED if only the labels were read in the code.

## Output format

```markdown
# Level select: <game>
Levels: <n> in <n> worlds, open at the start: <n>, rule: <what opens the next>
Stars mean: <1, 2, 3>
One star per level: reaches <all / ends before ...>
Old saves: <kept / turned into ids / none>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- In the frame of the platform the storage may be missing or be emptied: use its cloud save as well and `merge` both (`ai5-platform-ready`).
- A leaderboard takes the total of stars, or the sum of the best scores. Not the number of the last level: everybody who is through has the same.
