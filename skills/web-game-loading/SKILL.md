---
name: web-game-loading
description: Makes a browser game load well and survive bad connections, in plain JavaScript without an engine. Covers a loading screen that appears at once, a bar that follows real bytes and never runs backwards, loading only what the first minute needs and the rest quietly behind the game, trying again after a broken line, half files, busy servers and connections that simply stop, a clear message with "Try again" that loads only what is missing, going on by itself when the network is back, stand-ins for files the game can do without, a tool that finds missing and unused files and names that only work on your own computer, and a check that lets every file fail in every way. Use for "add a loading screen", "stuck at 99 %", "the game hangs while loading", "black screen on slow internet", "loading takes too long" or "it works here but not on the server". Not for frame rate during play (`web-game-performance`), changing from scene to scene (`web-game-starter`) or making the pictures and sounds smaller (`asset-audit`).
---

# Web game loading

On your own computer everything is there at once. For players it is a train, an old phone, a hotel network. There the most frequent mistakes are not slow files but **one** file that does not come: the bar stands still for ever and nobody says why.

## When to use

- The game loads more than a handful of files, or more than about 1 MB.
- Players report a black screen, a bar that stops, missing pictures or sounds.

**Not a good fit:** a game in one small HTML file. It needs only the message for old browsers from step 4. Engines with a loader of their own: keep that one, and use steps 1, 2, 4 and 6.

## Step 1: what is needed when?

| Group | Contains | Aim |
|---|---|---|
| `start` | Title, first level, sounds of the first minute | At most 2 MB, better 1 |
| `soon` | Second level, first boss | Loads during the first minute of play |
| `later` | Endings, other worlds, long music | Loads when the line is free |

- Look at each file and ask: does the first minute work without it? Often a large part can move back.
- **`spare`** for everything the game can do without: another picture, or `null` (then `get` gives `null`, and the game stays silent instead of stopping). Sounds nearly always.
- **A spare must not lie.** Initials instead of a portrait are fine on a card. In the question "Who is this?" they give the answer away. There leave the question out: `loader.ready(key)`.
- **Can the game do without every file?** Then leave `start` empty and show no loading screen at all. Load `soon` behind the title. The loader is still worth it for the repeated tries.
- **Pictures for `<img>` or CSS** instead of a canvas: add `page: true` and use `loader.get("hero").src`. Without it this address stops working once the picture is loaded.
- Long music does not belong into this list at all: an `<audio>` element plays it while it is still loading (`web-game-music`).

```js
// assets.js: every file of the game, in the order in which it is needed. The sizes come from tools/sizes.mjs
import { SIZES } from "./sizes.js";
export const GROUPS = ["start", "soon", "later"];                                           // start: without it the title screen or the first level does not work. soon: during the first minutes. later: all the rest
const LIST = {
  start: { hero: "img/hero.png", tiles: "img/tiles.png", level1: "data/level1.json", tap: { url: "snd/tap.wav", spare: null } },      // spare: the game also runs without it, with this in its place
  soon: { boss: { url: "img/boss.png", spare: "hero" }, level2: "data/level2.json" },
  later: { ending: { url: "img/ending.png", spare: null } },
};
const KIND = { png: "image", jpg: "image", webp: "image", avif: "image", svg: "image", json: "json", txt: "text", mp3: "sound", ogg: "sound", wav: "sound", m4a: "sound", woff2: "font" };
export const ASSETS = GROUPS.flatMap((group) => Object.entries(LIST[group]).map(([key, v]) => { const a = typeof v === "string" ? { url: v } : v; return { key, group, kind: KIND[a.url.split(".").pop()], bytes: SIZES[a.url], ...a }; }));
```

## Step 2: sizes, and mistakes that only show on the server

