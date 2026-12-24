---
name: web-game-drag-and-drop
description: Builds dragging for browser games, such as inventories, card hands, puzzle pieces and tiles, without an engine or library, for mouse, touch, pen, keyboard and gamepad. Covers one pointer at a time, dragging from a list that scrolls, pieces that stay visible above the finger, forgiving drop targets, stacking, splitting and swapping, what happens when a call, a menu or a second finger interrupts a drag, a way to play without dragging at all, and a random test which proves that no item is ever lost or doubled. Use for "drag and drop inventory", "the page scrolls when I drag on my phone", "the item disappears when I let go outside", "my finger covers the piece" or "make the cards draggable". Not for virtual joysticks and touch buttons (`mobile-touch-controls`) or menus (`web-game-menus`).
---

# Web game drag and drop

Dragging works after ten minutes on the developer's computer. On a phone the page scrolls instead, the finger hides the piece, a second
finger tears it away, and an item let go at the wrong moment is gone or there twice.

## When to use

- Inventory, chest, shop, card hand, jigsaw or block puzzle, dressing up, sorting, building from parts.
- A drag that works with the mouse but not on a phone.
- Items that vanish, double or stay hanging in the air.

**Not a good fit:** steering a figure (`mobile-touch-controls`), aiming and slingshots (one gesture, no target), the drag system of an engine.

Do not use the drag and drop built into HTML (`draggable`, `dragstart`): it is made for files and text, differs from browser to browser and draws a picture you cannot control.

## Step 1: one rule before any code

**The game state changes only once, at the drop.** While dragging, the item still belongs to its old place. What moves is a picture.

So every interruption has the same simple answer: remove the picture. Nothing has to be put back, because nothing was taken.

## Step 2: the page must keep still

```css
.field { touch-action: none; user-select: none; -webkit-user-select: none; -webkit-touch-callout: none; }      /* before the finger comes down. Later is too late */
.strip { touch-action: pan-x; overflow-x: auto; }                                         /* a row that scrolls sideways: pull upwards to take something out */
.strip.fits { touch-action: none; }                                                       /* nothing to scroll: take it out in any direction */
.field img { pointer-events: none; }                                                      /* or the browser drags the picture itself */
.ghost { position: fixed !important; left: 0; top: 0; margin: 0 !important; pointer-events: none; z-index: 10; will-change: transform; }
.slot.can { outline: 3px dashed #fff; } .slot.over { outline: 3px solid gold; }
```

## Step 3: the drag

```js
// drag.js: everything in page pixels. Works for elements and for canvas, because pick() decides what is under the finger.
export function createDrag(field, { pick, start = () => {}, move = () => {}, drop, cancel = () => {}, tap = () => {}, slop = 6, lift = 50 }) {
  let d = null; const end = () => { const old = d; d = null; if (old && field.hasPointerCapture?.(old.id)) field.releasePointerCapture(old.id); return old; };
  const place = (e) => ({ x: e.clientX - d.dx, y: e.clientY - d.dy - (d.touch ? Math.min(lift, Math.max(0, innerHeight - e.clientY)) : 0) });      // above the finger, but the lower edge stays within reach
  function stop() { const old = end(); if (old?.on) cancel(old.item); }                    // every way of being interrupted ends here
  field.addEventListener("pointerdown", (e) => {
    if (d || e.button !== 0) return; const hit = pick(e.clientX, e.clientY, e); if (!hit) return;      // a second finger is ignored. hit = { item, x, y (its middle), pull: "y" when it lies in a strip that scrolls, fixed: true for an empty place: tap only }
    d = { id: e.pointerId, item: hit.item, fixed: hit.fixed, pull: e.pointerType === "touch" && hit.pull, dx: e.clientX - hit.x, dy: e.clientY - hit.y, sx: e.clientX, sy: e.clientY, touch: e.pointerType === "touch", on: false }; field.setPointerCapture(e.pointerId);      // keeps coming when the pointer leaves the window
  });
  field.addEventListener("pointermove", (e) => {
    if (!d || e.pointerId !== d.id) return; if (e.pointerType === "mouse" && !(e.buttons & 1)) return stop();      // let go where nobody told us
    if (!d.on) { const mx = Math.abs(e.clientX - d.sx), my = Math.abs(e.clientY - d.sy); if (Math.hypot(mx, my) < (d.touch ? slop * 1.6 : slop)) return; d.far = true; if (d.fixed || (d.pull === "y" && my <= mx)) return; d.on = true; start(d.item, place(e)); }
    move(d.item, place(e));
  });
  field.addEventListener("pointerup", (e) => { if (!d || e.pointerId !== d.id) return; const at = place(e), old = end(); if (old.on) drop(old.item, at); else if (!old.far) tap(old.item, e); });
  for (const type of ["pointercancel", "lostpointercapture"]) field.addEventListener(type, (e) => { if (d && e.pointerId === d.id) stop(); });
  addEventListener("blur", stop); addEventListener("resize", stop); document.addEventListener("visibilitychange", stop);
  addEventListener("keydown", (e) => { if (e.code === "Escape" && d?.on) { e.preventDefault(); e.stopImmediatePropagation(); stop(); } }, true);      // Escape puts it back and does not open the menu
  field.addEventListener("contextmenu", (e) => { if (d) e.preventDefault(); }); field.addEventListener("dragstart", (e) => e.preventDefault());
  return { stop, get item() { return d?.on ? d.item : null; } };
}
```

