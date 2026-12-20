---
name: free-game-assets
description: Get usable art and sound for a web game with no API keys and no money: code-drawn sprites (canvas shapes, pixel arrays, SVG), procedural backgrounds and tiles, small palettes, simple particles, Web Audio sound effects (jump, coin, hit, explosion, power-up) and tiny music loops, locally bundled fonts, and free asset packs used correctly (CC0 vs CC-BY vs CC-BY-SA, OFL fonts, a CREDITS file, no hotlinking). Use when a game has placeholder art, no sound, or no budget. Not for paid AI generation, not for asset auditing (`asset-audit`).
---

# Free game assets

A small game looks finished with a consistent style: one palette, one pixel size or line
width, and sounds that match. This skill makes assets from code first, uses free packs
second, and records every licence. No API key, account or money. Use it for grey boxes,
missing sound, or assets of unknown licence. **Not this skill:** paid image, voice or music
generation; measuring and shrinking existing files (`asset-audit`).

## Ask first

Art direction is the author's call. Ask before drawing anything:

1. **Style and size:** pixel art (8, 16 or 32 px sprites), flat vector, neon outlines?
2. **Palette:** one from the table below, a named palette, or their own colours.
3. **Sound:** retro chip, soft, or punchy? Music now, later, or never?
4. **Packs:** may you suggest free packs? Each download needs their OK.
5. With no opinion, propose one default ("16×16 pixel art, PICO-8, chip sounds") and wait.

## Palettes

Fewer colours look more intentional: 4 for a tiny game, 8–16 for most games.

| Palette | Colours (hex) |
|---|---|
| 4-tone green (handheld look) | `#0f380f #306230 #8bac0f #9bbc0f` |
| PICO-8 (16) | `#000000 #1d2b53 #7e2553 #008751 #ab5236 #5f574f #c2c3c7 #fff1e8 #ff004d #ffa300 #ffec27 #00e436 #29adff #83769c #ff77a8 #ffccaa` |
| Okabe-Ito (colour-blind safe) | `#000000 #e69f00 #56b4e9 #009e73 #f0e442 #0072b2 #d55e00 #cc79a7` |

Keep colours in one `PAL` object. Player, enemies and pickups differ in **lightness**, not
only hue; backgrounds are darker and duller than anything the player must notice.

## Pixel sprites from text

One character per pixel; `.` (or any key not in the palette) is transparent.

```js
export const PAL = { k: "#000000", w: "#fff1e8", y: "#ffec27", b: "#29adff" };
export const HERO = ["..kkkk..", ".kyyyyk.", "kywkkwyk", "kyyyyyyk",
                     ".kbbbbk.", "kbbbbbbk", ".kk..kk."];      // 8×7, one string per row
export function makeSprite(rows, pal, scale = 1, flip = false) {
  const h = rows.length, w = rows[0].length, c = document.createElement("canvas");
  c.width = w * scale; c.height = h * scale;
  const g = c.getContext("2d");
  rows.forEach((row, y) => [...row].forEach((ch, x) => {
    if (!pal[ch]) return;
    g.fillStyle = pal[ch];
    g.fillRect((flip ? w - 1 - x : x) * scale, y * scale, scale, scale);
  }));
  return c;                                  // a canvas works anywhere an image does
}
// const heroR = makeSprite(HERO, PAL, 4), heroL = makeSprite(HERO, PAL, 4, true);
// ctx.imageSmoothingEnabled = false; ctx.drawImage(heroR, Math.round(x), Math.round(y));
```

- Build sprites **once** at load. Animation: 2–4 frames, 100–150 ms each.
- Sharp pixels: `imageSmoothingEnabled = false` (again after each resize), whole-number
  positions, CSS `image-rendering: pixelated`. A 1 px dark outline keeps sprites readable.
