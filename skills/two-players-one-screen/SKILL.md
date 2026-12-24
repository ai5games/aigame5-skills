---
name: two-players-one-screen
description: Adds local play for two people on one device to a browser game, with no server. Covers sharing one keyboard, two gamepads, two people on one phone or tablet, taking turns with a pass-the-device screen that hides secret cards, a join screen, one shared camera or a split screen, ties, rounds and rematches, and a mirror test that proves neither side has an advantage in the code. Use for "add a 2-player mode", "local multiplayer", "hot seat", "player 1 always wins ties" or "keys stop working when we both press". Not for online play and not for a computer opponent (`computer-opponent`).
---

# Two players, one screen

A second player on the same device needs no server, no accounts and no waiting for strangers.
The work is not in drawing a second character. It is in input that two people can use at the
same time, and in code that does not secretly favour whoever is updated first.

## When to use

- A game that is over in 1 to 5 minutes and is fun to lose: duels, sports, races, board games.
- A solo game where a second person could help (co-op) or take turns for the best score.

**Not a good fit:** long story games, games that need a mouse for both, or a solo game that is not
fun yet. A second player does not repair it.

## Pick the form

| Form | Good for | Device |
|---|---|---|
| **Turns** (hot seat) | Board, card, aiming and score games | Everything, phones too. Cheapest to build |
| **Same time, shared view** | Arena, sports, co-op in one room | Keyboard, gamepads, tablet |
| **Same time, split view** | Races, games where players part ways | Wide screens. Everything is drawn twice |

Pick turns when it fits the game. Ask which devices matter before building the other two.

## Step 1: every player becomes one small intent

The game never asks for a key. Each step it gets `{ x, y, a, b }` per player, from any device.

```js
// players.js: x and y from -1 to 1 (y down), a and b are true while held, aHit and bHit for one step.
export const KEYS = [   // positions on the keyboard (event.code), so they also work on AZERTY
  { left: "KeyA", right: "KeyD", up: "KeyW", down: "KeyS", a: "KeyF", b: "KeyG" },
  { left: "ArrowLeft", right: "ArrowRight", up: "ArrowUp", down: "ArrowDown", a: "Slash", b: "Period" },
];
const none = () => ({ x: 0, y: 0, a: false, b: false });
export function createPlayers({ keys = KEYS, slots = ["keys0", "keys1"], deadzone = 0.25, onLost = () => {} } = {}) {
  const held = new Set(), tapped = new Set(), used = new Set(keys.flatMap((k) => Object.values(k)));
  const before = slots.map(none), touch = slots.map(() => ({ ...none(), tap: false })), lastA = new Map(); let ready = false;
  const down = (e) => {
    if (e.ctrlKey || e.metaKey || e.altKey || !used.has(e.code) || e.target.closest?.("input, textarea, select")) return;
    e.preventDefault(); if (!e.repeat) { held.add(e.code); tapped.add(e.code); }      // arrows must not scroll the page
  };
  const up = (e) => held.delete(e.code);
  const blur = () => { held.clear(); tapped.clear(); touch.forEach((t) => Object.assign(t, none(), { tap: false })); };   // no keyup arrives after a tab change
  const lost = (e) => { const i = slots.indexOf("pad" + e.gamepad.index); if (i >= 0) onLost(i); };
  addEventListener("keydown", down); addEventListener("keyup", up); addEventListener("blur", blur); addEventListener("gamepaddisconnected", lost);
  const pads = () => { try { return [...(navigator.getGamepads?.() ?? [])].filter(Boolean); } catch { return []; } };   // throws where an iframe forbids it
  function from(source, list) {
    const n = Number(source.at(-1));
    if (source.startsWith("touch")) { const t = touch[n]; return { x: t.x, y: t.y, a: t.a || t.tap, b: t.b }; }
    if (source.startsWith("keys")) { const k = keys[n], on = (name) => held.has(k[name]) || tapped.has(k[name]);
      return { x: on("right") - on("left"), y: on("down") - on("up"), a: on("a"), b: on("b") }; }
    const g = list.find((p) => p.index === n); if (!g) return none();
    const press = (i) => Boolean(g.buttons[i]?.pressed), [gx = 0, gy = 0] = g.axes, far = Math.hypot(gx, gy);
    const f = far > deadzone ? (Math.min(1, far) - deadzone) / (1 - deadzone) / far : 0;
    return { x: gx * f + press(15) - press(14), y: gy * f + press(13) - press(12), a: press(0), b: press(1) };
  }
  return {
    slots, touch,
    read() {                                    // call exactly once per game step
      const list = pads(), out = slots.map((source, i) => {
        const p = source ? from(source, list) : none(), far = Math.hypot(p.x, p.y); if (far > 1) { p.x /= far; p.y /= far; }   // diagonals are not faster
        p.aHit = p.a && !before[i].a; p.bHit = p.b && !before[i].b; before[i] = p; return p; });
      tapped.clear(); touch.forEach((t) => { t.tap = false; }); return out;
    },
    startJoin() { slots.fill(null); lastA.clear(); ready = false; },
    join() {                                    // on the join screen, instead of read(): whoever presses a takes the next place
      const list = pads(), all = [...keys.map((_, i) => "keys" + i), ...list.map((p) => "pad" + p.index)];
      for (const source of all) { const a = from(source, list).a, free = slots.indexOf(null);
        if (ready && a && !lastA.get(source) && free >= 0 && !slots.includes(source)) { slots[free] = source; before[free] = { ...none(), a: true }; }
        lastA.set(source, a); }
      ready = true; tapped.clear(); return slots.every(Boolean);
    },
    destroy() { removeEventListener("keydown", down); removeEventListener("keyup", up); removeEventListener("blur", blur); removeEventListener("gamepaddisconnected", lost); },
  };
}
```