- Call `drag.stop()` when a menu opens, the round ends or the item is taken away by the game.
- The grip stays: a piece taken at its corner hangs at its corner. Only on touch it moves up, so that it can be seen.
- An empty place counts as tapped only when the finger leaves it without moving. Otherwise scrolling a strip puts down what was chosen.
- `slop` separates a tap from a drag. Fingers tremble more than a mouse.

## Step 4: forgiving targets

People let go when it **looks** right. What counts is the piece, not the finger, and near is good enough.

```js
// targets.js: boxes are { x, y, w, h } with x, y at the upper left. ok: false for places that do not take the item
export function bestTarget(box, targets, { reach = 28, old = null } = {}) {               // old: what was chosen a moment ago. It keeps a small lead, or the frame flickers between two places
  let best = null, top = 0;
  for (const t of targets) {
    const w = Math.min(box.x + box.w, t.x + t.w) - Math.max(box.x, t.x), h = Math.min(box.y + box.h, t.y + t.h) - Math.max(box.y, t.y);
    let s = 0; if (w > 0 && h > 0) s = 1 + (w * h) / Math.min(box.w * box.h, t.w * t.h); else if (t.ok !== false) { const gap = Math.hypot(Math.max(0, -w), Math.max(0, -h)); if (gap < reach) s = 1 - gap / reach; }
    if (s && t.id === old) s += 0.15; if (s > top) { top = s; best = t; }
  }
  return best?.ok === false ? null : best;                                             // squarely on a place that does not take it: home, not into the neighbour
}
export function boxOf(id, el, ok = true, view = null) {                                    // view: the strip it lies in. What is scrolled out of sight is no target
  const r = el.getBoundingClientRect(), c = view?.getBoundingClientRect() ?? r, x = Math.max(r.left, c.left), y = Math.max(r.top, c.top); return { id, x, y, w: Math.max(0, Math.min(r.right, c.right) - x), h: Math.max(0, Math.min(r.bottom, c.bottom) - y), ok };
}
```

- When the drag starts, mark every place that takes the item (`can`), and during the drag the one that would get it (`over`). Show it before the drop, not after.
- Let go on a place that does not take it, or on its own old place: back home. Sliding into the free place beside it looks helpful and is always wrong.
- Let go over nothing: back to the old place. **Never drop or destroy an item because somebody missed.** Throwing away needs its own target.
- Measure the boxes when the drag starts. If the list can scroll meanwhile, measure again. What is scrolled out of sight is no target.

## Step 5: the rules, without any screen

```js
// slots.js: slots = [{ item: "apple", n: 3 }, null, ...]. Returns new slots, or null when it is not allowed. Never changes what it was given.
export function plan(slots, from, to, { n = Infinity, max = () => 99, fits = () => true } = {}) {
  const a = slots[from], b = slots[to]; if (!a || from === to || !(to in slots) || !(n >= 1) || !fits(to, a)) return null; const want = Math.min(Math.floor(n), a.n), out = [...slots], rest = (k) => (a.n > k ? { ...a, n: a.n - k } : null);
  if (!b) { const k = Math.min(want, max(a.item)); out[to] = { ...a, n: k }; out[from] = rest(k); return out; }
  if (b.item === a.item && max(a.item) > 1) { const k = Math.min(want, max(a.item) - b.n); if (k <= 0) return null; out[to] = { ...b, n: b.n + k }; out[from] = rest(k); return out; }      // what does not fit stays where it was
  if (want < a.n || !fits(from, b)) return null; out[to] = a; out[from] = b; return out;                       // change places, only if both fit
}
export const count = (slots) => { const c = {}; for (const s of slots) if (s) c[s.item] = (c[s.item] ?? 0) + s.n; return c; };
```

- Bag, chest and equipment are **one** array with sections, or two moves can contradict each other.
- `fits(to, item)` is asked in both directions of a swap: a sword leaves the hand only if what comes in is a weapon.
- Trading and online games: the server runs `plan` again.

## Step 6: without dragging

Some players cannot drag, on a trackpad it is a pain, and a gamepad has no pointer. Tap the item, then tap the place. The same code serves keyboard and gamepad.

