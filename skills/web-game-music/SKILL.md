---
name: web-game-music
description: Adds background music to a browser game that loops without a gap, follows what happens in the game and behaves on phones, using plain Web Audio and no library. Covers checking a music file for a clean loop, repairing the seam, changing tracks on the beat, layers that come in when things get tense, lowering the music under important sounds, jingles, memory and download size, autoplay rules, calls and hidden tabs, and simple music made by code when there is no file. Use for "add background music", "there is a gap when the music loops", "music for the boss fight" or "music plays twice". Not for sound effects (`free-game-assets`) or for the sound systems of game engines.
---

# Web game music

Music does more for the mood of a small game than any other hour of work, and it is the first thing
players switch off when it is done badly: a hole at every loop, a hard cut when the boss appears,
two tracks at once, or a tune that plays on in a hidden tab. All of this has simple causes.

## When to use

- A browser game without music, or with music that has a gap, restarts on every screen or does not react.
- Any 2D or 3D game in plain JavaScript. With an engine, use its own sound system first and take
  the checks from here.

**Not a good fit:** short sound effects, spoken dialogue, or rhythm games, which also need input timing and calibration.

## Step 1: get the music

| Source | Watch out for |
|---|---|
| Free packs | Licence and credit line, saved next to the file (`free-game-assets`) |
| Commissioned or made yourself | Ask for: a loop of whole bars, the tempo, and separate layers of equal length |
| Made by an AI music service | Read the terms of the plan you used: some forbid use in products or claim rights. Note the date |
| Made by code (step 6) | Nobody else's rights, no download, but simple |

Two or three tracks are enough: menu, play, and one for danger. A loop of 45 to 90 seconds carries a small game;
under 20 seconds it gets on people's nerves.

## Step 2: check the loop

An `<audio loop>` element is not made for seamless loops: in Chrome even a perfect WAV file left a hole of about 8 ms at
every turn, while the player below left none. MP3 and AAC files can also get a little silence at the start and end when they are saved. So decode the file, look at the real samples, and loop between two exact points.

