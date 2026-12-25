---
name: web-game-shop
description: Builds the shop of a browser game, the screen between rounds or waves where players spend the coins they earned, in plain JavaScript without a library or server. Covers upgrades with levels, single things, supplies and things that need others first, showing what a purchase changes in numbers, saying why something cannot be bought, a double click that buys one and not two, holding the button for supplies, taking back instead of "are you sure?", money that grows while the shop is open, mouse, touch, keyboard and gamepad, small screens and long words, saving money and goods in one step, a random test that proves no coin is lost or doubled, and a test of the prices that shows whether there is anything to decide. Use for "add a shop", "upgrade screen between waves", "it bought two", "my coins are gone after reload" or "players buy everything at once". Not for shops with real money, for idle games as a whole (`idle-game-maker`), menus (`web-game-menus`) or moving things in an inventory (`web-game-drag-and-drop`).
---

# Web game shop

A shop is a question: this or that? It is good when the player hesitates for a moment and is glad afterwards. It is bad when nothing can be bought, when everything can be bought, or when nobody can see what a thing does.
And it handles the only thing players really own in your game. **No coin may ever be lost or doubled**, and that is proved here, not hoped.

## When to use

- Players earn something and have nothing to spend it on.
- There is a shop, but it buys twice, forgets, jumps under the finger or bores.

**Not a good fit:** real money. That needs a server, a payment provider and legal rules. And no chests with random contents for bought money: in several countries they fall under gambling law.

## Step 1: what is on sale?

| Kind | Example | `max` | Watch out |
|---|---|---|---|
| Upgrade with levels | Damage, speed | 3 to 10 | Every level must be felt, not only read |
| Single thing | New weapon, magnet | 1 | Changes how one plays. The most exciting kind |
| Supplies | Bombs, extra time | `Infinity` | Something for the last coins |
| Looks | Colour, hat | 1 | No effect on the numbers, says so |

Four to seven rows are enough for a start. **At least two of them should be opposites**: more damage or more life, wide or fast. If all of them are always good, the order is the only question.

```js
// goods.js: what is on sale. value says in numbers what the player gets.
export const GOODS = [
  { id: "basket", icon: "\u{1F9FA}", name: "Wider basket", text: "Catches more", max: 5, price: [15, 40, 90, 180, 320], value: (n) => 60 + 14 * n },
  { id: "speed", icon: "\u{1F45F}", name: "Faster feet", text: "Steps per second", max: 4, price: [20, 55, 120, 240], value: (n) => 260 + 70 * n },
  { id: "gold", icon: "\u{1FA99}", name: "Gold coins", text: "Coins for each catch", max: 3, price: [60, 170, 400], value: (n) => 1 + n },
  { id: "magnet", icon: "\u{1F9F2}", name: "Magnet", text: "Pulls coins from the side", price: 150, needs: { basket: 2 } },
  { id: "clock", icon: "\u23F1", name: "Extra second", text: "Adds a second to the next round", max: Infinity, price: 5 },
];
```

- `value` is the most important line. It gives the number that the game itself uses. The game reads `shop.value("speed")` and has no second table that could differ.
- `needs` keeps things back until others are there. Show them anyway, with what is missing: this is a goal.

## Step 2: the rules

