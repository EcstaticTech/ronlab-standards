# Changelog

All notable changes to ronlab-standards.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] — 2026-12-01

### Added
- `skills/unslop-ui/SKILL.md` and `skills/unslop-ui/ATTRIBUTION.md` adopted from `heydamir/unslop` (CC BY 4.0).
- `Theme: ronlab-v2.1.0 | custom` field in `template/AGENTS.md` (custom themes require explicit CSS variables for palette, fonts, and spacing).
- Antigravity skill path examples (`~/.gemini/antigravity/skills`, `.agents/skills/`) in `LOCAL.md.example`.

### Changed
- `STYLE-DESIGN.md`: scope v2.1.0 tokens and 4 sections as defaults for `app` pages; add `whosajid/UI-Colors` (MIT) OKLCH CSS-variable system as the preferred `Theme: custom` palette pattern; mark `ronlab.site` personal-first and `dev.ronlab.site` formal-first; default new slugs to `lowercase-hyphen` while preserving legacy camelCase/lowercase names; fix companion file links to `design/styles.css` and `design/styleguide.html`.
- `STYLE-WRITING.md`: add one-line surface note distinguishing `ronlab.site` (personal-first, brand rules apply) from `dev.ronlab.site` and GitHub (formal-first).
- `AGENTS.md` and `TRIAGE.md`: route worker ambiguities to manager agents for batched resolution; only the manager writes to `Open questions`.
- `template/AGENTS.md`: scope relative-path rules to GitHub Pages (`dev.ronlab.site/<slug>/`) only.
- `SKILL-INDEX.md`: mark `unslop-ui` as adopted, add `unslop-prose` (`theclaymethod/unslop`, MIT) as pointer-only, and note Antigravity built-in equivalents (`/grill-me`, `/plan`).

### NOTICE
- `skills/unslop-ui/SKILL.md` is adapted from [heydamir/unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky (`@heydamir`), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## [0.1.0] — 2026-12-01

Initial commit of the lean kit. Phase 0 decisions recorded in the roadmap brief v0.2.0.

### Added
- AGENTS.md entry point (read order, hard rules, versioning policy).
- STYLE-DESIGN.md monolithic design guide: v2.1.0 tokens, required sections,
  slug rule, surface map (apex / dev docs / dev apps), relative-path rule,
  release gate, unslop pass.
- STYLE-WRITING.md voice and writing rules (light ASD-STE100 adaptation).
- GLOSSARY.md shared vocabulary.
- TRIAGE.md five-question routing rubric.
- SKILL-INDEX.md pointer store with the reference–suggest–adopt flow.
- prompts/brief-template.md gated eleven-control image brief.
- template/ per-project scaffold (one-page AGENTS.md, dotfiles).
- LOCAL.md.example machine-specific-path template (environment-agnostic core).
- LICENSE: Apache 2.0.

[Unreleased]: https://github.com/EcstaticTech/ronlab-standards/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/EcstaticTech/ronlab-standards/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/EcstaticTech/ronlab-standards/releases/tag/v0.1.0
