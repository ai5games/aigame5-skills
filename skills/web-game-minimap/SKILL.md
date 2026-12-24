---
name: web-game-minimap
description: Shows players of a browser game where they are and where to go, with a small map in the corner, a big map to open, a fog that lifts where they have been, markers for goals, doors and enemies, arrows at the edge of the screen for things out of sight, and a line along the way when somebody is lost, all on plain canvas without an engine. Covers what a map may give away, tile maps and free worlds, walls that block the view, turning maps, markers that keep apart, tapping and dragging the big map, saving the explored part in a few bytes, colours that everybody can tell apart, a text for screen readers, and tests that compare the map with the real world. Use for "add a minimap", "players get lost", "fog of war", "arrow to the goal" or "show the explored map". Not for making the levels (`web-game-random-maps`) or other displays (`web-game-hud`).
---

# Web game minimap

A map answers three questions at a glance: where am I, where have I been, where do I have to go? Everything else on it makes these three
harder to read. And a map that shows everything takes away the exploring.

## When to use

- The world is larger than the screen and players walk back and forth in it: dungeon, cave, open world, base, racing track.
- Players ask where the exit is, or walk round in circles for a minute.

**Not a good fit:** everything fits on one screen, the way goes only to the right, getting lost is the game (then give at most a compass).

## Step 1: what the map gives away

| Thing | Shown | Why |
|---|---|---|
| Player, with direction | always | first question |
| Floor and walls | when seen, stays afterwards | second question |
| Goal | direction from the start, place when seen | third question |
| Locked door, key | when seen, with the same sign as in the world | plan the way |
| Enemies | only while they are in view | otherwise the map plays the game |
| Secret room | never before it is found | a hole in the map gives it away too |

Try first without a map: signs, light and a striking landmark in every area often do more. Then an arrow. The map comes last.

## Step 2: what has been seen

```js
// fog.js: map = { w, h, cells } with 0 for wall. Another kind of world: divide it into cells for the fog, 1 for all of them.
export function createFog(map, { sight = 7, saved = "" } = {}) {
  const { w, h } = map, seen = new Uint8Array(w * h), view = new Uint8Array(w * h); let last = -1;
  if (saved) try { const s = atob(saved); if (s.length === Math.ceil((w * h) / 8)) for (let i = 0; i < w * h; i++) if (s.charCodeAt(i >> 3) & (1 << (i & 7))) seen[i] = 1; } catch { /* damaged: start with an empty map */ }
  const clear = (x0, y0, x1, y1) => {                                                   // a straight line from middle to middle, without a wall between
    let x = x0, y = y0; const dx = Math.abs(x1 - x0), dy = Math.abs(y1 - y0), sx = Math.sign(x1 - x0), sy = Math.sign(y1 - y0); let e = dx - dy;
    for (;;) { if (x === x1 && y === y1) return true; if ((x !== x0 || y !== y0) && !map.cells[y * w + x]) return false; const d = 2 * e, a = d > -dy, b = d < dx; if (a && b && !map.cells[y * w + x + sx] && !map.cells[(y + sy) * w + x]) return false; if (a) { e -= dy; x += sx; } if (b) { e += dx; y += sy; } }      // not through the crack where two walls touch at a corner
  };
  return { seen, view, get share() { let all = 0; for (let i = 0; i < w * h; i++) if (map.cells[i]) all++; let mine = 0; for (let i = 0; i < w * h; i++) if (map.cells[i] && seen[i]) mine++; return mine / all; },
    look(cx, cy, force = false) {                                                        // true when the map has to be painted again. Costs nothing while the player stays in the cell
      const at = cy * w + cx; if (at === last && !force) return false; last = at; view.fill(0); const open = [];
      for (let y = Math.max(0, cy - sight); y <= Math.min(h - 1, cy + sight); y++) for (let x = Math.max(0, cx - sight); x <= Math.min(w - 1, cx + sight); x++) if ((x - cx) ** 2 + (y - cy) ** 2 <= (sight + 0.5) ** 2 && map.cells[y * w + x] && (clear(cx, cy, x, y) || clear(x, y, cx, cy))) open.push([x, y]);
      const mark = (x, y) => { if (x < 0 || y < 0 || x >= w || y >= h) return; const i = y * w + x; view[i] = seen[i] = 1; }; for (const [x, y] of open) for (let b = -1; b <= 1; b++) for (let a = -1; a <= 1; a++) if (!(a || b) || !map.cells[(y + b) * w + x + a]) mark(x + a, y + b);      // the walls around a floor that is seen
      return true;
    },
    save() { let s = ""; for (let i = 0; i < w * h; i += 8) { let b = 0; for (let k = 0; k < 8; k++) if (seen[i + k]) b |= 1 << k; s += String.fromCharCode(b); } return btoa(s); },
  };
}
```

