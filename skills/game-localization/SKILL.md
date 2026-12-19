---
name: game-localization
description: Make a game translatable: find hard-coded player-facing text, move it into one JSON string table per language, handle placeholders and plurals, check font coverage (CJK), leave room for text expansion and basic right-to-left support, detect the player's language and fall back cleanly. Use when adding a second language, when translated text overflows or shows boxes, or before sending strings to a translator. Not for writing store pages or game descriptions, not for in-game dialogue design (`dialogue-systems`).
---

# Game localization

Localization starts long before translation. If text is glued together in code, drawn into
images or measured for English only, every new language costs a rewrite. This skill gets the
game to the point where adding a language means adding one JSON file.

## When to use

- Adding the first non-source language, or many at once.
- Translated text overflows buttons, gets cut off, or shows empty boxes (missing glyphs).
- Preparing strings for a translator, a friend or an AI translation pass.

**Not this skill:** store page or description copy, dialogue trees and branching
(`dialogue-systems`).

## Core workflow

1. **Ask the scope.** Which languages, who translates, and is there a source language other
   than English? Default to the language the game is written in as the source.
2. **Scan** for hard-coded text (checklist below). Report file and line; change nothing yet.
3. **Propose keys and the table layout**, show a sample, and get the person's OK before
   editing many files. Do the extraction in small batches, one screen or system at a time.
4. **Add the lookup function**, placeholders and plurals.
5. **Check fonts and layout** with the longest and the widest language.
6. **Wire language detection and fallback.**
7. **Validate** every table against the source (missing keys, placeholder mismatch).

## Scan checklist

Grep source and scene files for:

- String literals passed to UI: `textContent =`, `innerText =`, `fillText(`, `.text =`,
  `setText(`, `alert(`, `confirm(`, button labels in HTML, `title` and `aria-label`
  attributes, `<title>`.
- Concatenation that builds sentences: `"You have " + n + " coins"`. Word order differs by
  language; this must become one string with a placeholder.
- Numbers, dates and times formatted by hand (`toFixed`, manual `/` dates).
- Text baked into images, sprite fonts that only contain ASCII, or text in shaders.
- Logic that compares displayed text (`if (button.text === "Play")`). Compare ids instead.
- Plural hacks: `n + " item" + (n === 1 ? "" : "s")`.

Do **not** extract: internal ids, save keys, event names, CSS classes, asset paths, analytics
event names, debug logs. Translating those breaks saves and code.

## String tables

One flat JSON file per language, same keys everywhere:

```json
{
  "menu.play": "Play",
  "hud.coins": "Coins: {count}",
  "result.best": "New best: {score}!",
  "shop.items": { "one": "{count} item", "other": "{count} items" }
}
```

- Keys are `area.name` in lowercase, stable forever. Never use the English sentence as key.
- Named placeholders `{name}`, never positional `%s`: translators may need to move them.
- Keep a short context note for ambiguous strings in a separate `_context` object or a
  comment column in the translator sheet ("Play" as a verb on a button, max 10 characters).
- Store files as UTF-8 without tricks; keep the source file the single truth.

## Lookup, placeholders and plurals

```js
let table = {}, fallback = {}, lang = "en";

export function t(key, vars = {}) {
  let s = table[key] ?? fallback[key] ?? key;          // show the key, never crash
  if (typeof s === "object") {
    const cat = new Intl.PluralRules(lang).select(vars.count ?? 0);
    s = s[cat] ?? s.other;
  }
  return s.replace(/\{(\w+)\}/g, (m, k) =>
    k in vars ? fmt(vars[k]) : m);
}
const fmt = (v) => typeof v === "number" ? v.toLocaleString(lang) : String(v);
```

- `Intl.PluralRules` gives `zero/one/two/few/many/other` as each language needs. Japanese,
  Korean and Chinese use only `other`; Russian and Arabic use several. Always provide `other`.
- Use `Intl.NumberFormat` and `Intl.DateTimeFormat` for numbers, dates and durations.
- Missing keys: log once in development, show the fallback language in release.
- Godot: use `tr()` with CSV or PO translations and `TranslationServer.set_locale()`.
  Unity: the Localization package with string tables and Smart Strings.

