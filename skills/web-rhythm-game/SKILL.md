---
name: web-rhythm-game
description: Builds rhythm games for the browser, and any game where something has to happen on the beat of the music, with plain Web Audio and no engine. Covers a clock that follows what the player hears instead of frames or setTimeout, the delay of speakers and Bluetooth headphones with a tap test to correct it, finding tempo and first beat of a song, writing note charts as text and checking them, fair timing windows, scoring, pausing with a count-in, and a robot player that proves the timing. Use for "make a rhythm game", "the notes drift away from the music", "taps count as late on my phone", "find the BPM of this song" or "make enemies jump on the beat". Not for background music that only accompanies the game (`web-game-music`) or for making sound effects.
---

# Web rhythm game

In a rhythm game 50 milliseconds decide between "Perfect" and "Miss". Most homemade ones fail there and not in the graphics: notes are
moved by frames and drift, the press is measured when the frame is drawn, and Bluetooth headphones make every hit late.

## When to use

- Falling notes, tapping games, drumming, "press when the ring closes".
- Other games with a beat: enemies that step on the beat, platforms that switch with the bar.
- A rhythm game that feels unfair, or gets worse the longer the song lasts.

**Not a good fit:** music that only accompanies (`web-game-music`), live music with several players over the internet, songs you have no right to use.

## Step 1: the song

- **Rights first.** Music that people know is not free, not even 10 seconds of it. Your own, bought with a licence for games, or CC0 / CC BY with credit.
- Steady tempo, clear drums, 60 to 120 seconds, 90 to 140 BPM for a first song.
- Decode it into an `AudioBuffer`. An `<audio>` element starts late and reports its position too roughly.

## Step 2: one clock, and it is the song

```js
// clock.js: time in the song as the player HEARS it. offset: seconds the sound arrives later than the browser believes, from step 3.
export function createSongClock(ctx, { offset = 0 } = {}) {
  let src = null, zero = null, held = 0, last = -Infinity;                             // zero: context time at which second 0 of the song leaves the program
  function audible(perf) {                                                              // which context time comes out of the speaker at this performance.now()?
    const now = performance.now(), guess = ctx.currentTime - (ctx.outputLatency || ctx.baseLatency || 0) + (perf - now) / 1000, s = ctx.getOutputTimestamp?.();
    if (!s?.performanceTime || !s.contextTime) return guess; const t = s.contextTime + (perf - s.performanceTime) / 1000; return Math.abs(t - guess) < 0.5 ? t : guess;      // some browsers report nonsense
  }
  return {
    play(buffer, out = ctx.destination, { from = 0, lead = 2 } = {}) {                  // lead: seconds of silence in which the first notes can already be seen
      this.stop(); src = ctx.createBufferSource(); src.buffer = buffer; src.connect(out); const at = ctx.currentTime + lead + 0.05; src.start(at, Math.max(0, from)); zero = at - from; last = -Infinity; const me = src; return new Promise((r) => { me.onended = () => { const end = me === src; if (end) this.stop(); r(end); }; });      // true: played to the end
    },
    time() { if (zero === null) return held; const t = audible(performance.now()) - zero - offset; return (last = Math.max(last, t)); },        // for drawing: never runs backwards
    at(e) { return zero === null ? held : audible(e.timeStamp || performance.now()) - zero - offset; },                                 // for judging: when the finger came down, not when the code noticed
    schedule: (songTime) => zero + songTime,                                            // for sounds that belong to a beat
    stop() { if (src) { held = this.time(); const s = src; src = null; zero = null; try { s.stop(); } catch { /* not started yet */ } } return held; },
    set offset(v) { offset = v; last = -Infinity; }, get offset() { return offset; }, get running() { return zero !== null; },
  };
}
```

- The offset is in both, `time()` and `at()`. If only the judging is corrected, a note crosses the line 200 ms before a Bluetooth player hears it.
- Position of a note: `y = hitLine - (note.t - clock.time()) * speed`. Never `y += speed`.
- Everything that belongs to the beat comes from `clock.time()`: `beat = (time - first) * bpm / 60`.
- Judge in the event itself with `clock.at(event)`. For a gamepad use `{ timeStamp: pad.timestamp }`.
- `pointerdown` and `keydown`, never `click`. Ignore `event.repeat`. `touch-action: none` on the play field.
- Create the context with `{ latencyHint: "interactive" }` and call `ctx.resume()` in the tap that starts the game. A context created earlier is silent and its clock stands still.