```js
// carry.js: choose, then put. say() writes into an element with aria-live="polite"
export function createCarry({ get, name, put, show = () => {}, say = () => {} }) {
  let from = null; const set = (i) => { from = i; show(i); };
  return {
    use(i) { if (from === null) { if (get(i)) { set(i); say(`${name(i)} chosen. Choose a place.`); } return; } if (from === i) { set(null); say("Put back."); return; } const f = from, what = name(f); if (put(f, i)) { set(null); say(`${what} moved.`); } else say("Does not fit there."); },      // not allowed: still in the hand, try another place
    stop() { if (from === null) return false; set(null); return true; }, get from() { return from; },
  };
}
export function step(boxes, now, dir) {                                                  // arrow keys and D-pad: the nearest place in this direction
  const c = (b) => [b.x + b.w / 2, b.y + b.h / 2], me = boxes.find((b) => b.id === now); if (!me) return boxes[0]?.id; const [x, y] = c(me); let best = now, cost = Infinity;
  for (const b of boxes) { if (b === me) continue; const [bx, by] = c(b), dx = bx - x, dy = by - y, main = { left: -dx, right: dx, up: -dy, down: dy }[dir], off = Math.abs(dir === "left" || dir === "right" ? dy : dx); if (main > 4 && main + off * 2.5 < cost) { cost = main + off * 2.5; best = b.id; } }
  return best;
}
```

On a gamepad the D-pad calls `step`, A calls `carry.use` and B calls `carry.stop`.

Shortcuts help everybody: a double tap or Shift + click sends an item straight to the other side.

## Step 7: put together

An inventory of `<button class="slot">` elements inside `.field`:

```js
const slots = [...field.querySelectorAll(".slot")], label = (i) => (state[i] ? `${state[i].item} ${state[i].n}` : "empty"); let state = load(), ghost = null, off = [0, 0], boxes = [], over = null;
function draw() { slots.forEach((e, i) => { const t = label(i); if (e.dataset.t !== t) { e.dataset.t = t; e.textContent = state[i] ? t : ""; e.setAttribute("aria-label", t); } }); for (const s of field.querySelectorAll(".strip")) s.classList.toggle("fits", s.scrollWidth <= s.clientWidth); }      // changes the buttons, never replaces them: the focus would be lost. Call it again when the field becomes visible
function tryMove(from, to, o) { const next = plan(state, from, to, { ...RULES, ...o }); if (!next) return false; state = next; draw(); save(state); return true; }      // the only place that changes the state
function mark(from) { boxes = slots.map((e, i) => boxOf(i, e, from !== null && !!plan(state, from, i, RULES), e.closest(".strip"))); slots.forEach((e, i) => { e.classList.toggle("can", boxes[i].ok); e.classList.remove("over"); }); over = null; }
const at = (x, y) => `translate(${x - off[0]}px,${y - off[1]}px)`;
function glide(el, x, y, done) { if (matchMedia("(prefers-reduced-motion: reduce)").matches) return done(); const a = el.animate({ transform: at(x, y) }, { duration: 160, easing: "ease-out" }); a.onfinish = a.oncancel = done; }
function clean(from, home) { slots[from].style.opacity = ""; const g = ghost; ghost = null; mark(null); if (!g) return; const r = slots[from].getBoundingClientRect(); if (home) glide(g, r.left, r.top, () => g.remove()); else g.remove(); }
function follow(i, p) { const w = slots[i].offsetWidth, h = slots[i].offsetHeight, b = { x: p.x - w / 2, y: p.y - h / 2, w, h }; ghost.style.transform = at(b.x, b.y); const t = bestTarget(b, boxes, { old: over })?.id ?? null; if (t !== over) { slots[over]?.classList.remove("over"); slots[t]?.classList.add("over"); over = t; } }
const drag = createDrag(field, {
  pick(x, y, e) { const i = slots.indexOf(e.target.closest(".slot")); if (i < 0) return null; const r = slots[i].getBoundingClientRect(); return { item: i, x: r.left + r.width / 2, y: r.top + r.height / 2, fixed: !state[i], pull: e.target.closest(".strip:not(.fits)") ? "y" : null }; },
  start(i) { carry.stop(); ghost = slots[i].cloneNode(true); ghost.className = "slot ghost"; ghost.removeAttribute("id"); ghost.inert = true; ghost.style.width = `${slots[i].offsetWidth}px`; ghost.style.height = `${slots[i].offsetHeight}px`; field.append(ghost); const z = ghost.getBoundingClientRect(); off = [z.left, z.top]; slots[i].style.opacity = 0.35; mark(i); },
  move: follow,
  drop(i, p) { follow(i, p); const done = over !== null && tryMove(i, over); clean(i, !done); }, cancel(i) { clean(i, true); }, tap(i) { carry.use(i); },
});
const carry = createCarry({ get: (i) => state[i], name: label, put: (a, b) => tryMove(a, b), show: (i) => { mark(i); slots.forEach((e, k) => e.setAttribute("aria-pressed", k === i)); }, say: (t) => { live.textContent = t; } });
field.addEventListener("click", (e) => { if (e.detail === 0) { const i = slots.indexOf(e.target.closest(".slot")); if (i >= 0) carry.use(i); } });      // detail 0: Enter, Space or a screen reader. Taps have come through the drag already
field.addEventListener("keydown", (e) => { const dir = { ArrowLeft: "left", ArrowRight: "right", ArrowUp: "up", ArrowDown: "down" }[e.key]; if (dir) { e.preventDefault(); slots[step(slots.map((s, i) => boxOf(i, s)), slots.indexOf(document.activeElement), dir)]?.focus(); } else if (e.key === "Escape" && carry.stop()) e.stopPropagation(); });
field.addEventListener("scroll", () => { if (drag.item !== null) mark(drag.item); }, true); addEventListener("resize", draw); draw();
```

