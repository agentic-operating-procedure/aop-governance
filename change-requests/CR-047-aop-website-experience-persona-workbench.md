# CR-047: AOP Website Experience, Persona Architecture and Interactive Workbench

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 2026-11-29 |
| Owner | Emmanuel A. Otchere |
| Layer | Publication, Experience, Adoption |
| Depends on | CR-034, CR-042, CR-046; current specification and repository authorities |
| Target implementation | `agentic-operating-procedure.github.io` |
| Change type | Site experience and presentation-layer evolution; no normative model change |

## 1. Problem statement

The GitHub Pages publication surface is technically substantive and provides documentation, five browser tools, a 5G exemplar, synced estate artefacts, version information, and conformance coverage. However, the experience is primarily organized around a page inventory and assumes visitors already understand AOP terminology and repository structure. Persona discovery, task-oriented tool journeys, architecture and estate exploration, and agent-facing discovery are not yet consistently presented as one integrated experience.

The current shared navigation exposes thirteen destinations in a single wrapping row. The homepage presents specification, governance, assurance, tools and repository inventory, but does not yet provide a consistent role-based orientation or end-to-end task journeys. Existing tools are discoverable as individual pages rather than as a connected workbench. Responsive CSS exists, but a complete breakpoint, keyboard, screen-reader, mobile-tool and diagram interaction contract is not established across the site.

The estate also requires an experience layer that preserves the distinction between authoritative repositories, synchronized presentation data, verified implementation evidence, synthetic demonstrations, and claims that remain unproven. The site must not become a second normative authority or make stronger claims than the source artefacts support.

## 2. Objective

Evolve the AOP publication site into a professional, modern, interactive and responsive framework interface that enables business and technical personas, contributors, and AI agents to discover, understand, apply, build, validate, evaluate, assure and contribute to the AOP ecosystem.

The site must retain its clean business/technical design language, substantive content, existing tools and direct URLs, while improving information architecture, task discovery, connected workflows, repository/authority transparency, accessible interaction, responsive behavior, motion discipline and machine-readable discovery.

## 3. Current-state reconnaissance

Reconnaissance was performed against the public site, its repository source and selected authoritative repositories on 2026-11-29.

### Verified observations

- The site repository is `agentic-operating-procedure.github.io`, a static HTML/CSS/JavaScript site. `tools/build_pages.py` generates shared-shell pages; `js/shell.js` injects the header/footer and currently declares thirteen primary navigation destinations.
- The homepage includes the AOP positioning, specification/governance/assurance framing, five tools, estate summary and evidence/claims language.
- The five existing tools are Guardrail Playground, AOP Validator, Pipeline Visualizer, Decision-Rights Ladder and Exemplar Replay. The README states that browser engines are ported from the reference implementation and that validator/guardrail parity is tested against fixture sets in CI.
- `tools/sync.py` syncs source data from fourteen entries: `.github` plus thirteen AOP repositories. Synced content includes specification schemas and fixtures, compiled examples, corpora, manifests, coverage map, CR register and version metadata. Data under `data/` is generated/synced, not manually authored.
- The sync workflow is described as scheduled, triggered by estate repository dispatch, and run before deployment. Parity and changelog verification are separate workflow gates.
- Existing pages include concepts, specification, pipeline, estate, adoption, exemplar, governance and tool pages. The shared CSS already has a white canvas, restrained blue accent, consistent tokens, cards, grid layouts, two-pane tools, a 900px collapse breakpoint and basic responsive hero styling.
- The site repo's current public Issues and Pull Requests views returned no open items during this reconnaissance.
- The synchronized `data/versions.json` contains fourteen source entries, including `.github`. The publication site is a separate repository. Estate count and publication-surface wording must be reconciled explicitly in the inventory experience and must not be silently conflated.
- Governance and source content establish the distinction between normative specification, architecture, tooling/runtime, conformance/evaluation, adoption and exemplars. The 5G exemplar explicitly distinguishes synthetic/held-out demonstration evidence from live prospective adoption.

### Confirmed gaps to address

