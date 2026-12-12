# eBooks

eBooks from Embedded Operating Systems Research Foundation.

This repository is meant to hold books and long-form documentation from the
EmbeddedOS (EoS) Research Foundation. It is set up as a GitBook source.

## Status

**Early scaffold. No book content has been published yet.**

What the repository contains today:

- A GitBook site configuration (`gitbook-docs.yaml`).
- A `documentation/` space with a short introduction page
  (`documentation/README.md`) and a one-entry table of contents.

No chapters, build scripts or tests exist yet. Planned content will be added
here as it is written.

## Where it fits in EoS

The EoS design work proposes placing eBooks in the organization and public tier
(together with the `.github` profile and the website repositories). It is a
documentation repository for education material. It contains no runtime code.

## Repository layout

```
.
├── gitbook-docs.yaml      # GitBook site config: one space, "Documentation", from ./documentation
├── documentation/
│   ├── README.md          # Introduction page of the Documentation space
│   └── SUMMARY.md:        # Table of contents (see note below)
├── LICENSE                # MIT
└── README.md              # This file
```

Note: the table-of-contents file is currently named `SUMMARY.md:` (with a trailing
colon). GitBook looks for a file named `SUMMARY.md`, so it may not pick this file
up until it is renamed.

## Building and previewing

This repository has no local build step. `gitbook-docs.yaml` defines a GitBook
site titled "Embeddedos Docs" with a single default space, "Documentation", whose
content comes from `./documentation`. Rendering depends on a GitBook integration
that is not part of this repository. Until that is set up, read the Markdown
files directly on GitHub.

## Adding content

1. Add Markdown pages under `documentation/` (or a new space directory listed in
   `gitbook-docs.yaml`).
2. Add each page to the space's table of contents (`SUMMARY.md`).
3. Open a pull request.

## Contributing

This repository has no `CONTRIBUTING.md` of its own. The organization-wide
contributing guidelines and code of conduct in the `embeddedos-org/.github`
repository apply.

## License

MIT License. See [LICENSE](LICENSE).

Copyright (c) 2026 EmbeddedOS (EoS) Research Foundation.
