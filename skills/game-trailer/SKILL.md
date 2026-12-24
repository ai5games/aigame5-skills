---
name: game-trailer
description: Makes a trailer of 10 to 30 seconds for a browser game out of the game itself, as an MP4 with sound, inside the browser and without video software, a service or any package. Covers choosing the moments, a clock that runs the game frame by frame so that nothing stutters even on a slow computer, replaying one good round exactly, cutting, captions, the wide and the upright format, a soundtrack that fits the cuts, file size limits, and checks for black pictures, standstill, wrong length and silence. Use for "make a trailer", "I need a gameplay video", "a clip for social media", "the recording stutters" or "turn this into a vertical video". Not for the cover and screenshots (`game-store-art`), and not for cutscenes inside the game.
---

# Game trailer

A trailer answers one question: what would I be doing in this game? Most people decide in the first three seconds, with the sound
off, on a phone. So show play at once, in large pictures, and stop before it gets long.

## When to use

- A post, a store page or a message needs a moving picture of the game.
- A screen recording stutters, is blurred, shows the browser or has the wrong shape.

**Not a good fit:** the game has no moment worth ten seconds yet (`first-minute-onboarding`, `game-balance` first), or it is only text.

## Ground rules

1. **Only real play.** Nothing that the game does not have, no faked numbers of players, no invented quotes.
2. A prepared start (late level, all weapons) is fine when players can get there. Say so in the report.
3. Music, fonts and pictures need rights that cover advertising, not only use in the game.
4. No names, messages or faces of real players without their consent.

## Step 1: the list of shots

| Seconds | Shot | Caption |
|---|---|---|
| 0 to 3 | The main action at its liveliest. No logo, no fade-in, no menu | none, or at most four words |
| 3 to 7 | The one thing that other games do not have | what it is |
| 7 to 12 | Another place, enemy or tool; clearly different colours | |
| 12 to 16 | It gets out of hand: many enemies, a chain, a narrow escape | |
| 16 to 19 | Title and where to play | name, address |

One shot lasts 1.5 to 4 seconds. Cut while something moves, not after it has come to rest. 15 to 20 seconds in all; 30 only for a game with a lot to show.
Everything has to make sense without sound.

## Step 2: a clock of its own

Recording live means that every hiccup is in the video. Instead the game gets a clock that only moves when the film wants it to. The game itself stays unchanged.