**One keyboard is not two keyboards.** Many keyboards lose a key when three or more are held,
and which ones differs per model. Code cannot detect or repair that. So:

- Use as few keys as possible: 4 directions and 1 button each is a good limit, 1 button each is best.
- Hold to act costs a finger and a key the whole time. Prefer taps, or act automatically.
- Not Shift (five taps open a dialog on Windows), not Ctrl or Alt (browser shortcuts), not Escape (leaves fullscreen).
- Show both players' keys on the start screen, each on their own side, and let them move before the round starts.

**Gamepads** appear only after a button is pressed, so say "press A to join". The join screen
settles who is who; never tie player 1 to gamepad 0. When one disconnects, pause and name the
player. In an iframe the page around it must allow `gamepad`.

## Step 2: two people on one touch screen

```js
// touch-split.js: each half belongs to one player. First finger = move, second finger or a short tap = a.
export function splitTouch(el, players, { facing = true, ownView = false, reach = 60, tapMs = 200 } = {}) {
  const fingers = new Map(), sticks = [null, null], buttons = [0, 0];
  const at = (e) => { const r = el.getBoundingClientRect(); return { x: e.clientX - r.left, y: e.clientY - r.top, w: r.width, h: r.height }; };
  const side = (p) => (facing ? (p.y > p.h / 2 ? 0 : 1) : p.x < p.w / 2 ? 0 : 1);       // player 1 sits at the bottom, or on the left
  const button = (i, n) => { buttons[i] += n; players.touch[i].a = buttons[i] > 0; };
  const down = (e) => { e.preventDefault(); const p = at(e), i = side(p), move = sticks[i] === null;
    fingers.set(e.pointerId, { i, move, x: p.x, y: p.y, t: e.timeStamp, far: 0 }); el.setPointerCapture?.(e.pointerId);
    if (move) sticks[i] = e.pointerId; else button(i, 1); };
  const drag = (e) => { const f = fingers.get(e.pointerId); if (!f?.move) return; const p = at(e), flip = ownView && facing && f.i === 1 ? -1 : 1;
    const dx = p.x - f.x, dy = p.y - f.y, far = Math.hypot(dx, dy), k = flip / Math.max(reach, far); f.far = Math.max(f.far, far);
    players.touch[f.i].x = dx * k; players.touch[f.i].y = dy * k; };                    // the finger keeps its owner, also across the middle
  const up = (e) => { const f = fingers.get(e.pointerId); if (!f) return; fingers.delete(e.pointerId);
    if (!f.move) return button(f.i, -1);
    sticks[f.i] = null; players.touch[f.i].x = players.touch[f.i].y = 0;
    if (e.type === "pointerup" && f.far < 10 && e.timeStamp - f.t < tapMs) players.touch[f.i].tap = true; };          // stays until the next read()
  el.style.touchAction = "none"; el.addEventListener("pointerdown", down); el.addEventListener("pointermove", drag);
  el.addEventListener("pointerup", up); el.addEventListener("pointercancel", up);
}
```

Start with `createPlayers({ slots: ["touch0", "touch1"] })`.

- **Facing each other** (phone or tablet flat on the table): turn the far player's score, buttons and
  messages by 180 degrees. In a shared arena the controls stay as they are, because the character follows
  the finger. Set `ownView` only when the far half shows its own upside-down picture.
- Show the result twice, once for each side. Keep pause in the middle, held for half a second.
- On a phone, one thumb each is the limit. More than that needs a tablet.

## Step 3: nobody goes first

The usual bug: player 1 moves, hits and wins before player 2 has moved in the same step. Split the step:

1. Read both intents. 2. Move both from the **old** state. 3. Find all hits. 4. Apply them all. 5. Then decide the winner; both down is a draw.

