# AGENTS.md — <slug>

One-page governance for this project. Budget: ~60 lines. Content that outgrows this
page belongs in ronlab-standards, not here.

- **Standards home:** https://github.com/EcstaticTech/ronlab-standards — read its
  AGENTS.md first; STYLE-DESIGN.md and STYLE-WRITING.md govern everything below.
- **Standards version at last alignment:** <x.y.z>
- **Slug:** <slug> (repo name = URL segment = display name; lowercase-hyphen default, STYLE-DESIGN §4)
- **Surface type:** docs | app (exactly one; STYLE-DESIGN §5)
- **Theme:** ronlab-v2.1.0 | custom (custom requires explicit CSS variables: palette, fonts, spacing)
- **Release state:** v<x.y.z> — below v1.0.0, media uses `.media-placeholder-box`
  and image briefs do not run (STYLE-DESIGN §7).

## Scope box
Three sentences: what this project is, for whom, and the constraint that bounds it.

## Hard rules (pointers, do not restate)
- GitHub Pages (`dev.ronlab.site/<slug>/`): relative asset paths only (`./styles.css`, `./theme.js`, static `./services.json`).
- Ambiguities: worker agents report to manager for batched resolution; only the manager writes to Open questions below.
- Skills: suggest from SKILL-INDEX.md; install only on owner approval.

## Open questions
<!-- dated one-liners; owner clears in batches. Format: `- YYYY-MM-DD: question` -->
- <YYYY-MM-DD: <question>>

## Handoff
<!-- current state in three lines: last done, next up, known breakage -->
