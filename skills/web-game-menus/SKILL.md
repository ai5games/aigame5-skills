---
name: web-game-menus
description: Builds the menus of a browser game without an engine, with title, pause, settings, "are you sure?" and game over screens that work with mouse, touch, keyboard and gamepad. Covers a stack of screens with a back step that is always the same, focus that never gets lost, moving between buttons with arrow keys, stick or D-pad, pausing when the player leaves, no key press leaking from the menu into the game, settings that apply at once and are saved, and why confirm() does nothing inside an embedded game. Use for "add a pause menu", "make a settings screen", "the menu does not work with a controller", "the character jumps when I close the menu" or "Esc does nothing in fullscreen". Not for the HUD during play, for touch controls (`mobile-touch-controls`) or for remapping keys (`game-accessibility`).
---

# Web game menus

Menus are the part of a game that everybody uses and nobody tests. The usual faults: Esc closes two things at
once, the game goes on behind the pause screen, the button that says "Resume" also makes the hero jump, a gamepad
player has to reach for the mouse, a setting is forgotten after a reload.

## When to use

- A game that starts at once and has no pause, no settings or no way back.
- Menus that work with the mouse only, or that break in fullscreen, on phones or inside an embedded page.

**Not a good fit:** the display during play, shops with real money, or games in an engine that has its own interface system.

## Step 1: draw the map

List every screen, what leads to it and where "back" goes. Back always goes **one** step. Keep it flat: two levels are enough.

| Screen | Opened from | Back goes to | First choice |
|---|---|---|---|
| Title | Start of the game | (nothing) | Play |
| Pause | Esc, P, Start button, leaving the page | The game | Resume |
| Settings | Title, Pause | Where you came from | First setting |
| Sure? | Restart, Quit, Delete save | Where you came from | **The harmless answer** |
| Game over | The game | Title | Play again |

- Fewer clicks beat more pictures: from opening the page to playing in one press, from losing to playing again in one press.
- "Are you sure?" only where something is lost. Name what is lost, and let the buttons say what they do: "Delete save" and "Keep it", not "Yes" and "No".

## Step 2: real elements

Use `<dialog>` and `<button>` over the canvas, not painted buttons. The browser then does the hard part: everything behind a modal
dialog cannot be clicked or focused, and screen readers know what is going on.

```html
<dialog id="pause" aria-labelledby="pause-t"><h2 id="pause-t">Paused</h2>
  <button data-back autofocus>Resume</button><button data-open="settings">Settings</button><button data-open="quit">Quit</button></dialog>
<dialog id="quit" aria-labelledby="quit-t"><h2 id="quit-t">Quit? This run is lost.</h2>
  <button data-back autofocus>Keep playing</button><button data-do="quit">Quit</button></dialog>
```

`confirm()`, `alert()` and `prompt()` are blocked in many embedded games: the frame needs a special permission, and without it `confirm()` just answers
"no". They also stop music and timers. Use a dialog.

