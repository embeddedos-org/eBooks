# eBooks: Error handling

- Status: Proposed
- Last verified against: master at 9fd0b52
- Organisation design: EoS v10.2.1 (`.github/docs/ecosystem/`)

## Error model and codes

eBooks runs no code, so it has no error codes. Its failure modes are content and publication failures:

| Failure | How it shows | Detected today by |
| --- | --- | --- |
| Table of contents not recognised | Pages missing from the GitBook navigation | Nothing automated; noted in [`README.md`](../../README.md) for `documentation/SUMMARY.md:` |
| Invalid GitBook configuration | GitBook sync fails | Nothing in this repository; GitBook service only |
| Broken link or missing page | Dead link for readers | Nothing automated |
| Status statement without evidence | Reader is told something is supported or tested without a receipt | Nothing automated (target: EI16 claim-evidence check) |

## Timeouts and retries

None in this repository. Any retry of a GitBook sync is behaviour of the external service and is not described here.

## Pass, fail and not run

eBooks has no checks, so every check named in the target state is **not run** today. Under ADR-208, a check that did not run, timed out or is a stub is never reported as a pass. A book that states a target is supported must cite a receipt whose result is pass for that exact target, operation and artifact (ADR-208, EC06); a skipped or unavailable run is shown as not run or blocked, not as supported.

```mermaid
flowchart TD
  claim["Status statement in a book"] --> rec{"Receipt (EC06) for exact target and operation?"}
  rec -->|"result: pass"| show["Show as verified, with link"]
  rec -->|"fail / blocked / unsupported"| fail["Show the actual result"]
  rec -->|"none / timeout / stub / not run"| nr["Show as not run or not verified"]
```

The diagram is target.

## Recovery and rollback

Content is recovered by reverting the offending commit in Git; there is no other state. Rollback of rendered pages depends on the external GitBook service and is not verified.

## Logging

None in this repository. Git history is the only record of content changes.

## Current state

No automated detection of any failure mode listed above; the only recorded known issue is the table-of-contents file name, noted in [`README.md`](../../README.md).

## Target state (v10.2.1)

- Markdown lint, link and table-of-contents checks run in the allowlisted `docs.yml` lane, and their result is pass, fail or not run, never an implicit pass (ADR-208).
- Book status statements follow the EC06 result vocabulary (pass, fail, blocked, not run, unsupported, cancelled) through EI11b.

## Gaps

| Gap | Evidence | Tracked by |
| --- | --- | --- |
| No automated content check, so every failure mode above is undetected until a reader reports it | No `.github/workflows/` directory at 9fd0b52 | [eBooks#2](https://github.com/embeddedos-org/eBooks/issues/2) |
| Known table-of-contents defect remains on `master` | `documentation/SUMMARY.md:`; [`README.md`](../../README.md) note | [eBooks#1](https://github.com/embeddedos-org/eBooks/issues/1) |
