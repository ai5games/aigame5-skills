---
name: web-game-no-sound
description: Finds out why a browser game is silent, crackles or plays its sounds too late, and repairs it. A small probe is loaded before the game, listens at the loudspeaker end, watches every sound that is started and names the cause with its evidence, such as sound still asleep because nobody called resume() in a tap, a file that is missing or is a web page, an empty buffer, a volume of 0 somewhere on the way, a sound that is not connected, milliseconds given instead of seconds, a muted audio element, music from another site, too many AudioContexts, clipping, or a delay after the key. Includes a box for phones without a console, a test tone that separates device and game, the iPhone silent switch, silence after a call, and a healthy sound module. Use for "no sound", "sound does not work on iPhone", "the first sound is missing", "music won't start" or "audio crackles". Not for making sounds (`web-game-sound-maker`), choosing and mixing them (`web-game-sounds`), music (`web-game-music`) or speech (`web-game-voice`).
---

# Web game: no sound

Silence gives no error. A sound can be started, run to its end and be gone without anybody having heard it, and the console stays empty. So people guess, add `resume()` in five places, and the real cause was a saved volume of 0.
Here nobody guesses: **listen at the end of the line first, then follow the sound backwards.**

## When to use

- No sound at all, or only on some devices, browsers or after some time.
- Sounds crackle, come too late, or all at once after the first tap.

**Not a good fit:** native apps, and engines that mix the sound themselves, such as Godot: there the probe only says whether anything leaves the game (`mixer`). Phaser, Howler and Unity use the ordinary way and can be read. Speech by `speechSynthesis` goes past the probe: `web-game-voice`.

## Step 1: device or game?

One minute that often saves an hour. Ask the person who hears nothing:

| Question | If yes |
|---|---|
| Does a video in the same browser make a sound? | The device is fine, go on |
| iPhone: is the switch on the side set to silent? | Web Audio is silent, videos still play. See step 4 |
| Is there a crossed-out loudspeaker on the tab? | The tab is muted |
| Are Bluetooth headphones connected, perhaps in another room? | The sound goes there |
| Does the sound of the game work in another browser? | A question of tapping or file format, step 3 |

## Step 2: put the probe in

Three files, only while testing. They have to stand **before every other script**, because they watch how the game builds its sound:

```html
<script src="soundprobe.js"></script>
<script src="causes.js"></script>
<script src="panel.js"></script>   <!-- the box on the screen, for phones -->
```