```js
// tools/sizes.mjs: node tools/sizes.mjs [folder] writes sizes.js, and tells what is wrong with the files
import { readFileSync, writeFileSync, readdirSync, existsSync } from "node:fs"; import { join, relative, sep } from "node:path"; import { createHash } from "node:crypto"; import { pathToFileURL } from "node:url";
const root = process.argv[2] ?? ".", BUDGET = { start: 2e6, files: 40 }, NETS = [["slow phone", 0.4e6 / 8, 0.4], ["3G", 1.6e6 / 8, 0.15], ["4G", 9e6 / 8, 0.06]], MEDIA = /\.(png|jpe?g|webp|avif|gif|svg|json|txt|mp3|ogg|wav|m4a|woff2?|ttf|otf|glb|bin)$/i;
const walk = (d) => readdirSync(d, { withFileTypes: true }).flatMap((e) => (/^\.|^node_modules$|^package(-lock)?\.json$|^tsconfig/.test(e.name) ? [] : e.isDirectory() ? walk(join(d, e.name)) : [relative(root, join(d, e.name)).split(sep).join("/")]));
const files = walk(root).filter((f) => MEDIA.test(f)), size = Object.fromEntries(files.map((f) => [f, readFileSync(join(root, f)).length])); writeFileSync(join(root, "sizes.js"), `// written by tools/sizes.mjs\nexport const SIZES = ${JSON.stringify(size, null, 1)};\n`);
const { ASSETS, GROUPS } = await import(pathToFileURL(join(root, "assets.js")).href), problems = [], used = new Set(ASSETS.map((a) => a.url)), rows = [], keys = new Set(ASSETS.map((a) => a.key));
for (const a of ASSETS) { const near = files.find((f) => f.toLowerCase() === a.url.toLowerCase()); if (size[a.url] === undefined) problems.push(near ? `${a.url}: the file is called ${near}. Works on your computer, not on the server` : `${a.url}: not there`); if (!a.kind) problems.push(`${a.url}: unknown kind of file`); if (a.spare && !keys.has(a.spare)) problems.push(`${a.key}: spare "${a.spare}" does not exist`); if (a.spare && a.group === "start" ) { if (ASSETS.find((b) => b.key === a.spare)?.group !== "start") problems.push(`${a.key}: its spare comes later than itself`); } }
if (keys.size < ASSETS.length) problems.push("a key is used twice: " + ASSETS.map((a) => a.key).filter((k, i, all) => all.indexOf(k) !== i)); const seen = new Map(); for (const f of files) { const h = createHash("sha1").update(readFileSync(join(root, f))).digest("hex"); if (seen.has(h)) problems.push(`${f}: same content as ${seen.get(h)}`); else seen.set(h, f); }
const code = walk(root).filter((f) => /\.(js|mjs|html|css)$/.test(f) && f !== "sizes.js").map((f) => readFileSync(join(root, f), "utf8")).join("\n"); for (const f of files) if (!used.has(f) && !code.includes(f.split("/").pop())) problems.push(`${f}: never used, ${Math.round(size[f] / 1000)} kB`);
for (const g of GROUPS) { const list = ASSETS.filter((a) => a.group === g), sum = list.reduce((s, a) => s + (size[a.url] ?? 0), 0), big = list.slice().sort((a, b) => (size[b.url] ?? 0) - (size[a.url] ?? 0))[0]; rows.push({ group: g, files: list.length, MB: +(sum / 1e6).toFixed(2), largest: big && `${big.url} ${Math.round((size[big.url] ?? 0) / 1000)} kB`, ...Object.fromEntries(NETS.map(([n, speed, trip]) => [n, `${(sum / speed + Math.ceil(list.length / 6) * trip).toFixed(1)} s`])) }); if (g === "start" && (sum > BUDGET.start || list.length > BUDGET.files)) problems.push(`start: ${(sum / 1e6).toFixed(1)} MB in ${list.length} files, wanted at most ${BUDGET.start / 1e6} MB in ${BUDGET.files}`); }
console.table(rows); console.log(problems.length ? problems.join("\n") : "no problems"); process.exitCode = problems.length ? 1 : 0;
```

- Run it before every release. The sizes are needed for a true bar, and to notice half files.
- It finds: files that are not there, `Hero.png` instead of `hero.png` (your computer does not mind, most servers do), files nobody uses, the same file twice, keys used twice, too much at the start.
- The seconds in the table are a calculation without the start of the connection. The real time is longer.
- Not all names can be found: if your code puts names together (`"level" + n`), "never used" may be wrong. Look before you delete.

## Step 3: the loader

```js
// loader.js: brings the files in, tries again when something goes wrong, and always knows how far it is
export class LoadError extends Error { constructor(why, files) { super(`${why}: ${files.join(", ")}`); this.why = why; this.files = files; } }      // why: "offline", "slow", "network", "server", "missing", "broken"
const wait = (ms) => new Promise((r) => setTimeout(r, ms)), WORST = ["offline", "slow", "network", "server", "broken", "missing"];
export const DECODE = {
  image: (blob, a) => new Promise((done, bad) => { const i = new Image(), url = URL.createObjectURL(blob); i.onload = () => { if (!a.page) URL.revokeObjectURL(url); done(i); }; i.onerror = () => { URL.revokeObjectURL(url); bad(Error("not a picture")); }; i.src = url; }),
  json: async (blob) => JSON.parse(await blob.text()), text: (blob) => blob.text(),
  sound: async (blob) => new OfflineAudioContext(1, 1, 44100).decodeAudioData(await blob.arrayBuffer()),      // works before the first tap, and the buffer fits every AudioContext
  font: async (blob, a) => { const f = await new FontFace(a.family ?? a.key, await blob.arrayBuffer()).load(); document.fonts.add(f); return f; },
};
export function createLoader(assets, { base = "", parallel = 6, tries = 4, quiet = 10000, pause = 600, get = (...a) => fetch(...a), decode = {}, online = () => globalThis.navigator?.onLine !== false } = {}) {
  const how = { ...DECODE, ...decode }, items = new Map(assets.map((a) => [a.key, { a, size: a.bytes ?? 20000, len: -1, state: "idle", got: 0, first: false, asked: null }])), queue = []; let running = 0, moved = performance.now();
  async function once(a, item, again) {                                                     // one try
    const stop = new AbortController(); let timer; const alive = () => { clearTimeout(timer); timer = setTimeout(() => stop.abort(), quiet); moved = performance.now(); }, gone = new Promise((_, no) => stop.signal.addEventListener("abort", () => no(new LoadError("slow", [a.url])))); gone.catch(() => {});
    const load = async () => {
      let r; try { r = await get(base + a.url, { signal: stop.signal, cache: again === "broken" ? "reload" : "default" }); } catch { throw new LoadError(online() ? "network" : "offline", [a.url]); } alive();      // reload: a damaged copy must not come out of the cache again
      if (!r.ok) throw new LoadError(r.status >= 500 || r.status === 429 || r.status === 408 ? "server" : "missing", [a.url]); if (a.kind !== "text" && /text\/html/.test(r.headers.get("content-type") ?? "")) throw new LoadError("missing", [a.url]);      // many hosts answer with their start page instead of 404
      const parts = []; let n = 0; try { const from = r.body.getReader(); for (;;) { const { done, value } = await from.read(); if (done) break; alive(); parts.push(value); n += value.length; item.got = Math.max(item.got, Math.min(n, item.size * 0.98)); } } catch { throw new LoadError(online() ? "network" : "offline", [a.url]); }
      if (n < a.bytes && n !== item.len) { item.len = n; throw new LoadError("broken", [a.url]); }      // shorter than the file on disk: half a picture shows no error by itself. Twice the same length: then the host has made it smaller
      try { return await how[a.kind](new Blob(parts, { type: r.headers.get("content-type") ?? "" }), a); } catch { throw new LoadError("broken", [a.url]); }      // cut off, or not what the name says
    };
    alive(); try { return await Promise.race([load(), gone]); } finally { clearTimeout(timer); }
  }
  async function bring(item) {
    item.state = "loading"; let last = null;
    for (let n = 0; n < tries; n++) { try { item.value = await once(item.a, item, last?.why); item.state = "ready"; item.got = item.size; return; } catch (e) { last = e instanceof LoadError ? e : new LoadError("broken", [item.a.url]); if (last.why === "missing") break; if (n < tries - 1) await wait(pause * 2 ** n * (0.8 + 0.4 * Math.random())); } }
    item.state = "failed"; item.why = last.why;
  }
  function pump() {                                                                         // files for later only use two lines, and none while something is missing now
    while (queue.length) { const i = Math.max(0, queue.findIndex((q) => q.first)), item = queue[i]; if (item.first ? running >= parallel : running >= 2 || [...items.values()].some((q) => q.first && q.state === "loading")) return; queue.splice(i, 1); running++; bring(item).then(() => { running--; item.done(); pump(); }); }
  }
  const ask = (item, first) => { if (first) item.first = true; if (item.state === "ready") return Promise.resolve(); if (!item.asked || item.state === "failed") { item.state = "waiting"; item.got = 0; item.asked = new Promise((r) => { item.done = r; }); queue.push(item); } pump(); return item.asked; };
  const of = (group) => [...items.values()].filter((i) => i.a.group === group), fit = (i) => i.state === "ready" || "spare" in i.a;
  return {
    async load(group, { background = false } = {}) {                                        // call it again after an error: only what is missing is loaded
      const list = of(group); await Promise.all(list.map((i) => ask(i, !background))); const bad = list.filter((i) => !fit(i)); if (bad.length) throw new LoadError(WORST.find((w) => bad.some((i) => i.why === w)), bad.map((i) => i.a.url)); return list.filter((i) => i.state === "failed").map((i) => i.a.url);
    },
    async want(key) { const i = items.get(key); if (!i) throw Error(`no asset called ${key}`); await ask(i, true); if (!fit(i)) throw new LoadError(i.why, [i.a.url]); return this.get(key); },      // needed now, although it belongs to a later group
    get(key) { const i = items.get(key); if (!i) throw Error(`no asset called ${key}`); if (i.state === "ready") return i.value; if (!("spare" in i.a)) throw Error(`${key} is not loaded yet: await want("${key}") first`); return i.a.spare === null ? null : this.get(i.a.spare); },
    ready: (key) => items.get(key)?.state === "ready",
    progress(group) { const list = of(group), all = list.reduce((s, i) => s + i.size, 0), got = list.reduce((s, i) => s + (i.state === "failed" && fit(i) ? i.size : i.got), 0); return { share: all ? got / all : 1, got, all, still: (performance.now() - moved) / 1000 }; },      // still: seconds without a single byte
  };
}
```

| What happens | What it does |
|---|---|
| Line breaks, server busy (5xx, 429) | Tries again up to three times, with growing pauses |
| No byte for 10 seconds | Gives this try up, tries again |
| Half a file | Notices it by the size. **Without sizes a browser shows half a PNG as a whole one, without any error** |
| 404, or the start page of the host instead of the file | No further try: it is not there. Fix it with step 2 |
| Everything in vain, file has a `spare` | The game goes on |
| Everything in vain, file is needed | `LoadError` with `why` and the names |

- `await loader.want("level2")` before a new level: at once if it is there, otherwise it goes to the front.
- `get` on something that is not loaded is a mistake in the program, and says so with the name.
- Compressed files and `Content-Length` do not fit together: a bar made from that header runs past the end. The sizes from step 2 are always right.
- `quiet` counts silence, not the whole time. A large file on a slow line may take minutes as long as something arrives.

## Step 4: the screen

The first version stands in `index.html`, with its styles and a small script of its own. It is visible before anything else has been loaded, and it can still speak when the program itself does not come:

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>My game</title>
<link rel="modulepreload" href="loader.js"><link rel="modulepreload" href="screen.js">
<style>
  html, body { margin: 0; height: 100%; background: #14213d; color: #fff; font: 18px system-ui, sans-serif } canvas { display: block; width: 100%; height: 100% }
  #boot { position: fixed; inset: 0; display: grid; place-content: center; justify-items: center; gap: 16px; padding: 16px; text-align: center; background: #14213d; z-index: 9 }
  #boot [data-bar] { width: min(280px, 70vw); height: 12px; border: 2px solid #fff; border-radius: 8px; overflow: hidden } #boot [data-bar] i { display: block; height: 100%; background: #ffd23c; transform: scaleX(0); transform-origin: left }
  #boot [data-text] { min-height: 3em; margin: 0; max-width: 32ch } #boot button { font: inherit; font-weight: 700; min-width: 160px; min-height: 48px; border: 0; border-radius: 10px; background: #ffd23c; color: #14213d } #boot button:focus-visible { outline: 3px solid #fff; outline-offset: 3px } #boot [hidden] { visibility: hidden; display: block }
</style>
<canvas id="game"></canvas>
<div id="boot"><h1>My game</h1><div data-bar role="progressbar" aria-label="Loading" aria-valuemin="0" aria-valuemax="100" aria-valuenow="0"><i></i></div><p data-text></p><button data-button hidden>Play</button><noscript>This game needs JavaScript.</noscript></div>
<script>
  // Stands here and not in a file: it has to work when the files do not come
  (function () {
    var boot = document.getElementById("boot"), text = boot.querySelector("[data-text]"), button = boot.querySelector("[data-button]");
    function fail(t) { if (boot.dataset.alive) return; text.textContent = t; button.textContent = "Load again"; button.hidden = false; button.onclick = function () { location.reload(); }; }
    window.bootFailed = function () { fail("The game could not be loaded."); }; addEventListener("error", function (e) { if (!e.target || !e.target.tagName) fail("This browser cannot run the game, or a file is damaged."); });
    setTimeout(function () { fail("This is taking long. The connection may be slow."); }, 15000);
  })();
</script>
<script type="module" src="game.js" onerror="bootFailed()"></script>
</html>
```

