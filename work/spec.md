---
title: Reconstruction Requirements Specification (RRS)
subtitle: "Project: Exegetic CAA of Douglass, What to the Slave Is the Fourth of July? (1852)"
owner: governance-steward
profile: exegetic
formalize: selected  # selected | all — see "Normative Rationality Standard"
approve_breaking_changes: false  # true: breaking changes wait for principal approval (set by the principal only)
screening: {enabled: true}  # screens run in review via just all-screen (RFC 0012)
---

<!--
This boilerplate is a complete, valid specification (the "systematic"
profile) — the project runs with it as shipped. To tailor it, run the
optional onboarding agent before content work starts: it interviews the
principal (onboard-project skill) and compiles their choices into this
file and the project charter (work/rfcs/0000-project-charter.md; absent
charter = shipped defaults in effect). Once content work exists, spec
changes go through the governance-steward's RFC route instead.
-->

<!-- FRAMEWORK ZONE (onboarding-immutable): from here to the PROJECT
SPECIFICATION heading, this file defines the formal framework — artifact
kinds, file layout, validator wiring. Onboarding and spec revisions must not
weaken it; the validators always rule. -->

# DEFINITIONS


## Resources

*Primary Documents*
- Argumentative texts to be analysed
- Stored in `corpus`

*Background Documents*
- Context for primary documents
- Textbooks on argument analysis 
- Technical documentation
- Stored in `method/background`


## Artifacts

*Annotation Documents*
- Free-form argumentative synopsis of primary texts 
  - File path: `work/synopsis.md`
- Annotation files
  - Mirror the *primary document* files 1:1, with identical base filenames. 
  - Mark sections, arguments and claims of *primary documents* as spans to explicate argumentative structure of texts
  - File paths: `work/annotations/**/*.yml`; renderings (generated): `work/annotated/**/*.xml`
  - Scheme and ID convention: `method/schemas/annotation.cue` (style guide: `method/guidelines/annotation.md`)
  - Reference example: `method/examples/censorship/annotations/`

*Argdown Documents*
- Contain *informal argument maps* and *formal logical reconstructions*
- Follow Argdown syntax rules and conventions
- Single central entrypoint (frontmatter and `@include` lines only; maintained by reconstructor)
  - File path: `work/reconstructions/main.argdown`
- Argument map (claims, argument gists, dialectical structure; owned by mapper)
  - File path: `work/reconstructions/map.argdown`
- Logical reconstructions (owned by reconstructor; default organization: one file per reconstructed argument, see `[FILE-SKELETON]` in `method/guidelines/argdown-core.md` for alternatives)
  - File paths: `work/reconstructions/arguments/*.argdown`
- Reference example: `method/examples/censorship/reconstructions/`

*Informal Argument Map (Argdown Snippet)*
- Part of an *Argdown document*
- Defines claims (`[label]: proposition`) and arguments (`<label>: gist`)
- Describes support (`<+`) and attack (`<-`) relations between claims and arguments
- Represented as nested list in plain text 

*Formal Logical Argument Reconstruction (Argdown Snippet)*
- Part of an *Argdown document*
- Presents the internal inferential structure of an argument in standard form
- Identifies an argument's conclusion, premises, and intermediate conclusions
- Details how the conclusion is inferred from the premises
- May provide logical formalizations

*Comprehensive Argumentative Analysis*
- Collection of *Annotation* and *Argdown* documents
- Contains annotations, argument maps, and logical reconstructions mutually referencing each other
- Represents the state of analysis of the primary corpus

*RFCs*
- Used to plan, discuss, review, refine and document major interpretative decisions or revisions of existing analyses 
- Stored at `work/rfcs`

## Attributes

See [Framework of Reference](method/guidelines/framework_of_reference/)


<!-- PARAMETER ZONE: the sections below hold this project's methodological
choices — the shipped systematic-profile defaults, unless tailored by the
onboarding agent or revised via RFC. Subsections explicitly marked as
framework remain onboarding-immutable. -->

# PROJECT SPECIFICATION


## Goals and Rationale

This project aims to create an exegetically insightful and hermeneutically faithful CAA of the primary corpus and shall include
1. argumentative text annotations,
2. a single, connected argument map, and
3. logical reconstructions of the individual arguments.

The overarching goal of this project is to closely understand and carefully trace the argumentation as developed in the primary corpus:
- Which theses do the authors actually advance, and with which arguments?
- How do the texts' argumentative moves relate to and engage with each other?

The CAA shall be suited to serve as basis for
- further in-depth interpretation of key texts from the corpus,
- critical assessments of existing hermeneutic analyses, and
- informing future scholarly and exegetic work about the authors of key primary texts.


## Normative Rationality Standard

*Type of standard and primary focus*
This project treats core arguments as aiming at deductively valid inferences in classical logic, employed as an interpretive instrument: reconstruction makes the texts' inferential commitments explicit rather than repairing them.

*Criterion for correctness of inference*
An inference is considered correct if, after suitable reconstruction, the conclusion is a deductive consequence of the premises, and no premise is redundant. Among reconstructions meeting this criterion, prefer the one best supported by textual evidence; do not strengthen an argument beyond what the text can support, and flag textually salient gaps (missing or implausible connecting premises) rather than silently closing them.

*Formalization coverage* (front matter `formalize`, typed in `method/schemas/spec.cue`)
`selected`: which arguments are formalized follows the scale and exactness requirements below; formalization checks apply to every argument that carries formulas and skip the others. (`all` would require every reconstructed argument to be fully formalized.)


## Documentation

Interpretive decisions shall be documented in RFCs more densely than in a systematic project, since path dependencies here are hermeneutic, covering, for example:
- Initial identification and subsequent revisions of the central claims (and issues)
- Every choice among competing plausible readings of a central argument, with the textual evidence for each reading
- Attributions of implicit premises or conclusions to an author, with the passages that license the attribution
- Decisions to depart from an author's own wording or argumentative order and affect subsequent argumentative analyses