```js
// soundprobe.js: for testing only. A normal script, the very first one in the page.
(() => {
  if (window.soundProbe) return;
  const Real = window.AudioContext ?? window.webkitAudioContext, t0 = performance.now(), now = () => Math.round(performance.now() - t0);
  const log = { contexts: [], plays: [], decodes: [], media: [], files: [], gesture: null, last: 0, mixers: 0 }, outs = new WeakMap(), peaks = new WeakMap(), taps = new WeakMap();
  const infoOf = (ctx) => log.contexts.find((c) => c.ctx === ctx);
  const wrap = (proto, name, make) => { const old = proto?.[name]; if (old) proto[name] = make(old); };

  function peakOf(buffer) {                                                              // loudest value, and where the sound really begins
    if (!peaks.has(buffer)) { let peak = 0, lead = buffer.duration; for (let c = 0; c < buffer.numberOfChannels; c++) { const d = buffer.getChannelData(c); for (let i = 0; i < d.length; i++) { const v = Math.abs(d[i]); if (v > peak) peak = v; if (v > 0.01 && i / buffer.sampleRate < lead) lead = i / buffer.sampleRate; } } peaks.set(buffer, { peak, lead }); }
    return peaks.get(buffer);
  }
  function tap(ctx) {                                                                    // listens beside the way to the loudspeaker, changes nothing
    if (!taps.has(ctx)) { const split = ctx.createChannelSplitter(2), ears = [0, 1].map((n) => { const a = ctx.createAnalyser(); a.fftSize = 8192; connect.call(split, a, n); return a; }); taps.set(ctx, { split, ears, data: new Float32Array(8192) }); }
    return taps.get(ctx);
  }
  const connect = AudioNode.prototype.connect, disconnect = AudioNode.prototype.disconnect;
  AudioNode.prototype.connect = function (to, ...rest) {
    const r = connect.call(this, to, ...rest); if (!outs.has(this)) outs.set(this, new Set()); outs.get(this).add(to); if (to instanceof AudioParam) fed.add(to); if (this instanceof (window.AudioWorkletNode ?? ScriptProcessorNode) || this instanceof ScriptProcessorNode) log.mixers++;
    if (to instanceof AudioDestinationNode && infoOf(this.context)) connect.call(this, tap(this.context).split, ...rest.slice(0, 1));
    return r;
  };
  AudioNode.prototype.disconnect = function (...a) {
    const r = disconnect.apply(this, a); if (!(a[0] instanceof AudioNode) && !(a[0] instanceof AudioParam)) outs.delete(this); else { outs.get(this)?.delete(a[0]); if (a[0] instanceof AudioDestinationNode && taps.has(this.context)) try { disconnect.call(this, tap(this.context).split); } catch { /* was not joined */ } }
    return r;
  };
  const loudAt = new WeakMap(), fed = new WeakSet();                                       // until when a volume was told to be above 0; volumes that another sound moves
  const mark = (param, value, time) => { if (value > 0.0005) loudAt.set(param, Math.max(loudAt.get(param) ?? 0, time)); };
  for (const name of ["setValueAtTime", "linearRampToValueAtTime", "exponentialRampToValueAtTime", "setTargetAtTime", "setValueCurveAtTime"]) wrap(AudioParam.prototype, name, (old) => function (v, time, ...rest) { const r = old.call(this, v, time, ...rest); mark(this, typeof v === "number" ? v : Math.max(...v), name === "setTargetAtTime" && v > 0 ? Infinity : time + (name === "setValueCurveAtTime" ? rest[0] : 0)); return r; });
  for (const name of ["cancelScheduledValues", "cancelAndHoldAtTime"]) wrap(AudioParam.prototype, name, (old) => function (time) { const r = old.call(this, time); if ((loudAt.get(this) ?? 0) > time) loudAt.set(this, time); return r; });
  function way(node, from = 0, seen = new Set()) {                                       // open: reaches the loudspeaker. zero: a volume of 0 on every way. control: only moves a value. none
    if (node instanceof AudioDestinationNode) return "open"; if (node instanceof AudioParam) return "control"; if (seen.has(node)) return "none"; seen.add(node);
    const rank = ["none", "control", "zero", "open"]; let best = "none"; for (const n of outs.get(node) ?? []) { const w = way(n, from, seen); if (rank.indexOf(w) > rank.indexOf(best)) best = w; }
    return best === "open" && node instanceof GainNode && Math.abs(node.gain.value) < 0.0005 && !fed.has(node.gain) && !(loudAt.get(node.gain) >= from) ? "zero" : best;
  }

  if (Real) {
    const Made = new Proxy(Real, { construct(T, args, self) { const ctx = Reflect.construct(T, args, self === Made ? T : self); const c = { ctx, at: now(), born: ctx.state, tapped: navigator.userActivation?.hasBeenActive ?? true, states: [], peak: 0, loud: 0, clipped: 0, now: 0, resumes: [] }; log.contexts.push(c); ctx.addEventListener("statechange", () => c.states.push([now(), ctx.state])); return ctx; } });
    window.AudioContext = Made; if (window.webkitAudioContext) window.webkitAudioContext = Made;
    wrap(Real.prototype, "resume", (old) => function () { infoOf(this)?.resumes.push({ at: now() }); return old.call(this); });
    wrap(BaseAudioContext.prototype, "decodeAudioData", (old) => function (data, yes, no) {
      const d = { at: now(), bytes: data?.byteLength ?? 0, head: "", ok: null }; try { d.head = String.fromCharCode(...new Uint8Array(data, 0, Math.min(12, d.bytes))).replace(/[^ -~]/g, "."); } catch { /* used before */ }
      log.decodes.push(d); const p = old.call(this, data, yes, no); p?.then(() => { d.ok = true; }, (e) => { d.ok = false; d.error = e.name; }); return p;
    });
  }
  function started(node, when, offset) {
    const c = infoOf(node.context); if (!c) return; const b = node instanceof AudioBufferSourceNode ? node.buffer : undefined;
    const p = { at: now(), ctx: c, state: node.context.state, late: (when || 0) - node.context.currentTime, node, buffer: b, offset: offset || 0, rate: node.playbackRate?.value ?? 1, wait: log.last ? performance.now() - log.last : null, way: null, from: Math.max(when || 0, node.context.currentTime) - 0.01, ended: false };
    log.plays.push(p); node.addEventListener("ended", () => { p.ended = true; }); const look = () => { const w = way(node, p.from); if (p.way === null || p.way === "none" || (p.way !== "open" && w === "open")) p.way = w; }; look(); queueMicrotask(look); setTimeout(look, 60);      // some are connected only after start(), others cut off again at once
    if (log.plays.length > 3000) log.plays.splice(0, 1000);
  }
  for (const T of [window.AudioBufferSourceNode, window.AudioScheduledSourceNode]) if (T && Object.hasOwn(T.prototype, "start")) wrap(T.prototype, "start", (old) => function (...a) { const r = old.apply(this, a); started(this, a[0], a[1]); return r; });

  wrap(HTMLMediaElement.prototype, "play", (old) => function () {
    const m = { at: now(), el: this, src: "", error: null, state: "asked" }; log.media.push(m); const p = old.call(this);
    p?.then(() => { m.state = "plays"; }, (e) => { m.state = "refused"; m.error = e.name; }); setTimeout(() => { m.src = (this.currentSrc || this.src).slice(0, 200); }, 60); return p;
  });
  wrap(Real?.prototype, "createMediaElementSource", (old) => function (el) { const n = old.call(this, el); log.media.push({ at: now(), el, src: el.currentSrc || el.src, state: "wired", error: null }); return n; });
  wrap(window, "fetch", (old) => async function (...a) {
    const url = String(a[0]?.url ?? a[0]), sound = /\.(mp3|ogg|oga|opus|wav|m4a|aac|flac|webm)(\?|#|$)/i.test(url);
    try { const r = await old.apply(this, a); if (sound) log.files.push({ url, status: r.status, type: r.headers.get("content-type") ?? "" }); return r; } catch (e) { if (sound) log.files.push({ url, status: 0, type: e.name }); throw e; }
  });
  for (const type of ["pointerup", "touchend", "click", "keydown"]) addEventListener(type, (e) => { if (e.isTrusted && !e.target?.closest?.("#sound-probe")) { log.gesture ??= now(); } }, true);
  for (const type of ["pointerdown", "keydown"]) addEventListener(type, (e) => { if (!e.repeat) log.last = e.timeStamp; }, true);
  setInterval(() => { for (const c of log.contexts) { const t = taps.get(c.ctx); if (!t || c.ctx.state !== "running") { c.now = 0; continue; } let peak = 0; for (const a of t.ears) { a.getFloatTimeDomainData(t.data); for (const v of t.data) { const x = Math.abs(v); if (x > peak) peak = x; if (x > 1) c.clipped++; } } c.now = peak; c.peak = Math.max(c.peak, peak); if (peak > 0.003) c.loud++; } }, 100);

  window.soundProbe = { log, wayOf: way, peakOf, Real, now };
})();
```

