# CR-043: Implement CR-041 §3.1 — Corpus Timing Integrity and Deterministic Corpus Validation

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 2026-11-28 |
| Owner | Emmanuel A. Otchere |
| Layer | Substrate, Tooling, Demonstration |
| Depends on | CR-041 (the owner's acceptance proposal), AO-WE-001 findings |
| Implements | CR-041 §3.1 (case-corpus semantics and integrity), partially |

## 1. Problem statement

AO-WE-001's mechanical findings on the fault-management/RAN reference corpus: 36/40 (here 45-case) cases contained an event later than `ended_at`; 35/40 an event earlier than `started_at`; 36/40 non-monotonic step timestamps; 40/40 a declared `outcome.cycle_time` inconsistent with the start/end interval. The root cause was in the corpus generator: `started_at`, step timestamps and `ended_at` were computed from three independent bases, and `cycle_time` was an arbitrary per-profile constant.

## 2. Objective

Repair the generator's timeline so the four CR-041 §3.1 invariants hold by construction, add deterministic corpus validation to the toolkit so violations fail with actionable diagnostics before compilation, and re-derive every dependent artefact.

## 3. Scope

- `aop-examples`: the generator now derives `started_at`, every step timestamp and `ended_at` from one minutes-from-midnight timeline; `cycle_time = ended_at - started_at` exactly; step offsets are declared relative and monotonic per profile. The corpus, cohorts, mixed-origin corpus and both compiled AOPs re-derived.
- `aop-toolkit` v0.3.1: `validate-corpus` (CV-1 boundaries, CV-2 monotonic order, CV-3 cycle_time derivation, CV-4 start<=end) wired into the CLI with actionable diagnostics naming case, step and invariant. Minute- and second-precision timestamps both accepted.
- The held-out evaluation re-run on the repaired corpus: agreement 1.0, zero authority violations, claim class generalisation — unchanged, as the repair touched timing metadata, not decisions.

## 4. Acceptance criteria

- The four AO-WE-001 findings verify as repaired: 0 early, 0 late, 0 non-monotonic, 0 cycle_time mismatches across all 45 cases.
- `validate-corpus` passes the repaired corpus and rejects a deliberately corrupted corpus with CV-1, CV-2 and CV-3 diagnostics.
- The reproduction gate and both lint gates pass on the re-derived artefacts.
- The corpus provenance records the repair: the corpus digest changed and the change reason is in the generator header.

## 5. Cascade audit

| # | Outcome |
|---|---|
| A1 | IN SCOPE: this CR (implementing the owner's CR-041 §3.1) |
| A3, A4 | IN SCOPE, no change: no phase gate or ladder change |
| A5 to A10 | IN SCOPE, no change |
| B1 to B8 | IN SCOPE, no change: the spec's procedure-structure clauses proved adequate to express the corrected semantics (ordering is procedural and coincides with event order in the reference corpus, declared in the generator); no clause text changes |
| C1 to D5 | IN SCOPE: D1/D2 consumed (the corpus follows the case schema unchanged); D3 (stitching semantics) declared: procedural order is the event order in this corpus; no clause changes |
| E1 to E6 | IN SCOPE: the toolkit gains the corpus validator (a new E-tier tool); the compiler consumes the repaired corpus |
| F, G | N/A or no change |
| H1 | IN SCOPE, no change: fixtures unchanged |
| I1 to I4 | IN SCOPE: metrics re-derived from the repaired corpus; the published baseline values are unchanged by construction (timing metadata only) |
| J, K | IN SCOPE: the walkthrough's corpus description and the reproduction path re-run green |
| L1, L4, L7, L8 | IN SCOPE: met |

## 6. What this CR is not

It is not the whole of CR-041: §3.2 (SOP/manifest authority reconciliation: dispatch authority, on-call escalation as a governed handoff rather than an agent action) and §3.3 (permitted actions without skill declarations) are the remaining stages, tracked against the owner's acceptance proposal. It does not assert production fidelity: the corpus remains synthetic.

## 7. Implementation

Implemented in aop-examples (generator + re-derived artefacts) and aop-toolkit v0.3.1 (validate-corpus). All gates recorded in the cross-check stage.