A door that opens lets the player see further: call `look(x, y, true)` then. While it is closed, count its cell as a wall in the `cells` that the fog gets.

## Step 3: draw

The ground is painted once into its own canvas, one pixel for each cell, and only changed when something new is seen. Each frame then costs one `drawImage`.

```js
// minimap.js: things = [{ x, y, kind, color, always, onlyInView, edge }] in cells, with fractions. always: before it is seen only its direction, at the rim. me = { x, y, angle }, 0 points to the right
const COLORS = { floor: "#8fa3c8", wall: "#2c3654", old: "#5b6a8c", me: "#ffffff", line: "#0b1020" };
const SHAPES = { goal: (c, r) => { for (let i = 0; i < 10; i++) { const a = (i * Math.PI) / 5 - Math.PI / 2, k = i % 2 ? r * 0.45 : r * 1.15; c.lineTo(Math.cos(a) * k, Math.sin(a) * k); } }, enemy: (c, r) => { c.moveTo(0, -r); c.lineTo(r, r * 0.8); c.lineTo(-r, r * 0.8); }, door: (c, r) => c.rect(-r * 0.8, -r * 0.8, r * 1.6, r * 1.6), key: (c, r) => { c.moveTo(0, -r); c.lineTo(r, 0); c.lineTo(0, r); c.lineTo(-r, 0); }, dot: (c, r) => c.arc(0, 0, r * 0.7, 0, 7) };
export function sign(c, kind, x, y, r, color) { c.save(); c.translate(x, y); c.beginPath(); (SHAPES[kind] ?? SHAPES.dot)(c, r); c.closePath(); c.lineWidth = Math.max(2, r / 2.5); c.strokeStyle = COLORS.line; c.lineJoin = "round"; c.stroke(); c.fillStyle = color; c.fill(); c.restore(); }
export function createMinimap(map, fog, { colors = {} } = {}) {
  const C = { ...COLORS, ...colors }, ground = document.createElement("canvas"); ground.width = map.w; ground.height = map.h; const g = ground.getContext("2d");
  function paint() { g.clearRect(0, 0, map.w, map.h); for (let y = 0; y < map.h; y++) for (let x = 0; x < map.w; x++) { const i = y * map.w + x; if (fog && !fog.seen[i]) continue; g.fillStyle = map.cells[i] ? (!fog || fog.view[i] ? C.floor : C.old) : C.wall; g.fillRect(x, y, 1, 1); } } paint();
  const at = (x, y) => Math.floor(y) * map.w + Math.floor(x), shown = (t) => !fog || t.always || (t.onlyInView ? fog.view[at(t.x, t.y)] : fog.seen[at(t.x, t.y)]);
  return { paint, ground, shown,
    // box = { x, y, w, h } on the canvas c, scale = pixels per cell, center = cell in the middle, turn = true: the way ahead points up
    draw(c, box, { me, things = [], scale = 4, center = me, turn = false, way = null, round = false, avoid = [] }) {                                  // avoid = [[x, y], ...]: points on the canvas that the map must not hide
      const mx = box.x + box.w / 2, my = box.y + box.h / 2, rot = turn ? -me.angle - Math.PI / 2 : 0, cos = Math.cos(rot), sin = Math.sin(rot), put = (x, y) => { const a = (x - center.x) * scale, b = (y - center.y) * scale; return [mx + a * cos - b * sin, my + a * sin + b * cos]; }, places = [];
      c.save(); if (avoid.some(([x, y]) => x > box.x - 24 && y > box.y - 24 && x < box.x + box.w + 24 && y < box.y + box.h + 24)) c.globalAlpha *= 0.3; c.beginPath(); if (round) c.arc(mx, my, Math.min(box.w, box.h) / 2, 0, 7); else c.rect(box.x, box.y, box.w, box.h); c.fillStyle = "#0b1020d9"; c.fill(); c.clip();
      c.save(); c.translate(mx, my); c.rotate(rot); c.scale(scale, scale); c.translate(-center.x, -center.y); c.imageSmoothingEnabled = false; c.drawImage(ground, 0, 0); c.restore();
      if (way?.length) { c.beginPath(); for (const [x, y] of way) c.lineTo(...put(x + 0.5, y + 0.5)); c.setLineDash([5, 5]); c.lineWidth = 3; c.strokeStyle = "#ffd24a"; c.stroke(); c.setLineDash([]); }
      const r = Math.max(5, Math.min(9, scale * 0.9)), m = r + 3; for (const t of things) { if (!shown(t)) continue; const secret = fog && t.always && !fog.seen[at(t.x, t.y)]; let [x, y] = put(t.x, t.y); const dx = x - mx, dy = y - my, k = round ? (Math.min(box.w, box.h) / 2 - m) / (Math.hypot(dx, dy) || 1) : Math.min((box.w / 2 - m) / Math.abs(dx || 1e-9), (box.h / 2 - m) / Math.abs(dy || 1e-9)); if (k < 1 || secret) { if (!t.edge && !secret) continue; x = mx + dx * k; y = my + dy * k; } places.push({ t, x, y, out: k < 1 || secret }); }      // edge: true stays at the rim when it is outside
      places.sort((a, b) => (a.t.kind === "goal") - (b.t.kind === "goal")); for (const p of places) sign(c, p.t.kind, p.x, p.y, p.out ? r * 0.8 : r, p.t.color);
      const [px, py] = put(me.x, me.y); c.translate(px, py); c.rotate(me.angle + rot); c.beginPath(); c.moveTo(r * 1.3, 0); c.lineTo(-r, r * 0.9); c.lineTo(-r * 0.5, 0); c.lineTo(-r, -r * 0.9); c.closePath(); c.lineWidth = 3; c.strokeStyle = C.line; c.stroke(); c.fillStyle = C.me; c.fill(); c.restore(); return places;
    } };
}
```