```js
// causes.js: a normal script, after soundprobe.js. Turns what was seen into named causes, the most likely first.
(() => {
  const { log, peakOf, wayOf, now } = window.soundProbe, short = (u) => decodeURIComponent(u.split("/").pop().split("?")[0]) || u;
  window.soundProbe.causes = () => {
    const out = [], add = (id, why, fix) => { if (!out.some((o) => o.id === id && o.why === why)) out.push({ id, why, fix }); };
    const live = log.contexts.filter((c) => c.ctx.state !== "closed"), used = new Set(log.plays.map((p) => p.ctx)), heard = log.contexts.some((c) => c.loud), tapped = log.gesture !== null && now() - log.gesture > 1000;

    const gone = [...new Set(log.files.filter((f) => f.status !== 200 && f.status !== 206).map((f) => `${short(f.url)}: ${f.status || "no answer"}`))];
    if (gone.length) add("file", gone.slice(0, 4).join(", ") + (gone.length > 4 ? ` and ${gone.length - 4} more` : ""), "Correct the path or add the file. Capital letters count on a server.");
    for (const f of log.files) if (f.status === 200 && /html/.test(f.type)) add("file", `${short(f.url)}: the server sent a web page instead`, "The file is not there; the server answers with its start page.");
    const lost = out.length;
    for (const d of log.decodes) if (d.ok === false && (d.bytes || !lost)) add("decode", d.bytes === 0 ? "decodeAudioData got an empty or already used buffer" : /^\s*</.test(d.head) ? "decodeAudioData got a web page, not a sound" : `decodeAudioData refused ${d.bytes} bytes beginning with "${d.head}"`, d.bytes === 0 ? "Decode every file once and keep the AudioBuffer; for a second go use data.slice(0)." : "Check the file in the browser's address bar; convert it to MP3 or WAV.");

    if (document.hidden && log.contexts.length) add("hidden", "this tab is in the background, where sound may not begin", "Bring it to the front. With an automatic browser test one page at a time.");
    for (const c of live) {
      if (!used.has(c) && !log.media.length) continue; const s = c.ctx.state;
      if (s === "suspended") { if (!tapped) add("locked", "sound is asleep, nobody has tapped yet", "Normal. Tap or press a key, wait a second, then read this again."); else { const after = c.resumes.filter((r) => r.at >= log.gesture - 50); add("locked", after.length ? "resume() was called after the tap, but the sound is still asleep" : c.resumes.length ? "resume() was only called before the first tap" : "resume() is never called", "Call ctx.resume() inside a pointerup, click or keydown handler, at every tap as long as it is not running."); } }
      if (s === "running" && c.born === "suspended" && log.gesture !== null && !c.resumes.some((r) => r.at >= log.gesture - 50)) add("luck", "nobody calls resume() in a tap; this browser woke the sound by itself", "Chrome forgives this, Safari on iPhone and Mac stays silent. Call ctx.resume() inside the tap.");
      if (s === "interrupted") add("interrupted", "the device took the sound away (call, other app)", "Call ctx.resume() at the next tap and when the page becomes visible.");
    }
    if (log.contexts.some((c) => c.born === "running" && !c.tapped)) add("free", "this browser lets sound start without a tap, so this test says nothing about that", "Start the browser without autoplay switches, best with a fresh profile.");
    if (live.length > 3) add("contexts", `${live.length} AudioContexts are open`, "Make one for the whole game. Browsers allow only a few, and the later ones stay silent.");

    const n = {}, count = (id, why, fix) => { (n[id] ??= { why, fix, times: 0 }).times++; };
    for (const p of log.plays) {
      if (p.buffer === null) { count("no-buffer", "start() without a buffer", "The file was not decoded yet, or its name is misspelled. Set source.buffer first."); continue; }
      if (p.buffer) { const k = peakOf(p.buffer); if (k.peak < 0.001) count("empty", "the sound file itself is silent", "Export it again; check that the right track was chosen."); else { if (k.peak < 0.03) count("quiet-file", `the sound file is very quiet (highest value ${k.peak.toFixed(3)})`, "Make the file louder instead of the volume."); if (k.lead > 0.05) count("lead", `the file begins with ${Math.round(k.lead * 1000)} ms of silence`, "Cut it off, or start(0, lead)."); } if (p.offset >= p.buffer.duration) count("offset", "start(when, offset) begins behind the end of the file", "Order is start(when, offset, duration), all in seconds."); }
      if (p.late > 5) count("future", `planned ${Math.round(p.late)} s ahead`, "start() wants seconds of ctx.currentTime, not milliseconds and not performance.now().");
      if (p.rate === 0) count("rate", "playbackRate is 0", "1 is normal speed.");
      const w = p.way === "zero" && !p.ended ? wayOf(p.node, p.from) : p.way;
      if (w === "none") count("not-joined", "the sound is not connected to ctx.destination", "source.connect(volume); volume.connect(ctx.destination)."); else if (w === "zero") count("zero", `a volume (GainNode) on the way is 0${heard ? " (as it should be for a music layer that waits)" : ""}`, "Look for the settings: a saved 0, a fade that never came back, a mute that stays on.");
      if (!heard && p.state !== "running" && log.plays.every((q) => q.state !== "running")) count("asleep", `start() while the sound was ${p.state}`, "Sounds begun while asleep wait and all come at once. Wake first, then play.");
    }
    for (const [id, c] of Object.entries(n)) add(id, `${c.why}${c.times > 1 ? ` (${c.times} times)` : ""}`, c.fix);

    for (const m of log.media) {
      const e = m.el, name = short(m.src || e.currentSrc || e.src || "") || "no file";
      if (m.error === "NotAllowedError") add("media-locked", `${name}: play() was refused, no tap yet`, "Call play() inside the tap, and again if it was refused."); else if (m.error === "NotSupportedError" || e.error) add("media-file", `${name}: cannot be played`, "Missing file or unknown format. Open its address in the browser."); else if (m.error === "AbortError") add("media-abort", `${name}: stopped by pause() or a new src before it began`, "Wait for the promise of play() before pause().");
      if (e.muted) add("media-muted", `${name}: muted is on`, "audio.muted = false."); else if (e.volume === 0) add("media-muted", `${name}: volume is 0`, "Set audio.volume.");
      if (m.state === "wired" && !e.crossOrigin) { const u = e.currentSrc || e.src; if (u && !/^(blob|data):/.test(u) && new URL(u, document.baseURI).origin !== location.origin) add("cors", `${name}: from another site without permission, so Web Audio only gets silence`, 'Put the file next to the game, or set crossorigin="anonymous" if that site allows it.'); }
    }

    for (const c of log.contexts) if (c.clipped > 50) add("clipped", `too loud: up to ${c.peak.toFixed(1)} times what a loudspeaker can do, it crackles`, "Turn down each sound, limit how many play at once, add a DynamicsCompressorNode at the end.");
    const waits = log.plays.filter((p) => p.state === "running" && p.wait !== null && p.wait < 400 && p.late < 1).map((p) => p.wait + Math.max(0, p.late) * 1000).sort((a, b) => a - b), wait = waits[waits.length >> 1];
    if (waits.length > 3 && wait > 60 && waits[(waits.length * 3) >> 2] - waits[waits.length >> 2] < 50) add("late", `sounds begin about ${Math.round(wait)} ms after the tap or key`, "Start it in the event itself, from a decoded AudioBuffer, not after a timer or a load.");
    if (/iPhone|iPad/.test(navigator.userAgent) && log.contexts.length && navigator.audioSession?.type !== "playback") add("switch", "an iPhone with its silent switch on plays no Web Audio", 'Look at the switch first. navigator.audioSession.type = "playback" plays all the same (Safari 16.4 and later).');
    const out1 = live.find((c) => (c.ctx.outputLatency || 0) > 0.12); if (out1) add("device-late", `the device itself needs ${Math.round(out1.ctx.outputLatency * 1000)} ms`, "Typical for Bluetooth. Nothing to repair; do not make the rules depend on hearing.");
    if (!log.contexts.length && !log.media.length && document.querySelector("iframe")) add("frame", "no sound here, but there is another page inside this one", "The game may run in there. Put the probe into that page."); else if (!log.contexts.length && !log.media.length) add("never", "the game never made or played a sound", "It has no sound yet, or that code does not run. Look for an error in the console, or a setting that is off."); else if (log.mixers && !heard) add("mixer", "an engine mixes the sound itself and sends only silence", "Look in the settings of the engine and at its own volume; the probe cannot see single sounds there."); else if (!log.mixers && !log.plays.length && !log.media.some((m) => m.state !== "wired")) add("never", "sound is set up, but nothing was started", "Do in the game what should be heard. If it stays like this, play() is never reached.");
    const steady = log.media.some((m) => m.state === "plays" && !m.el.muted && m.el.volume > 0 && m.el.currentTime > 0 && !log.media.some((w) => w.state === "wired" && w.el === m.el));
    return { heard: heard || steady, peak: Math.max(0, ...log.contexts.map((c) => c.peak)), causes: out };
  };
  window.soundProbe.report = () => { const r = window.soundProbe.causes(); return [r.heard ? `Sound leaves the game${r.peak ? ` (highest value ${r.peak.toFixed(2)})` : ""}.` : "NO sound leaves the game.", ...r.causes.map((c, i) => `${i + 1}. [${c.id}] ${c.why}\n   -> ${c.fix}`), r.heard && !r.causes.length ? "If you hear nothing: press Test tone." : "", `${log.contexts.map((c) => `${c.ctx.state} ${c.ctx.sampleRate} Hz`).join(", ") || "no AudioContext"}; ${log.plays.length} started, ${log.media.length} audio elements, first tap ${log.gesture ?? "none"}`, navigator.userAgent].filter(Boolean).join("\n"); };
})();
```

