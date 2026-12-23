---
name: web-game-performance
description: Finds and fixes frame drops, stutter and slow phones in browser games by measuring first, with concrete advice for plain Canvas 2D and short notes for Phaser, PixiJS and three.js. Includes a drop-in frame probe (frame-time percentiles, script time, draw calls, shadows, text, gradients), a table that maps symptoms to causes, and tested fixes such as baked sprites, a static background layer, a spatial grid, recycling and an automatic quality step-down. Use on "it lags", "slow on my phone" or "gets slower over time". Not for native engines (`performance-optimization`), not for file size (`asset-audit`).
---

# Web game performance

Guessing at performance wastes days: the code that looks slow is rarely the code that is
slow. This skill measures one repeatable scene, names the bottleneck, changes **one**
thing, and measures the same scene again. A change that does not move the number is undone.

## When to use

- Low or uneven frame rate, input lag, heat, or a game that slows down the longer it runs.
- Before release, to check the busiest scene on a phone-class device.

**Not this skill:** long first load (size and formats: `asset-audit`); a game whose *speed*
changes with the monitor (the loop needs a fixed timestep: `web-game-starter`).

## Targets

| Measure | Good | Act |
|---|---|---|
| Median frame at 60 Hz | 16.7 ms | above 17.5 ms |
| 95th percentile frame | under 20 ms | above 25 ms (visible stutter) |
| Script time per frame, desktop | under 4 ms | above 8 ms: a cheap phone is often 4 times slower |
| Frames over 50 ms | none in play | any that repeat |
| Memory after 5 minutes and a restart | back near the start | grows after every restart |

## Workflow

1. **Fix a scene.** The busiest real moment, reached the same way each time: a debug start
   such as `?bench=1` with a seeded random and a set number of enemies. No menus.
2. **Run the probe** (below) for 5 s, three times, and take the median result. Record
   browser, device, canvas size and CPU throttle.
3. **Classify** with the table. Name one bottleneck, with its number.
4. **Apply one fix.** Compare a screenshot too: the picture must not change unless agreed.
5. **Measure again,** same scene, same settings. Keep the change only if it clearly helps.
6. Repeat until the targets are met, then stop. Remove the probe and the bench start.

## The probe

Load it **before** the game's scripts, in a test page or through browser automation; never ship it.

```js
// probe.js: await perfProbe.run(5000)            → timing
//           await perfProbe.run(5000, true)      → timing + draw counts (counting slows drawing; do not compare its times)
(() => {
  const raf = window.requestAnimationFrame.bind(window), P = CanvasRenderingContext2D.prototype;
  let on = false, counts = null, script = 0, frames = [], scripts = [], lastT = 0, chains = 0, maxChains = 0;
  window.requestAnimationFrame = (cb) => raf((t) => {
    if (on && t !== lastT) { if (lastT) { frames.push(t - lastT); scripts.push(script); } lastT = t; script = 0; chains = 0; }
    if (on) maxChains = Math.max(maxChains, ++chains);
    const a = performance.now(); try { cb(t); } finally { script += performance.now() - a; }
  });
  for (const m of ["drawImage", "fillRect", "fill", "stroke", "fillText", "strokeText", "getImageData", "putImageData",
    "createLinearGradient", "createRadialGradient", "save", "clip"]) {
    const orig = P[m];
    P[m] = function (...a) {
      if (counts && lastT) { counts[m] = (counts[m] || 0) + 1;
        if (this.shadowBlur > 0 && /^(draw|fill|stroke)/.test(m)) counts.withShadow = (counts.withShadow || 0) + 1;
        if (this.filter && this.filter !== "none" && /^(draw|fill|stroke)/.test(m)) counts.withFilter = (counts.withFilter || 0) + 1; }
      return orig.apply(this, a);
    };
  }
  const at = (list, q) => { const s = [...list].sort((x, y) => x - y); return +(s[Math.floor((s.length - 1) * q)] ?? 0).toFixed(2); };
  window.perfProbe = { async run(ms = 5000, countDraws = false) {
    frames = []; scripts = []; lastT = 0; script = 0; maxChains = 0; counts = countDraws ? {} : null; on = true;
    await new Promise((r) => setTimeout(r, ms)); on = false;
    const n = frames.length || 1, perFrame = {};
    for (const k in counts || {}) perFrame[k] = Math.round(counts[k] / (frames.length + 1));
    counts = null;
    return { fps: +(1000 * n / frames.reduce((a, b) => a + b, 0)).toFixed(1), frameP50: at(frames, 0.5), frameP95: at(frames, 0.95),
      worst: at(frames, 1), over50ms: frames.filter((f) => f > 50).length, scriptP50: at(scripts, 0.5), scriptP95: at(scripts, 0.95),
      rafCallbacksPerFrame: maxChains, heapMB: performance.memory ? +(performance.memory.usedJSHeapSize / 1e6).toFixed(1) : null,
      canvases: [...document.querySelectorAll("canvas")].map((c) => `${c.width}x${c.height}`), perFrame };
  } };
})();
```

