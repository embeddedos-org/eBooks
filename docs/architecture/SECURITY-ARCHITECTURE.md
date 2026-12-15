# eBooks: Security architecture

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

Open security findings are tracked through private security advisories (backlog item EI15); this document does not describe them.

## Assets

| Asset | Path | Why it matters |
| --- | --- | --- |
| Book and page source | [`documentation/`](../../documentation/README.md) | Readers rely on it as foundation-authored education |
| Site configuration | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) | Decides which directory is published and under which title |
| Licence and attribution | [`LICENSE`](../../LICENSE) | Defines reuse terms and the rights holder |
| Status labels and claims | [`README.md`](../../README.md) | Readers use them to judge maturity; ADR-208 forbids unsupported claims |

## Trust boundaries and zones

ADR-207 defines seven trust zones, Z0 to Z6, for runtime and engineering systems. eBooks contains no runtime component, so it places nothing in Z0 to Z4. Its content is authored and reviewed through GitHub pull requests and, when rendered, leaves the organisation through an external GitBook service.

```mermaid
flowchart LR
  subgraph contrib["Contributors (untrusted until reviewed)"]
    author["Author fork or branch"]
  end
  subgraph org["embeddedos-org (GitHub)"]
    repo["eBooks master"]
    dotgithub[".github rules and ADRs"]
  end
  subgraph ext["External service"]
    gitbook["GitBook rendering"]
  end
  readers["Public readers"]
  author -->|"pull request, review"| repo
  dotgithub -.->|"governs"| repo
  repo -->|"Git integration (not verified)"| gitbook
  gitbook --> readers
  repo --> readers
```

Boundaries: contributor to repository (review and merge); repository to external rendering service; published content to the public.

## Identities, keys and signing

eBooks holds no keys, certificates or signing material, and no file in it performs signing (five tracked files, none executable). Under ADR-205, release signing belongs to the release signer under `.github` release rules; education and portal content holds no runtime or signing authority (end-to-end stage 1, "Do not").

## Supply-chain controls

eBooks has no package dependencies and vendors no third-party content. Its only external reference is the GitBook configuration schema URL in [`gitbook-docs.yaml`](../../gitbook-docs.yaml).

## Controls present today

| Control | Evidence |
| --- | --- |
| Content is plain Markdown and YAML; no executable code is tracked | Tracked files: `README.md`, `LICENSE`, `gitbook-docs.yaml`, `documentation/README.md`, `documentation/SUMMARY.md:` |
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
- Components with open private security findings cannot enter a profile until those findings are fixed or owner-accepted (EI15).

## Current state

A public documentation scaffold with no runtime, keys or dependencies; the controls present are listed above with their paths.

## Target state (v10.2.1)

The controls in "Controls the design requires" apply to eBooks as a documentation repository in the EoS Ecosystem family (ADR-204 reference, ADR-205, ADR-207, ADR-208).

## Gaps

Only gaps that are not security findings are listed.

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| Publication channel undefined in the design: GitBook (this repository) versus the portals, and who administers the publishing integration | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) targets GitBook; architecture §7 and end-to-end stage 1 place books on the portals | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| No named owner or backup for this repository | No `CODEOWNERS` file; OD-7 open | OD-7; EI12 ([embeddedos-stack#69](https://github.com/embeddedos-org/embeddedos-stack/issues/69)) |
