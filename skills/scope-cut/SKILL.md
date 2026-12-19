---
name: scope-cut
description: Brings an over-grown game back to something shippable. Inventories what is built versus planned, spots scope creep, scores each feature by player value against remaining cost, and proposes a cut list, a defer list and a short polish list; the person decides every cut. Use for "what should I cut", "this game will never be finished", "how do I ship this", feature bloat or a release that keeps slipping. Not for testing one mechanic quickly (`prototype-fast`) or cutting against a jam clock (`game-jam`).
---

# Scope Cut

Finishing a game is mostly choosing what not to build. This skill reads what exists, compares
it with what was planned, and hands the person a short, ranked list of cuts with reasons. The
output is a **decision list**, not code changes. The agent proposes; the person picks.

## When to use

- The feature list keeps growing and nothing feels "done".
- A release date has slipped more than once, or there is no date at all.
- The person asks what to cut, how to finish, or what to polish before shipping.
- A game has many half-built systems and one fun core.

**Not for:** proving a mechanic is fun (`prototype-fast`); deciding cuts hour by hour during a
timed jam (`game-jam`); designing the loop from scratch (`game-loop`).

## Ground rules

1. **Nothing is cut without the person's pick.** Present proposals, then wait. Agreeing to the
   analysis is not agreeing to a cut.
2. **Cutting is a planning change first.** Mark items as cut in the plan or task list. Removing
   code is a separate, later step, and only when the person asks for it.
3. **Never delete files, branches or assets** as part of this skill. If code removal is wanted,
   do it on a branch or with a commit the person can revert, and show the file list first.
4. **Every proposal needs a reason taken from what exists** (the plan, the code, a playtest
   note, a bug list), not taste.
5. **Never propose cutting something the person has marked as a must-keep.** They can still cut
   it themselves.

## Workflow

### 1. Find the baseline

Look for the original intent, in this order:

- A design doc, brief, README "features" section or roadmap in the repo, if the project has one.
- An issue tracker export, TODO file or task list.
- Otherwise ask: "In one or two sentences, what was this game supposed to be when you
  started? What must a player experience for it to count as finished?"

If no baseline exists and the person cannot state one, write a three-line baseline with them
before going further. Without a baseline, "scope creep" cannot be measured.

### 2. Inventory what exists

Build one table of every feature, planned or built. Sources:

- The baseline from step 1.
- The code: scenes, screens, systems, menus, modes, entity types, levels.
- `TODO`, `FIXME`, `HACK` comments and stubbed functions.
- Recent commit messages, if the project uses git (`git log --oneline -50`).
- Anything the person mentions that is only in their head.

Status for each row: `built` (works end to end), `partial` (exists but broken, missing content
or unconnected), `planned` (nothing yet). Mark rows that were not in the baseline as `added`.

### 3. Measure the creep

```text
Baseline items:        B
Items added since:     A
Creep:                 A / B as a percent
Built / partial / planned:  x / y / z
```

| Creep | Reading |
|---|---|
| up to 10% | Normal drift. Polish, don't cut. |
| 10-25% | Trim the added items that serve no core goal. |
| 25-50% | Real creep. Cut or defer most additions; set a freeze date. |
| over 50% | The game changed into a different game. Ask which one ships. |

If the baseline lists zero items, do **not** report 0% creep. Report "not measurable" and go
back to step 1.

### 4. Ask the must-keeps

Before scoring, ask the person one question:

> "Which two or three things make this *your* game? Those are off the cut list."

Record their answer word for word. These are the must-keeps.

### 5. Score every non-must-keep item

Score 1-5 on each axis. Be honest about cost: estimate the remaining work, not the work
already spent.

| Axis | 1 | 5 |
|---|---|---|
| **Player value** | Most players would never notice it | Players would quit or complain without it |
| **Core link** | Unrelated to the core loop | The core loop breaks without it |
| **Remaining cost** | Under an hour | Weeks, or unknown |
| **Risk** | Isolated, low bug surface | Touches saves, netcode, every level, or many systems |

