---
name: web-game-save
description: Adds or repairs saving in a browser game so players never lose progress. One small plain-JavaScript module covers versioned migration of old saves, corrupt-save recovery with a backup, blocked or full storage, two tabs open at once, autosave when a phone switches apps, reset, and export or import of a save, plus merge rules that also work for cloud saves. Use when adding saves to an HTML5 game, before changing the shape of saved data, or on "my progress is gone". Not for Godot or Unity save files (`save-systems`), not for stopping cheaters (`game-security`).
---

# Web game save

Most web games save with one `localStorage.setItem` and load with one `JSON.parse`. That
works until the first update, the first full disk, or the first player with two tabs open.
This skill replaces it with a module that treats every one of those as a normal case.

## When to use

- A game needs progress that survives a reload (levels, unlocks, currency, best scores).
- An update adds, renames or removes saved fields and players already have saves.
- Reports such as "it reset", "my coins came back", "it stopped saving".

**Not this skill:** games where every run starts from zero and nothing is kept. Say so and stop.

## The ways progress is lost

Look for these in the existing code first. Report each with file:line.

| Pattern in the code | What the player sees |
|---|---|
| `catch { return defaults }`, then the next save writes over the key | One bad byte erases everything, with no way back |
| `if (save.version !== VERSION) return defaults` | Every update resets every player |
| `{ ...DEFAULTS }` or `Object.assign({}, DEFAULTS)` with nested objects inside | "New game" starts with the old inventory: nested objects are shared |
| `{ ...DEFAULTS, ...saved }` as the only migration | New fields inside nested objects are `undefined` |
| `setItem` without `try` | The game stops mid-frame when storage is full or blocked |
| Saving only in `beforeunload` | Nothing is saved on phones: switching apps may never fire it |
| Each tab writes its own copy | The older tab silently undoes the newer one |
| `NaN` or `Infinity` in the state | `JSON.stringify` turns it into `null`; it breaks on the next load |
| `localStorage.clear()` | Wipes every other game on the same domain |

## Workflow

1. **Find what exists.** Search for `localStorage`, `sessionStorage`, `indexedDB`,
   `JSON.parse`. List the keys and write down one real example of each saved shape.
2. **Ask: has any player already got a save?** If yes, or unsure, keep the old key and
   write a migration from the old shape. Never rename the key without copying the data.
3. **Decide what to save** (next section), then write `fresh`, `check`, `migrations`, `merge`.
4. **Add `save.js`**, connect it, and delete the old save code so there is one writer.
5. **Run the verification**, including an old save made by the previous version.

## What to save

Save causes, not consequences: level reached, stars per level, unlock ids, currency,
the seed. Rebuild objects, enemies and derived stats from them. Never save sprites,
DOM nodes, class instances, `Map` or `Set` (they become `{}` in JSON; use arrays).

Device settings (volume, language, controls) go under a **second key**. They should
survive a progress reset and must not travel to another device.

## save.js

