---
title: "RFC 0002: Grain of Church-Form-Not-Principle: full arc to the applied curse verdict"
status: accepted
owner: governance-steward
---

# Context

Milestone M3 requires documenting the grain decision for
<Church-Form-Not-Principle>. The annotated argument span covers corpus
138–140 and contains three claims inside it ([Religion-Empty-Ceremony],
[Worship-A-Curse], [Bible-Hypocrites], A-church-form-not-principle's children
in the annotation file). The map gist
(`work/reconstructions/map.argdown:194`) had previously suggested the argument
concludes at the general diagnosis/verdict level; the full-arc reconstruction
extends to the applied verdict. This RFC records the choice of grain.

# Proposal

**Decision (documented, not a change to any artifact):** the reconstruction is
a *full arc* from the annotated span, with [Religion-Empty-Ceremony] as an
**intermediate conclusion** and the **applied verdict** "the worship of the
church of our country is a curse, not a blessing to mankind" as the **final
conclusion** (implicit; step (12) in the reconstruction) — instead of stopping
at [Religion-Empty-Ceremony] as the map gist previously suggested.

## Competing readings and textual evidence

**(a) Full arc to the applied verdict (chosen).**
- The span itself runs a connected chain: diagnosis (form, not vital principle
  requiring active benevolence) → concretization ("It esteems sacrifice above
  mercy; psalm-singing above right doing; solemn meetings above practical
  righteousness") → general verdict ("A worship that can be conducted by
  persons who refuse to give shelter ... is a curse, not a blessing to
  mankind", [Worship-A-Curse]) → scriptural condemnation (Matthew 23 quoted in
  [Bible-Hypocrites]). Omitting these sub-arguments would drop "important
  sub-arguments", a low-accuracy indicator (`Section-IV_D_ACCURACY.md:78`).
- The application to the church of our country is **implicit in the span but
  licensed by the text**: corpus 146 (THE CHURCH RESPONSIBLE) states "All this
  we affirm to be true of the popular church, and the popular worship of our
  land and nation—a religion, a church, and a worship which, on the authority
  of inspired wisdom, we pronounce to be an abomination in the sight of God",
  and corpus 144 asserts the church's indifference outright ("the church of
  this country is not only indifferent to the wrongs of the slave"), licensing
  the intermediate accusation (3). The methods texts allow adding an
  unexpressed conclusion the tone/context makes clear
  (`bowell_kemp_ctcg.txt:641-650`, `:5165-5168`), with the licensing passage
  recorded (`exegetic.md:36`, `:91`) — both licensing passages are cited in
  the reconstruction header.

**(b) Stop at [Religion-Empty-Ceremony] (rejected; the prior map gist).**
- Textual evidence for it: the "implies" sentence makes the diagnosis the
  most explicit conclusion of the passage, and the later verdict sentence
  ("A worship that can be conducted ...") is phrased generally, about worship
  as such, not about "the church of our country"; the applied conclusion is
  nowhere stated *inside* the span.
- Why rejected: it truncates a chain the text itself presents; the
  fine-scale, exactness-level profile for a textually central argument
  requires intermediate conclusions and multi-step reasoning
  (`exegetic.md:65`; `Section-IV_B_SCALE.md:76`); and stopping short leaves
  the in-span claims [Worship-A-Curse] and [Bible-Hypocrites] with no role in
  the argument, orphaning the annotated claim C-bible-hypocrites's support
  edge to C-worship-curse. The general-verdict-only variant of (b) —
  concluding at [Worship-A-Curse] as the current map gist does — is closer but
  still stops one step short of the application the author clearly makes
  elsewhere in the corpus.

## Reasons for the choice

- The text's own chain runs through the general verdict to its target: the
  passage is about *the church of our country* from its first sentence (the
  conditional of corpus 138), so the applied reading is the one that "fits the
  author's overall stance and use of the passage"
  (`Section-IV_D_ACCURACY.md:69`).
- The gap between the in-span text and the applied conclusion is handled
  exactly as the profile demands: the final conclusion is marked as an
  attributed implicit conclusion with its licensing passage (corpus 146)
  recorded — flagged, not silently closed (`exegetic.md:29`).

## Downstream effects

- **Map gist update**: the gist of <Church-Form-Not-Principle> in
  `work/reconstructions/map.argdown` is being updated by the mapper from the
  general verdict to the applied verdict ("the worship of the church of our
  country is a curse, not a blessing to mankind"). Task for the
  project-manager to schedule with the mapper; this RFC is the justification.
- **Formalization (M4)**: should target the full arc (steps (1)–(12)),
  including the intermediate conclusion (3) and the attributed implicit
  premises (4), (7), (10), not just the modus-tollens core.
- **[Worship-A-Curse] stays a mapped claim**: it is not demoted to a mere
  restatement or removed from the map; it is the intermediate general verdict
  of the arc and the claim that [Bible-Hypocrites] supports.
- No spec, CUE or annotation change; the annotation structure (argument with
  three child claims) is fully consistent with the full-arc grain.

# Method basis

- **Follows** `method/profiles/exegetic.md:65` + FoR
  `Section-IV_B_SCALE.md:76` (fine-scale, multi-step reconstruction with
  explicit intermediate conclusions for textually central arguments) — and —
  `method/background/critical_thinking/bowell_kemp_ctcg.txt:641-650`,
  `:5165-5168` (unexpressed conclusions may be added when tone/context makes
  them clear), with the licensing-passage requirement
  (`exegetic.md:36`, `:91`) satisfied by corpus 144 and 146.
  Research-assistant confirmed the synthesis: dropping the applied arc is a
  low-accuracy indicator (`Section-IV_D_ACCURACY.md:71-72`, `:78`), and the
  implicit final conclusion must be explicitly marked as attributed-implicit
  with its licensing passage (session ses_dde675e89ffeh6cgIVr9ft3cQu).

# Implications

See "Downstream effects" above. No `work/spec.md` change (interpretive
decision within the existing scale/exactness parameters; invariants §4); no
CUE constraint change; no artifact edit by this agent (reconstruction and map
are reconstructor/mapper-owned). Follow-ups for `work/plan.md`: (1) mapper
updates the <Church-Form-Not-Principle> gist per this RFC; (2) M4
formalization covers the full arc with premise (4) as the stress-test target
(per RFC 0001).