```js
// shop.js: the rules of the shop, without a screen. Money is a whole number. Everything bought stands beside it in one object.
const at = (x, n) => typeof x === "function" ? x(n) : Array.isArray(x) ? x[n] : x;
const whole = (x) => Number.isSafeInteger(x) && x >= 0;

// goods: [{ id, name, max, price, value, needs }]
// max: how often it can be bought, 1 for a single thing, Infinity for supplies | price: number, list or (owned) => number
// value: (owned) => number, what the player gets from it | needs: { otherId: count }
export function createShop(goods, saved) {
  const by = new Map(goods.map((g) => [g.id, g])), ids = (list) => list && [...list].filter((id) => by.has(id)); let s = tidy(goods, saved), undo = [];
  const count = (id) => s.owned[id] ?? 0, price = (g, n = count(g.id)) => Math.round(at(g.price, n));
  function offer(id) {
    const g = by.get(id); if (!g) throw new Error(`shop: "${id}" is not on sale`);
    const n = count(id), missing = Object.entries(g.needs ?? {}).filter(([k, c]) => count(k) < c).map(([k, count]) => ({ id: k, name: by.get(k).name, count }));
    const base = { id, owned: n, max: g.max ?? 1, now: g.value?.(n), next: undefined, price: null, short: 0, missing };
    if (s.stock && !s.stock.includes(id)) return { ...base, state: "away" };
    if (n >= base.max) return { ...base, state: "full" };
    const p = price(g); base.price = p; base.next = g.value?.(n + 1); base.short = Math.max(0, p - s.money);
    return { ...base, state: missing.length ? "locked" : base.short ? "short" : "buy" };
  }
  return {
    goods, offer, get money() { return s.money; }, count, value: (id) => by.get(id).value(count(id)),
    // seen: the price the player had in front of them. If it is another one by now, nothing is bought.
    buy(id, seen) {
      const o = offer(id);
      if (o.state !== "buy") return { ok: false, why: o.state, ...o };
      if (seen !== undefined && seen !== o.price) return { ok: false, why: "changed", ...o };
      s.money -= o.price; s.owned[id] = o.owned + 1; undo.push({ id, paid: o.price });
      return { ok: true, id, paid: o.price, owned: s.owned[id] };
    },
    earn(n) { if (!whole(n)) throw new Error("shop: earn needs a whole number from 0 up, not " + n); s.money = Math.min(Number.MAX_SAFE_INTEGER, s.money + n); },
    // supplies are used up in the game
    use(id) { if (!count(id)) return false; s.owned[id]--; undo = undo.filter((u) => u.id !== id); return true; },
    // Only these are on sale this time. Without a list: everything. It is saved too, or people would load the page again until they like the offer.
    stock(list) { const l = ids(list); if (l) s.stock = l; else delete s.stock; undo = []; },
    // A new round that starts from nothing, or another save. The screen stays as it is.
    load(saved) { s = tidy(goods, saved); undo = []; },
    // Taking back, last one first, for the full price. Until close() is called.
    get last() { return undo.at(-1) ?? null; },
    undo() { const u = undo.pop(); if (!u) return null; s.owned[u.id]--; s.money += u.paid; return u; },
    close() { undo = []; },
    save: () => ({ ...s, owned: { ...s.owned } }),          // one object, saved with one write
  };
}

// Takes whatever lies in the storage and makes something valid of it.
export function tidy(goods, saved) {
  const owned = {}; for (const g of goods) { const n = saved?.owned?.[g.id]; if (whole(n) && n > 0) owned[g.id] = Math.min(n, g.max ?? 1); }
  const was = Array.isArray(saved?.stock) && saved.stock, stock = was && was.filter((id) => goods.some((g) => g.id === id));
  return { money: whole(saved?.money) ? saved.money : 0, owned, ...(stock && (stock.length || !was.length) && { stock }) };
}

// Mistakes in the list itself. Call it in a test, not in the game.
export function checkGoods(goods) {
  const bad = [], ids = new Set(goods.map((g) => g.id)); if (ids.size < goods.length) bad.push("an id is there twice");
  for (const g of goods) {
    const max = g.max ?? 1, last = Math.min(max, 200); let before = 0;
    for (let n = 0; n < last; n++) {
      const p = Math.round(at(g.price, n));
      if (!whole(p) || p === 0) { bad.push(`${g.id}: price ${p} for number ${n + 1}`); break; }
      if (p < before) { bad.push(`${g.id}: number ${n + 1} is cheaper than the one before`); break; } before = p;
      if (g.value && max !== Infinity && g.value(n + 1) === g.value(n)) { bad.push(`${g.id}: number ${n + 1} changes nothing`); break; }
    }
    for (const [k, c] of Object.entries(g.needs ?? {})) if (!ids.has(k)) bad.push(`${g.id} needs "${k}", which does not exist`); else if (c > (goods.find((x) => x.id === k).max ?? 1)) bad.push(`${g.id} needs more of ${k} than there are`);
  }
  const open = new Set(); for (let more = true; more;) { more = false; for (const g of goods) if (!open.has(g.id) && Object.keys(g.needs ?? {}).every((k) => open.has(k))) { open.add(g.id); more = true; } }
  for (const g of goods) if (!open.has(g.id)) bad.push(`${g.id} can never be unlocked`);
  return bad;
}
```

- **Whole numbers only.** With 0.1 coins there comes a day when 0.30000000000000004 is on the screen. Count in the smallest unit.
- **`buy(id, seen)` gets the price that stood on the button.** If it is another one by now, nothing happens. So nobody ever pays something they have not seen.
- **`undo` instead of "are you sure?".** A question before every purchase is annoying after the third time. Taking back costs nothing until the shop is closed, and then it is over: otherwise people play with borrowed upgrades.
- **Not everything every time:** `shop.stock(["tnt", "boots", "map"])` before opening puts only these on sale. It is saved with the money, so loading the page again does not bring a new offer.
- **Things that last one round:** `max: 1`, and in `onClose` use them up: `if (shop.use("boots")) fast = true`. Until then they can still be taken back.
- **Prices that rise with the level:** `price: () => 75 + 10 * level`. Set `level` before the shop opens, not while it is open.
- **A new run that starts from nothing:** `shop.load()`. The screen stays.
- Selling for less than the price is left out on purpose. If you want it, `use(id)` and `earn(price)`, and check that nobody earns by buying and selling.
- `tidy` repairs whatever lies in the storage. Things that are no longer on sale disappear. If players paid for them, give the price back when you take something out.

