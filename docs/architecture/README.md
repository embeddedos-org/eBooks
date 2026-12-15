# eBooks: Architecture document set

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

This directory is the architecture document set for eBooks, written to the organisation [architecture template](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/architecture-template.md). The [adoption map](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/adoption-map.md) assigns eBooks the **short variant**: the repository holds a GitBook configuration and one introduction page, so each file is brief but keeps every required heading.

## Role in the ecosystem

eBooks is the "Books" repository of the EoS Ecosystem family (recipes, reference products, docs, compatibility, discovery). It does not sit on a runtime layer (L1 to L10) or an ebuild engineering plane (EP0 to EP6); it is education content that enters the [end-to-end flow](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/end-to-end-flow.md) at stage 1 (intent and discovery), where it is listed as "education, currently a scaffold". The target responsibility in the organisation architecture is "long-form education tied to scoped status".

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
```

## Audited maturity

Experimental (Phase 1 audit, 2026-12-15, as printed in the adoption map). The adoption map prints no audit IDs for eBooks.

## Document index

| File | Content |
| --- | --- |
| [SYSTEM-OVERVIEW.md](SYSTEM-OVERVIEW.md) | Purpose, scope, context and publication target |
| [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md) | The four tracked files and their responsibilities |
| [DATA-FLOW.md](DATA-FLOW.md) | Markdown sources, GitBook configuration and where content goes |
| [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md) | External service and organisation repositories |
| [EXECUTION-FLOW.md](EXECUTION-FLOW.md) | Contribution and publication flow; CI status |
| [ERROR-HANDLING.md](ERROR-HANDLING.md) | How content and publication can fail |
| [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md) | Assets, trust boundaries and controls |

## Organisation ADRs

| ADR | Relation | Ratification status in this repository |
| --- | --- | --- |
| [ADR-204](https://github.com/embeddedos-org/.github/blob/master/decisions/ADR-204-two-entry-journeys-and-three-release-scopes.md) Two entry journeys and three release scopes | Reference (ref) | Not started: `decisions/RATIFY-ADR-204.md` does not exist at 9fd0b52. ADR-204 says eBooks co-owns EI11a/EI11b content only if the books move into eBooks. |

ADR-208 (typed evidence) and ADR-205 and ADR-207 are cited in the target-state sections for the constraints they place on published status and on websites; eBooks does not ratify them.

## Contracts produced and consumed

The [contract index](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/contracts/contract-index.csv) names eBooks as neither producer nor consumer of any contract (EC01 to EC19). The owned backlog item EI11b references EC06 (test receipt) and EC07 (component release); if eBooks publishes support status it would consume them, which the contract index does not yet record (see [DATA-FLOW.md](DATA-FLOW.md)).

## Backlog items owned

| Item | Title | GitHub issue | eBooks role |
| --- | --- | --- | --- |
| EI11b | Reference-product pilot publishing | [EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150) | Co-owner only if the books move into eBooks (backlog acceptance criterion) |

## Repository-local ADRs

None. The repository has no `decisions/` or `docs/adr/` directory at 9fd0b52.

## Organisation design

- Package: <https://github.com/embeddedos-org/.github/tree/master/docs/ecosystem>
- End-to-end flow: <https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/end-to-end-flow.md>
- Adoption issue: [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1)
- Backlog issues: [EI11b, EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)

## How to keep this set current

- Update "Last verified against" in every file whenever a file here is re-checked against `master`.
- When books move in, or eBooks is dropped as an EI11b co-owner, update the role, COMPONENT-DESIGN and DATA-FLOW in the same pull request.
- Move from the short variant to the standard set when the repository gains build scripts, exercises or CI.
- Every current-state statement cites a path in this repository; every target-state statement cites an ADR, contract, backlog item or open decision.

## Current state

A GitBook scaffold with no book content ([`README.md`](../../README.md), [`gitbook-docs.yaml`](../../gitbook-docs.yaml)). No CI workflows, no local ADRs, no CODEOWNERS file.

## Target state (v10.2.1)

Per the adoption map: keep the scaffold label, move the books in or drop co-ownership of EI11b, fix the table-of-contents file name, add the ADR-204 reference record and keep this document set (adoption issue [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1)).

## Gap tracking

The gaps in this set that no existing backlog item covered are tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) (one checklist; P1 gaps have their own linked issues). Organisation-level gaps found in the same pass became backlog items EI27 to EI35 in the [ecosystem backlog](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/backlog/ecosystem-backlog.yaml).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| ADR-204 reference record missing | No `decisions/` directory at 9fd0b52; ADR-204 lists `decisions/RATIFY-ADR-204.md` for eBooks | [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) |
| eBooks is missing from the governance inventory | `.github` `governance/repositories.json` has 26 entries and no eBooks entry; open decision OD-1 | EI01 ([embeddedos-stack#66](https://github.com/embeddedos-org/embeddedos-stack/issues/66)) |
| No named owner or CODEOWNERS file | No `CODEOWNERS` or `.github/CODEOWNERS` in this repository; owners are open decision OD-7 | OD-7; EI12 ([embeddedos-stack#69](https://github.com/embeddedos-org/embeddedos-stack/issues/69)) |
| Contract index records no eBooks rows although EI11b, which eBooks co-owns, references EC06 and EC07 | `contract-index.csv` rows EC06 and EC07 list portals, not eBooks, as consumers | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