1. Navigation is page-centric and too broad for role/task discovery.
2. Homepage does not provide a complete persona-based launch model.
3. Tools are individually linked but not consistently described as task-oriented workflows with prerequisites, examples, output, evidence, limitations and next steps.
4. Repository discovery needs an explicit, searchable catalogue and transparent authority/dependency/version/status metadata, rather than only an estate visualization.
5. No site-wide search contract is established across pages, tools, concepts, repositories and machine-readable artefacts.
6. Responsive, keyboard, focus, touch, reduced-motion and screen-reader requirements need a consistent acceptance contract, including tool diagnostics and complex diagrams.
7. The website should provide machine-consumable discovery for agents, with stable resource IDs, canonical source links, schemas, versions, status and usage constraints.
8. Source and sync integrity needs to be surfaced to visitors: freshness, sync status, source commit/version, and clear separation of synced authority from local presentation.
9. Content and implementation quality gates must cover existing tool integrity and links/routes, not only visual rendering.

## 4. Scope

### 4.1 Information architecture and navigation

Establish a stable top-level navigation model with grouped destinations:

- **Explore**: AOP overview, concepts, operating model, differentiation, lifecycle.
- **Apply**: use cases, SOP-to-AOP transformation, adoption stages, maturity, worked examples.
- **Build**: specification, schemas, developer quickstarts, toolchain, APIs and reference implementations.
- **Assure**: authority, risk, governance, conformance, evaluation, evidence and limitations.
- **Tools**: searchable/categorized workbench and tool-specific entry points.
- **Ecosystem**: repository catalogue, architecture relationships, contributions, release/version information and agent discovery.

The design may adjust labels or grouping after design validation, but it must keep the navigation compact, task-oriented, accessible and usable across desktop, tablet and mobile. Existing direct URLs remain valid; any moved destination receives a redirect or compatibility route.

### 4.2 Personas and journeys

Create explicit entry paths, without fragmenting the site into separate microsites, for:

1. Executive / transformation leader: operating-model rationale, outcome framing, risk/accountability, adoption roadmap, maturity and readiness.
2. Business / operations leader: procedure transformation, decision and exception mapping, human-agent roles, adoption and evaluation.
3. Enterprise / solution architect: AOP architecture, trust boundaries, process/capability/system/service/agent/skill relationships, deployment patterns and integration.
4. Developer / agent engineer: schemas, specification, quickstart, tools, validation, compilation/integration, testing, replay and evidence.
5. Governance / risk / assurance: normative clauses, decision rights, ratification, conformance, evaluation, evidence, provenance, limitations and escalation.
6. AI agent / machine consumer: canonical resource discovery, repository authorities, schemas, tool contracts, version and provenance, machine-readable metadata and contribution constraints.
7. Contributor / maintainer: contribution rules, issue/CR/ADR pathways, repository ownership and validation gates.

Each journey states: visitor intent, prerequisite knowledge, recommended path, relevant resources/tools, expected output or decision, and a contextual next step.

### 4.3 Homepage

Rebuild the homepage as an orientation and launch surface, not as a marketing-only page. It must contain:

- A concise, grounded AOP proposition and primary actions.
- An interactive or progressively animated Observe → Model → Compile → Execute loop, with the evidence feedback path represented accurately.
- Persona/task entry points.
- A discoverable tools/workbench entry.
- A repository/ecosystem entry.
- Adoption and worked-example entry points.
- Assurance/evidence and limitations visibility.
- Contribution entry point.
- Current ecosystem/source status where it can be grounded in synchronized data.

Avoid ungrounded performance/value claims, stock robot imagery, generic AI graphics and decorative motion.

### 4.4 Tools Workbench

Create a unified directory and workflow-oriented interface for existing tools:

- Guardrail Playground
- AOP Validator
- Pipeline Visualizer
- Decision-Rights Ladder
- Exemplar Replay

Each tool entry includes purpose, persona relevance, required inputs, guided/example start, output, evidence/source, limitations or demonstration status, and contextual next step. Provide tool categories such as Understand, Design, Validate, Evaluate and Inspect, subject to content validation.

Workflow chaining may link existing tools and resources, but must not claim data handoff or shared state unless implemented and verified. Tool interfaces and engines are not rewritten in the initial workbench/navigation PR.

Candidate future tools such as SOP-to-AOP mapper, AOP editor, readiness assessment, architecture explorer and evidence viewer are explicitly backlog candidates, not CR-047 deliverables unless separately scoped and accepted.

### 4.5 Repository and ecosystem explorer

Provide a catalogue of source repositories grouped by functional purpose while preserving each repository's single authority:

- Governance and foundations
- Landscape and specification
- Architecture and context substrate
- Tooling, runtime and registry
- Conformance and evaluation
- Adoption and examples
- Publication surface (clearly distinct from source estate)

Catalogue metadata, when available and grounded, includes: repository name/link, authority statement, functional grouping/tier, version, source commit, lifecycle/status, README/docs entry points, personas, upstream/downstream relationships, relevant schemas/tools/tests, contribution path and synchronized-at timestamp. Missing or unverified metadata is shown as unavailable/unknown rather than inferred.

