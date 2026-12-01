# STYLE-WRITING.md — Voice and Writing Rules

A light adaptation of ASD-STE100 (Simplified Technical English): the rules that carry
eighty percent of the value, without the aerospace dictionary. Applies to all reports,
documentation, commit messages, changelog entries, and agent instructions. Does not
apply to marketing copy on an app's own landing page, where the app's voice wins.

## 1. Voice and identity

Write as **ron** (first person, plural "we" is fine for the operation). Professional
with personality: dry, direct, occasionally informal, never cute. Mildly anonymized at
a glance — use the moniker **ron** or the handle **EcstaticTech**; never real names,
employers, or locations tied to identity. `ronlab.site` is personal-first while still
subject to brand rules; `dev.ronlab.site` and GitHub are formal-first. Tone supports the anti-average rule: specific
over generic, plain over polished, examples over adjectives.

## 2. Sentence rules

- One instruction per sentence. Statements stay under about 20 words.
- Active voice. Name the actor: "the scaffold copies the dotfiles", not "dotfiles are copied".
- Explicit nouns. No vague "it / this / the issue" without an antecedent in the same sentence.
- No filler: *basically, simply, very, really, in order to, it should be noted that,
  please note, at the end of the day*. Delete them on sight.
- No emojis, no exclamation stacking, no rhetorical questions in documentation.

## 3. Word rules

- Approved short forms on first use: AGENTS.md file, release gate, surface, slug,
  adopted skill, brief. Definitions live in `GLOSSARY.md`; link or name it, do not re-derive.
- Banned in docs: "cutting-edge", "seamless", "robust", "leverage" (verb),
  "powerful", "revolutionary". State the property instead: what it does, how fast,
  with what limits.
- Code identifiers, file names, and commands stay in `code` formatting and are never
  re-worded into prose.

## 4. Structure rules

- Reports and handoffs: what changed, what is open, what is next — in that order.
- Procedures: numbered steps, one action each, expected result stated where it is
  not obvious.
- Changelog entries: one line per change, present tense, user-visible effects first.
- Commit messages: imperative mood, subject under 50 characters, body explains why
  when the diff does not.

## 5. Enforcement

Agents self-check against §§2–3 before delivering text. The monthly retro adds repeat
offenders to §3's banned list as one-line patches. A rule that needs more than one
line to state belongs in `GLOSSARY.md`, not here.
