# Reference: Badges

Use for requests about badges — CI status, coverage, npm/PyPI version, license, shields.io.

## Outline

Badges form a single line (or tight cluster) directly **under the H1 title**, above the
description. Each badge is a linked image:

```
[![<alt>](<image-url>)](<link-url>)
```

## Formatting example

````markdown
# Project Name

[![CI](https://github.com/<owner>/<repo>/actions/workflows/ci.yml/badge.svg)](https://github.com/<owner>/<repo>/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/<package>.svg)](https://www.npmjs.com/package/<package>)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

One-sentence description of the project.
````

## Common badge URLs

| Badge          | Image URL                                                                                  |
|----------------|--------------------------------------------------------------------------------------------|
| GitHub Actions | `https://github.com/<owner>/<repo>/actions/workflows/<file>.yml/badge.svg`                  |
| npm version    | `https://img.shields.io/npm/v/<package>.svg`                                                |
| PyPI version   | `https://img.shields.io/pypi/v/<package>.svg`                                               |
| Coverage       | `https://img.shields.io/codecov/c/github/<owner>/<repo>.svg`                                |
| License        | `https://img.shields.io/badge/License-MIT-yellow.svg`                                       |

## Injection rule

- Position: **section 0** — between the `# Title` line and the description. Never inside a `##`
  section.
- Add new badges to the existing badge line; do not create a second cluster elsewhere.
- A CI badge's link should point at the Actions workflow it reflects (keep it consistent with the
  `## CI / GitHub Actions` section).
- Replace `<owner>`, `<repo>`, `<package>` with the real values from `git remote get-url origin`
  and the project manifest — don't ship placeholders.

## Table-of-contents entry

None — badges are not a TOC entry.