The inventory must reconcile the current sync roster, organization repository inventory and publication repository, including the fourteen-source roster and publication surface. The site must not hardcode a count that conflicts with its verified inventory.

### 4.6 Search and discovery

Implement site-wide search/discovery across:

- Page content and headings
- Concepts/glossary
- Normative specification/clause families (as sourced)
- Tools and workflows
- Repository catalogue
- Adoption and worked examples
- Machine-readable artefacts where practical

Search must be keyboard accessible, support mobile, display meaningful result categories and source links, and provide a no-results state with useful navigation. No external search service is required for the first implementation unless explicitly accepted.

### 4.7 Architecture and interactive content

Add purposeful interactions to explain, not decorate:

- Lifecycle exploration with stage-specific explanation and evidence feedback.
- Authority/decision-rights exploration linked to existing ladder and guardrail tool.
- Architecture and repository relationship explorer, limited to verified relationships.
- Conformance/coverage exploration linking requirement, fixture and evidence.
- Exemplar replay contextual entry.

Interactive diagrams must have equivalent textual information, keyboard controls and reduced-motion behavior. Avoid generic node-glow diagrams, gradient-heavy AI visuals and meaningless animated loops.

### 4.8 Design system and interaction contract

Evolve the current CSS token system rather than replace it without justification. Standardize:

- Typography, spacing, color tokens, surface hierarchy and grid behavior.
- Navigation, search, cards, badges, tabs, tool panels, tables, breadcrumbs, dialogs/drawers, forms, diagnostics, empty/loading/error states.
- Clear semantic states that do not rely on color alone.
- Motion and transition rules with reduced-motion fallback.
- Consistent focus, keyboard, touch and accessible naming behavior.
- Responsive behavior for large desktop, laptop, tablet, mobile and narrow screens.
- Page-level layout density: editorial pages, reference/spec pages, catalogue views, and tools/workspaces should use appropriate distinct layout patterns within a common system.

Visual direction: professional business/technical product interface; restrained white/light canvas, clean typography, functional accent color, purposeful whitespace, subtle borders, clear hierarchy and information density. Avoid AI slop, cliché illustrations, over-cardization, generic hero gradients, decorative animation and unnecessary chatbot surfaces.

### 4.9 Machine-consumable discovery

Provide an agent-readable discovery resource (for example `/.well-known/aop-ecosystem.json` or an equivalent stable published path) and an accompanying human-readable page. It must:

- Identify the site and canonical organization.
- Enumerate canonical repositories/resources and their authority boundaries.
- Describe available tools and their purpose/inputs/outputs/constraints, without exposing unsafe execution capabilities or inventing APIs.
- Link schemas, specifications, docs, examples, conformance resources and contribution rules.
- Include version/commit/freshness/provenance where the sync pipeline can ground them.
- Use stable IDs, machine-readable fields and explicit unknown/limitations.
- Avoid duplicating normative content; link to authorities.

The exact manifest schema and path are finalized in the design/implementation specification PR and validated for compatibility.

### 4.10 Responsive, accessibility and quality

Target WCAG 2.2 AA where applicable and define automated/manual checks. Ensure:

- Semantic headings, landmarks, labels and links.
- Keyboard navigation and visible focus.
- Accessible menu/search/tool controls and diagnostics.
- Touch targets and non-hover interactions.
- Contrast and status distinctions beyond color.
- Responsive diagrams, tables, code and diagnostics.
- Reduced motion and static fallbacks.
- No horizontal page overflow at target viewports except explicitly controlled data/code surfaces.
- Tool outputs and failures are announced accessibly.
- Direct routes, links, search results and tool interactions are validated.

## 5. Implementation stages

Implementation is staged through separately reviewable PRs; CR acceptance does not imply all work is delivered in one PR.

| Stage | Deliverable | Boundary |
|---|---|---|
| PR-1 | Design system, responsive shell, grouped navigation, search affordance, accessibility primitives | Shared shell and tokens; existing engines/content remain intact |
| PR-2 | Homepage, persona entry paths and contextual journeys | Presentation/content orchestration; no normative edits |
| PR-3 | Tools Workbench directory and task-oriented tool cards/entry states | Link existing tools; no unverified handoff/shared-state claims |
| PR-4 | Repository/Ecosystem Explorer and inventory reconciliation | Source metadata grounded by sync/inventory; no new source authority |
| PR-5 | Interactive lifecycle, architecture, decision-rights and evidence/coverage views | Interactions explain existing semantics and evidence only |
| PR-6 | Machine-readable ecosystem manifest and agent discovery page | Stable schema/path, source/freshness fields, validation |
| PR-7 | Cross-device, accessibility, integrity and release assurance | Site QA gates and issue closure |