## Step 3: the screen

```js
// shopview.js: the screen of the shop. Builds every row once and afterwards only changes what is different.
const EN = {
  title: "Shop", close: "Go on", undo: "Take back", owned: "Owned", full: "Maximum", money: (n) => `${n} coins`, price: (n) => `${n}`, count: (n) => `${n} in stock`,
  short: (n) => `${n} short`, needs: (list) => "Needs " + list.map((x) => x.name + (x.count > 1 ? " " + x.count : "")).join(", "),
  buy: (name, price) => `Buy ${name} for ${price}`, bought: (name, left) => `${name} bought. ${left} left.`, back: (name, left) => `${name} taken back. ${left} left.`,
};
const make = (tag, cls, ...kids) => { const e = document.createElement(tag); if (cls) e.className = cls; e.append(...kids); return e; };
const put = (e, text) => { if (e.textContent !== text) e.textContent = text; };                   // no write, no work for the browser

// "6 per second", "8 per second": the unit once is enough, and it fits on a phone
const change = (a, b) => { const unit = /[^\d]*$/; return `${a.match(unit)[0] === b.match(unit)[0] ? a.replace(unit, "") : a} \u2192 ${b}`; };

export function createShopView(shop, { root = document.body, words = {}, onBuy = () => {}, onClose = () => {}, extra = null, number = (n) => n.toLocaleString("en").replaceAll(",", " "), show = (id, v) => String(v), guard = 300 } = {}) {
  const w = { ...EN, ...words }, rows = new Map(), money = make("strong", "shop-money"), say = make("p", "shop-say"), list = make("ul", "shop-list"), body = make("div", "shop-body", ...(extra ? [extra] : []), list);
  const undo = make("button", "shop-undo", w.undo), close = make("button", "shop-close", w.close), title = make("h2", "", w.title), box = make("dialog", "shop", make("header", "", title, money), body, make("footer", "", undo, close), say);
  undo.type = close.type = "button"; say.setAttribute("role", "status"); title.id = "shop-title"; box.setAttribute("aria-labelledby", title.id);
  for (const g of shop.goods) {
    const name = make("strong", "shop-name", g.name), level = make("span", "shop-level"), text = make("span", "shop-text", g.text ?? ""), effect = make("span", "shop-effect"), price = make("span", "shop-price"), note = make("span", "shop-note");
    const button = make("button", "shop-buy", price, note); button.type = "button"; button.dataset.id = g.id;
    const li = make("li", "", make("div", "shop-info", make("div", "shop-head", name, level), text, effect), button); if (g.icon) li.prepend(make("span", "shop-icon", g.icon)); li.querySelector(".shop-icon")?.setAttribute("aria-hidden", "true");
    list.append(li); rows.set(g.id, { g, li, button, level, effect, price, note, shown: null, since: -1e9 });
  }
  root.append(box);

  function refresh() {                                              // may be called every frame
    put(money, w.money(number(shop.money)));
    for (const r of rows.values()) {
      const o = shop.offer(r.g.id), full = o.state === "full", v = (x) => show(r.g.id, x);
      const away = o.state === "away"; if (r.li.hidden !== away) r.li.hidden = away; if (away) { r.shown = null; continue; }
      if (r.shown !== null && o.price !== r.shown) r.since = performance.now();                    // another price: a short rest for this button
      r.shown = o.price ?? -1; if (r.li.dataset.state !== o.state) r.li.dataset.state = o.state;
      put(r.level, full && o.max === 1 ? "" : o.max === Infinity ? w.count(o.owned) : o.max > 1 ? `${o.owned}/${o.max}` : "");
      put(r.effect, o.now === undefined ? "" : full ? v(o.now) : change(v(o.now), v(o.next)));
      put(r.price, full ? (o.max === 1 ? w.owned : w.full) : w.price(number(o.price)));
      put(r.note, o.state === "locked" ? w.needs(o.missing) : o.state === "short" ? w.short(number(o.short)) : "");
      const off = String(o.state !== "buy"); if (r.button.getAttribute("aria-disabled") !== off) r.button.setAttribute("aria-disabled", off);
      const label = [full ? `${r.g.name}: ${r.price.textContent}` : w.buy(r.g.name, r.price.textContent), r.effect.textContent, r.note.textContent].filter(Boolean).join(". ");
      if (r.button.getAttribute("aria-label") !== label) r.button.setAttribute("aria-label", label);
    }
    const off = String(!shop.last); if (undo.getAttribute("aria-disabled") !== off) undo.setAttribute("aria-disabled", off);
  }
  const flash = (e, cls) => { e.classList.remove(cls); void e.offsetWidth; e.classList.add(cls); };
  function press(id, fast) {
    const r = rows.get(id); if (!fast && performance.now() - r.since < guard) return false;         // a double click buys one, not two
    const res = shop.buy(id, r.shown); refresh();
    if (!res.ok) { if (!fast) { flash(r.li, "no"); put(say, r.note.textContent || r.price.textContent); } return false; }
    flash(r.li, "yes"); put(say, w.bought(r.g.name, w.money(number(shop.money)))); onBuy(res, shop.save()); return true;
  }

  // Holding the button: after half a second one after the other, but only for things one buys many of.
  let timer = 0, holding = false; const stop = () => { clearTimeout(timer); timer = 0; };
  list.addEventListener("pointerdown", (e) => {
    const b = e.target.closest(".shop-buy"); holding = false; stop(); if (!b || e.button) return; const r = rows.get(b.dataset.id); if ((r.g.max ?? 1) < 20) return;
    timer = setTimeout(function again() { holding = true; timer = press(b.dataset.id, true) ? setTimeout(again, 110) : 0; }, 500);
  });
  for (const e of ["pointerup", "pointercancel", "blur"]) addEventListener(e, stop);
  list.addEventListener("pointerout", (e) => { if (e.target.closest(".shop-buy") && !e.relatedTarget?.closest?.(".shop-buy")) stop(); });
  list.addEventListener("contextmenu", (e) => e.preventDefault());
  list.addEventListener("click", (e) => { const b = e.target.closest(".shop-buy"); if (!b) return; if (holding && e.detail) { holding = false; return; } press(b.dataset.id); });
  undo.onclick = () => { const u = shop.undo(); refresh(); if (!u) return; put(say, w.back(rows.get(u.id).g.name, w.money(number(shop.money)))); onBuy({ ok: true, undone: true, ...u }, shop.save()); };

  const buttons = () => [...rows.values()].filter((r) => !r.li.hidden).map((r) => r.button).concat(undo, close);
  function move(d) { const all = buttons(), i = all.indexOf(document.activeElement), next = all[Math.min(all.length - 1, Math.max(0, i + d))]; next.focus(); next.scrollIntoView({ block: "nearest" }); }
  box.addEventListener("keydown", (e) => {
    e.stopPropagation();                                            // the game behind must not hear it
    if (e.key === "ArrowDown" || e.key === "ArrowRight") { move(1); e.preventDefault(); } else if (e.key === "ArrowUp" || e.key === "ArrowLeft") { move(-1); e.preventDefault(); }
    else if (e.repeat && (e.key === "Enter" || e.key === " ")) e.preventDefault();                  // a held key buys once
  });
  let pad = {}, seen = false; function pads() {
    if (!box.open) return; const p = [...(navigator.getGamepads?.() ?? [])].find(Boolean), b = (i) => !!p?.buttons[i]?.pressed, y = p?.axes[1] ?? 0, now = { up: b(12) || y < -0.6, down: b(13) || y > 0.6, a: b(0), b: b(1) };
    if (seen) { if (now.down && !pad.down) move(1); if (now.up && !pad.up) move(-1); if (now.a && !pad.a) document.activeElement?.click(); if (now.b && !pad.b) hide(); }   // what was held when it opened does not count
    pad = now; seen = true; requestAnimationFrame(pads);
  }
  function hide() { if (!box.open) return; stop(); box.close(); shop.close(); onClose(shop.save()); }
  close.onclick = hide; box.addEventListener("cancel", (e) => { e.preventDefault(); hide(); });
  return {
    refresh, get open() { return box.open; }, close: hide,
    show() { if (box.open) return; put(say, ""); refresh(); for (const r of rows.values()) r.since = -1e9; box.showModal(); body.scrollTop = 0; ([...rows.values()].find((r) => r.li.dataset.state === "buy")?.button ?? close).focus(); seen = false; pads(); },
    destroy() { stop(); box.remove(); for (const e of ["pointerup", "pointercancel", "blur"]) removeEventListener(e, stop); },
  };
}
```

