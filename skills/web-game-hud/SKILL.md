---
name: web-game-hud
description: Designs and builds what a browser game shows during play, without an engine, such as score, lives, health bars, timers, combo, goals, short messages and floating points. Covers what deserves a place on the screen and what does not, layouts that hold from small phones to wide monitors around notches and thumbs, text that stays readable over any background, numbers that do not jitter, bars that show what was just lost, changes that catch the eye without hiding the action, a message queue, and automatic checks for overlap, contrast and wasted work. Use for "add a score and health bar", "the HUD covers the game on phones", "nobody notices that they are losing lives", "the score text is hard to read" or "too much on the screen". Not for menus and settings (`web-game-menus`) or for touch buttons (`mobile-touch-controls`).
---

# Web game HUD

The HUD answers questions in the middle of the action: Am I about to die? What do I do next? How well am I doing? It is good when nobody
notices it and everybody knows the answer. Most are built the other way round: everything the code knows is on the screen, all the time, equally big.

## When to use

- A game that shows its state as plain text in a corner, or not at all.
- A HUD that is cut off, tiny or in the way on a phone.
- Players who are surprised by their own death, or do not see that they scored.

**Not a good fit:** menus, shops and settings (`web-game-menus`), touch buttons (`mobile-touch-controls`), HUDs inside an engine with its own interface system.

## Step 1: what deserves a place

For each value write down the question it answers, and how often the player asks it.

| How often | Examples | Where |
|---|---|---|
| Every second | Health in a fight, ammunition, time that runs out | Near the action, or at the figure itself |
| Every few seconds | Score, combo, goal | A corner, big enough to read at a glance |
| Now and then | Level, coins, best score | Small in a corner, or only when it changes |
| Hardly ever | Settings, statistics, version | Pause menu or result screen |

- Six things at most at the same time, three on a phone. Take away before you shrink.
- If the world can show it, the HUD need not: a damaged ship smokes, an empty weapon clicks.
- A symbol plus a number beats a word: it is faster and needs no translation. A word is better than a symbol nobody knows.
- Show the goal as well as the state: "7 / 10", not "7".

## Step 2: layout

HTML over the canvas: sharp text, no work while nothing changes, readable for screen readers. The game canvas stays free of it.

```html
<div id="hud"><div class="tl"><span id="lives" role="img"></span></div><div class="tc"><span id="goal"></span></div><div class="tr"><span id="score"></span></div>
  <div class="mid"><div id="toast" role="status"></div></div><div id="pops" aria-hidden="true"></div><button id="pause" aria-label="Pause">II</button></div>
```

```css
#hud { position: fixed; inset: 0; pointer-events: none; display: grid; grid-template: auto auto 1fr / 1fr auto 1fr; gap: 4px 8px; overflow: hidden; container-type: size;
  padding: max(8px, env(safe-area-inset-top)) max(10px, env(safe-area-inset-right)) max(8px, env(safe-area-inset-bottom)) max(10px, env(safe-area-inset-left));
  font: 700 clamp(16px, 2.2vmin + 9px, 30px) / 1.2 system-ui, sans-serif; font-variant-numeric: tabular-nums; color: #fff; }
#hud > div { min-width: 0; } #hud .tl { grid-area: 1 / 1; justify-self: start; } #hud .tc { grid-area: 1 / 2; } #hud .tr { grid-area: 1 / 3; justify-self: end; text-align: end; margin-inline-end: 56px; }      /* 56px: the pause button */
#hud button { position: absolute; top: max(8px, env(safe-area-inset-top)); right: max(10px, env(safe-area-inset-right)); width: 48px; height: 48px; pointer-events: auto; }
#hud span { display: inline-block; white-space: nowrap; padding: 2px 8px; border-radius: 8px; background: #0009; } #hud span:empty { display: none; }
#hud .tl * { transform-origin: 0 0; } #hud .tr * { transform-origin: 100% 0; }                       /* growing never leaves the screen */
@container (max-width: 560px) { #hud .tc { grid-area: 2 / 1 / auto / -1; justify-self: center; } }                /* narrow: a second row instead of three in one */
#hud .mid { grid-area: 3 / 1 / auto / -1; display: grid; gap: 6px; justify-items: center; align-self: start; margin-top: 6cqh; }      /* messages and subtitles, one below the other */
#hud .mid > * { padding: 4px 12px; border-radius: 8px; background: #0009; max-width: 34ch; text-align: center; text-wrap: balance; }
#hud .bar { position: relative; width: clamp(90px, 26cqw, 240px); height: 14px; border-radius: 7px; background: #000b; border: 2px solid #fff; overflow: hidden; }
#hud .bar i { position: absolute; inset: 0; transform-origin: left; background: var(--c, #3ddc84); } #hud .bar i.lost { background: #fff; transition: transform .4s .35s; }
#pops { position: absolute; inset: 0; } #hud .pop { position: absolute; left: 0; top: 0; will-change: transform; text-shadow: 0 0 4px #000, 0 1px 2px #000; }
#hud .bump { animation: bump .25s; } @keyframes bump { 40% { transform: scale(1.25); } }
#hud.hurt::after { content: ""; position: absolute; inset: 0; box-shadow: inset 0 0 50px 12px #ff3b3b; animation: hurt .35s forwards; } @keyframes hurt { to { opacity: 0; } }
@media (prefers-reduced-motion: reduce) { #hud .bump { animation: none; } }
#hud[hidden], #hud [hidden] { display: none; }                                                       /* without this line display: grid wins and hidden does nothing */
```

