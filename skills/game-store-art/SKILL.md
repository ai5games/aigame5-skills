---
name: game-store-art
description: Makes the cover, screenshots and a short clip for a browser game's store page from the game itself, with no image-generation service, API key or design tool. Covers picking moments that show the game, a canvas composer that lays out subject, background and title and exports several sizes, a readability test at thumbnail size, and recording gameplay in the browser. Use before publishing, when the cover is a plain screenshot, or when few people click the game. Not for in-game sprites (`free-game-assets`), not for Steam capsule rules (`steam-store-launch`).
---

# Game store art

Players choose from a wall of small pictures in about a second. A shrunken screenshot
loses there: the hero is ten pixels tall and the HUD is noise. This skill builds a cover
with one large subject from the game's own art, checks it at the size people really see, and
takes honest screenshots.

## Ground rules

1. **Only what is in the game.** No scenes, characters or features it does not have.
2. **Screenshots are real play.** Never painted, never generated, no debug panels, local
   paths, account names or notifications in view.
3. **Use what the author already has.** If they supply a cover, check it and stop.
4. **Rights:** only art and fonts the game may use for promotion. No famous characters, logos or real people.
5. Ask before installing anything or using a paid service. This skill needs neither.
6. Work in a folder **outside** the game's upload folder.

## Step 1: look at the game first

Play it, or drive it with browser automation. Write down three lines before drawing anything:

- **Subject:** the one thing a player would describe ("the cat on the rocket").
- **Action:** what it does (flies, stacks, dodges). A cover shows a verb, not a lineup.
- **Mood and colours:** the two strongest colours in play.

If the three lines could describe a hundred other games, pick a more specific moment.

## Step 2: screenshots

Viewport 1600×900 for landscape games (900×1600 for portrait), 3 to 5 pictures, all the same shape:

| # | Moment | Test |
|---|---|---|
| 1 | The core action at its busiest that is still readable | Someone who never played can say what you do |
| 2 | A different place, enemy or level | Clearly different colours or layout from 1 |
| 3 | The payoff: a combo, a boss, a finished build | Something large is happening |
| 4 | Progress: upgrades or a level map, if the game has it | At most one menu picture in the set |

Reach late moments with a debug start or a prepared save, and say so in the report. Take
the picture a few frames after the event, when effects are at their largest. Hide the
mouse pointer. Save as WebP or JPEG at quality 0.9; PNG only for pixel art.

Do not read a WebGL canvas with `toBlob` later on: it is often empty by then. Take a browser
screenshot, or call `toBlob` directly after `renderer.render(...)` in the same frame.

## Step 3: gather the pieces for the cover

- **Subject:** the largest version that exists: the sprite file, the SVG, or the game's own
  draw function called at 4 to 8 times the size. Transparent background. For 3D, hide the UI,
  move the camera close, and render with a transparent clear colour.
- **Background:** a real scene without the HUD, or the game's colours as a gradient.
- **Title:** the game's own logo or font if there is one.

## Step 4: compose