- Call `paint()` only when `fog.look()` returns true, or when the world has changed.
- **Turn or not?** North up is easier to learn by heart. Turning suits driving and first person. Offer it as a setting, not in the middle of the game.
- Size: a fifth to a quarter of the shorter side of the screen, at least 96 px, away from thumbs (`mobile-touch-controls`). 20 to 30 cells across are enough.
- It covers a part of the game. Give `avoid` the place of the player and of everything dangerous on the screen: the map fades when one of them comes under it. Better still, put it beside the picture where there is room.
- **The same fog on the game.** If the screen shows a room that the map does not know yet, nobody trusts the map. Draw the world with `fog.seen` and `fog.view` too, or give `sight` the size of the screen.
- Colours alone are not enough: every kind has its own shape. Floor and wall differ in brightness.

## Step 4: arrows to things out of sight

```js
// arrows.js: view = the visible part of the world { x, y, w, h }, screen = { w, h, safe } in pixels. Returns null while the target can be seen
import { sign } from "./minimap.js";
export function arrow(target, view, screen) {
  const x = ((target.x - view.x) / view.w) * screen.w, y = ((target.y - view.y) / view.h) * screen.h, s = screen.safe ?? 36; if (x >= 0 && y >= 0 && x <= screen.w && y <= screen.h) return null;
  const mx = screen.w / 2, my = screen.h / 2, dx = x - mx, dy = y - my, k = Math.min((mx - s) / Math.abs(dx || 1e-9), (my - s) / Math.abs(dy || 1e-9)); return { x: mx + dx * k, y: my + dy * k, angle: Math.atan2(dy, dx), far: Math.hypot(target.x - view.x - view.w / 2, target.y - view.y - view.h / 2) };
}
export function drawArrows(c, targets, view, screen, { most = 3, gap = 34 } = {}) {
  const list = targets.map((t) => ({ t, a: arrow(t, view, screen) })).filter((p) => p.a).sort((p, q) => (q.t.kind === "goal") - (p.t.kind === "goal") || p.a.far - q.a.far), done = [];
  for (const { t, a } of list) { if (done.length === most) break; if (done.some((d) => Math.hypot(d.x - a.x, d.y - a.y) < gap)) continue; done.push(a); c.save(); c.translate(a.x, a.y); c.rotate(a.angle); c.beginPath(); c.moveTo(22, 0); c.lineTo(10, 9); c.lineTo(10, -9); c.closePath(); c.fillStyle = t.color; c.strokeStyle = "#0b1020"; c.lineWidth = 3; c.stroke(); c.fill(); c.restore(); sign(c, t.kind, a.x, a.y, 9, t.color); }
  return done;
}
```

An arrow points straight at the goal, not along the way. In a maze it leads against walls: use the line from step 5 there, or no arrow at all. The goal at the rim of the small map says the same: one of the two is enough.

