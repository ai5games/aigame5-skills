---
name: game-balance
description: Audits game numbers for balance problems: outlier weapons or units, a dominant strategy, progression curves with walls or dead zones, and economy leaks where currency piles up or runs dry. Reads config, data tables or formulas, simulates simple curves, and proposes the smallest tuning change with before/after numbers. Use for "is this balanced", one option everyone picks, late game too easy or too hard, prices or XP curves. Not for movement and jump feel (`physics-tuning`) or Roblox simulator economies (`roblox-simulator-economy`).
---

# Game balance

Find the numbers that break the game, show the evidence, and change as little as possible.
Balance work is arithmetic first and opinion second: compute what each option is worth per
unit of cost or time, compare it with its neighbours, and only then talk about feel.

## When to use

- The person asks whether weapons, units, cards, towers, upgrades or prices are balanced.
- Playtesters all pick the same option, skip a feature, or stall at the same level.
- The late game is trivial or impossible, or currency piles up with nothing to buy.
- A new item or level was added and its numbers were guessed.

**Not this skill:** jump arcs, acceleration and friction (`physics-tuning`); Roblox rebirth and
pet economies (`roblox-simulator-economy`); turning player comments into findings
(`playtest-feedback`).

## Step 0: check the inputs

Balance cannot be judged from nothing. Before any analysis, list what exists:

| Input | Where to look | If missing |
|-------|---------------|------------|
| Numbers | JSON/CSV/YAML data, a `config` or `constants` file, hard-coded values in code | Grep for the stat names; if none, stop and ask |
| Formulas | damage, cost, XP, spawn and reward functions in code | Ask how values combine |
| Targets | a design doc or README if the project has one; otherwise ask | Ask the person (see below) |
| Play data | playtest notes, analytics, leaderboard scores, if any | Mark findings as "computed, not observed" |

If the numbers are found but no targets exist, ask 2-3 short questions instead of inventing
targets: "How long should a normal run last?", "How many hits should a basic enemy take at
level 1 and level 10?", "Should every weapon be viable, or are some meant to be starters?"
If nothing can be found, say **Not assessed: no data** and name what is missing. A clean
report on an empty project is a false pass.

## Workflow

1. **Pick the domain** from the request or the files: combat, economy, progression, loot or
   difficulty. A large game gets one domain per pass.
2. **Extract a table** of every option in that domain with its raw stats and its cost (gold,
   cooldown, unlock level, risk). Note the file and line each value came from.
3. **Derive one comparable number per option** (table below). Raw stats are not comparable;
   rates per cost are.
4. **Flag outliers:** any option more than about 20% above the median of its tier on its key
   ratio, or below 70% of it, is a candidate. Check whether it pays for that with a real
   drawback (range, risk, unlock time). If not, it is an outlier.
5. **Look for dominance:** option A dominates B when A is at least as good on every axis and
   no more expensive. A dominated option is dead content; a dominating option is a
   degenerate strategy.
6. **Simulate the curve** for progression and economy (pattern below). Walk a typical player
   through 20-50 steps and print the table.
7. **Propose the smallest fix** for each finding: change one number, show before and after,
   and re-run the comparison to prove nothing new broke.
8. **Ask before applying.** Which fixes to take, and what counts as fair, is the person's
   call. Edit data files only after they choose; never rewrite a whole table unasked.

## Comparable numbers by domain

| Domain | Derive | Healthy sign |
|--------|--------|--------------|
| Combat | DPS = damage x hits per second x accuracy; TTK = target HP / DPS | TTK for a basic enemy 1-3 s in action games; tiers differ by 15-40% |
| Cost efficiency | value per coin, DPS per coin, HP per coin | Same tier within +/-20%; later tiers slightly better, not 3x |
| Progression | time or kills to next level; power gained per level | No level takes over 2x the previous; no level adds under 3% power |
| Economy | income per minute vs spend per minute | Spending options exist at every stage; balance does not grow without bound |
| Loot | expected tries to get each rarity = 1 / chance | Rarest useful drop reachable within the intended play time |
| Difficulty | player power / enemy power per stage | Ratio stays in a band, e.g. 0.8-1.2, with deliberate spikes |

## Curve shapes

| Shape | Formula | Use for | Risk |
|-------|---------|---------|------|
| Linear | `base + k * n` | early levels, prices players compare | flat feeling late |
| Polynomial | `base * n^p`, p 1.5-2.2 | XP to level, enemy HP | needs matching reward growth |
| Exponential | `base * r^n`, r 1.05-1.20 | idle games, prestige costs | small r changes explode; 1.15 vs 1.25 over 30 steps is 66x vs 808x |
| Plateau | `max * n / (n + half)` | diminishing upgrades, crit chance | caps must be visible |