A sequencing adjustment is permitted when dependencies are demonstrated, but PR scope must remain reviewable and the stage acceptance evidence recorded.

## 6. Acceptance criteria

### AC-1 Information architecture
- Top-level navigation is grouped and limited to a compact, task-oriented set.
- Desktop, tablet and mobile navigation are usable and accessible; no wrapping mega-row of links.
- All existing destinations remain reachable and old URLs remain functional.
- Breadcrumbs/contextual navigation are used where useful for deep content.

### AC-2 Persona coverage
- All seven persona groups listed in 4.2 have explicit entry points and curated journeys.
- Each journey identifies tasks, resources/tools, outcomes and next steps.
- No persona journey is a thin generic card that links only to the homepage.

### AC-3 Homepage
- AOP proposition, accurate lifecycle, persona/task entry, tools, ecosystem, adoption, evidence/limitations and contribution are present.
- Lifecycle motion is purposeful, optional/reduced-motion-safe, and accurately represents feedback.
- No ungrounded claims, generic AI imagery or placeholder sections.

### AC-4 Workbench
- All five current tools are listed and categorized, with purpose, relevant persona, example/guided start, input/output, evidence/limitations and next step metadata.
- Tool links resolve and each existing tool's baseline behavior remains intact.
- Any advertised tool chaining or state handoff is implemented and tested, or presented strictly as navigation.

### AC-5 Repository explorer
- Source roster is generated/validated from authoritative or synchronized inventory rather than an unverified fixed count.
- Publication surface is clearly distinguished from source estate.
- Authority, grouping, version/source commit/freshness and relationships are grounded; unavailable fields are explicit.
- Repository links and entry points resolve.

### AC-6 Search
- Search covers defined content classes, returns category/source context and supports keyboard/mobile.
- Search index freshness is integrated into build/sync; no stale-index deploy when generation fails.
- Empty/no-results states are useful and accessible.

### AC-7 Interactive content
- Lifecycle, architecture/relationships, authority and coverage interactions are factually grounded.
- Each has a keyboard-accessible and textual equivalent.
- Diagram interactions do not rely on hover or motion alone.

### AC-8 Machine discovery
- Manifest is published at a stable path, schema validated in CI, versioned/traceable and links resolve.
- Resource authority and constraints are explicit; the manifest does not duplicate normative rules.
- Agent discovery is documented in the human-readable site and repository/org profile where appropriate.

### AC-9 Responsive and accessibility
- Tested at representative viewports: 320px, 375px, 768px, 1024px, 1280px and 1440px.
- No unintended horizontal overflow, clipped controls or unreachable navigation.
- Keyboard, focus, labels, contrast, status semantics, touch, reduced motion and accessible diagnostics pass defined automated and manual checks.
- WCAG 2.2 AA target documented; exceptions tracked with rationale.

### AC-10 Integrity and regression
- Sync integrity and source freshness are surfaced.
- Existing validator/guardrail parity gates remain unchanged and pass.
- Existing tool smoke tests pass before/after shared-shell changes.
- Link, route, navigation, search-index, manifest, responsive and accessibility checks are automated where feasible.
- Claims about certification, evaluation and adoption remain bound to source evidence and stated limitations.

### AC-11 Delivery and governance
- PRs follow the sequence/boundaries in Section 5, with acceptance evidence and unresolved decisions recorded.
- No normative specification changes, runtime behavior changes, repository authority reassignment or new production execution capability are introduced by CR-047.
- CR implementation state is reconciled in the governance register only after the accepted implementation records merge and criteria are verified.

## 7. Cascade audit

The cascade checklist is considered as follows. This CR changes the publication and presentation layer; no normative AOP model or runtime changes are proposed.