```js
// loop.js: works on an AudioBuffer
const db = (x) => 20 * Math.log10(Math.max(x, 1e-6));
export function findLoop(buffer, { bpm = 0, beats = 4, bars = 0, quiet = 0.003 } = {}) {       // where the music really starts and ends, in seconds
  const chans = Array.from({ length: buffer.numberOfChannels }, (_, c) => buffer.getChannelData(c)), loud = (i) => chans.some((d) => Math.abs(d[i]) > quiet);
  let a = 0, b = buffer.length - 1; while (a < b && !loud(a)) a++; while (b > a && !loud(b)) b--;
  const start = a / buffer.sampleRate, last = (b + 1) / buffer.sampleRate; if (!bpm) return { start, end: last, bars: null };
  const bar = (60 / bpm) * beats, w = Math.round(0.02 * buffer.sampleRate), power = []; let attack = 0, top = 0;
  for (let i = a; i + w <= b + 1; i += w) { let s = 0; for (const d of chans) for (let j = i; j < i + w; j++) s += d[j] * d[j]; power.push(s); top = Math.max(top, s); }
  power.forEach((x, i) => { if (i > 1 && x > top * 0.02 && x > 1.4 * power[i - 2]) attack = i * 0.02; });   // the last note that begins, not the last one that rings
  if (!bars) bars = Math.floor((attack + 0.05) / bar) + 1; const end = start + bars * bar;
  return { start, end: Math.min(end, buffer.duration), bars, off: +(last - end).toFixed(3) };   // off > 0: the last notes ring on; far below 0: wrong tempo or an unfinished bar
}
export function checkLoop(buffer, { start, end }) {
  const sr = buffer.sampleRate, A = Math.round(start * sr), B = Math.min(buffer.length, Math.round(end * sr)), n = Math.round(0.02 * sr); let jump = 0, usual = 0, peak = 0, sum = 0;
  for (let c = 0; c < buffer.numberOfChannels; c++) {
    const d = buffer.getChannelData(c); jump = Math.max(jump, Math.abs(d[A] - d[B - 1]));
    for (let i = A + 1; i < B; i++) { peak = Math.max(peak, Math.abs(d[i])); sum += d[i] * d[i]; if (i < A + n || i > B - n) usual = Math.max(usual, Math.abs(d[i] - d[i - 1])); }
  }
  const part = (from) => { let s = 0; for (let c = 0; c < buffer.numberOfChannels; c++) { const d = buffer.getChannelData(c); for (let i = from; i < from + n * 5; i++) s += (d[i] ?? 0) ** 2; } return db(Math.sqrt(s / (n * 5 * buffer.numberOfChannels))); };
  const level = db(Math.sqrt(sum / ((B - A) * buffer.numberOfChannels)));
  return { seconds: +(end - start).toFixed(3), click: jump > Math.max(0.02, usual * 2), jump: +jump.toFixed(3), hole: part(B - n * 5) < level - 25 || part(A) < level - 25, level: +level.toFixed(1), peak: +db(peak).toFixed(1), megabytes: +(buffer.length * buffer.numberOfChannels * 4 / 1048576).toFixed(1) };
}
// A new buffer that is exactly one loop. What rings on after the end is laid over the beginning, as if the music had been playing before.
export function bakeLoop(ctx, buffer, { start, end }, { tail = 2, edge = 0.004 } = {}) {
  const sr = buffer.sampleRate, A = Math.round(start * sr), n = Math.round((end - start) * sr), T = Math.min(Math.round(tail * sr), Math.max(0, buffer.length - A - n), n), E = Math.round(edge * sr), out = ctx.createBuffer(buffer.numberOfChannels, n, sr);
  for (let c = 0; c < buffer.numberOfChannels; c++) {
    const d = buffer.getChannelData(c), o = out.getChannelData(c); for (let i = 0; i < n; i++) o[i] = d[A + i] ?? 0;
    for (let i = 0; i < T; i++) o[i] += d[A + n + i] * (1 - i / T);
    if (T < E) for (let i = 0; i < E; i++) { o[i] *= i / E; o[n - 1 - i] *= i / E; }        // nothing to lay over: a fade too short to hear removes the click
  }
  return out;
}
```

- `hole: true`: silence at an edge. Pass the tempo to `findLoop`, or set the points by hand in an audio editor.
- `click: true`: run `bakeLoop`. It also saves the last notes, which a plain cut would chop off.
- Compare `bars` with what you hear or what the composer says, and pass it if it is wrong: a last bar in which no new note begins is not counted.
- Know the tempo. "About 120" is not enough: over 60 seconds an error of 0.5 beats per minute is a quarter of a second.

## Step 3: the player

One player for the whole game, created once. It does nothing when asked for the track that is already playing, which cures "the music
restarts on every screen" and "plays twice".