- Phaser: `this.textures.addCanvas("hero", heroR)` and `pixelArt: true` in the config.
  PixiJS v8: `Texture.from(heroR)`, then `texture.source.scaleMode = "nearest"`.
  three.js: `new THREE.CanvasTexture(heroR)` with `magFilter = THREE.NearestFilter`.

## Vector shapes and SVG

For smooth styles, draw canvas paths with a fill plus a darker stroke (`lineWidth` about
10–20% of the size). An SVG string becomes an image with no file:
`img.src = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg); await img.decode();`.
Keep `xmlns="http://www.w3.org/2000/svg"` and explicit `width`/`height` on the `<svg>`;
without them some browsers draw nothing.

## Procedural backgrounds and tiles

```js
export function rng(seed) {   // mulberry32: seeded, so a level looks the same every time
  return () => {
    seed = (seed + 0x6d2b79f5) | 0;
    let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}
export function grassTile(size = 32, seed = 1) {
  const r = rng(seed), c = document.createElement("canvas");
  c.width = c.height = size;
  const g = c.getContext("2d");
  g.fillStyle = "#306230"; g.fillRect(0, 0, size, size); g.fillStyle = "#8bac0f";
  for (let i = 0; i < size; i++) {
    const x = Math.floor(r() * size), y = Math.floor(r() * size);
    g.fillRect(x, y, 1, 2);                         // a 1×2 grass blade
    if (y === size - 1) g.fillRect(x, 0, 1, 1);     // wrap it so the tile is seamless
  }
  return c;
}
// ctx.fillStyle = ctx.createPattern(grassTile(), "repeat"); ctx.fillRect(0, 0, W, H);
```

Starfield: 3 layers of 1, 2, 3 px dots at 0.2×, 0.5×, 1× speed. Sky: a vertical gradient of
2–3 palette colours. Draw static backgrounds once offscreen and copy them each frame.

## Particles

```js
const parts = [];
export function burst(x, y, color, n = 12) {
  for (let i = 0; i < n && parts.length < 300; i++) {  // hard cap for phones
    const a = Math.random() * Math.PI * 2, s = 60 + Math.random() * 120;
    parts.push({ x, y, vx: Math.cos(a) * s, vy: Math.sin(a) * s, life: 0.5, color });
  }
}
export function drawParts(ctx, dt) {                   // update and draw in one pass
  for (let i = parts.length - 1; i >= 0; i--) {
    const p = parts[i]; p.life -= dt; p.vy += 300 * dt; p.x += p.vx * dt; p.y += p.vy * dt;
    if (p.life <= 0) { parts[i] = parts[parts.length - 1]; parts.pop(); continue; }
    ctx.globalAlpha = p.life / 0.5; ctx.fillStyle = p.color;
    ctx.fillRect(p.x | 0, p.y | 0, 3, 3);
  }
  ctx.globalAlpha = 1;
}
```

## Sound effects with Web Audio

One shared `AudioContext`. Browsers start it suspended; the first tap or key resumes it.

