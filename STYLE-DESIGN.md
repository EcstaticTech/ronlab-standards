# STYLE-DESIGN.md — The Monolithic Design Guide

Single source of truth for how `ronlab.site` and `docs` pages look, and the baseline
for `app` pages. Anything not written here defaults to the platform, on purpose. Companion
prose to `design/styles.css` / `design/styleguide.html` (style guide v2.1.0); when the CSS
and this file disagree, the CSS wins and this file is patched in the same commit.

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

These tokens are mandatory on `ronlab.site` and `docs` pages. For `app` pages, they act
as defaults unless the project `AGENTS.md` declares `Theme: custom`. A custom theme
still requires explicit declared CSS variables (palette, fonts, spacing) — no unguided
Tailwind defaults. For `Theme: custom` web interfaces, prefer the OKLCH CSS-variable
system from [whosajid/UI-Colors](https://github.com/whosajid/UI-Colors) (MIT): `--hue` /
`--chroma` controls driving `--bg-dark`, `--bg`, `--bg-light`, `--text`, `--text-muted`,
`--border`, `--border-muted`, `--primary`, `--secondary`, and semantic alert tokens
(`--danger`, `--warning`, `--success`, `--info`).

## 2. Required structural sections

Every `ronlab.site` and `docs` page carries these four sections, in order (and `app`
pages inherit them as defaults unless overridden in `AGENTS.md`):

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
New project slugs default to `lowercase-hyphen` unless overridden by the owner. Legacy
projects keep their existing lowercase, `lowercase-hyphen`, or camelCase names (for
example, `heatWave` at `dev.ronlab.site/heatWave`). A project that cannot state its
slug is not initialized yet.

## 5. Surface map

| Surface | Purpose | Audience |
| --- | --- | --- |
| `ronlab.site` (apex) | Identity and index only: who ron is, list of projects, links | Personal first (brand rules apply) |
| `dev.ronlab.site/<slug>` — app type | The live web application itself (GitHub Pages) | Formal first |
| `dev.ronlab.site/<slug>` — docs type | Project documentation and guides (GitHub Pages) | Formal first |
| `*.ronlab.site` CNAME tools | Hosted web tools (prebuilt or custom production apps) | Formal first |
| GitHub profile (`github.com/EcstaticTech`) | Portfolio index; points to ronlab.site and this repo | Formal |
| Personal social | Pointers to `ronlab.site` only | Friends and family |

Every repo declares exactly one type — **docs** or **app** — in its `AGENTS.md`.
`docs` pages inherit the default tokens and required sections; `app` pages use them as
defaults unless `Theme: custom` is declared in `AGENTS.md`. Both types run the unslop
pass (§8) and respect the placeholder gate (§7). The apex never hosts an app; it links
to them.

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

Before any public page ships (including `Theme: custom` apps), run one corrective pass:
even spacing (4px scale or declared theme scale), no purple gradients or glow blobs,
no emoji as labels or decoration, consistent icon set, real copy instead of placeholder
text, no orphaned or misaligned components. The pass is a checklist, not a redesign;
if it finds structural problems, fix the structure, not the paint.
