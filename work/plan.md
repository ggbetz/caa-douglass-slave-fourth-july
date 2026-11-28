---
title: Dynamic Project Plan
owner: project-manager
---

# How To Use This Plan

One line per item; status `[ ]` planned, `[~]` delegated, `[x]` completed. Tasks name their agent and milestone. This plan is the project's authoritative state.

# Current Project Phase

*Label:* complete

All milestones M0–M7 plus restructuring milestone R1 are reached; the M7 gate review (review-lead, 2026-11-28) passed the CAA against the full RRS.

# Project Milestones

- [x] **M0** Project initialized — `just corpus-lint` green; charter consulted
- [x] **M1** Corpus surveyed, coarse synopsis — `just synopsis-lint` green; stage-two spec checkpoint closed (no change warranted)
- [x] **M2** First aligned slice (annotations + map, slice 1) — all slice validators green, cross-link ratio 1.0
- [x] **M3** First end-to-end slice (3 reconstructions, grounded) — `just all-validate` green (13 checks)
- [x] **M4** Formalization of key arguments (`formalize: selected`) — `just all-validate` green; only <Church-Form-Not-Principle> formalized (full arc, stress-tested bridge)
- [x] **M5** Baseline CAA coverage for entire corpus — all 4 focus sections spanned; M5-gate review passed with 2 accepted major revisions (→ R1)
- [x] **R1** Restructuring: church (11) rerouting + exception-attack demotion — CLOSED per review-lead confirmation; RFC 0003 accepted
- [x] **M6** Consolidated CAA at baseline quality — review-lead answers all 32 judgment questions with evidence; no Accumulation, Near-duplicates or Comment bulk flaw
- [x] **M7** CAA fully meeting the RRS — M7-gate review PASS; housekeeping MF1–MF3 done; `just all-validate` green (verified after housekeeping)

# Final State

- Corpus: 1 file (Douglass, "What to the Slave Is the Fourth of July?", 1852; 227 lines)
- Annotations: 8 sections (4 focus sections fine-grained, 4 coarse section-only per charter scope), 38 spans (17 arguments, 21 claims), 21 supports / 0 attacks (text-borne)
- Map: 17 arguments + 21 claims, 24 supports / 0 attacks; 7 reconstructed; 7 documented isolated nodes; 7 components (fragmentation traces to reviewed scope decisions, adjudicated at three gates)
- Reconstructions: 7 argument files (church-form-not-principle incl. M4 formalization, superlative-guilt, withheld-powers, english-church-contrast, fsl-implicates-nation, fsl-no-other-nation, internal-trade-double-standard); flagged salient gaps exhibited, not closed
- Alignment: ratios 1/1/1 (17/17 args, 21/21 claims, 38/38 spans); 14 statement-identity groundings; 8 relations-unchecked (unreconstructed arguments, spec-sanctioned)
- Governance: RFC 0001 (church reading), RFC 0002 (grain; partially superseded by RFC 0003), RFC 0003 (R1 restructurings + slice-2 relation decisions), charter 0000
- Open by decision (out of scope, coarse-only sections): thesis grain (mockery 107 vs indictment 93), C.4 status, section H fork — widening THE PRESENT/THE CONSTITUTION would be a breaking scope change for the principal

# Decisions (record, one line each)

- Slice 1 = THE INTERNAL SLAVE TRADE + RELIGIOUS LIBERTY; slice 2 = THE CHURCH RESPONSIBLE + RELIGION IN ENGLAND AND RELIGION IN AMERICA (full span coverage)
- Intra-span relations: annotation side wires them; map mirrors
- E→F seam (140→144): two arguments; cohesion, not premise — no cross edge
- RFC 0001 (accepted): direct modus tollens for <Church-Form-Not-Principle>; RFC 0002 (accepted): full-arc grain, [Religion-Empty-Ceremony] intermediate, applied verdict final
- Bible-edge resolution: [RECON-GROUNDING-RELATIONS] semantics = entailment; dialectical claim→claim supports are modelled claim→argument annotation-side and mirrored as premise edges
- R1 (RFC 0003, accepted): church (11) rerouting — [Worship-A-Curse] premise (10), applied verdict (11) by UI; [Bible-Hypocrites] demoted to corroboration; Church-Exceptions attack demoted to scope qualification
- M4: only <Church-Form-Not-Principle> formalized; FSL split-or-carry later decided: carry [Fugitive-Slave-Law-Tyranny] whole
- M5-gate review: both major revisions accepted and resolved under R1
- Slice-2 decisions: Barnes quote = evidence for ability claim; "takes sides" = thesis claim inside <Church-Bulwark>; G→F support kept (160 hostile position = taking sides)
- Annotation schema: argument-in-argument nesting forbidden (`_parentKinds`); flat tree kept, no schema change (framework); reconstruction carries the nesting
- M7 reconstruction set: 7 arguments; <Church-Bulwark>, <National-Inconsistency>, <National-Verdict> explicitly stay unreconstructed (duplicate/peripheral); <Withheld-Powers> reconstructed as parallel route (ranking premise (5) anchored there)
- M7 charity: internal-trade (4) scale clause dropped; church-form (5) instance-level (text asserts the implication for the church of our country only)

# Tooling notes for delegations

- Do not assign `read-annotation` to mapper/reconstructor or `read-argdown` to annotator — not in their skill lists; say "read the file directly" instead.
- `reconstruction-validate` is reconstructor/reviewer-only; don't name it for mappers.
- `file-grep` patterns: write `<`/`>` as `\x3C`/`\x3E` (`-`+`>` as `\x2D\x3E`); quote all patterns; keep alternations short.
- Argdown edge direction: `A <+ B` = A is supported by B.
- Cross-file pointers cite labels, not line numbers (line trims invalidate numeric pointers).