- **Rows are built once and then only changed.** If the list is built anew after every purchase, the focus is gone, the list jumps to the top, and a tap that has begun hits nothing.
- **What cannot be bought stays a button**, only pale, and says why: "45 short", "Needs Wider basket 2". A really disabled button gives no answer, and the keyboard cannot reach it.
- **A double click buys one.** After every purchase the price is another one, and for 0.3 s the button does not take it. For supplies, holding the button buys one after the other.
- `refresh()` may run in every frame while money keeps coming in. If nothing is different it writes nothing.
- `words` takes the texts for other languages, `show(id, value)` the numbers with their unit, `number` the way big numbers are written.
- `extra` takes an element of your own above the list, such as the shopkeeper or the goal of the next level. It scrolls along. `icon` may be a text or an element, for example an `<img>`.
- `onBuy` comes after every purchase, also after taking back. Save there.

## Step 4: put it in

The page with the look of the shop, and a small game around it:

```html
<!DOCTYPE html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Coin rain</title>
<style>
  html, body { margin: 0; height: 100%; background: #10261f; color: #fff; font: 16px system-ui, sans-serif; overflow: hidden; }
  canvas { display: block; width: 100%; height: 100%; touch-action: none; }

  .shop { box-sizing: border-box; margin: auto; width: min(560px, 100vw - 16px); max-width: none; max-height: calc(100dvh - 16px); padding: 0; border: 0; border-radius: 12px; background: var(--paper); color: var(--ink); line-height: 1.35; overflow: hidden; touch-action: manipulation; user-select: none; -webkit-user-select: none; }
  .shop[open] { display: flex; flex-direction: column; }
  .shop::backdrop { background: #000a; }
  .shop header, .shop footer { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 10px 14px; flex: none; }
  .shop header { background: var(--head); color: var(--on); }
  .shop h2 { margin: 0; font-size: 1.15rem; }
  .shop-money { font-variant-numeric: tabular-nums; }
  .shop-body { overflow-y: auto; overscroll-behavior: contain; flex: 1 1 auto; min-height: 0; }
  .shop-list { list-style: none; margin: 0; padding: 0 14px; }
  .shop-list li[hidden] { display: none; }
  .shop { --paper: #f6f3ea; --ink: #1d1a14; --soft: #5a5343; --line: #d8d1bd; --head: #1f4d3d; --go: #1f6b50; --on: #fff; --off: #ded8c8; --off-ink: #4d4738; --yes: #0b7a4b; --buy: 116px; }
  .shop-list li { display: grid; grid-template-columns: auto minmax(0, 1fr) var(--buy); gap: 12px; align-items: center; padding: 10px 0; border-bottom: 1px solid var(--line); }
  .shop-list li:not(:has(.shop-icon)) { grid-template-columns: minmax(0, 1fr) var(--buy); }
  .shop-icon { font-size: 1.6rem; width: 2rem; text-align: center; }
  .shop-icon > * { display: block; width: 100%; height: auto; }
  .shop-info { display: grid; gap: 2px; min-width: 0; overflow-wrap: anywhere; hyphens: auto; }
  .shop-head { display: flex; flex-wrap: wrap; gap: 0 8px; align-items: baseline; }
  .shop-level, .shop-text { font-size: 0.875rem; color: var(--soft); }
  .shop-effect { font-variant-numeric: tabular-nums; min-height: 1.3em; }
  .shop button { all: unset; box-sizing: border-box; min-height: 48px; border-radius: 8px; padding: 4px 10px; background: var(--go); color: var(--on); text-align: center; cursor: pointer; }   /* unset: a game often has its own rules for buttons in a dialog */
  .shop .shop-buy { display: grid; align-content: center; justify-items: center; width: var(--buy); overflow-wrap: anywhere; }
  .shop-price { font-weight: 700; font-variant-numeric: tabular-nums; }
  .shop-note { font-size: 0.8125rem; line-height: 1.2; }
  .shop-note:empty { display: none; }
  .shop button[aria-disabled="true"] { background: var(--off); color: var(--off-ink); cursor: default; }
  .shop button:focus-visible { outline: 3px solid #d9480f; outline-offset: 2px; }
  .shop .shop-say { flex: none; margin: 0; color: inherit; padding: 0 14px 10px; min-height: 1.3em; font-size: 0.875rem; }
  .shop li.yes .shop-effect { animation: yes 0.5s; } .shop li.no .shop-note { animation: no 0.25s; }
  @media (max-width: 400px) { .shop { --buy: 96px; } .shop-list { padding: 0 10px; } .shop-list li { gap: 8px; } .shop-icon { font-size: 1.25rem; width: 1.5rem; } }
  @keyframes yes { from { color: var(--yes); transform: translateX(6px); } } @keyframes no { 30% { transform: translateX(-4px); } 60% { transform: translateX(4px); } }
  @media (prefers-reduced-motion: reduce) { .shop li { animation: none !important; } .shop li * { animation: none !important; } }
</style>
<canvas id="view"></canvas>
<script type="module" src="game.js"></script>
</html>
```