```js
// panel.js: a normal script, after causes.js. A small box for phones, where there is no console.
addEventListener("DOMContentLoaded", () => {
  const probe = window.soundProbe, box = document.createElement("div"); box.id = "sound-probe";
  box.style.cssText = "position:fixed;left:8px;right:8px;bottom:8px;z-index:2147483647;max-height:45%;overflow:auto;padding:8px;border-radius:8px;background:#111e;color:#fff;font:13px/1.4 system-ui,sans-serif;text-align:left;user-select:text";
  box.innerHTML = '<div style="height:8px;background:#444;margin-bottom:6px"><i style="display:block;height:100%;width:0;background:#5d5"></i></div><button>Read</button> <button>Test tone</button> <button>Copy</button> <button>Hide</button><pre style="white-space:pre-wrap;margin:6px 0 0;font:inherit"></pre>';
  const bar = box.querySelector("i"), text = box.querySelector("pre"), [read, tone, copy, hide] = box.querySelectorAll("button"); for (const b of [read, tone, copy, hide]) b.style.cssText = "min-height:44px;padding:0 12px;font:inherit";
  for (const type of ["pointerdown", "pointerup", "touchstart", "touchend", "click", "keydown"]) box.addEventListener(type, (e) => e.stopPropagation());      // the game must not see taps on the box
  read.onclick = () => { text.textContent = probe.report(); };
  tone.onclick = async () => {                                                            // past the game: a fresh context that the probe does not count
    const ctx = new probe.Real(); await ctx.resume(); const o = ctx.createOscillator(), g = ctx.createGain(); g.gain.setValueAtTime(0, ctx.currentTime); g.gain.linearRampToValueAtTime(0.3, ctx.currentTime + 0.02); g.gain.setValueAtTime(0.3, ctx.currentTime + 0.6); g.gain.linearRampToValueAtTime(0, ctx.currentTime + 0.7);
    o.frequency.value = 880; o.connect(g); g.connect(ctx.destination); o.start(); o.stop(ctx.currentTime + 0.7); o.onended = () => ctx.close();
    text.textContent = "A tone plays now.\nHeard it: the device is fine, the fault is in the game. Press Read.\nNot heard: volume, silent switch on the side of an iPhone, headphones or Bluetooth, sound of this tab switched off.";
  };
  copy.onclick = async () => { const t = probe.report(); text.textContent = t; try { await navigator.clipboard.writeText(t); copy.textContent = "Copied"; } catch { getSelection().selectAllChildren(text); } };
  hide.onclick = () => box.remove(); document.body.append(box);
  setInterval(() => { bar.style.width = `${Math.min(100, 100 * Math.max(0, ...probe.log.contexts.map((c) => c.now)))}%`; }, 100);
});
```