```js
// compose.js: draws a cover on a canvas. All positions are fractions of the picture (0 to 1).
export function trim(img) {                                         // cut transparent margins, or the subject ends up small
  const w = img.naturalWidth || img.width, h = img.naturalHeight || img.height, c = document.createElement("canvas"); c.width = w; c.height = h;
  const g = c.getContext("2d", { willReadFrequently: true }); g.drawImage(img, 0, 0, w, h); const d = g.getImageData(0, 0, w, h).data;
  let l = w, t = h, r = -1, b = -1;
  for (let y = 0; y < h; y++) for (let x = 0; x < w; x++) if (d[(y * w + x) * 4 + 3] > 8) { l = Math.min(l, x); r = Math.max(r, x); t = Math.min(t, y); b = y; }
  if (r < 0) throw new Error("the subject picture is empty");
  const o = document.createElement("canvas"); o.width = r - l + 1; o.height = b - t + 1; o.getContext("2d").drawImage(c, -l, -t); return o;
}
export async function compose({ width = 1600, height = 900, background, focus = [0.5, 0.5], blur = 0, dim = 0.25,
  subject, subjectBox = [0.5, 0.04, 0.46, 0.74], tilt = 0, outline = "", pixelArt = false,
  title = "", titleBox = [0.05, 0.1, 0.46, 0.5], font = "system-ui, sans-serif", weight = 900, align = "left", fill = "#fff", stroke = "#10131f" }) {
  const c = document.createElement("canvas"); c.width = width; c.height = height;
  const g = c.getContext("2d"), px = ([x, y, w, h]) => [x * width, y * height, w * width, h * height];
  if (Array.isArray(background)) {                                  // colours from top to bottom
    const k = g.createLinearGradient(0, 0, 0, height);
    background.forEach((col, i) => k.addColorStop(background.length > 1 ? i / (background.length - 1) : 0, col));
    g.fillStyle = k; g.fillRect(0, 0, width, height);
  } else if (background) {                                          // fill the frame, never stretch; keep the focus point in view
    const iw = background.naturalWidth || background.width, ih = background.naturalHeight || background.height;
    const s = Math.max((width + blur * 4) / iw, (height + blur * 4) / ih), w = iw * s, h = ih * s;
    const x = Math.min(-blur * 2, Math.max(width + blur * 2 - w, width / 2 - focus[0] * w)), y = Math.min(-blur * 2, Math.max(height + blur * 2 - h, height / 2 - focus[1] * h));
    g.imageSmoothingEnabled = !pixelArt; g.filter = blur ? `blur(${blur}px)` : "none"; g.drawImage(background, x, y, w, h); g.filter = "none";
    g.fillStyle = `rgba(0,0,0,${dim})`; g.fillRect(0, 0, width, height);
  }
  if (subject) {
    subject = trim(subject);
    const iw = subject.naturalWidth || subject.width, ih = subject.naturalHeight || subject.height, [x, y, w, h] = px(subjectBox);
    let s = Math.min(w / iw, h / ih); if (pixelArt && s > 1) s = Math.floor(s);          // whole steps keep pixels square
    const dw = iw * s, dh = ih * s, art = document.createElement("canvas"), pad = Math.ceil(height * 0.02);
    art.width = Math.ceil(dw) + pad * 2; art.height = Math.ceil(dh) + pad * 2;
    const a = art.getContext("2d"); a.imageSmoothingEnabled = !pixelArt;
    if (outline) {                                                  // a solid edge separates the subject from a busy background
      const r = height * 0.008; for (let i = 0; i < 24; i++) a.drawImage(subject, pad + Math.cos(i / 24 * 6.2832) * r, pad + Math.sin(i / 24 * 6.2832) * r, dw, dh);
      a.globalCompositeOperation = "source-in"; a.fillStyle = outline; a.fillRect(0, 0, art.width, art.height); a.globalCompositeOperation = "source-over";
    }
    a.drawImage(subject, pad, pad, dw, dh);
    g.save(); g.translate(x + w / 2, y + h / 2); g.rotate(tilt * Math.PI / 180); g.imageSmoothingEnabled = !pixelArt;
    g.shadowColor = "rgba(0,0,0,.45)"; g.shadowBlur = height * 0.03; g.shadowOffsetY = height * 0.012;
    g.drawImage(art, -art.width / 2, -art.height / 2); g.restore();
  }
  let size = 0;
  if (title) {                                                      // "\n" in the title chooses the line breaks
    await document.fonts.load(`${weight} 100px ${font}`, title);
    const [x, y, w, h] = px(titleBox), lines = title.split("\n"), edge = 0.16;
    const set = (n) => { size = n; g.font = `${weight} ${n}px ${font}`; };
    set(100); set(Math.floor(Math.min(100 * w / Math.max(...lines.map((l) => g.measureText(l).width + 100 * edge)), h / (lines.length * 1.08))));
    g.textBaseline = "middle"; g.textAlign = align; g.lineJoin = "round"; g.lineWidth = size * edge; g.strokeStyle = stroke; g.fillStyle = fill;
    const top = y + (h - lines.length * size * 1.08) / 2;
    lines.forEach((l, i) => { const ly = top + (i + 0.5) * size * 1.08, lx = align === "center" ? x + w / 2 : x + size * edge / 2; g.strokeText(l, lx, ly); g.fillText(l, lx, ly); });
  }
  return { canvas: c, titleSize: size, titleBox: title ? titleBox : null, subjectBox: subject ? subjectBox : null, fill, stroke };
}
export const loadImage = async (url) => { const i = new Image(); i.src = url; await i.decode(); return i; };
export const toFile = (canvas, type = "image/webp", quality = 0.92) => new Promise((ok) => canvas.toBlob(ok, type, quality));
```