| Checklist | Scope | Audit disposition |
|---|---|---|
| A1-A4 Governance | IN SCOPE | CR is recorded; decision, programme-plan gate and repository-map cascade are reviewed as implementation sequencing is accepted. |
| A5-A10 Concept/profile | IN SCOPE | No concept, glossary, non-goal, differentiation, public concept statement or source repository membership change proposed. Publication repository remains distinct from source roster. |
| B1-B8 Specification | IN SCOPE | No normative dimensions, identifiers, schema, clauses, security semantics, skill contract or harness relationship changes. Site displays/syncs source information only. |
| C1-C7 Architecture | IN SCOPE | No architecture, trust boundary, assurance mechanism, pipeline or deployment topology changes. Diagrams are presentation-only and must reflect canonical sources. Threat surface reviewed for search/manifest only; no external service or execution API assumed. |
| D1-D5 Substrate | IN SCOPE | No entity, schema, case-stitching, drift or observation/privacy changes. |
| E1-E6 Tooling | IN SCOPE | Existing tool engines and toolkit behavior unchanged. Website tool navigation/workbench only; engine parity stays gated. |
| F1-F8 Runtime | IN SCOPE | No runtime loop, authority, credentials, escalation, evidence, append-only record or harness AOP change. |
| G1-G4 Registry | IN SCOPE | No registry publication/dependency semantics change. Site catalogue links and displays metadata only; inventory mismatch/freshness must be reconciled. |
| H1-H4 Assurance | IN SCOPE | No conformance profile/fixture semantics change. Site surfaces existing coverage, source and limitations; test integrity must be maintained. |
| I1-I4 Evaluation | IN SCOPE | No evaluation protocol, baseline, cohort or metric change. Claims and visualization labels must remain grounded and limitations explicit. |
| J1-J4 Adoption | IN SCOPE | Adoption content and tools become easier to discover and traverse; no maturity/playbook semantics change. |
| K1-K2 Examples | IN SCOPE | Existing 5G exemplar is preserved; synthetic/held-out/live-pilot distinctions remain explicit. |
| L1-L8 Publication/claims | IN SCOPE | UI, links, wording, metadata, accessibility and responsive QA; preserve claims discipline, citations/source references, licensing and no invented evidence. |

## 8. Risks and controls

| Risk | Control |
|---|---|
| UI redesign damages real tool behavior | Shared shell PR only; baseline tool smoke tests and parity gate |
| Site becomes an alternate authority | Every resource links to source; synced/generated data remains immutable in site workflow; manifest points to canonical authorities |
| Persona sections become generic marketing | Curated task paths with resources, tools, outputs and meaningful next steps |
| Catalogue metadata drifts | Sync from repository metadata/source and expose freshness; fail build on required metadata mismatch |
| Count/roster inconsistency | Reconcile sync roster, org repository list and publication surface before catalogue claims |
| Interactive diagrams misrepresent semantics | Source-grounded model, tests and textual alternatives |
| Search adds dependency/complexity | Static generated index initially; no external provider required |
| Accessibility/responsive defects | Explicit viewport, keyboard, reduced-motion and manual test gates |
| Overclaiming evidence | Source/commit/profile/cohort and limitations labels; no production claims without evidence |
| Scope expands into new tools/runtime | Candidate tools remain backlog; separate CR/PR scope required |

## 9. What this CR is not

- It is not a normative specification change or new AOP definition.
- It does not alter the authority model, trust boundary, runtime, guardrail, toolkit, reference harness or evaluation methodology.
- It does not create a new repository or reassign repository authorities.
- It does not make the website a source of normative content.
- It does not claim the reference implementation or exemplar is production-ready.
- It does not promise new tool functionality such as a SOP-to-AOP editor, architecture design suite, readiness scoring or evidence management unless separately specified and approved.
- It does not require a frontend framework or external search service; implementation choices remain constrained by the static-site architecture unless a separate decision justifies changing it.
- It does not remove existing content or tool routes as part of redesign.

## 10. Open design decisions

The implementation specification must settle these decisions with evidence and documented rationale:

1. Navigation labels/grouping and desktop/mobile interaction pattern.
2. Persona landing pages versus curated journey panels on a common page.
3. Search implementation and indexing strategy within the static-site model.
4. Repository metadata source and the exact roster/count reconciliation method.
5. Machine-readable manifest schema/path and compatibility/versioning.
6. Which interactive diagrams are delivered in the first experience and which remain later candidates.
7. Motion design and reduced-motion behavior.
8. Responsive table/code/tool workspace patterns.
9. Whether any external dependencies are justified; default is no new runtime dependency.
10. Definition of the site QA baseline and CI gate thresholds.

## 11. Implementation and closure

CR-047 remains Proposed until governance acceptance. The site implementation is delivered through the PR sequence in Section 5. Closure requires the cross-check stage to verify all ACs, source authority and cascade dispositions; record any accepted residuals; reconcile the governance register and implementation evidence; and confirm deployment and regression status.
