# eBooks: Component design

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Component table

`git ls-tree -r 9fd0b52` lists five tracked files (sizes in bytes): `LICENSE` (1093), `README.md` (2343), `documentation/README.md` (62), `documentation/SUMMARY.md:` (49) and `gitbook-docs.yaml` (261). They form four subsystems. Nothing is vendored or generated.

| Name | Path | Responsibility | Owner |
| --- | --- | --- | --- |
| GitBook site configuration | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) | Declares the site "Embeddedos Docs" and maps one default space, key `documentation`, onto the directory `./documentation` | Not named (OD-7) |
| Documentation space (document collection) | [`documentation/`](../../documentation/README.md) | The only content: an introduction page and a one-entry table of contents | Not named (OD-7) |
| Repository README | [`README.md`](../../README.md) | Status label, place in EoS, layout, preview and contribution steps | Not named (OD-7) |
| Licence | [`LICENSE`](../../LICENSE) | MIT terms, copyright EmbeddedOS (EoS) Research Foundation | Not named (OD-7) |

This document set (`docs/architecture/`) is added by this change. The baseline this document describes is `master` at 9fd0b52, which has no `docs/architecture/` directory. The set is not counted as a subsystem.

## Public interfaces

- **GitBook Git Sync site file.** [`gitbook-docs.yaml`](../../gitbook-docs.yaml) declares `$schema: https://api.gitbook.com/gitbook-docs.yaml`. That schema (fetched 2026-12-16; not pinned or vendored here) calls the file "the canonical contract for what can be authored in Git Sync to drive a site's structure". It requires `site.title` and `site.structure`, and each `type: space` node requires `type`, `key`, `title`, `path` and `content` (with `content.directory`). This is the only machine-read *configuration* interface; the Markdown pages below are also read by the GitBook service.
- **Markdown pages** under `documentation/`, read by GitBook (when a Git Sync integration is connected, not verified) and by readers on GitHub.
- **Table-of-contents convention.** `documentation/SUMMARY.md:` uses the GitBook `SUMMARY.md` list form (`* [Introduction](README.md)`), but the trailing colon in the file name means it does not have the conventional name.

No library, CLI, API or organisation contract (EC01 to EC19) is exposed.

## Component diagram

```mermaid
flowchart LR
  cfg["gitbook-docs.yaml: site 'Embeddedos Docs'"] -->|"structure[0]: type space, key documentation, default true"| dir["documentation/ (content.directory ./documentation)"]
  dir --> intro["README.md: introduction page"]
  dir --> toc["'SUMMARY.md:' table of contents, misnamed"]
  toc -->|"* Introduction"| intro
  readme["README.md (repository root)"] -.->|"describes"| cfg
  readme -.->|"describes"| dir
  lic["LICENSE (MIT)"] -.->|"covers"| dir
```

## Subsystems

### GitBook site configuration

- **Path:** [`gitbook-docs.yaml`](../../gitbook-docs.yaml) (11 lines).
- **Responsibility:** tells GitBook Git Sync which site to build and which repository directory feeds each space.
- **Public interface:** top-level keys `$schema` and `site`. `site.title` is `Embeddedos Docs`. `site.structure` holds one node: `type: space`, `key: documentation`, `title: Documentation`, `path: documentation`, `default: true`, `content.directory: ./documentation`. There is no `version` key; the schema says absence means version 1. There is no `openapi` key, so the site declares no API reference specification.
- **Internal structure:** a single space at the top level, no sections or section groups. The schema's rule "a site without sections marks one among its top-level spaces" as default is met by the one space.
- **History:** a placeholder `gitbook-docs.yaml` (c1ac82b) was replaced in 7dc4560 by `.gitbook.yaml` in the older `root` / `structure.readme` / `structure.summary: SUMMARY.md` form, renamed back to `gitbook-docs.yaml` in 3be5f67 and rewritten to the `site.structure` form in a9ad317 (`git log -- .gitbook.yaml gitbook-docs.yaml`). The current form has no `summary` key, so nothing in the configuration names the table-of-contents file any more.
- **Dependencies:** the GitBook schema URL and the external GitBook service (see [DEPENDENCY-GRAPH.md](DEPENDENCY-GRAPH.md)).
- **Tests:** none in the repository. A one-off check while writing this set (`npx ajv-cli@5 validate --spec=draft2020` against the schema fetched 2026-12-16) reported `data.yaml valid`; that check is not in CI and is not evidence of publication.

### Documentation space