```js
// clock.js: a classic script, the first one in a copy of the page:  <script src="clock.js"></script>
(() => {
  const real = { raf: requestAnimationFrame.bind(window), timeout: setTimeout.bind(window) }, D = Date, born = 1.7e12, STEP = 1000 / 60;
  let now = 0, step = 0, n = 0, seed = 7, frames = new Map(), log = null, replay = null; const timers = new Map(), hits = [];
  performance.now = () => now; window.Date = class extends D { constructor(...a) { if (a.length) super(...a); else super(born + now); } static now() { return Math.floor(born + now); } };
  Math.random = () => { seed = (seed + 0x6d2b79f5) | 0; let t = Math.imul(seed ^ (seed >>> 15), 1 | seed); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
  window.requestAnimationFrame = (f) => (frames.set(++n, f), n); window.cancelAnimationFrame = (id) => frames.delete(id);
  const timer = (every) => (f, ms = 0, ...a) => { ms = Math.max(1, +ms || 0); timers.set(++n, { f, a, at: now + ms, every: every && ms }); return n; };
  window.setTimeout = timer(false); window.setInterval = timer(true); window.clearTimeout = window.clearInterval = (id) => timers.delete(id);
  const KINDS = ["keydown", "keyup", "pointerdown", "pointermove", "pointerup", "mousedown", "mousemove", "mouseup", "click"];
  function send([, type, o]) {
    const at = o.x === undefined ? document.activeElement ?? document.body : document.elementFromPoint(o.x, o.y) ?? document.body, init = { ...o, clientX: o.x, clientY: o.y, bubbles: true, cancelable: true, composed: true };
    at.dispatchEvent(type[0] === "k" ? new KeyboardEvent(type, init) : type[0] === "p" ? new PointerEvent(type, { ...init, pointerId: 1, isPrimary: true, pointerType: "mouse" }) : new MouseEvent(type, init));
  }
  const clock = window.filmClock = {
    hits, get now() { return now / 1000; }, get step() { return step; }, hear(name, data) { hits.push({ at: now / 1000, name, data }); },   // the game's sound function calls hear()
    async one() {                                                                            // one step of 1/60 second
      const to = ++step * STEP; while (replay?.length && replay[0][0] < step) send(replay.shift());
      for (;;) { let next = null; for (const [id, t] of timers) if (t.at <= to && (!next || t.at < next[1].at)) next = [id, t]; if (!next) break; const [id, t] = next; now = Math.max(now, t.at); if (t.every) t.at += t.every; else timers.delete(id); if (typeof t.f === "function") t.f(...t.a); await null; }
      now = to; const run = frames; frames = new Map(); for (const f of run.values()) f(now); await null;
    },
    async run(seconds) { for (let i = Math.round(seconds * 60); i > 0; i--) { await clock.one(); if (i % 30 === 0) await new Promise((r) => real.timeout(r)); } },
    async ready(test, limit = 20) { for (let i = 0; !test(); i++) { if (i > limit * 50) throw new Error("the game never got ready"); await new Promise((r) => real.timeout(r, 20)); await clock.one(); } },   // while files load
    live() { log = []; for (const type of KINDS) addEventListener(type, (e) => { if (e.isTrusted && !e.repeat) log.push([step, type, type[0] === "k" ? { key: e.key, code: e.code, keyCode: e.keyCode } : { x: e.clientX, y: e.clientY, button: e.button, buttons: e.buttons }]); }, true);
      const go = async () => { if (!log) return; await clock.one(); real.raf(go); }; real.raf(go); },                         // play by hand, at a fixed step
    stop() { const l = log; log = null; return l; }, play(list) { replay = list.slice(); }, wait: (ms) => new Promise((r) => real.timeout(r, ms)),
  };
})();
```

**One good round, twice the same.** Open the copy, call `filmClock.live()`, play, call `filmClock.stop()` and save what it returns as JSON. Reload with the same stored data, call
`filmClock.play(list)`: the same round again, step by step. A bot that presses keys does as well. On a screen with 120 Hz `live` runs twice as fast: set the screen to 60 Hz.

If the replay leaves the original after a while, something still comes from outside: network, a worker, sound position (`ctx.currentTime`), a video, a CSS animation.
Sound stays off while filming; it is added in step 4.

## Step 3: film, cut, captions