## Step 3: let the player correct the delay

The browser knows part of the delay at best. Bluetooth adds 100 to 300 ms. So: play clicks, let the player tap along, take the middle.

```js
// calibrate.js: errors in seconds, tap minus beat.
export const median = (a) => { const s = [...a].sort((x, y) => x - y), m = s.length >> 1; return s.length % 2 ? s[m] : (s[m - 1] + s[m]) / 2; };
export function offsetFrom(errors, { skip = 4, min = 10 } = {}) {                       // the first taps are only finding the beat
  const e = errors.slice(skip); if (e.length < min) return { ok: false, why: "too few taps" };
  const m = median(e), spread = median(e.map((x) => Math.abs(x - m))); if (spread > 0.04) return { ok: false, why: "too uneven, try again" };
  return { ok: true, offset: +m.toFixed(3), spread: +spread.toFixed(3) };
}
export function clickTrack(ctx, { bpm = 100, beats = 20 } = {}) {                       // play it with the same clock, offset 0
  const sr = ctx.sampleRate, b = ctx.createBuffer(1, Math.ceil(((beats * 60) / bpm + 0.5) * sr), sr), d = b.getChannelData(0);
  for (let k = 0; k < beats; k++) { const at = Math.round(((k * 60) / bpm) * sr), f = k % 4 ? 1000 : 1500; for (let i = 0; i < sr * 0.04; i++) d[at + i] = 0.6 * Math.sin((2 * Math.PI * f * i) / sr) * Math.exp(-i / (sr * 0.008)); }
  return b;
}
export const errorTo = (t, bpm) => { const p = 60 / bpm; return t - Math.round(t / p) * p; };      // only right up to half a beat: 300 ms at 100 BPM
```

- Offer it before the first song and in the settings, about 15 seconds. "Tap with what you **hear**", no moving picture.
- Save the result, with a "+ / -" of 10 ms beside it. A new pair of headphones means a new test.
- After each song compare: if the hits are on average more than 25 ms late or early, offer to correct it. Never change it silently.

## Step 4: tempo and first beat

If you made the song, you know both. Otherwise measure:

```js
// tempo.js: works on an AudioBuffer. A proposal, to be checked by ear.
export function onsets(buffer, hop = 0.005) {                                          // how much louder it gets, in three ranges of pitch
  const sr = buffer.sampleRate, w = Math.round(sr * hop), n = Math.floor(buffer.length / w), chans = Array.from({ length: buffer.numberOfChannels }, (_, c) => buffer.getChannelData(c)), k1 = 1 - Math.exp((-2 * Math.PI * 150) / sr), k2 = 1 - Math.exp((-2 * Math.PI * 2500) / sr), flux = new Float32Array(n); let a = 0, b = 0, old = null;
  for (let f = 0; f < n; f++) {
    const e = [0, 0, 0]; for (let i = f * w; i < (f + 1) * w; i++) { let x = 0; for (const d of chans) x += d[i]; x /= chans.length; a += k1 * (x - a); b += k2 * (x - b); const m = b - a, h = x - b; e[0] += a * a; e[1] += m * m; e[2] += h * h; }
    const now = e.map((x) => Math.log(1e-5 + x / w)); if (old) for (let j = 0; j < 3; j++) flux[f] += Math.max(0, now[j] - old[j]); old = old ? old.map((o, j) => Math.max(now[j], o - 0.35)) : now;       // old falls slowly, so that a buzzing bass is one onset
  }
  return { flux, hop: w / sr };
}
export function findTempo(buffer, { min = 70, max = 180 } = {}) {
  const { flux, hop } = onsets(buffer), n = flux.length, mean = flux.reduce((s, x) => s + x, 0) / n, f = flux.map((x) => Math.min(x, mean * 12)), at = (x) => { const i = Math.round(x); return Math.max(f[i] ?? 0, 0.7 * (f[i - 1] ?? 0), 0.7 * (f[i + 1] ?? 0)); };
  const auto = []; for (let lag = Math.floor(60 / max / hop); lag <= Math.ceil(60 / min / hop); lag++) { let s = 0; for (let i = 4 * lag; i < n; i++) s += f[i] * (f[i - lag] + 0.5 * f[i - 2 * lag] + 0.5 * f[i - 4 * lag]); const bpm = 60 / (lag * hop); auto.push([s / (n - 4 * lag) * Math.exp(-0.5 * (Math.log2(bpm / 118) / 0.9) ** 2), lag]); }
  const peaks = auto.filter((x, i) => x[0] >= (auto[i - 1]?.[0] ?? 0) && x[0] >= (auto[i + 1]?.[0] ?? 0)).sort((x, y) => y[0] - x[0]).slice(0, 4);
  const comb = (p, ph, lo = 0, hi = n) => { let s = 0, c = 0; for (let x = ph + Math.ceil((lo - ph) / p) * p; x < hi; x += p) { s += at(x); c++; } return s / Math.max(1, c); };
  let best = { s: -1 }; for (const [w, lag] of peaks) for (let p = lag * 0.985; p <= lag * 1.015; p += (2 * lag) / n) for (let ph = 0; ph < p; ph += 1) { const s = comb(p, ph) * (w / peaks[0][0]) ** 0.5; if (s > best.s) best = { s, p, ph }; }
  for (const step of [0.25, 0.05]) { const o = best; for (let i = -4; i <= 4; i++) for (let j = -4; j <= 4; j++) { const p = o.p + (i * step * o.p) / n, ph = o.ph + j * step * 2, s = comb(p, ph); if (s > best.s || (i === -4 && j === -4 && step === 0.25)) best = { s, p, ph }; } }
  const { p, ph } = best, parts = [0, 1, 2, 3].map((q) => { let top = [-1, 0]; for (let d = -p / 4; d < p / 4; d++) { const s = comb(p, ph + d, (q * n) / 4, ((q + 1) * n) / 4); if (s > top[0]) top = [s, d]; } return top[1] * hop; });
  const bpm = 60 / (p * hop), period = 60 / bpm, late = (((ph * hop) % period) + period) % period, first = period - late < 0.012 ? 0 : late;      // just before the next beat: it is the beat at 0
  return { bpm: +bpm.toFixed(2), first: +first.toFixed(3), steady: Math.max(...parts) - Math.min(...parts) < 0.04, also: [+(bpm / 2).toFixed(2), +(bpm * 2).toFixed(2)] };
}
```

