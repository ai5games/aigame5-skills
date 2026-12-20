---
name: ai5-platform-ready
description: Makes an existing HTML5 web game ready to publish on AI Game5. Audits files against the platform's file and security rules (each problem with file:line and the fix), adds the SDK so the game never waits on it, prefixes storage keys, adds a leaderboard and cloud save where they fit, uses the player's nickname, language and mute state, checks size, and ends with a pre-publish report. The game keeps working offline. Use before the first AI Game5 publish or when SDK features fail. Not for general launch QA (`web-launch-checklist`), not for writing the store page.
---

# AI Game5 platform ready

AI Game5 runs each game in an iframe on a separate game domain, under a strict
Content-Security-Policy. A game that works on your desktop can fail the publish check,
show a black screen, or lose its saves there. This skill finds those problems, connects
the SDK so the game still plays without it (local testing, offline), and proves the result in a browser.

## When to use

- A web game is about to be published on AI Game5 for the first time.
- A publish failed with a file-rule error, or the game is blank once published.
- Leaderboard scores, cloud saves, nickname or language do not work on the platform.

## Ground rules

- **Audit first, then fix.** List every finding before changing code, so the user sees the whole picture.
- **Ask before** removing features, deleting files, downloading third-party files, or adding
  a leaderboard the game did not have. Small mechanical fixes (relative paths, key prefixes,
  `addEventListener`) can go ahead; list them in the report.
- **Fix the source, check the build.** With a build step, rebuild and audit the output, because that is what gets uploaded.
- **Keep the game's behaviour.** Do not change gameplay, balance, controls or layout while integrating.

## Step 1: Find the game

1. Locate the upload folder (`index.html` at its root), the engine, and the build command and output folder (`dist/`, `build/`) if any.
2. Pick a short game id for storage keys, lowercase letters and digits (e.g. `starhop`).
3. Decide the orientation to declare at publish: `portrait` (taller than wide),
   `landscape` (wider than tall) or `auto` (fills whatever space it gets).

## Step 2: File and CSP audit

The page only allows scripts, styles, images and fonts from the game's own files, plus
`data:` and `blob:` URLs. Search the upload folder (HTML, JS, CSS) and record file:line for each hit.

| # | Search for | Why it fails | Fix |
|---|---|---|---|
| 1 | No `index.html` at the root | Publish fails | Move it, or upload the right folder |
| 2 | Inline event attributes: `onclick=`, `onload=`, `oninput=` in HTML or HTML strings | Publish fails | `el.addEventListener("click", fn)` |
| 3 | `<script src="http`, `<script src="//` | Publish fails | Copy the file into the game, use a relative path |
| 4 | CSS `@import` of another site | Publish fails | Copy the CSS (and its fonts) into the game |
| 5 | `<iframe`, `<object`, `<embed` pointing at another site | Publish fails | Remove, or replace with local content |
| 6 | `href="javascript:` | Publish fails | Use a `<button>` with a listener |
| 7 | `localhost`, `127.0.0.1`, absolute `/` paths to game files (the SDK tag is the one exception) | Breaks on the game domain | Relative paths (`./img/a.png`) |
| 8 | Runtime URLs to other sites: `fetch("http`, `new WebSocket(`, `new Image()` with an external `src`, Google Fonts, CDN textures | Silently blocked | Copy assets into the game; external APIs must be declared at publish and approved |
| 9 | `localStorage.clear()`, `indexedDB.deleteDatabase` on shared names | Wipes other games' data | Remove only this game's keys |
| 10 | `window.top`, `window.opener`, `parent.document`, `navigator.clipboard`, `Notification.requestPermission` | Does not work in the frame | Remove, or wrap and hide the feature |

Example searches (adjust the folder name):

```sh
grep -rnE '\son[a-z]+\s*=\s*["'\'']' --include=*.html --include=*.js dist
grep -rnE '<script[^>]+src=["'\'']?(https?:)?//|@import|javascript:|localhost|127\.0\.0\.1|<iframe|<object|<embed' dist
grep -rnE 'https?://' --include=*.js --include=*.css --include=*.html dist
grep -rnE 'localStorage|sessionStorage|indexedDB|window\.top|opener|parent\.document|clipboard|Notification' dist
```

Read each `https?://` hit: links the player clicks are fine; anything loaded at run time
is a finding. For an external library (row 3), prefer a copy already in `node_modules`;
otherwise ask the user before downloading the exact pinned version into `vendor/`.

## Step 3: Add the SDK without blocking

Place the SDK tag **before** the game's own scripts. If it comes after, it fails to
connect without any error. Use exactly this relative path; the platform serves it.

```html
<script src="/sdk/v1/ai5.js"></script>
<script type="module" src="./main.js"></script>
```

When testing locally, a 404 for `/sdk/v1/ai5.js` is expected. The game must not care.
```js
// platform.js: one place for everything AI Game5
export const ai5 = window.AI5
  ? AI5.ready().then(() => true, () => false)
  : Promise.resolve(false);
// Resolves within ms; false if not connected by then. Never throws.
export function ai5Within(ms = 3000) {
  return Promise.race([ai5, new Promise((r) => setTimeout(() => r(false), ms))]);
}
```