```js
// mp4.js: pictures (H.264) and sound (AAC) into one file that plays everywhere
const join = (parts) => { const out = new Uint8Array(parts.reduce((n, p) => n + p.length, 0)); let at = 0; for (const p of parts) { out.set(p, at); at += p.length; } return out; };
const u32 = (...v) => Uint8Array.from(v.flatMap((x) => [x >>> 24, (x >>> 16) & 255, (x >>> 8) & 255, x & 255])), u16 = (...v) => Uint8Array.from(v.flatMap((x) => [(x >> 8) & 255, x & 255]));
const text = (s) => new TextEncoder().encode(s), zero = (n) => new Uint8Array(n), box = (type, ...p) => { const b = join(p); return join([u32(b.length + 8), text(type), b]); };
const MATRIX = u32(0x10000, 0, 0, 0, 0x10000, 0, 0, 0, 0x40000000);
export function mp4({ width, height, fps, video, avcC, audio }) {                              // video = [{ data, key }], audio = { rate, channels, config, chunks, skip } or null
  const ms = Math.round((video.length / fps) * 1000), tracks = [{ id: 1, scale: fps, each: 1, list: video.map((v) => v.data) }]; if (audio) tracks.push({ id: 2, scale: audio.rate, each: 1024, list: audio.chunks, skip: audio.skip });
  const entry = (t) => t.id === 1
    ? box("avc1", zero(6), u16(1), zero(16), u16(width, height), u32(0x480000, 0x480000, 0), u16(1), zero(32), u16(24, 0xffff), box("avcC", avcC), box("colr", text("nclx"), u16(1, 1, 1), zero(1)))
    : box("mp4a", zero(6), u16(1), zero(8), u16(audio.channels, 16), zero(4), u32(audio.rate * 65536), box("esds", zero(4), Uint8Array.of(3, 23 + audio.config.length, 0, 2, 0, 4, 15 + audio.config.length, 64, 21), zero(11), Uint8Array.of(5, audio.config.length), audio.config, Uint8Array.of(6, 1, 2)));
  const trak = (t, start) => {
    const v = t.id === 1, sizes = t.list.map((d) => d.length), n = sizes.length, keys = v ? video.flatMap((x, i) => (x.key ? [i + 1] : [])) : [];
    return box("trak", box("tkhd", u32(3, 0, 0, t.id, 0, ms, 0, 0), u16(0, 0, v ? 0 : 0x100, 0), MATRIX, u32(v ? width * 65536 : 0, v ? height * 65536 : 0)),
      box("edts", box("elst", u32(0, 1, ms, t.skip ?? 0, 0x10000))),
      box("mdia", box("mdhd", u32(0, 0, 0, t.scale, n * t.each), u16(0x55c4, 0)), box("hdlr", u32(0, 0), text(v ? "vide" : "soun"), zero(12), text(v ? "Video\0" : "Sound\0")),
        box("minf", v ? box("vmhd", u32(1), zero(8)) : box("smhd", zero(8)), box("dinf", box("dref", u32(0, 1), box("url ", u32(1)))),
          box("stbl", box("stsd", u32(0, 1), entry(t)), box("stts", u32(0, 1, n, t.each)), ...(v ? [box("stss", u32(0, keys.length, ...keys))] : []), box("stsc", u32(0, 1, 1, n, 1)), box("stsz", u32(0, 0, n, ...sizes)), box("stco", u32(0, 1, start))))));
  };
  const size = tracks.map((t) => t.list.reduce((n, d) => n + d.length, 0)), head = (at) => join([box("ftyp", text("isom"), u32(512), text("isomiso2avc1mp41")), box("moov", box("mvhd", u32(0, 0, 0, 1000, ms, 0x10000), u16(0x100, 0), zero(8), MATRIX, zero(24), u32(3)), ...tracks.map((t, i) => trak(t, at + (i ? size[0] : 0))))]);
  const at = head(0).length + 8; return new Blob([head(at), u32(size.reduce((a, b) => a + b) + 8), text("mdat"), ...tracks.flatMap((t) => t.list)], { type: "video/mp4" });
}
```