```js
// createSave: one key, one writer. Data is a plain object with version, epoch and rev on it.
export function createSave({ key, version, fresh, check, merge, migrations = {}, onProblem = () => {}, onChange = () => {} }) {
  const BAK = key + ":bak", BAD = key + ":bad";
  const read = (k) => { try { return localStorage.getItem(k); } catch { return null; } };
  const write = (k, v) => { try { localStorage.setItem(k, v); return true; } catch { return false; } };
  const blank = () => ({ ...structuredClone(fresh()), version, epoch: 0, rev: 0 });
  let data = blank(), seen = null, locked = false, dirty = false, timer = 0;

  // Old shape in, current shape out. Throws on anything it cannot vouch for.
  function upgrade(old) {
    if (!old || typeof old !== "object" || Array.isArray(old)) throw new Error("not a save");
    let d = structuredClone(old), v = d.version ?? 0;            // saves from before versioning are 0
    if (!Number.isInteger(v) || v < 0) throw new Error("bad version");
    if (v > version) throw Object.assign(new Error("save is from a newer build"), { newer: true });
    for (; v < version; v++) {
      if (!migrations[v]) throw new Error("no migration from version " + v);
      d = migrations[v](d); d.version = v + 1;
    }
    d.epoch = Number.isInteger(d.epoch) ? d.epoch : 0; d.rev = Number.isInteger(d.rev) ? d.rev : 0;
    check(d);                                                    // throws, naming the bad field
    return d;
  }

  // Reset and import raise epoch: the higher epoch wins whole, so old progress cannot return.
  function combine(a, b) {
    if (a.epoch !== b.epoch) return structuredClone(a.epoch > b.epoch ? a : b);
    return { ...merge(a, b), version, epoch: a.epoch, rev: Math.max(a.rev, b.rev) };
  }

  function load() {
    const main = read(key);
    for (const [k, raw] of [[key, main], [BAK, read(BAK)]]) {
      if (raw === null) continue;
      try {
        data = upgrade(JSON.parse(raw));
        if (k === key) { seen = raw; write(BAK, raw); }          // last save known to be good
        else { seen = main; onProblem("restored"); }
        return data;
      } catch (err) {
        if (err.newer) { locked = true; onProblem("newer"); return data; }  // never overwrite it
        if (k === key) write(BAD, raw);                          // keep the evidence before any save
        console.warn(`Save in ${k} could not be used: ${err.message}`);
      }
    }
    if (main !== null) { seen = main; onProblem("lost"); }
    return data;
  }

  // Another tab may have saved since we last looked. Take its progress in, never write over it.
  function absorb() {
    const raw = read(key);
    if (raw === null || raw === seen) return;
    try { data = combine(upgrade(JSON.parse(raw)), data); seen = raw; onChange(data); }
    catch (err) { if (err.newer) { locked = true; onProblem("newer"); } }
  }

  function flush() {                                             // true when the save is on disk
    clearTimeout(timer); timer = 0;
    if (locked) return false;
    absorb();
    if (locked) return false;
    try { check(data); } catch (err) { console.error("Not saved: " + err.message); onProblem("invalid"); return false; }
    data.rev++;
    const text = JSON.stringify(data);
    if (!write(key, text)) { dirty = true; onProblem("storage"); return false; }  // old save is still intact
    seen = text; dirty = false;
    return true;
  }

  function replace(next) { data = { ...next, version, epoch: data.epoch + 1, rev: data.rev }; onChange(data); return flush(); }

  addEventListener("storage", (e) => { if (e.key === key) absorb(); });
  const leaving = () => { if (dirty) flush(); };
  document.addEventListener("visibilitychange", () => { if (document.hidden) leaving(); });
  addEventListener("pagehide", leaving);

  return {
    get data() { return data; },                                 // read it fresh; it can be replaced
    load, flush,
    // For cloud saves: join never throws a side away; adopt takes a chosen copy as it is.
    join: (a, b) => { const x = upgrade(a), y = upgrade(b); return { ...merge(x, y), version, epoch: Math.max(x.epoch, y.epoch), rev: Math.max(x.rev, y.rev) }; },
    adopt(d) { data = d ? upgrade(d) : blank(); seen = read(key); onChange(data); return flush(); },
    changed() { dirty = true; timer ||= setTimeout(flush, 1000); },   // at most one write a second
    reset() { absorb(); return replace(blank()); },
    exportText: () => JSON.stringify(data),
    importText(text) { const d = upgrade(JSON.parse(text)); absorb(); return replace(d); },  // throws if unusable
  };
}
```

## Connect it to the game

```js
import { createSave } from "./save.js";
const whole = (n, min = 0) => Number.isSafeInteger(n) && n >= min;

export const save = createSave({
  key: "rocket-cat:save", version: 3,
  fresh: () => ({ level: 1, best: 0, stars: {}, unlocks: [], wallet: { n: 0, coins: 0, items: [] } }),
  check(d) {
    if (!whole(d.level, 1)) throw new Error("level");
    if (!whole(d.best)) throw new Error("best");
    if (!d.stars || Object.values(d.stars).some((s) => !whole(s))) throw new Error("stars");
    if (!Array.isArray(d.unlocks)) throw new Error("unlocks");
    if (!whole(d.wallet?.n) || !whole(d.wallet.coins) || !Array.isArray(d.wallet.items)) throw new Error("wallet");
  },
  migrations: {                                                  // key = the version it upgrades FROM
    0: (d) => ({ level: d.lvl ?? 1, best: d.hi ?? 0, coins: d.coins ?? 0 }),
    1: (d) => ({ ...d, stars: {}, unlocks: [] }),
    2: ({ coins, ...d }) => ({ ...d, wallet: { n: 0, coins: coins ?? 0, items: [] } }),
  },
  merge: (a, b) => ({
    level: Math.max(a.level, b.level), best: Math.max(a.best, b.best),
    stars: Object.fromEntries([...new Set([...Object.keys(a.stars), ...Object.keys(b.stars)])]
      .map((k) => [k, Math.max(a.stars[k] ?? 0, b.stars[k] ?? 0)])),
    unlocks: [...new Set([...a.unlocks, ...b.unlocks])],
    wallet: structuredClone(a.wallet.n >= b.wallet.n ? a.wallet : b.wallet),
  }),
  onProblem: (kind) => showSaveNotice(kind),
});
```

