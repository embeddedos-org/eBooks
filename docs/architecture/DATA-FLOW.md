# eBooks: Data flow

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Data objects and formats

| Object | Format | Path | Cross-repository contract |
| --- | --- | --- | --- |
| Site configuration | YAML, GitBook `gitbook-docs.yaml` schema | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) | None |
| Page content | Markdown | [`documentation/README.md`](../../documentation/README.md) | None |
| Table of contents | Markdown list (GitBook `SUMMARY.md` convention) | `documentation/SUMMARY.md:` | None |
| Support status shown in books (target) | Generated from receipts and component releases | Not present | EC06 test receipt, EC07 component release (via EI11b) |

The [contract index](https://github.com/embeddedos-org/.github/blob/master/docs/ecosystem/contracts/contract-index.csv) has no row in which eBooks is producer or consumer.

## Flow diagram

```mermaid
flowchart LR
  author["Author"] -->|"pull request"| md["Markdown in documentation/"]
  cfg["gitbook-docs.yaml"] --> gb["GitBook rendering (external, not verified)"]
  md --> gb
  md --> gh["GitHub file view"]
  gb --> reader["Reader"]
  gh --> reader
  stack["embeddedos-stack manifests and receipts (EC06, EC07)"] -.->|"target: generated status (EI11b)"| md
```

## Persistence

All content persists only as files in this Git repository. There is no database, cache or generated output committed. Rendered pages, if any, are held by the external GitBook service, which is not part of this repository.

## Provenance and evidence records produced

None. eBooks produces no ADR-205 authority record and no ADR-208 evidence receipt. Git history is the only provenance of content.

## Current state

Markdown and YAML files only, flowing from authors through Git to readers on GitHub; GitBook rendering is configured ([`gitbook-docs.yaml`](../../gitbook-docs.yaml)) but not verified.

## Target state (v10.2.1)

- Any status statement in a book ("supported", "tested", "verified") is generated from scope-bound receipts (EC06) and component releases (EC07), with links to `embeddedos-stack/blob/master`, and never borrowed across targets, operations or profiles (EI11b acceptance criteria, ADR-208).
- Published content never carries private paths, signing policy or vulnerability evidence (architecture §7).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No consumer row for eBooks in the contract index although EI11b, which eBooks co-owns, generates status from EC06 and EC07 | `contract-index.csv` EC06 consumers: release reviewers, embeddedos-stack, portals; EC07 consumers: embeddedos-stack, ebuild | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| No mechanism to generate status into book pages | No scripts or generator in this repository (five tracked files only) | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