- Nearly every produced song has a whole number: 127.98 means 128. Round, then check the **end** of the song.
- Listen to the song with clicks on every beat, at the start and in the last 20 seconds. This is the only proof.
- `steady: false`: played by hand, or two tempos. Take another song.
- Half and double tempo are both "right". Take the one you nod to. Which beat is the "one" is for your ears.

## Step 5: the chart

Written as text, one row per lane, one character per sixteenth, bars separated by `|`. It can be read, edited and compared.

```js
// chart.js: song = { bpm, first, lanes: ["x...x...|..x...x.", "....x...|x...x..."], steps: 16 }
export function readChart({ bpm, first = 0, lanes, steps = 16 }) {
  const step = 240 / bpm / steps, notes = [];
  lanes.forEach((row, lane) => row.split("|").forEach((bar, b) => { const s = bar.replace(/\s/g, ""); if (s.length !== steps) throw Error(`lane ${lane + 1}, bar ${b + 1}: ${s.length} characters, not ${steps}`); [...s].forEach((c, i) => { if (c !== ".") notes.push({ t: first + (b * steps + i) * step, lane, bar: b + 1 }); }); }));
  return notes.sort((a, b) => a.t - b.t || a.lane - b.lane);
}
export function checkChart(notes, { length, fingers = 2, sameLane = 0.16, perSecond = 6 } = {}) {
  const out = [], times = [...new Set(notes.map((n) => +n.t.toFixed(4)))]; if (!notes.length) return ["no notes"]; if (notes[0].t < 1) out.push("first note comes before second 1"); if (length && notes.at(-1).t > length - 0.5) out.push("notes after the end of the song");
  for (const t of times) { const k = notes.filter((n) => Math.abs(n.t - t) < 0.001); if (k.length > fingers) out.push(`bar ${k[0].bar}: ${k.length} notes at once`); }
  const lastIn = {}; for (const n of notes) { if (n.t - (lastIn[n.lane] ?? -9) < sameLane) out.push(`bar ${n.bar}, lane ${n.lane + 1}: ${Math.round((n.t - lastIn[n.lane]) * 1000)} ms after the one before`); lastIn[n.lane] = n.t; }
  let most = 0; notes.forEach((n, i) => { let c = 0; while (notes[i + c] && notes[i + c].t < n.t + 2) c++; if (c / 2 > most) most = c / 2; }); if (most > perSecond) out.push(`${most} notes a second in the hardest place`); return out;
}
export function suggestChart(flux, hop, { bpm, first, steps = 16, bars, density = 0.25 }) {     // where the song itself has accents. A first draft for one lane
  const step = 240 / bpm / steps, power = Array.from({ length: bars * steps }, (_, i) => { const c = Math.round((first + i * step) / hop); let m = 0; for (let k = c - 4; k <= c + 4; k++) m = Math.max(m, flux[k] ?? 0); return m * (i % 4 ? 1 : 1.3); });
  const limit = [...power].sort((a, b) => b - a)[Math.floor(power.length * density)]; return Array.from({ length: bars }, (_, b) => power.slice(b * steps, (b + 1) * steps).map((p) => (p > limit ? "x" : ".")).join("")).join("|");
}
```