- At boot: `save.load()` once, before the title screen.
- After progress: change `save.data`, then call `save.changed()`. At level end or after a
  purchase call `save.flush()`. Never every frame.
- Do not keep a long-lived `const progress = save.data`; another tab or a reset replaces it.
- Every wallet change also does `wallet.n++`.

**Migrations are append-only.** Once released, never edit one; add the next. Each handles
missing fields, because old saves are less tidy than you remember.

**Merge rules.** Scores, stars and levels: the larger. Unlocks: the union. Clear times: the
smaller, with `null` for none. Anything the player can **spend** must not use the larger
value, or spent coins come back: keep coins and what they bought together and take the
whole wallet from the side with more changes (`n`). Two tabs that both spent offline lose
one side's changes, which is safer than creating money.

**Tell the player.** Short, translated, no dialog that blocks play:

| `onProblem` | Say |
|---|---|
| `restored` | "Your save was damaged. We restored an earlier one." |
| `lost` | "Your save could not be read. A copy was kept." (`<key>:bad`) |
| `newer` | "This tab runs an old version. Reload to continue." Saving is off until then |
| `storage` | "Progress cannot be saved in this browser right now." Show it once |
| `invalid` | Nothing; this is a bug in the game. Fix the field named in the console |

## Limits to know

- `localStorage` holds about 5 MB per origin, shared by every game on that domain. Above
  about 1 MB (replays, map editors) use IndexedDB with the same version, check and merge
  rules. It is asynchronous, so save at checkpoints: a write started as the page closes may not finish.
- `localStorage` has no lock between tabs. `flush()` reads right before it writes, which
  leaves a gap far too short for play to hit but not zero.
- Safari can delete script-written storage after 7 days of browser use without a visit to
  the site, and private windows drop it on close. Offer export, or a cloud save, for long games.
- A game in an iframe may get separate storage per embedding site.
- Any local save can be edited by the player. That is fine for single-player.

## Engine notes

- **Phaser:** create `save` outside the scenes; read `save.data` in `create()`. Do not also
  persist through `this.registry`.
- **PixiJS, three.js:** nothing special; keep display objects out of the data.
- **React or similar:** copy into component state from `onChange`; the module stays the only writer.

## Verification

Run in a real browser over `http://`, with the browser automation already available:

1. **Reload:** play, change something, reload. The value is there.
2. **Old save:** put a save written by the previous release into the key, load, compare every field.
3. **Damaged main:** save, reload (this makes the backup), set the key to `{"level":`, reload.
   Progress is back and `<key>:bad` holds the damaged text.
4. **Newer save:** set `version` to 99, load, call `flush()`. It returns `false`; the stored text is unchanged.
5. **Full or blocked:** make `Storage.prototype.setItem` throw. The game keeps running and shows the notice.
6. **Two tabs:** same origin, both open. Earn a star in A and a different one in B, save both, reload: both stars.
   Then spend coins in A and save in B: the coins stay spent.
7. **App switch:** change something and within a second fire `visibilitychange` with `document.hidden` true. It is stored.
8. **Reset:** reset in A, save in B. The old progress does not return. New game has an empty inventory.
9. **Bad number:** set a field to `NaN`, `flush()` returns `false`, the last good save stays.

A check not run in a browser is NOT CHECKED, never PASS.

## Output format

```markdown
# Save report: <game name>
Keys: <key: what> | Version: <old → new> | Existing players: yes / no / unknown
Saved: <fields> | Rebuilt on load: <fields>

## Risks found
| # | File:line | Pattern | Effect | Fixed |

## Merge rules
| Field | Rule |

## Checks
| # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- All games on the game domain share storage: prefix keys with the game id.
- Cloud save is `AI5.saves` (setup in `ai5-platform-ready`). Its options become
  `{ schemaVersion: 3, local: () => save.data, merge: save.join, onMerged: save.adopt }`.
  `join` upgrades both sides first, so an old cloud copy is safe.
- When `initialize` resolves with `res`, call `save.adopt(res.data)`, or wait for the next
  menu if a run is in progress. No `res` means no platform: keep the local save. `null` in `res.data` means this player has no progress: `adopt(null)` starts a
  new game, because the local copy may belong to someone else who used the same computer.
- Use `join`, not the tab rule with `epoch`: a guest who reset and then logs in must not wipe their cloud save.
- After a local `flush()`, send `AI5.saves.save({ data: save.data })` at level end or run
  end. Do not hide its errors with an empty `catch`; log them.