`keep score = value + core link - cost - risk` (range -8 to 8).

- **8 to 3:** keep.
- **2 to -1:** defer to "after launch" unless it is already built and working.
- **-2 to -8:** propose a cut.

Sunk cost does not count. A `partial` item with a low score is still a cut candidate; say so
plainly.

### 6. Check the usual suspects

These features are often scope traps in small games. Flag any that are present:

- Online multiplayer or co-op added to a single-player design.
- A crafting, skill tree or inventory system serving a game under 30 minutes long.
- Procedural generation for content that could be 5-10 hand-made levels.
- A story or dialogue system with no writer and no script.
- Multiple game modes before one mode is fun.
- Custom level editor, mod support, replays, photo mode.
- More than 3 character classes, weapons or factions with unique code each.
- Full controller remapping, accessibility menus or localisation into many languages before
  the game is finished. (These are good, but they belong in the polish or post-launch list,
  not the core.)

### 7. Build the polish list

Polish rows come from evidence, never invented: open bugs, crash reports, playtest notes,
console errors, the person's own complaints. Each row names its source. Keep it to **10 rows
or fewer**; the rest goes to "after launch".

Order: crashes and soft-locks, then anything that blocks the first five minutes, then feel
(input lag, missing feedback, unreadable UI), then looks.

### 8. Optional freeze date

If the person wants to release on a date, propose a feature freeze at about 70% of the way
from today to that date. After the freeze: only polish-list items and bug fixes. Ask before
recording it.

### 9. Present, then wait

Show the output below and ask the person to pick. Do not write any plan changes until they
answer. After they pick, update the plan or task file if the project has one (mark cut items
as cut with the reason and date; never silently remove lines), and say exactly what changed.

## Output format

```text
SCOPE CUT - <game title> - <date>

Baseline: <one line, or "written today with you">
Creep: <A> added on <B> planned (<pct>%) - <reading>
Status: <x> built, <y> partial, <z> planned
Must-keeps (yours): <item>, <item>, <item>

PROPOSED CUTS (you choose; nothing is cut yet)
 1. [ ] <item> (<status>, keep score <n>)
        why: <reason from the evidence>
        saves: <estimated time>
 2. [ ] ...

DEFER TO AFTER LAUNCH
 - <item> - <one-line reason>

KEEP AND FINISH
 - <item> - <what "finished" means, one line>

POLISH LIST (max 10)
 1. [ ] <task> - from: <bug list | playtest | console | you said>

Freeze date: <date or "not set">
Remaining work after cuts: <estimate> (was <estimate>)

Which cuts do you want? Reply with numbers, "none", or edits.
```

## Example scores

| Item | Value | Core | Cost | Risk | Score | Proposal |
|---|---|---|---|---|---|---|
| Daily challenge seed | 3 | 2 | 2 | 1 | 2 | defer |
| Online co-op | 3 | 1 | 5 | 5 | -6 | cut |
| Pause menu | 4 | 3 | 1 | 1 | 5 | keep |
| Second biome (partial) | 3 | 2 | 4 | 2 | -1 | defer |
| Hit-stop on impact | 4 | 4 | 1 | 1 | 6 | keep, polish |

## Gotchas

- **Cutting the fun part to save the boring part.** Check the must-keeps first, every time.
- **Deferring forever.** "After launch" items get no promise. Say so.
- **Estimating cost from code size.** A 50-line feature can carry weeks of balancing or
  content. Count content and tuning, not lines.
- **Leaving dead code wired in.** A cut feature that still runs on startup still costs load
  time and bugs. When the person asks to remove it, disable entry points first, then remove.
- **One more feature to make it "complete".** A game is complete when start, play, end and
  restart work and the core is fun. Menus, settings and extra modes come after.

## Publishing on AI Game5

A smaller game also ships more easily: builds must stay at or under 12 MB unpacked and 500
files, with `index.html` at the root. Cutting a large optional mode or its assets is often the
fastest way under the limit. Players can see update notes later, so deferred features can
arrive as updates after the first release.