**In an automatic browser test** nothing in the game has to be changed. Give both files to the browser as a script that runs before the page (`page.addInitScript` in Playwright, `evaluateOnNewDocument` in Puppeteer), play, and read `soundProbe.report()`. Three traps, all of which show a healthy game where there is none, or the other way round:

- **No autoplay switches.** `--autoplay-policy=no-user-gesture-required` lets everything sound without a tap. `user-gesture-required` looks strict, but in Chrome 159 it did the same for Web Audio. Start the browser without either. The probe reports `free` when it notices this.
- **Real taps.** `element.click()` from a script does not count as a tap for the browser. Use the mouse and keys of the test tool.
- **One page at a time.** A tab in the background may not wake its sound (`hidden`).

## Step 3: play, then read

Tap once, wait a second, do the things that should be heard, then press **Read** or call `soundProbe.report()`:

```text
NO sound leaves the game.
1. [zero] a volume (GainNode) on the way is 0 (2 times)
   -> Look for the settings: a saved 0, a fade that never came back, a mute that stays on.
running 48000 Hz; 2 started, 0 audio elements, first tap 504
```

The first line is the most important one:

- **"NO sound leaves the game"**: the fault is in the game. Work through the list from the top.
- **"Sound leaves the game"** and you hear nothing: press **Test tone**. If that is silent too, it is the device (step 1). If the tone is heard, compare the highest value: below 0.05 the game is simply too quiet.