## Step 5: the big map, and help for the lost

```js
// bigmap.js: canvas in a dialog. Drag, wheel, two fingers, arrow keys, + and -. onTap gives the cell, for a flag of one's own
import { createMinimap } from "./minimap.js";
export function createBigMap(canvas, map, fog, get, { onTap = () => {} } = {}) {
  let mini = createMinimap(map, fog); const c = canvas.getContext("2d"), fingers = new Map(); let scale = 8, center = null, moved = 0, places = [];
  const least = () => Math.min(canvas.clientWidth / map.w, canvas.clientHeight / map.h, 8), limit = () => { scale = Math.max(least(), Math.min(40, scale)); center.x = Math.max(0, Math.min(map.w, center.x)); center.y = Math.max(0, Math.min(map.h, center.y)); };
  function draw() { if (!center) return; const k = devicePixelRatio || 1, w = canvas.clientWidth, h = canvas.clientHeight; if (canvas.width !== Math.round(w * k) || canvas.height !== Math.round(h * k)) { canvas.width = Math.round(w * k); canvas.height = Math.round(h * k); } limit(); c.setTransform(k, 0, 0, k, 0, 0); c.clearRect(0, 0, w, h); places = mini.draw(c, { x: 0, y: 0, w, h }, { ...get(), scale, center }); }
  const cell = (e) => { const b = canvas.getBoundingClientRect(); return { x: center.x + (e.clientX - b.left - b.width / 2) / scale, y: center.y + (e.clientY - b.top - b.height / 2) / scale }; }, zoom = (f, e) => { const p = e ? cell(e) : { ...center }; scale *= f; limit(); if (e) { const q = cell(e); center.x += p.x - q.x; center.y += p.y - q.y; } draw(); };      // what lies under the finger stays there
  canvas.style.touchAction = "none"; canvas.tabIndex = 0;
  canvas.addEventListener("pointerdown", (e) => { if (!center) return; canvas.setPointerCapture(e.pointerId); if (!fingers.size) moved = 0; fingers.set(e.pointerId, e); });
  canvas.addEventListener("pointermove", (e) => { const was = fingers.get(e.pointerId); if (!was) return; const n = fingers.size, other = [...fingers.values()].find((f) => f.pointerId !== e.pointerId); moved += Math.abs(e.clientX - was.clientX) + Math.abs(e.clientY - was.clientY); fingers.set(e.pointerId, e); center.x -= (e.clientX - was.clientX) / scale / n; center.y -= (e.clientY - was.clientY) / scale / n; if (other) { const d = (a) => Math.hypot(a.clientX - other.clientX, a.clientY - other.clientY); zoom(d(e) / (d(was) || 1), { clientX: (e.clientX + other.clientX) / 2, clientY: (e.clientY + other.clientY) / 2 }); } else draw(); });
  canvas.addEventListener("pointerup", (e) => { if (fingers.delete(e.pointerId) && !fingers.size && moved < 8) { const p = cell(e); if (p.x >= 0 && p.y >= 0 && p.x < map.w && p.y < map.h) onTap(p); draw(); } }); canvas.addEventListener("pointercancel", (e) => { fingers.delete(e.pointerId); moved = 99; });
  canvas.addEventListener("wheel", (e) => { e.preventDefault(); zoom(e.deltaY < 0 ? 1.2 : 1 / 1.2, e); }, { passive: false });
  canvas.addEventListener("keydown", (e) => { const step = 40 / scale, m = { ArrowLeft: [-step, 0], ArrowRight: [step, 0], ArrowUp: [0, -step], ArrowDown: [0, step] }[e.key]; if (m) { center.x += m[0]; center.y += m[1]; draw(); } else if (e.key === "+" || e.key === "=") zoom(1.25); else if (e.key === "-") zoom(0.8); else return; e.preventDefault(); e.stopPropagation(); });
  return { draw, load(m, f) { map = m; fog = f; mini = createMinimap(m, f); center = null; },                      // next level: load, never createBigMap again, or every drag counts twice
    open() { mini.paint(); const { me } = get(); center = { x: me.x, y: me.y }; scale = Math.max(8, least()); draw(); canvas.focus(); }, get places() { return places; }, get state() { return { scale, center: { ...center } }; } };
}
```