- **Path:** [`documentation/`](../../documentation/README.md), two files.
- **Responsibility:** the content of the one GitBook space. In the target state this is where books live (EI11b, architecture §7).
- **Public interface:** [`documentation/README.md`](../../documentation/README.md) has a level-1 heading "EmbeddedOS eBooks" and one sentence, "Welcome to the EmbeddedOS documentation." `documentation/SUMMARY.md:` has the heading "Table of contents" and one entry, `* [Introduction](README.md)`.
- **Internal structure:** flat; no chapters, images, assets, exercises or per-book directories.
- **Dependencies:** none on other repositories. Readers reach it through GitHub or, if connected, GitBook.
- **Tests:** none (no link, lint or table-of-contents check; see [EXECUTION-FLOW.md](EXECUTION-FLOW.md)).

```mermaid
flowchart TB
  space["documentation/ (space key: documentation)"]
  space --> page1["README.md: '# EmbeddedOS eBooks' + one sentence"]
  space --> toc["'SUMMARY.md:' '# Table of contents' + 1 entry"]
  toc -.->|"target: one entry per chapter"| books["Books moved in from the portals (EI11b), not present"]
  toc -.->|"target: versioned exercises"| ex["Exercise directories (format: EI29), not present"]
```

The diagram's dotted nodes are target.

### Repository README

- **Path:** [`README.md`](../../README.md).
- **Responsibility:** the repository's own description and the only in-repository document about its design (reconciled in [README.md](README.md#repository-local-adrs-and-design-documents)).
- **Public interface:** sections "Status" (label "Early scaffold. No book content has been published yet."), "Where it fits in EoS", "Repository layout", "Building and previewing", "Adding content" (three steps), "Contributing" and "License".
- **Internal structure:** Markdown only; the layout block lists the five files and the table-of-contents naming note.
- **Dependencies:** points to the `embeddedos-org/.github` contributing guidelines and code of conduct.
- **Tests:** none.

### Licence

- **Path:** [`LICENSE`](../../LICENSE).
- **Responsibility:** MIT licence for the repository, "Copyright (c) 2026 EmbeddedOS (EoS) Research Foundation".
- **Public interface:** the licence text; [`README.md`](../../README.md) section "License" links to this file and repeats the copyright line, not the licence text.
- **Internal structure and dependencies:** none.
- **Tests:** none.

## Extension points

- New pages under `documentation/`, added to the space's table of contents ([`README.md`](../../README.md), section "Adding content").
- New spaces: further `type: space` nodes (or `section` nodes holding spaces) under `site.structure` in [`gitbook-docs.yaml`](../../gitbook-docs.yaml), each with a unique `key` and its own `content.directory`. The schema also accepts an `openapi` map for API reference specifications; none is declared.
- Target (not present): versioned exercise directories that EoStudio can open and ebuild can reproduce (architecture §7). No format is defined for them (EI29).

## Current state

Four subsystems in five tracked files, listed above. No code, scripts, tests, assets or `.github/` directory.

## Target state (v10.2.1)

- Book content from the portals moves into spaces here, or eBooks is dropped as an EI11b co-owner (EI11b, ADR-204).
- Named maintainers and a CODEOWNERS file once OD-7 names owners (EI12).
- If exercises are added, each is pinned to an exact stack lock (EC08) or component release (EC07) so that ebuild can reproduce it (architecture §7); the exercise format gets a contract-index row or a recorded "no row needed" decision (EI29).
- Register entries F12, S2-28 and S2-29 name "eBooks/developer portal + component docs" as owner of versioned API and developer documentation. Whether that work lands in this repository (for example through the `openapi` key) or elsewhere is not decided (see Gaps).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Table of contents file is named `SUMMARY.md:` instead of `SUMMARY.md` | `documentation/SUMMARY.md:`; adoption map action "fix `SUMMARY.md`" | [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) |
| No exercise or book format is defined for the teaching path | architecture §7 teaching path; no EC row in `contract-index.csv` names eBooks | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2); EI29 ([embeddedos-stack#71](https://github.com/embeddedos-org/embeddedos-stack/issues/71)) |
| No owner recorded for any component | No `CODEOWNERS` file in this repository; OD-7 open | OD-7; EI12 ([embeddedos-stack#69](https://github.com/embeddedos-org/embeddedos-stack/issues/69)) |
| Register entries F12, S2-28 and S2-29 assign versioned API and developer documentation to "eBooks/developer portal + component docs", but nothing in eBooks implements it and neither the adoption-map role ("Books"), architecture §2 ("Long-form education") nor EI11b gives eBooks that work | `capability-register.md` rows F12, S2-28, S2-29; [`gitbook-docs.yaml`](../../gitbook-docs.yaml) declares no `openapi` key; `documentation/` holds one introduction page | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| No component-catalog cluster places the documentation space or the GitBook site; the catalog maps service family F to "ebuild/EoSim/.github" although register F12 (family F) names eBooks | `baseline/component-catalog.md` cluster table and "Mapping the 12 service families" | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
