# eBooks: Execution flow

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Entry points

eBooks has no executable entry point: no CLI, boot path, service or library. The only machine-read entry point is [`gitbook-docs.yaml`](../../gitbook-docs.yaml): a GitBook Git Sync integration reads `site.structure`, finds the space `documentation` and reads the Markdown files in `./documentation` as that space's pages. Readers can also open the Markdown files directly on GitHub ([`README.md`](../../README.md), section "Building and previewing").

## Main sequence diagrams

Contribution and publication as documented in [`README.md`](../../README.md), section "Adding content" (1. add Markdown pages under `documentation/` or a new space directory listed in `gitbook-docs.yaml`; 2. add each page to the space's table of contents; 3. open a pull request). The GitBook steps are configured but not verified.

```mermaid
sequenceDiagram
  participant A as Author
  participant R as eBooks on GitHub
  participant M as Maintainer
  participant G as GitBook (external)
  A->>R: Pull request: page under documentation/ and a table-of-contents entry
  Note over R: No workflow runs (no .github/workflows/ at 9fd0b52)
  M->>R: Review and merge to master
  R-->>G: Git Sync reads gitbook-docs.yaml (not verified)
  G-->>A: Rendered site "Embeddedos Docs" (not verified)
```

## Build, test and release flow

- **Build:** none; the repository README says "This repository has no local build step".
- **Test:** none; no test files exist.
- **CI:** the repository has no `.github/workflows/` directory, so none of the allowlisted workflow files (`ci.yml`, `pr-policy.yml`, `codeql.yml`, `scorecard.yml`, `scheduled.yml`, `release.yml`, `docs.yml`, per `.github` `governance/workflows.json`) runs here. The allowlisted purpose of `docs.yml` is "Documentation and media: book PDF, promo video, GitHub Pages deploy."
- **Release:** no tags and no releases exist (`git ls-remote --tags origin` and `gh release list` return nothing); nothing is versioned.
- **Commands a contributor can run today:** none are defined by the repository. A one-off schema check of [`gitbook-docs.yaml`](../../gitbook-docs.yaml) (`npx ajv-cli@5 validate --spec=draft2020 -s <schema> -d gitbook-docs.yaml`) passed while this set was written; it is not a repository command.

Target flow (diagram is target):

```mermaid
flowchart LR
  pr["Pull request"] --> guard["ci.yml: workflow guard (reusable-workflow-guard.yml)"]
  pr --> policy["pr-policy.yml: linked-issue check"]
  guard --> gate["Approval gate (reusable-approval-gate.yml)"]
  gate --> docs["docs.yml: GitBook schema, Markdown lint, link, table-of-contents and claim-evidence checks (EI16)"]
  docs --> merge["Merge to master"]
  merge --> publish["Publish books (channel to be decided, EI11b)"]
```

## Place in the end-to-end flow

Stage 1, intent and discovery: eBooks is listed among the owning repositories as "education, currently a scaffold". It produces none of the stage-1 artifacts (detection report, doctor report, overlay preview) and none of its items is on the minimum path of any release scope. Stage 12 lists "public claims generated from evidence" as an output and EI11b at G6; in the target state any status eBooks publishes depends on stage 5 receipts (EC06) and stage 7 release records, through EI11b.

| Design diagram | Place of eBooks | Status |
| --- | --- | --- |
| `diagrams/05-build-dag.mmd` (build DAG) | None. eBooks has no resolve, firmware, OS, model or CAD node, and no artifact enters VERIFY or REL. A future `docs.yml` book PDF would not be a node of this DAG | not applicable |
| `diagrams/07-update-feedback.mmd` (update and feedback loop) | Only the ISSUE node ("Triage + issue + org ADR + change-impact analysis") applies, through issues such as [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) and [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2). There is no plan, staging, trial or commit step for content | not applicable beyond issue triage |
| `diagrams/08-qualification-lanes.mmd` (qualification lanes) | Lane E0, "G0: inventory, contracts, ownership, security track EI15, claims EI16". Register F12, S2-28 and S2-29 also sit at gate G0. eBooks has no part in E1 to E5 or in the EB:B lanes | partial (scaffold label only) |

```mermaid
flowchart LR
  E0["Lane E0 (G0): inventory EI01, owners OD-7, claims EI16"] --> eb["eBooks today: scaffold label in README.md"]
  E0 -.->|"target"| f12["Register F12, S2-28, S2-29 at G0: owner to be reconciled"]
  P11["EI11a"] -.-> G6["G6: EI11b reference-product publishing"]
  G6 -.->|"target, only if books move in"| eb
```

## Current state

No build, test, CI or release flow exists. Publication through GitBook is configured in [`gitbook-docs.yaml`](../../gitbook-docs.yaml) and not verified.

## Target state (v10.2.1)

- Pull requests run through the allowlisted workflow files only, with CI/CD held until an approving review (`.github` `governance/workflows.json`).
- Documentation and book publishing jobs live in `docs.yml`.
- The shared claim-evidence check in the `docs.yml` lane applies to book content (EI16, owned by `.github`).
- Content that states support status is regenerated when EC06 receipts or EC07 releases change (EI11b).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No CI at all: no `ci.yml` calling the workflow guard and no `docs.yml` lane for Markdown lint, link and table-of-contents checks | No `.github/workflows/` directory at 9fd0b52; `.github` `governance/workflows.json`; end-to-end stage 1 evidence lane names `docs.yml` for portal pages only | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| Publication is not verified and no published URL is recorded | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) only; repository README says rendering "depends on a GitBook integration that is not part of this repository" | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| Table-of-contents file name blocks the documented contribution step 2 ("Add each page to the space's table of contents (`SUMMARY.md`)") | `documentation/SUMMARY.md:`; [`README.md`](../../README.md) | [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) |
| ADR-204 names eBooks as conditional co-owner of EI11a content, which the EI11a backlog entry does not list, so the lane EI11a to G6 has no eBooks step | ADR-204 ratification table; `ecosystem-backlog.yaml` EI11a `owner_repo` (ebuild, EoStudio) | tracked in [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