- A note must be **audible** in the song: drum, melody or voice. Notes that only fill space feel random.
- Easy: quarters only, two lanes. Normal: eighths. Hard: sixteenths in short runs. Build easy first, leave out notes instead of slowing down.
- Repeat a pattern when the music repeats. Rest for one bar before it gets harder.
- Four lanes at most on a phone, each at least 60 px wide.

## Step 6: judge and score

```js
// judge.js: windows in seconds, to either side
export const WINDOWS = { perfect: 0.045, good: 0.09, ok: 0.135 };
export function createJudge(notes, { windows = WINDOWS } = {}) {
  const names = Object.keys(windows), wide = windows[names.at(-1)], open = notes.map((n) => ({ ...n, result: null })), worth = { perfect: 1, good: 0.7, ok: 0.4, miss: 0 }, count = { perfect: 0, good: 0, ok: 0, miss: 0 }, errors = []; let from = 0, combo = 0, best = 0, stray = 0;
  const settle = (n, r) => { n.result = r; count[r]++; combo = r === "miss" ? 0 : combo + 1; best = Math.max(best, combo); return n; };
  return {
    notes: open,
    press(lane, t) {                                                                    // the earliest open note of this lane that is still in reach
      for (let i = from; i < open.length && open[i].t <= t + wide; i++) { const n = open[i], e = t - n.t; if (n.lane !== lane || n.result || e > wide) continue; errors.push(e); settle(n, names.find((k) => Math.abs(e) <= windows[k])); return { result: n.result, error: e, note: n, combo }; }
      stray++; return null;                                                             // nothing there: no punishment, or children give up
    },
    update(t) { const gone = []; for (let i = from; i < open.length && open[i].t < t - wide; i++) if (!open[i].result) gone.push(settle(open[i], "miss")); while (from < open.length && open[from].result) from++; return gone; },      // t: the time used for judging
    get score() { const done = open.filter((n) => n.result).length, sum = Object.entries(count).reduce((s, [k, c]) => s + worth[k] * c, 0); return { ...count, combo, best, stray, accuracy: done ? sum / done : 1, final: open.length ? sum / open.length : 0, late: errors.length ? errors.reduce((s, x) => s + x, 0) / errors.length : 0, over: done === open.length }; },
  };
}
```

- Call `judge.update(clock.time())` every frame.
- Show "early" or "late" beside anything that is not perfect. Without it nobody can improve.
- Do not play a sound on each press: it comes late by the whole delay and makes players late too. Flash the lane at once instead. The song is the feedback.
- Failing in the middle of a song is no fun for beginners: let them finish, and give stars at 60, 80 and 95 % of `final`.
- Below 100 BPM or for small children widen all windows by a half.

## Step 7: pause and put together

```js
const ctx = new AudioContext({ latencyHint: "interactive" }), clock = createSongClock(ctx, { offset: saved.offset ?? 0 }), judge = createJudge(readChart(SONG)); let place = 0;
const awake = async () => { await Promise.race([ctx.resume(), new Promise((r) => setTimeout(r, 500))]); return ctx.state === "running"; };
for (const type of ["pointerup", "keydown"]) addEventListener(type, () => { if (ctx.state !== "running") ctx.resume(); }, true);      // any click or key wakes the sound
const start = async () => { if (!(await awake())) return askForTap(); place = 0; begin(); };      // called by the tap on "Play". A new round also needs a new judge
const begin = (from = 0, lead = 2) => clock.play(buffer, ctx.destination, { from, lead }).then((end) => end && showResult(judge.score));
function pause() { if (clock.running) place = Math.max(place, clock.stop()); }         // menu, hidden tab, lost focus. max: pausing again during the count-in must not go back further
function resume() { ctx.resume(); const from = Math.max(0, Math.min(place, SONG.length) - 1.5); begin(from, 1.5); }      // back a little, with time to get ready. Notes already judged stay judged
addEventListener("keydown", (e) => { const lane = KEYS.indexOf(e.code); if (lane >= 0 && !e.repeat && clock.running) { e.preventDefault(); show(judge.press(lane, clock.at(e))); } });
field.addEventListener("pointerdown", (e) => { const r = field.getBoundingClientRect(); if (clock.running) show(judge.press(Math.floor(((e.clientX - r.left) / r.width) * LANES), clock.at(e))); });
function frame() { if (clock.running) judge.update(clock.time()); draw(clock.time()); requestAnimationFrame(frame); }
```

