---
name: game-security
description: Threat review for client-side games, mostly browser games: save tampering, score cheating, speed hacks, debug switches left on, keys in the bundle, unsafe innerHTML with player text, postMessage origin checks and basic multiplayer authority. Realistic about what a browser cannot stop; outputs a ranked fix list. Use before publishing, before adding leaderboards or online play, or after a cheating report. Not for designing a save format (`save-systems`), not for Roblox server code (`roblox-networking`).
---

# Game security

Everything that runs in the player's browser can be read, paused and changed by that player.
DevTools, a userscript or a memory editor will beat any client-side check given enough effort.
The goal is not to make cheating impossible. It is to (1) protect other people and your own
accounts, (2) keep shared things such as leaderboards believable, and (3) stop the cheap,
one-line cheats. Single-player progress a player edits on their own machine is their business.

## When to use

- Before the first public release, or before turning on leaderboards, cloud saves or chat.
- Players report impossible scores, or someone posted a cheat.
- The game shows names, chat or other text typed by players.
- The game talks to a server, an API, another window or an iframe parent.

**Not this skill:** save file format, slots and migration (`save-systems`); Roblox
RemoteEvents and server authority (`roblox-networking`).

## Core workflow

1. **Map the surface.** Ask, or infer from code: single-player only, leaderboard, cloud save,
   multiplayer, chat or user-generated content, payments. Each answer adds rows below.
2. **Rate what matters.** A cheat that only affects the cheater is Low. Anything that reaches
   other players, other people's data or your accounts is High or Critical.
3. **Scan the code** with the checks in the next section. Record file and line for each hit.
4. **Fix the cheap, high-value items first** (secrets, XSS, origin checks, debug flags).
5. **Ask before** changing save formats (old saves may break), resetting leaderboards or
   removing features. Never delete files or rewrite history to remove a leaked key; tell the
   person to revoke the key at the provider, then clean up with their OK.

## Severity

| Level | Meaning | Example |
|---|---|---|
| Critical | Harms other people or your accounts | Live API key in the bundle, stored XSS via player names |
| High | Breaks shared fairness or data | Leaderboard accepts any score, client decides multiplayer hits |
| Medium | Easy cheat that devalues the game for honest players | `?debug=1` gives god mode in the release build |
| Low | Cheater only fools themselves | Editing a local save to get more coins |

## Checks

### 1. Secrets in the bundle

Anything shipped to the browser is public, minified or not.

- Search the built output, not only the source: `sk-`, `sk_live`, `AKIA`, `AIza`, `ghp_`,
  `secret`, `apiKey`, `token`, `password`, `Bearer `, `PRIVATE KEY`.
- Check source maps (`*.map`) in the build: they ship your full source.
- Public-by-design keys (a Firebase web config, a Supabase anon key) are fine only if the
  backend rules restrict them. Say so explicitly rather than calling them leaks.
- Fix: move the call behind a server you control, or delete the feature. A leaked key must
  be revoked; removing it from the code does not un-leak it.

### 2. Player text rendered as HTML

```js
// WRONG: a name like <img src=x onerror=...> runs script for every viewer
el.innerHTML = `<b>${player.name}</b> scored ${score}`;
// RIGHT
const b = document.createElement("b");
b.textContent = player.name;
el.replaceChildren(b, ` scored ${score}`);
```