```js
// music.js: track = { layers: { base: AudioBuffer, drums: AudioBuffer }, bpm, beats, start, end, loop }. All layers have the same length.
export function createMusic(ctx, out = ctx.destination, { volume = 0.6 } = {}) {
  const master = ctx.createGain(), dip = ctx.createGain(), soft = ctx.createGain(); master.connect(soft).connect(dip).connect(out); let on = null, dipUntil = 0; const voices = new Set();
  const glide = (p, to, seconds, at = ctx.currentTime) => { if (p.cancelAndHoldAtTime) p.cancelAndHoldAtTime(at); else { const v = p.value; p.cancelScheduledValues(at); p.setValueAtTime(v, at); } p.setTargetAtTime(to, at, Math.max(0.005, seconds / 4)); };
  const curve = (rise) => Float32Array.from({ length: 33 }, (_, i) => (rise ? Math.sin : Math.cos)((i / 32) * Math.PI / 2));   // together they keep the loudness even
  const bar = (v, unit) => (v.track.bpm ? (60 / v.track.bpm) * (unit === "beat" ? 1 : v.track.beats ?? 4) : 0);
  function boundary(unit) {
    const soon = ctx.currentTime + 0.03, len = on && unit !== "now" ? bar(on, unit) : 0; if (!len || on.at > soon) return Math.max(soon, on && len ? on.at : 0);
    return on.at + Math.ceil((soon - on.at) / len) * len;
  }
  function voice(track, at, offset, fade, levels) {
    const v = { track, at, offset, fadeOutAt: Infinity, sources: [], layers: {}, up: ctx.createGain(), down: ctx.createGain() }; v.up.connect(v.down).connect(master);
    if (fade > 0.02) { v.up.gain.setValueAtTime(0, 0); v.up.gain.setValueCurveAtTime(curve(true), at, fade); }
    for (const [name, buffer] of Object.entries(track.layers)) {
      const s = ctx.createBufferSource(), g = ctx.createGain(); s.buffer = buffer; s.loop = track.loop !== false; s.loopStart = track.start ?? 0; s.loopEnd = track.end ?? buffer.duration;
      g.gain.value = levels[name] ?? 1; s.connect(g).connect(v.up); s.start(at, (track.start ?? 0) + offset); v.sources.push(s); v.layers[name] = g;
    }
    voices.add(v); v.sources[0].onended = () => { voices.delete(v); v.down.disconnect(); if (on === v) on = null; }; return v;
  }
  function leave(v, at, fade) {
    if (v.at >= at || v.at > ctx.currentTime) { v.sources.forEach((s) => s.stop()); voices.delete(v); v.down.disconnect(); return; }                   // never got to play
    v.fadeOutAt = at; const f = Math.max(0.02, fade); v.down.gain.setValueCurveAtTime(curve(false), at, f); v.sources.forEach((s) => s.stop(at + f + 0.05));
  }
  let last = null;                                                                    // the voice that is still heard while a change waits for the bar
  return {
    // when: "now", "beat" or "bar". follow: go on at the same place in the music (two versions of one piece).
    play(track, { when = "bar", fade = 0.6, follow = false, levels = {} } = {}) {
      if (on?.track === track) { for (const [n, x] of Object.entries(levels)) this.layer(n, x); return on.at; }
      if (last && last.fadeOutAt > ctx.currentTime && last.track === track && on) { leave(on, on.at, 0); last.down.gain.cancelScheduledValues(0); last.sources.forEach((s) => s.stop(1e9)); last.fadeOutAt = Infinity; on = last; last = null; return on.at; }   // changed our mind before the bar
      const waiting = on && on.at > ctx.currentTime && last?.fadeOutAt > ctx.currentTime, at = waiting ? on.at : boundary(when);
      let offset = 0; const from = waiting ? last : on; if (follow && from) { const len = (track.end ?? Object.values(track.layers)[0].duration) - (track.start ?? 0); offset = (from.offset + at - from.at) % len; }
      const old = on; if (old) { leave(old, at, waiting ? 0 : fade); if (!waiting) last = old; }
      on = voice(track, at, offset, old || when === "now" ? fade : 0, levels); return at;
    },
    stop(fade = 1) { if (on) { const v = on; on = null; leave(v, ctx.currentTime + 0.01, fade); } },
    layer(name, level, seconds = 1.5) { const g = on?.layers[name]; if (g) glide(g.gain, level, seconds); },
    volume(v) { glide(master.gain, v * v, 0.1); },                                   // squared: the middle of the slider sounds like the middle
    hush(on, to = 0.4) { glide(soft.gain, on ? to : 1, 0.3); },                       // while a pause menu is open
    duck(seconds = 0.6, to = 0.35) { const t = ctx.currentTime; glide(dip.gain, to, 0.12); dipUntil = Math.max(dipUntil, t + seconds); dip.gain.setTargetAtTime(1, dipUntil, 0.25); },
    jingle(buffer, { level = 1 } = {}) { const s = ctx.createBufferSource(), g = ctx.createGain(); s.buffer = buffer; g.gain.value = level * master.gain.value; s.connect(g).connect(out); s.start(); this.duck(buffer.duration, 0.05); return new Promise((r) => { s.onended = r; }); },
    beat() { if (!on?.track.bpm) return null; const t = ctx.currentTime - (ctx.outputLatency || 0) - on.at, b = (t + on.offset) / (60 / on.track.bpm); return b < 0 ? null : { count: Math.floor(b), inBar: Math.floor(b) % (on.track.beats ?? 4), phase: b % 1 }; },
    get playing() { return on?.track ?? null; }, get voices() { return voices.size; },
    init() { master.gain.value = volume * volume; return this; },
  }.init();
}
```