| Cause | What usually lies behind it |
|---|---|
| `locked` | `resume()` missing, or called only when the page loads |
| `luck` | Works in Chrome, which wakes the sound when something is started in a tap. Safari does not. **The usual reason for "works on my computer"** |
| `asleep` | Sounds were started before the first tap. They wait and then all come at once |
| `interrupted` | A call or another app took the sound. Needs `resume()` at the next tap, not only at the first |
| `switch` | iPhone, silent switch: step 4 |
| `file`, `decode` | Wrong path, capital letters, a server that answers with its start page, one buffer decoded twice, a format this browser does not know |
| `no-buffer`, `empty`, `quiet-file`, `offset`, `rate` | The sound itself: not loaded yet, silent, or begun behind its end |
| `not-joined`, `zero` | The way to the loudspeaker is interrupted, or turned down |
| `future` | `start(performance.now())`: planned for in some minutes |
| `media-...`, `cors` | `<audio>` elements: refused, muted, missing, stopped at once, from another site |
| `contexts` | A new AudioContext for every sound. The first ones work, later ones do not |
| `clipped` | Several loud sounds together: crackling |
| `late` | A steady delay between key and sound: timer, loading, or silence at the start of the file (`lead`) |
| `device-late` | Bluetooth. Not a fault of the game |
| `mixer` | Godot and the like: the engine is running and sends silence. Its own volume and settings |
| `never` | The line that plays is not reached: an error before it, or a setting. Or your test never got as far as a sound |