```js
// screen.js: takes over the loading screen that already stands in index.html
const SAY = { offline: "You are offline. The game goes on as soon as the connection is back.", slow: "The connection is too slow or has stopped.", network: "The connection was lost.", server: "The server is busy at the moment.", broken: "A file arrived damaged.", missing: "A file of the game is missing. This is our mistake, not yours." };
const mb = (n) => (n / 1e6).toFixed(1);
export async function loadScreen(loader, group = "start", { root = document.getElementById("boot"), say = SAY, tap = true, onTap = () => {} } = {}) {
  const $ = (n) => root.querySelector(`[data-${n}]`), bar = $("bar"), text = $("text"), button = $("button"), began = performance.now(); let shown = 0, told = -1, on = true; root.dataset.alive = "1";
  const paint = () => {                                                                     // never backwards, and full only when it is really done
    if (!on) return; const p = loader.progress(group); shown = Math.max(shown, Math.min(0.99, p.share)); bar.firstElementChild.style.transform = `scaleX(${shown})`; const ten = Math.floor(shown * 10) * 10; if (ten !== told) bar.setAttribute("aria-valuenow", (told = ten));
    const t = (performance.now() - began) / 1000; text.textContent = p.still > 4 ? "Waiting for the connection ..." : t > 3 ? `${mb(p.got)} of ${mb(p.all)} MB` : ""; requestAnimationFrame(paint);
  };
  const press = (label) => new Promise((r) => { button.textContent = label; button.hidden = false; button.focus({ preventScroll: true }); button.onclick = () => { button.hidden = true; r(); }; }); let lost = []; paint();
  for (;;) {
    try { lost = await loader.load(group); break; } catch (e) {
      on = false; text.textContent = say[e.why] ?? say.network; text.setAttribute("role", "alert"); console.error(e.message); let back; const online = new Promise((r) => { back = r; if (e.why === "offline") addEventListener("online", r, { once: true }); }); await Promise.race([press("Try again"), online]); removeEventListener("online", back); button.hidden = true;
      text.removeAttribute("role"); text.textContent = ""; on = true; paint();
    }
  }
  on = false; bar.firstElementChild.style.transform = "none"; bar.setAttribute("aria-valuenow", 100); text.textContent = ""; if (tap) await press("Play"); onTap(); return { lost, close() { root.remove(); } };      // the tap also switches the sound on. close() after the first picture of the game: no empty flash
}
```