- Add `viewport-fit=cover` to the viewport tag, or the safe areas are always 0.
- Phones held upright: the lower third belongs to the thumbs. Status goes to the top.
- **The corners of the picture, not of the window.** An upright game on a monitor fills a quarter of the width: a score in the window corner is then far from the action. Let the HUD follow the canvas:

```js
// fit.js: lays the HUD over the canvas, also after turning the phone or resizing. least: never narrower than this, if the window allows it
export function fitHud(root, canvas, { least = 340, widest = 1.8 } = {}) {              // widest: at most 1.8 times as wide as high, for 21:9
  const place = () => { const r = canvas.getBoundingClientRect(), top = Math.max(0, r.top), high = Math.min(innerHeight, r.bottom) - top, l = Math.max(0, r.left), wide = Math.min(innerWidth, r.right) - l, w = Math.min(innerWidth, Math.max(least, Math.min(wide, high * widest))), x = Math.max(0, Math.min(innerWidth - w, l + wide / 2 - w / 2)); Object.assign(root.style, { left: `${x}px`, top: `${top}px`, width: `${w}px`, height: `${high}px`, right: "auto", bottom: "auto", boxSizing: "border-box" }); };
  new ResizeObserver(place).observe(canvas); addEventListener("resize", place); place(); return place;
}
```

- Check first that the canvas itself fits: `canvas { max-width: 100vw; max-height: 100dvh }`. With `max-height` alone, a phone cuts off its right side.
- The pause button is part of the HUD, so that it moves and disappears with it.
- Test with the longest values: 9 999 999 points, level 100, German words.

## Step 3: show changes, not values

