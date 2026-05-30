# Reference: CI / GitHub Actions

Use for requests about CI, GitHub Actions, a workflow file, a pipeline, or "current github action
integration setup". Covers documenting an existing workflow **and** scaffolding a new one.

## Detect the current setup first

Before writing prose, inspect what already exists so the README reflects reality:

```bash
ls .github/workflows/ 2>/dev/null
grep -hE '^(name|on|  [a-z-]+:)' .github/workflows/*.yml 2>/dev/null
```

Summarize the real triggers and jobs — do not invent a pipeline the repo doesn't have.

## Outline

```
## CI / GitHub Actions

<1-line: what CI runs and when it fires>

<table or list of workflows: name | trigger | what it does>

<optional: status badge line — see references/badges.md>
<optional: how to run the same checks locally>
```

## Formatting example (document an existing pipeline)

````markdown
## CI / GitHub Actions

Continuous integration runs on GitHub Actions. Workflows live in
[`.github/workflows/`](.github/workflows/).

| Workflow | Triggers | What it does |
|----------|----------|--------------|
| `ci.yml` | push, pull_request | Lint, type-check, and run the test suite on Node 20. |
| `release.yml` | tag `v*` | Build and publish the package to the registry. |

Run the same checks locally before pushing:

```bash
npm ci && npm run lint && npm test
```
````

## Formatting example (scaffold a new workflow)

If the user wants a workflow created, write the file to `.github/workflows/<name>.yml` and
document it in the README. Minimal CI:

````yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm test
````

Then add the corresponding README block from the first example, with the workflow's real name
and triggers.

## Injection rule

- Heading: `## CI / GitHub Actions`. Canonical position: **section 6**, after `## Usage`.
- If the section exists, refresh the workflow table to match the **current** `.github/workflows/`
  contents; do not leave stale rows.
- A CI **status badge** belongs in the badge block at the top of the file — see
  [`badges.md`](badges.md), not here.

## Table-of-contents entry

The `/` is dropped and leaves a double hyphen in the anchor:

```markdown
- [CI / GitHub Actions](#ci--github-actions)
```