**A slower phone without a phone:** Chrome DevTools → Performance → CPU → 4x slowdown (or
`Emulation.setCPUThrottlingRate` through automation). It slows script only, not the graphics
chip. A headless browser usually has no graphics chip: its numbers are good for before and
after, not for promising a frame rate. Only a real phone settles that; ask the user.

## Classify

| What the probe shows | Bottleneck | Go to |
|---|---|---|
| `scriptP50` is most of the frame | Game logic, or too many draw calls being issued | Compare counts, then fixes 1, 3, 4 |
| Script is small, frame is long | Pixels: canvas too large, shadows, filters, big transparent layers | Fixes 1, 2, 5 |
| `withShadow`, `withFilter` or gradients above about 20 per frame | Costly effects drawn live | Fix 1 |
| Median 16.7 but p95 near 33 and `fps` under 57 | Work sits right at the limit, so every few frames is missed | Judge by script time, not the median |
| Median fine, `worst` or `over50ms` bad, sawtooth memory | Garbage collection, or loading and decoding during play | Fix 4 |
| `getImageData` above 0 per frame | Reading pixels back stalls drawing | Keep collision data in arrays, read once at load |
| `rafCallbacksPerFrame` above 1, rising after each restart | The old loop still runs | Stop it on restart; not a tuning problem |
| Slower every minute | Lists that only grow | Log `length` of every list each 10 s |

Example, from this skill's own test scene (1,500 glowing enemies, 3,000 bullets, headless
Chrome on a Mac, 4x CPU slowdown): start 48.7 fps with 18.3 ms script; baked sprites 15.9 ms;
plus a grid 3.4 ms and a steady 60 fps. The glow looked guilty; the collision loop was.

If script time is high and the cause is not obvious, record a profile and read "Bottom-up"
sorted by self time. Do not optimise a function that is under 5% of the frame.

## Fix 1: bake what does not change

Shadows, glows, gradients, blur and complex paths cost the same every frame for the same
picture. Draw once to a small canvas, then `drawImage` it.

```js
// bake.js: draw(ctx) uses world units with 0,0 at the centre; pad leaves room for glow.
export function bake(w, h, draw, { scale = Math.min(window.devicePixelRatio || 1, 2), pad = 0 } = {}) {
  const c = document.createElement("canvas"), W = w + pad * 2, H = h + pad * 2;
  c.width = Math.ceil(W * scale); c.height = Math.ceil(H * scale);
  const g = c.getContext("2d");
  g.setTransform(scale, 0, 0, scale, (W / 2) * scale, (H / 2) * scale);
  draw(g, scale);                       // shadowBlur ignores transforms: multiply it by scale
  const dw = c.width / scale, dh = c.height / scale;
  return { canvas: c, draw(ctx, x, y) { ctx.drawImage(c, x - W / 2, y - H / 2, dw, dh); } };
}
```

- `scale` must match the canvas's real pixels per world unit, or sprites look soft. Bake again on resize.
- Few variants (8 colours, 16 angles): one baked picture each. Endless variants: do not bake.
- Text: bake a label and redo it only when the string changes. Never `fillText` a stroked
  or shadowed score 60 times a second.
- Do not bake one picture per enemy: memory is width × height × 4 bytes each.

## Fix 2: do not redraw the background

Draw static scenery once, on its own canvas under the game canvas, and clear only the game
canvas. For a scrolling world, bake the background in screen-size tiles and draw the two
to four that are visible. Skip anything outside the view before drawing it.

## Fix 3: stop comparing everything with everything

500 bullets against 200 enemies is 100,000 checks per step. A grid checks only neighbours.

```js
// grid.js: rebuild every step (cheap), then ask for what is near.
export function createGrid(cell) {               // cell ≈ the diameter of a typical large object
  let map = new Map();
  const k = (cx, cy) => (cx + 32768) * 65536 + (cy + 32768);
  return {
    clear() { for (const list of map.values()) list.length = 0; if (map.size > 4096) map = new Map(); },
    add(o) { const key = k(Math.floor(o.x / cell), Math.floor(o.y / cell)); const l = map.get(key); if (l) l.push(o); else map.set(key, [o]); },
    near(x, y, reach, visit) {                   // reach = own radius + the largest radius in the grid
      const x1 = Math.floor((x + reach) / cell), y1 = Math.floor((y + reach) / cell);
      for (let cx = Math.floor((x - reach) / cell); cx <= x1; cx++)
        for (let cy = Math.floor((y - reach) / cell); cy <= y1; cy++) {
          const l = map.get(k(cx, cy));
          if (l) for (let i = 0; i < l.length; i++) if (visit(l[i]) === true) return;   // true = stop
        }
    },
  };
}
```