```js
let ac, master, noiseBuf;
export function audio() {
  if (!ac) {
    ac = new (window.AudioContext || window.webkitAudioContext)();
    master = ac.createGain(); master.gain.value = 0.5; master.connect(ac.destination);
  }
  if (ac.state === "suspended") ac.resume();
  return ac;
}
export function setVolume(v) { audio(); master.gain.value = v; }   // 0 mutes
// On touch, pointerdown is not a user gesture for audio; pointerup and keydown are.
for (const ev of ["pointerup", "keydown"]) addEventListener(ev, audio);

export function tone({ type = "square", f0 = 440, f1 = f0, dur = 0.15, vol = 0.2, at = 0 }) {
  const a = audio(), t = a.currentTime + at, o = a.createOscillator(), g = a.createGain();
  o.type = type; o.frequency.setValueAtTime(f0, t);
  if (f1 !== f0) o.frequency.exponentialRampToValueAtTime(f1, t + dur);
  g.gain.setValueAtTime(0.0001, t);
  g.gain.exponentialRampToValueAtTime(vol, t + 0.005);   // 5 ms attack avoids a click
  g.gain.exponentialRampToValueAtTime(0.0001, t + dur);  // exponential ramps cannot hit 0
  o.connect(g).connect(master); o.start(t); o.stop(t + dur + 0.02);
}
export function noise({ dur = 0.3, vol = 0.3, from = 4000, to = 200, at = 0 }) {
  const a = audio(), t = a.currentTime + at;
  if (!noiseBuf) {                                 // 1 s of white noise, made once
    noiseBuf = a.createBuffer(1, a.sampleRate, a.sampleRate); const d = noiseBuf.getChannelData(0);
    for (let i = 0; i < d.length; i++) d[i] = Math.random() * 2 - 1;
  }
  const src = a.createBufferSource(), f = a.createBiquadFilter(), g = a.createGain();
  src.buffer = noiseBuf; src.loop = true; f.type = "lowpass";
  f.frequency.setValueAtTime(from, t);
  f.frequency.exponentialRampToValueAtTime(to, t + dur);  // bright to dull
  g.gain.setValueAtTime(vol, t); g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
  src.connect(f).connect(g).connect(master); src.start(t); src.stop(t + dur + 0.02);
}
```

```js
// Recipes. Tune by ear; the shape of the pitch curve matters more than exact numbers.
const vary = (f) => f * (0.95 + Math.random() * 0.1);   // ±5% so repeats do not grate
export const sfx = {
  jump:    () => tone({ f0: vary(180), f1: 600, dur: 0.18, vol: 0.15 }),
  coin:    () => { tone({ f0: 988, dur: 0.07, vol: 0.12 });
                   tone({ f0: 1319, dur: 0.25, vol: 0.12, at: 0.07 }); },
  hit:     () => { noise({ dur: 0.12, vol: 0.3, from: 3000, to: 300 });
                   tone({ f0: vary(150), f1: 60, dur: 0.12, vol: 0.15 }); },
  explode: () => noise({ dur: 0.7, vol: 0.5, from: 2000, to: 60 }),
  powerUp: () => [523, 659, 784, 1047].forEach((f, i) =>
                   tone({ type: "triangle", f0: f, dur: 0.1, vol: 0.2, at: i * 0.07 })),
};
```

Laser: `tone({ type: "sawtooth", f0: 1200, f1: 200, dur: 0.2, vol: 0.08 })`. Square and
sawtooth sound louder than triangle at the same `vol`. If overlapping sounds distort, lower
the master volume. Throttle repeats (at most one `coin` per 40 ms).

## A tiny music loop

```js
// Step sequencer with look-ahead scheduling: stays in time even when frames drop.
const STEP = 60 / 120 / 4;                          // 16th notes at 120 BPM
const MELODY = [72, 0, 76, 0, 79, 0, 76, 0, 74, 0, 77, 0, 81, 0, 77, 0]; // MIDI notes, 0 = rest
const BASS   = [48, 0, 0, 0, 43, 0, 0, 0, 45, 0, 0, 0, 41, 0, 0, 0];
const hz = (n) => 440 * 2 ** ((n - 69) / 12);
let step = 0, nextTime = 0, timer = null;
export function startMusic() {
  if (timer) return;                                // already playing
  const a = audio(); nextTime = a.currentTime + 0.05;
  timer = setInterval(() => {
    if (nextTime < a.currentTime) nextTime = a.currentTime + 0.02;  // skip after a stall
    while (nextTime < a.currentTime + 0.1) {
      const at = nextTime - a.currentTime, i = step % 16;
      if (MELODY[i]) tone({ f0: hz(MELODY[i]), dur: STEP * 1.8, vol: 0.05, at });
      if (BASS[i]) tone({ type: "triangle", f0: hz(BASS[i]), dur: STEP * 3.5, vol: 0.12, at });
      nextTime += STEP; step++;
    }
  }, 25);
}
export function stopMusic() { clearInterval(timer); timer = null; }
```

