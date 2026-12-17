# eBooks: Architecture document set

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

This directory is the architecture document set for eBooks, written to the organisation [architecture template](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/architecture-template.md). The [adoption map](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/adoption-map.md) assigns eBooks the **short variant**. The repository holds four subsystems in five tracked files, so each file is short, but every subsystem has its own subsection ([COMPONENT-DESIGN.md](COMPONENT-DESIGN.md)) and the set is traced to the design flows below.

## Role in the ecosystem

eBooks is the "Books" repository (adoption map) of the EoS Ecosystem product family (architecture §1.1: "Recipes, reference products, docs, compatibility, discovery"). The adoption map gives it no runtime layer (L0 to L10) and no ebuild engineering plane (EP0 to EP6); EI30 asks the adoption map to give every repository one. Architecture §14 groups it with the two portals and embeddedos-org as "education and evidence-backed discovery". It enters the [end-to-end flow](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/end-to-end-flow.md) at stage 1 (intent and discovery) as "education, currently a scaffold". The target responsibility in architecture §2 is "long-form education tied to scoped status". The capability register separately names "eBooks/developer portal + component docs" as owner of register entries F12, S2-28 and S2-29 (versioned API and developer documentation); see the traceability table.

Today the repository contains:

- a GitBook site configuration, [`gitbook-docs.yaml`](../../gitbook-docs.yaml);
- one GitBook space, `documentation/`, with an introduction page ([`documentation/README.md`](../../documentation/README.md)) and a one-entry table of contents stored as `documentation/SUMMARY.md:` (the file name ends in a colon);
- the MIT [`LICENSE`](../../LICENSE) and the repository [`README.md`](../../README.md), which labels the repository "Early scaffold. No book content has been published yet."

```mermaid
flowchart LR
  user["Reader or learner"] --> portals["Portals (www.embeddedos.org, embeddedos-org.github.io)"]
  user --> ebooks["eBooks (GitBook scaffold)"]
  portals -.->|"books live here today"| books["Book titles"]
  ebooks -.->|"target: books move here (EI11b)"| books
  ebooks --> stage1["End-to-end stage 1: intent and discovery"]
  reg["Register F12, S2-28, S2-29: eBooks/developer portal"] -.->|"not implemented"| ebooks
```

## Audited maturity

Experimental (Phase 1 audit, 2026-12-15, as printed in the adoption map). The adoption map prints no audit IDs for eBooks.

## Document index

| File | Content |
| --- | --- |
| [SYSTEM-OVERVIEW.md](SYSTEM-OVERVIEW.md) | Purpose, scope, context and publication target |
| [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md) | The four subsystems, each with path, interface, structure, dependencies and tests |
| [DATA-FLOW.md](DATA-FLOW.md) | Markdown and YAML formats, flow-matrix participation, where content goes |
| [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md) | External schema and service, organisation repositories |
| [EXECUTION-FLOW.md](EXECUTION-FLOW.md) | Contribution and publication flow; place in diagrams 05, 07 and 08; CI status |
| [ERROR-HANDLING.md](ERROR-HANDLING.md) | Configuration and content failure modes |
| [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) | Assets, trust boundaries, zones and forbidden flows |

### Subsystem coverage