`AI5.ready()` can take a while and rejects when the platform is absent. Start the title
screen immediately; only the steps below wait, and never longer than about 3 s.

## Step 4: Storage keys

All games on the game domain share `localStorage` and IndexedDB. Prefix every key with
the game id and never clear the whole store. Wrap access so a blocked store does not crash.

```js
const PREFIX = "starhop:";
export const store = {
  get(k) { try { return JSON.parse(localStorage.getItem(PREFIX + k)); } catch { return null; } },
  set(k, v) { try { localStorage.setItem(PREFIX + k, JSON.stringify(v)); } catch {} },
  del(k) { try { localStorage.removeItem(PREFIX + k); } catch {} },
};
```

The same helper works with Phaser, PixiJS and three.js. For IndexedDB, prefix the database
name (`starhop-db`). To keep old progress, copy the old unprefixed key once, then remove only that key.

## Step 5: Leaderboard

Decide first, then code. Ask the user when the game has no ranking today.

| The game has | Do |
|---|---|
| An existing high score or best time | Connect it as is, same measure |
| Score, clear time, survival time, levels or distance, but no board | Ask: "Rank by <measure>? Reason: ..." |
| Nothing comparable (sandbox, drawing, pure story) | No board; say why in the report |

Board settings the author sets at publish (key `main` for the default board):

| Measure | `order` | `unit` example | `minPlayMs` |
|---|---|---|---|
| Points, levels, distance | `desc` | points, levels, m | shortest real run |
| Survival time | `desc` | s | shortest real run |
| Clear time | `asc` | s | a little under the fastest honest clear |

`minPlayMs` is in milliseconds; use 0 if unsure. Set `maxScore` only for a real cap (perfect score, last level).

```js
import { ai5 } from "./platform.js";
let run = null;

export function onRunStart({ demo = false } = {}) {
  // Demo, attract mode and AI autoplay never enter the board
  run = demo ? null
    : ai5.then((ok) => (ok ? AI5.leaderboards.start("main") : null)).catch(() => null);
}

export function onRunEnd(score, { cleared = true } = {}) {
  const r = run; run = null;              // one submit per run
  if (!r || !cleared) return;             // clear-time boards: only finished runs
  const value = Math.max(0, Math.round(score));  // integer >= 0
  r.then((id) => id && AI5.leaderboards.submit(id, value)).catch(() => {});
}
```

- One `start` at run start, one `submit` at run end. Never `start` at page load.
- Cumulative or idle games with no runs: submit the total at most once a minute.
- Guests can play but cannot enter boards; the `catch` keeps that silent.

## Step 6: Cloud save

Add it when progress lasts between runs (levels, unlocks, upgrades, best scores). Skip it
when each run starts from zero. Keep the existing local save; the SDK decides which copy
this player should use, so `local` and `merge` are both required.

```js
import { ai5 } from "./platform.js";
import { store } from "./storage.js";

const minTime = (a, b) => (a == null ? b ?? null : b == null ? a : Math.min(a, b));
const merge = (cloud, local) => ({
  version: 1,
  bestScore: Math.max(cloud.bestScore ?? 0, local.bestScore ?? 0),
  level: Math.max(cloud.level ?? 1, local.level ?? 1),
  unlocks: [...new Set([...(cloud.unlocks ?? []), ...(local.unlocks ?? [])])],
  bestTime: minTime(cloud.bestTime, local.bestTime),   // null, not Infinity (JSON)
});

function apply(data) {          // replace progress; never calls save
  progress = data;
  store.set("save", data);
  refreshMenu();
}

let pending = null;                                   // a result that arrived mid-run
export let saveReady = false;                         // do not save before this is true
export const progressLoaded = ai5
  .then((ok) => ok ? AI5.saves.initialize({
    schemaVersion: 1,
    local: () => store.get("save"),                   // local progress or null
    merge,
    onMerged: apply,
  }) : null)
  .catch(() => null)
  .then((res) => {
    saveReady = true;
    if (!res) return;                                 // no platform: keep local
    // data null: this player has no progress; the local copy is someone else's
    const data = res.data ?? newGame();
    if (inRun) pending = data; else apply(data);
  });

export function onMenu() {                            // call whenever a menu opens
  if (pending) { apply(pending); pending = null; }
}
```

- At boot: `await Promise.race([progressLoaded, new Promise((r) => setTimeout(r, 3000))])`,
  then show the title. A late result is applied at the next menu, never mid-run. Do not save while `saveReady` is false.
