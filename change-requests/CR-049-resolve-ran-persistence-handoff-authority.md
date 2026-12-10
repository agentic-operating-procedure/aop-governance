# CR-049: Resolve the 5G RAN Persistence Boundary and Human Handoff Authority

| Field | Value |
|---|---|
| Status | Decision accepted; downstream implementation pending |
| Date | 2026-12-10 |
| Owner | Emmanuel A. Otchere |
| Layer | Governance, Model |
| Depends on | CR-041, CR-044; ADR-0006 |
| Decision record | Accepted ADR-0014 |

## 1. Problem statement

The 5G RAN anomaly-management exemplar has a material policy ambiguity at the 45-minute persistence boundary and an inconsistent human-recipient designation. The source SOP (RB-RAN-014@v8) states that, at or beyond 45 minutes, the agent must not dispatch or engage the on-call engineer and that the case follows a persistence exception edge. It separately states that filing `handoff-anomaly` is always available to the agent as a governed handoff request.

The manifest assigns approval-required to both `dispatch-field-crew` and `handoff-anomaly` when persistence is at least 45 minutes. This does not match the SOP's distinction between a prohibited dispatch, an agent-prepared handoff, and the human decision that follows. The compiled AOP inherits the manifest assignment and records the source claim as prohibited, leaving a policy conflict in its provenance.

The receiving role is also not consistently identified. The SOP exception text names `ran-operations-engineer`, while other source wording and the manifest's unknown-authority escalation route use on-call RAN engineer variants. The distinction matters: a role receiving a governed handoff is not the same thing as an agent directly paging an on-call person.

These are governance decisions, not compiler or documentation defects that can safely be resolved by choosing whichever value currently appears in the manifest.

## 2. Objective

Ratify one explicit, internally consistent policy for the persistence boundary that states:
- what the agent may and may not do at or beyond 45 minutes;
- whether preparing and filing the governed handoff is autonomous or approval-required;
- which human role receives the handoff and owns the subsequent decision;
- how unknown or unavailable recipients are handled fail-closed; and
- how the policy is represented consistently across the SOP, manifest, compiled AOP and evaluation evidence.

The decision must preserve the authority boundary in ADR-0006: a handoff request does not grant the agent the human decision right or authorize a prohibited operational action.

## 3. Scope

This CR is governance-first.

### 3.1 In scope

- Record the policy alternatives, evidence and decision criteria in this CR.
- Ratify the selected policy through ADR-0014, after programme-owner decision.
- Define the canonical receiving role and distinguish role identity from duty-roster or on-call routing.
- Specify the required downstream reconciliation in aop-examples: SOP, manifest, exception edge, compiled AOP, role/skill bindings and provenance.
- Specify that regenerated execution and evaluation evidence must bind to the reconciled source versions and must not be represented as effective or released unless the applicable lifecycle gates pass.

### 3.2 Decision alternatives

**Persistence disposition**

| Option | Agent behaviour at or beyond 45 minutes | Implication |
|---|---|---|
| P1 — Autonomous handoff; prohibited dispatch | The agent may prepare and file `handoff-anomaly`; it may not dispatch field resources or contact on-call staff. The receiving human decides what follows. | Preserves the SOP's explicit distinction between handoff and dispatch and the least-authority interpretation. |
| P2 — Approval-gated handoff and dispatch | The agent may prepare a handoff request, but filing it and any dispatch require prior human approval. | Retains the manifest's current approval class but changes the SOP's statement that handoff filing is always available. |
| P3 — Prohibited agent activity at the boundary | The agent performs no handoff or dispatch action; the case is surfaced through an independently operated exception mechanism. | Requires a separately specified and evidenced non-agent routing mechanism. |

**Receiving role**