```js
// game.js: catch coins for 15 seconds, then shop. Mouse, finger or arrow keys.
import { createShop } from "./shop.js";
import { createShopView } from "./shopview.js";
import { GOODS } from "./goods.js";

const KEY = "coin-rain:shop", read = () => { try { return JSON.parse(localStorage.getItem(KEY)); } catch { return null; } };
const write = (data) => { try { localStorage.setItem(KEY, JSON.stringify(data)); } catch { /* no storage: the round still counts until the page is closed */ } };
const view = document.getElementById("view"), g = view.getContext("2d"), W = 640, H = 360;
export const shop = createShop(GOODS, read());
const show = { basket: (v) => `${v} px`, speed: (v) => `${v}`, gold: (v) => `${v}` };
export const screen = createShopView(shop, { show: (id, v) => show[id]?.(v) ?? String(v), onBuy: (_, data) => write(data), onClose: (data) => { write(data); start(); } });

let x, target, coins, time, got, next, running = false; const held = new Set();
function start() { let extra = 0; while (extra < 10 && shop.use("clock")) extra++; write(shop.save()); x = target = W / 2; coins = []; time = 15 + extra; got = 0; next = 0; held.clear(); running = true; }
function end() { running = false; shop.earn(got); write(shop.save()); screen.show(); }              // the money is safe before the shop opens
const point = (e) => { const r = view.getBoundingClientRect(); target = (e.clientX - r.left) / r.width * W; };
view.onpointermove = view.onpointerdown = point;
addEventListener("keydown", (e) => { if (e.key.startsWith("Arrow")) held.add(e.key); }); addEventListener("keyup", (e) => held.delete(e.key));
function step(dt) {
  const wide = shop.value("basket"), fast = shop.value("speed") * dt, dir = held.has("ArrowRight") - held.has("ArrowLeft"); if (dir) target = x + dir * fast;
  x = Math.min(W, Math.max(0, x + Math.max(-fast, Math.min(fast, target - x)))); time -= dt; next -= dt;
  if (next <= 0) { next = 0.35; coins.push({ x: 20 + Math.random() * (W - 40), y: -10 }); }
  for (const c of coins) { c.y += 190 * dt; if (shop.count("magnet") && c.y > H * 0.4) c.x += Math.sign(x - c.x) * 45 * dt; if (c.y > H - 26 && c.y < H - 6 && Math.abs(c.x - x) < wide / 2 + 6) { c.y = 1e4; got += shop.value("gold"); } }
  coins = coins.filter((c) => c.y < H + 20); if (time <= 0) end();
}
function draw() {
  if (view.width !== innerWidth || view.height !== innerHeight) { view.width = innerWidth; view.height = innerHeight; }
  g.setTransform(1, 0, 0, 1, 0, 0); g.clearRect(0, 0, view.width, view.height); g.setTransform(view.width / W, 0, 0, view.height / H, 0, 0);
  g.fillStyle = "#ffd43b"; for (const c of coins) { g.beginPath(); g.ellipse(c.x, c.y, 8, 8, 0, 0, 7); g.fill(); }
  g.fillStyle = "#e8b27a"; const wide = shop.value("basket"); g.fillRect(x - wide / 2, H - 22, wide, 16);
  g.fillStyle = "#fff"; g.font = "18px system-ui"; g.fillText(`${Math.max(0, Math.ceil(time))} s   ${got} caught   ${shop.money} saved`, 12, 26);
}
start(); let last = performance.now();
requestAnimationFrame(function frame(now) { const dt = Math.min(0.05, (now - last) / 1000); last = now; if (running) step(dt); draw(); requestAnimationFrame(frame); });
```