- **The bar never goes back** and is full only when everything is done. No invented progress.
- Megabytes only after three seconds. No remaining time: it is always wrong.
- "Waiting for the connection" after four seconds of silence: the player knows that the game has not crashed.
- **One button at the end.** Browsers allow sound only after a tap. If the title screen has a start button of its own, use `tap: false` and switch the sound on there.
- **The title screen is the loading screen?** Then hand over its element as `root`, use `tap: false`, do not call `close()`, and keep the start button `disabled` until `loadScreen` is done. Take out old bars that only pretend: a bar with a fixed time of two seconds and a start button that works before the pictures are there.
- The loading screen goes only after the first picture has been drawn.
- Nothing flashes or bounces while waiting. A quiet picture is enough.

## Step 5: put together

```js
// game.js: loading, first picture, then the rest quietly behind the game
import { ASSETS } from "./assets.js"; import { createLoader } from "./loader.js"; import { loadScreen } from "./screen.js";
const base = new URL("./", import.meta.url).href, loader = createLoader(ASSETS, { base }), cv = document.getElementById("game"), c = cv.getContext("2d"); let ac = null;
const screen = await loadScreen(loader, "start", { onTap() { ac = new AudioContext(); const s = loader.get("tap"); if (s) { const n = ac.createBufferSource(); n.buffer = s; n.connect(ac.destination); n.start(); } } });
function draw() { cv.width = innerWidth; cv.height = innerHeight; const level = loader.get("level1"); for (let y = 0; y < level.rows.length; y++) for (let x = 0; x < level.rows[y].length; x++) if (level.rows[y][x] === "#") c.drawImage(loader.get("tiles"), x * 32, y * 32, 32, 32); c.drawImage(loader.get("hero"), 48, 48); c.drawImage(loader.get("boss"), 148, 48); }      // boss: as long as it is not there, its spare is drawn
draw(); addEventListener("resize", draw); requestAnimationFrame(() => screen.close());
for (const group of ["soon", "later"]) loader.load(group, { background: true }).then(draw).catch((e) => console.warn(e.message));      // want() asks again for whatever failed here
export async function goTo(level) { return loader.want(level); }                              // before a new level: at once if it is there already, otherwise it moves to the front
```

