# eBooks: Security architecture

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

Open security findings are tracked through private security advisories (backlog item EI15); this document does not describe them.

## Assets

| Asset | Path | Why it matters |
| --- | --- | --- |
| Book and page source | [`documentation/`](../../documentation/README.md) | Readers rely on it as foundation-authored education |
| Site configuration | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) | Decides which directory is published (`content.directory`) and under which title |
| Licence and attribution | [`LICENSE`](../../LICENSE) | Defines reuse terms and the rights holder |
| Status labels and claims | [`README.md`](../../README.md) | Readers use them to judge maturity; ADR-208 forbids unsupported claims |

## Trust boundaries and zones

ADR-207 defines seven trust zones: Z0 device controller and protection, Z1 trust and audit, Z2 restricted local services, Z3 inference, agents and third-party code, Z4 maintenance, factory and repair, Z5 engineering and CI, Z6 site, fleet and cloud administration. Diagrams `diagrams/04-hardware-authorization.mmd` and `diagrams/06-runtime.mmd` show the runtime and hardware-authorization zones; eBooks appears in neither.

| Zone | eBooks part | Basis |
| --- | --- | --- |
| Z0 to Z4, Z6 | None | No runtime, device, maintenance or fleet component (five tracked files, none executable) |
| Z5 engineering and CI | Closest fit for authoring and review on GitHub, and for any future CI. This is an inference by this set, not a placement made by the design | architecture §5.3 Z5 row ("Engineering, editor, CI and lab") |
| Publication to the public through an external service | No zone in the design | EI30 lists "the website and portals" but not eBooks (gap) |

```mermaid
flowchart LR
  subgraph contrib["Contributors (untrusted until reviewed)"]
    author["Author fork or branch"]
  end
  subgraph z5["Z5 engineering and CI (closest fit, inferred)"]
    repo["eBooks master"]
    dotgithub[".github rules and ADRs"]
  end
  subgraph ext["External service (no zone in the design)"]
    gitbook["GitBook rendering"]
  end
  readers["Public readers"]
  author -->|"pull request, review"| repo
  dotgithub -.->|"governs"| repo
  repo -->|"Git Sync (not verified)"| gitbook
  gitbook --> readers
  repo --> readers
```

Boundaries: contributor to repository (review and merge); repository to external rendering service; published content to the public.

## Identities, keys and signing

eBooks holds no keys, certificates or signing material, and no file in it performs signing (five tracked files, none executable). Under ADR-205, release signing belongs to the release signer under `.github` release rules; education and portal content holds no runtime or signing authority (end-to-end stage 1, "Do not let a website hold any runtime or signing authority").

## Supply-chain controls

eBooks has no package dependencies and vendors no third-party content. Its only external reference is the GitBook configuration schema URL in [`gitbook-docs.yaml`](../../gitbook-docs.yaml).

## Controls present today

| Control | Evidence |
| --- | --- |
| Content is plain Markdown and YAML; no executable code is tracked | Tracked files: `README.md`, `LICENSE`, `gitbook-docs.yaml`, `documentation/README.md`, `documentation/SUMMARY.md:` |
| The published directory is bounded to one repository directory | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) `content.directory: ./documentation` |
| Explicit licence and rights holder | [`LICENSE`](../../LICENSE) |
| Maturity label that avoids over-claiming ("Early scaffold. No book content has been published yet.") | [`README.md`](../../README.md) |
| Organisation contributing guidelines and code of conduct apply | [`README.md`](../../README.md), section "Contributing" (the rules themselves live in `.github`) |

Repository settings such as branch protection are not recorded in this repository and were not verified.

## Controls the design requires

- Only the allowlisted workflow files may run CI, and pull-request CI/CD waits for an approving review (`.github` `governance/workflows.json`).
- Published content never carries private paths, signing policy or vulnerability evidence, and separates research candidates from verified combinations (architecture §7).
- No education or website surface holds runtime or signing authority (end-to-end stage 1; ADR-205).
- Status statements are generated from scope-bound evidence and never borrowed across targets or profiles (ADR-208, EI11b, EI16).
- Named owners and backups per repository (OD-7).
- A component enters a profile only after it passes the G0 admission checks (diagram 08 node `E0`).

Forbidden flows from the baseline flow matrix (ADR-207). Each is a required control wherever the named zone exists; for eBooks only flow F31 can arise, and only once CI is added.

| Flow | Forbidden path | Required negative acceptance | Applies to eBooks |
| --- | --- | --- | --- |
| flow F28 | Z3 any to Z0 output or driver | direct access negative test | No; no Z3 or Z0 part |
| flow F29 | Z3 any to Z1 key export or audit delete | no raw keys or audit deletion | No; no Z3 or Z1 part |
| flow F30 | Z2 ordinary or Z3 any to Z4 activation or slot write | no maintenance access without separate role | No; no Z2, Z3 or Z4 part |
| flow F31 | Z5 coding agent or CI identity to Z5 production signing key | attempt self-sign or self-approve rejected | Yes, once any workflow or automation identity is added: it gets no signing key and cannot approve its own changes |
| flow F32 | Z6 cloud or fleet to Z0 actuator | remote command bypass fails | No; no Z6 or Z0 part |
| flow F33 | Z3 model worker to arbitrary network or device node | sandbox negative test | No; no model worker |
| flow F34 | MQTT any topic to Z0 raw actuation | broker ACK or retained command is not permission | No; no MQTT or Z0 part |

## Current state

A public documentation scaffold with no runtime, keys or dependencies; the controls present are listed above with their paths. No forbidden flow can arise today because the repository has no workflow, automation identity or runtime part.

## Target state (v10.2.1)

The controls in "Controls the design requires" apply to eBooks as a documentation repository in the EoS Ecosystem family (ADR-204 reference, ADR-205, ADR-207, ADR-208), including the flow F31 denial when CI is added.

## Gaps

Only gaps that are not security findings are listed.

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Publication channel undefined in the design: GitBook (this repository) versus the portals, and who administers the publishing integration | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) targets GitBook; architecture §7 and end-to-end stage 1 place books on the portals | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| No named owner or backup for this repository | No `CODEOWNERS` file; OD-7 open | OD-7; EI12 ([embeddedos-stack#69](https://github.com/embeddedos-org/embeddedos-stack/issues/69)) |
| eBooks authoring and its external publication have no trust-zone placement or "outside every profile" statement; EI30 covers the website and portals but not eBooks, and the flow matrix has no row for publishing education content | ADR-207; architecture §5.3; EI30 acceptance criteria; `baseline/flow-matrix.csv` | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