| Subsystem | Path | Where described | Status |
| --- | --- | --- | --- |
| GitBook site configuration | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) | [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#gitbook-site-configuration), [DATA-FLOW.md](DATA-FLOW.md), [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md), [ERROR-HANDLING.md](ERROR-HANDLING.md) | Described |
| Documentation space | [`documentation/`](../../documentation/README.md) | [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#documentation-space), [DATA-FLOW.md](DATA-FLOW.md), [ERROR-HANDLING.md](ERROR-HANDLING.md) | Described |
| Repository README | [`README.md`](../../README.md) | [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#repository-readme); reconciled below | Described |
| Licence | [`LICENSE`](../../LICENSE) | [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#licence), [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md#licence-notes) | Described |

All four subsystems are described. No subsystem is vendored, generated or third-party.

## Design-flow traceability

Status words: implemented, partial, not implemented, not applicable. "Register F12" is the capability-register entry (eDocs); "flow Fnn" is a row of the baseline flow matrix.

| Design element | Kind | eBooks responsibility | Status | Evidence or reason |
| --- | --- | --- | --- | --- |
| Build/SDK/CI ("ebuild/.github/EoStudio") | Catalog cluster | None; eBooks builds no artifact | not applicable | `baseline/component-catalog.md` names no eBooks home; no build files in this repository |
| Specifications/composer | Catalog cluster | Future exercise format would need a contract row | not applicable | EI29 lists "the eBooks exercise format"; no exercises exist |
| Documentation or education content | Catalog cluster | No cluster exists | not applicable (the design does not place this subsystem) | No catalog row covers documentation; family F maps to "ebuild/EoSim/.github" (gap) |
| Register F12 eDocs (versioned API and developer documentation, gate G0) | Register entry, owner "eBooks/developer portal + component docs" | Publish versioned API references and maturity derived from evidence | not implemented | `documentation/` holds one introduction page; [`gitbook-docs.yaml`](../../gitbook-docs.yaml) has no `openapi` key (gap) |
| S2-28 eSDK (versioned SDK distribution, gate G0) | Register entry, co-owner with "ebuild + stack lockfile" | Developer documentation for the pinned SDK | not implemented | No SDK material in this repository (gap) |
| S2-29 eDocs (API documentation generation and hosting, gate G0) | Register entry, same owner as register F12 | Generate and host API documentation | not implemented | No generator, no workflow, no API pages (gap) |
| V1032 Public claims and repository maturity truth | Register entry, owner ".github/public portals" | None owned; eBooks' own status text must follow it | not applicable | Owner is not eBooks; [`README.md`](../../README.md) keeps the label "Early scaffold" |
| flow F01 to flow F27 | Flow matrix | None | not applicable | Every row runs between runtime or engineering zones Z0 to Z6 for device data, authority, artifacts or release; eBooks has no component in any of them ([DATA-FLOW.md](DATA-FLOW.md#flow-matrix-participation)) |
| flow F31 (Z5 coding agent or CI identity to Z5 production signing key) | Flow matrix, forbidden | Must deny if CI is added | not applicable today | No `.github/workflows/` directory and no signing material at 9fd0b52 ([SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md#controls-the-design-requires)) |
| flow F28 to flow F30, flow F32 to flow F34 | Flow matrix, forbidden | None | not applicable | Sources or destinations are Z0, Z1, Z3, Z4 or Z6 runtime parts; eBooks has none |
| `diagrams/00-end-to-end-flow.mmd`, node S1 "1 Intent and discovery" | Diagram | Education entry point | partial | Listed owner in end-to-end stage 1; only the scaffold exists ([`gitbook-docs.yaml`](../../gitbook-docs.yaml), [`documentation/README.md`](../../documentation/README.md)) |
| `diagrams/00-end-to-end-flow.mmd`, node S12 "12 Feedback and change" | Diagram | Public claims generated from evidence (stage 12 outputs) | not implemented | No generator or receipt link; EI11b |
| `diagrams/01-ecosystem.mmd`, node CAT "Developer portals: scoped compatibility and releases" | Diagram | Register F12 owner wording "eBooks/developer portal" points here | not implemented | Node names no repository; nothing in eBooks publishes compatibility or releases |
| `diagrams/02-ownership-and-dependencies.mmd`, node PORTAL "eApps, docs and portals: verified catalog" | Diagram | "docs" share of the verified catalog | not implemented | No catalog content in `documentation/` |
| `diagrams/08-qualification-lanes.mmd`, node E0 "G0: inventory, contracts, ownership, security track EI15, claims EI16" | Diagram | Inventory entry, owners, claim discipline | partial | Scaffold label in [`README.md`](../../README.md); no inventory entry (EI01), no owners (OD-7), no claim check (EI16) |
| `diagrams/03`, `04`, `05`, `06`, `07`, `09` | Diagram | None | not applicable | No adoption-journey step, hardware authorization, build DAG node, runtime unit, update path or silicon part ([EXECUTION-FLOW.md](EXECUTION-FLOW.md#place-in-the-end-to-end-flow)) |
| `baseline/diagrams/08-gates.mmd`, node G0 "Truth G0" | Diagram | Gate of register F12, S2-28, S2-29 | not implemented | Register `v10.status` is `planned_unverified` for all three |
| `baseline/diagrams/07-engineering.mmd`, node A "Architecture and ADR" | Diagram | Architecture records | partial | Baseline `master` at 9fd0b52 has neither this set nor a `decisions/` directory; this change adds the architecture records only |
| `baseline/diagrams/01` to `06` | Diagram | None | not applicable | Runtime, hardware, storage, daemon, update and control-authority views; eBooks has no part in them |
| End-to-end stage 1 | Stage | Owning repository ("education, currently a scaffold") | partial | Scaffold only; produces none of the stage-1 artifacts |
| End-to-end stage 12 | Stage | "public claims generated from evidence"; EI11b at G6 | not implemented | No content and no generator |
| End-to-end stages 2 to 11 | Stage | None (stage 5 receipts and stage 7 releases are target inputs via EI11b) | not applicable | No build, verification, composition, release or runtime role |
| EC06 Test receipt, EC07 Component release | Contract, consumer (target, via EI11b) | Source of any support status shown in a book | not implemented | No eBooks consumer row in `contract-index.csv`; no status content |
| EC08 Stack lock | Contract, consumer (target, for exercises) | Pin for versioned exercises | not implemented | No exercises; architecture §7 |
| Exercise format | Contract (none) | Producer (target) | not implemented | No contract row; EI29 |
| EC01 to EC05, EC09 to EC19 | Contract | None | not applicable | eBooks produces and consumes no runtime, build or release data |

## Organisation ADRs

| ADR | Relation | Ratification status in this repository |
| --- | --- | --- |
| [ADR-204](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/decisions/ADR-204-two-entry-journeys-and-three-release-scopes.md) Two entry journeys and three release scopes | Reference (ref) | Not started: `decisions/RATIFY-ADR-204.md` does not exist at 9fd0b52. ADR-204's ratification table says eBooks "Co-owns EI11a/EI11b content only if the books move into eBooks". |

ADR-205, ADR-207 and ADR-208 are cited in the target-state sections for the constraints they place on published status, signing authority and zones; eBooks does not ratify them.

## Contracts produced and consumed

The [contract index](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/contracts/contract-index.csv) names eBooks as neither producer nor consumer of any contract (EC01 to EC19). Backlog item EI11b, which eBooks co-owns only if the books move into eBooks, references EC06 (test receipt) and EC07 (component release); if eBooks publishes support status it would consume them, which the contract index does not yet record (see [DATA-FLOW.md](DATA-FLOW.md)). The exercise format has no row (EI29).

## Backlog items owned

| Item | Title | GitHub issue | eBooks role |
| --- | --- | --- | --- |
| EI11b | Reference-product pilot publishing | [EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150) | Co-owner only if the books move into eBooks (backlog acceptance criterion) |

## Repository-local ADRs and design documents

No local ADRs: there is no `decisions/`, `adr/` or `docs/adr/` directory at 9fd0b52, and no `ARCHITECTURE*.md`, `design*.md` or specification file. The only in-repository document that describes the design is the repository README.

| Document | Relation to this set | Notes |
| --- | --- | --- |
| [`README.md`](../../README.md) | agrees | Status label, layout, preview and contribution steps match [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md). Its placement "organization and public tier (together with the `.github` profile and the website repositories)" is worded differently from architecture §1.1 and §14 (EoS Ecosystem family, grouped with the portals and embeddedos-org); it does not conflict with an org ADR. Its note that GitBook may not pick up `SUMMARY.md:` matches the gap tracked in [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1). |

## Organisation design

- Package: <https://github.com/embeddedos-org/.github/tree/master/docs/ecosystem>
- End-to-end flow: <https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/end-to-end-flow.md>
- Adoption issue: [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1)
- Backlog issues: [EI11b, EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)

## How to keep this set current

- Update "Last verified against" in every file whenever a file here is re-checked against `master`.
- When books move in, or eBooks is dropped as an EI11b co-owner, update the role, COMPONENT-DESIGN, DATA-FLOW and the traceability table in the same pull request.
- When the register owner of F12, S2-28 and S2-29 is reconciled, update the register rows of the traceability table.
- Add a COMPONENT-DESIGN subsection and a coverage row for every new top-level directory (for example a new space, an exercise tree or `.github/workflows/`).
- Move from the short variant to the standard set when the repository gains build scripts, exercises or CI.
- Every current-state statement cites a path in this repository; every target-state statement cites an ADR, contract, backlog item or open decision.

## Current state

A GitBook scaffold with no book content ([`README.md`](../../README.md), [`gitbook-docs.yaml`](../../gitbook-docs.yaml)). No CI workflows, no local ADRs, no CODEOWNERS file. In the traceability table no row is implemented; four rows are partial (stage 1 entry in diagram 00 and in the stage table, the G0 claim discipline through the scaffold label, and the architecture records added by this change, with no `decisions/` directory).

## Target state (v10.2.1)

Per the adoption map: keep the scaffold label, move the books in or drop co-ownership of EI11b, fix the table-of-contents file name, add the ADR-204 reference record and keep this document set (adoption issue [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1)). Register entries F12, S2-28 and S2-29 either gain an implementation path here or move to another owner (see Gaps).

## Gap tracking

The gaps in this set that no existing backlog item covered are tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) (one checklist; P1 gaps have their own linked issues). Organisation-level gaps found in the first pass became backlog items EI27 to EI35 in the [ecosystem backlog](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/backlog/ecosystem-backlog.yaml). Gaps found in the second pass (2026-12-16, design-flow traceability) are in the "Second pass" section of [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2); those whose fix belongs in the organisation design are tracked there by EI36 to EI40 in the [ecosystem backlog](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/backlog/ecosystem-backlog.yaml) or by open decisions OD-13 to OD-16 ([open decisions](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/open-decisions.md)).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| ADR-204 reference record missing | No `decisions/` directory at 9fd0b52; ADR-204 lists `decisions/RATIFY-ADR-204.md` for eBooks | [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) |
| eBooks is missing from the governance inventory | `.github` `governance/repositories.json` has 26 entries and no eBooks entry; open decision OD-1 | EI01 ([embeddedos-stack#66](https://github.com/embeddedos-org/embeddedos-stack/issues/66)) |
| No named owner or CODEOWNERS file | No `CODEOWNERS` or `.github/CODEOWNERS` in this repository; owners are open decision OD-7 | OD-7; EI12 ([embeddedos-stack#69](https://github.com/embeddedos-org/embeddedos-stack/issues/69)) |
| Contract index records no eBooks rows although EI11b, which eBooks co-owns, references EC06 and EC07 | `contract-index.csv` lists no eBooks row: EC06 consumers are release reviewers, embeddedos-stack and the portals, and EC07 consumers are embeddedos-stack and ebuild | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| No layer or plane for eBooks in the adoption map | adoption-map row for eBooks gives role "Books" only | EI30 ([.github#62](https://github.com/embeddedos-org/.github/issues/62)) |
| Register F12, S2-28 and S2-29 owner "eBooks/developer portal + component docs" has no implementation here and no matching role in the adoption map, architecture §2 or EI11b | `capability-register.md` rows F12, S2-28, S2-29; traceability table above | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| No component-catalog cluster for documentation or education; catalog family F omits eBooks | `baseline/component-catalog.md` | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| ADR-204 names eBooks as conditional co-owner of EI11a content, but backlog EI11a lists only ebuild and EoStudio as owner repositories | ADR-204 ratification table row "eBooks"; `ecosystem-backlog.yaml` EI11a `owner_repo` | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| eBooks authoring and its external publication have no trust-zone placement; EI30 lists the website and portals but not eBooks | ADR-207; architecture §5.3; EI30 acceptance criteria | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
