---
name: game-ideas
description: Helps a person find and choose a game concept. Asks about taste and limits (time, skills, platform, art ability), generates 5-8 clearly different concepts with a hook, core loop, why it is fun and a scope estimate, scores them together, and writes a one-page concept brief ready to build. Use for "give me game ideas", "what should I make", a theme to turn into a concept, or picking between ideas. Not for building or coding the game (`game-loop`) or testing one mechanic (`prototype-fast`).
---

# Game Ideas

Turn "I want to make a game" (or a vague theme) into one chosen concept and a one-page brief.
The output is a **decision and a brief**, not code. The person chooses; the agent widens the
options, makes them concrete and keeps them small enough to finish.

## When to use

- The person has no idea yet, or a theme, a genre, or a "something like X but Y".
- They have several ideas and cannot pick.
- They want to restart with a different concept.

**Not for:** writing the game (`game-loop`); prototyping one mechanic to see if it is fun
(`prototype-fast`); jam rules and deadlines (`game-jam`); cutting an existing game down
(`scope-cut`).

## Ground rules

1. **Ask before generating.** Ideas that ignore the person's limits are wasted.
2. **Distinct, not variations.** Every concept must differ in its core verb or its genre, not
   just its theme or art style.
3. **Small by default.** Most finished hobby games are 5-30 minutes of content. Pitch for that
   unless the person says otherwise.
4. **The person picks.** Give a recommendation with a reason, then let them choose, combine or
   reject. Write the brief only after they pick.
5. **No copying.** "Like X" is fine as a reference; the concept must have its own hook. Do not
   reuse other games' names, characters or art.

## Workflow

### 1. Ask (one message, short)

Ask these together, numbered, and accept "skip" on any:

1. **Time:** how long until you want it playable? (a weekend / two weeks / a few months)
2. **Platform:** browser on desktop, phone, both? Or an engine you already use?
3. **Skills:** code, art, music, writing - which are you comfortable with? Which will the AI do?
4. **Taste:** two or three games you loved, and one you bounced off.
5. **Seed:** any theme, mood, mechanic or word you want to start from?
6. **Must avoid:** anything you do not want (violence, text-heavy, timers, multiplayer...)

If the person already gave this in their request, do not ask again; confirm in one line.

### 2. Generate 5-8 concepts

Use different generators so the list does not collapse into one idea:

| Generator | How |
|---|---|
| Verb first | Pick one strong verb (swap, stack, rewind, aim, grow) and build around it |
| Genre x theme | A familiar genre in an unusual setting (tower defense in a kitchen) |
| One twist | A known loop with one rule changed (snake, but you are the food) |
| Constraint | One button only, one screen only, 60-second runs, no text |
| Toy first | Something satisfying to poke with no goal, then add a goal |
| Taste remix | Combine the core of two games the person loved |

For each concept fill this card. Keep it to about 6 lines.

```text
<n>. <Working title>
   Hook:   one sentence that makes someone want to try it
   Loop:   verb -> result -> reward/decision -> repeat (2-4 steps)
   Fun:    why it should feel good (mastery, surprise, building, expression, tension)
   Scope:  S (weekend) | M (1-2 weeks) | L (1-2 months), plus the biggest cost
   Risk:   the one thing most likely to make it not fun or not finished
```

Scope guide for a solo hobbyist with AI help:

| Size | Typical shape |
|---|---|
| S | One screen, one mechanic, score or survive, primitive or minimal art |
| M | One mechanic + one twist, 5-15 hand-made levels or a run-based loop, simple progression |
| L | Two interacting systems, meta progression or story, 20+ levels or many enemy types |

Flag any concept that needs online multiplayer, lots of hand-drawn animation, voice acting or
a large story; those usually move a game up one size or more.

### 3. Score together

Score each concept 1-5 on these axes, show the table, and ask the person to change any
score they disagree with.

| Axis | Question |
|---|---|
| Excitement | Would you still want to work on it in week three? (ask the person) |
| Fit | Does it match the time, platform and skills from step 1? |
| Clarity | Can a new player understand it in 30 seconds? |
| Hook | Is there one thing you would show in a 5-second clip? |
| Finishability | How likely is it to reach start, play, end, restart? |

Excitement counts double: a well-fitting idea the person does not care about stops being
worked on. Recommend the top score in one sentence, and say what would make the runner-up
better.

### 4. Pick, combine or retry

Offer three choices: pick one, combine two (name which parts from each), or "none of these"
(ask what was missing, then generate 3-4 more in that direction). Do not keep generating
unless asked; more options make choosing harder.

### 5. Write the concept brief

After the person picks, write the brief below. If the project has a docs folder, offer to save
it there (for example `docs/concept.md`); otherwise show it in chat and ask where to save.
Never overwrite an existing brief without asking; offer to update it instead.

## Output format

```text
CONCEPT BRIEF - <working title>

Pitch:        one sentence
Player:       who it is for, one line
Platform:     <browser desktop / mobile / both / engine>
Controls:     <keys, mouse, touch> - one line
Look & sound: one line, in the person's words where possible

Core loop:
  1. <verb>
  2. <result>
  3. <reward or decision>
  (repeat)

Goal:         what the player tries to do
Fail state:   how they lose or what stops a run
Session:      expected length of one play (e.g. 3-minute runs)
Hook:         what makes it this game and not just its genre

First minute: what the player sees and does in the first 60 seconds

MVP features (max 7):
  [ ] ...
Later, if it is fun:
  - ...
Out of scope:
  - ...

Biggest risk:   <one line>
First question to answer with a prototype: <yes/no question>
Size: S | M | L
```

If the MVP list goes over 7 items, push back: propose which items move to "Later" and let the
person decide.

## Next step

After the brief, suggest one next step only:

- Unsure whether the core verb is fun: build a throwaway test (`prototype-fast`), answering the
  "first question" line.
- Confident in the verb: build the start-play-end-restart loop (`game-loop`).
- Working to a jam deadline: plan it with `game-jam`.

## Gotchas

- **Theme without a verb.** "A game about loneliness" is a mood, not a concept. Every card
  needs a verb the player repeats.
- **Ten ideas, all platformers.** Check the list for distinct verbs before showing it.
- **Scope hidden in one word.** "Open world", "MMO", "procedural", "story-rich" each multiply
  the work. Call it out on the card.
- **Picking for the agent's taste.** Excitement is scored by the person, not inferred.
- **Brief bigger than the game.** One page. If it needs more, the concept is too big.
- **Skipping the fail state.** Without a way to lose or end, many concepts turn into toys.
  That is fine only if the person wants a toy.

## Publishing on AI Game5

Concepts that fit the site well are short-session browser games that load fast and work on
both desktop and phones. Builds must stay at or under 12 MB unpacked and 500 files, so prefer
concepts with light art and audio. If the concept has a score, time or level count, a
leaderboard fits naturally: note in the brief whether lower or higher is better and whether
there is a real maximum score. Cloud saves suit concepts with progress across sessions.