**Read the list even if you hear something.** A game with music can miss two effects for months; `file` and `media-file` show it. `zero` in a game that is heard is often right: a layer of the music that waits for its turn.

**Repair one cause, then read again.** Several faults like to hide behind each other: only when the sound is awake does it show that the volume is 0. Finished means that the first line says "Sound leaves the game" and the list is empty or every entry in it is explained.

What the probe cannot see: the volume of the device, the switch of an iPhone, a muted tab, and whether a sound is the right one. It listens ten times a second and scans every file once, so do not measure speed while it is in.

## Step 4: a healthy base

If the sound code is short or in a bad state, replacing it is quicker than repairing it. This module cannot have most of the faults above:

```js
// sound.js: the healthy version. One context, awake at every chance, every failure named and none fatal.
export function createSound({ volume = 1 } = {}) {
  const Ctx = window.AudioContext ?? window.webkitAudioContext; if (!Ctx) return { play: () => null, load: async () => [], setVolume() {}, pause() {}, ctx: null };
  const ctx = new Ctx({ latencyHint: "interactive" }), out = ctx.createGain(), limit = ctx.createDynamicsCompressor(), buffers = new Map(); let paused = false;
  out.gain.value = volume; out.connect(limit); limit.connect(ctx.destination);
  if (navigator.audioSession) try { navigator.audioSession.type = "playback"; } catch { /* older Safari */ }      // sound although the iPhone's silent switch is on. Leave it out if silence should win
  const wake = () => { if (!paused && !document.hidden && ctx.state !== "running" && ctx.state !== "closed") ctx.resume().catch(() => {}); };
  for (const type of ["pointerup", "touchend", "click", "keydown"]) addEventListener(type, wake, true);           // stays for good: a call can put the sound to sleep again
  document.addEventListener("visibilitychange", () => { if (document.hidden) ctx.suspend().catch(() => {}); else wake(); });
  async function load(files) {                                                          // { jump: "snd/jump.mp3" }: gives back what went wrong
    const bad = []; await Promise.all(Object.entries(files).map(async ([name, url]) => { try { const r = await fetch(url); if (!r.ok) throw Error(`status ${r.status}`); if (/html/.test(r.headers.get("content-type") ?? "")) throw Error("a web page instead of a sound"); buffers.set(name, await ctx.decodeAudioData(await r.arrayBuffer())); } catch (e) { bad.push(`${name} (${url}): ${e.message}`); console.warn("sound:", bad.at(-1)); } })); return bad;
  }
  function begin(name, { gain = 1, rate = 1, loop = false }) { const s = ctx.createBufferSource(), g = ctx.createGain(); s.buffer = buffers.get(name); s.playbackRate.value = rate; s.loop = loop; g.gain.value = gain; s.connect(g); g.connect(out); s.onended = () => g.disconnect(); s.start(); return s; }
  function play(name, options = {}) {
    if (!buffers.has(name) || paused) return null; if (ctx.state === "running") return begin(name, options);
    const t = performance.now(); if (!document.hidden) ctx.resume().then(() => { if (performance.now() - t < 200 && !paused) begin(name, options); }, () => {}); return null;      // the very first tap is heard, old sounds are not
  }
  return { ctx, load, play, setVolume(v) { out.gain.setTargetAtTime(Math.min(1, Math.max(0, Number.isFinite(v) ? v : 1)), ctx.currentTime, 0.01); }, pause(on) { paused = on; if (on) ctx.suspend().catch(() => {}); else wake(); } };
}
```