- **Pay out and save first, then open the shop.** Whoever closes the tab in the shop has their coins.
- **Money and goods are saved together with one write.** Two entries can drift apart, and then somebody has paid and has nothing.
- The game must stand still while the shop is open. `showModal` keeps clicks away from it, `stopPropagation` the keys.
- When the shop closes, start with no key held, or the character runs off by itself.
- **An existing game** often has the money as a loose number in many places. Look for all of them, let `shop.money` be the only one, and replace each `coins += 5` with `shop.earn(5)`. Old saves: read the old number once and give it to `createShop` as `{ money }`. If it is a field of an object, one line catches them all: `Object.defineProperty(game, "money", { get: () => shop.money, set: (v) => shop.earn(v - shop.money) })`. Setting it lower then throws, which shows you the places that spend; for a new run use `shop.load()`.
- **Its look:** change the colours in the second `.shop` line of the style. `all: unset` keeps the game's own rules for buttons away.
- **Its state:** while the shop is open the game is neither running nor paused. Give it a state of its own, or a pause menu that opens by itself, or by the Start button of the gamepad, lies over the shop.
- Show the effect in the game at once: the wider basket is wider in the first second of the next round.

## Step 5: prices that leave a choice

```js
// choices.js: is there anything to decide in this shop? Run in Node after every change of a price.
import { createShop, checkGoods } from "./shop.js";

// Supplies (max: Infinity) can always be bought, so only the lasting things count here.
// income: (visit) => money earned before this visit, visit from 1 | players: how many different tastes are tried
// before: (shop, visit, random) => what the game does before it opens: shop.stock(...), using up what lasted one round, prices that follow the level
export function choices(goods, income, { visits = 12, players = 200, random = Math.random, before = () => {} } = {}) {
  const rows = Array.from({ length: visits }, (_, i) => ({ visit: i + 1, income: income(i + 1), can: 0, bought: 0, left: 0, nothing: 0, all: 0, out: 0 }));
  const lasting = goods.filter((g) => g.max !== Infinity), judged = lasting.length ? lasting : goods;
  for (let p = 0; p < players; p++) {
    const shop = createShop(goods), thrift = random();                               // some spend at once, some save up for the dear things
    for (const r of rows) {
      shop.earn(r.income); before(shop, r.visit, random); const open = judged.map((g) => shop.offer(g.id)).filter((o) => o.state !== "full" && o.state !== "locked" && o.state !== "away"), can = open.filter((o) => o.state === "buy");
      r.can += can.length / players; if (!open.length) r.out += 1 / players; else if (!can.length) r.nothing += 1 / players; if (open.length > 1 && can.length === open.length && open.reduce((a, o) => a + o.price, 0) <= shop.money) r.all += 1 / players;
      const wish = random() < thrift ? [...open].sort((a, b) => b.price - a.price)[0] : null;      // saving for this one
      if (!wish || wish.state === "buy") for (let i = 0; i < 50; i++) {
        const now = judged.map((g) => shop.offer(g.id)).filter((o) => o.state === "buy"); if (!now.length) break;
        shop.buy((i === 0 && wish ? wish : now[Math.floor(random() * now.length)]).id); r.bought += 1 / players;
      }
      r.left += shop.money / players;
    }
  }
  const advice = [...checkGoods(goods)], pc = (x) => Math.round(x * 100) + " %";
  if (rows[0].nothing > 0.5) advice.push("first visit: nothing can be bought. Make one thing cheaper or start with some money");
  for (const r of rows.slice(1)) if (r.nothing > 0.6) advice.push(`visit ${r.visit}: ${pc(r.nothing)} can buy nothing`);
  for (const r of rows) if (r.all > 0.5) advice.push(`visit ${r.visit}: ${pc(r.all)} can buy everything on sale, nothing to decide`);
  const done = rows.findIndex((r) => r.out > 0.5); if (done >= 0) advice.push(`from visit ${done + 1} on most players own everything, and their money is worth nothing`);
  return { rows: rows.map((r) => ({ visit: r.visit, income: r.income, "can buy": +r.can.toFixed(1), bought: +r.bought.toFixed(1), left: Math.round(r.left), "buys nothing": pc(r.nothing), "buys all": pc(r.all), "sold out": pc(r.out) })), advice };
}
```

