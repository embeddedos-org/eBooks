# Adding a project

Every EoS project gets its own book under **Projects**, built from the same six-section template so the docs stay consistent and easy to navigate.

## The six sections

1. **Overview** — what it is, who it's for, where it fits in EoS, current status, and links (repo, issues).
2. **Getting started** — prerequisites, install, run, verify.
3. **Architecture** — components, data / control flow, key design decisions.
4. **Usage & API** — common tasks, public API / CLI reference, configuration.
5. **Roadmap** — now / next / later.
6. **Contributing** — local setup, tests, coding and branch conventions.

## Starter commands

Every project clones the same way:

```bash
git clone https://github.com/embeddedos-org/<project>.git
cd <project>
```

Then follow that project's own build steps on its **Getting started** page.

{% hint style="info" %}
For a large project, use one page per section; for a small one, a single page with these as headings is fine. Keep the order so every book reads the same way.
{% endhint %}
