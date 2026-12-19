---
name: patch-notes
description: Turn git history, a diff, a changelog or rough dev notes into short player-facing patch notes grouped as New, Changed, Balance and Fixed, with internal noise removed and breaking changes (save resets, leaderboard resets, removed content) called out first. Use for release notes, update posts, "what changed since v1.2", or store update text. Not for an internal engineering changelog, and not for translating finished notes (`game-localization`).
---

# Patch notes

Patch notes are written for players, not for the team. A player wants to know three things:
is there something new to try, did anything I rely on change, and was my problem fixed. Good
notes answer those in under a minute of reading and never describe work the player cannot
feel.

## When to use

- Preparing an update and you need the text players will read.
- You have commits, a diff, a changelog or a list of notes and want them in player language.
- You need to warn players about a reset or a removed feature.

**Not this skill:** an internal changelog for developers (keep the raw history for that),
translating the notes into other languages (`game-localization`), store page copy.

## Workflow

1. **Find the range.** Ask which version this is and what the previous release was. With git:
   the last tag or the commit the user names, then `git log --oneline <previous>..HEAD`. With
   no tags, read at most the last 100 commits and ask for a start point if that is not enough.
   If there is no git, use whatever the user pastes.
2. **Check it is the right history.** Skim the subjects: they should mention this game's
   screens, levels, enemies or systems. If none do, stop and ask; never invent player-facing
   changes from unrelated commits.
3. **Classify every item** into one bucket (table below). When the subject is vague
   ("fix stuff", "wip"), look at the diff for that commit. If still unclear, put it in
   Internal and list it for the user to decide.
4. **Drop internal noise**: refactors, renames, tooling, CI, docs, AI config, dependency bumps,
   tests, formatting. Keep one only if a player can notice the result (then describe the
   result).
5. **Find breaking changes** and ask about each one (see below). These go first.
6. **Rewrite in player language** (rules below). Merge items that touch the same thing.
7. **Cut to length.** A small update fits in 3 to 8 bullets. If there are more than 15, keep
   the 10 most noticeable and end with "plus N smaller fixes".
8. **Show the draft** and the list of excluded items, so the user can move anything back.
   Write to a file only when asked; never overwrite an existing changelog without asking.

## Buckets

| Bucket | Goes here | Example |
|---|---|---|
| Heads up | anything that resets, removes or invalidates player progress | "Leaderboards were reset because scoring changed." |
| New | new levels, modes, characters, items, settings, languages | "New endless mode, unlocked after level 10." |
| Changed | reworked mechanics, UI, controls, difficulty, audio, visuals | "Jump now has a short grace window after leaving a ledge." |
| Balance | numbers going up or down | "Frost tower slow: 30% to 40%." |
| Fixed | bugs the player could hit | "Fixed the game freezing when restarting during the boss." |
| Internal | everything else; not published | "Refactor collision module" |

Performance gains belong in Changed only when the player can feel them ("Loads about twice as
fast on phones"). Skip "known issues" unless the user wants it; if included, keep it to bugs
players are already reporting.

## Breaking changes

Search the range for these and ask the user how each should be worded:

- **Save format changed**: do old saves still load? If not, say so plainly and say what is lost.
- **Scoring changed**: are old scores still comparable? If the board was reset, say why.
- **Content removed or locked**: a level, item, skin or mode players had.
- **Controls changed**: rebinding, new default keys, touch layout.
- **Difficulty raised** on content players already beat.

Never hide a reset in the middle of the Fixed list. If a player will lose something, it is
the first line.

## Player language rules

- Describe what the player sees or does, not what the code does.
- Use the in-game names for things (the shop, the Frost Tower), not class or file names.
- One bullet, one change, one sentence. Up to ~20 words.
- Give real numbers for balance: "from 30 to 40", or "+33%". Never "adjusted" alone.
- Start Fixed items with "Fixed" and say when it happened: "Fixed X when Y".
- No blame, no jokes at the player's expense, no promises with dates.
- Do not mention crash causes, security holes in detail, or cheat methods; "Fixed an exploit
  in score submission" is enough.
- Credit players who reported bugs only if the user wants that and the player agreed.

| Developer wording | Player wording |
|---|---|
| null check in `Inventory.open()` | Fixed a crash when opening the bag with no items |
| clamp dt to 50 ms | Fixed enemies jumping ahead after switching tabs |
| `spawnRate *= 0.8` in wave 6+ | Late waves are a bit calmer: fewer enemies from wave 6 |
| migrate save v2 to v3 | Your progress carries over to the new version |
| debounce restart button | Fixed restart sometimes starting two games at once |

## Output format

Produce the notes, then a short review block for the user:

```markdown
# [Game name] [version]: [optional 3-6 word headline]

**Heads up:** [only if there is a breaking change]

### New
- ...

### Changed
- ...

### Balance
- ...

### Fixed
- ...
```

Leave out empty sections. Then, outside the notes:

```markdown
Review
- Used N of M commits; excluded: [short list of internal items]
- Unclear, please decide: [items]
- Breaking changes found: [list or "none"]
```

For a store or site field with a length limit, also give a one-paragraph version under 500
characters that keeps the Heads up line and the top 3 items.

## Style variants

- **Short** (default for small web games): headings and bullets only.
- **Detailed**: one sentence of reason under big changes ("Jump felt floaty, so...").
- **Post**: a two-line intro in the author's voice, then the notes. Ask the author for the
  intro or draft it from their own words; do not invent their opinions.

## Checklist

- [ ] Every bullet describes something a player can notice.
- [ ] Every balance change has before and after numbers.
- [ ] Resets and removals are at the top and were confirmed by the user.
- [ ] No file names, function names, commit hashes or ticket numbers.
- [ ] Internal items listed for the user, not silently dropped.
- [ ] Under ~15 bullets.

## Publishing on AI Game5

- Update notes are written once, in the game's original language, in the `notes` field. Write
  them in that language, not automatically in English.
- Other languages go in `notesTranslations`, keyed by `zh-Hant`, `zh-Hans`, `en`, `ja`, `ko`
  or `es`. Players see their own language, else English, else the original. If the original
  is not English, an English translation reaches the most players.
- Keep the same buckets and order in every translation; translate meaning, keep numbers and
  in-game names exactly as they appear in that language's version of the game.
- If scoring changed and the leaderboard should not mix old and new scores, say so in the
  notes and check the board settings (`order`, `minScore`, `maxScore`, `minPlayMs`) still
  match the new rules.
- If the save format changed, cloud saves need a new `schemaVersion` and a `merge` that
  handles old data; mention in the notes whether progress carries over.