```js
// menus.js: a stack of <dialog> elements. The game runs only while the stack is empty.
export function createMenus({ onChange = () => {}, actions = {}, root = document } = {}) {
  const stack = [], held = new Set(), $ = (id) => root.querySelector(`dialog#${id}`); let padWait = false;
  const top = () => stack.at(-1) ?? null, early = () => performance.now() - top().at < Number(top().d.dataset.wait ?? 0), tell = () => onChange(stack.length > 0, top()?.d.id ?? null);
  const first = (d) => { const all = [...d.querySelectorAll("button,input,select,a[href]")].filter((e) => !e.disabled && e.getClientRects().length); (all.find((e) => e.autofocus) ?? all[0])?.focus(); };      // only what can be seen
  function open(id) {
    const d = $(id); if (!d) throw Error("no dialog: " + id); if (stack.some((s) => s.d === d)) return false;
    if (!d.dataset.ready) { d.dataset.ready = "1"; d.addEventListener("cancel", (e) => { e.preventDefault(); if (top()?.d === d) back(); }); d.addEventListener("close", () => { const i = stack.findIndex((s) => s.d === d); if (i >= 0 && !d.open) drop(i); }); d.addEventListener("click", click); }
    stack.push({ d, from: document.activeElement, at: performance.now() }); d.showModal(); first(d); tell(); return true;
  }
  function drop(i) { const gone = stack.splice(i); for (const s of gone.reverse()) if (s.d.open) s.d.close(); const f = gone.at(-1).from; if (f?.isConnected && f !== document.body) f.focus({ preventScroll: true }); if (stack.length && document.activeElement !== f) first(top().d); padWait = true; tell(); }   // whatever closes it, the stack stays right
  function run(act, b) { if (!actions[act]) throw Error("no action: " + act); actions[act](b); }
  function back() {                                                                    // data-root: no way back (title). data-on-back: an action instead (game over, back to the title)
    if (!stack.length || "root" in top().d.dataset || early()) return false; const act = top().d.dataset.onBack; if (act) run(act); else drop(stack.length - 1); return true;
  }
  function closeAll() { if (stack.length) drop(0); }
  function click(e) { const b = e.target.closest("button,a"); if (!b || !stack.length || !e.currentTarget.contains(b) || early()) return; const { back: isBack, open: to, do: act } = b.dataset; if (isBack !== undefined) back(); else if (to) open(to); else if (act) run(act, b); }
  // Keys that belong to a menu never reach the game, not even their repeats after the menu has closed.
  addEventListener("keydown", (e) => { if (stack.length) { held.add(e.code); if (e.repeat && /Enter|Space/.test(e.code) && e.target.closest?.("button,a")) e.preventDefault(); if (e.code === "Escape") { e.preventDefault(); e.stopImmediatePropagation(); if (!e.repeat) back(); } return; } if (held.has(e.code)) { if (e.repeat) { e.preventDefault(); e.stopImmediatePropagation(); } else held.delete(e.code); } }, true);
  addEventListener("keyup", (e) => { held.delete(e.code); }, true); addEventListener("blur", () => held.clear());
  return {
    open, back, closeAll, get isOpen() { return stack.length > 0; }, get top() { return top()?.d ?? null; },
    // the pad as the game may see it: nothing until every button that was pressed in the menu is up again
    pad(p) { if (!p || stack.length) return null; if (padWait) { if (p.buttons.some((b) => b.pressed)) return null; padWait = false; } return p; },
  };
}
```

- The browser reports `close` a moment late. A dialog that was opened again in the meantime must stay open: that is what `!d.open` is for.
- Create the menus **before** the game adds its own key listeners, and let the game skip its input while `menus.isOpen`.
- When a menu opens, also forget the keys the player is holding, or the hero runs on after "Resume": clear your set of pressed keys in `onChange`.

The game over screen needs care the other way round: the player is still hammering the jump button when it appears, and would press "Play again" without
ever seeing the result. `data-wait` ignores everything for that many milliseconds:

```html
<dialog id="over" data-wait="600" data-on-back="title" aria-labelledby="over-t"><h2 id="over-t">Game over</h2><p id="result"></p>
  <button data-do="play" autofocus>Play again</button><button data-do="title">Title</button></dialog>
