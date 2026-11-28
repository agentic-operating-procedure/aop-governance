# CR-045: The Interactive Site Published at the Organisation Root

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Estate |
| Depends on | CR-039 (merged: the changelog verifier the workflows consume), CR-031/CR-044 (the fixtures and exemplar artefacts the tools render) |

## 1. Problem statement

The estate's documentation exists only as repository READMEs and markdown; there is no interactive surface where a reader can inspect the framework or try its engines. Additionally, the organisation's root URL (`https://agentic-operating-procedure.github.io`) returned 404 because no repository carried the org-pages name.

## 2. Objective

Publish an interactive documentation and tools site, served at the organisation root, auto-synced from the estate, with the browser engines parity-verified against the estate fixtures.

## 3. Scope

- New repository `agentic-operating-procedure/agentic-operating-procedure.github.io` (created as `site`, renamed 2026-11-24 so Pages serves the organisation root; GitHub redirects the old name). Serving: GitHub Pages, workflow mode.
- **Content** (13 pages): Home, Concepts (hierarchy, eight dimensions, trust, Zero-TAF relationship), Specification (clause families, schemas, tiers), Pipeline, Estate (repos + the coverage map), Adoption (stages, modes, maturity), Exemplar, Governance (the three artefact classes, the GI layer, the synced CR register), plus the five tool pages.
- **Five live tools** running browser ports of the certified engines (`js/aop-engine.js`): the Guardrail Playground (trusted-view matching, authority decision, budgets, irreversibility, parameter schemas, hostile-fact injection), the AOP Validator (clause-level diagnostics, fixture selector), the Pipeline Visualizer (the 45-case corpus through the four stages), the Decision-Rights Ladder explorer, and the Exemplar Replay (step-by-step governed run with the evidence bundle).
- **Parity gate**: `tools/parity.mjs` verifies the JS validator's verdicts against the estate's must-fail and adversarial fixtures on every deploy (currently 17/17, expanding with the fixture set).
- **Auto-sync**: `tools/sync.py` pulls schemas, fixtures, the exemplar corpus, compiled AOPs, manifests, the coverage map and version rows from all 14 estate repositories' main branches; the workflow runs every 6 hours, on `repository_dispatch` from estate pushes (the notify-site workflows, CR-040's mechanism), and before every deploy.
- **The changelog verifier** (`tools/changelog.py`) is consumed by all 14 estate repositories' `verify-changelog` workflows (CR-039's guard), with the URL updated for the rename.

## 4. Acceptance criteria

- `https://agentic-operating-procedure.github.io/` serves the site (200) with the current estate data.
- The parity check passes in CI on every deploy.
- The five tools render and respond using the real engines.
- The site invents no normative content: everything displayed is synced from, and traces to, the estate repositories.

## 5. Cascade audit

| # | Outcome |
|---|---|
| A1 | IN SCOPE: this CR, landed via PR after the repository creation and rename were executed to unblock the root URL (the rename is reversible; GitHub redirects the old name) |
| A4 | IN SCOPE: the repository map's rejected-candidates note for `aop-docs` is superseded by this CR — the site carries an authority (the interactive rendering of the estate) that earns its place |
| A2, A3, A5 to A10 | IN SCOPE, no change |
| B1 to B8 | IN SCOPE, no change: the engines are ports; the normative text stays in `aop-spec` |
| C1 to K2 | IN SCOPE, no change: the site renders estate artefacts; the estate is untouched |
| L1 | IN SCOPE: met |
| L3 | IN SCOPE: met; the site serves no credentials and the tools run entirely client-side |
| L7, L8 | IN SCOPE: the workflows and the register record the landing |

## 6. What this CR is not

It is not a normative surface: the site displays the estate; a discrepancy is resolved in the repositories, never on the site. It is not an agent framework and ships no execution capability beyond the parity-checked browser engines.

## 7. Implementation

Implemented in the renamed repository (v0.1.0 recorded in its changelog). The estate's `notify-site` workflows dispatch on push; the schedule is the fallback.