- Paths go through `import.meta.url`, not through `/`: the game may lie in a subfolder.
- **An existing game** often keeps an address in several places. Search for `.src`, `fetch(`, `new Audio` and `url(`. Everything goes through `get`, otherwise the file is loaded twice.
- **Data that is copied when the program starts** (`const cards = list.map(...)`) keeps the stand-in for ever. Read it when drawing, or `import()` that part after loading.
- **Pages made of elements do not draw themselves again.** After `load("soon")` draw once more, or the stand-ins stay.
- **A sound manager of its own:** hand it the finished sounds from `get`, leave out those that are `null`, and fill it again after every group. It must not fetch by itself any more.
- Files in the background fail silently. `want` asks for them once more when they are really needed. There show `loadScreen`, or a small sign after 300 ms.

## Step 6: let everything go wrong

```js
// faults.js: lets every file go wrong once, in every way, and looks what the player gets. Only for testing
import { createLoader } from "./loader.js";
export const FAULTS = { "404": "gone", page: "gone", "500": "comes back", lost: "comes back", stall: "comes back", cut: "comes back" };
export function faulty(plan, get = (...a) => fetch(...a)) {                                  // plan: { "img/hero.png": ["500", "cut"] } = first try 500, second try cut off, then all right
  const count = {}; return async (url, o) => {
    const name = Object.keys(plan).find((k) => url.endsWith(k)), what = name && plan[name][Math.min(count[name] ?? 0, plan[name].length)]; if (name) count[name] = (count[name] ?? 0) + 1;
    if (!what) return get(url, o); if (what === "404" || what === "500") return new Response("", { status: +what }); if (what === "page") return new Response("<!doctype html>", { headers: { "content-type": "text/html" } }); if (what === "lost") throw new TypeError("Failed to fetch");
    const r = await get(url, o), type = r.headers.get("content-type") ?? "", all = new Uint8Array(await r.arrayBuffer()), half = all.slice(0, (all.length >> 1) - count[name]); if (what === "cut") return new Response(half, { headers: { "content-type": type } }); return new Response(new ReadableStream({ start(c) { c.enqueue(half); } }), { headers: { "content-type": type } });      // stall: half of it, then silence for ever
  };
}
export async function checkLoading(assets, { group = "start", ...o } = {}) {
  const rows = [], problems = assets.some((a) => a.group === group) ? [] : [`no files in the group "${group}": nothing was tested`], fast = { quiet: 250, pause: 5, ...o };
  const run = async (plan, tries) => { const l = createLoader(assets, { ...fast, tries, get: faulty(plan) }); let max = 0, back = false; const t = setInterval(() => { const s = l.progress(group).share; if (s < max - 1e-9) back = true; max = Math.max(max, s); }, 5); let error = null, lost = []; try { lost = await l.load(group); } catch (e) { error = e; } clearInterval(t); return { l, error, lost, back, share: l.progress(group).share }; };
  await Promise.all(assets.filter((a) => a.group === group).flatMap((a) => Object.entries(FAULTS).map(async ([fault, then]) => {
    const must = !("spare" in a), once = await run({ [a.url]: [fault] }, 3), add = (t) => problems.push(`${a.url}, ${fault}: ${t}`); if (once.back) add("the bar goes backwards");
    if (then === "comes back" && (once.error || once.lost.length)) add("one failure is enough to stop it"); if (then === "gone") { if (must && once.error?.why !== "missing") add(`expected an error that says "missing", got ${once.error?.why ?? "none"}`); if (!must && (once.error || once.share < 1)) add("not needed, but it holds up the game"); }
    const dead = await run({ [a.url]: Array(3).fill(fault) }, 2); if (must) { if (!dead.error) add("still missing, but no error"); else { let ok = true; for (let i = 0; i < 2 && ok; i++) try { await dead.l.load(group); break; } catch { if (i || then === "gone") ok = then === "gone"; } if (!ok || dead.l.progress(group).share < (then === "gone" ? 0 : 1)) add("trying again does not help"); } } rows.push({ file: a.url, fault, once: once.error?.why ?? (once.lost.length ? "spare" : "ok"), again: dead.error?.why ?? "spare" });
  }))); return { rows: rows.sort((a, b) => (a.file + a.fault < b.file + b.fault ? -1 : 1)), problems };
}
```