A page that uses it, for example `cover.html` in the work folder, served over `http://`:

```js
import { compose, loadImage } from "./compose.js";
import { checkCover } from "./check.js";
const look = { background: await loadImage("scene.png"), focus: [0.5, 0.6], blur: 6, subject: await loadImage("hero.png"),
  tilt: -8, outline: "#ffffff", title: "Rocket\nCat", fill: "#ffe14d", stroke: "#2a1050" };
const sizes = {
  wide: { width: 1600, height: 900 },
  square: { width: 1200, height: 1200, subjectBox: [0.12, 0.3, 0.76, 0.6], titleBox: [0.08, 0.04, 0.84, 0.26], align: "center" },
  tall: { width: 900, height: 1200, subjectBox: [0.08, 0.28, 0.84, 0.5], titleBox: [0.08, 0.05, 0.84, 0.22], align: "center" },
};
for (const [name, size] of Object.entries(sizes)) {
  const cover = await compose({ ...look, ...size });
  cover.canvas.id = name; document.body.append(cover.canvas); console.log(name, checkCover(cover));
}
document.body.dataset.done = "1";
```

Save each canvas through the automation (`canvas.toDataURL("image/webp", 0.92)`), or let the
user right-click it and choose "Save image as".

**Layout rules**

- **One subject,** 50 to 70% of the height. Crop into it rather than show it small.
- The title sits on the calm side, the subject looks or moves **towards** it. At most 3 words per line.
- Keep faces and the title out of the **bottom third**: many sites put the game's name over it.
- No text except the title. No buttons, fake play icons, stars, "FREE" or "NEW".
- Two main colours plus white or black. The subject and the background differ in brightness, not only in hue.
- Make each size on its own; never stretch or auto-crop the wide one.
- A long title: leave it off the picture. The site prints it next to the cover anyway.

## Step 5: test at the real size

```js
// check.js: numbers for what the eye should confirm. thumb = width at which players see it.
export function checkCover({ canvas, titleSize, titleBox, subjectBox, fill, stroke }, thumb = 220) {
  const k = thumb / canvas.width, h = Math.round(canvas.height * k), t = document.createElement("canvas"); t.width = thumb; t.height = h;
  const g = t.getContext("2d", { willReadFrequently: true }); g.imageSmoothingQuality = "high"; g.drawImage(canvas, 0, 0, thumb, h);
  const lin = (v) => { v /= 255; return v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; }, lum = (d, i) => 0.2126 * lin(d[i]) + 0.7152 * lin(d[i + 1]) + 0.0722 * lin(d[i + 2]);
  const one = (col) => { const c = document.createElement("canvas"); c.width = c.height = 1; const x = c.getContext("2d"); x.fillStyle = col; x.fillRect(0, 0, 1, 1); return lum(x.getImageData(0, 0, 1, 1).data, 0); };
  const ratio = (a, b) => (Math.max(a, b) + 0.05) / (Math.min(a, b) + 0.05), mean = (l) => l.reduce((a, b) => a + b, 0) / (l.length || 1);
  const d = g.getImageData(0, 0, thumb, h).data, inside = [], ring = [];
  if (subjectBox) { const [x, y, w, hh] = [subjectBox[0] * thumb, subjectBox[1] * h, subjectBox[2] * thumb, subjectBox[3] * h];
    for (let py = 0; py < h; py++) for (let qx = 0; qx < thumb; qx++) { const u = Math.abs((qx - x - w / 2) / w), v = Math.abs((py - y - hh / 2) / hh), m = Math.max(u, v);
      if (m < 0.22) inside.push(lum(d, (py * thumb + qx) * 4)); else if (m > 0.5 && m < 0.62) ring.push(lum(d, (py * thumb + qx) * 4)); } }
  const r = { titlePxAtThumb: titleBox ? +(titleSize * k).toFixed(1) : null, titleContrast: titleBox ? +ratio(one(fill), one(stroke)).toFixed(1) : null,
    subjectContrast: inside.length && ring.length ? +ratio(mean(inside), mean(ring)).toFixed(2) : null, lowestEdge: Math.max(titleBox ? titleBox[1] + titleBox[3] : 0), problems: [] };
  if (titleBox && r.titlePxAtThumb < 14) r.problems.push("title too small: shorter lines, a bigger box, or no title");
  if (titleBox && r.titleContrast < 4.5) r.problems.push("title fill and edge are too similar");
  if (r.lowestEdge > 0.67) r.problems.push("title reaches the bottom third, where sites print the name");
  if (r.subjectContrast !== null && r.subjectContrast < 1.3) r.problems.push("subject and background are equally bright: dim or lighten one, or add an outline");
  return r;
}
```

