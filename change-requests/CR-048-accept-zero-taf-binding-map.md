# CR-048: Accept the Zero-TAF Trust-Binding Map and Record the Profile Correspondence

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Governance |
| Depends on | CR-038 (merged), CR-042 (the integrity-controls context this acceptance operates under) |

## 1. Problem statement

CR-038 recognised Zero-TAF as the trust framework whose runtime realisation AOP profiles and recorded the direction of authority in the repository map §5 — but the estate has no record of which clause-level correspondences it actually accepts. The Zero-TAF programme has now published the binding map ADR-ZTAF-0006 deferred to its Wave 6: [ztaf-bindings/mappings/aop.md](https://github.com/Zero-TAF/ztaf-bindings/blob/main/mappings/aop.md) (20 assertion rows against AOP's SEC clauses, glossary concepts, ADR-0006, and the SK contract, with a proposed/investigating/established status lifecycle). Absent an AOP-side acceptance record, the map's `established` rows are only Zero-TAF-side claims, and the FND-002 evidence discipline cannot distinguish them from unverified assertions.

## 2. Objective

The AOP estate records, with the FND-002 evidence discipline, its acceptance of the binding map: the rows verifiable from both sides' published text are accepted (`established`), and the interpretive rows are explicitly acknowledged as future work (`proposed`) — nothing silent, nothing unverified converted into approval.

## 3. Scope

`aop-governance` only: this CR; the register row; one sentence appended to the repository map §5 "Trust framework" bullet linking the binding map. No specification, architecture, glossary, or clause text changes anywhere in the estate.

## 4. Acceptance criteria

- The register row records this acceptance and the FND-002 discipline it follows.
- The repository map §5 bullet links the binding map and names this CR.
- Accepted rows limited to the fifteen whose correspondence is verifiable from published text (A1–A8, A10, A12–A18 of the map): SEC-1↔ZT-SEC-1, SEC-2↔ZT-SEC-2, SEC-3↔ZT-SEC-3, SEC-5↔ZT-SEC-5, SEC-8↔ZT-SEC-8, SEC-9↔ZT-SEC-9, SEC-17↔ZT-SEC-10, SEC-11↔ZT-SEC-15, ADR-0006 axes↔ZT-NM-AUT-2/3, and the glossary-concept mappings (AOP-024/030/031/032/033/034, SK-3).
- The four `proposed` rows (A9 task-identity scope, A11 rung-to-grade mapping, A19 conformance-check alignment, A20 evidence-strength axis grounding) are named as future work, several of which intersect CR-041/CR-044's authority-reconciliation and governed-skill-bindings line.
- No AOP clause text is altered by this CR.

## 5. Cascade audit

| # | Outcome |
|---|---|
| A1 | IN SCOPE: this CR |
| A4 | IN SCOPE: §5 bullet gains the binding-map link; the ladder is unchanged |
| A2, A3, A5 to A10 | IN SCOPE, no change |
| B1 to C7, D1 to L4 | IN SCOPE, no change: no clause, schema, boundary, or threat-model change |
| L1 | IN SCOPE: met — the acceptance is recorded before any dependent artefact moves |

## 6. What this CR is not

- Not clause adoption: accepting a correspondence does not import Zero-TAF text into AOP clauses; each estate remains authoritative in its own layer (CR-038's one-way direction, unchanged).
- Not a conformance change: no AOP document profile or harness behaviour changes.
- Not the resolution of the `proposed` rows: A9/A11/A19/A20 require AOP-side work (and intersect the CR-041/CR-044 authority-reconciliation line); they stay open.
- Not a licence or estate change: recorded separately by CR-046/ADR-0013.

## 7. Implementation

Landed in `aop-governance`: the register row and the §5 bullet extension land with this CR.
