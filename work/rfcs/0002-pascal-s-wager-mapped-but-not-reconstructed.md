---
title: "RFC 0002: Pascal's Wager mapped but not reconstructed"
status: accepted
owner: governance-steward
---

# Context

Review finding MJ3 (documented in `work/plan.md`) records that a major
interpretive decision of the James *Will to Believe* CAA lives only in a map
comment (`map.argdown`, §II: "<Pascal's Wager> stays unreconstructed by
decision"). This RFC documents it.

**Decision (in force).**

1. *Unreconstructed by decision.* The wager argument <Pascal's Wager> is
   mapped (gist, annotation link "A-pascal-wager") but is not given a logical
   reconstruction file. It is treated as an **auxiliary argument** under the
   systematic profile: auxiliary arguments of minor relevance to the project's
   key questions need not be reconstructed in standard form. James cites the
   wager only as a foil for his liveness analysis in §II.
2. *Attack relation type.* <Wager needs a live option> is mapped as an
   **attack** on <Pascal's Wager> (annotated "A-pascal-criticism attacks
   A-pascal-wager"). The best reading is an **undercut of the wager's
   liveness presupposition** — that the option it offers the will is living
   for the unbeliever (premise (8) of
   `wager-needs-a-live-option.argdown`) — not a plain contrary of the
   wager's conclusion (one ought to stake on God's existence). The claim
   [Pascal Wager Liveness Condition] is reconstructed as the positive
   statement of that presupposition's negation, supported by [Liveness is
   relational].

# Alternatives considered

- *Full reconstruction of <Pascal's Wager>* (finite loss vs. infinite gain,
  expectation over live/dead branches). Rejected: the wager is not a key
  question of this corpus (it is James's target's argument, stated in passing,
  and deliberately travestied with masses and holy water); reconstructing it
  would add nodes and formalization without serving a spec requirement.
- *Reclassifying the attack as a contrary of the wager's conclusion.* Rejected:
  James's criticism leaves the wager's arithmetic untouched; it denies that
  the option is live for the unbeliever, which undercuts the argument's
  applicability, not its conclusion.

# Method basis

- **Follows** `method/profiles/systematic.md:51` (operative per `work/spec.md`
  front matter `profile: systematic`): "Auxiliary arguments in map that are
  judged to be of minor relevance do not have to be reconstructed in standard
  form." **Follows** `method/guidelines/argdown-core.md:221`
  ([CORE-OBJECT-LEVEL]): criticism of an argument is typed as "an attack on
  the premise it denies (`->`, `><`) or an undercut of its inference (`<_`)"
  — an attack on a presupposition is not a plain contrary of the conclusion.

# Implications

- Artifacts: `map.argdown` (<Pascal's Wager>, <Wager needs a live option>,
  [Pascal Wager Liveness Condition]) and
  `arguments/wager-needs-a-live-option.argdown` stay as they are; no new
  reconstruction file for the wager itself.
- The map edge <Pascal's Wager> <- <Wager needs a live option> is annotated
  and grounded in the annotation pair A-pascal-wager / A-pascal-criticism;
  no CUE or spec change. Review findings may re-examine the undercut-vs-
  contrary typing, but any change goes through review, not this RFC.

# Decision

Accepted (governance-steward, 2026-11-28). The decision was already in force
and triaged by the project-manager (plan, MJ3); with
`approve_breaking_changes: false` the RFC is recorded as accepted. It is
documenting, not changing, the analysis.