- Keys by position (`e.code`): D F J K for four lanes, so that both hands rest.
- A hidden tab **must** pause: the song goes on there, but drawing does not.
- A gamepad button does not unlock sound: `ctx.resume()` then waits forever and the game hangs. `askForTap` stays in the menu and says "click or press a key once".
- Two fingers at once are two `pointerdown` events. Test chords on a touch screen.

## Step 8: action games on the beat

Running, jumping and fighting to the music need one thing more: the press and what it does are not at the same moment. The note is the moment to **press**. The obstacle arrives when the jump is at its highest.

```js
// action.js: everything is a function of the song time, nothing is counted up per frame. So it is right after a pause and at every frame rate
export const jumpHeight = (t, pressed, { air = 0.42, high = 120 } = {}) => { const k = (t - pressed) / air; return k > 0 && k < 1 ? 4 * high * k * (1 - k) : 0; };      // pressed = clock.at(event)
export const hazardX = (note, t, { player, speed, air = 0.42 }) => player + (note.t + air / 2 - t) * speed;                    // the obstacle is at the player half a jump after the press
export const hop = (t, { bpm, first = 0, every = 1, high = 40, part = 0.5 }) => { const b = (t - first) * bpm / 60 / every, k = (b - Math.floor(b)) / part; return { step: Math.floor(b), height: k < 1 ? 4 * high * k * (1 - k) : 0 }; };      // enemies: step says which tile, height how far up
```

- **The judge decides, not the collision.** A press 0.13 s early counts as "ok", but the figure is landing when the obstacle comes. So after any press that counted, the obstacle does no harm. Only a "miss" makes the figure stumble.
- Draw the mark for the press where the obstacle is at `note.t`: `player + air / 2 * speed`. Players look there, not at the figure.
- `air` is shorter than the shortest gap between two notes: 0.42 s fits quarters up to 140 BPM.
- A miss costs points, not the round. The song goes on.

## Verification

1. **No drift:** clicks on every beat of the chart, laid over the song. As exact in the last 20 seconds as at the start.
2. **Robot:** calls `press` at every `note.t`: 100 % perfect. With 60 ms added: all "good", and `late` says 0.06. With random errors of ±30 ms: still perfect.
3. **Real events:** let the robot dispatch real key events in the browser during a whole song, with 30 % of the frames blocked for 100 ms. The accuracy hardly changes.
4. **Calibration:** taps that are all 180 ms late give an offset of 0.18, and the same taps are perfect afterwards. With this offset a note is drawn on the line at the moment that `press` calls exact. Wild tapping is rejected.
5. **Pause** in the middle, three times: notes and song still fit, no note is judged twice. Four pauses within two seconds: the song goes back 1.5 seconds, not eight.
6. `checkChart` lists nothing.
7. **People:** three persons who do not know the song play "easy" and reach 60 % at the second try.
8. **Real devices:** one phone with its speaker, one with Bluetooth headphones after the test. Mark NOT CHECKED if you have none.

## Output format

```markdown
# Rhythm game: <title>
Song: <title, author, licence, link> | BPM <n> | first beat <s> | length <s> | checked by ear at the end: <yes / no>
| Level | Notes | Notes per second (most) | Lanes | Checks |
|---|---|---|---|---|
Checks: | # | Check | PASS / FAIL / NOT CHECKED | Evidence |
```

An AI cannot hear whether the notes fit the song, nor feel the timing. Say so, and name who listened.

## Publishing on AI Game5

- Name the song and its licence in the description.
- One song of 90 seconds as `.m4a` or `.mp3` at 128 kbit/s is about 1.4 MB. Load the first song only, the others when chosen.
- Leaderboards per song and level, with `final` as the score. The offset stays on the device: it belongs to the headphones, not to the account.