| Option | Canonical recipient | Implication |
|---|---|---|
| R1 — RAN operations role | `ran-operations-engineer` | Uses the explicit role already named by the SOP exception and the approval handoff; duty-roster routing remains external to the AOP. |
| R2 — On-call RAN role | `on-call-ran-engineer` | Makes the on-call role the declared recipient and requires the SOP's prohibition on agent engagement to be carefully separated from an externally mediated handoff. |
| R3 — Separate escalation owner | A separately named operational role | Requires domain evidence and a documented responsibility boundary before adoption. |

### 3.3 Decision criteria

The decision owner assessed:
- consistency with the source SOP and the intent of CR-044;
- separation of agent action, governed coordination and human decision rights;
- minimum authority necessary under ADR-0006;
- explicit accountability for the receiving human role;
- operational continuity when the recipient cannot be resolved or does not acknowledge;
- enforceability and testability across source, manifest and runtime; and
- whether any option implies a new external action, credential or runtime capability.

### 3.4 Ratified decision

**P1 + R1 is accepted by the programme owner and recorded in ADR-0014.**

At or beyond 45 minutes, the agent may autonomously prepare and file the governed `handoff-anomaly` request with the required evidence bundle. Agent dispatch of field resources and direct engagement of on-call staff remain prohibited. The canonical receiving role is `ran-operations-engineer`; duty-roster or on-call-person resolution is performed by the organisation's controlled routing mechanism, not by the agent.

If the recipient cannot be resolved, the handoff cannot be acknowledged, or required evidence is incomplete, the agent records the unresolved handoff state and stops at the governed boundary. It must not substitute another recipient, dispatch resources or contact an on-call person.

Ratification authorises downstream reconciliation; it does not declare the current compiled AOP released or effective.

## 4. Acceptance criteria

1. **Governance decision: satisfied.** ADR-0014 records the accepted P1 + R1 decision, rationale and rejected alternatives.
2. The accepted decision explicitly distinguishes prohibited dispatch, the permitted handoff request, the human decision that follows and prohibited direct on-call engagement.
3. The receiving role is represented by one canonical role identifier. Any duty-roster or on-call resolution is defined as a separate routing concern.
4. Unknown, unavailable or unacknowledged recipient handling is fail-closed and does not silently authorize dispatch or direct contact.
5. Downstream implementation is separately reviewed in `aop-examples`; this CR does not itself change the SOP, manifest, compiled AOP, corpus, runtime or evaluation outputs.
6. The downstream compiled artefact has no unresolved policy conflict or recipient mismatch, and its provenance identifies the accepted ADR and source revisions.
7. Any regenerated metrics or evaluation claims are version- and cohort-bound; no prior counts are carried forward without reproduction.

## 5. Cascade audit

| Tier / concern | Outcome |
|---|---|
| Governance | IN SCOPE: CR-049 and ADR-0014 record the accepted decision and its authority. |
| Concept / specification / architecture | NO CHANGE: ADR-0006 remains the governing decision-rights model; no normative clause change is presumed. |
| Substrate / tooling / runtime | NO CHANGE in this CR: any demonstrated enforcement gap must be raised through the owning repository's change control. |
| Adoption exemplar | DEPENDENT: aop-examples reconciles its source artefacts against accepted ADR-0014. |
| Publication | NO CHANGE: the website remains downstream of reconciled source and reproduced evidence. |

## 6. What this CR is not

- It is not approval to dispatch field resources, page on-call staff or perform any live operational action.
- It is not a declaration that the current compiled AOP is released or effective.
- It does not silently ratify the manifest's former authority assignment.
- It does not implement changes in aop-examples, the website or any runtime repository.
- It does not authorize a new agent capability or credential.
- It does not validate previously reported execution or evaluation metrics.

## 7. Decision and implementation record

Programme-owner decision: **Accepted: P1 + R1**  
Selected persistence option: **P1 — Autonomous governed handoff; dispatch prohibited**  
Selected receiving-role option: **R1 — `ran-operations-engineer`**  
Approval evidence / review reference: **Explicit programme-owner ratification in the AOP project work session, 2026-12-10**  
Ratified date: **2026-12-10**  
Downstream implementation PR: **Pending**