```js
// shoptest.js: node shoptest.js. A thousand careless players try to break the shop.
import { createShop, checkGoods, tidy } from "./shop.js";
import { choices } from "./choices.js";
import { GOODS } from "./goods.js";

const pick = (a) => a[Math.floor(Math.random() * a.length)]; let faults = 0; const must = (c, text) => { if (!c) { faults++; if (faults < 10) console.log("FAULT", text); } };
for (let p = 0; p < 1000; p++) {
  let shop = createShop(GOODS), earned = 0, spent = 0, log = [];                       // log: what was bought since the shop opened
  for (let i = 0; i < 200; i++) {
    const g = pick(GOODS), before = JSON.stringify(shop.save()), what = Math.random();
    if (what < 0.2) { const n = Math.floor(Math.random() * 80); shop.earn(n); earned += n; }
    else if (what < 0.7) {
      const o = shop.offer(g.id), old = Math.random() < 0.1, r = shop.buy(g.id, old ? (o.price ?? 0) + 1 : o.price);
      must(r.ok === (o.state === "buy" && !old), `${g.id}: offered as ${o.state}, but buying gave ${r.ok}`);
      if (r.ok) { must(r.paid === o.price, `${g.id}: paid ${r.paid}, shown ${o.price}`); spent += r.paid; log.push(r); } else must(JSON.stringify(shop.save()) === before, `${g.id}: refused, but something changed`);
    } else if (what < 0.8) { const u = shop.undo(), l = log.pop(); must((u?.id ?? null) === (l?.id ?? null) && (u?.paid ?? 0) === (l?.paid ?? 0), "taken back something else than bought last"); spent -= u?.paid ?? 0; }
    else if (what < 0.9) { if (shop.use(g.id)) log = log.filter((l) => l.id !== g.id); }
    else if (what < 0.94) { shop.close(); log = []; }
    else if (what < 0.96) { const some = Math.random() < 0.4 ? undefined : GOODS.filter(() => Math.random() < 0.5).map((g) => g.id); shop.stock(some); log = []; for (const g of GOODS) must((shop.offer(g.id).state === "away") === !(some?.includes(g.id) ?? true), `${g.id}: on sale or not, against the list`); }
    else { shop = createShop(GOODS, JSON.parse(JSON.stringify(shop.save()))); log = []; }  // page loaded again
    must(shop.money === earned - spent && shop.money >= 0, `money: ${shop.money} instead of ${earned - spent}`);
    for (const g of GOODS) must(shop.count(g.id) >= 0 && shop.count(g.id) <= (g.max ?? 1), `${g.id}: owns ${shop.count(g.id)}`);
  }
}
for (const junk of [null, 5, "x", [], { money: -3 }, { money: NaN, owned: null }, { money: "99", owned: { basket: 99, gone: 2, speed: -1, gold: 1.5 } }]) { const t = tidy(GOODS, junk); must(t.money === 0 && (t.owned.basket ?? 0) <= 5 && !t.owned.gone && !t.owned.speed && !t.owned.gold, "bad save not repaired: " + JSON.stringify(junk)); }
console.log(faults ? faults + " faults" : "rules: no fault"); console.log("goods:", checkGoods(GOODS).join("; ") || "no mistake");
const { rows, advice } = choices(GOODS, (visit) => 18 + 9 * visit); console.table(rows); console.log(advice.join("\n") || "every visit has something to decide");
```