```js
// film.js: shots = [{ from, seconds, text, textAt, focus, zoom, fit, card }]. from = second in the round. They are filmed in the order of the round and cut in the order of the list
import { mp4 } from "./mp4.js";
export function caption(g, W, H, words, middle = H > W ? 0.7 : 0.82) {                                                      // large, inside the part that no app covers with its buttons
  const lines = words.split("\n"), room = W * 0.84; let px = Math.round(Math.min(W, H) * 0.1); const set = () => (g.font = `900 ${px}px system-ui, "Noto Sans CJK TC", sans-serif`); set();
  while (px > 12 && lines.some((l) => g.measureText(l).width > room)) { px -= 2; set(); }
  g.textAlign = "center"; g.textBaseline = "middle"; g.lineJoin = "round"; g.lineWidth = px * 0.22; g.strokeStyle = "#000c"; g.fillStyle = "#fff";
  lines.forEach((l, i) => { const y = H * middle + (i - (lines.length - 1) / 2) * px * 1.15; g.strokeText(l, W / 2, y); g.fillText(l, W / 2, y); }); return px;
}
export function place(g, W, H, pic, { focus = [0.5, 0.5], zoom = 1, fit = "cover" } = {}) {
  const w = pic.videoWidth || pic.naturalWidth || pic.width, h = pic.videoHeight || pic.naturalHeight || pic.height, cover = Math.max(W / w, H / h), k = (fit === "cover" ? cover : Math.min(W / w, H / h)) * zoom; g.fillStyle = "#000"; g.fillRect(0, 0, W, H);
  if (fit !== "cover") { g.save(); g.filter = `blur(${Math.round(W / 40)}px) brightness(0.5)`; g.drawImage(pic, (W - w * cover * 1.1) / 2, (H - h * cover * 1.1) / 2, w * cover * 1.1, h * cover * 1.1); g.restore(); }
  const slide = (size, whole, f) => (whole <= size ? (size - whole) / 2 : Math.min(0, Math.max(size - whole, size / 2 - whole * f)));                 // focus = [0..1, 0..1] stays in the picture
  g.imageSmoothingEnabled = k < 1 || k % 1 !== 0; g.drawImage(pic, slide(W, w * k, focus[0]), slide(H, h * k, focus[1]), w * k, h * k);
}
export async function film({ clock, picture, shots, width = 1280, height = 720, fps = 30, bitrate = 6e6, sound = null, tick = () => {}, progress = () => {} }) {
  if (width % 2 || height % 2 || 60 % fps) throw new Error("width and height must be even, fps 60, 30 or 20");
  const c = new OffscreenCanvas(width, height), g = c.getContext("2d", { alpha: false }), done = shots.map(() => []); let avcC = null, target = null, fail = null;
  const enc = new VideoEncoder({ output: (chunk, meta) => { const data = new Uint8Array(chunk.byteLength); chunk.copyTo(data); if (meta?.decoderConfig?.description) avcC ??= new Uint8Array(meta.decoderConfig.description).slice(); done[Math.floor(chunk.timestamp / 1e9)].push({ data, key: chunk.type === "key" }); }, error: (e) => (fail = e) });
  const config = { codec: Math.max(width, height) > 1280 || fps > 30 ? "avc1.64002a" : "avc1.640028", width, height, bitrate, framerate: fps, avc: { format: "avc" } }; if (!(await VideoEncoder.isConfigSupported(config)).supported) throw new Error("this browser cannot write H.264: use Chrome or Edge"); enc.configure(config);
  const order = shots.map((s, i) => ({ ...s, i })).sort((a, b) => (a.card ? 1 : 0) - (b.card ? 1 : 0) || a.from - b.from); let gone = 0, all = 0; for (const s of order) all += s.seconds;
  for (const s of order) {
    if (!s.card) { if (s.from < clock.now - 0.02) throw new Error(`shot ${s.i + 1} starts before the one filmed earlier has ended`); while (clock.now < s.from - 1 / fps - 1e-6) { await tick(clock); await clock.one(); if (clock.step % 60 === 0) await clock.wait(0); } }
    const n = Math.round(s.seconds * fps); let eye = null; for (let f = 0; f < n; f++) {
      if (s.card) s.card(g, width, height, f / fps); else { for (let k = 0; k < 60 / fps; k++) { await tick(clock); await clock.one(); } const to = typeof s.focus === "function" ? s.focus() : s.focus ?? [0.5, 0.5]; eye = eye ? eye.map((v, i) => v + (to[i] - v) * Math.min(1, 6 / fps)) : to; place(g, width, height, await picture(), { ...s, focus: eye }); }
      if (s.text) caption(g, width, height, s.text, s.textAt ?? (s.card ? 0.5 : undefined));
      const v = new VideoFrame(c, { timestamp: s.i * 1e9 + Math.round((f * 1e6) / fps), duration: Math.round(1e6 / fps) }); enc.encode(v, { keyFrame: f % (fps * 2) === 0 }); v.close();
      while (enc.encodeQueueSize > 8) await clock.wait(1); if (fail) throw fail; progress((gone += 1 / fps) / all);
    }
  }
  await enc.flush(); enc.close(); return mp4({ width, height, fps, video: done.flat(), avcC, audio: sound && (await aac(sound)) });
}
export async function scout({ clock, picture, seconds, tick = () => {}, wide = 160 }) {        // the round once without filming: one small picture for each second, to choose the shots from
  const p0 = await picture(), high = Math.round((wide * p0.height) / p0.width), c = document.createElement("canvas"), g = c.getContext("2d"); c.width = wide * 8; c.height = Math.ceil(seconds / 8) * (high + 16); g.fillRect(0, 0, c.width, c.height); g.fillStyle = "#fff"; g.font = "12px sans-serif";
  for (let i = 0; i < seconds; i++) { for (let k = 0; k < 60; k++) { await tick(clock); await clock.one(); } const x = (i % 8) * wide, y = Math.floor(i / 8) * (high + 16); g.drawImage(await picture(), x, y, wide, high); g.fillText(clock.now.toFixed(1), x + 4, y + high + 12); await clock.wait(0); }
  return c;
}
async function aac(buffer) {                                                                  // every encoder puts some silence in front: measure it with one click, the file then skips it
  const n = 12000, click = new AudioBuffer({ length: 24000, sampleRate: buffer.sampleRate, numberOfChannels: buffer.numberOfChannels }); for (let c = 0; c < click.numberOfChannels; c++) click.getChannelData(c)[n] = 1;
  const test = await encode(click), heard = []; const dec = new AudioDecoder({ output: (a) => { const d = new Float32Array(a.numberOfFrames); a.copyTo(d, { planeIndex: 0, format: "f32-planar" }); heard.push(...d); a.close(); }, error: () => {} });
  dec.configure({ codec: "mp4a.40.2", sampleRate: test.rate, numberOfChannels: test.channels, description: test.config }); test.chunks.forEach((data, i) => dec.decode(new EncodedAudioChunk({ type: "key", timestamp: i * 21333, data }))); await dec.flush(); dec.close();
  let best = 0; heard.forEach((v, i) => { if (Math.abs(v) > Math.abs(heard[best])) best = i; }); return { ...(await encode(buffer)), skip: Math.max(0, best - n) };
}
async function encode(buffer) {
  const chunks = [], rate = buffer.sampleRate, channels = buffer.numberOfChannels; let config = null;
  const enc = new AudioEncoder({ output: (c, meta) => { const d = new Uint8Array(c.byteLength); c.copyTo(d); chunks.push(d); config ??= meta?.decoderConfig?.description && new Uint8Array(meta.decoderConfig.description).slice(); }, error: (e) => { throw e; } });
  const setup = { codec: "mp4a.40.2", sampleRate: rate, numberOfChannels: channels, bitrate: 160000 }; if (!(await AudioEncoder.isConfigSupported(setup)).supported) throw new Error("this browser cannot write AAC: film without sound, or use Chrome on macOS or Windows");
  enc.configure(setup); for (let at = 0; at < buffer.length; at += 4800) { const n = Math.min(4800, buffer.length - at), d = new Float32Array(n * channels); for (let ch = 0; ch < channels; ch++) d.set(buffer.getChannelData(ch).subarray(at, at + n), ch * n); const a = new AudioData({ format: "f32-planar", sampleRate: rate, numberOfFrames: n, numberOfChannels: channels, timestamp: Math.round((at / rate) * 1e6), data: d }); enc.encode(a); a.close(); }
  await enc.flush(); enc.close(); return { rate, channels, config, chunks };
}
```