`await checkLoading(ASSETS)` in the page takes each file of the first group and lets it fail in six ways, once and for good. It must end with `problems: []`. For the other groups: `checkLoading(ASSETS, { group: "soon" })`. Loading `faults.js` belongs into a test page, not into the published game.

It tests your list and your settings, not the network. So also do this once by hand, with the developer tools of the browser: "Slow 3G", then "Offline" in the middle of loading, then "Online" again.

## Verification

1. `sizes.mjs`: no problems, start group within the budget. The table belongs in the report.
2. `checkLoading`: no problems.
3. **Slow line** (about 150 kB/s): something is visible before the first file has arrived, the bar only moves forwards, and it does not stand still at 99 %.
4. **Only what is needed:** the network list shows no file from `soon` or `later` before the game starts.
5. **Needed file gone for good:** message, button, and after repairing the server the button loads only this one file.
6. **Offline in the middle:** says offline, goes on by itself.
7. **The program itself:** block `game.js`, then one of the files it imports, then let it hang: each time a message instead of an empty page.
8. **Keyboard and screen reader:** the button has the focus, the bar has a name and a value, the error is announced.
9. **On the real server,** with an empty cache, on a phone with mobile data. NOT CHECKED if that was not possible.

## Output format

```markdown
# Loading: <game>
| Group | Files | MB before | MB now | 3G | 4G |
|---|---|---|---|---|---|
Can be missing: <files with spare>. Moved back: <...>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- All paths relative, names in small letters. Upload `sizes.js` together with the files it describes.
- The site shows a loader of its own until your `index.html` has loaded, then yours is seen. So keep `index.html` small, and load everything else through the loader.
- Put the SDK script before `game.js` and do not wait for it (`ai5-platform-ready`). The site gives up after 12 seconds without an answer, and then there are no saves and no leaderboard: so the SDK must not come only after the files.
- Every update gets a folder of its own there. On your own server that is not so: give changed files a new name (`hero-2.png`), then old and new never mix.