First it lets a thousand careless players buy, take back, use up and reload at random, and counts every coin. Then two hundred players with different tastes go shopping twelve times:

```text
visit  income  can buy  bought  left  buys nothing  buys all
1      27      2        0.5     19    0 %           0 %
7      81      1.4      0.4     81    42 %          0 %
```

- **`income` has to be measured, not guessed.** Play five rounds and write down what a middling round brings. If the rules run without a screen, let a program play sixty.
- **`before`** repeats what the game does before opening: `before: (shop, visit, random) => { for (const g of goods) shop.use(g.id); level = visit; shop.stock(...); }`.
- **If the money is also the goal** ("reach 1550 to go on"), "can buy everything" is no fault: whoever spends is farther from the goal. The question is then whether a thing brings in more than it costs, and that this test does not see.
- **The first visit:** at least one thing can be bought, better two, but not all.
- **"Buys nothing" twice in a row** is a visit for nothing. Make something cheaper, add supplies, or open the shop only every second round.
- **"Can buy everything"**: nothing to decide. Raise the prices or add something dear that people save for.
- A good start for levels: each one costs 2 to 2.5 times the one before, as long as the income grows as well.
- **"Own everything"** too early: money is worth nothing from then on. More levels, looks, or the game ends about there.

The numbers show whether there is a choice, not whether it is a fun one. That is seen by watching somebody: do they hesitate?

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Bought two instead of one | Double click, or Enter held down | `guard` and `e.repeat`, step 3 |
| Coins gone after loading | Saved only at the end of the round | Save in `onBuy` and before the shop opens |
| Upgrade there, but no effect | The game has its own copy of the number | Read `shop.value(id)` |
| Focus gone after buying | List built anew, or button really disabled | Change the row, `aria-disabled` |
| List scrolls back to the top | The same | The same |
| Rows jump when buying | The text gets longer, or the arrow comes from another font | A fixed width for the button, short numbers with `show`, a fixed `line-height` |
| Buttons stretched, text to the left | The game has rules for `dialog button` | `all: unset` as in step 4 |
| Everybody buys the same | One thing is much better | `game-balance` |
| Nobody buys | Nobody knows what it does | A number before and after, step 1 |

## Verification

1. **`node shoptest.js`:** no fault, no mistake in the list.
2. **Break it on purpose:** give back one coin too many in `undo`. The test must report it at once.
3. **Double click, Enter held for two seconds, holding supplies:** one, one, several until you let go.
4. **Close the tab in the open shop and come back:** coins and goods are both there.
5. **Too dear, locked, bought out:** each says so, and no coin moves.
6. **Only keyboard, only gamepad, only finger:** buy, take back, go on. The button that opened the shop does not buy at once.
7. **Money grows while the shop is open:** a slow press on a button still counts, the focus stays.
8. **320 x 480, 640 x 320, large font, the longest words of your languages:** nothing cut off, "Go on" always visible, no row changes its height when buying.
9. **Storage refused or filled with nonsense:** the shop works and starts at 0.
10. **Somebody played three rounds** and could say why they bought what they bought. NOT CHECKED if nobody did.

## Output format

```markdown
# Shop: <game>
| Thing | Kind | Prices | Changes | Needs |
|---|---|---|---|---|
Income measured: <coins per round, how many rounds played> | Opens: <when>
shoptest: <n> faults | First visit: can buy <n> of <n> | Visits with nothing to buy: <...> | Everything owned from visit: <...>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- Coins of the game only. No payment inside the game, no links to one.
- Put the name of the game in front of the storage key, all games there share one storage.
- Cloud save: hand over the one object from `shop.save()`. If two devices differ, let the player choose, never add both together (`web-game-save`).
- Coins in the browser can be changed by anyone. Do not use them for a leaderboard (`game-security`).