```js
// hud.js: call set() as often as you like. The page is touched only when what is shown really changes.
export function createHud(root, { locale = undefined, now = () => performance.now() } = {}) {
  const el = (id) => root.querySelector("#" + id), shown = new Map(), nf = new Intl.NumberFormat(locale), calm = globalThis.matchMedia?.("(prefers-reduced-motion: reduce)").matches ?? false, rolling = new Map(), bars = new Map(); let writes = 0, lastFlash = -Infinity;
  function text(id, v) { if (shown.get(id) === v) return false; shown.set(id, v); el(id).textContent = v; writes++; return true; }
  function bump(id) { const e = el(id); e.classList.remove("bump"); void e.offsetWidth; e.classList.add("bump"); }
  return {
    set(id, v, { format = (x) => (typeof x === "number" ? nf.format(x) : x), pulse = false } = {}) { rolling.delete(id); if (text(id, format(v)) && pulse) bump(id); },
    roll(id, v, { ms = 400, format = (x) => nf.format(x) } = {}) {                       // a score that runs up. It always arrives, however often it is called
      const r = rolling.get(id); if (r?.to === v || (!r && shown.get(id) === format(v))) return; const from = r ? r.at : (el(id)._v ?? 0); if (calm || v < from) { rolling.delete(id); el(id)._v = v; text(id, format(v)); return; }
      rolling.set(id, { from, to: v, at: from, start: now(), ms, format }); if (!r) bump(id);
    },
    icons(id, n, max, { full = "♥", empty = "♡", label = "lives" } = {}) { if (text(id, Math.max(n, max) > 5 ? `${full} ${n}` : full.repeat(n) + empty.repeat(Math.max(0, max - n)))) { el(id).setAttribute("aria-label", `${n} / ${max} ${label}`); bump(id); } },
    bar(id, part, { low = 0.3 } = {}) {                                                  // two layers: the front one jumps, the white one follows and shows how much was lost
      const p = Math.round(Math.max(0, Math.min(1, part)) * 200) / 200; let b = bars.get(id); if (!b) { const e = el(id); e.classList.add("bar"); e.innerHTML = '<i class="lost"></i><i></i>'; e.setAttribute("role", "meter"); e.setAttribute("aria-valuemin", 0); e.setAttribute("aria-valuemax", 100); bars.set(id, (b = { e, p: -1 })); }
      if (b.p === p) return; b.p = p; writes++; for (const i of b.e.children) i.style.transform = `scaleX(${p})`; b.e.style.setProperty("--c", p <= low ? "#ff5252" : "#3ddc84"); b.e.setAttribute("aria-valuenow", Math.round(p * 100)); b.e.classList.toggle("low", p <= low);
    },
    tick() { for (const [id, r] of rolling) { const k = Math.min(1, (now() - r.start) / r.ms); r.at = Math.round(r.from + (r.to - r.from) * (1 - (1 - k) ** 3)); el(id)._v = r.at; text(id, r.format(r.at)); if (k === 1) rolling.delete(id); } },
    flash() { if (now() - lastFlash < 400) return false; lastFlash = now(); root.classList.remove("hurt"); void root.offsetWidth; root.classList.add("hurt"); return true; },      // a hit. Never more than three a second
    get writes() { return writes; },
  };
}
export const clockText = (s) => { const t = Math.max(0, Math.ceil(s - 1e-6)); return `${Math.floor(t / 60)}:${String(t % 60).padStart(2, "0")}`; };      // rounded up: 0:00 means over
```

- Good news runs up slowly, bad news is there at once.
- Losing a life needs **two** signals besides the number: a short flash at the edge of the screen (`hud.flash()`) and a sound. Players look at the figure, not at the corner.
- Low health: colour **and** something else (thicker frame, heartbeat, symbol). One in twelve men sees red and green alike.
- Time running out: the last 10 seconds bigger, with a tick each second. Not blinking: at most three flashes a second, ever.

## Step 4: messages and floating points

