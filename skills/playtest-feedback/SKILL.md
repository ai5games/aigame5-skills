---
name: playtest-feedback
description: Turns raw playtest material (session notes, player comments, chat messages, notes taken while watching a recording) into a structured report: what players did versus what was intended, where they got confused or frustrated, what they enjoyed, severity, and the top fixes. Also plans a 15-minute playtest with friends. Use for "what did testers think", sorting feedback, or preparing a playtest. Not for automated browser testing (`web-game-playtest`) or tuning numbers (`game-balance`).
---

# Playtest feedback

Players are reliable about where they struggled and unreliable about how to fix it. This
skill separates observation from opinion, groups repeated problems, ranks them, and ends with
a short list of changes worth making before the next test.

## When to use

- The person pastes notes, comments, Discord messages, survey answers or a summary of a
  recording and wants to know what to change.
- The person wants to run a playtest and needs a plan, a script and a note sheet.
- Feedback is piling up and contradicts itself.

**Not this skill:** automated clicking and screenshots in a browser (`web-game-playtest`);
checking numbers once a "too hard" pattern is found (`game-balance`); writing a reproducible
bug ticket (`bug-report`).

## Step 0: gather context

Read what exists before judging anything:

- The feedback itself. If it is a file, read all of it; if pasted, use it as given.
- The intent: a design doc, README or concept note if the project has one; otherwise ask
  "What should a new player understand and feel in the first 5 minutes?"
- The build that was tested (version, commit or date) if known.

If there is no feedback yet, offer the playtest plan below instead of guessing what
players would say.

## Workflow

1. **Split every note into atoms**: one observation per line, tagged with the tester.
2. **Label each atom** as one of:
   - *Did*: an action or outcome ("died 4 times at the first gap").
   - *Said*: a quote or opinion ("controls feel floaty").
   - *Suggested*: a proposed fix ("add a double jump").
   - *Defect*: something broken, not just unpleasant (crash, softlock, wrong text, no sound).
3. **Compare Did with intent.** Where players did something other than intended, that gap is
   the most valuable finding. Write intended and actual side by side.
4. **Group duplicates** across testers. Count how many testers hit each problem. With 5
   testers, a problem 3 hit is a pattern; one tester is a note to watch.
5. **Turn suggestions into problems.** "Add a double jump" usually means "the gap is too
   wide or the jump is unclear". Record the underlying problem; keep the suggestion as one
   possible fix, not the fix.
6. **Rate severity** with the table below, then rank by severity first, tester count second.
7. **Pick at most 3-5 fixes** for the next build. More than that and the next test cannot
   tell which change helped.
8. **Ask before acting.** Present the report and let the person choose which fixes to make.
   Do not edit game code or delete content based on feedback without their OK.

## Severity

| Level | Meaning | Example |
|-------|---------|---------|
| Blocker | Player cannot continue or quits | softlock, cannot find start, crash on level 2 |
| Major | Most testers lose time, miss a core idea, or get frustrated | never discover dash, die repeatedly at one spot |
| Minor | Friction that players work around | slow menu, unclear icon |
| Polish | Nice to have | sound too loud, small visual glitch |

Positive findings get the same care: note what to protect so later changes do not remove it.

## Signals to watch for in notes

| Signal | Usually means |
|--------|---------------|
| Long silence, then "what do I do?" | goal or next step not shown |
| Same death 3+ times in a row | difficulty spike or unreadable hazard |
| Mashing buttons, opening menus at random | controls not taught |
| Skipping text or tutorial | text too long or shown at the wrong moment |
| Laughing, leaning in, "one more try" | fun moment, protect it |
| Quits under 2 minutes | first screen, loading or first challenge failing |
| "It's fine" with no detail | polite, not engaged; look at their actions instead |

## Running a 15-minute playtest with friends

Plan for 3-5 testers, one at a time if possible, ideally people who have not seen the game.

| Time | What happens |
|------|-------------|
| 0:00-1:00 | Say: "I am testing the game, not you. Please think out loud. I will not help unless you are stuck for 2 minutes." |
| 1:00-11:00 | They play cold. You watch and write; do not explain controls or goals. |
| 11:00-15:00 | Ask the questions below, in this order. |

Questions (open, not leading):

1. In one sentence, what was the game about?
2. What was the most confusing moment?
3. What was the best moment?
4. Was there a point you wanted to stop? Where?
5. If you could change one thing, what would it be?
6. Would you play again tomorrow? (0-10)

Avoid "Did you like the jump?"; ask "How did moving feel?" instead.

Observer sheet, one per tester:

```
Tester: __  Build: __  Device/input: __  Date: __
Time  | What they did            | What they said        | Tag (confused/stuck/fun/bug)
0:30  |                          |                       |
Quit at / finished at: __   Deaths: __   Furthest point: __
```

Remote option: ask testers to share screen with voice, or record their screen and send it.
For a web game, send the link and ask them to note their device and browser.

## Output format

```
## Playtest report: <game>, build <x>, <date>
Testers: <n> (<new / returning>, <devices>)   Source: <notes / comments / recording>
Intended first 5 minutes: <one line>

### Summary
<3 lines: biggest problem, biggest win, overall mood>

### Intended vs actual
| Moment | Intended | What players did | Testers |

### Problems (ranked)
| # | Problem | Evidence (quotes, counts) | Severity | Testers | Possible fix |

### Fun moments to protect
- <moment>: <evidence>

### Defects found
| # | What broke | Where | Reproducible? |

### Suggestions heard (not yet decided)
- <suggestion> -> underlying problem: <problem #>

### Top fixes for the next build (max 5)
1. <fix> - addresses #<n> - how we will know it worked: <observable>

### Questions for you
- <decisions only the person can make>
```

Ask whether to save the report as a file and where; do not create files unasked.

## Gotchas

- **Treating one loud opinion as a pattern.** Count testers before ranking.
- **Fixing the suggestion instead of the problem.** Ask why the player wanted it.
- **Helping during the test.** Every hint you give hides a real problem. Note where you
  were tempted to help.
- **Testing with the same friends every time.** They learn the game; mix in new people.
- **Changing ten things between tests.** Keep the next build focused so results are readable.
- **Ignoring what went well.** Cutting a beloved moment because it was not mentioned in a
  problem list is a common regression.
- **Mixing devices silently.** Touch and keyboard players have different problems; record
  the input method for each tester.

## Publishing on AI Game5

Feedback from players of a published game can go through the same workflow: tag the device
where given, count repeats, and remember that people who leave feedback are not a random
sample. When a fix ships, describe it in the update notes (`notes`, written once in the
original language) in player words, so testers can see their feedback was heard.
