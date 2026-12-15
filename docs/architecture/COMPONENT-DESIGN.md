# eBooks: Component design

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Component table

| Name | Path | Responsibility | Owner |
| --- | --- | --- | --- |
| GitBook site configuration | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) | Declares the site "Embeddedos Docs" and one default space, `documentation`, read from `./documentation` | Not named (OD-7) |
| Documentation space introduction | [`documentation/README.md`](../../documentation/README.md) | Introduction page ("Welcome to the EmbeddedOS documentation.") | Not named (OD-7) |
| Space table of contents | `documentation/SUMMARY.md:` | One entry, "Introduction", pointing to `README.md`; the trailing colon in the file name means GitBook may not treat it as `SUMMARY.md` | Not named (OD-7) |
| Repository README | [`README.md`](../../README.md) | Status label, layout, contribution steps | Not named (OD-7) |
| Licence | [`LICENSE`](../../LICENSE) | MIT, copyright EmbeddedOS (EoS) Research Foundation | Not named (OD-7) |

## Public interfaces

- The GitBook configuration schema referenced by `$schema: https://api.gitbook.com/gitbook-docs.yaml` in [`gitbook-docs.yaml`](../../gitbook-docs.yaml). This is the only machine-read interface.
- The Markdown files under `documentation/`, read by GitBook (when connected) and by readers on GitHub.

No library, CLI, API or contract (EC01 to EC19) is exposed.

## Component diagram

```mermaid
flowchart LR
  cfg["gitbook-docs.yaml (site: Embeddedos Docs)"] -->|"space key: documentation"| dir["documentation/"]
  dir --> intro["README.md (introduction)"]
  dir --> toc["SUMMARY.md: (table of contents, misnamed)"]
  toc -->|"Introduction"| intro
```

## Extension points

- New pages under `documentation/`, added to the space's table of contents ([`README.md`](../../README.md), section "Adding content").
- New spaces, each a directory listed under `site.structure` in [`gitbook-docs.yaml`](../../gitbook-docs.yaml).
- Target (not present): versioned exercise directories that EoStudio can open and ebuild can reproduce (architecture §7). No format is defined for them.

## Current state

Five tracked files, listed in the component table. No code, no scripts, no tests, no `.github/` directory.

## Target state (v10.2.1)

- Book content from the portals moves into spaces here, or eBooks is dropped as an EI11b co-owner (EI11b, ADR-204).
- Named maintainers and a CODEOWNERS file once OD-7 names owners.
- If exercises are added, each is pinned to an exact stack or component version so that ebuild can reproduce it (architecture §7; EC08 stack lock is the organisation pinning mechanism).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Table of contents file is named `SUMMARY.md:` instead of `SUMMARY.md` | `documentation/SUMMARY.md:`; adoption map action "fix `SUMMARY.md`" | [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) |
| No exercise or book format is defined for the teaching path (versioned exercises opened by EoStudio, reproduced by ebuild, run by EoSim); the design is silent on the format and on who owns it | architecture §7 teaching path; no EC row in `contract-index.csv` names eBooks | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| No owner recorded for any component | No `CODEOWNERS` file in this repository; OD-7 open | OD-7; EI12 ([embeddedos-stack#69](https://github.com/embeddedos-org/embeddedos-stack/issues/69)) |
