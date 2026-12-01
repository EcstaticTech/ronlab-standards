# SKILL-INDEX.md — Open-Skill Pointer Store

Candidate skills live upstream as URLs; this file holds one line per candidate with the
situation that should trigger a suggestion. **Reference, suggest, adopt** — never
bulk-install, never mirror the catalogs here.

## Flow

1. **Suggest** — during a project, when an agent hits a trigger below, it proposes the
   entry by name and URL. Nothing is installed.
2. **Triage** — the owner approves or declines. Declined entries get one-line notes if
   the reason teaches something.
3. **Adopt** — approved: copy the single `SKILL.md` into `skills/<name>/` (or the
   project's own `skills/` if it is project-specific), add one CHANGELOG line, bump patch.

Maintenance: at the monthly retro, verify links only for entries that were suggested
that month. Untriggered entries cost nothing and are left alone.

## Index

| Skill | Upstream | Suggest when |
| --- | --- | --- |
| `unslop` | https://github.com/heydamir/unslop | A public page or deliverable is about to ship; run the design and copy audit passes. |
| `interview-me` | (catalog: agentic-awesome-skills) | Starting a client project and need to extract requirements the brief did not state. |
| `doubt-driven-development` | (catalog: agentic-awesome-skills) | An agent is overconfident about a risky change; force explicit failure-mode enumeration first. |
| `spec` / `plan` / `build` / `test` / `review` / `ship` | https://github.com/addyosmani/agent-skills | Any feature lifecycle step on a project without its own skill; adopt individually as each repeats. |
| `grilling questions` | https://github.com/mattpocock/skills | Requirements are vague and the defer rule would fire more than twice in one session. |
| `shared glossary` | https://github.com/mattpocock/skills | A new project starts; seed its AGENTS.md pointers from this repo's GLOSSARY.md. |
| `tdd discipline` | https://github.com/mattpocock/skills | A bug fix or core-logic change is about to land without a failing test first. |
| `architecture decay check` | https://github.com/mattpocock/skills | A repo gains its third nested helper layer or duplicated logic block. |
| Catalog search: agentic-awesome-skills | https://github.com/sickn33/agentic-awesome-skills | A novel recurring task has no entry above; search the catalog, propose one candidate line here. |

## Rules

- A suggested skill is installed as **one** SKILL.md file, never a bundle or plugin pack.
- License check on adopt: record the upstream license in the first line of the adopted
  file; CC BY 4.0 content gets attribution in this repo's NOTICE section of the CHANGELOG.
- Entries that stay untriggered for six months get deleted, not archived.
