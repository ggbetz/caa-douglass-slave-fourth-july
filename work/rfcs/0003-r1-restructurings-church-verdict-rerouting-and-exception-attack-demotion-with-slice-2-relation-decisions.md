---
title: "RFC 0003: R1 restructurings: church verdict rerouting and exception-attack demotion, with slice-2 relation decisions"
status: accepted
owner: governance-steward
---

# Context

The R1 restructuring milestone reviews the slice-2 map pass (M5) and the
<Church-Form-Not-Principle> reconstruction (M4 rewording) at the M5 gate.
The review surfaced three accepted major revisions, one minor finding, and
one validator observation; the slice-2 relation decisions (a)–(d) existed
only as map comments (`work/reconstructions/map.argdown:35-40`) and the
review recommended RFC density because [Church-Takes-Sides] is textually
central. The project-manager ratified all substantive decisions before this
RFC; per `work/spec.md` Documentation, interpretive revisions are documented
here densely, with corpus and spec citations.

Affected spec sections: **Accuracy of Reconstructions** ("textual
traceability and faithful attribution take precedence over inferential
repair; weaknesses of the textual argument are exhibited, not fixed"),
**Accuracy of Argument Map** (untenable indicated relations are flagged,
documented, and the annotated relation revised with the map), and
**Alignment Requirements** (map relations grounded in the argument files;
map and annotation agree).

# Proposal

All decisions are **revisions of existing analyses** (reconstruction, map,
annotation states), not changes to goals, targets, or standards — clarifying
under `method/guidelines/invariants.md` §4. No spec change; no principal
approval required.

## Decision 1 — Church-Form-Not-Principle rerouting (accepted major revision 1)

**Finding.** The M4 rewording routed the curse verdict through the scriptural
address so [Bible-Hypocrites] stayed deductively load-bearing — an
inferential repair, forbidden by `work/spec.md` Accuracy of Reconstructions.
Symptom: `screen.formalization-unclear` on the (11) formula.

**Ratified fix** (implemented by the reconstructor in
`work/reconstructions/arguments/church-form-not-principle.argdown:15-29`,
"R1 reroute" note):

- Old (10) [Bible-Hypocrites] and old (11) implicit verdict-bridge are
  **removed from the deductive structure**.
- [Worship-A-Curse] is now premise **(10)**: the verdict is *textually
  asserted* with its own condition baked into its content (corpus 140: "A
  worship that can be conducted by persons who refuse to give shelter … is
  a curse, not a blessing to mankind"), and the applied verdict (11) "the
  worship of the church of our country is a curse, not a blessing to
  mankind" follows by **universal instantiation from (9) + (10)**.
- `implicit_premises` are now **[3,5,8]**; the formalization is updated
  (the `OmitsWeightierMatters` / `BibleAddressesHypocrite` declarations
  dropped).
- [Bible-Hypocrites] (corpus 140, Matthew 23) is **demoted to
  scriptural-condemnation corroboration** (scheme-level), carried in the
  file header note, not a premise: it is additional scriptural condemnation
  of the same persons, not the inferential route to the verdict.

## Decision 2 — Consequence: grounding, isolation, annotation revision; supersedes RFC 0002's scriptural-condemnation framing

The map edge [Bible-Hypocrites] +> <Church-Form-Not-Principle>
(`work/reconstructions/map.argdown:463`) loses its grounding
(`alignment.ungrounded` — expected under open R1). **Project-manager
decision:** the edge is **removed**; [Bible-Hypocrites] stays a mapped
claim, **isolated with a documented comment**; the textual link is carried
by the annotation tree nesting under A-church-form-not-principle
(C-bible-hypocrites is its child span,
`work/annotations/douglass_what-to-the-slave-is-the-fourth-july.yml:123-128`).
The annotated relation `C-bible-hypocrites supports
A-church-form-not-principle` (yml:127-128) **will be revised with the map**
(Accuracy of Argument Map), i.e. the supports entry is withdrawn.

**Revision to RFC 0002, recorded here rather than by editing it**
(artifact-ownership discipline; supersedes RFC 0002 §Proposal(a) on this
point): RFC 0002 framed the chain as running "… → scriptural condemnation
(Matthew 23 quoted in [Bible-Hypocrites])"
(`work/rfcs/0002-grain-of-church-form-not-principle-full-arc-to-the-applied-curse-verdict.md:35`)
and rejected the truncated grain partly because it would orphan
C-bible-hypocrites's support edge (:62-64). The rerouting **retires the
"argument from scriptural condemnation" scheme for this argument**: the
scriptural address is no longer a step of the arc. The full-arc grain
decision itself is unaffected — indeed strengthened: the applied verdict now
follows from the text's own asserted condition with no inferential repair.

## Decision 3 — Church-Exceptions attack demotion (accepted major revision 2)

**Finding.** Corpus 156 is a **scope qualification** of Douglass's own
indictment ("In speaking of the American church, however, let it be
distinctly understood that I mean the great mass of the religious
organizations of our land. There are exceptions, and I thank God that there
are"), not an attack on the truth of [Church-Takes-Sides] (corpus 144: "the
church of this country is not only indifferent to the wrongs of the slave,
it actually takes sides with the oppressors"); the strict attack asserts an
opposition the text does not make.

**Ratified fix:** the attack edge <Church-Exceptions> ->
[Church-Takes-Sides] (`work/reconstructions/map.argdown:513`) and the
annotated relation `A-church-exceptions attacks C-church-takes-sides`
(yml:188) **will be removed** (annotation revised with the map).
[Church-Mass-Not-All] stays as the **object-level qualification claim**
(map.argdown:229); <Church-Exceptions> and C-church-mass-not-all become
**documented unlinked/isolated nodes**.

## Decision 4 — Slice-2 relation decisions (a)–(d)

Currently documented only in map comments; recorded here with the evidence.

- **(a) Attack target decision — superseded by Decision 3.** Original
  decision (map.argdown:36, :492-501): the annotated attack kept on
  [Church-Takes-Sides]; the alternative target [Popular-Church-Abomination]
  already scopes itself to the "popular church" of corpus 146, which the
  mass qualifier does not contradict but specifies. Superseded: the attack
  edge is removed entirely.
- **(b) G→F support kept** (map.argdown:37, :502-508, edge at :512):
  <English-Church-Contrast> +> [Church-Takes-Sides]. Corpus 160 asserts the
  American church's hostile stance, not merely a contrast: the anti-slavery
  movement "will cease to be an anti-church movement, when the church of
  this country shall assume a favorable, instead of a hostile position
  towards that movement" — a hostile position towards the anti-slavery
  movement *is* taking sides with the oppressors. The argument is homed in
  group G (RELIGION IN ENGLAND AND RELIGION IN AMERICA, its own section
  span); the edge is drawn at F's pivot claim.
- **(c) E→F seam — no edge** (map.argdown:335-339): corpus 144's "not only
  indifferent" presupposes the slice-1 silence diagnosis (RELIGIOUS
  LIBERTY) as **cohesion, not premise**; the inference in <Church-Bulwark>
  runs from the bulwark, shield and Divine-sanction evidence alone, so no
  edge from [Religion-Empty-Ceremony] / <Church-Form-Not-Principle> is
  drawn.
- **(d) No bridge edges from G to [Religion-Empty-Ceremony] /
  [Worship-A-Curse]** (map.argdown:532-534): corpus 146 parallels
  [Worship-A-Curse] in content only ("we pronounce to be an abomination in
  the sight of God"); the text draws no inference between the sections, and
  none is forced.

## Decision 5 — Near-duplicate resolution (review minor finding)

The [Slave-Trade-Terrible-Reality] +> [Traffic-In-Operation] claim-to-claim
edge (`work/reconstructions/map.argdown:439`; annotation yml:49) is a
loosely-worded entailment (`screen.relation-unclear` / `edge-unclear`).
**Ratified:** the annotation **drops** `C-slave-trade-terrible-reality
supports C-traffic-in-operation` and instead wires `A-woldfolk-testimony
supports C-traffic-in-operation` — the testimony block (corpus 152) supports
the summing claim directly, parallel to `A-slave-trade-operation supports
C-traffic-in-operation` (yml:44) — both sentences sit in corpus 117
("To me the American slave-trade is a terrible reality. When a child, my
soul was often pierced with a sense of its horrors …"). The map mirrors this
(<Woldfolk-Testimony> +> [Traffic-In-Operation]; the terrible-reality →
traffic edge removed; [Slave-Trade-Terrible-Reality] stays supported by
<Woldfolk-Testimony>, yml:54).

## Decision 6 — Validator observation for the record

Reconstructor, R1: the relevance check has **no exemption for
textually-asserted, non-inferential corroboration branches inside one
argument file** — any premise not feeding the main conclusion fails global
relevance. Worth a method/RFC note if corroboration branches are ever to
live inside single reconstructions. Recorded here; no constraint change
now (`work/constraints/argdown.specs.cue` untouched).

# Method basis

- **Follows** `work/spec.md` Accuracy of Reconstructions (weaknesses
  exhibited, not fixed; Decision 1) and Accuracy of Argument Map (untenable
  indicated relations flagged, documented, and the annotated relation
  revised with the map; Decisions 2-3, 5) — and —
  `method/background/critical_thinking/bowell_kemp_ctcg.txt:1387-1408`
  (quantifier-free generalisations are not typically intended as hard
  generalisations; an exception is answered by making the intended scope
  explicit, not by refutation — supports Decision 3's demotion of the
  strict attack to an object-level qualification) — and —
  `bowell_kemp_ctcg.txt:11132-11133` (an argument is premises advanced in
  support of a conclusion; a citation that does not feed the conclusion is
  not a premise — supports Decision 1's corroboration demotion), with
  `:9380-9391` (implicit premises added only with justification).
  Research-assistant confirmed both directions (session
  ses_dde50aae7ffeMoM5jq7ZmetjtC) and noted that a positive category for
  "scheme-level documented corroboration" is a **project-side convention**,
  not methods-text authority — consistent with Decision 6's observation
  that the tooling likewise has no such category.

# Implications

- **No `work/spec.md` change** (revisions of analyses within the existing
  accuracy/alignment parameters; invariants §4). **No CUE constraint
  change**; Decision 6 is recorded for a possible future method note.
- **No artifact edit by this agent**: Decision 1 is already implemented in
  the reconstruction (reconstructor-owned); the map and annotation
  revisions are mapper/annotator-owned, routed via the project-manager.
- **Follow-ups for `work/plan.md`:**
  1. Mapper: remove the edge [Bible-Hypocrites] +>
     <Church-Form-Not-Principle> and isolate [Bible-Hypocrites] with a
     documented comment; remove <Church-Exceptions> -> [Church-Takes-Sides]
     (and its map comment, decision (a), updated); remove the
     [Slave-Trade-Terrible-Reality] +> [Traffic-In-Operation] edge and draw
     <Woldfolk-Testimony> +> [Traffic-In-Operation].
  2. Annotator: withdraw the `supports` entry of C-bible-hypocrites (textual
     link carried by the tree nesting under A-church-form-not-principle);
     remove `A-church-exceptions attacks C-church-takes-sides`; drop
     `C-slave-trade-terrible-reality supports C-traffic-in-operation` in
     favor of `A-woldfolk-testimony supports C-traffic-in-operation`.
  3. Re-run `just alignment-validate` to confirm the ungrounded edge is
     resolved and map/annotation agree.

# Decision

**Accepted** (2026-11-28). All substantive decisions (1-5) were ratified by
the project-manager at the M5-gate/R1 restructuring review before this RFC
was written; this RFC records them densely per `work/spec.md`
Documentation. Decision 1 is implemented; Decisions 2-5 await the
mapper/annotator revisions via `work/plan.md`; Decision 6 is recorded for
the record with no action.