- The ghost goes **into the field**, not into `body`: there it keeps the styles of the game, and in a `<dialog>` it would lie behind it. `off` puts it right when the field is moved by a transform.

**On a canvas** `pick` goes through the pieces from the top one down and converts with the canvas size:

```js
const toGame = (cv, x, y) => { const r = cv.getBoundingClientRect(); return [((x - r.left) * cv.width) / r.width, ((y - r.top) * cv.height) / r.height]; };
const topPiece = (pieces, gx, gy, pad = 0) => pieces.findLast((p) => !p.done && gx > p.x - p.w / 2 - pad && gx < p.x + p.w / 2 + pad && gy > p.y - p.h / 2 - pad && gy < p.y + p.h / 2 + pad);      // pad: small pieces need at least 44 px on the screen
```

## Step 8: prove that nothing gets lost

```js
// fuzz.js: thousands of random moves. Every kind of item must be there afterwards in the same number.
import { plan, count } from "./slots.js";
export function fuzz(slots, rules, { rounds = 20000, random = Math.random } = {}) {
  const key = (s) => JSON.stringify(Object.entries(count(s)).sort()), start = key(slots); let s = slots, moves = 0; const int = (n) => Math.floor(random() * n);
  for (let i = 0; i < rounds; i++) { const before = JSON.stringify(s), next = plan(s, int(s.length), int(s.length), { ...rules, n: random() < 0.3 ? 1 + int(5) : Infinity }); if (JSON.stringify(s) !== before) return `round ${i}: the old slots were changed`; if (!next) continue; moves++; if (key(next) !== start) return `round ${i}: ${start} became ${key(next)}`; const bad = next.findIndex((x, k) => x && (x.n < 1 || x.n > (rules.max?.(x.item) ?? 99) || !(rules.fits?.(k, x) ?? true))); if (bad >= 0) return `round ${i}: slot ${bad} breaks the rules`; s = next; }
  return { ok: true, moves };
}
```

## Verification

1. `fuzz` with the real rules of the game: `ok`, and at least a tenth of the rounds are real moves.
2. **Interrupted** in the middle of a drag, each one alone: Escape, second finger, menu, window loses focus, phone turned, tab hidden, let go outside the window. The item is at home, no ghost remains, the next drag works.
3. **Phone:** the page does not scroll or zoom while dragging, a strip still scrolls sideways, also when something is chosen and the finger starts on an empty place, a long press opens no menu, the piece is visible above the finger.
4. **Lower edge:** a target at the very bottom of the screen can be reached by touch.
5. **Near miss:** let go 20 px beside the slot: it goes in. 100 px beside it: back home. On a slot that does not take it, with free slots around: back home.
6. **Without dragging:** the whole game with taps only, and with the keyboard only.
7. **Fast:** twenty drags in ten seconds, also grabbing while the last piece is still gliding home.
8. **Scrolled strip:** let go beside the strip, where places are scrolled out of sight: back home.
9. **The ghost looks like the piece:** same size, picture and letters. Compare a screenshot in the middle of a drag.
10. **Small and scaled:** at 360 x 480, where every place has to be on the screen, and with a canvas that is drawn smaller than its real size.

## Output format

```markdown
# Drag and drop: <game>
| From | To | Rule (stack, swap, limit) | Without dragging |
|---|---|---|---|
fuzz: <rounds, moves, result>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

Name the phone and browser that a person tried. A simulated finger does not tremble and hides nothing.

## Publishing on AI Game5

- The game runs in a frame: letting go outside the frame is the normal case, not the exception.
- Save after each successful move, not while dragging (`web-game-save`).