Stop the music when the page is hidden (background tabs slow timers, so it would stutter).
Keep music at about half the effect volume, with its own toggle.

## Fonts

- Bundle fonts and load by relative path: `@font-face { font-family: "Pixel"; src:
  url("fonts/pixel.woff2") format("woff2"); }`, then `await document.fonts.load("16px Pixel")`
  before drawing canvas text.
- Full CJK fonts are 5–20 MB. Use system fonts for CJK, or subset to the characters the
  game uses (`pyftsubset` from fonttools; installing it needs the user's OK).

## Free asset packs and licences

Download only with the user's OK, from the asset's own page, and read the licence there
(re-uploads often drop or change it). Save files inside the game; never hotlink.

| Licence | Use in a game | What you must do |
|---|---|---|
| CC0 | any use | nothing required; a credit is still polite |
| CC-BY 3.0 / 4.0 | any use | credit title, author, source, licence with link, and note changes |
| CC-BY-SA | yes, ask the user | as CC-BY, and release changed versions of the asset under CC-BY-SA |
| CC-BY-NC | non-commercial only | avoid if ads, sales or sponsorship are possible |
| CC-BY-ND | unchanged only | recolouring, cropping or resizing counts as a change |
| SIL OFL 1.1 (fonts) | bundle and embed | ship the licence text; do not sell the font alone; a Reserved Font Name may require renaming a modified or subset font |
| No licence stated | do not use | "free download" alone gives no right to reuse |

Common sources (check each asset): Kenney.nl (CC0), OpenGameArt.org (per asset), itch.io
free packs (per pack), Freesound.org (CC0, CC-BY or CC-BY-NC per sound), Google Fonts
(mostly OFL), game-icons.net (CC-BY 3.0). Keep a `CREDITS.md` with one block per file not
made in code, and show CC-BY credits where players can see them (Credits screen or store page):

```markdown
## sfx/door.ogg
- "Door Close 2" by <author>, <asset page URL>
- Licence: CC-BY 4.0, <licence URL>. Changes: trimmed, volume lowered.
```

## Verification

Serve the folder locally (`python -m http.server 8000`, `npx serve` only if installed, or
Node's built-in `http`). Use the browser automation the environment already has; do not
install one without the user's OK. At **1920×1080**, **900×500** and **340×600**:

- Screenshot gameplay. Fail if pixel sprites are blurry, tiles show seams, or off-palette
  colours appear.
- Read the network log. Fail on any 404 or any request to another origin (image, font, CDN).
- After one click, check `ac.state` is `"running"`, then call every `sfx` entry. Fail on
  any console error (a ramp to exactly `0` throws a RangeError). Listen, or ask the user
  to: no click at the start or end of a sound, no effect much louder than the others.
- Every file not made in code has a `CREDITS.md` entry whose licence allows the use.

If no browser is available, say so in the report and list the checks as "not run".

## Output format

```markdown
# Assets: <game name>
Style agreed: <style, sprite size, palette>
Made in code: <asset: function, size> (one per line)
From packs: | File | Source | Licence | Credit shown where | Changed |
Evidence: <check>: pass / fail / not run, screenshot path
Open questions: <e.g. CC-BY-SA music: OK to keep?>
```

## Publishing on AI Game5

- Every file sits inside the game and is loaded by relative path. Images and fonts from
  other sites are blocked at run time without an error, so download them into the game.
- `data:` and `blob:` URLs are allowed, so code-drawn canvases and SVG `data:` images work.
- Limits: 16 MiB per file, 80 MiB total via the MCP tool (12 MB on simple upload); aim for
  a first load under about 5 MB for phone players.
- Follow the platform mute: `AI5.onAudioState(({ muted }) => setVolume(muted ? 0 : 0.5))`.
  When the player mutes inside the game, call `AI5.ui.setMuted(true)`.
- Store screenshots must be real game captures, not AI-generated images.
