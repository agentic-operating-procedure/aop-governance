# CR-046: Unify the Estate Licence on Apache-2.0

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Estate |
| Depends on | ADR-0013 (merged with this CR) |

## 1. Problem statement

The estate's repositories carry MIT licences while the sibling Agentic-Operation programme is unifying on Apache-2.0 (CR-AO-ORG-002). Two licence regimes across the two organisations create a per-repository licence matrix for every reader, and MIT lacks the explicit patent grant and contribution terms that a standards estate publishing executable reference implementations wants its artefacts to carry.

## 2. Objective

Every repository in the fourteen-repository core estate and the publication surface is licensed under Apache-2.0: LICENSE files carry the canonical text, README licence statements agree with the LICENSE files, each repository's changelog records the switch, and GitHub's licence detection reports Apache-2.0 for every repository in the organisation.

## 3. Scope

- All fourteen core repositories: the LICENSE file, the README licence statements, and a `[Unreleased]` changelog entry.
- `agentic-operating-procedure.github.io`: the Apache-2.0 LICENSE file added, a licence statement in its README, and a changelog entry.
- `docs/cr-register.md`: one new row for CR-046.
- Not in scope: any content file beyond licence and attribution text; the register rows for CR-043 and CR-044 and the register's CR-range heading (CR-042's reconciliation scope); the historical records CR-002, CR-003 and CR-004 (left as written).

## 4. Acceptance criteria

- GitHub licence detection reports Apache-2.0 for all fifteen repositories in the organisation.
- No LICENSE file in the estate contains MIT text; every README licence statement agrees with its repository's LICENSE file.
- The changelog verifier passes on every repository it runs in.
- No en-dash, em-dash or three-em character appears in any text this CR introduces.

## 5. Cascade audit

| # | Outcome |
|---|---|
| A1 | IN SCOPE: met; this CR and ADR-0013 record the change before any artefact moves |
| A2 | IN SCOPE: met; ADR-0013 is the decisions log entry |
| A3 | IN SCOPE, no change: no phase gate or dependency moves |
| A4 | IN SCOPE, no change: the repository set and the ladder are unchanged |
| A5 to A8 | IN SCOPE, no change: the concept, glossary, non-goals and positioning are untouched |
| A9 | IN SCOPE, no change: the profile README does not state a licence |
| A10 | IN SCOPE, no change: no repository is created, renamed or retired |
| B1 to B8 | IN SCOPE, no change: no normative clause, schema, identifier or conformance text changes |
| C1 to C7 | IN SCOPE, no change: no architecture boundary moves; no new attack surface (C7) |
| D1 to D5 | IN SCOPE, no change: no entity, schema or observation behaviour changes |
| E1 to E6 | IN SCOPE, no change: no tooling behaviour changes |
| F1 to F8 | IN SCOPE, no change: no runtime behaviour changes |
| G1 to G4 | IN SCOPE, no change: no publication rule changes; the catalogue is untouched |
| H1 to H4 | IN SCOPE, no change: no conformance profile changes |
| I1 to I4 | IN SCOPE, no change: no metric definition changes |
| J1 to J4 | IN SCOPE, no change: no adoption content changes |
| K1, K2 | IN SCOPE, no change: no walkthrough or reproduction path is affected |
| L1 | IN SCOPE: met; no en-dash, em-dash or three-em character in the introduced text |
| L2 | IN SCOPE: met; the licence is Apache-2.0 across the estate and no third-party quoted material is introduced |
| L3 | IN SCOPE: met; no credential, token or internal address is introduced |
| L4 | IN SCOPE: met; the new records reference existing artefacts only |
| L5 | IN SCOPE: met; ADR-0013 and CR-046 follow the naming conventions exactly |
| L6 | IN SCOPE: met; the change reverses by reverting the licence commits; no data loss |
| L7 | IN SCOPE: the board cards for this change are reconciled in the programme owner's working sessions |
| L8 | IN SCOPE: the organisation project is reconciled with the board |

## 6. What this CR is not

It is not a content change: no clause, schema, artefact or behaviour changes. It is not a register reconciliation: the rows for CR-043 and CR-044 and the register's range heading belong to CR-042. It is not a re-versioning: no version number changes; the switch is recorded under `[Unreleased]` in each repository. It does not touch the sibling organisation's repositories: CR-AO-ORG-002 records that unification there.

## 7. Implementation

Implemented across all fifteen repositories on 2026-11-29. Each repository's switch lands through its own pull request referencing this CR. The organisation's licence state after landing is Apache-2.0 on every repository, verified through GitHub's licence detection API.
