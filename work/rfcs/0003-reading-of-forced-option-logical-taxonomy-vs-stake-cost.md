---
title: "RFC 0003: Reading of 'forced option': logical taxonomy vs stake-cost"
status: accepted
owner: governance-steward
---

# Context

Review finding MJ3 (documented in `work/plan.md`) records that a major
hermeneutic decision of the James *Will to Believe* CAA was resolved only
inside a reconstruction file
(`existence-of-forced-options-from-improbability.argdown`, premise (6) comment
"taxonomy bridge (§I l.19: a forced option leaves no possibility of not
choosing)"). This RFC documents the reading and its justification.

**The divergence.** The corpus uses "forced option" in two ways:

- *Logical-taxonomy reading* (§I, l.19): a forced option is a complete logical
  disjunction "with no possibility of not choosing" — "there is no standing
  place outside of the alternative".
- *Stake/cost reading* (§VIII l.91, §X l.111): an option is forced "so far as
  that good goes" — leaving it open is not without cost; sceptical waiting
  loses the vital good "just as certainly as if we positively chose to
  disbelieve".

**Decision (in force).** The readings are not competing reconstructions of one
passage but two extensions of the §I logical taxonomy: the stake/cost reading
applies the taxonomy to options whose alternatives are not exhaustive in
logic, but where refusing to choose loses the truth (or a vital good) as
surely as choosing wrongly — so refusing is choosing, and there is in effect
"no standing place outside the alternative" of acting. The project fixes the
§I reading as the *canonical definition* of [Option taxonomy] / "forced", and
treats the l.91/l.111 uses as derived instances. Premise (6) of
`existence-of-forced-options-from-improbability` encodes exactly this bridge:
"Wherever leaving an option open till the coercive evidence arrives is not
without cost, the option is a forced option — there is no standing place
outside the alternative, since refusing to choose loses the truth", marked
implicit and least-sure. The same resolution licenses the §X claims ("so far
as the vital good goes, a forced option" —
`scepticism-is-option-of-risk.argdown` (4); the §X l.111 forced/momentous
analysis in `right-to-believe-on-live-options.argdown`).

# Alternatives considered

- *Two senses, two predicates* (forced-logical vs. forced-cost as distinct
  terms). Rejected: the corpus presents one taxonomy in §I and James himself
  reuses the term at l.91/l.111 ("so far as that good goes" as a scope
  restriction of one concept); splitting the predicate would multiply nodes
  and break the argument's own wording.
- *Stake/cost reading as canonical*. Rejected: §I is the definitional section;
  the logical disjunction criterion is the author's own test, and the cost
  passages presuppose it (waiting "loses the good ... just as certainly as if
  we positively chose to disbelieve" is an argument *that* the option is
  forced, not a definition).

# Method basis

- **Follows** `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:64-69`:
  choose the reading that fits the author's overall stance and use of the
  passage, by charitable interpretation. **Follows**
  `method/guidelines/framework_of_reference/Section-IV_C_EXACTNESS.md:47-54`:
  ambiguous expressions are disambiguated and terminology applied consistently
  across the map. The choice itself is reportable per
  `method/profiles/systematic.md:35,134` ("choice of a specific interpretation
  ... amongst plausible alternatives"; hermeneutic decisions affecting later
  analysis) — this RFC is that record.

# Implications

- The reading is now traceable from one place; the in-file comment in
  `existence-of-forced-options-from-improbability.argdown` (6) remains as the
  operational encoding and may be shortened to point here at the next
  reconstructor pass (not done now — content artifacts are read-only for this
  RFC).
- Affects all arguments carrying the "forced" predicate (taxonomy bridge (6);
  §X forced claims). No map, spec or CUE change required; validators stay
  green.

# Decision

Accepted (governance-steward, 2026-11-28). The resolution was already in force
in the artifacts and triaged by the project-manager (plan, MJ3); with
`approve_breaking_changes: false` the RFC is recorded as accepted. It is
documenting, not changing, the analysis.
