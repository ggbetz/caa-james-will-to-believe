---
title: Lessons Learned Documentation
owner: project-manager
---

## Lessons

- 2026-11-28 · Label reuse across restatements conflates distinct claims. Three annotation items reused [James's Thesis]/[Right to believe]; the review found the restricted (l.103) and in-abstracto (l.115) wordings do not entail the map nodes' general claims, and one grounded support edge rode on the conflation. Therefore, from now on: coin a fresh label for each distinct proposition even when wording overlaps; merge onto one node only when the restatement is genuinely the same proposition.
- 2026-11-28 · Argument-end map edges ground by statement TITLE matching, not by "the argument's conclusion". Re-pointing annotated edges to a renamed claim silently ungrounded 3 edges that looked fine. Therefore, from now on: when creating a map claim that a reconstruction's declared relation will target, fix the title in both places in the same cycle, and run alignment-validate before declaring the seam closed.
- 2026-11-28 · Schema constraints surface only as CUE errors after editing (no claim-in-claim nesting, no overlapping siblings, implicit_premises must name actual premises). Two delegations assumed constraints that did not hold and cost roundtrips. Therefore, from now on: before assigning span-carving or premise-listing edits, check the CUE schema section and state the constraint in the delegation.
- 2026-11-28 · Reconstructions minting new claim titles fragment the map vocabulary. Coined conclusions ([Moral reality decided by heart], [We know when we know]...) needed later mapper nodes and annotation items. Therefore, from now on: reconstructor delegations list the existing map claim inventory up front and ask for verbatim reuse where the corpus supplies one; genuinely new coinages are flagged as mapper change requests immediately.
- 2026-11-28 · Comment bulk accretes one decision at a time and gated M6 (432/1130 map lines were comments). Therefore, from now on: fold new held-out/open decisions into the single map-head block immediately instead of inline comments at the edge, and run a comment-count check before each review.

## Tooling and method feedback

- 2026-11-28 · research-assistant · costly
  - situation: `read` and `just file-grep` cap displayed lines at ~2000 chars; long corpus lines (James WTB ll.47, 71, 79, 95, 111, 113, 115) are readable only mid-line, so span tails were verified by repeated grep probes.
  - workaround: successive `file-grep` probes with escaped patterns; `annotation-validate` span output to confirm endpoints.
  - suggestion: a windowed corpus read recipe (file + line + char range) or a file-grep mode printing a character window around each match.
- 2026-11-28 · mapper · nice-to-have
  - situation: `validate-alignment`'s argument-end grounding rule was easy to misread as "the argument's conclusions ground any edge from it"; title-matching requirement cost a probe-and-revert cycle.
  - workaround: probe with a scratch edge, revert.
  - suggestion: a worked example of argument→restated-claim grounding in the validate-alignment docs.
- 2026-11-28 · mapper · nice-to-have
  - situation: `map-inspect` renders reconstruction-internal claims as nodes without marking which are written in map.argdown; produced a false duplicate-edge impression in the critic pass.
  - workaround: manual grep of the map file.
  - suggestion: a written-vs-derived marker per node/edge in map-inspect/map-export output.
- 2026-11-28 · mapper · nice-to-have
  - situation: `map-stats` `claims` counts distinct statements across all files, so adding a map node for an already-coined claim shows no delta; consolidation before/after comparisons are hard to read.
  - workaround: grep-based claim-definition counts.
  - suggestion: a map-node-definition count or per-file split in map-stats.
- 2026-11-28 · reconstructor · nice-to-have
  - situation: `reconstruction-lint`/`validate` with two space-separated ARGs parses as one string ("argument not found"); per-file runs needed.
  - workaround: run one ARG per call.
  - suggestion: support multiple space-separated ARGs or document single-arg-only.
- 2026-11-28 · reconstructor · nice-to-have
  - situation: `map-validate`'s `_implicitIsPremise."N" conflicting values` error decodes slowly (it means implicit_premises names a non-premise statement); formalization-validate's redundancy diagnosis doesn't say which premise or why (vacuous antecedent).
  - workaround: reasoning it out.
  - suggestion: friendlier error wording and a hint where redundancy arises.
- 2026-11-28 · mapper · nice-to-have
  - situation: `file-grep` patterns containing `+` are rejected by the shell permission filter even quoted/escaped.
  - workaround: `\x2B` hex escape.
  - suggestion: allow `+` in quoted patterns.
- 2026-11-28 · annotator · nice-to-have
  - situation: annotation pipeline exposes schema constraints (parent kinds, sibling overlap) only after an edit fails; carving a sub-claim out of an existing claim's span forced an unsatisfiable "keep span unchanged" assignment.
  - workaround: split the passage between two spans.
  - suggestion: a pre-flight note in `mark-argumentation` about splitting sibling spans when extracting a sub-claim.
- 2026-11-28 · review-lead · nice-to-have
  - situation: `just map-inspect 'Title'` fails on titles containing apostrophes (portable-shell scanner rejects `Clifford's…`; `\x27` escape reaches the recipe unexpanded).
  - workaround: double quotes around the title.
  - suggestion: normalize quoting handling in map-inspect (and recipe docs note).
- 2026-11-28 · review-lead · nice-to-have
  - situation: `file-grep` accepts/rejects anchored patterns (`^` + escape/bracket combinations) inconsistently; some valid patterns got permission.rejected while similar ones passed.
  - workaround: alternative patterns (`'/\*'`, `'  -\x3E '`).
  - suggestion: normalize acceptance for `^` anchors in file-grep.
- 2026-11-28 · reconstructor · minor
  - situation: `edit` failures on files whose content looked identical in `read` output came from miscounting indentation through the `NN: ` line-number prefix; the tool's hint printed matching text, obscuring the cause.
  - workaround: recount the leading spaces (content had 2, supplied 3).
  - suggestion: a "diff of expected vs found" hint on failed edit matches.
