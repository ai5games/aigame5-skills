# AI Game5 skills

Standalone agent skills for making and shipping small games with AI coding tools
(Claude Code, Codex, Cursor and others). Each skill is a single `SKILL.md` with no
other files and no dependency on a project template: drop the folder into the
skills directory your AI tool loads.

| Skill | What it does |
|---|---|
| [`game-balance`](skills/game-balance/SKILL.md) | Find balance outliers, broken progression and economy leaks; propose minimal tuning |
| [`playtest-feedback`](skills/playtest-feedback/SKILL.md) | Turn playtest notes and player comments into a prioritised report |
| [`bug-report`](skills/bug-report/SKILL.md) | Reproducible bug reports, and a scan for common game bug classes |
| [`patch-notes`](skills/patch-notes/SKILL.md) | Player-facing patch notes from commits and dev notes |
| [`game-security`](skills/game-security/SKILL.md) | Client-side threat review: save tampering, score cheating, exposed keys |
| [`game-localization`](skills/game-localization/SKILL.md) | Make a game translatable: string tables, fonts, text expansion, fallback |
| [`scope-cut`](skills/scope-cut/SKILL.md) | Bring an over-grown game back to something shippable |
| [`game-ideas`](skills/game-ideas/SKILL.md) | Find and pick a game concept; one-page brief |
| [`web-launch-checklist`](skills/web-launch-checklist/SKILL.md) | Pre-release checklist for web games |
| [`asset-audit`](skills/asset-audit/SKILL.md) | Audit assets for size, format, naming, unused files and credits |
| [`ai5-platform-ready`](skills/ai5-platform-ready/SKILL.md) | Make a web game ready for AI Game5: file rules, SDK, leaderboard, cloud save, language |
| [`web-game-starter`](skills/web-game-starter/SKILL.md) | A new HTML5 game skeleton: fixed-step loop, sharp canvas, scenes, input, audio unlock, clean restart |
| [`web-game-verify`](skills/web-game-verify/SKILL.md) | Prove a web game works in a real browser: screenshots, blank-canvas test, smoke bot, report |
| [`mobile-touch-controls`](skills/mobile-touch-controls/SKILL.md) | Touch controls that feel native: schemes by genre, multi-touch, no scroll or zoom, iOS audio |
| [`first-minute-onboarding`](skills/first-minute-onboarding/SKILL.md) | Measure and fix the first 60 seconds: first input, first success, fast restart |
| [`game-accessibility`](skills/game-accessibility/SKILL.md) | Practical accessibility ranked by impact: flashing, colour, text, remapping, captions, assists |
| [`free-game-assets`](skills/free-game-assets/SKILL.md) | Art and sound with no API keys: code-drawn sprites, Web Audio effects, free packs and licences |
| [`web-game-save`](skills/web-game-save/SKILL.md) | Saves that survive updates, corruption, full storage and two open tabs; merge rules for cloud saves |
| [`web-game-performance`](skills/web-game-performance/SKILL.md) | Measure, name the bottleneck, fix it: frame probe, baked sprites, spatial grid, pooling, quality step-down |
| [`game-code-cleanup`](skills/game-code-cleanup/SKILL.md) | Split a one-file game into modules and prove, frame by frame, that it still plays the same |
| [`daily-challenge`](skills/daily-challenge/SKILL.md) | Same level for everyone each day, no server: day boundary, seeds, attempts, streaks, a 60-day check |
| [`game-store-art`](skills/game-store-art/SKILL.md) | Cover, screenshots and a clip made from the game itself, tested at thumbnail size |
| [`computer-opponent`](skills/computer-opponent/SKILL.md) | A computer player for board, card and dice games: search, fair levels, no peeking, measured by tournament |
| [`puzzle-level-maker`](skills/puzzle-level-maker/SKILL.md) | Puzzle levels that are proved solvable, free of copies and sorted by measured difficulty |
| [`two-players-one-screen`](skills/two-players-one-screen/SKILL.md) | Two people on one device: shared keyboard, gamepads, split touch, pass-the-device turns, a mirror test for fairness |
| [`word-game-maker`](skills/word-game-maker/SKILL.md) | Word lists, letters in other languages, guess colouring, letter grids with enough words, typing |
| [`idle-game-maker`](skills/idle-game-maker/SKILL.md) | Idle and clicker games: exact offline income, bulk prices, readable big numbers, prestige, a simulated player that checks the pace |
| [`level-editor-and-share`](skills/level-editor-and-share/SKILL.md) | A tile level editor, and levels shared as a short code or link without a server |
| [`quiz-game-maker`](skills/quiz-game-maker/SKILL.md) | Quiz and trivia games: fact checks, questions that cannot be guessed from their wording, typed answers, finding wrong keys |
| [`web-game-music`](skills/web-game-music/SKILL.md) | Music for browser games: loops without a gap, changes on the bar, layers, phones and hidden tabs, tunes made by code |
| [`web-game-voice`](skills/web-game-voice/SKILL.md) | Spoken lines with subtitles: tidy clips, one line at a time, warnings that interrupt, the device's own voice, silence when paused |
| [`web-game-menus`](skills/web-game-menus/SKILL.md) | Title, pause, settings and "are you sure?" screens for mouse, touch, keyboard and gamepad, with no key leaking into the game |
| [`web-game-hud`](skills/web-game-hud/SKILL.md) | Score, lives, bars, timers, messages and floating points that fit every screen, with an automatic overlap and readability check |
| [`web-rhythm-game`](skills/web-rhythm-game/SKILL.md) | Games on the beat: a clock that follows what is heard, delay correction, tempo finding, text charts, fair judging |
| [`web-game-sounds`](skills/web-game-sounds/SKILL.md) | Playing effects well: one loudness, variation, limits when much happens at once, loops, the mix, and a measured busiest second |
| [`web-game-drag-and-drop`](skills/web-game-drag-and-drop/SKILL.md) | Inventories, cards and puzzle pieces for mouse, touch and keyboard, with a random test that nothing is lost or doubled |
| [`web-game-random-maps`](skills/web-game-random-maps/SKILL.md) | Random dungeons, caves and platform courses, walked through by the thousand to prove that each can be finished |
| [`web-game-dialogue`](skills/web-game-dialogue/SKILL.md) | Conversations with choices, conditions and typing effect, with a check that walks every answer and finds dead ends |
| [`web-game-ambience`](skills/web-game-ambience/SKILL.md) | Rain, wind, sea, fire, caves and night made by code, changing with the place, measured for clicks, gaps and loudness |
| [`web-game-minimap`](skills/web-game-minimap/SKILL.md) | Small map, big map, fog, markers, arrows to things out of sight and a line for the lost, compared with the real world |
| [`game-trailer`](skills/game-trailer/SKILL.md) | A trailer as MP4 with sound out of the game itself, filmed frame by frame, cut, captioned and checked |
| [`web-game-waves`](skills/web-game-waves/SKILL.md) | Waves of enemies that rise and let up, appear in fair places, and are played by a program to find the unfair ones |
| [`web-game-sound-maker`](skills/web-game-sound-maker/SKILL.md) | Coin, jump, explosion, door and more made from code, checked for sounds that are too much alike, with a listening page for people |
| [`web-game-level-select`](skills/web-game-level-select/SKILL.md) | Level buttons or a path on a map, with stars, locks, progress that survives updates and a check that every level can be reached |
| [`web-game-boss-fight`](skills/web-game-boss-fight/SKILL.md) | Attacks as a table, warnings that match the harm, phases, and a search that finds attacks nobody can escape |
| [`web-game-positional-sound`](skills/web-game-positional-sound/SKILL.md) | Hear where things are: left and right, distance, walls and doors, headphones, mono, signs for the eyes, measured at each ear |
| [`web-game-replay`](skills/web-game-replay/SKILL.md) | Watch a round again, race against its ghost, share it as a short text, and find what makes the same round go differently |
| [`web-game-loading`](skills/web-game-loading/SKILL.md) | A true loading bar, only what is needed first, broken lines and missing files survived, every file made to fail in every way |
| [`web-game-no-sound`](skills/web-game-no-sound/SKILL.md) | Why a game is silent, crackles or lags: a probe that listens at the loudspeaker end and names the cause, also on a phone |
| [`web-game-result-screen`](skills/web-game-result-screen/SKILL.md) | The end of a round: one true sentence, no accidental restart, and a result picture to share, tested with the worst texts |
| [`web-game-engine-sound`](skills/web-game-engine-sound/SKILL.md) | Engines, wind, tyres, jetpacks that follow the game: a gearbox between speed and sound, and nothing that rings on, measured without ears |
| [`web-game-shop`](skills/web-game-shop/SKILL.md) | Upgrades between rounds: what a purchase changes, no double buys, no lost coin, and a test whether the prices leave a choice |

Every skill works with any engine; web games get the most concrete advice. Skills
that touch publishing have a short "Publishing on AI Game5" section.

Browse, rate and install them at https://aigame5.com.

[MIT](LICENSE). See [NOTICE](NOTICE).
