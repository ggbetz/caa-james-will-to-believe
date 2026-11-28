---
title: Dynamic Project Plan
owner: project-manager
---

# How To Use This Plan

This plan defines current and near-term work. It grows iteratively — start with a few tasks, add more as work unfolds.

**Status markers**: `[ ]` planned, `[~]` delegated / in progress, `[x]` completed

**Task format**: One task per line, short verb phrase. Optional tags in parentheses:
- `agent:` project-manager | research-assistant | annotator | mapper | reconstructor | governance-steward | review-lead
- `milestone:` M0–M7, R<n>

**As you work**: Mark progress, adapt dynamically, delete obsolete tasks (keep `[x]` tasks in place until their milestone is reached), reopen completed ones when later work warrants it, add new tasks or milestones, make generic tasks concrete with specific targets (file names, section IDs, page ranges).

# Current Project Phase

*Label:* complete (stable)

*Legend:* nascent (initialization) → growing (building toward first viable prototype) → mature (iterating with fallback) → complete (stable)

# Project Milestones

Milestones count as reached only when the named validators are green (definition of done — attach validator output when marking complete).

**Adapting milestones.** Revise milestones freely — reword, split, merge, add, re-sequence, redefine what counts as reaching one. They're your tool for tracking progress toward the spec. Just two limits: never edit `work/spec.md` (if it needs to change, propose an RFC via the governance-steward — `invariants.md §4`); and keep milestones honest — reaching one must mean real progress on actual spec requirements, so that finishing them all means the spec is met. Milestones measure coverage, not freeze points: reaching M3 or M4 may reopen the synopsis, annotations or map, and such revision tasks belong in the plan like any other.

**Restructuring milestones.** An accepted major revision opens one: `R<n> <what changes>`, with the current `just all-stats` and the numbers you expect to drop. While it is open, validate checks may be red; lint stays green. It closes when `just all-validate` is green again and the review-lead confirms the finding is resolved; a consolidation pass follows.

- [x] **M0** Project initialized (corpus normalization checked, working files in place) — `just corpus-lint` green; project charter `work/rfcs/0000-project-charter.md` consulted if present (its absence means the shipped spec defaults are in effect)
- [x] **M1** Corpus surveyed, key issues identified (coarse synopsis)
- [x] **M2** First aligned slice (annotations + argument map) — `just annotation-lint`, `just annotation-validate`, `just map-lint`, `just map-validate`, `just alignment-validate` green
- [x] **M3** First end-to-end slice (2 reconstructions, grounded, no formalization) — M2 validators plus `just reconstruction-lint`, `just reconstruction-validate` green
- [x] **M4** Formalization of key arguments — `leaving-open-is-a-passional-decision` and `right-to-believe-on-live-options` formalized in SMTLIB (validity + non-redundancy green); `just formalization-lint`, `just formalization-validate` green (0/0, 22 files)
- [x] **M5** Baseline CAA coverage for entire corpus — `just all-validate` green (0 errors, 0 warnings; 13 checks passed); emptySections 0, coverage 0.773
- [x] **M6** Consolidated CAA with baseline quality — `just all-validate` green (13 checks 0/0); review-lead re-review (2026-11-28): 32 judgment questions re-affirmed, M6 gate flaws cleared (Comment bulk 450 lines/~7% comments, Accumulation cleared, Near-duplicates cleared), MJ1–MJ3 verified resolved — **M6 MET**
- [x] **M7** CAA fully meeting the RRS in spec.md — as M6, against the full RRS; **M7 MET** (review-lead 2026-11-28: all RRS areas met, all 20 screen flags adjudicated, no major revisions, no M6 regression)

**Project status: complete.** All milestones M0–M7 reached. Shipped CAA: 1 annotated essay (12 sections, 43 spans, coverage 0.787), 1 argument map (26 args / 40 claims / 23 reconstructed; main component connected, 5 documented positioning nodes), 22 reconstructions (2 formalized in SMTLIB), 4 accepted RFCs.

---

# Current Sprint

