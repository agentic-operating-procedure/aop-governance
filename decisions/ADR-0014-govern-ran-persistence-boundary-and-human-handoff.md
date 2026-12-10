# ADR-0014: Govern the 5G RAN Persistence Boundary and Human Handoff

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-10 |
| Decision owner | AOP programme owner |
| Related CR | CR-049 |
| Related decisions | ADR-0006 |
| Evidence context | CR-044; aop-examples SOP RB-RAN-014@v8, manifest and compiled AP-RAN-014@v0.2.0 |

## Context

The RAN anomaly-management SOP distinguishes three things at the 45-minute persistence boundary: dispatch of external resources, direct engagement of on-call staff, and filing a governed handoff request. The SOP prohibits the first two and says the handoff request is always available to the agent. The manifest instead assigns approval-required to both dispatch and handoff when persistence is at least 45 minutes. The compiled AOP therefore carries a conflict between the source SOP claim and the manifest assignment.

The receiving role is also inconsistent across the source descriptions. The SOP's exception edge names ran-operations-engineer; the manifest's unknown-authority escalation route names on-call-ran-engineer. A role that receives a governed handoff must not be conflated with a direct agent-to-person page.

ADR-0006 requires authority to be assigned per decision point, based on risk, reversibility, blast radius, data sensitivity, regulatory exposure and confidence in the evidence. A coordination handoff is not itself the human operational decision.

## Decision

**Accepted: P1 + R1.**

At or beyond 45 minutes, the agent may autonomously prepare and file the governed `handoff-anomaly` request, with the required evidence bundle. The agent must not dispatch field resources or directly engage on-call staff. The receiving human owns the decision on subsequent action. The canonical receiving role is `ran-operations-engineer`; duty-roster or on-call-person resolution is performed by the organisation's controlled routing mechanism, not by the agent.

If the recipient cannot be resolved, the handoff cannot be acknowledged, or the required evidence is incomplete, the agent must not substitute another recipient, dispatch resources or contact an on-call person. It records the unresolved handoff state and stops at the governed boundary for human intervention.

This decision authorises the downstream source reconciliation specified by CR-049. It does not itself establish that the reconciled AOP is released, effective, deployed or approved for live operational use.

## Rationale

P1 preserves the SOP's stated separation between a reversible, ticket-based handoff and the consequential dispatch decision. Treating the handoff as approval-required would make the agent seek approval to submit the very request by which it reaches the human decision-maker, unless the process introduces a separate external approval mechanism. P3 would require an independently operated exception route that is not presently specified in the source artefacts.

R1 uses the role explicitly named by the SOP exception edge and by the approval handoff. It also avoids treating on-call as an agent action or as a stable role identity. If the operational owner determines that a rota-specific role is required, that should be represented as a controlled routing resolution while preserving one canonical accountable role.

The decision follows least authority: the agent may request human attention but does not acquire the human's decision right or the authority to perform the downstream operation.

## Consequences

- The SOP, manifest and compiled AOP must agree that persistence at or beyond 45 minutes blocks agent dispatch and permits the governed handoff request.
- The exception edge and escalation route must identify `ran-operations-engineer` as the canonical receiving role.
- Direct agent engagement of on-call staff remains prohibited.
- Missing recipient resolution or acknowledgement is a fail-closed condition; it cannot widen agent authority.
- The example's compiler provenance and evaluation evidence must be regenerated against the accepted policy and pinned source versions.
- No release or operational-effectiveness claim follows from this decision alone.
- Downstream implementation is subject to separate review and acceptance in `aop-examples`.

## Cross-references

- CR-049: decision options, criteria, recommendation and acceptance conditions.
- ADR-0006: authority as a decision-rights ladder.
- CR-044: prior authority reconciliation and governed skill bindings.
- `aop-examples`: downstream source SOP, manifest, compiled AOP and evaluation evidence.

## Ratification

Programme-owner decision: **Accepted: P1 + R1**  
Selected persistence option: **P1 — Autonomous governed handoff; dispatch prohibited**  
Selected receiving-role option: **R1 — `ran-operations-engineer`**  
Approval evidence / review reference: **Explicit programme-owner ratification in the AOP project work session, 2026-12-10**  
Ratified date: **2026-12-10**
