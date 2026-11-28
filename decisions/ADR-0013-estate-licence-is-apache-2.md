# ADR-0013: The Estate Licence Is Apache-2.0

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Supersedes | none |
| Superseded by | none |

## Context

The estate launched with per-repository MIT licences, recorded in CR-002, CR-003 and CR-004. MIT is permissive but carries no explicit patent grant and no contribution terms beyond the copyright notice. That matters for an estate that publishes normative schemas, conformance fixtures and executable reference implementations that third parties are invited to build on and contribute to. The sibling programme, Agentic-Operation, is unifying its repositories on Apache-2.0 through CR-AO-ORG-002, which would otherwise leave two licence regimes across the two organisations.

## Decision

Every repository in the estate is licensed under Apache-2.0: the fourteen-repository core estate and the publication surface, `agentic-operating-procedure.github.io`. Each repository's `LICENSE` file carries the canonical Apache-2.0 text with the existing copyright holder retained. Historical governance records that describe the earlier MIT licences stay as written: they are records of what was true at their time.

## Rationale

Apache-2.0 keeps the permissive character of MIT and adds an explicit patent grant, contribution terms and a notice format that suit a standards estate with executable reference implementations. Unifying both programmes on one licence removes the per-repository licence matrix from the reader's path: one licence, stated identically in every README, detectable by tooling, and consistent across the organisation boundary.

## Consequences

- Every repository records the switch in its `LICENSE`, its README licence statement and its changelog, through CR-046.
- Downstream consumers relying on MIT terms move to Apache-2.0 terms. No repository content changes beyond licence and attribution text.
- The historical records CR-002, CR-003 and CR-004 remain as written; they are not rewritten to match the new licence.
- New repositories in the estate are created with Apache-2.0 by default.

## Cross-references

- CR-046: the change request that implements this decision across the estate.
- CR-002, CR-003, CR-004: the historical records of the original MIT licences.
- Agentic-Operation CR-AO-ORG-002: the sibling organisation's licence unification.