**Layers** are the cheapest way to make music react. All of them run from the start at the same time; the game only turns them up and down.

```js
music.play(field, { levels: { drums: 0 } });
music.layer("drums", enemiesNear ? 1 : 0);          // may be called every frame? No: only when the value changes
```

- Change on the bar, not at once: up to two seconds of waiting sound intended. For a hit or a death use `when: "now"` or a jingle.
- Wait before you relax: tension up at once, down only after 4 to 6 quiet seconds. Otherwise the music flickers.
- Pause menu: `music.hush(true)`, and `false` when it closes. The music goes on quietly; do not stop and restart it.
- `beat()` lets lamps, menus and enemies move in time. It is good enough to look at, not to judge key presses.

## Step 4: phones, tabs and permission

```js
// session.js
export function createSession({ onState = () => {} } = {}) {
  const ctx = new (window.AudioContext ?? window.webkitAudioContext)(); let wanted = false;
  const wake = ctx.resume.bind(ctx); ctx.resume = () => (document.hidden ? Promise.resolve() : wake());   // effect code often calls resume() itself: not in a hidden tab
  const go = () => { if (wanted && !document.hidden && ctx.state !== "running") ctx.resume().catch(() => {}); };
  for (const type of ["pointerup", "keydown", "touchend"]) addEventListener(type, () => { wanted = true; go(); }, true);   // browsers want a real tap first; after a phone call too
  document.addEventListener("visibilitychange", () => (document.hidden ? ctx.suspend() : go())); addEventListener("pageshow", go);
  ctx.onstatechange = () => onState(ctx.state); return ctx;
}
```

- Suspending the context freezes the music exactly where it is. Nothing has to be restarted.
- **A game that already has sound effects** usually has its own `AudioContext` and wakes it before every sound. Hand it this one instead, and delete the
  other. In a test game a result sound that came due in a hidden tab switched the music on again.
- A game made of classic scripts can load all this from one `<script type="module">`. That runs last, so call it as `window.music?.play(...)`, and start the right track once it is there.
- Call `music.play(...)` before the first tap if you like: it waits. Do not show an error, and do not add a "click for sound" page when the game has a start button anyway.
- Music and effects get separate volume controls and a mute that is one tap away, saved with the settings (`web-game-save`). Start at a moderate level.
- Use one context for the whole game. On iPhones the ring switch can silence Web Audio: a player without sound is not always a bug.

## Step 5: size and memory

A decoded track takes far more memory than its file: seconds x 48000 x channels x 4 bytes, so **three minutes in stereo are 66 MB**, whatever the file size.

| Do this | Saves |
|---|---|
| Loops of 60 seconds instead of songs of 3 minutes | Two thirds |
| Decode with `new OfflineAudioContext(2, 1, 32000).decodeAudioData(...)` | One third, hardly audible under a game |
| Mono for bass and drum layers | Half of that layer |
| Load the danger track after the first level has started | Loading time |
| Drop tracks that are not needed any more (`delete tracks.menu`) | All of it |