- Grep `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `new Function`,
  `setTimeout("` with a string. Each one that touches names, chat, level titles, URL
  parameters or saved data is a finding.
- Canvas `fillText` is safe; only DOM HTML is a problem.
- Cap length (names 1 to 24 characters) and strip control characters on input.

### 3. Cross-window messages

```js
const PARENT_ORIGIN = "https://example.com";       // the host you expect
window.addEventListener("message", (e) => {
  if (e.origin !== PARENT_ORIGIN) return;          // never trust "*"
  if (typeof e.data !== "object" || e.data === null) return;
  handle(e.data.type, e.data.payload);             // validate shape before use
});
parent.postMessage({ type: "ready" }, PARENT_ORIGIN); // not "*" when data is private
```

Flag any `message` listener with no origin check, and any handler that runs code, navigates
or writes storage from message data.

### 4. Debug switches and dev tools

- Search for `debug`, `godMode`, `cheat`, `DEV`, `unlockAll`, `skipLevel`, URL parameter
  readers (`URLSearchParams`, `location.search`, `location.hash`) and `window.game = ...`
  globals.
- Debug paths should be removed by the build (`if (import.meta.env.DEV)`), not hidden
  behind an obscure key.
- A global like `window.game` turns cheating into one console line. Keep state in module
  scope in release builds. It slows nobody determined, but it stops casual edits.
- Godot: check export presets for debug builds and `OS.is_debug_build()` branches.
  Unity: no `Development Build` in the release, remove cheat consoles.

### 5. Save tampering

- Local saves (localStorage, IndexedDB, files) are fully player-controlled. For single-player
  this is Low: let it go.
- It matters when the save feeds anything shared: leaderboard scores, unlocks shown to
  others, trading. Then the server must not trust the save.
- Always validate on load anyway, to stop crashes from bad data: clamp numbers, check types,
  reject `NaN` and `Infinity`, drop unknown ids. Treat a parse failure as "no save" plus a
  message, never a crash loop.
- Hashing or "encrypting" a local save with a key in the bundle only stops the laziest edits.
  Fine as a speed bump; never call it protection.

### 6. Score and speed cheating

Clients can submit any number. What you can do:

- **Bound it.** Know the maximum possible score (perfect run, max level) and the minimum
  time a real run takes. Reject anything outside on the server.
- **One run, one submission.** Get a run token at the start, submit it once at the end.
  Replaying an old request or submitting with no run should fail.
- **Use integers.** Floats invite rounding tricks and `1e308` submissions.
- **Clock checks** stop naive speed hacks: compare `performance.now()` elapsed time with the
  number of simulated frames; if game time runs more than about 1.5x wall time, mark the run.
  Do not punish silently on the client; just skip submitting.
- **Plausibility.** Score per second above what a perfect player can reach is a flag.
- For high stakes (prizes, money), only server-side simulation or replay verification works.
  Say clearly that a browser-only game cannot offer that.

### 7. Multiplayer authority basics

- The server decides outcomes: hits, damage, pickups, currency, match results. The client
  sends inputs ("pressed fire at angle 30"), not results ("I killed player 4").
- Validate every message: type, ranges, rate (cap per second), and that the sender owns the
  entity it controls.
- Do not send hidden information (other players' hands, positions behind walls) to clients
  that should not see it. If it reaches the browser, it is visible.
- Peer-to-peer without a host check means anyone can be the cheater; note it as a design
  limit, not a bug.

### 8. Dependencies and hosting

- Scripts loaded from third-party CDNs without a pinned version run with full access to the
  page. Prefer bundled copies or pinned versions with `integrity` attributes.
- Run the package manager's audit command if the project has one, and report only issues in
  code that ships to players.

## What not to recommend

- Obfuscation as a security measure. It costs size and debugging time and stops no one.
- Blocking DevTools, right-click or keyboard shortcuts. Easily bypassed and hurts players.
- Client-side bans. Anything a client stores, it can delete.

## Output format

```markdown
# Security review: <game name>
Scope: <single-player / leaderboard / cloud save / multiplayer / chat>
Not checked: <areas not reviewed and why>

## Findings
| # | Severity | Area | Where | Problem | Fix | Effort |
|---|---|---|---|---|---|---|
| 1 | Critical | Secrets | dist/main.js | ... | Revoke key, proxy via server | S |

## Accepted risks
- <Low items the person chooses to live with, with one-line reason>

## Fix order
1. <first fix> ...

## Limits
<one paragraph: what a browser game cannot prevent in this case>
```

Effort is S (under an hour), M (a day), L (more). Never call the game "secure"; call it
"reviewed for the listed areas".

## Publishing on AI Game5

- Leaderboards: call `const runId = await AI5.leaderboards.start("main")` when each run
  starts and `await AI5.leaderboards.submit(runId, score)` once at the end. Do not reuse a
  `runId` across runs or start one at page load.
- Score must be an integer: `Math.round` or `Math.floor` before submitting.
- Configure the board: set `maxScore` whenever there is a real cap (perfect score, max
  level); higher submissions are rejected. Set `minPlayMs` to a little under the fastest
  honest run. Set `order` correctly (`asc` for time-based boards) and `minScore` if zero or
  negative scores are meaningless.
- Games run in an iframe on a separate game domain, and the SDK is loaded with
  `<script src="/sdk/v1/ai5.js"></script>`. If the SDK is unavailable, the game must still
  run offline; skip the submission rather than failing.
- Cloud saves fall back to local storage for guests, so treat loaded saves as untrusted
  input in both cases.