- `merge` returns a new object: max of scores, stars and levels; union of unlocks; min
  of clear times. Linked values (a character's level and gear) take the whole set from the side with more progress.
- Save at level end or run end: `AI5.saves.save({ data: progress })` behind `ai5.then(ok => ok && ...)` with a `catch`. Never every frame.
- Language, volume and other device settings stay in local storage, not in the cloud save.

## Step 7: Nickname, language, mute, exit

**Nickname.** If the game has its own login, sign-up or "enter your name" screen, remove
it (tell the user) and use `AI5.player.nickname`. Logged-in players get their site
nickname; guests get `aigame5_` plus random characters. Use `AI5.player.uid` (logged in
only) to tell players apart; check `AI5.player.anonymous` for guests. Without the SDK, use a local default such as "Player".

**Language.** The platform passes one of `zh-Hant`, `zh-Hans`, `en`, `ja`, `ko`, `es`.
English is required for all player-visible text; add it if missing, without changing gameplay.

```js
export function pickLang(available) {          // e.g. ["zh-Hant", "en"]
  const saved = store.get("lang");             // a choice the player made in-game wins
  if (saved && available.includes(saved)) return saved;
  const want = (window.AI5 && AI5.lang()) ||
    new URLSearchParams(location.search).get("lang") || "en";
  if (available.includes(want)) return want;
  if (want.startsWith("zh")) {                 // keep Chinese between zh-Hant and zh-Hans
    const zh = available.find((l) => l.startsWith("zh"));
    if (zh) return zh;
  }
  return "en";
}
```

**Mute.** Follow the platform's mute and report the game's own mute button back.

```js
ai5.then((ok) => {
  if (!ok) return;
  AI5.onAudioState(({ muted }) => audio.setMuted(muted));
  AI5.onExit(() => flushSave());                // the player is leaving
});
muteButton.addEventListener("click", () => {
  audio.setMuted(!audio.muted);
  ai5.then((ok) => ok && AI5.ui.setMuted(audio.muted));
});
```

Phaser: `this.sound.mute = muted`. PixiJS (`@pixi/sound`): `sound.muteAll()` / `sound.unmuteAll()`. three.js: `listener.setMasterVolume(0)`.

**Analytics (optional).** `AI5.track("level_end", { level: 3 })`: props ≤ 1 KB, ≤ 10 events/s; failures never affect the game.

## Step 8: Size

1. Total the upload folder (files, bytes) and list the 10 largest files.
2. Limits: AI Game5 MCP tool 16 MiB per file, 80 MiB total, 10,000 files; simple upload 12 MB and 500 files.
3. Target a first load under about 5 MB for phones: PNG to WebP, audio to OGG/MP3 at 96 to 128 kbps, drop unused assets and source maps (ask before deleting).

## Verification

Prove it in a real browser the environment already has; install nothing for this unless the user agrees.

1. Serve the upload folder: `python -m http.server 8000`, `npx serve` only if already
   installed, or a few lines of Node's built-in `http`. Open `http://localhost:8000/`.
2. **No SDK run.** The only allowed error is the 404 for `/sdk/v1/ai5.js`. The title
   screen appears within 3 s; play one full run to game over; restart works.
3. **Sizes.** Check at 1920×1080, 900×500 and 340×600. Main buttons visible and
   clickable, no text overlapping, nothing cut off.
4. **Storage.** In the page, run `Object.keys(localStorage)`. Every key this game wrote starts with the game id.
5. **Network.** List requests: every game file loads from the local server; nothing goes to another host.
6. **Fake platform (if the automation can run a script before page load).** Inject a stub
   `window.AI5`: `ready()` resolves, `lang()` returns `"ja"`, `leaderboards.start` resolves
   `"run1"`, `submit` logs its arguments, `saves.initialize` resolves `{ data: null }`.
   Expect one start and one integer submit per run (none in demo mode), a reset to a new
   game, and English when Japanese is missing.

Failures: any other console error, a blank or black screen, a start that waits for the
SDK, an unprefixed key, an external request, or a missing control at any size. If no browser is available, do only the static audit and write "runtime not verified" in the report.

## Output format

```markdown
# AI Game5 readiness: <game name>
Upload folder: <path> | Files: <n> | Size: <MB> | Largest: <file, MB>
Orientation to declare: portrait / landscape / auto

## File and CSP findings
| # | File:line | Problem | Fix | Status (fixed / needs user) |

## Integration
- SDK tag before game scripts: yes / fixed
- Works without SDK: PASS / FAIL / NOT CHECKED
- Storage prefix: <prefix>, keys migrated: yes / no / not needed
- Leaderboard: none (reason) / main, order <desc|asc>, unit <u>, minPlayMs <n>, maxScore <n or none>
- Cloud save: on / off (reason); merge rules: <one line>
- Nickname: <how used; screens removed> | Languages: <list>, English added: yes / already there | Mute sync: yes / no audio

## Verification
| Check | 1920×1080 | 900×500 | 340×600 |
Console errors: <list or none> | Screenshots: <paths>

## Before publishing (author)
- <board settings to enter, connections to declare, anything left for the user>
```

## Publishing on AI Game5

- Players see the game fullscreen, in a ~900×500 desktop frame or a ~340×600 phone frame.
- At publish, declare the orientation and, if used, the leaderboard settings (`order`,
  `unit`, `minPlayMs`, `maxScore`) and any external API or WebSocket the game needs;
  those stay blocked until the site approves them.
- The store page needs at least 3 real screenshots (no AI-generated images, no debug
  panels), a cover, and a title, description and how-to-play with English versions.
  Screenshots at 1600×900 look best.