A very long track that never needs an exact loop or a layer may stay in an `<audio>` element, which streams it.
One format is enough: MP3 or AAC (`.m4a`) plays everywhere. 96 to 128 kbit/s will do.

## Step 6: no file? Let code play

```js
// compose.js: a loop of 8 bars in three layers, the same for the same seed. Nothing to download and nobody else's rights.
const MOODS = { calm: { bpm: 84, scale: [0, 2, 4, 7, 9], chords: [0, -3, -7, -5], third: [4, 3, 4, 4], wave: "triangle" }, bright: { bpm: 116, scale: [0, 2, 4, 7, 9], chords: [0, 7, 9, 5], third: [4, 4, 3, 4], wave: "square" }, tense: { bpm: 132, scale: [0, 2, 3, 7, 8], chords: [0, 0, -4, -5], third: [3, 3, 4, 4], wave: "sawtooth" } };
export async function compose({ mood = "calm", seed = 1, root = 45, rate = 32000 } = {}) {
  const m = MOODS[mood], beat = 60 / m.bpm, bars = 8, len = bars * 4 * beat, hz = (n) => 440 * 2 ** ((n - 69) / 12); let k = seed;
  const rng = () => { k = (k + 0x6d2b79f5) | 0; let t = Math.imul(k ^ (k >>> 15), 1 | k); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
  const noise = Float32Array.from({ length: rate }, () => rng() * 2 - 1);
  async function layer(write) {
    const c = new OfflineAudioContext(1, Math.ceil((len + 2) * rate), rate);
    const note = (t, n, dur, gain, type, cut = 2400) => { const o = c.createOscillator(), g = c.createGain(), f = c.createBiquadFilter(); o.type = type; o.frequency.value = hz(n); f.frequency.value = cut; g.gain.setValueAtTime(0, t); g.gain.linearRampToValueAtTime(gain, t + 0.012); g.gain.setTargetAtTime(0, t + dur * 0.6, dur * 0.25); o.connect(f).connect(g).connect(c.destination); o.start(t); o.stop(t + dur * 2.5); };
    const hit = (t, gain, high) => { const b = c.createBuffer(1, noise.length, rate); b.copyToChannel(noise, 0); const s = c.createBufferSource(), g = c.createGain(), f = c.createBiquadFilter(); f.type = "highpass"; f.frequency.value = high; s.buffer = b; g.gain.setValueAtTime(gain, t); g.gain.exponentialRampToValueAtTime(0.0001, t + 0.14); s.connect(f).connect(g).connect(c.destination); s.start(t); s.stop(t + 0.15); };
    const kick = (t) => { const o = c.createOscillator(), g = c.createGain(); o.frequency.setValueAtTime(140, t); o.frequency.exponentialRampToValueAtTime(45, t + 0.12); g.gain.setValueAtTime(0.8, t); g.gain.exponentialRampToValueAtTime(0.0001, t + 0.3); o.connect(g).connect(c.destination); o.start(t); o.stop(t + 0.31); };
    write({ note, hit, kick }); const b = await c.startRendering(), d = b.getChannelData(0), n = Math.round(len * rate), out = new AudioBuffer({ length: n, numberOfChannels: 1, sampleRate: rate }), o = out.getChannelData(0);
    for (let i = 0; i < d.length; i++) o[i % n] += d[i]; return out;                 // the ringing end goes back to the beginning
  }
  const at = (bar, b) => (bar * 4 + b) * beat, chord = (bar) => (bar >> 1) % 4;
  const base = await layer(({ note }) => { for (let bar = 0; bar < bars; bar++) { const i = chord(bar), r = root + m.chords[i]; for (const n of [12, 12 + m.third[i], 19]) note(at(bar, 0), r + n, beat * 3.6, 0.07, "triangle", 1200); for (let b = 0; b < 4; b += mood === "calm" ? 2 : 1) note(at(bar, b), r - (r > 40 ? 12 : 0), beat * 0.8, 0.18, "triangle", 500); } });
  const lead = await layer(({ note }) => { const phrase = Array.from({ length: 8 }, () => (rng() < 0.7 ? Math.floor(rng() * 7) : -1)); for (let bar = 0; bar < bars; bar++) phrase.forEach((p, i) => { const x = bar % 4 === 3 && i > 3 ? Math.floor(rng() * 7) : p; if (x >= 0) note(at(bar, i / 2), root + 24 + m.scale[x % 5] + 12 * Math.floor(x / 5), beat * 0.45, 0.17, m.wave, 1800); }); });
  const drums = await layer(({ hit, kick }) => { for (let bar = 0; bar < bars; bar++) for (let b = 0; b < 4; b++) { if (b % 2 === 0) kick(at(bar, b)); else hit(at(bar, b), 0.6, 1200); hit(at(bar, b + 0.5), 0.25, 5000); } });
  return { layers: { base, lead, drums }, bpm: m.bpm, beats: 4 };
}
```

