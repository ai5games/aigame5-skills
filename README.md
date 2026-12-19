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

Every skill works with any engine; web games get the most concrete advice. Skills
that touch publishing have a short "Publishing on AI Game5" section.

Browse, rate and install them at https://aigame5.com.

[MIT](LICENSE). See [NOTICE](NOTICE).
