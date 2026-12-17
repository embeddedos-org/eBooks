# eBooks: Error handling

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Error model and codes

eBooks runs no code, so it defines no error types or codes. Its failure modes are configuration, content and publication failures.

### Configuration errors (GitBook schema)

The only machine-checked file is [`gitbook-docs.yaml`](../../gitbook-docs.yaml). The schema it references (`https://api.gitbook.com/gitbook-docs.yaml`, fetched 2026-12-16, not pinned) lists "Rules checked on import — a violation fails the sync, naming the offending node". The rules that the current one-space file could break when edited are:

| Rule in the schema | Current file | Effect of a violation |
| --- | --- | --- |
| `site`, `site.title` (at least one character) and `site.structure` are required | `title: Embeddedos Docs`; one structure node | Sync fails |
| A space node requires `type`, `key`, `title`, `path` and `content`, and `content` requires `directory` | All present | Sync fails |
| Every `key` is unique across the file | One key, `documentation` | Sync fails, naming the node |
| A site without sections marks exactly one top-level space `default: true` | `default: true` on the one space | Sync fails |
| `content.directory` may not contain `..` segments | `./documentation` | Path rejected |
| `path` is 1 to 100 characters | `documentation` | Sync fails |

### Content and publication failures

| Failure | How it shows | Detected today by |
| --- | --- | --- |
| Table of contents not recognised | Pages missing from the GitBook navigation | Nothing automated; noted in [`README.md`](../../README.md) for `documentation/SUMMARY.md:`. The current configuration has no `summary` key (see [COMPONENT-DESIGN.md](COMPONENT-DESIGN.md#gitbook-site-configuration)), so how GitBook orders pages for this space is not verified |
| Invalid GitBook configuration | Sync fails with the rule above | Nothing in this repository; GitBook service only |
| Broken link or missing page | Dead link for readers | Nothing automated |
| Status statement without evidence | Reader is told something is supported or tested without a receipt | Nothing automated (target: EI16 claim-evidence check) |

```mermaid
flowchart TD
  edit["Edit to gitbook-docs.yaml or documentation/"] --> ci{"Repository check?"}
  ci -->|"none today"| merge["Merged to master"]
  merge --> sync{"GitBook import rules pass?"}
  sync -->|"yes"| live["Rendered (not verified)"]
  sync -->|"no"| fail["Sync fails, naming the node; site unchanged (behaviour of the external service, not verified)"]
```

## Timeouts and retries

None in this repository. Any retry of a GitBook sync is behaviour of the external service and is not described here.

## Pass, fail and not run

eBooks has no checks, so every check named in the target state is **not run** today. Under ADR-208, a check that did not run, timed out or is a stub is never reported as a pass. A book that states a target is supported must cite a receipt whose result is pass for that exact target, operation, artifact and profile (ADR-208, EC06; never borrowed across targets, operations or profiles, see [DATA-FLOW.md](DATA-FLOW.md#target-state-v1021) and [SECURITY-ARCHITECTURE.md](SECURITY-ARCHITECTURE.md)); a skipped or unavailable run is shown as not run or blocked, not as supported.

```mermaid
flowchart TD
  claim["Status statement in a book"] --> rec{"Receipt (EC06) for the exact target, operation, artifact and profile?"}
  rec -->|"result: pass"| show["Show as verified, with link"]
  rec -->|"fail / blocked / unsupported"| failr["Show the actual result"]
  rec -->|"pass, but a different artifact or profile"| nr["Show as not run or not verified"]
  rec -->|"none / timeout / stub / not run"| nr
```

The diagram is target.

## Recovery and rollback

Content is recovered by reverting the offending commit in Git; there is no other state. Rollback of rendered pages depends on the external GitBook service and is not verified.

## Logging

None in this repository. Git history is the only record of content changes.

## Current state

No automated detection of any failure mode listed above; the only recorded known issue is the table-of-contents file name, noted in [`README.md`](../../README.md). The current [`gitbook-docs.yaml`](../../gitbook-docs.yaml) satisfies the schema (one-off check, see [EXECUTION-FLOW.md](EXECUTION-FLOW.md#build-test-and-release-flow)).

## Target state (v10.2.1)

- Schema, Markdown lint, link and table-of-contents checks run in the allowlisted `docs.yml` lane, and their result is pass, fail or not run, never an implicit pass (ADR-208).
- Book status statements follow the ADR-208 result vocabulary (pass, fail, blocked, not run, unsupported, cancelled), carried in EC06 receipts, through EI11b.

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No automated content or configuration check, so every failure mode above is undetected until a reader reports it or a sync fails | No `.github/workflows/` directory at 9fd0b52 | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| Known table-of-contents defect remains on `master` | `documentation/SUMMARY.md:`; [`README.md`](../../README.md) note | [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) |
