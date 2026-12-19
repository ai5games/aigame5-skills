---
name: asset-audit
description: Audits a game's art, audio, fonts and data files: oversized textures and audio, wrong formats for the web, unused or orphaned files, missing references, duplicates, naming problems and missing licence records. Produces a ranked list with measured sizes and expected savings, and never deletes or converts anything without the user's OK. Use when a build is too big, loads slowly, or before release. Not for making new assets (`create-game-assets`).
---

# Asset audit

Most web games that are "too big" are too big because of three or four files: a WAV
music loop, a 4096 px PNG photo used at 300 px, a font with every Unicode block, and a
folder of old sprites nobody loads. This skill finds those files, measures them, and
proposes the cheapest fixes first.

## When to use

- The build is over a size limit or loads slowly on phones.
- Before a release, to clear out leftovers and confirm every asset has a licence record.
- After a big refactor, to find files that are no longer referenced, or references to
  files that no longer exist.

**Not this skill:** drawing or generating new art or sound (`create-game-assets`),
runtime frame-rate problems (`performance-optimization`), the full release check
(`web-launch-checklist`).

## Ground rules

- **Measure, do not guess.** Every size in the report comes from the file system. If a
  value cannot be measured (for example audio length without a tool that reads it),
  write `not measured`, never an estimate dressed as data.
- **"No reference found" is not "unused".** Assets can be loaded by a built string
  (`"enemy_" + id + ".png"`), from a JSON level file, a scene file, or an engine
  resource. Report such files as *probably unused* and say where you searched.
- **Read-only by default.** Do not delete, move, rename or re-encode any file until the
  user approves the specific list. Prefer moving to an `_unused/` folder outside the
  build over deleting, and make sure the project is committed or backed up first.
- **Ask about intent.** A 3 MB title track may be a deliberate choice. Flag it with the
  saving; let the user decide.

## Workflow

1. **Find the asset roots.** Common places: `assets/`, `public/`, `static/`, `res/`,
   `src/assets/`; Godot `res://` folders; Unity `Assets/` (skip `.cs` and `.meta`).
   If the project has an art or style guide with size or naming rules, read it;
   otherwise use the defaults below and say so.
2. **Inventory.** For every asset: path, extension, size in bytes. For images, also
   pixel dimensions where you can read them. Sort by size, largest first.
3. **Check budgets and formats** against the tables below.
4. **Cross-reference.** Search code, HTML, CSS, JSON, scene and level files for each
   asset's file name (with and without extension). Then search the other way: collect
   asset-like strings from code (`.png`, `.ogg`, `.json` paths) and check they exist,
   with exact case.
5. **Find duplicates.** Group files by size, then compare content hashes within each
   group. Same hash, different path = duplicate.
6. **Check licences.** Look for a credits file, `LICENSE` files in asset folders, or a
   licence column in any asset list. Every third-party file needs a source and licence.
7. **Rank and report** using the output format. Put the biggest saving per minute of
   work at the top.

## Default budgets (web games)

| Asset type | Typical target | Flag above |
|------------|---------------|-----------|
| Sprite / tile sheet | ≤ 2048 × 2048 px, ≤ 500 KB | 4096 px or 1 MB |
| Background / photo-like image | ≤ 1920 px wide, ≤ 300 KB | 800 KB |
| UI icon | ≤ 256 px, ≤ 30 KB | 100 KB |
| Sound effect | ≤ 3 s, ≤ 100 KB | 300 KB |
| Music loop | ≤ 1.5 MB (about 2 min at 96–128 kbps) | 3 MB |
| Font file | ≤ 200 KB (Latin); CJK subset ≤ 1.5 MB | 3 MB |
| Single JSON / level file | ≤ 200 KB | 1 MB |

An image displayed much smaller than its pixel size is a resize candidate. If the code
or CSS shows it drawn at less than **half** its native width, flag it.

## Format rules

