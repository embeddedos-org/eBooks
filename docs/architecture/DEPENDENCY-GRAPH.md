# eBooks: Dependency graph

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Build and runtime dependencies

| Dependency | Kind | Version pin | Where pinned |
| --- | --- | --- | --- |
| GitBook `gitbook-docs.yaml` schema | Configuration schema | Unversioned URL `https://api.gitbook.com/gitbook-docs.yaml` | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) |
| GitBook service and its Git integration | External rendering service | Not pinned; integration is outside this repository | Not applicable |

There is no package manifest, lock file or toolchain file (no `package.json`, `requirements.txt`, `Makefile` or similar at 9fd0b52).

## Organisation repositories consumed and consuming

| Repository | Direction | Basis |
| --- | --- | --- |
| `.github` | Consumed: organisation contributing guidelines, code of conduct, ADR register | [`README.md`](../../README.md), section "Contributing" |
| `www.embeddedos.org`, embeddedos-org.github.io | Neighbours: hold the books today | architecture §2; EI11b |
| EoStudio | Co-owner of EI11b (lead issue [EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) | Backlog |
| embeddedos-stack | Target source of generated status | EI11b acceptance criteria |
| EoStudio, ebuild, EoSim | Target consumers of versioned exercises | architecture §7 teaching path |

The design package names no repository that consumes eBooks. Whether any other repository links to or pulls content from eBooks was not verified.

## Dependency diagram

```mermaid
graph LR
  ebooks["eBooks"] --> gbschema["GitBook config schema (unpinned)"]
  ebooks -.->|"rendered by, not verified"| gbsvc["GitBook service"]
  ebooks --> dotgithub[".github (contributing, ADRs)"]
  stack["embeddedos-stack"] -.->|"target: status data (EI11b)"| ebooks
  ebooks -.->|"target: exercises"| studio["EoStudio / ebuild / EoSim"]
```

## Licence notes

Repository licence: MIT ([`LICENSE`](../../LICENSE)). No third-party content is vendored. When books move in from the portals, each book's licence and rights holder must be recorded before it is published here (target; compare the "reviewed redistributable template" rule of ADR-204 Journey B).

## Current state

No build or runtime dependencies beyond the GitBook schema reference in [`gitbook-docs.yaml`](../../gitbook-docs.yaml).

## Target state (v10.2.1)

- Exercises, if added, pin the exact stack lock (EC08) or component release (EC07) they teach against, so ebuild reproduces them (architecture §7).
- eBooks is listed in the single organisation inventory (EI01, OD-1).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| eBooks is absent from the organisation inventory | `.github` `governance/repositories.json` (26 entries, no eBooks); OD-1 recommends adding it | EI01 ([embeddedos-stack#66](https://github.com/embeddedos-org/embeddedos-stack/issues/66)) |
| Per-book licence and rights recording is not defined for books moving in from the portals | [`LICENSE`](../../LICENSE) covers the repository only; EI11b does not mention content rights | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