Objects are stored by centre, so `near` finds each once; still test the exact distance in
`visit`. Compare squared distances. Below about 50 × 50 objects, plain loops are fine.

## Fix 4: recycle, and keep lists short

Bullets, particles and damage numbers made and dropped by the hundred cause collection pauses.

```js
// pool.js: live items are items[0..count-1]; order is not kept.
export function createPool(make) {
  const items = [];
  return {
    items, count: 0,
    spawn() { if (this.count === items.length) items.push(make()); return items[this.count++]; },  // reset EVERY field
    // update returns false when the item is finished
    update(fn) { for (let i = 0; i < this.count;) {
      if (fn(items[i]) === false) { const last = --this.count, t = items[i]; items[i] = items[last]; items[last] = t; } else i++; } },
    clear() { this.count = 0; },
  };
}
```

- Never keep a reference to a pooled item after it dies: it becomes something else.
- `list.splice(i, 1)` inside a loop is slow for long lists and skips the next item.
- Cap particles (for example 200) and drop new ones past the cap.
- In code that runs per object per frame, avoid `map`, `filter`, spread and new `{x, y}`.
- Load and decode images and sounds before play; the first `drawImage` of a large picture can hitch.

## Fix 5: fewer pixels, and step down on slow devices

A 3x phone draws 9 pixels for each CSS pixel. Cap at 2, and let slow devices go lower.

```js
// quality.js: call tick(frameMs) once per rendered frame. Steps down only, so it never flickers between levels.
export function createQuality(levels, apply, { slowMs = 20, windowMs = 2000 } = {}) {
  let level = 0, sum = 0, n = 0;
  apply(levels[0]);
  return {
    get level() { return level; },
    tick(ms) {
      if (ms > 250) { sum = n = 0; return; }              // tab switch or loading, not slowness
      sum += ms; n++;
      if (sum < windowMs) return;
      if (sum / n > slowMs && level < levels.length - 1) apply(levels[++level]);
      sum = n = 0;
    },
  };
}
// createQuality([{ dpr: 2, particles: 200, glow: true }, { dpr: 1.5, particles: 100, glow: false }, { dpr: 1, particles: 40, glow: false }],
//   (q) => { settings = q; resizeCanvas(Math.min(devicePixelRatio, q.dpr)); });
```

Start it when play begins, not during loading. Keep gameplay the same at every level:
fewer sparks is fine, fewer enemies is not. Offer the same levels in the settings menu. A
browser in battery saver may cap at 30 fps; stepping down then does no harm, but does not help.

**CSS:** a large `filter`, `backdrop-filter`, `box-shadow` or `mix-blend-mode` over or under the
canvas is recomposed every frame. In HTML HUDs write `textContent` only when the value
changes, and move elements with `transform`, not `left` and `top`.

## Engine notes

- **Phaser:** `Arcade.Group` with `maxSize` for pooling; one texture atlas; `BitmapText` for
  changing numbers; `setText` only on change; avoid many `Graphics` objects redrawn each frame.
- **PixiJS:** share a base texture so sprites batch; `ParticleContainer` for thousands;
  filters and masks break batches; `BitmapText` for scores.
- **three.js:** read `renderer.info.render.calls` and `.triangles`; `InstancedMesh` for
  repeated objects; `setPixelRatio(Math.min(devicePixelRatio, 2))`; call `dispose()` on
  geometry, material and texture, or `renderer.info.memory` grows with each level.

## Verification

1. Same scene, same settings, three runs before and three after. Report medians.
2. Screenshot before and after at the same frame; look for soft sprites, cut-off glows and wrong layering.
3. If collision changed: same seed and inputs, same hits and score.
4. Restart five times: `rafCallbacksPerFrame` and memory return to where they were.
5. Play one full run. Zero console errors.

**Failure:** a claim without before and after numbers; numbers from different scenes;
"60 fps on phones" when no phone was used. Write NOT CHECKED instead.

## Output format

```markdown
# Performance: <game name>
Scene: <how to reach it, object counts> | Browser, device, throttle: <...> | Canvas: <W×H>
Bottleneck: <one sentence with the number that proves it>

| Change | Frame p50 / p95 | Script p50 / p95 | Kept? |
|---|---|---|---|
| Baseline | | | - |

Picture unchanged: yes / <what differs> | Gameplay unchanged: yes / NOT CHECKED
Real phone: <model, result> or NOT CHECKED
Left for later: <item, expected gain>
```

## Publishing on AI Game5

- Test the busiest scene at 1920×1080 (fullscreen is where pixel cost is highest) and 340×600.
- Remove the probe, the FPS counter and the `?bench` start before uploading.
