# eBooks: Data flow

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Data objects and formats

| Object | Format | Path | Cross-repository contract |
| --- | --- | --- | --- |
| Site configuration | YAML, GitBook `gitbook-docs.yaml` schema (keys `$schema`, `site.title`, `site.structure[]`; no `version` key, so schema version 1 applies) | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) | None |
| Page content | Markdown (CommonMark headings and paragraphs; no front matter, images or includes) | [`documentation/README.md`](../../documentation/README.md) | None |
| Table of contents | Markdown bullet list of links (GitBook `SUMMARY.md` convention) | `documentation/SUMMARY.md:` | None |
| Repository description | Markdown | [`README.md`](../../README.md) | None |
| Licence | Plain text (MIT) | [`LICENSE`](../../LICENSE) | None |
| Support status shown in books (target) | Generated from receipts and component releases | Not present | EC06 test receipt, EC07 component release (via EI11b) |
| Versioned exercises (target) | Not defined | Not present | None yet; EI29 asks for a row or a "no row needed" decision |
| API reference pages (register F12 and S2-29, target) | Not defined; the GitBook schema offers an `openapi` map, which is unused | Not present | None |

The [contract index](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/contracts/contract-index.csv) has no row in which eBooks is producer or consumer.

## Flow diagram

```mermaid
flowchart LR
  author["Author"] -->|"pull request"| md["Markdown in documentation/"]
  cfg["gitbook-docs.yaml"] -->|"content.directory ./documentation"| gb["GitBook Git Sync (external, not verified)"]
  md --> gb
  md --> gh["GitHub file view"]
  gb --> reader["Reader"]
  gh --> reader
  stack["embeddedos-stack manifests and receipts (EC06, EC07)"] -.->|"target: generated status (EI11b)"| md
  comp["Component repositories: API sources"] -.->|"target: register F12, S2-29 (owner unresolved)"| md
```

Dotted edges are target.

## Flow-matrix participation

The baseline [flow matrix](https://github.com/embeddedos-org/.github/blob/docs/ecosystem-v10-2-1/docs/ecosystem/baseline/flow-matrix.csv) defines flows F01 to F34 between zones Z0 to Z6. eBooks produces and carries none of them: flows F01 to F23, F26 and F27 move device data, authority, events, maintenance or provisioning between runtime zones, and flows F24 and F25 move release candidates and signed releases, which eBooks does not have. The only row that can apply to eBooks is a forbidden flow that every repository with CI must deny:

| Flow | Source | Destination | Required authority or constraint | Negative acceptance | eBooks role |
| --- | --- | --- | --- | --- | --- |
| flow F31 | Z5 coding agent/CI identity | Z5 production signing key | DENY | attempt self-sign/self-approve rejected | Deny; not applicable today (no workflows, no signing material) |
| flow F24 | Z5 CI | Z5 independent signer | source digest, tests, role separation | unapproved candidate rejected; no key export | None; eBooks has no release candidate, tag or release |
| flow F25 | Z5 independent signer | Z6 artifact service | signed manifest and actual artifact digest | consumer verification failure | None |

Publishing education content to the public is not a row in the flow matrix; see the zone gap in [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md#gaps).

## Persistence

All content persists only as files in this Git repository. There is no database, cache or generated output committed. Rendered pages, if any, are held by the external GitBook service, which is not part of this repository.

## Provenance and evidence records produced

None. eBooks produces no ADR-205 authority record and no ADR-208 evidence receipt. Git history is the only provenance of content (for example `git log -- gitbook-docs.yaml` shows the configuration's four commits).

## Current state

Markdown and YAML files only, flowing from authors through Git to readers on GitHub; GitBook rendering is configured ([`gitbook-docs.yaml`](../../gitbook-docs.yaml)) but not verified. No flow-matrix flow passes through the repository.

## Target state (v10.2.1)

- Any status statement in a book ("supported", "tested", "verified") is generated from scope-bound receipts (EC06) and component releases (EC07), with links to `embeddedos-stack/blob/master`, and never borrowed across targets, operations or profiles (EI11b acceptance criteria, ADR-208).
- Published content never carries private paths, signing policy or vulnerability evidence (architecture §7).
- Exercises pin an exact stack lock (EC08) or component release (EC07) (architecture §7), with a contract-index decision for the exercise format (EI29).
- If register F12 and S2-29 stay with eBooks, API references are versioned and their maturity is derived from evidence, "not hand-copied capability counts" (register F12 acceptance).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No consumer row for eBooks in the contract index although EI11b, which eBooks co-owns, generates status from EC06 and EC07 | `contract-index.csv` EC06 consumers: release reviewers, embeddedos-stack, portals; EC07 consumers: embeddedos-stack, ebuild | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| No mechanism to generate status into book pages | No scripts or generator in this repository (five tracked files only) | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| No exercise format | No exercises; no contract row | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2); EI29 ([embeddedos-stack#71](https://github.com/embeddedos-org/embeddedos-stack/issues/71)) |
| No source, format or owner for the API reference data that register F12 and S2-29 assign to "eBooks/developer portal + component docs" | `capability-register.md` rows F12, S2-29; no `openapi` key in [`gitbook-docs.yaml`](../../gitbook-docs.yaml) | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
