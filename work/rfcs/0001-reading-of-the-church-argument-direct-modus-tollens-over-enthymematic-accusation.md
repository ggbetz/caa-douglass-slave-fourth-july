---
title: "RFC 0001: Reading of the church argument: direct modus tollens over enthymematic accusation"
status: accepted
owner: governance-steward
---

# Context

Milestone M3 requires documenting the interpretive decision behind the first
full pcs, <Church-Form-Not-Principle>
(`work/reconstructions/arguments/church-form-not-principle.argdown`). The
passage is RELIGIOUS LIBERTY, corpus lines 138–140. Two structurally different
readings are plausible; this RFC records which was chosen and why.

# Proposal

**Decision (documented, not a change to any artifact):** the argument is
reconstructed as a *direct modus tollens* on the stated conditional, followed
by a bridge to the diagnosis — reading (i) — over the
*enthymematic-accusation* reading in which the "implies" sentence itself is the
core inference (reading (ii)).

## Competing readings and textual evidence

**(i) Direct modus tollens (chosen).**
- The conditional at corpus 138 — "if the churches and ministers of our
  country were not stupidly blind, or most wickedly indifferent, they, too,
  would so regard it [the Fugitive Slave Law as one of the grossest
  infringements of Christian Liberty]" ([Churches-Would-So-Regard],
  C-churches-would-regard) — is *set up to be discharged*: the passage then
  observes the contrary, the churches' silence at corpus 140
  ([Church-Silence-FSL], C-church-silence-fsl, "utterly silent in respect to a
  law which robs religion of its chief significance"). A conditional posed and
  then contradicted by an observation is textbook modus tollens material.
- The "implies" sentence (end of corpus 140) compresses the whole move —
  from observed silence, via blindness/indifference, to the diagnosis
  "religion simply as a form of worship, an empty ceremony, and not a vital
  principle, requiring active benevolence" ([Religion-Empty-Ceremony]) — into
  one meta-level sentence; it does not stand alone as the argument's core.
- Both annotated premises ([Churches-Would-So-Regard] and
  [Church-Silence-FSL], both `supports: [A-church-form-not-principle]` in the
  annotation file) do inferential work: (1) and (2) yield the intermediate
  conclusion (3) "the churches ARE stupidly blind or wickedly indifferent" by
  modus tollens; the annotation links both claims to the argument, which
  reading (ii) cannot explain for (1).

**(ii) Enthymematic accusation (rejected).**
- The "implies" sentence's antecedent is ¬esteem ("the fact that the church of
  our country ... does not esteem 'the Fugitive Slave Law' as a declaration of
  war against religious liberty"), not blindness; under this reading the
  argument is ¬esteem → form-only religion, and the bridge
  blind/indifferent → ceremony-regard is textually absent.
- Under (ii), [Churches-Would-So-Regard] is idle for the diagnosis — it would
  serve only as rhetorical framing — which is an "orphaned" premise the
  accuracy standard disfavours, and it leaves the annotated support edge from
  C-churches-would-regard unexplained.

## Reasons for the choice

- The exegetic profile prefers the reading best supported by textual evidence;
  charity is bounded by what the text says
  (`method/profiles/exegetic.md:29`, `:3`; FoR
  `Section-IV_D_ACCURACY.md:69`). Reading (i) uses the specific words of both
  the posed conditional and the observed silence; reading (ii) must treat a
  textually prominent conditional as decorative.
- The methods texts instruct treating an author's stated conditional as an
  operative assumption when it makes the argument work
  (`method/background/critical_thinking/bowell_kemp_ctcg.txt:7017-7026`,
  `:7130-7136`).
- The compressed bridge from (3) to the diagnosis is *not* silently repaired:
  it is reconstructed as attributed implicit premise (4), worded from the
  text's own terms (blind/indifference to a law that robs religion of its
  chief significance → regarding religion as form, not vital principle), and
  flagged as the **most contestable premise** of the reconstruction — the text
  compresses it into the "implies" sentence without stating it as a
  conditional. Attribution is explicit and justified in the reconstruction
  header, per `method/profiles/exegetic.md:36`, `:91` and FoR
  `Section-IV_D_ACCURACY.md:68`.

## Downstream effects

- The reconstruction file stands as written; implicit premise (4) carries the
  contestability flag into M4 formalization: it should be the first premise
  tested against counter-readings in the formalization review.
- The wording artifact noted in the reconstruction header (the claim text of
  [Religion-Empty-Ceremony] keeps the meta-level "The fact that ... implies
  ..." wrapper while the operative content is the embedded diagnosis) is
  mapper-owned; no change proposed here beyond the header note already made.
- No spec, CUE or annotation change; the annotation's two support edges are
  vindicated by this reading.

# Method basis

- **Follows** `method/profiles/exegetic.md:29`, `:3` + FoR
  `Section-IV_D_ACCURACY.md:69`: prefer the reading best supported by textual
  evidence; charity bounded by the text. — and —
  `method/background/critical_thinking/bowell_kemp_ctcg.txt:7017-7026`,
  `:7130-7136`: treat the author's stated conditional as an assumed premise;
  trace it to its covering generalisation. Research-assistant confirmed both
  (session ses_dde675e89ffeh6cgIVr9ft3cQu), and confirmed that the rival
  reading is disfavoured where it would orphan a textually prominent premise
  (`Section-IV_D_ACCURACY.md:72`, `:78`); attribution of the bridge premise
  (4) must be explicit and justified (`exegetic.md:36`, `:91`;
  `Section-IV_D_ACCURACY.md:68`).

# Implications

See "Downstream effects" above. No `work/spec.md` change (clarifying-level
interpretive decision, invariants §4); no constraint change; no artifact edit
(reconstruction and map are reconstructor/mapper-owned). Formalization (M4)
targets the full arc per RFC 0002 and should stress-test premise (4).