- **WebGL** works too: `picture` returns the canvas straight after the step, while its contents still exist.
- HTML menus and HUD are not in the canvas. For the trailer that is mostly a gain. If the game is made of HTML elements, let browser automation call `filmClock.one()`, take a screenshot after each second step, and return these pictures from `picture`.
- **Upright (720 x 1280)** is a film of its own, not the wide one with bars: `focus` follows the hero, `zoom` 1 to 1.5. Only when the whole width matters, use `fit: "blur"`.
- `focus: () => [hero.x / worldWidth, 0.5]` follows softly by itself. Without it everything at the sides is cut off, the hero too: a game of 540 x 760 loses a fifth of its width in 720 x 1280.
- The caption must not lie on texts of the game ("3 in a row!"): move it with `textAt` (0 top, 1 bottom).

## Step 4: soundtrack

```js
// soundtrack.js: puts every sound of the round where its picture ended up after the cut
export const later = (ctx, at) => new Proxy(ctx, { get: (c, k) => (k === "currentTime" ? at : k === "state" ? "running" : k === "resume" ? async () => {} : typeof c[k] === "function" ? c[k].bind(c) : c[k]) });   // for sound functions without a start time: they get a context in which it is already that late
export async function soundtrack({ shots, hits, play, music = null, level = 0.5, rate = 48000 }) {   // play(ctx, out, at, name, data): the game's own sound function, with a start time
  const seconds = shots.reduce((n, s) => n + s.seconds, 0), ctx = new OfflineAudioContext(2, Math.round(seconds * rate), rate), out = ctx.createGain(), bed = ctx.createGain(); out.connect(ctx.destination); bed.connect(ctx.destination); let at = 0, used = 0;
  for (const s of shots) { if (!s.card) for (const h of hits) if (h.at >= s.from && h.at < s.from + s.seconds) { play(ctx, out, at + h.at - s.from, h.name, h.data); used++; } at += s.seconds; }
  if (music) { const b = ctx.createBufferSource(); b.buffer = music; b.loop = music.duration < seconds; b.connect(bed); bed.gain.setValueAtTime(level, 0); bed.gain.setValueAtTime(level, Math.max(0, seconds - 1)); bed.gain.linearRampToValueAtTime(0, seconds); b.start(0); }
  const buffer = await ctx.startRendering(); let top = 0; for (let c = 0; c < 2; c++) for (const v of buffer.getChannelData(c)) top = Math.max(top, Math.abs(v));
  if (top) for (let c = 0; c < 2; c++) { const d = buffer.getChannelData(c); for (let i = 0; i < d.length; i++) d[i] *= 0.84 / top; } return { buffer, used };      // loudest point at -1.5 dB
}
```