**Decision (M3, minor revision):** (1) `[Will Cannot Directly Create Belief] -> [Right to believe]` attack ungroundable (claims compatible); re-modelled via bridge claim `[Opinions modifiable at will]` (l.29, objectors' assumption); A-impotence-of-will re-pointed to attack it. (2) `[Option taxonomy] <+ [Liveness is relational]` deleted (forced/momentous are independent stipulations, l.15). All edges now grounded.

- [x] Fix ungrounded map edges; bridge claim wired (annotation span + declared `->` + map edge); all validators green (agent: annotator, reconstructor, mapper; milestone: M3)
- [x] **M3 reached** — annotation/map/reconstruction/alignment validators all green; 2 reconstructions grounded

**Decision (slice 2):** Next target slice = §III–§IV (ll.43–55): psychology refutation (pure intellect does not settle creeds) and the thesis statement itself. Connects the §I–II groundwork to the central thesis; smallest dialectically self-contained next step.

- [x] Annotate slice §III–§IV (ll.43–55): fill in S-psychology-refutation and S-thesis sections with claims/arguments — A-pure-intellect-refutation (merged ll.45–51, child C-non-intellectual-influence), C-james-thesis (l.55); annotation-lint/validate green (agent: annotator; milestone: M5)
- [x] Map §III–§IV nodes and edges in map.argdown, incl. connecting to the thesis claim — 3 claims + 2 arguments, edge reconciliation pass done, all grounded; alignment green (agent: mapper; milestone: M5)
- [x] Reconstruct the §III refutation argument (refutes the objectors' pure-intellectualism assumption) in work/reconstructions/arguments/ — refutation-of-pure-intellectualism + leaving-open-is-a-passional-decision; lint/validate green (agent: reconstructor; milestone: M5)

**Decision (slice 3):** §V–§VIII (ll.57–91): two faiths in truth, no objective certitude, two laws, scope restriction. Completes the groundwork before the positive defence.

- [x] Annotate slice §V–§VIII (ll.57–91) — 16 spans; §VIII retarget: C-forced-options-probable supports new claim C-forced-undecidable-options-exist (probable does not entail thesis); annotation green (agent: annotator; milestone: M5)
- [x] Map §V–§VIII nodes/edges + align pass — renames to annotation vocabulary, near-duplicates deleted, held-out edges commented; map green (agent: mapper; milestone: M5)
- [x] Reconstruct §V–VIII arguments — cliffords-error-avoidance-is-passional, empiricist-theory-of-knowledge, evenness-of-evidence-improbable; 8 files validate green (agent: reconstructor; milestone: M5)

**Decision (slice 4):** §IX–§X (ll.93–117), the positive defence. Completed — see task lines.

- [x] Annotate slice §IX–§X (ll.93–117) — 13 spans (incl. C-right-to-believe-restated reusing [Right to believe], C-faith-based-on-desire-lawful reusing [James's Thesis]); annotation green (agent: annotator; milestone: M5)
- [x] Map §IX–§X nodes and edges + align pass — 13 nodes, all annotated relations mirrored; map green (agent: mapper; milestone: M5)
- [x] Reconstruct §X application argument + probabilistic bridge — right-to-believe-on-live-options (concludes [Right to believe]; declared deontic-conflict `-> [Clifford's Evidentialism]`), existence-of-forced-options-from-improbability; 10 files validate green (agent: reconstructor; milestone: M5)
- [x] Resolve the 3 held-out alignment warnings — (1) Clifford→right-to-believe: grounded via declared deontic conflict; (2) empiricist-theory→thesis re-pointed to new claim C-passional-origin-ok [Passional origin does not disqualify belief] (l.73); (3) forced-options-probable→undecidable-exist re-carved: C-forced-options-probable regex moved to improbability sentence, new A-boarding-house-evenness argument span; C-forced-undecidable-options-exist deleted (reconstruction-crafted wording, no corpus span); alignment-validate 0 errors / 0 warnings (agent: annotator, reconstructor, mapper; milestone: M5)

# Backlog

<!-- Longer-term ideas and milestone-related work -->

- [x] Formalize key arguments per spec (formalize: selected; scale and exactness requirements), incl. inline relation targets where useful — done at M4 (thesis + application arguments formalized, shared vocabulary); M7 review confirmed set meets RRS; deontic-conflict target [Clifford's Evidentialism] documented candidate follow-up under RFC 0004 (agent: reconstructor; milestone: M4)
- [x] Reconstruct remaining §IX–X arguments + 5 §I–VII bonus arguments — 12 new files (22 total validate green); relations-unchecked 27 → 2 (legitimately held out: <Wager needs a live option>→<Pascal's Wager> undercut; <Objective certitude rejected>→<Absolutist conviction> compatibles); skipped <Pascal's Wager>, <Absolutist conviction> (edge-semantics decisions first) (agent: reconstructor; milestone: M5)
- [x] Mapper consolidation pass — added [Faith based on desire is lawful] claim node (chain <Self-verifying personal faith> +> it +> [James's Thesis]); deleted stray <Pascal Wager Liveness Argument> + <Social cooperation rests on precursive trust> (merged gist); held-out edges documented; map 25 args / 26 claim defs / 21 reconstructed; all green (agent: mapper; milestone: M5)
- [x] Add map node <Belief is measured by action> (annotation_ids A-belief-measured-by-action) + support edge to <Waiting for evidence is fantastical>; annotator added matching label; alignment green (agent: mapper, annotator; milestone: M5)
- [x] M6 baseline review (review-lead) — all-validate green reconfirmed; all-screen 0 errors/22 warnings (5 flags kept, all minor); 32 judgment questions answered at baseline quality; verdict: M6 blocked by Comment bulk (432/1130 map lines), mild Accumulation (3 terminal restatement nodes), mild Near-duplicates ([Absolutist conviction] vs absolutist half of [Empiricist vs. absolutist faith in truth])
- [x] M6 review findings triaged (PM decisions): ACCEPT MJ1 connectivity via option (a) grounded edges (no restructuring milestone — additive, no stats drop); ACCEPT MJ2 Clifford's own argument (l.41) as span+node+reconstruction; ACCEPT MJ3 → governance-steward (4 short RFCs: §VI role, Pascal function, forced-reading resolution, is/ought + deontic-bridge policy). Minor fixes 1–7 scheduled below.
- [x] Annotator: split label conflations (C-faith-based-on-desire-lawful → [Faith based on desire is lawful]; C-right-to-believe-restated → [Right to believe in abstracto]); added A-clifford-duty-to-mankind span ([Duty to mankind forbids credulity], l.41, 747 chars); widened C-opinions-modifiable-at-will; coverage 0.787; annotation green (agent: annotator; milestone: M6)
- [x] Reconstructor: tightened bridges/wording per review (leap-in-the-dark symmetric-permission bridge; two-separable-laws cites l.79; cliffords-error-avoidance (5) strengthened + provenance; right-to-believe (5) formula/English aligned; self-verifying (2) split; scepticism (7) explicit instantiation); 6 files green (agent: reconstructor; milestone: M6)
- [x] Governance: 4 RFCs drafted and accepted — 0001 §V–VI positioning, 0002 Pascal unreconstructed, 0003 forced-reading resolution, 0004 is/ought + deontic-bridge policy; spec-lint/validate green (agent: governance-steward; milestone: M6)
- [x] Mapper: seam fixes (annotation_ids moved to [Faith based on desire is lawful], new claim [Right to believe in abstracto] + re-pointed 3 edges, new argument node <Duty to mankind forbids credulity> +> [Clifford's Evidentialism]); consolidation (one map-head block for held-out/open items, dropped 3 terminal restatement nodes, [Absolutism is our instinctive default] claim); island connections ([Option taxonomy] <+ <Right to believe on live options>, [Live vs. dead hypothesis] +> <Liveness as willingness to act>); comment bulk reduced (map-head consolidation) (agent: mapper; milestone: M6)
- [x] Reconstructor: re-targeted 3 declared relations to [Right to believe in abstracto]; reconstructed <Duty to mankind forbids credulity> (concludes [Clifford's Evidentialism] — CAA now symmetric, MJ2 done) and <Absolutist conviction> (concludes [Absolutism is our instinctive default]; declared `-> [We know when we know]` from objective-certitude-rejected grounds the §VI attack); 24 files green (agent: reconstructor; milestone: M6)
- [x] Mapper finishing pass — added claim [We know when we know] (+> <Absolutist conviction>, attack from <Objective certitude rejected> re-pointed and grounded), [Live vs. dead hypothesis] +> <Liveness as willingness to act> edge; head block cleaned; alignment 0/0 (agent: mapper; milestone: M6)
- [x] Synopsis refreshed — open questions → resolved entries pointing at RFCs 0001–0003 and A-belief-measured-by-action; outline drift fixed (Clifford argument, §VI positioning); synopsis-lint green (agent: annotator; milestone: M6)
- [x] Optional follow-ups (deferred): annotator claim item for [We know when we know] (l.63); reconstructor reconstruct <Belief is measured by action> to ground the footnote-4 edge; objective-certitude-rejected header note refresh (agent: annotator, reconstructor; milestone: M7)
- [x] Re-review by review-lead: confirm M6 flaw conditions cleared — M6 MET; 2 trivial minors routed; M7 gaps listed (agent: review-lead; milestone: M6)

**Decision (M6 close):** Review-lead confirmed M6 met (all 13 validators green; Comment bulk/Accumulation/Near-duplicates cleared; MJ1–MJ3 verified; no new major revisions). Remaining M7 gaps: (1) ground or re-affirm 2 relations-unchecked edges (map:172 Wager undercut, map:437 footnote-4 gist) + OPEN edge [Pure intellect settles opinions] -> [Clifford's Evidentialism]; (2) confirm formalize: selected set (candidate: deontic vocabulary); (3) re-affirm the 5 isolated positioning nodes (RFC 0001); (4) coverage 0.787 re-check; (5) trivial minors: stale map comment (map:141), self-verifying edge-comment wording.

# Current Sprint (M7)

<!-- Longer-term: close the M7 gap list. -->

- [x] Mapper: fix stale comment on <Duty to mankind forbids credulity> edge (map.argdown ~l.141: argument now reconstructed, edge grounded); re-affirm or connect the 5 isolated positioning nodes per RFC 0001 with a final note — comment fixed; head-block §VIII note extended to cover all 5 isolated nodes; no grounded edge available for any of the 5 (grep-verified); all green (agent: mapper; milestone: M7)
- [x] Reconstructor: fix edge-comment wording in self-verifying-personal-faith; re-affirm held-out edges or reconstruct; resolve OPEN edge — all 3 held-outs re-affirmed (Pascal: genuinely undercut per RFC 0002, compatible claims; footnote-4 gist: span-level support, entailment to waiting-premises fails honestly; sceptical balance: no edge hangs on it); OPEN edge [Pure intellect settles opinions] -> [Clifford's Evidentialism] left documented-hypothesised (orthogonal: descriptive vs normative); objective-certitude-rejected header refreshed; all green (agent: reconstructor; milestone: M7)
- [x] Formalization set review under formalize: selected — set (thesis argument + application argument) meets the RRS: both load-bearing points formalized with shared vocabulary and identical thesis formula; deontic-conflict target left unformalized (documented candidate follow-up, its own pass; RFC 0004 in force); §III refutation is enumerative induction, poor formalization target, its conclusion already formalized as thesis premise (agent: reconstructor; milestone: M7)
- [x] Coverage re-check: 0.787 vs spec's auxiliary-topic allowance — all 12 sections spanned (emptySections 0); unannotated 21% = connective prose, §I illustrative examples, preface, bibliographical footnotes 1–3/5; spec permits omitting auxiliary material (agent: project-manager; milestone: M7)
- [x] M7 final review by review-lead: full RRS assessment, all judgment questions against final state — **M7 MET**: all RRS areas met (goals 1–3, scope/scale/exactness/accuracy/alignment, RFCs, formalize: selected, screening); 32 judgment questions affirmed; all 20 screen flags adjudicated, none kept; no M6 regression; minors m1 (stale plan task) + m2 (milestone phrasing in headers) fixed; m3 (derived reverse attack, no action) (agent: review-lead; milestone: M7)
- [x] Housekeeping m2: milestone/session phrasing trimmed from 6 reconstruction headers (rationale kept); grep for 'M6|M7' → 0 matches; lint/validate green (agent: reconstructor; milestone: M7)

---

**Example of making tasks concrete**: 
- Generic: "Choose first target slice for detailed analysis"
- Concrete: "Choose ch. 2 §2.3–2.5 as first target slice and record in work/synopsis.md"
