---
name: web-game-verify
description: Proves that a web game actually works, with evidence instead of "it should work": serves it locally, opens it in a real browser, records console errors, takes screenshots at 1920×1080, 900×500 and 340×600, detects blank canvases from screenshot pixels (works for WebGL), drives input to gameplay and game over, checks restart, pause on hidden tab, first-load bytes and time, and runs a 60-second random smoke bot. Ends with a pass/fail report. Use after any change, before publishing. Not for engine unit tests, not for human playtests (`playtest-feedback`).
---

# Web game verify

Reading code cannot prove a game runs. A missing file, a black WebGL canvas, or a loop
that dies after the first restart only shows up in a real browser. This skill runs the
game, collects evidence (screenshots, numbers, error logs) and writes a report. Each check
is PASS, FAIL or NOT CHECKED. A check without evidence is NOT CHECKED, never PASS.

## Step 1: find the build and a browser

1. Find what players get: `index.html` at the root of the build folder (`dist/`, `build/`,
   or the project root for no-build games). Ask the user if there are several.
2. Find a browser driver that already exists. Do not install anything without the user's OK.

| Option | How to detect | Covers |
|---|---|---|
| Playwright | `node -e "require.resolve('playwright')"` in the project folder | Everything below |
| Puppeteer | `node -e "require.resolve('puppeteer')"` | Everything (`evaluateOnNewDocument` for the probe) |
| Agent's built-in browser tools | Tools to navigate, resize, screenshot, run JS | Most checks by hand; judge blank screens by eye |
| Chrome / Edge command line | `chrome --headless=new --screenshot=out.png --window-size=900,500 <url>` | Screenshots only |
| None | | Every check NOT CHECKED |

If Playwright's own browser is missing, try `channel: "chrome"` or `"msedge"`. Offer
`npx playwright install chromium` (about 150 MB) only as a question to the user.

3. Keep test scripts and screenshots in a temp folder **outside** the build (never shipped).

## Step 2: serve the folder

`python -m http.server 8000 --bind 127.0.0.1 --directory <build>`, if Python exists. On
Windows it may send `.js` as `text/plain` and modules fail; then use this Node server.
Not `file://`: modules, `fetch` and audio decoding behave differently there.