The sounds are known only after a round has run. So run it once without filming (`scout` in step 3), keep `filmClock.hits`, reload, film with `sound`. Put cuts on the beat of the music where it costs nothing.

## Step 5: put together

```js
await filmClock.ready(() => game.started); filmClock.play(round);                               // the saved list from step 2
const shots = [
  { from: 14, seconds: 3 }, { from: 5, seconds: 4, text: "Dig your own tunnels" }, { from: 22, seconds: 4 },
  { seconds: 3, card: (g, W, H) => place(g, W, H, cover, { fit: "blur" }), text: "aigame5.com", textAt: 0.8 },      // the cover shows the title already
];
const blob = await film({ clock: filmClock, picture: () => gameCanvas, shots, sound: (await soundtrack({ shots, hits, play, music })).buffer });
Object.assign(document.createElement("a"), { href: URL.createObjectURL(blob), download: "trailer.mp4" }).click();
```

**Finding the moments:** `scout` runs the round once and returns a sheet with a picture for every second and its time. Choose from that. The same pass fills `filmClock.hits` for the soundtrack.

**Size:** `bitrate` x seconds / 8. 6 Mbit/s for 15 seconds are 11 MB; for a limit of 8 MB take 4 Mbit/s. Pixel art and calm pictures need less.

## Step 6: check the file