Try ten seeds, listen, and write down the good ones. It is background music, not a hit. Never pick a new random tune at every start.

## Step 7: how loud

```js
// loudest.js: the loudest 50 ms, in dB, that passes through a node while something plays
export async function loudest(node, play, ms = 800) {
  const a = node.context.createAnalyser(), n = Math.round(node.context.sampleRate * 0.05), d = new Float32Array(a.fftSize = 4096); let top = 0; node.connect(a); play();
  for (const end = performance.now() + ms; performance.now() < end; await new Promise((r) => setTimeout(r, 15))) { a.getFloatTimeDomainData(d); let s = 0; for (const x of d.subarray(-n)) s += x * x; top = Math.max(top, Math.sqrt(s / n)); }
  node.disconnect(a); return +(20 * Math.log10(Math.max(top, 1e-6))).toFixed(1);
}
```

- Music sits **below** the effects: 6 to 10 dB below the one you hear most often. Effects and music each go through a gain node of their own; measure
  both. Do not trust a default: in a test game music at `volume` 0.5 was louder than the most frequent effect.
- Then check with eyes closed: can you hear every important sound?
- A layer that comes in for danger must be noticed: at least 1 dB more in total, or a clearly different sound such as drums.
- Bring all tracks to one level: compare `level` from `checkLoop` and turn the louder ones down. A difference of 3 dB is heard.
- `duck()` for a voice, a warning or a big hit. Not for every coin.
- Listen on a phone speaker: bass lines vanish there. If the tune is gone, move it up an octave.

## Verification

1. **Seam:** listen across the loop point five times with headphones, and `checkLoop` on the final buffer: no `click`, no `hole`.
2. **Change:** switch tracks at a random moment, twice quickly, and back again before the bar. Never two tracks at full level, never silence.
3. **Once:** visit every screen and restart ten times. `music.voices` is 1.
4. **Layers** still fit after 10 minutes: they start together and never drift apart, unless their lengths differ. Compare the lengths in samples.
5. **Hidden tab, screen lock, phone call:** silent within a moment, goes on at the same place afterwards.
6. **First visit:** silent until the first tap, no error in the console, then music.
7. **Settings** for music and effects work separately and survive a reload.
8. Ask one person to play for ten minutes, then whether the music annoyed them.

## Output format

```markdown
# Music: <game name>
| Track | Where | Source and licence | Tempo, bars | Loop: click / hole | Level | Memory |
|---|---|---|---|---|---|---|
Reacts to: <what, which layer> | Total download: <MB> | Listened to by: <who, on what device, or nobody>
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

An AI cannot hear the result. Say so, and name what a person still has to listen to.

## Publishing on AI Game5

- Music files go into the upload with relative paths. Large files make the first visit slow: load all but the first track later.
- Put credits for the music in the game or its description.
