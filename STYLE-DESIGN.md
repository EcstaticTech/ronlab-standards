# STYLE-DESIGN.md — The Monolithic Design Guide

Single source of truth for how every EcstaticTech page looks, is structured, and is
published. Anything not written here defaults to the platform, on purpose. Companion
prose to `styles.css` / `styleguide.html` (style guide v2.1.0); when the CSS and this
file disagree, the CSS wins and this file is patched in the same commit.

## 1. Tokens

| Token | Value | Use |
| --- | --- | --- |
| RonLab Red | `#b12124` | Primary accent, brand marks, links, active states |
| Navy | `#000222` | Body text on light, backgrounds of technical scenes, code blocks |
| Light Blue | `#defffc` | Page background field, fills, the light side of any grade |
| Manrope | font | Headings and interface text |
| JetBrains Mono | font | Code, configuration values, terminal output |

Spacing uses a 4px scale (4 / 8 / 12 / 16 / 24 / 32 / 48 / 64). No off-scale values.
No gradients other than the red-on-navy / light-blue field pairings defined here.
The generic blue-purple gradient is banned everywhere, including images.

## 2. Required structural sections

Every public project page carries these four sections, in order:

1. **Hero** — what it is, one sentence, primary action visible without scrolling.
2. **Visual proof** — screenshot, demo, or a styled `.media-placeholder-box` (see §7).
3. **Quick-start** — copy-paste steps that work as written.
4. **Configuration table** — every user-facing option, name, default, and meaning.

A page missing a section is not ready to publish. Internal-only tools may skip §2's
visual proof but never the configuration table.

## 3. When the generic look is acceptable

Embrace the average when nothing needs to stand out: internal dashboards, homelab
tools, experiment scaffolding. Break the average when the page is the message:
`ronlab.site`, project landing pages, client-facing assets. The unslop pass (§8)
applies in both cases because it costs nothing.

## 4. Slug rule

One string, reused everywhere: **repo name = URL slug = project handle = display name**.
`heatWave` lives at repo `heatWave`, page `dev.ronlab.site/heatWave`, and is called
`heatWave` in docs, badges, and changelogs. Slugs are single words or compound words,
lowercase, no hyphens unless unavoidable. A project that cannot state its slug is not
initialized yet.

## 5. Surface map

| Surface | Purpose | Audience |
| --- | --- | --- |
| `ronlab.site` (apex) | Identity and index only: who ron is, list of projects, links | Formal first |
| `dev.ronlab.site/<slug>` — app type | The live web application itself | Formal first |
| `dev.ronlab.site/<slug>` — docs type | Project documentation and guides | Formal first |
| GitHub profile (`github.com/EcstaticTech`) | Portfolio index; points to ronlab.site and this repo | Formal |
| Personal social | Pointers to `ronlab.site` only | Friends and family |

Every repo declares exactly one type — **docs** or **app** — in its `AGENTS.md`.
Both types inherit the same tokens, required sections, relative-path rule, and
placeholder gate. The apex never hosts an app; it links to them.

## 6. Relative asset paths

Pages served under `dev.ronlab.site/<slug>/` are nested one level deep, so every asset
reference must be strictly relative: `./styles.css`, `./theme.js`, `./assets/…`,
and static data such as `./services.json`. No absolute paths from the domain root, no
protocol-absolute URLs to local assets. Test locally from the repo subdirectory, not
from a dev server root, so what renders locally renders identically on Pages.

## 7. Media and the release gate

Projects below `v1.0.0` use the CSS `.media-placeholder-box` container instead of
generated or photographic media. The placeholder styling is part of this design system,
so a placeholder page still reads as on-brand. The structured image brief
(`prompts/brief-template.md`) is spent only when both conditions hold: the page is the
message (§3), and the project has passed the `v1.0.0` release-candidate gate.

## 8. The unslop pass

Before any public page ships, run one corrective pass: even spacing (4px scale), no
purple gradients or glow blobs, no emoji as labels or decoration, consistent icon
set, real copy instead of placeholder text, no orphaned or misaligned components.
The pass is a checklist, not a redesign; if it finds structural problems, fix the
structure, not the paint.
