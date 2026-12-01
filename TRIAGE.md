# TRIAGE.md

Five questions, in order, for routing any incoming item: a new idea, an issue, a
freelance request, a homelab task. Each answer routes the item; stop at the first match.

1. **Ambiguous?** Would a decision from the owner change the outcome?
   → Worker agents report the question to their manager for batched resolution; only the
   manager writes to the open-questions section of the relevant project AGENTS.md or
   asks the owner directly. This rule comes first and overrides everything below.
2. **Public surface?** Does it touch `ronlab.site`, `dev.ronlab.site/<slug>`, the GitHub
   profile, or a client deliverable?
   → Style rules apply at full strength: tokens, required sections, unslop pass. If it is
   internal (dashboards, scripts, experiments), the generic look is acceptable by rule.
3. **Repeat?** Was something like this done before?
   → Use or extend the corresponding adopted skill or brief. Do not start fresh. If no
   skill exists and the task recurs, suggest one from `SKILL-INDEX.md`.
4. **Standard change?** Does it alter tokens, writing rules, the file kit, or a surface?
   → It is a change to this repo: one patch bump, one CHANGELOG line, not a local edit.
5. **Shipping?**
   → SemVer and CHANGELOG apply. Below `v1.0.0`, media stays in placeholder boxes; the
   release gate decides whether briefs may run.