```js
// checkfilm.js: looks at the finished file, not at what was meant
export async function checkFilm(blob, { width, height, seconds, maxMB = 8, sound = true }) {
  const v = document.createElement("video"), out = [], small = new OffscreenCanvas(64, 36), g = small.getContext("2d", { willReadFrequently: true }); v.muted = true; v.src = URL.createObjectURL(blob);
  await new Promise((ok, no) => { v.onloadeddata = ok; v.onerror = () => no(new Error("the file does not play: " + v.error.message)); });
  if (v.videoWidth !== width || v.videoHeight !== height) out.push(`size is ${v.videoWidth} x ${v.videoHeight}`); if (Math.abs(v.duration - seconds) > 0.1) out.push(`lasts ${v.duration.toFixed(2)} s`); if (blob.size > maxMB * 1e6) out.push(`${(blob.size / 1e6).toFixed(1)} MB`);
  const sheet = document.createElement("canvas"), pics = []; sheet.width = 1200; sheet.height = Math.ceil(v.duration / 6) * 200; const s = sheet.getContext("2d"); s.fillRect(0, 0, 1200, sheet.height); let last = null, still = 0;
  for (let t = 0.02; t < v.duration - 0.02; t += 0.25) {
    await new Promise((r) => { v.onseeked = r; v.currentTime = t; }); g.drawImage(v, 0, 0, 64, 36); const d = g.getImageData(0, 0, 64, 36).data; let light = 0, change = 0; for (let i = 0; i < d.length; i += 4) { light += d[i] + d[i + 1] + d[i + 2]; if (last) change += Math.abs(d[i] - last[i]) + Math.abs(d[i + 1] - last[i + 1]) + Math.abs(d[i + 2] - last[i + 2]); }
    light /= 2304 * 3; change /= 2304 * 3; pics.push({ t: +t.toFixed(2), light: +light.toFixed(1), change: +change.toFixed(2) }); if (light < 6) out.push(`black at ${t.toFixed(1)} s`); still = last && change < 0.15 ? still + 0.25 : 0; if (still === 1.5) out.push(`nothing moves before ${t.toFixed(1)} s`); last = d;
    if (pics.length % 4 === 1) { const n = (pics.length - 1) / 4, k = Math.min(196 / width, 176 / height); s.drawImage(v, (n % 6) * 200, Math.floor(n / 6) * 200, width * k, height * k); s.fillStyle = "#fff"; s.fillText(t.toFixed(0) + " s", (n % 6) * 200 + 4, Math.floor(n / 6) * 200 + 192); }
  }
  let peak = null; if (sound) { const a = await new OfflineAudioContext(1, 1, 48000).decodeAudioData(await blob.arrayBuffer()).catch(() => null); peak = a ? a.getChannelData(0).reduce((m, x) => Math.max(m, Math.abs(x)), 0) : 0; if (peak < 0.05) out.push("no sound"); }
  return { problems: out, pics, peak, sheet };
}
```

Look at `sheet` with your own eyes. A title at rest at the end is reported as standstill: that one is fine if it is under 3 seconds.

## Verification

1. `checkFilm` has no problems left, or each is explained. The file also opens in another program than the browser that made it.
2. **Twice the same:** two runs with the same list give the same picture at the last frame of the round.
3. **No frame lost:** the number of pictures is seconds x fps, and a thing that moves evenly in the game moves evenly in the film.
4. **Cut right:** each shot shows the moment that was planned, and a sound lies within 0.1 second of its picture.
5. **Muted, at the size of a phone:** somebody who does not know the game says after one viewing what one does in it. NOT CHECKED if nobody was asked.
6. **Captions:** at 320 px wide still readable, no letter as an empty box, no spelling mistake, inside the middle 84 %.
7. **Honest:** everything shown can be reached in the published version. `clock.js` is not in it.

## Output format

```markdown
# Trailer: <game>
| # | From the round at | Seconds | Shows | Caption |
|---|---|---|---|---|
Files: | File | Size | Length | MB | Sound |
Prepared start or bot: <what>. Music, fonts and their licence: <...>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- A community post plays a video whose address stands alone on a line, from YouTube and similar sites, or a file ending in `.mp4`.
- Uploading a film anywhere, in the name of the author, needs their yes first. Hand over the file and the text.
