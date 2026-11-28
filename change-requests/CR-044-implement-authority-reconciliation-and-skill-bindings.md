# CR-044: Implement CR-041 §3.2 and §3.3 — Authority Reconciliation and Governed Skill Bindings

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Demonstration, Specification, Tooling |
| Depends on | CR-043 (merged), CR-041 (the owner's acceptance proposal) |
| Implements | CR-041 §3.2 and §3.3, completing the acceptance proposal |

## 1. Problem statement

AO-WE-001 and the shadow comparator exposed two authority-model defects in the 5G exemplar: (a) the SOP, the governance manifest and the runtime expressed three overlapping escalation paths with different classes (severity escalation, on-call engagement, the persistence prohibition) without stating that escalation to a human is a governed handoff rather than an agent-executable action; (b) `resolve-fault` and `reconcile-inventory` were permitted actions with no governed skill declarations, so no conformant AOP could invoke them.

## 2. Objective

Express one unambiguous decision-rights model across the SOP, the manifest and the runtime, and give every permitted action a governed skill binding.

## 3. Scope

- `aop-examples`: SOP v8 (escalation restated as a governed handoff; on-call engagement explicitly out of the agent's scope); the reconciled manifest (one authority map: dispatch always approval-required; restart autonomous in bounds; handoff filing autonomous, approval-required at high severity and high persistence; on-call engagement prohibited via the exception edge); nine skill declarations with `actions` bindings including the two new SK-RESOLVE-FAULT and SK-RECONCILE-INVENTORY; the corpus regenerated with the renamed `handoff-anomaly` step; the compiled AOPs re-derived; the held-out evaluation re-run.
- `aop-spec` v0.6.1: the schema's skill entries gain the `actions` binding; the validator gains CC-35 (every permitted action bound to a declared skill; no skill binds an unpermitted action) and the must-fail fixture permitted-action-unbound.
- `aop-toolkit` v0.3.1: the fault-management manifest gains the bindings and the two new skills.

## 4. Acceptance criteria

- One authority model across SOP v8, the manifest and the runtime: escalation is a governed handoff (the agent prepares and files; the human decides); on-call engagement is prohibited for the agent; dispatch always requires approval.
- CC-35 passes on all compiled artefacts; the must-fail fixture permitted-action-unbound rejects.
- The held-out shadow run: agreement 1.0, zero authority violations, two conservative deviations (the governed handoff filings route to the approver where the human acted directly), claim class generalisation.
- The reproduction gate, the Pi adapter self-test and the spec gate all pass.
- L1 clean.

## 5. Cascade audit

| # | Outcome |
|---|---|
| A1 | IN SCOPE: this CR |
| A5, A6 | IN SCOPE, no change: the hierarchy and glossary are unchanged |
| B1 | IN SCOPE: the schema's skill entries gain the `actions` binding (additive); the validator gains CC-35; no existing clause text changes |
| B6 | IN SCOPE: the skill contract annex unchanged; SK-12 lineage fields present in the new declarations |
| C2 | IN SCOPE, no change: the trust boundary is unchanged; the governed handoff is expressed through the existing escalation routes |
| D, E | IN SCOPE, no change / E6 no change: the corpus and the compiler outputs are re-derived |
| F1 | IN SCOPE, no change: the runtime loop is unchanged |
| H1, H3 | IN SCOPE: the new must-fail fixture fails; the existing set still rejects |
| I4 | IN SCOPE: the held-out result re-run and honestly reported |
| K1 | IN SCOPE: the exemplar artefacts re-derived |
| L1, L4 | IN SCOPE: met |

## 6. What this CR is not

It is not an authority widening: every binding narrows or clarifies. It is not the CR-041 completion of the live cohort (the pilot remains). The two conservative deviations are disclosed: the governed handoff filings route to the approver where the human acted directly, which is the fail-safe direction.

## 7. Implementation

Implemented in aop-examples (SOP v8, skills, manifests, corpus, compiled AOPs), aop-spec v0.6.1 (schema, validator, fixture) and aop-toolkit (manifest). All gates recorded in the cross-check stage.