Rule: anything that grows exponentially must be answered by something else that grows
exponentially (income, damage multipliers), or it becomes a wall.

## Pattern: simulate a progression or economy curve

```js
// Walk a typical player through N levels and print where it stalls.
const xpToNext = n => Math.round(100 * Math.pow(n, 1.8));
const xpPerMinute = n => 60 + 25 * n;          // income grows with level
let total = 0;
for (let n = 1; n <= 30; n++) {
  const minutes = xpToNext(n) / xpPerMinute(n);
  total += minutes;
  const flag = minutes > 15 ? "WALL" : minutes < 0.5 ? "SKIP" : "";
  console.log(n, minutes.toFixed(1), total.toFixed(0), flag);
}
```

Read the column of minutes per level: a smooth rise is fine, a sudden jump is a wall, a
long run under half a minute means levels are meaningless. Replace the formulas with the
project's own; if they live in code, import them rather than copying.

## Pattern: find dominated options

```js
// higher is better for every key listed; cost is lower-is-better
function dominated(items, keys) {
  return items.filter(b => items.some(a => a !== b &&
    a.cost <= b.cost && keys.every(k => a[k] >= b[k]) &&
    (a.cost < b.cost || keys.some(k => a[k] > b[k]))));
}
```

Godot: export the data from Resources or a JSON file and run the same logic in a tool
script. Unity: read the ScriptableObjects in an editor script or export them to CSV.

## Economy leaks checklist

- [ ] Every currency has at least one sink at every stage (upgrades, consumables, cosmetics).
- [ ] No loop pays out more than it costs (buy-sell arbitrage, refund above purchase price,
      a crafting recipe worth more than its parts, a farmable spawn with no cap).
- [ ] Rewards for repeatable actions are capped or decay if they can be farmed.
- [ ] Prices scale with income; late-game prices that are 1% of hourly income are pointless.
- [ ] Sell or refund value is 50-80% of cost, never 100% or more.
- [ ] Simulated balance after 30 and 60 minutes of play is in the range the person intended.

## Degenerate strategy checklist

- [ ] One option beats all others in its slot (dominance check above).
- [ ] An unkillable state exists: healing or block per second >= incoming damage per second.
- [ ] Standing still, hiding in a corner or spamming one input wins reliably.
- [ ] Stacking a multiplier has no cap (crit chance above 100%, cooldown reduction to 0).
- [ ] Skipping content is faster than playing it (grinding level 1 beats progressing).

## Output format

Produce this report. Keep it to the findings that matter; quote real values and files.

```
## Balance check: <domain>
Verdict: CRITICAL | CONCERNS | HEALTHY | NOT ASSESSED (<what is missing>)
Sources: <files read>   Targets: <from doc | from the person | none>

### Findings (worst first)
| # | Option / value | Key ratio | Expected | Actual | Problem |

### Degenerate strategies
- <strategy>: <why it wins, numbers>

### Curve
<the simulated table, trimmed to interesting rows, with WALL / SKIP flags>

### Proposed changes
| # | File:line | Before | After | Effect on ratio | Side effects checked |

### Questions for you
- <decisions only the person can make>
```

Verdict rule: CRITICAL if a dominant option, an unwinnable or unbounded curve, or an
infinite resource loop exists; CONCERNS for outliers a number tweak fixes; NOT ASSESSED
when targets or data are missing; HEALTHY only when every value was checked against a target.

## Gotchas

- **Tuning several numbers at once** hides which one fixed it. One change per finding,
  re-run, then the next.
- **Nerfing the outlier is not the only fix.** If one weapon is the only fun one, buff the
  others. Ask which direction the person prefers.
- **Averages hide spikes.** Check per-level and per-wave values, not just totals.
- **Random rolls need expected values and worst cases.** A 5% drop has a 1-in-4 chance of
  taking over 27 tries; mention the unlucky tail, not just the mean.
- **Frame-based rates** make balance depend on FPS. If damage ticks per frame, flag it.
- **Changing numbers after launch** can invalidate leaderboards or saves; note it.

## Publishing on AI Game5

If a balance change alters the score range, update the leaderboard settings too: set
`maxScore` when there is a real cap (perfect score, max level) and `minPlayMs` to the
shortest legitimate run, so impossible scores are rejected. Mention big score changes in the
update notes, since old scores may no longer be comparable.