Minor decisions and deliberation may be documented in commit messages or left undocumented altogether.


### Machine-checkable Constraints

<!-- FRAMEWORK (onboarding-immutable): validator wiring. Onboarding may add
project-specific CUE constraints (tighten-only), never relax shipped checks. -->

Some structural and alignment requirements from this RRS are (partly)
expressed as CUE constraints: `method/schemas/argdown.cue` + `work/constraints/argdown.specs.cue` (`just map-validate`) and `method/schemas/annotation.cue` + `work/constraints/annotation.specs.cue` (if present; `just annotation-validate`). The project files also
serve as a place for temporary, project- or sprint-specific checks that
are useful to enforce automatically. When stable requirements change
and are amenable to automatic checking, contributors are encouraged to
update them accordingly.


## Scope Requirements

*Scope of Annotations*
- Only the sections THE INTERNAL SLAVE TRADE, RELIGIOUS LIBERTY, THE CHURCH RESPONSIBLE, and RELIGION IN ENGLAND AND RELIGION IN AMERICA of Douglass's "What to the Slave Is the Fourth of July?" (1852) shall be covered.
- Arguments and claims are annotated as spans where they are mapped; the rest of these sections is covered by sections.
- The sections outside the covered sections (THE PRESENT, THE CONSTITUTION) are covered by sections (title and summary) and carry no argument or claim spans.

*Scope of Argument Map*
- All arguments and claims advanced in the covered sections shall be mapped, including auxiliary material where it is textually prominent.
- Only argumentative material that is plainly incidental in the texts may be omitted.

*Scope of Logical Reconstructions*
- Arguments that are central in the covered sections (by the author's own emphasis) are logically reconstructed.
- Peripheral arguments do not have to be reconstructed in standard form.


## Scale Requirements

*Scale of Annotations*
- Annotations shall track the texts' own argumentative units: where a text distinguishes steps, the annotation distinguishes them; where a text develops one line of reasoning across a passage, a single span is used.

*Scale of Argument Map*
- The map aims at a fine-scale representation that mirrors the texts' argumentative structure, including textually prominent subarguments.
- Aggregation is permitted only where the texts themselves treat material summarily.

*Scale of Logical Reconstruction*
- Fine-scale analysis is required for textually central arguments, with intermediate conclusions where the texts indicate inferential steps, and formalizations where they disambiguate readings.
- More coarse-scale analysis is permitted for peripheral reconstructed arguments.


## Exactness Requirements (Precision)

*Exactness of Annotations*
- High-resolution annotation with precise span delimitation is required; descriptions shall stay close to the texts' own wording.

*Exactness of Argument Map*
- Highly precise argument maps are required; gists and propositions shall be worded so that the underlying passages remain recognizable.

*Exactness of Logical Reconstructions*
- High precision analyses for textually central arguments are required; premises and conclusions shall be worded as closely to the text as logical streamlining permits.
- Less precise reconstructions of peripheral arguments are acceptable.


## Accuracy Requirements

*Accuracy of Annotations*
- High accuracy and exact fit of spans and descriptions to the source text are required; annotated relations follow the map where it departs from the text (*Accuracy of Argument Map*).

*Accuracy of Argument Map*
- All arguments and claims in maps must be traceable to specific passages in primary texts.
- Wording of argument map nodes shall stay close to the primary texts; deviations require an interpretive reason.
- Mapped support and attack relations shall reflect the dialectic structure as indicated in the texts; departures (where indicated relations are untenable) are flagged and documented, and the annotated relation is revised with the map, so that annotations and map agree (*Alignment Requirements*).

*Accuracy of Reconstructions*
- Every premise and conclusion of a reconstructed argument is either traceable to primary texts or explicitly marked as an attributed implicit assumption, with the attribution justified.
- Logical reconstructions prioritize exegetic over systematic accuracy: textual traceability and faithful attribution take precedence over inferential repair; weaknesses of the textual argument are exhibited, not fixed.
- Arguments are formalized where formalization disambiguates between readings, not to strengthen them.


## Alignment Requirements

<!-- FRAMEWORK (onboarding-immutable): alignment discipline is part of the
formal framework and is mechanically checked; onboarding does not touch it. -->

Annotations, argument maps, and logical reconstructions shall be tightly aligned so that discrepancies can be used to cross-check and improve the analysis:
- Unique labels for claims and arguments consistently shall be used throughout CAA components.
- Explicit cross-references between CAA components are required at first occurrence, per `[LINK-XML-AT-FIRST-OCCURRENCE]` in `method/guidelines/argdown-core.md`: Argdown nodes carry `annotation_ids`, annotation spans carry matching `labels`, symmetrically.
- Argument gists in maps shall fit the corresponding reconstruction’s premise–conclusion structure.
- Support and attack relations in maps shall mirror annotated argumentative cross-span links.
- Support and attack relations in maps need to be grounded in the relations declared in the argument files, reflecting how conclusions and premises are logically related.

Mechanical checks (all run by `just all-validate`): cross-linking and label consistency are checked by
`just alignment-validate`; annotation-text fit by
`just annotation-validate`; structural constraints on
Argdown exports by `method/schemas/argdown.cue` + `work/constraints/argdown.specs.cue` (`just map-validate`) and on annotation files by `method/schemas/annotation.cue` + `work/constraints/annotation.specs.cue` (if present; `just annotation-validate`). Grounding of
map edges (`argdown-reconstruction.md [RECON-GROUNDING-RELATIONS]`) is checked by
`just alignment-validate`; edges with unreconstructed arguments are not checked.
