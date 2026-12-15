# eBooks: Execution flow

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Entry points

eBooks has no executable entry point: no CLI, boot path, service or library. The only machine-read entry point is [`gitbook-docs.yaml`](../../gitbook-docs.yaml), which a GitBook Git integration would read to find the `documentation` space. Readers can also open the Markdown files directly on GitHub ([`README.md`](../../README.md), section "Building and previewing").

## Main sequence diagrams

Contribution and publication as documented in [`README.md`](../../README.md) (section "Adding content"). The GitBook steps are configured but not verified.

```mermaid
sequenceDiagram
  participant A as Author
  participant R as eBooks on GitHub
  participant M as Maintainer
  participant G as GitBook (external)
  A->>R: Open pull request with a page under documentation/ and a table-of-contents entry
  M->>R: Review and merge to master
  R-->>G: Sync through Git integration (not verified)
  G-->>A: Rendered site Embeddedos Docs (not verified)
```

## Build, test and release flow

- **Build:** none; the repository README says "This repository has no local build step".
- **Test:** none; no test files exist.
- **CI:** the repository has no `.github/workflows/` directory, so none of the allowlisted workflow files (`ci.yml`, `pr-policy.yml`, `codeql.yml`, `scorecard.yml`, `scheduled.yml`, `release.yml`, `docs.yml`, per `.github` `governance/workflows.json`) runs here.
- **Release:** no tags and no releases exist; nothing is versioned.

Target flow (diagram is target):

```mermaid
flowchart LR
  pr["Pull request"] --> guard["ci.yml: workflow guard (reusable-workflow-guard.yml)"]
  pr --> policy["pr-policy.yml: linked-issue check"]
  guard --> gate["Approval gate (reusable-approval-gate.yml)"]
  gate --> docs["docs.yml: Markdown lint, link check, table-of-contents check, claim-evidence check (EI16)"]
  docs --> merge["Merge to master"]
  merge --> publish["Publish books (channel to be decided)"]
```

## Place in the end-to-end flow

Stage 1, intent and discovery: eBooks is listed among the owning repositories as "education, currently a scaffold". It produces none of the stage-1 artifacts (detection report, doctor report, overlay preview) and none of its items is on the minimum path of any release scope. In the target state, any status it publishes depends on stage 5 receipts (EC06) and stage 7 release records, through EI11b.

## Current state

No build, test, CI or release flow exists. Publication through GitBook is configured in [`gitbook-docs.yaml`](../../gitbook-docs.yaml) and not verified.

## Target state (v10.2.1)

- Pull requests run through the allowlisted workflow files only, with CI/CD held until an approving review (`.github` `governance/workflows.json`).
- Documentation and book publishing jobs live in `docs.yml` ("book PDF ... GitHub Pages deploy" is the allowlisted purpose of `docs.yml`).
- The shared claim-evidence check in the `docs.yml` lane applies to book content (EI16, owned by `.github`).

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No CI at all: no `ci.yml` calling the workflow guard and no `docs.yml` lane for Markdown lint, link and table-of-contents checks | No `.github/workflows/` directory at 9fd0b52; `.github` `governance/workflows.json`; end-to-end stage 1 evidence lane names `docs.yml` for portal and education pages | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| Publication is not verified and no published URL is recorded | [`gitbook-docs.yaml`](../../gitbook-docs.yaml) only; repository README says rendering "depends on a GitBook integration that is not part of this repository" | EI11b ([EoStudio#150](https://github.com/embeddedos-org/EoStudio/issues/150)) |
| Table-of-contents file name blocks the documented contribution step 2 ("Add each page to the space's table of contents (`SUMMARY.md`)") | `documentation/SUMMARY.md:`; [`README.md`](../../README.md) | [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) |
