# eBooks: System overview

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Purpose and scope

eBooks is meant to hold books and long-form documentation from the EmbeddedOS (EoS) Research Foundation, authored as Markdown and laid out as a GitBook source ([`README.md`](../../README.md), [`gitbook-docs.yaml`](../../gitbook-docs.yaml)). In the organisation design it is the education repository of the EoS Ecosystem family and an owning repository of end-to-end stage 1 (intent and discovery), where it is described as "education, currently a scaffold". The capability register also names "eBooks/developer portal + component docs" as owner of register entries F12 and S2-29 (eDocs: versioned API and developer documentation, API documentation generation and hosting) and co-owner of S2-28 (eSDK), all at gate G0; nothing in the repository implements them yet ([README.md](README.md#design-flow-traceability)).

## Out of scope

- Runtime code of any kind. The repository README says it "contains no runtime code", and the five tracked files confirm it (`README.md`, `LICENSE`, `gitbook-docs.yaml`, `documentation/README.md` and the table-of-contents file `documentation/SUMMARY.md:`).
- Build, test, simulation, signing or release authority. End-to-end stage 1 says "Do not let a website hold any runtime or signing authority"; the same applies to education content.
- Authoritative support status. Support status for targets and products comes from receipts (EC06) and component releases (EC07) through the composer, not from books (EI11b, ADR-208).
- Stack and compatibility pages, which the portals generate from embeddedos-stack (architecture §7).
- Every runtime and engineering flow of the baseline flow matrix (flows F01 to F34); see [DATA-FLOW.md](DATA-FLOW.md#flow-matrix-participation).

## Context diagram

```mermaid
flowchart TB
  reader["Reader or learner"]
  contributor["Contributor (pull request)"]
  subgraph repo["eBooks repository"]
    cfg["gitbook-docs.yaml"]
    space["documentation/ space"]
  end
  gitbook["GitBook service (external, integration not in this repository)"]
  www["www.embeddedos.org (14 book titles today)"]
  ghio["embeddedos-org.github.io (13 book cards today)"]
  dotgithub[".github (org standards, contributing rules, ADRs)"]
  studio["EoStudio, ebuild, EoSim (target teaching path)"]
  reg["Capability register F12, S2-28, S2-29 (owner: eBooks/developer portal)"]
  contributor --> repo
  dotgithub -.->|"governs"| repo
  repo -.->|"renders through, not verified"| gitbook
  gitbook -.-> reader
  www --> reader
  ghio --> reader
  repo -.->|"target: versioned exercises"| studio
  reg -.->|"assigned, not implemented"| repo
```

The book counts for the portals come from the organisation [architecture §2](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/architecture.md#2-repository-and-artifact-ownership); they were not re-counted here.

## Deployment or build targets

One GitBook site titled "Embeddedos Docs" with one default space, "Documentation" (key and path `documentation`), whose content directory is `./documentation` ([`gitbook-docs.yaml`](../../gitbook-docs.yaml)). The file conforms to the GitBook `gitbook-docs.yaml` schema (one-off check, [EXECUTION-FLOW.md](EXECUTION-FLOW.md#build-test-and-release-flow)). The repository has no local build step and no published site URL; whether the GitBook integration is connected and publishing is **not verified** ([`README.md`](../../README.md), section "Building and previewing").

## Current state

- Scaffold only: one introduction page, [`documentation/README.md`](../../documentation/README.md), with two lines of text.
- The table of contents is stored as `documentation/SUMMARY.md:`. The repository README notes that GitBook looks for `SUMMARY.md` and may not pick this file up.
- The scaffold label is present in [`README.md`](../../README.md) ("Early scaffold").
- Site and space titles ("Embeddedos Docs", "Documentation") describe product documentation, while the adoption map role is "Books". The titles match the register F12 wording ("developer documentation") better than the adoption-map role; which of the two roles applies is the register-owner gap below.

## Target state (v10.2.1)

- Long-form education tied to scoped status (architecture §2). The teaching path in architecture §7: eBooks teaches with versioned exercises, EoStudio opens them, ebuild reproduces them, EoSim runs real virtual tests and users contribute reviewed PRs.
- Either the books move in from the two portals or eBooks is dropped as an EI11b co-owner (architecture §7, EI11b, ADR-204).
- Any support status shown in a book is generated from scope-bound receipts, never written by hand (EI11b acceptance criteria, ADR-208).
- The public catalogue separates research candidates from verified combinations (architecture §7).
- Register F12, S2-28 and S2-29 are either implemented here (versioned API and developer documentation whose maturity is derived from evidence) or reassigned; the design has not decided which (see Gaps).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Books are not in this repository; they live on the two portals | `documentation/` holds only `README.md` and `SUMMARY.md:`; architecture §2 row for eBooks | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| Publication channel undefined in the design: GitBook (this repository) versus the portals | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) targets GitBook; architecture §7 and stage 1 place books on the portals; no published URL recorded in this repository | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| Site and space titles describe "Docs", not books | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) `title: Embeddedos Docs`; adoption map role "Books" | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| Register F12, S2-28 and S2-29 assign versioned API and developer documentation to "eBooks/developer portal + component docs", which is outside the role the adoption map and architecture §2 give eBooks and has no implementation here | `capability-register.md` rows F12, S2-28, S2-29; adoption-map row "Books"; `documentation/` holds one page | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