| Found | Problem | Better choice | Typical saving |
|-------|---------|---------------|----------------|
| `.wav` / `.aiff` in a web build | uncompressed | `.ogg` or `.mp3` (keep `.m4a`/`.mp3` for old Safari if needed) | 85–90 % |
| Photo-like `.png` (gradients, no transparency) | lossless on noisy content | `.webp` or `.jpg` at quality 80 | 60–80 % |
| Pixel art saved as `.jpg` | blurry edges, artefacts | `.png` (indexed) | quality fix |
| `.png` with alpha, large | heavy | `.webp` with alpha, or a palette PNG | 30–70 % |
| `.ttf` / `.otf` full font | ships every glyph | `.woff2`, subset to used characters | 50–95 % |
| `.gif` animation | huge, 256 colours | sprite sheet or `.webp` | 70 %+ |
| `.psd`, `.aseprite`, `.blend`, `.kra` in build output | source file shipped | keep out of build folder | 100 % of that file |
| `.mp4` intro video | heavy for a small game | cut it, or short `.webm` | varies |

Godot: check the import settings (lossy / VRAM compression, audio import as Ogg) before
re-encoding source files. Unity WebGL: check the per-platform texture and audio
compression overrides first; the source file size is not the shipped size.

## Naming checks

Pick the project's existing convention if one dominates; only report files that break
it. If there is no clear convention, suggest one and do not mass-rename without consent.

- All lowercase, no spaces, no non-ASCII characters in file names (spaces and accents
  break on some servers and in URLs).
- Case must match exactly between code and disk: `Player.png` vs `player.png` works on
  Windows and macOS but fails on most web servers.
- Leftover names that hint at junk: `copy`, `(1)`, `final2`, `old`, `test`, `backup`,
  `untitled`, `New Folder`.
- A simple pattern that works well: `type_name_variant.ext`, for example
  `sfx_jump_01.ogg`, `spr_enemy_bat.png`, `bg_forest_night.webp`.

## Quick size commands

Use whatever the environment has. Read-only examples:

```sh
du -sh assets/                       # total
find assets -type f | wc -l          # file count
find assets -type f -size +500k -exec ls -lh {} +   # big files
```

```js
// Node: list asset files by size, largest first (read-only).
import { readdirSync, statSync } from "node:fs";
import { join } from "node:path";
const walk = d => readdirSync(d, { withFileTypes: true }).flatMap(e =>
  e.isDirectory() ? walk(join(d, e.name)) : [{ p: join(d, e.name), s: statSync(join(d, e.name)).size }]);
console.table(walk("assets").sort((a, b) => b.s - a.s).slice(0, 20));
```

## Output format

```markdown
# Asset audit: <project> (<date>)

**Scanned:** <roots>, <N> files, <total MB>
**Build after proposed fixes:** about <MB> (saving <MB>, <percent>)
**Not assessed:** <section - reason, or "none">

## Top actions (ranked by saving)
| # | Action | Files | Now | After (est.) | Saving | Risk |
|---|--------|-------|-----|--------------|--------|------|
| 1 | Convert music WAV to OGG 112 kbps | music/*.wav (3) | 31.2 MB | 3.4 MB | 27.8 MB | low |
| 2 | Resize bg images to 1920 px, WebP q80 | bg/*.png (6) | 9.1 MB | 1.6 MB | 7.5 MB | low |

## Probably unused (no reference found)
| File | Size | Searched in | Note |

## Missing (referenced but not on disk)
| Reference | Where | Closest existing file |

## Duplicates
| Files | Size each | Keep |

## Naming problems
| File | Problem | Suggested name |

## Licence records
| File / pack | Source | Licence | Credit needed | Status (ok / missing) |

## Questions for you
- <decisions only the user can make: cut this file? keep this quality?>
```

"After" sizes are estimates from the typical savings above and must be labelled as
such; "Now" sizes are always measured. Missing references and missing licences are
listed even when they save no bytes, because they break the game or the law.

## Applying fixes

Only after the user approves specific rows:

1. Confirm there is a commit or backup.
2. Write converted files alongside the originals first, update references, test the
   game, then remove or move the originals.
3. Re-measure and show the real before / after numbers.

## Publishing on AI Game5

- Unpacked build limit is **12 MB and 500 files**, with `index.html` at the root.
  Report the build's distance to both numbers at the top of the audit.
- File count matters as much as size: hundreds of tiny frame PNGs can hit 500 files
  long before 12 MB. Pack them into sprite sheets or atlases.
- Keep source files (`.psd`, `.wav` masters, `.blend`) outside the uploaded folder.