```js
// messages.js
import { readSeconds } from "./read.js";
export function createToasts(box, { max = 3 } = {}) {                                   // one message at a time, short, never over the figure
  let queue = [], timer = null, on = null, held = false, since = 0, left = 0; const run = () => { clearTimeout(timer); since = performance.now(); timer = on && !held ? setTimeout(next, left) : null; };
  const next = () => { on = queue.shift() ?? null; box.textContent = on?.text ?? ""; box.hidden = !on; left = on ? readSeconds(on.text) * 1000 : 0; run(); };
  box.hidden = true;
  return { say(text, { urgent = false } = {}) { if (on?.text === text || queue.some((q) => q.text === text)) return; if (urgent) { queue.unshift({ text }); return next(); } queue.push({ text }); if (queue.length > max) queue.shift(); if (!on) next(); }, clear() { queue = []; next(); }, pause(v) { if (v === held) return; if (v) left -= performance.now() - since; held = v; run(); }, get waiting() { return queue.length; } };
}
export function createPops(layer, { max = 12, ms = 700 } = {}) {                        // "+10" where it happened. Points that come close together are added up
  const free = [], live = [];
  return {
    add(x, y, n, { sign = "+", near = 60, t = performance.now() } = {}) {                // x, y in page pixels
      const same = live.find((p) => p.sign === sign && t - p.t < ms * 0.5 && Math.hypot(p.x - x, p.y - y) < near); if (same) { same.n += n; same.e.textContent = sign + same.n; same.t = t; return same.n; }
      if (live.length >= max) { const p = live.shift(); p.e.hidden = true; free.push(p.e); } const e = free.pop() ?? layer.appendChild(Object.assign(document.createElement("b"), { className: "pop" })); e.hidden = false; e.textContent = sign + n; live.push({ e, x, y, n, sign, t }); return n;
    },
    tick(t = performance.now()) { if (!live.length) return; const o = layer.getBoundingClientRect(); for (let i = live.length - 1; i >= 0; i--) { const p = live[i], k = (t - p.t) / ms; if (k >= 1) { p.e.hidden = true; free.push(p.e); live.splice(i, 1); continue; } const w = p.e.offsetWidth, x = Math.max(4, Math.min(o.width - w - 4, p.x - o.left - w / 2)), y = Math.max(4, p.y - o.top - 20 - 40 * k); p.e.style.transform = `translate(${x}px,${y}px)`; p.e.style.opacity = k < 0.6 ? 1 : (1 - k) / 0.4; } },
    clear() { for (const p of live) { p.e.hidden = true; free.push(p.e); } live.length = 0; }, get count() { return live.length; },
  };
}
export const toPage = (canvas, x, y) => { const r = canvas.getBoundingClientRect(); return [r.left + (x * r.width) / canvas.width, r.top + (y * r.height) / canvas.height]; };      // from game to page
```

```js
// read.js: how long a text needs. Chinese, Japanese and Korean signs carry more each.
export const readSeconds = (text) => { const wide = (text.match(/[\p{Script=Han}\p{Script=Hiragana}\p{Script=Katakana}\p{Script=Hangul}]/gu) ?? []).length; return Math.max(1.2, 0.5 + wide / 7 + (text.length - wide) / 15); };
```

- `toast.pause(true)` while a menu is open. Otherwise the message runs out behind the menu and nobody has read it.
- Subtitles of a voice go into `.mid` below the message, not to a place of their own. What the voice says is not shown as a message as well.
- During play six words at most. Whatever needs a sentence waits for a quiet moment.
- Never explain and threaten at the same time: no message in the second an enemy appears.
- `toPage` is for a canvas shown whole. With `object-fit` or a camera, subtract those first.

## Step 5: readable over everything

- White text with a dark plate or a dark outline is readable on any background. Coloured text without either is not.
- At least 16 px, on phones too. `tabular-nums` keeps numbers from jumping sideways.
- One typeface, two sizes, two colours plus the warning colour.