```js
// serve.mjs: node serve.mjs <folder> [port]   (run in the background, stop it when done)
import http from "node:http"; import fs from "node:fs"; import path from "node:path";
const root = path.resolve(process.argv[2] || "."), port = Number(process.argv[3] || 8000);
const TYPES = { ".html": "text/html", ".js": "text/javascript", ".mjs": "text/javascript", ".css": "text/css",
  ".json": "application/json", ".png": "image/png", ".jpg": "image/jpeg", ".webp": "image/webp", ".svg": "image/svg+xml",
  ".mp3": "audio/mpeg", ".ogg": "audio/ogg", ".wav": "audio/wav", ".wasm": "application/wasm", ".woff2": "font/woff2" };
http.createServer((req, res) => {
  let p = new URL(req.url, "http://x").pathname;
  try { p = decodeURIComponent(p); } catch { res.writeHead(400); return res.end(); }
  const file = path.join(root, p.endsWith("/") ? p + "index.html" : p);
  if (!file.startsWith(root)) { res.writeHead(403); return res.end(); }
  fs.readFile(file, (err, data) => {
    if (err) { res.writeHead(404); return res.end("not found"); }
    res.writeHead(200, { "Content-Type": TYPES[path.extname(file).toLowerCase()] || "application/octet-stream",
      "Cache-Control": "no-store" });
    res.end(data);
  });
}).listen(port, "127.0.0.1", () => console.log(`http://127.0.0.1:${port}/`));
```

## Step 3: the probe

The code blocks of steps 3 to 6 together form one file, `verify.mjs`. The probe runs
before the game's own scripts. It counts animation frames (to spot a dead or doubled
loop), records errors, and in 2D canvas games flags drawing with `NaN` and HUD text such
as "NaN", "undefined" or "[object Object]".

```js
function probe() {
  const p = (window.__probe = { raf: 0, badDraw: 0, badText: [], errors: [] });
  performance.setResourceTimingBufferSize(10000);
  const raf = window.requestAnimationFrame.bind(window);
  window.requestAnimationFrame = (cb) => raf((t) => { p.raf++; cb(t); });
  addEventListener("error", (e) => p.errors.push(String(e.message)));
  addEventListener("unhandledrejection", (e) => p.errors.push("promise: " + String(e.reason)));
  const C = window.CanvasRenderingContext2D && CanvasRenderingContext2D.prototype;
  if (!C) return;
  for (const m of ["drawImage", "fillRect", "strokeRect", "arc", "moveTo", "lineTo", "translate"]) {
    const orig = C[m];
    C[m] = function (...a) { if (a.some((v) => typeof v === "number" && !Number.isFinite(v))) p.badDraw++; return orig.apply(this, a); };
  }
  const fillText = C.fillText;
  C.fillText = function (text, ...rest) {
    if (/NaN|undefined|Infinity|\[object/.test(String(text)) && p.badText.length < 20) p.badText.push(String(text));
    return fillText.call(this, text, ...rest);
  };
}
```

## Step 4: blank-canvas test from screenshot pixels

Do not read a WebGL canvas with `toDataURL` or `readPixels`: unless the game set
`preserveDrawingBuffer: true`, the buffer is already cleared and every game looks black.
Take a **screenshot** (what the player sees) and count colours in it instead.

```js
async function pixelStats(page, png) {          // png: Buffer from a Playwright screenshot
  return page.evaluate(async (b64) => {
    const bytes = Uint8Array.from(atob(b64), (c) => c.charCodeAt(0));
    const bmp = await createImageBitmap(new Blob([bytes], { type: "image/png" }));
    const c = new OffscreenCanvas(128, 128), g = c.getContext("2d");
    g.drawImage(bmp, 0, 0, 128, 128);
    const d = g.getImageData(0, 0, 128, 128).data, counts = new Map();
    for (let i = 0; i < d.length; i += 4) {
      const k = (d[i] >> 4) * 256 + (d[i + 1] >> 4) * 16 + (d[i + 2] >> 4);   // 4096 colour buckets
      counts.set(k, (counts.get(k) || 0) + 1);
    }
    const topShare = Math.max(...counts.values()) / (128 * 128);
    return { colors: counts.size, topShare, blank: counts.size <= 2 || topShare > 0.995 };
  }, png.toString("base64"));
}
```

A plain title screen can look nearly blank to numbers, so also look at the screenshot. If
the canvas is black only headless, run `!!document.createElement("canvas").getContext("webgl2")`;
`false` means the test browser lacks WebGL (fix launch flags), not that the game is broken.

## Step 5: helpers and the per-size run

```js
import fs from "node:fs"; import { createRequire } from "node:module";
const { chromium } = createRequire(process.cwd() + "/")("playwright");   // run from the project folder
const [url = "http://127.0.0.1:8000/", outDir = "verify-out"] = process.argv.slice(2);
fs.mkdirSync(outDir, { recursive: true });
const args = ["--enable-unsafe-swiftshader"];              // software WebGL when there is no GPU
const browser = await chromium.launch({ args }).catch(() => chromium.launch({ channel: "chrome", args }));
async function canvasEl(page) {                            // the largest visible canvas, or null
  let best = null, size = 0;
  for (const h of await page.$$("canvas")) { const b = await h.boundingBox();
    if (b && b.width * b.height > size) { size = b.width * b.height; best = h; } }
  return best;
}
async function canvasPng(page) { const el = await canvasEl(page); return el ? el.screenshot() : page.screenshot(); }
async function shot(page, label) { const p = `${outDir}/${label}.png`; await page.screenshot({ path: p }); return p; }
async function area(page) { const el = await canvasEl(page); return (el && (await el.boundingBox())) || { x: 0, y: 0, ...page.viewportSize() }; }
async function rafRate(page, ms = 2000) {
  const a = await page.evaluate(() => window.__probe.raf); await page.waitForTimeout(ms);
  return Math.round(((await page.evaluate(() => window.__probe.raf)) - a) * 1000 / ms);
}
async function poke(page, touch) {                         // the usual "start" inputs
  const b = await area(page), x = b.x + b.width / 2, y = b.y + b.height / 2;
  if (touch) await page.touchscreen.tap(x, y); else await page.mouse.click(x, y);
  await page.keyboard.press("Enter"); await page.keyboard.press("Space");
}
```

```js
const SIZES = [[1920, 1080, "desktop"], [900, 500, "frame"], [340, 600, "phone"]], results = [];
for (const [width, height, name] of SIZES) {
  const touch = name === "phone";
  const context = await browser.newContext({ viewport: { width, height }, hasTouch: touch, isMobile: touch,
    deviceScaleFactor: touch ? 2 : 1 });
  await context.addInitScript(probe);
  const page = await context.newPage(), log = [], r = { name, log, shots: [] };
  page.on("console", (m) => { if (m.type() === "error") log.push(`console: ${m.text()} ${m.location().url || ""}`); });
  page.on("pageerror", (e) => log.push("exception: " + e.message));
  page.on("requestfailed", (q) => log.push("failed: " + q.url()));
  page.on("response", (s) => { if (s.status() >= 400) log.push(`HTTP ${s.status()}: ${s.url()}`); });
  const t0 = Date.now();
  await page.goto(url, { waitUntil: "load" });
  for (let i = 0; i < 60 && (await pixelStats(page, await canvasPng(page))).blank; i++) await page.waitForTimeout(250);
  r.firstPictureMs = Date.now() - t0;                      // about 15 s here means it never drew
  r.firstLoad = await loadStats(page);
  r.title = await pixelStats(page, await canvasPng(page)); r.shots.push(await shot(page, `${name}-1-title`));
  await poke(page, touch); await page.waitForTimeout(1500);
  r.play = await pixelStats(page, await canvasPng(page)); r.shots.push(await shot(page, `${name}-2-play`));
  r.rafPlay = await rafRate(page);
  r.hidden = await hiddenTabCheck(page, name);
  r.smoke = await smokeBot(page, name === "desktop" ? 60 : 20, touch);
  r.shots.push(await shot(page, `${name}-3-after-smoke`));
  r.rafAfter = await rafRate(page);
  r.probe = await page.evaluate(() => window.__probe);
  results.push(r); await context.close();
}
fs.writeFileSync(`${outDir}/results.json`, JSON.stringify(results, null, 2)); await browser.close();
```

## Step 6: hidden tab, load size, smoke bot

Headless browsers do not hide tabs, so the check overrides `document.hidden` and fires
the events of a real tab switch. Report it as "simulated".

```js
async function hiddenTabCheck(page, name) {
  const setHidden = (h) => page.evaluate((h) => {
    Object.defineProperty(document, "hidden", { configurable: true, get: () => h });
    Object.defineProperty(document, "visibilityState", { configurable: true, get: () => (h ? "hidden" : "visible") });
    document.dispatchEvent(new Event("visibilitychange")); window.dispatchEvent(new Event(h ? "blur" : "focus"));
  }, h);
  await setHidden(true); await page.waitForTimeout(300);
  const a = await canvasPng(page); await page.waitForTimeout(2000); const b = await canvasPng(page);
  await setHidden(false); await page.waitForTimeout(500);
  const changed = await changedShare(page, a, b);
  return { frozenWhileHidden: changed < 0.001, changed, shot: await shot(page, `${name}-4-after-hidden`) };
}
// Share of pixels that visibly changed between two PNGs. Byte equality is too strict:
// sub-pixel drawing and anti-aliasing change a few pixels slightly even on a frozen screen.
async function changedShare(page, a, b) {
  return page.evaluate(async ([x, y]) => {
    const load = async (s) => { const bm = await createImageBitmap(new Blob([Uint8Array.from(atob(s), (c) => c.charCodeAt(0))], { type: "image/png" }));
      const c = new OffscreenCanvas(bm.width, bm.height), g = c.getContext("2d"); g.drawImage(bm, 0, 0);
      return g.getImageData(0, 0, bm.width, bm.height).data; };
    const A = await load(x), B = await load(y); if (A.length !== B.length) return 1;
    let n = 0;
    for (let i = 0; i < A.length; i += 4)
      if (Math.abs(A[i] - B[i]) + Math.abs(A[i + 1] - B[i + 1]) + Math.abs(A[i + 2] - B[i + 2]) > 30) n++;
    return n / (A.length / 4);
  }, [a.toString("base64"), b.toString("base64")]);
}
async function loadStats(page) {
  return page.evaluate(() => {
    const list = [...performance.getEntriesByType("navigation"), ...performance.getEntriesByType("resource")]
      .map((e) => ({ url: e.name, bytes: e.encodedBodySize || e.transferSize || 0 }));
    return { totalBytes: list.reduce((s, e) => s + e.bytes, 0), files: list.length,
      otherOrigins: list.filter((e) => new URL(e.url).origin !== location.origin).map((e) => e.url),
      top: list.sort((a, b) => b.bytes - a.bytes).slice(0, 10) };
  });
}
```

```js
async function smokeBot(page, seconds, touch) {
  const KEYS = ["ArrowLeft", "ArrowRight", "ArrowUp", "ArrowDown", "Space", "Enter", "KeyZ", "KeyX", "KeyA", "KeyD"];
  const b = await area(page), end = Date.now() + seconds * 1000, r0 = await page.evaluate(() => window.__probe.raf);
  let last = null, same = 0, maxSame = 0;
  for (let i = 0; Date.now() < end; i++) {
    if (Math.random() < 0.6) {
      const k = KEYS[Math.floor(Math.random() * KEYS.length)];
      await page.keyboard.down(k); await page.waitForTimeout(50 + Math.random() * 400); await page.keyboard.up(k);
    } else {
      const x = b.x + Math.random() * b.width, y = b.y + Math.random() * b.height;
      if (touch) await page.touchscreen.tap(x, y); else await page.mouse.click(x, y);
    }
    if (i % 10 === 9) { const png = await canvasPng(page);
      same = last && (await changedShare(page, png, last)) < 0.001 ? same + 1 : 0; maxSame = Math.max(maxSame, same); last = png; }
  }
  const p = await page.evaluate(() => ({ raf: window.__probe.raf, badDraw: window.__probe.badDraw,
    badText: window.__probe.badText, domText: /\bNaN\b|undefined/.test(document.body.innerText) }));
  return { rafPerSec: Math.round((p.raf - r0) / seconds), maxIdenticalShots: maxSame, ...p, url: page.url() };
}
```

The bot leaves out Escape and P so it does not sit in a pause menu. Enter, Space and taps
also restart after a game over, so one run covers several restarts. For a phone-network
load, before `page.goto` (Chromium only): `const cdp = await context.newCDPSession(page);
await cdp.send("Network.enable"); await cdp.send("Network.emulateNetworkConditions",
{ offline: false, latency: 150, downloadThroughput: 200000, uploadThroughput: 90000 });`

## Step 7: game over and restart on purpose

The bot is random, so also reach game over on purpose. Read the input code (search for
`keydown`, `pointerdown`, `code ===`, `key ===`) and the lose condition. Then stop input
for 30 s (most action games end) or take the losing path the code shows. Screenshot
`<size>-5-gameover`, press the restart input, screenshot `<size>-6-restart`, and check:
score and timer are back to start values, no old enemies remain, `rafRate` is unchanged.
Do not add cheats or debug hooks to the game for this without the user's OK.

## Pass / fail rules

| Check | PASS | FAIL |
|---|---|---|
| Errors | 0 exceptions, 0 console errors, 0 HTTP ≥ 400 | any (see the SDK note below; a 404 for `/favicon.ico` only is harmless, or add `<link rel="icon" href="data:,">`) |
| First picture | ≤ 3 s locally | blank after 15 s |
| Blank canvas | not blank at all 3 sizes, screenshot looks right | blank, cut off, or scrollbars |
| Gameplay reached | play screenshot differs from title | same picture after input |
| Loop | `rafAfter` within ±30 % of `rafPlay` | > 1.5× (second loop) or < 5/s (loop died) |
| Pause on hidden | frozen while hidden, no jump on return | picture keeps changing |
| First-load size | ≤ 5 MB, no other origins | > 15 MB, or any other-origin request |
| Smoke bot | 0 new errors, `badDraw` 0, no bad text, `maxIdenticalShots` < 3 | otherwise (a still puzzle screen may be fine: look) |

## Output format

```markdown
# Verify: <game> (<date>, <browser + version>, driver: <Playwright/...>)
**Result:** ALL PASS / FAILURES: <n> / PARTLY NOT CHECKED
| Check | 1920×1080 | 900×500 | 340×600 | Evidence |
|---|---|---|---|---|
| Errors / First picture (ms) / Blank canvas | PASS | FAIL | PASS | <first error, colors/topShare> |
| Gameplay reached / Game over + restart | | | | <shot paths, rAF before → after> |
| Pause on hidden (simulated) / Smoke bot (<s> s) | | | | <rAF/s, badDraw, badText> |
First load: <MB>, <files> files; largest: <file - KB>; other origins: <none/list>
Screenshots: <folder>
## Failures (most serious first)
1. <check> at <size>: <what happened> - <likely cause, file:line if known>
## Not checked
- <check>: <reason>
```

Do not fix anything during the run. Report first; fix with the user's OK, then rerun.

## Publishing on AI Game5

- Test at **900×500** and **340×600**: those are the frames players see besides fullscreen.
- Locally there is no platform, so a 404 for `/sdk/v1/ai5.js` is expected, not a failure;
  the game must still start and play (`AI5.ready()` rejects without the site).
- Any request to another origin is a failure: the site's Content-Security-Policy blocks
  external scripts, styles, images and fonts, and undeclared API calls.
- Limits: 16 MiB per file, 80 MiB total, 10,000 files via the MCP tool; 12 MB and 500
  files via the simple upload. Aim for a first load under ~5 MB.
- Store screenshots look best at 1600×900; shots from this run qualify only if they show
  real gameplay and no debug overlay.