```js
import { createSound } from "./sound.js";
const sound = createSound({ volume: 0.8 });                      // at once, not only at the first tap: it registers for the taps itself
const bad = await sound.load({ jump: "snd/jump.mp3", hit: "snd/hit.mp3" });      // names what is missing, the game goes on
sound.play("jump", { gain: 0.7, rate: 0.95 + Math.random() * 0.1 });
sound.pause(true);                                               // pause menu. A tap in the menu does not wake the sound
```

- **The listeners for taps stay for good.** Many examples remove them after the first tap. After a call the game then stays silent for ever.
- **`pointerup`, `click`, `keydown` count as a tap, `pointerdown` on a touch screen does not**, and neither do `touchstart`, scrolling or moving the mouse.
- **iPhone, silent switch:** `audioSession.type = "playback"` (Safari 16.4 and later) plays all the same, like a video. That is right for a music game. For a small game in the waiting room it can be the wrong manners: leave the line out and say "Is your phone on silent?" next to the sound switch.
- **Formats:** MP3 and WAV play everywhere, AAC in M4A nearly everywhere. Ogg and Opus fail on older iPhones. If in doubt, MP3.
- **A saved volume** is checked when it is read: `Number.isFinite(v) ? v : 0.8`. And "off" is a switch of its own, not a volume of 0, or nobody finds the way back.
- An engine (Phaser, Howler, PixiJS sound) wakes the sound itself. Do not build a second way next to it; look in its settings and use the probe to see which cause remains.

## Step 5: take the probe out

Remove the three lines and the files. Search the finished build for `soundProbe`: nothing may be found. Keep the files with your tests, the next silence will come.

## Common problems

| Symptom | Cause | Repair |
|---|---|---|
| Computer fine, iPhone silent | `luck`, `switch` or an Ogg file | Step 3 on the phone with the box, not on the computer |
| The very first tap is silent, everything after it is heard | `resume()` takes a moment, the sound was dropped | `play` in `sound.js` waits for it, but at most 0.2 s |
| Loud burst at the first tap | Sounds were started while asleep | Do not start any while the state is not `running` |
| Silent after a call or after changing apps | Listener removed after the first tap | Leave it, and `resume()` when the page is visible |
| Silent after some minutes | A new AudioContext for each sound | One for the whole game |
| Works from the disk or locally, not online | Capital letters in the file name, absolute path | `file` names it |
| Music is silent although `play()` worked | The file comes from another site and goes through Web Audio | Put it next to the game |
| Everything half a second late | `<audio>` for effects, or silence in the file | Decoded buffers, cut the start |

## Verification

1. **Break it on purpose:** set the volume to 0, then misspell one file name. The probe names each of them. If it does not, it stands behind the game's scripts.
2. **Fresh profile, first visit:** silent until the first tap, no error, and the first tap itself is heard.
3. **Report after a whole round:** "Sound leaves the game", no cause left that is not explained.
4. **Pause, tap in the menu, go on:** silent during the pause, sound afterwards.
5. **Other tab for ten seconds and back; lock the screen and back:** sound comes back, at the latest with the next tap.
6. **Loudest moment:** no `clipped`.
7. **A file taken away:** the game runs on and names the file in the console.
8. **iPhone, with the switch on and off; an Android phone; Safari and Firefox on a computer.** NOT CHECKED if there was no device. An emulated phone in Chrome is Chrome and says nothing about this.
9. The probe is gone from the build.

## Output format

```markdown
# Sound repair: <game>
First report: <first line and causes> | Heard by a person: yes / no / NOT CHECKED
| Cause | Evidence | Place in the code | Repair | Report afterwards |
|---|---|---|---|---|
Devices: <browser, phone, switch on / off> or NOT CHECKED
Probe removed: yes / no
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

## Publishing on AI Game5

- The game runs in a frame inside the page of the site. Do not rely on a tap on the page around it: the first screen needs something to press **inside the game**.
- Take the probe out before you publish. Players do not need the box.
- "No sound on my phone" in the comments: ask for the phone, the browser and the silent switch before you change anything.