Numbers catch the clear failures. Then look, at 220 px wide:

1. Can you name the subject and what it does?
2. Put it among 8 to 12 covers of the same category (a screenshot of the category page). Does the eye find it?
3. Turn it grey (`filter: grayscale(1)`). Is the subject still separate from the background?

Change one thing and compare, at most three rounds. If the best screenshot still beats the
composed cover, use the screenshot: cropped around the action, HUD hidden.

## Step 6: a short clip, if the store takes video

```js
// clip.js: records the game's canvas in the browser. Call it from the game page during play.
export async function recordClip(canvas, seconds = 8, { fps = 60, bitrate = 8e6, audio = null } = {}) {
  const type = ["video/mp4;codecs=avc1.640028", "video/mp4", "video/webm;codecs=vp9", "video/webm"].find((t) => MediaRecorder.isTypeSupported(t));
  if (!type) throw new Error("this browser cannot record video");
  const stream = canvas.captureStream(fps); if (audio) audio.getAudioTracks().forEach((t) => stream.addTrack(t));   // from AudioContext.createMediaStreamDestination()
  const rec = new MediaRecorder(stream, { mimeType: type, videoBitsPerSecond: bitrate }), parts = [];
  rec.ondataavailable = (e) => e.data.size && parts.push(e.data);
  const ended = new Promise((ok, no) => { rec.onstop = ok; rec.onerror = (e) => no(e.error); });
  rec.start(1000); await new Promise((r) => setTimeout(r, seconds * 1000)); rec.stop(); await ended;
  stream.getVideoTracks().forEach((t) => t.stop());
  return new Blob(parts, { type: type.split(";")[0] });
}
```

- Start in the middle of the action: the first second decides. 6 to 15 seconds, no logo, no fade-in.
- It must make sense without sound; most previews play muted.
- Keep the game's tab in front while recording. A background tab stops drawing, and the clip is empty or frozen.
- Only the canvas is recorded: HTML menus and HUD are missing. For those use the system's screen recorder.
- Size is about bitrate × seconds ÷ 8 (8 Mbit/s for 8 s is about 8 MB). Lower `bitrate` for a smaller file.

## Verification

1. Every file opens, has the exact size asked for, and is under the store's limit.
2. `checkCover` reports no problems for each size, or the report explains why it is fine.
3. The cover was looked at, at full size and at 220 px: no cut-off letters, missing glyphs
   (boxes instead of Chinese or accents), soft pixel art or wrong spelling.
4. Everything shown can be found in the game.
5. Screenshots come from the build that will be published.

**Failure:** a cover nobody opened; a feature that is not in the game; a debug panel in a
screenshot. No browser: deliver `cover.html` and the shot list, and write NOT CHECKED.

## Output format

```markdown
# Store art: <game name>
Subject / action / mood: <...>
| File | Size | Weight | Made from | Check |
|---|---|---|---|---|
Cover type: composed from game art / screenshot / supplied by the author
Set up with a debug start or prepared save: <which pictures>
Fonts and art used, licence: <...>
Not checked: <item, reason>
```

## Publishing on AI Game5

- **Cover:** 16:9, 1600×900 or larger, at most 8 MiB. The card prints the game's name over
  roughly the bottom third, so keep the subject's face and the title above it.
- **Screenshots:** at least 3, best at 1600×900, real play only (no generated images).
- Upload with the AI Game5 MCP tool `set_game_media`, or in the developer pages. The preview is
  an image, not a video; use a clip in a community post or on other sites.
- Tell the author what the cover was made from, and that they can replace it at any time.