## Fonts and glyphs

- Chinese, Japanese and Korean need fonts that contain their characters. A full CJK font is
  5 to 20 MB; for web games prefer the system font stack, or subset a font to the characters
  actually used.

```css
:root { font-family: "Your Display Font", system-ui, "Noto Sans CJK TC",
        "PingFang TC", "Microsoft JhengHei", "Hiragino Sans", sans-serif; }
```

- Traditional and Simplified Chinese use different glyph forms for some characters; set
  `lang="zh-Hant"` or `lang="zh-Hans"` on `<html>` so the browser picks the right one.
- Bitmap or pixel fonts: list the characters each table uses and check every one exists in
  the atlas. Missing glyphs show as boxes or nothing.
- Canvas text uses the page fonts only after they load: `await document.fonts.ready`
  before the first `fillText`.

## Text expansion and layout

| From English to | Typical length change |
|---|---|
| German, French, Spanish, Portuguese | +20% to +35% (short labels up to +100%) |
| Russian, Polish | +15% to +30% |
| Chinese, Japanese, Korean | shorter in characters, but taller glyphs; needs ~1.2x line height |

- Size buttons and panels for the longest language plus 10%, or let them grow.
- Allow wrapping; never position words by pixel offsets.
- For canvas UI, measure with `ctx.measureText` and shrink the font down to a floor
  (for example 70% of the base size) before wrapping or truncating with an ellipsis.
- CJK has no spaces: wrap per character, and avoid starting a line with `、。！？」`.
- Test with a pseudo-locale: replace each string with an expanded version such as
  `[Ŝéttîñĝš~~~~]` to find overflow and missed hard-coded text quickly.

## Right-to-left basics

Only if Arabic, Hebrew or Persian is in scope; ask first, it is real work.

- Set `dir="rtl"` on `<html>`; use CSS logical properties (`margin-inline-start`) so DOM UI
  mirrors itself.
- Canvas: set `ctx.direction = "rtl"` and right-align text; mirror menu layouts, not
  gameplay (a level that scrolls right stays that way).
- Numbers and Latin names inside RTL text stay LTR; test mixed strings.

## Language detection and fallback

1. Player's saved choice (a language menu is always worth having).
2. Platform-provided language, if any.
3. `navigator.languages`, matched by prefix: `zh-TW`, `zh-HK` map to `zh-Hant`;
   `zh-CN`, `zh-SG` map to `zh-Hans`; `pt-BR` to `pt`.
4. The source language.

Load the source table always as `fallback`, so a missing key never shows blank text.

## Validation

For each language file, report:

- Missing keys (in source, absent here) and orphaned keys (here, not in source).
- Placeholder mismatch: the set of `{names}` must be identical to the source.
- Plural objects missing `other`.
- Strings longer than any stated limit, and untranslated strings identical to the source
  (fine for names, suspicious for sentences).

## Output format

```markdown
# Localization report: <game>
Source language: <tag>   Targets: <tags>

## Hard-coded text found
| File:line | Text | Proposed key |

## Tables
| Language | Keys | Missing | Placeholder errors | Notes |

## Fonts and layout
- <glyph coverage result, overflow spots found>

## Next steps
1. ...
```

Ask before mass edits; extract in reviewable batches and leave unrelated code untouched.

## Publishing on AI Game5

- After `await AI5.ready()`, `AI5.lang()` returns the player's language tag, such as
  `zh-Hant`, `zh-Hans`, `en`, `ja`, `ko` or `es`. Use it as step 2 of detection, after the
  player's saved choice. Name your files with the same tags (`zh-Hant.json`) to skip mapping.
- The SDK may be unavailable (offline or another host); fall back to `navigator.languages`.

```js
let tag = localStorage.getItem("lang");
if (!tag && window.AI5) { try { await AI5.ready(); tag = AI5.lang(); } catch {} }
tag ||= pickFromNavigator(navigator.languages) || "en";
```

- Update notes are written once in the original language as `notes`; add other languages in
  `notesTranslations` with the same tags.
