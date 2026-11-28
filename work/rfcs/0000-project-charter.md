---
title: "RFC 0000: Project Charter"
status: living
owner: governance-steward
---

# RFC 0000: Project Charter

This charter records the onboarding decisions behind `work/spec.md`. The
spec itself is authoritative for what the rules *are*; this charter records
*where they came from* and *what was considered*.

The principal's interview answers are recorded here **verbatim** — the
charter is the audit trail of onboarding; there is no other record of the
interview. The onboarding agent's close-out check requires a Section
Decision row per parameter section and a Compiled Sources entry per
source; a decision without a recorded answer fails it.

## Profile

- Chosen profile: exegetic (2026-11-28)
- Corpus at onboarding time: one text, `corpus/douglass_what-to-the-slave-is-the-fourth-july.md` — Frederick Douglass, "What to the Slave Is the Fourth of July?" (1852), ~10,500 words, an abolitionist oration with sections THE PRESENT, THE INTERNAL SLAVE TRADE, RELIGIOUS LIBERTY, THE CHURCH RESPONSIBLE, RELIGION IN ENGLAND AND RELIGION IN AMERICA, THE CONSTITUTION.

## Global Settings

- `approve_breaking_changes: false` — principal chose "No (default)".
- `screening.enabled: true` — principal chose "Yes (default)".
- Sources: the principal first pointed at `method/background/critical_thinking/bowell_kemp_ctcg.txt` (full book, ~122k words), then chose **"Drop the source"** when asked to narrow it to a chapter/section. No sources compiled.

## Section Decisions

| Section | Decision | Principal's answer (verbatim) | Rationale |
|---|---|---|---|
| goals | profile default | "Keep profile goals (Recommended)" | Exegetic, hermeneutically faithful CAA matches the principal's stated aim. |
| rationality-standard | profile default | "Keep profile standard (Recommended)" | Fidelity-first standard; gaps flagged, not silently closed. |
| documentation | profile default | "Keep profile rules (Recommended)" | Denser RFC documentation of interpretive decisions. |
| scope | deviation | "Deviate: four sections only (Recommended)" | Restrict coverage to THE INTERNAL SLAVE TRADE, RELIGIOUS LIBERTY, THE CHURCH RESPONSIBLE, RELIGION IN ENGLAND AND RELIGION IN AMERICA; redraft approved ("Approve redraft (Recommended)"). |
| scale | profile default | "Keep profile scale (Recommended)" | Fine-scale annotation, map, reconstruction. |
| exactness | profile default | "Keep profile exactness (Recommended)" | High precision for textually central arguments. |
| accuracy | profile default | "Keep profile accuracy (Recommended)" | Traceability and faithful attribution outrank systematic repair. |

Conflict adjudication (check-spec-consistency): R1 ambiguity — treatment of
the two sections outside the focus (THE PRESENT, THE CONSTITUTION).
Principal ruled: "Cover excluded sections by title (Recommended)" — those
sections are covered by sections (title and summary) and carry no argument
or claim spans; wording landed in Scope Requirements.

## Compiled Sources

None. The sole source pointer (`method/background/critical_thinking/bowell_kemp_ctcg.txt`)
was withdrawn by the principal before compilation ("Drop the source").

## Follow-ups for the Plan

Tasks the project-manager shall mirror into `work/plan.md` (checked off
there, not here):

- [ ] After M1 (coarse synopsis exists): stage-two spec checkpoint —
      revisit `scope` and `scale` against the synopsis with the principal
      (governance-steward, RFC route); record changes here and in the spec.
