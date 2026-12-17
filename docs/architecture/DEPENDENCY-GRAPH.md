# eBooks: Dependency graph

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Build and runtime dependencies

| Dependency | Kind | Version pin | Where pinned |
| --- | --- | --- | --- |
| GitBook `gitbook-docs.yaml` schema | Configuration schema | Unversioned URL `https://api.gitbook.com/gitbook-docs.yaml`; the file sets no `version` key, which the schema defines as version 1 (`enum: [1]`, "absence means v1") | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) line 1 (`$schema`) |
| GitBook service and its Git Sync integration | External rendering service | Not pinned; integration is outside this repository | Not applicable |

There is no package manifest, lock file or toolchain file (no `package.json`, `requirements.txt`, `Makefile` or similar at 9fd0b52; `git ls-tree -r 9fd0b52` lists five files). No component is vendored, and no submodule exists.

## Organisation repositories consumed and consuming

| Repository | Direction | Basis |
| --- | --- | --- |
| `.github` | Consumed: organisation contributing guidelines, code of conduct, ADR register, workflow allowlist | [`README.md`](../../README.md), section "Contributing"; `governance/workflows.json` |
| `www.embeddedos.org`, embeddedos-org.github.io | Neighbours: hold the books today | architecture §2; EI11b |
| EoStudio | Co-owner of EI11b (lead issue [EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) | Backlog |
| embeddedos-stack | Target source of generated status (EC06, EC07 via manifests and receipts) and of stack locks for exercises (EC08) | EI11b acceptance criteria; architecture §7 |
| EoStudio, ebuild, EoSim | Target consumers of versioned exercises | architecture §7 teaching path |
| Component repositories | Target source of API references if register F12 and S2-29 stay with eBooks ("eBooks/developer portal + component docs") | `capability-register.md` rows F12, S2-29 |

The design package names no repository that consumes eBooks. Whether any other repository links to or pulls content from eBooks was not verified.

## Dependency diagram

```mermaid
graph LR
  ebooks["eBooks"] --> gbschema["GitBook config schema (unpinned URL, implicit version 1)"]
  ebooks -.->|"rendered by, not verified"| gbsvc["GitBook service"]
  ebooks --> dotgithub[".github (contributing, ADRs, workflow allowlist)"]
  stack["embeddedos-stack"] -.->|"target: status data (EI11b), locks (EC08)"| ebooks
  comps["Component repositories"] -.->|"target: API references (register F12, S2-29)"| ebooks
  ebooks -.->|"target: exercises"| studio["EoStudio / ebuild / EoSim"]
```

## Licence notes

Repository licence: MIT ([`LICENSE`](../../LICENSE)), restated in [`README.md`](../../README.md) section "License". No third-party content is vendored. When books move in from the portals, each book's licence and rights holder must be recorded before it is published here (target; compare the "reviewed redistributable template" rule of ADR-204 Journey B).

## Current state

There is no local build toolchain in this repository. The only declared build-time
dependency is the GitBook schema referenced by [`gitbook-docs.yaml`](../../gitbook-docs.yaml).
Rendering is not local: where a Git Sync integration is connected, producing the
published pages depends on the external GitBook service listed above. That
dependency is outside this repository and is not verified here.

## Target state (v10.2.1)

- Exercises, if added, pin the exact stack lock (EC08) or component release (EC07) they teach against, so ebuild reproduces them (architecture §7).
- eBooks is listed in the single organisation inventory (EI01, OD-1).
- If the schema check moves into `docs.yml`, the schema version it validates against is pinned in that job (ADR-208; EC06 minimum semantics include the executable or tool version).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| eBooks is absent from the organisation inventory | `.github` `governance/repositories.json` (26 entries, no eBooks); OD-1 recommends adding it | EI01 ([embeddedos-stack#66](https://github.com/embeddedos-org/embeddedos-stack/issues/66)) |
| Per-book licence and rights recording is not defined for books moving in from the portals | [`LICENSE`](../../LICENSE) covers the repository only; EI11b does not mention content rights | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| Register F12 and S2-29 imply a dependency from eBooks on component API sources that no backlog item, catalog cluster or contract describes | `capability-register.md` rows F12, S2-29; `baseline/component-catalog.md` | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