```js
// way.js: the shortest way over cells that the player knows. To a place not seen yet: to the edge of the known part that is nearest to it
export function knownWay(map, fog, from, to) {
  const { w, h } = map, id = (p) => Math.floor(p.y) * w + Math.floor(p.x), a = id(from), b = id(to), prev = new Int32Array(w * h).fill(-2), list = [a], can = (i) => map.cells[i] && (!fog || fog.seen[i]); prev[a] = -1; let end = a, best = Infinity;
  for (let k = 0; k < list.length; k++) { const i = list[k], x = i % w, next = [x > 0 ? i - 1 : -1, x < w - 1 ? i + 1 : -1, i - w, i + w].filter((j) => j >= 0 && j < w * h); if (i === b) { end = i; break; } const far = Math.abs(x - (b % w)) + Math.abs(((i / w) | 0) - ((b / w) | 0)); if (next.some((j) => map.cells[j] && fog && !fog.seen[j]) && far < best) { best = far; end = i; } for (const j of next) if (prev[j] === -2 && can(j)) { prev[j] = i; list.push(j); } }
  const out = []; for (let i = end; i !== -1; i = prev[i]) out.push([i % w, (i / w) | 0]); return out.reverse();
}
export function where(me, target, words = ["right", "below right", "below", "below left", "left", "above left", "above", "above right"]) { const dx = target.x - me.x, dy = target.y - me.y; return { word: words[(Math.round(Math.atan2(dy, dx) / (Math.PI / 4)) + 8) % 8], steps: Math.round(Math.abs(dx) + Math.abs(dy)) }; }
```

- **Help only when it is needed:** show the line after 60 to 90 seconds without a new cell and without coming closer to the goal, or when a button is pressed. Not from the beginning.
- The line uses known cells only, so it never gives away a secret.
- The world stops while the big map is open. M and a button open and close it, Escape closes it (`web-game-menus`).

## Step 6: put together

```js
const fog = createFog(level, { sight: 7, saved: state.fog?.[level.seed] }), mini = createMinimap(level, fog);
const things = () => [{ ...exit, kind: "goal", color: "#ffd24a", edge: true, always: true }, ...doors.map((d) => ({ ...d, kind: "door", color: d.color })), ...enemies.map((e) => ({ x: e.x, y: e.y, kind: "enemy", color: "#ff6b6b", onlyInView: true }))];
function step() { if (fog.look(Math.floor(me.x), Math.floor(me.y))) mini.paint(); }
function hud(c) { mini.draw(c, { x: W - 132, y: 12, w: 120, h: 120 }, { me, things: things(), scale: 5, avoid: [onScreen(me), ...enemies.map(onScreen)] }); drawArrows(c, [exitTarget], camera, { w: W, h: H }); }
const big = createBigMap(mapDialog.querySelector("canvas"), level, fog, () => ({ me, things: things() }));
mapButton.onclick = () => { mapDialog.showModal(); big.open(); mapText.textContent = `Exit: ${where(me, exit).word}, about ${where(me, exit).steps} steps. ${Math.round(fog.share * 100)} % explored.`; };
```

`mapText` lies in the dialog as ordinary text: screen readers read it, and others like it too. Save `fog.save()` for each level by its seed or number: 200 bytes for 48 x 32 cells.

**A world without cells** (free positions, track, islands): fog and ground in cells of 1/100 to 1/50 of its width, and divide every position by the size of such a cell.

## Verification

1. **Same as the world:** at 200 random places, the pixel of the map under each thing belongs to the cell on which it stands, with `turn` too.
2. **Fog:** nothing behind a closed wall is ever `seen`. Walk through the whole level: `share` reaches 1.
3. **Nothing given away:** at the start `draw` returns only the goal, with `out: true`, in both maps.
4. **Arrows:** for 1000 random targets each lies inside the safe edge and points at its target. None while the target can be seen.
5. **Saved:** save, load, same picture. A damaged text gives an empty map, no error.
6. **Time:** drawing the small map takes under 1 ms, `look` under 2 ms on a slow phone.
7. **Big map:** mouse, wheel, two fingers and keys. What lies under the finger stays under it. A tap sets the flag, dragging does not. After three levels one drag still moves it once.
8. **Seen in grey:** every kind can still be told apart.
9. **People:** put somebody into the middle of a level and ask after five seconds: where are you, where to? NOT CHECKED if nobody was asked.

## Output format

```markdown
# Map: <game>
| Thing | Shown when | Shape and colour |
|---|---|---|
Small map: <place, size, cells across, north up or turning>. Help for the lost: <when>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Show the big map in one of the screenshots only if it does not give away the goal (`game-store-art`).
- Check the corner: the small map must not lie under the notch or the buttons for touch.
