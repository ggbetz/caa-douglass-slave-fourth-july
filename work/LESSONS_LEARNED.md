---
title: Lessons Learned Documentation
owner: project-manager
---

## Lessons

- 2026-11-28 · project-manager · Grounding semantics discipline (claim-to-claim): the checker grounds claim-to-claim map edges ONLY by declared entailment, not by premise/conclusion patterns; dialectical claim→claim support has no groundable form short of re-routing through an argument node. Therefore: when annotated claim→claim relations are dialectical rather than entailments, model them annotation-side as claim→argument relations and mirror as premise edges.
- 2026-11-28 · project-manager · Cite artifact positions by label, not line numbers: line pointers between files (e.g. reconstruction header → map comment) go stale whenever a nearby pass trims lines. Therefore: cross-file pointers name node/item labels; line numbers only within the same file and only when the file is stable.
- 2026-11-28 · project-manager · Annotation schema constraint: `annotation.cue` `_parentKinds` allows arguments only under sections (argument-in-argument nesting forbidden) — learned mid-edit at render time. Therefore: before designing annotation trees, check `_parentKinds`; model argument-over-argument structure via relations, not nesting.
- 2026-11-28 · project-manager · Delegations named skills the assigned agent lacks (`read-annotation` to mapper/reconstructor, `read-argdown` to annotator); agents worked around by direct file reads. Therefore: from now on, assign only skills listed for the delegate's role; fall back to "read the file directly" phrasing.
- 2026-11-28 · project-manager · Map-edge grounding semantics is entailment ([RECON-GROUNDING-RELATIONS]): a claim-to-claim support that is only evidential (e.g. scriptural authority) cannot be mirrored by any groundable edge; remedy is revising the annotated relation with the map (documented departure) or routing the support to the argument as a premise edge. Therefore: when wiring annotated relations, prefer argument-target supports for evidential claims; expect claim-to-claim edges to need entailment.

## Tooling and method feedback

- 2026-11-28 · review-lead · nice-to-have
  - situation: the edge screen flags a support edge `unclear` even after the unstated bridge became an explicit reconstruction premise — the screen appears to weigh gist-level content only.
  - workaround: adjudication via the reconstruction (bridge present).
  - suggestion: re-run the edge screen per-edge with the reconstruction's bridge premises in context.
- 2026-11-28 · reconstructor · nice-to-have
  - situation: `reconstruction-lint`/`reconstruction-validate` accept one ARG only; a space-separated list is parsed as a single unparsable name.
  - workaround: run without ARG (checks all files).
  - suggestion: accept ARG lists or give a clearer usage error.
- 2026-11-28 · mapper · nice-to-have
  - situation: long alternation patterns in `just file-grep` were refused as "unterminated-quote" although quoting is balanced (shorter alternations work).
  - workaround: split into multiple shorter greps.
  - suggestion: document a pattern-length/alternation limit.
- 2026-11-28 · review-lead · nice-to-have
  - situation: `map-inspect` does not annotate which node owns each `+>`/`<+` in nested blocks; edge-ownership is inferable but effortful.
  - workaround: read map.argdown directly.
  - suggestion: per-node edge-ownership annotation in the outline.
- 2026-11-28 · review-lead · nice-to-have
  - situation: screen-flag verdicts (kept/dismissed) from a review are not recorded in any durable artifact; closure reviews cannot verify them independently.
  - workaround: cross-check against the delegation text.
  - suggestion: record per-flag verdicts durably (e.g. a review record file under work/).
- 2026-11-28 · review-lead · nice-to-have
  - situation: `just map-inspect '<Title>'` refused by the shell guard (angle brackets in the argument) though the recipe description shows titles that way.
  - workaround: inspect a neighbouring claim node (bracket-free) and read the file directly.
  - suggestion: document that map-inspect titles are passed bracket-free.
- 2026-11-28 · mapper · nice-to-have
  - situation: `alignment.edge-missing` mirror rule vs. argument-mediated mirror paths: retargeting annotated claim→claim relations to argument items leaves an expected warning with no hint of the recognized resolution.
  - workaround: annotated-side retarget + argument item addition.
  - suggestion: checker/skill should document that claim→argument→claim mediated paths are a recognized mirror form (or accept them).
- 2026-11-28 · reconstructor · nice-to-have
  - situation: relevance check has no exemption for textually-asserted, non-inferential corroboration branches inside one argument file (global-relevance error); recorded in RFC 0003 D6.
  - workaround: corroboration carried in header note / split arguments.
  - suggestion: scheme/side-branch exemption or documented pattern for corroboration branches.
- 2026-11-28 · mapper/reconstructor · nice-to-have
  - situation: `read` tool's line-number prefix (`13: content`) is ambiguous about leading spaces; several `edit` oldStrings failed on over-copied indentation.
  - workaround: trial edits, reverts, `file-grep` with anchored patterns.
  - suggestion: unambiguous prefix format (e.g. `13 | content`), documented.
- 2026-11-28 · reconstructor · nice-to-have
  - situation: CUE error for `implicit_premises` containing an intermediate conclusion was cryptic ("conflicting values false and true").
  - workaround: debugging cycle.
  - suggestion: validator hint "not a premise — remove from implicit_premises".
- 2026-11-28 · mapper · nice-to-have
  - situation: `file-grep` patterns cannot contain `<`/`>` even quoted (escaped `\x3C/\x3E` only); combined `-`+`>` needs fully-escaped `\x2D\x3E`.
  - workaround: escaped forms / direct reads.
  - suggestion: document the escape rules prominently in the recipe description.
- 2026-11-28 · mapper · nice-to-have
  - situation: `reconstruction-validate` is not in the mapper's granted recipes, but end-to-end milestone checks involve reconstruction grounding.
  - workaround: reconstructor runs it.
  - suggestion: grant `reconstruction-validate` to mappers or state explicitly that it is reconstructor-only.
- 2026-11-28 · mapper/reconstructor/annotator/governance-steward · nice-to-have
  - situation: several referenced skills (`read-annotation` for mapper/reconstructor, `read-argdown` for annotator, a `rfc-new` skill for governance-steward) do not exist in the agents' available skills.
  - workaround: direct file reads; governance-steward used the `just rfc-new` recipe.
  - suggestion: add the skills to the roles' lists or fix the references in task templates.
