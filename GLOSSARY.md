# GLOSSARY.md

Shared vocabulary. Use these exact terms; do not invent synonyms in docs, skills, or
agent instructions. One definition each; new terms are added as one-line entries.

- **adopted skill** — A `SKILL.md` copied from an upstream catalog into `skills/` after
  owner approval. The only skills that cost maintenance.
- **AGENTS.md** — The single agent-entry file. Root copy governs the standards repo;
  one per project, one-page budget (~60 lines).
- **brief** — An eleven-control image prompt template (see `prompts/brief-template.md`),
  gated behind the release gate.
- **defer rule** — Standing rule: ambiguous items go to the open-questions section of the
  relevant AGENTS.md and wait for the owner. Agents never guess.
- **docs page** — A repo whose GitHub Pages surface hosts documentation, not the app itself.
- **app page** — A repo whose GitHub Pages surface hosts the running application itself.
- **pointer store** — The SKILL-INDEX.md pattern: references to upstream skills by URL,
  never mirrored copies of the catalogs.
- **release gate** — The `v1.0.0` release-candidate check. Below it, projects use
  `.media-placeholder-box` instead of generated media; above it, briefs may run.
- **slug** — The one string reused as repo name, URL segment, handle, and display name.
  See `STYLE-DESIGN.md` §4.
- **standards version** — The SemVer of this repo a project was built against, recorded
  in the project's AGENTS.md.
- **surface** — One public URL area with a defined purpose and audience. See the surface
  map in `STYLE-DESIGN.md` §5.
- **token** — A named design value (color, font, spacing step) from the v2.1.0 style guide.
- **unslop pass** — The pre-ship corrective checklist in `STYLE-DESIGN.md` §8.
