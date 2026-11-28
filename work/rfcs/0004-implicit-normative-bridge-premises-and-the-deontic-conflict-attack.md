---
title: "RFC 0004: Implicit normative bridge premises and the deontic-conflict attack"
status: accepted
owner: governance-steward
---

# Context

Review finding MJ3 (documented in `work/plan.md`) records that the project's
policy on is/ought bridges lives only in scattered reconstruction comments.
This RFC documents the policy in one place.

**The phenomenon.** Several mapped/reconstructed arguments are valid only with
an implicit *normative* bridge premise that the corpus states in compressed or
rhetorical form:

- "must ⇒ lawfully may" — <Leaving open is a passional decision>, premise (6)
  of `leaving-open-is-a-passional-decision.argdown` ("bridging 'must' to
  'lawfully may'").
- "lawfully may ⇒ right" — <Right to believe on live options>, bridging
  premise "a lawful permission of the passional nature confers a right"
  (`right-to-believe-on-live-options.argdown`).
- "peril-parity forbids vetoes" — <Waiting for evidence is fantastical>,
  normative bridge "we take our life in our hands, at our own peril — no one
  of us ought to issue vetoes to the other" (`waiting-for-evidence-is-
  fantastical.argdown`).
- "symmetric permission ⇒ right" — <Leap in the dark>, "each takes his leap
  at his own peril, acting as he thinks best — the permission is symmetric and
  excludes the vetoes of the faith-vetoer" (`leap-in-the-dark.argdown`).
- Least-sure bridging principles of the same bridge family, e.g. premise (5)
  of `cliffords-error-avoidance-is-passional.argdown` and premise (4) of
  `empiricist-theory-of-knowledge.argdown` ("least-sure bridging principle,
  made explicit from (2)").

**Decision (in force).**

1. *Bridges as implicit premises, not corpus paraphrase.* Such bridges are
   added as explicit, numbered **implicit** premises (metadata
   `{implicit_premises: [...]}`) carrying an in-file justification comment;
   they are candidates for the *least-sure* label where the bridge is the
   argument's weak point (e.g. the a-priori-verdict bridge (2) and the
   taxonomy bridge (6) of `existence-of-forced-options-from-improbability`).
   They are **not** forced into the wording of annotated spans, and no
   annotation is invented for them.
2. *Deontic-conflict attack.* The [Right to believe] ↔ [Clifford's
   Evidentialism] attack is grounded as a **deontic conflict**: a universal
   prohibition ("wrong always, everywhere, for everyone, to believe on
   insufficient evidence") and a specific permission ("a right to adopt a
   believing attitude" on live options) cannot both be law in force; the
   attack is declared on conclusion (8) of
   `right-to-believe-on-live-options.argdown` and propagated to the map edge
   (annotated C-clifford-evidentialism attacks C-right-to-believe). Parallel
   deontic-conflict attacks (<Self-verifying personal faith>,
   <Universe is a Thou>, <Scepticism is option of risk>,
   <Scientific ethos against voluntary belief>) follow the same pattern.

# Alternatives considered

- *Leave the is/ought gap open* (mark the inference invalid and report it).
  Rejected: the project's rationality standard requires deductively valid
  inferences after reconstruction; the gap is closed by a premise James can
  reasonably be taken to accept (his own normative vocabulary: "lawfully",
  "right", "at our own peril", "no vetoes").
- *Treat the bridges as textual quotations of James.* Rejected: the corpus
  never states "must ⇒ lawfully may" verbatim; quoting would misattribute
  wording to the text.
- *Model the Clifford attack as a contrary pair of propositions* (right vs.
  prohibition as contradictories). Rejected: prohibition and permission are
  contraries in force, not contradictories of one proposition; the deontic-
  conflict reading matches the corpus's own framing (veto vs. right).

# Method basis

- **Follows** `method/guidelines/argdown-core.md:83-86` (implicit-premise
  marking, checked by `just map-validate`); **follows**
  `method/guidelines/framework_of_reference/Section-IV_D_ACCURACY.md:68-77`:
  unexpressed premises must be ones the author could reasonably be taken to
  accept and clearly marked as unexpressed; silently adding powerful bridging
  premises without textual backing is warned against — hence the in-file
  justification comments and least-sure marking. **Follows**
  `method/guidelines/framework_of_reference/Section-III_STANDARD_OF_RATIONALITY.md:43,74`:
  whether to introduce implicit premises serves the project's standard of
  rationality (here: deductive validity). **Silent**: research-assistant asked
  "is there guidance on is/ought gaps or normative bridging premises
  specifically?"; no guideline found — the above general rules were applied.

# Implications

- Reconstruction files listed above stay as they are; future reconstructions
  follow this policy for any newly identified is/ought gap.
- No map, spec or CUE change; `just map-validate`'s implicit-premise check
  already covers requirement (1).

# Decision

Accepted (governance-steward, 2026-11-28). The policy was already in force in
the artifacts and triaged by the project-manager (plan, MJ3); with
`approve_breaking_changes: false` the RFC is recorded as accepted. It is
documenting, not changing, the analysis.