```js
// duel.js: a tiny complete example. Push the other one off the platform.
export const duel = {
  create: () => ({ p: [{ x: 300, v: 0, cool: 0 }, { x: 500, v: 0, cool: 0 }], winner: null }),
  step(s, inputs) {                                   // returns a new state
    if (s.winner !== null) return s;
    const p = s.p.map((o, i) => { const v = o.v * 0.9 + inputs[i].x * 0.8; return { x: o.x + v, v, cool: Math.max(0, o.cool - 1) }; });
    const push = [0, 0];
    s.p.forEach((_, i) => { const me = p[i], you = p[1 - i];                            // collect first
      if (inputs[i].aHit && !me.cool) { me.cool = 30; if (Math.abs(you.x - me.x) < 60) push[1 - i] += 14 * Math.sign(you.x - me.x || (i ? -1 : 1)); } });
    p.forEach((o, i) => { o.v += push[i]; });                                           // then apply
    const gap = 40 - Math.abs(p[1].x - p[0].x);
    if (gap > 0) { const d = Math.sign(p[1].x - p[0].x || 1) * gap / 2; p[0].x -= d; p[1].x += d; }   // both give way equally
    const out = p.map((o) => o.x < 100 || o.x > 700);
    return { p, winner: out[0] && out[1] ? "draw" : out[0] ? 1 : out[1] ? 0 : null };
  },
  mirror: (s) => ({ p: [s.p[1], s.p[0]].map((o) => ({ ...o, x: 800 - o.x, v: -o.v })), winner: typeof s.winner === "number" ? 1 - s.winner : s.winner }),
  mirrorInput: (i) => ({ ...i, x: -i.x }),
};
```

**The mirror test** proves it: swap the players and flip the arena, and the game must play out as an exact mirror image.

```js
// mirror-test.js: run in Node. game = { create, step, mirror, mirrorInput }
const near = (a, b) => (typeof a === "number" && typeof b === "number" ? Math.abs(a - b) < 1e-6 || Object.is(a, b)
  : a && b && typeof a === "object" && typeof b === "object" ? Object.keys(a).length === Object.keys(b).length && Object.keys(a).every((k) => near(a[k], b[k])) : a === b);
export function mirrorTest(game, { runs = 200, steps = 1200, rng = Math.random } = {}) {
  const wins = [0, 0], held = [{}, {}]; let draws = 0, open = 0;
  const intent = (i) => { const o = held[i]; if (!o.left--) { o.left = Math.floor(rng() * 20); o.x = Math.floor(rng() * 3) - 1; o.y = Math.floor(rng() * 3) - 1; }
    const aHit = rng() < 0.1, bHit = rng() < 0.1; return { x: o.x, y: o.y, a: aHit, b: bHit, aHit, bHit }; };
  for (let run = 0; run < runs; run++) {
    let s = game.create(), m = game.mirror(s); held.forEach((o) => { o.left = 0; });
    if (!near(m, game.create())) return { fair: false, run, step: 0, why: "the start is not symmetrical" };
    for (let i = 0; i < steps && s.winner === null; i++) {
      const a = intent(0), b = intent(1), was = s;
      s = game.step(s, [a, b]); m = game.step(m, [game.mirrorInput(b), game.mirrorInput(a)]);
      if (!near(game.mirror(s), m)) return { fair: false, run, step: i + 1, why: "same moves, other result", was, inputs: [a, b] };
    }
    if (s.winner === 0 || s.winner === 1) wins[s.winner]++; else if (s.winner === null) open++; else draws++;
  }
  return { fair: true, runs, wins, draws, open };
}
```

Luck in the rules must be mirrored too: draw it once per step for both, not first for one and then for the other.
Arenas that are different on purpose cannot pass; swap sides every round instead and count wins per side.

## Step 4: what both can see

```js
// views.js: sizes in screen pixels, positions in world units
export function sharedView(points, { w, h, margin = 120, minZoom = 0.5, maxZoom = 1 }) {
  const xs = points.map((p) => p.x), ys = points.map((p) => p.y), x0 = Math.min(...xs), x1 = Math.max(...xs), y0 = Math.min(...ys), y1 = Math.max(...ys);
  const fit = Math.min(w / (x1 - x0 + margin * 2), h / (y1 - y0 + margin * 2));
  return { x: (x0 + x1) / 2, y: (y0 + y1) / 2, zoom: Math.min(maxZoom, Math.max(minZoom, fit)), tooFar: fit < minZoom };
}
export const splitRects = (w, h) => (w >= h ? [{ x: 0, y: 0, w: w / 2, h }, { x: w / 2, y: 0, w: w / 2, h }] : [{ x: 0, y: h / 2, w, h: h / 2 }, { x: 0, y: 0, w, h: h / 2 }]);
export function drawView(ctx, rect, cam, draw, { turned = false } = {}) {               // turned: for a player sitting opposite
  ctx.save(); ctx.beginPath(); ctx.rect(rect.x, rect.y, rect.w, rect.h); ctx.clip();
  ctx.translate(rect.x + rect.w / 2, rect.y + rect.h / 2); if (turned) ctx.rotate(Math.PI);
  ctx.scale(cam.zoom, cam.zoom); ctx.translate(-cam.x, -cam.y); draw(ctx); ctx.restore();
}
```

