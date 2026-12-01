# ronlab-standards

The single versioned home for how EcstaticTech projects are written, designed, built,
and published. Plain Markdown; portable to any agent, IDE, MCP, or harness by pointing
at this repo's URL. Monolithic style guide first; everything else earns its place.

## Contents

| File | Job |
| --- | --- |
| `AGENTS.md` | Entry point every agent reads first |
| `STYLE-DESIGN.md` | Monolithic design guide: tokens, sections, surfaces, slugs |
| `STYLE-WRITING.md` | Voice, identity, and writing rules |
| `GLOSSARY.md` | Shared vocabulary |
| `TRIAGE.md` | Routing rubric for incoming items |
| `SKILL-INDEX.md` | Open-skill pointer store (reference, suggest, adopt) |
| `prompts/brief-template.md` | Gated eleven-control image brief |
| `template/` | Per-project scaffold: one AGENTS.md page plus dotfiles |
| `LOCAL.md.example` | Template for machine-specific paths (never committed as-is) |

## How to use from a project

A project's `AGENTS.md` declares its slug, surface type (docs or app), and the URL of
this repo. That is the whole integration. Agents resolve the URL however the current
machine allows (web fetch, pinned clone, or mounted path — see `LOCAL.md.example`).

## Skills flow

External skill catalogs stay upstream. Candidate skills are listed one-line-each in
`SKILL-INDEX.md`. An agent may suggest an entry when its trigger situation occurs; the
owner approves; the `SKILL.md` is then copied into `skills/` with one CHANGELOG line.
Nothing is bulk-installed.

## Identity

Moniker: **ron**. Handle: **EcstaticTech**. Public surfaces: `ronlab.site` (identity and
index) and `dev.ronlab.site/<slug>` (project apps and docs). See `STYLE-DESIGN.md` §5
for the full surface map.

## License

Apache 2.0 for anything initialized here. Forked projects inherit their upstream
license. Provided as-is, without warranty. Credit is welcome; forking is allowed.