```

## Step 3: arrow keys and gamepad

```js
// nav.js: moves the focus in the open dialog. Keyboard by events, gamepad by looking at it every frame.
export function createNav(menus, { onStart = () => {} } = {}) {
  const items = () => (menus.top ? [...menus.top.querySelectorAll("button,input,select,a[href]")].filter((e) => !e.disabled && e.getClientRects().length) : []);
  function move(dir) {
    const all = items(), now = document.activeElement, i = all.indexOf(now); if (!all.length) return; if (i < 0) return all[0].focus();
    const side = dir === "left" || dir === "right", sign = dir === "right" || dir === "down" ? 1 : -1;
    if (side && now.type === "range") { const v = now.value; if (sign > 0) now.stepUp(); else now.stepDown(); if (now.value !== v) now.dispatchEvent(new Event("input", { bubbles: true })); return; }
    const mid = (e) => { const r = e.getBoundingClientRect(); return [r.x + r.width / 2, r.y + r.height / 2, r]; }, [x, y, me] = mid(now); let best = null, cost = Infinity, far = null, most = -Infinity;
    for (const e of all) {
      if (e === now) continue; const [ex, ey, r] = mid(e), main = (side ? ex - x : ey - y) * sign, cross = side ? Math.max(0, r.top - me.bottom, me.top - r.bottom) : Math.max(0, r.left - me.right, me.left - r.right), off = Math.abs(side ? ey - y : ex - x);
      if (main > 4 && !(side && cross > 0)) { const c = main + cross * 3 + off * 0.2; if (c < cost) { cost = c; best = e; } }
      if (!side && -main > 4 && -main - off * 0.2 > most) { most = -main - off * 0.2; far = e; }             // from the last one down to the first one
    }
    (best ?? far)?.focus();
  }
  const KEYS = { ArrowUp: "up", ArrowDown: "down", ArrowLeft: "left", ArrowRight: "right" };
  addEventListener("keydown", (e) => {
    const dir = KEYS[e.code]; if (!menus.isOpen || !dir || e.isComposing || e.target.matches?.("input:not([type=range]):not([type=checkbox]),textarea,select")) return;
    e.preventDefault(); move(dir);                                                    // also on a slider: up and down leave it, left and right change it
  }, true);
  let was = {}, next = 0;
  return {
    move,
    poll(pads = navigator.getGamepads?.() ?? [], t = performance.now()) {               // every frame, also while the game is paused
      const p = [...pads].find((x) => x?.connected !== false && x?.buttons?.length); if (!p) return; const b = (i) => !!p.buttons[i]?.pressed, ax = p.axes ?? [];
      const dir = b(12) || ax[1] < -0.5 ? "up" : b(13) || ax[1] > 0.5 ? "down" : b(14) || ax[0] < -0.5 ? "left" : b(15) || ax[0] > 0.5 ? "right" : null, is = { dir, a: b(0), b: b(1), start: b(9) };
      const old = was; was = is;                                                        // remembered first: what follows may open or close a menu
      if (is.start && !old.start) return onStart(); if (!menus.isOpen) { next = t + 400; return; }
      if (dir && (dir !== old.dir || t >= next)) { next = t + (dir !== old.dir ? 400 : 130); move(dir); }
      if (is.a && !old.a) { const e = document.activeElement; if (items().includes(e)) e.click(); else items()[0]?.focus(); } else if (is.b && !old.b) menus.back();
    },
  };
}
```

- Show the focus clearly: `:focus-visible { outline: 3px solid gold; outline-offset: 3px }`. Focus moved by code after a mouse click may not match `:focus-visible`,
  so mark `:focus` too while a gamepad is in use.
- A press on a gamepad does not count as a tap for the browser: it unlocks neither sound nor fullscreen. Say "press a key or click for sound" if that is all the player has used.
- A gamepad is invisible to the page until one of its buttons is pressed. The mapping above holds for `mapping === "standard"`. The button on the right (1) is "back" here;
  on Nintendo pads the letters are swapped, so show the position or a picture, not "A" or "B".

## Step 4: when the game pauses

```js
// pause.js: opens the pause menu for every way of leaving. Coming back never starts the game by itself.
export function autoPause(menus, { id = "pause", playing = () => true } = {}) {
  const stop = () => { if (playing() && !menus.isOpen) menus.open(id); };
  document.addEventListener("visibilitychange", () => { if (document.hidden) stop(); }); addEventListener("blur", stop);
  document.addEventListener("pointerlockchange", () => { if (!document.pointerLockElement) stop(); });      // Esc is swallowed by the browser here
  document.addEventListener("fullscreenchange", () => { if (!document.fullscreenElement) stop(); });          // and here
  addEventListener("gamepaddisconnected", stop);
  addEventListener("keydown", (e) => { if ((e.code === "Escape" || e.code === "KeyP") && !e.repeat && !menus.isOpen && playing() && !e.target.matches?.("input,textarea")) { e.preventDefault(); stop(); } });
  return stop;
}
```

- The game loop asks `menus.isOpen`: no update, no timers. After a pause throw away the elapsed time, or everything jumps: `last = performance.now()`.
- `setTimeout` goes on during a pause. Count game time in the loop instead.
- For quick games count 3, 2, 1 after "Resume". One tap skips it.
- If Esc leaves fullscreen, that one press also pauses. Do not ask for fullscreen again without a button.
- A visible pause button, at least 44 px: phones have no Esc.
- Music: quieter, not off (`web-game-music`).

## Step 5: settings

One list describes them all. Each change is heard or seen **at once**, and saved without a "Save" button.

```js
// settings.js: defs = { music: { label: "Music", type: "range", value: 60 }, shake: { label: "Screen shake", type: "toggle", value: true }, speed: { label: "Speed", type: "choice", value: "normal", options: { slow: "Slow", normal: "Normal" } } }
export function createSettings(defs, { key = "settings", store, apply = () => {} } = {}) {
  try { store ??= globalThis.localStorage; } catch { /* in a sandboxed frame even looking at it throws */ }
  const valid = (d, v) => (d.type === "range" ? Number.isFinite(v) && v >= (d.min ?? 0) && v <= (d.max ?? 100) : d.type === "toggle" ? typeof v === "boolean" : Object.hasOwn(d.options, v));
  let saved = {}; try { saved = JSON.parse(store.getItem(key)) ?? {}; } catch { /* first visit, or storage is blocked */ }
  const now = {}, rows = {}; for (const [k, d] of Object.entries(defs)) now[k] = valid(d, saved[k]) ? saved[k] : d.value;                       // a setting that no longer exists or makes no sense is ignored
  function set(k, v) { if (!defs[k] || !valid(defs[k], v)) return false; now[k] = v; rows[k]?.(); apply(k, v); try { store.setItem(key, JSON.stringify(now)); } catch { /* plays on, only not saved */ } return true; }
  function draw(box) {
    const el = (tag, o = {}, ...kids) => { const e = Object.assign(document.createElement(tag), o); e.append(...kids); return e; };
    for (const [k, d] of Object.entries(defs)) {
      if (d.type === "range") { const out = el("output"), i = el("input", { type: "range", min: d.min ?? 0, max: d.max ?? 100, step: d.step ?? 10 }); i.addEventListener("input", () => set(k, Number(i.value))); rows[k] = () => { i.value = now[k]; out.textContent = now[k]; }; box.append(el("label", { className: "row" }, el("span", { textContent: d.label }), i, out)); }
      else { const b = el("button", { type: "button", className: "row" }), names = d.type === "toggle" ? { true: "On", false: "Off" } : d.options, list = d.type === "toggle" ? [true, false] : Object.keys(d.options), val = el("b"); b.append(el("span", { textContent: d.label }), val); b.addEventListener("click", () => set(k, list[(list.indexOf(now[k]) + 1) % list.length])); rows[k] = () => { val.textContent = names[now[k]]; }; box.append(b); }   // one button that steps through: works the same with every kind of input
      rows[k]();
    }
  }
  for (const k of Object.keys(defs)) apply(k, now[k]);
  return { get: (k) => now[k], set, draw, reset() { for (const [k, d] of Object.entries(defs)) set(k, d.value); } };
}
```

- Few settings: music, effects, screen shake, language. Whatever has a right answer for everybody is not a setting.
- Play a short sound when the effects slider moves.
- Keep settings apart from the save file: deleting progress must not reset the volume (`web-game-save`).

## Step 6: put together

```js
let state = "title", last = 0; const keys = new Set();
const menus = createMenus({ onChange: (open) => { keys.clear(); if (!open) last = performance.now(); }, actions: { play() { menus.closeAll(); reset(); state = "play"; }, title: toTitle, quit: toTitle } });
function toTitle() { menus.closeAll(); state = "title"; menus.open("title"); }                 // also once at the start
function gameOver() { state = "over"; document.querySelector("#result").textContent = `Score ${score}`; menus.open("over"); }
const stop = autoPause(menus, { playing: () => state === "play" }), nav = createNav(menus, { onStart: () => (menus.isOpen ? menus.back() || document.activeElement?.click() : stop()) });     // Start on the title screen plays
addEventListener("keydown", (e) => { if (!menus.isOpen) keys.add(e.code); }); addEventListener("keyup", (e) => keys.delete(e.code));
function frame(t) { nav.poll(); if (!menus.isOpen) { update(Math.min(0.05, (t - last) / 1000), keys, menus.pad(navigator.getGamepads()[0])); last = t; } draw(); requestAnimationFrame(frame); }
```

```css
dialog { max-width: min(92vw, 420px); max-height: 92dvh; overflow: auto; overscroll-behavior: contain; border: 0; border-radius: 16px; padding: 20px; }
dialog::backdrop { background: #000a; }
dialog button, dialog .row { display: flex; justify-content: space-between; align-items: center; gap: 12px; width: 100%; min-height: 48px; margin: 8px 0; font: inherit; }
dialog [hidden] { display: none !important; }      /* without this line display: flex wins, and a hidden button stays visible and can be pressed */
```

A button that makes no sense now gets `hidden`: "Continue" without a saved game, "Delete save" after deleting. Put `autofocus` on "Continue": if it is hidden, the focus starts on the next one.

Set `display` on `dialog[open]` only: `dialog { display: flex }` makes a closed dialog visible.

## Verification

1. **Without a mouse:** open the page, play, pause, change a setting, quit and play again. Once with the keyboard only, once with a gamepad only.
2. **Back:** from the deepest screen press Esc again and again. One step each time, focus returns to the button you came from, and the last press resumes the game.
3. **No leaks:** close the menu with Enter, Space, Esc and the gamepad while the same button means "jump" in the game. No jump, also when it is held.
4. **Dying while hammering:** lose while pressing jump as fast as you can, and once with Enter held down. The result stays on screen, Esc there leads to the title.
5. **Nothing moves** behind the menu: note score, time and positions, wait 10 seconds, compare. No jump in time afterwards.
6. **Leaving:** other tab, other window, Esc in fullscreen, Esc with pointer lock, gamepad unplugged. Paused every time, and never resumed by itself.
7. **Settings:** each has an effect at once and after a reload. Nonsense in the storage gives the normal values.
8. **Embedded:** run the game in `<iframe sandbox="allow-scripts">`. Menus work, settings may be forgotten, no error.
9. **Small:** 360 x 640 and 640 x 360. Everything in reach, by scrolling if need be, buttons at least 44 px high.
10. **Hidden buttons:** without a saved game "Continue" is not on the screen and cannot be reached with arrow keys. After "Delete save" the focus is on a button that is still there.

## Output format

```markdown
# Menus: <game>
| Screen | Opened from | Back goes to | First choice |
|---|---|---|---|
Settings: <name, default, saved yes/no>
Input tried: mouse / touch / keyboard / gamepad (<real or simulated>)
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- The game runs in a frame: `confirm()` may do nothing there, and keys reach the game only after a click or tap into it. The start button takes care of that.
- Do not add your own login, leaderboard or full page of links to the title screen. The page around the game has them.