- Smooth `x`, `y` and `zoom` towards the new values. When `tooFar`, stop the leader at the edge or bring the other one along; do not zoom out until nobody can be seen.
- Each player needs a colour **and** a shape or a letter, also in the score and on the winner screen.
- Two sounds for two players: a different pitch each tells them who was hit.

## Step 5: turns and secrets

```js
// pass-screen.js: covers the game until the next player says they are ready.
export function passTo(name, { ready = "Ready", text = "Pass the device to", guardMs = 400 } = {}) {
  return new Promise((done) => {
    const box = document.createElement("div"), title = document.createElement("p"), go = document.createElement("button");
    box.setAttribute("role", "dialog"); box.setAttribute("aria-modal", "true"); box.setAttribute("aria-label", `${text} ${name}`);
    box.style.cssText = "position:fixed;inset:0;z-index:9999;display:grid;place-content:center;gap:24px;text-align:center;background:#111;color:#fff;font:24px system-ui";
    go.style.cssText = "font:inherit;padding:16px 32px;min-height:48px"; title.textContent = `${text} ${name}`; go.textContent = ready; go.disabled = true;
    box.append(title, go); document.body.append(box);
    setTimeout(() => { go.disabled = false; go.focus(); }, guardMs);      // the tap that ended the turn must not open the next one
    go.onclick = () => { box.remove(); done(); };
  });
}
```

Order matters: set the viewer to nobody, draw, `await passTo(name)`, then set the viewer to the
next player and draw. If the hand is still on the canvas behind the cover, one frame is enough to
see it. Skip the screen when nothing is secret: it is only in the way in an open board game.

## Step 6: rounds

```js
// match.js: result is 0, 1 or "draw"
export function createMatch({ bestOf = 3, swap = true, maxDraws = 2 } = {}) {
  const need = Math.floor(bestOf / 2) + 1; let wins, round, draws, last = null;
  const api = {
    get wins() { return [...wins]; }, get round() { return round; },
    get left() { return swap && round % 2 ? 1 : 0; },                                   // who starts on the left, or moves first
    get winner() { return wins[0] >= need ? 0 : wins[1] >= need ? 1 : draws > maxDraws ? "draw" : null; },
    add(result) { if (api.winner !== null) return; round++; last = result; if (result === "draw") draws++; else { wins[result]++; draws = 0; } },
    rematch() { const first = last === 0 || last === 1 ? last : 0; wins = [0, 0]; draws = 0; round = first === 0 ? 1 : 0; },   // the loser starts on the left
  };
  wins = [0, 0]; draws = 0; round = 0; return api;
}
```

- From the end of a round to playing again: under 3 seconds, one button, and either player may press it.
  Ignore input for the first half second, because both are still hammering their keys.
- Different skill: offer a visible handicap (more health, a head start) that they choose. Never help one secretly.

## Verification

1. **Mirror test:** `fair: true` over 200 runs, with wins on both sides and few `open` games.
2. **Break it on purpose:** apply the first player's push before the second player's check. The test must fail. If not, it does not reach that rule.
3. **Both at once:** both hold a direction and tap attack: both move, both attack. Release one: the other goes on.
4. **Keyboard:** on a real one, hold both diagonals and press both buttons. Name the keyboard you tried.
5. **Focus:** hold a key, change the tab, come back. Nobody is still walking.
6. **Touch:** two fingers in each half; drag one across the middle. It still moves its owner.
7. **Gamepad:** join, unplug, plug in. Without one, say NOT CHECKED.
8. **Secrets:** a screenshot while the pass screen is up shows no cards.
9. Two real people play one match. Watch whether they know who they are in the first three seconds.

## Output format

```markdown
# Local two-player: <game name>
Form: turns / shared view / split view | Devices: keyboard / gamepad / touch
| Player | Keys | Gamepad | Touch |
|---|---|---|---|
Mirror test: <runs> runs, fair yes / no | Wins <n> : <n>, draws <n>
Tried by two people: yes / no | Keyboard: <model>
Not checked: <item, reason>
```

## Publishing on AI Game5

- Say in the description that two people can play on one device, and on which devices.
- The site's player allows `gamepad`. Focus the game on the first click so that the keys arrive.
- Do not send local two-player results to a solo leaderboard: one person can play both sides.