```js
// audit.js: run in the browser while the game is running. Needs only the page itself.
export function auditHud(root, { avoid = [], minFont = 16 } = {}) {                      // avoid: elements or { x, y, w, h, name } the HUD must not cover, in page pixels
  for (const a of root.getAnimations({ subtree: true })) try { a.finish(); } catch { /* endless */ }      // measure the rest position, not the middle of a jump
  const out = [], vis = [...root.querySelectorAll("span,.bar,.mid > *")].filter((e) => e.getClientRects().length && getComputedStyle(e).visibility !== "hidden"), box = (e) => e.getBoundingClientRect(), hit = (a, b) => Math.min(a.right, b.right) - Math.max(a.left, b.left) > 1 && Math.min(a.bottom, b.bottom) - Math.max(a.top, b.top) > 1, name = (e) => e.id || e.className || e.tagName;
  for (const e of vis) { const r = box(e); if (r.left < 0 || r.top < 0 || r.right > innerWidth + 0.5 || r.bottom > innerHeight + 0.5) out.push(`${name(e)}: outside the screen`); if (e.scrollWidth > e.clientWidth + 1 && !e.classList.contains("bar")) out.push(`${name(e)}: text cut off`); if (e.textContent.trim() && parseFloat(getComputedStyle(e).fontSize) < minFont) out.push(`${name(e)}: ${getComputedStyle(e).fontSize} is too small`); if (e.textContent.trim() && getComputedStyle(e).fontVariantNumeric !== "tabular-nums" && /\d/.test(e.textContent)) out.push(`${name(e)}: numbers will jitter`); }
  vis.forEach((a, i) => vis.slice(i + 1).forEach((b) => { if (!a.contains(b) && !b.contains(a) && hit(box(a), box(b))) out.push(`${name(a)} covers ${name(b)}`); }));
  for (const z of avoid) { const r = z instanceof Element ? box(z) : { left: z.x, top: z.y, right: z.x + z.w, bottom: z.y + z.h }; for (const e of vis) if (e !== z && hit(box(e), r)) out.push(`${name(e)} covers ${z.name ?? name(z)}`); }
  for (const e of vis) { let q = e, plate = false; while (q && q !== root.parentElement) { const c = getComputedStyle(q), a = c.backgroundColor.match(/[\d.]+/g)?.map(Number) ?? [0, 0, 0, 0]; if ((a[3] ?? 1) >= 0.55 || c.textShadow !== "none") plate = true; q = q.parentElement; } if (!plate && e.textContent.trim()) out.push(`${name(e)}: text without plate or outline`); }
  const area = vis.reduce((s, e) => s + box(e).width * box(e).height, 0) / (innerWidth * innerHeight); if (area > 0.15) out.push(`the HUD takes ${Math.round(area * 100)} % of the screen`);
  return out;
}
export function contrast(fg, bg) { const l = ([r, g, b]) => { const f = (v) => ((v /= 255) <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4); return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b); }, a = l(fg), b = l(bg); return +((Math.max(a, b) + 0.05) / (Math.min(a, b) + 0.05)).toFixed(2); }
export const onPlate = (plate, alpha, behind) => plate.map((p, i) => p * alpha + behind[i] * (1 - alpha));      // colour of a half-transparent plate over the brightest background
```

Text on a plate needs `contrast(text, onPlate(plate, alpha, [255, 255, 255])) >= 4.5`. White on `#0009` over white has 5.7. On `#0006` it has 2.9, too little.

## Step 6: put together

```js
fitHud(document.querySelector("#hud"), canvas); const hud = createHud(document.querySelector("#hud")), toast = createToasts(document.querySelector("#toast")), pops = createPops(document.querySelector("#pops"));
function showState(g) { hud.roll("score", g.score); hud.icons("lives", g.lives, 3); hud.set("goal", `${g.done} / ${g.goal}`); }      // the whole state, every frame
function onHit() { hud.flash(); }
function onMenu(open) { paused = open; toast.pause(open); }                                          // also hide it on the title: document.querySelector("#hud").hidden = true
function onScore(n, x, y) { pops.add(...toPage(canvas, x, y), n); }
function frame() { if (!paused) { update(); pops.tick(); } showState(game); hud.tick(); requestAnimationFrame(frame); }
function restart() { toast.clear(); pops.clear(); }
```

One function shows the whole state. HUD calls scattered over the game are the reason why old values stay on the screen after a restart.

## Verification

1. **Sizes:** 360 x 640, 390 x 844, 844 x 390, 1280 x 800, 2560 x 1080, each with the longest values and with a message showing: `auditHud` lists nothing. Put the pause button and the touch buttons into `avoid`. Then look at the pictures: the corners of the HUD are the corners of the game.
2. **Glance test:** a screenshot from the middle of the action, shown to a person for one second. They know lives and score.
3. **Contrast:** over the brightest and the darkest scene of the game, at least 4.5.
4. **Still:** nothing happens for five seconds: `hud.writes` does not change.
5. **Storm:** 100 points in one second. At most 12 pops, the score ends exactly right, the frame rate stays.
6. **Pause** in the middle of a message, for five seconds: it is still there afterwards, for the rest of its time.
7. **Restart:** score, bars, messages and pops of the old round are gone in the first picture.
8. **Reduced motion** switched on: values change without jumping or running.
9. **Clicks** go through the HUD into the game, everywhere.

## Output format

```markdown
# HUD: <game>
| Element | Question it answers | Place | Shown when |
|---|---|---|---|
Taken away: <what, and where it is shown now>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- The game runs in a frame that can be much smaller than the screen. Everything here measures the frame, not the device: test it at 360 x 480 too.
- Cover and screenshots look better without a HUD: hide it with `hud.hidden = true` on its element.
