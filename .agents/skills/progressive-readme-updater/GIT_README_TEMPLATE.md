# GIT_README_TEMPLATE

Canonical outline for a project `README.md`. This file defines **section order** and **anchors**
only — it deliberately stays thin. The outline/formatting/examples for each section live in a
dedicated file under [`references/`](references/) and are pulled **on demand** by the
`progressive-readme-updater` skill, so the agent never loads more than the one section it needs.

## Section index (routing)

Sections appear in a README in this order. The "Reference" column is the file to read when a
request targets that section.

| Order | Section heading            | Anchor                  | Reference file                                              |
|-------|----------------------------|-------------------------|------------------------------------------------------------|
| 0     | Title + badges             | (top of file)           | [`references/badges.md`](references/badges.md)             |
| 1     | One-line description        | (under title)           | — (free prose)                                             |
| 2     | Table of Contents           | `#table-of-contents`    | maintained automatically by the skill                      |
| 3     | `## Installation`           | `#installation`         | [`references/installation.md`](references/installation.md) |
| 4     | `## Environment Setup`      | `#environment-setup`    | `references/environment-{python,node,java}.md`             |
| 5     | `## Usage`                  | `#usage`                | [`references/usage.md`](references/usage.md)               |
| 6     | `## CI / GitHub Actions`    | `#ci--github-actions`   | [`references/github-actions.md`](references/github-actions.md) |
| 7     | `## Contributing`           | `#contributing`         | — (free prose)                                             |
| 8     | `## License`                | `#license`              | — (free prose)                                             |

When inserting a new section, place it so the README stays in this order. When a section already
exists, replace only its body and leave its position fixed.

## Skeleton

A fresh README assembled from the canon looks like this (each `<!-- … -->` block is filled from
the matching reference file):

```markdown
# Project Name

<!-- badges: references/badges.md -->

One-sentence description of what this project does and who it is for.

## Table of Contents

- [Installation](#installation)
- [Environment Setup](#environment-setup)
- [Usage](#usage)
- [CI / GitHub Actions](#ci--github-actions)
- [Contributing](#contributing)
- [License](#license)

## Installation

<!-- references/installation.md -->

## Environment Setup

<!-- references/environment-python.md | environment-node.md | environment-java.md -->

## Usage

<!-- references/usage.md -->

## CI / GitHub Actions

<!-- references/github-actions.md -->

## Contributing

Free prose: how to file issues, branch naming, PR expectations.

## License

State the license (e.g. MIT) and link to the `LICENSE` file.
```

## Anchor rule

GitHub derives a heading's anchor by lowercasing it, replacing spaces with hyphens, and dropping
punctuation other than hyphens. `## CI / GitHub Actions` → `#ci--github-actions` (the `/` is
dropped, leaving a double hyphen). Always compute the TOC link this way so it resolves.
