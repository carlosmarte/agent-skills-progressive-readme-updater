# Reference: Environment Setup — Node.js

Use for requests about a Node.js development environment — nvm, `package.json`, npm/pnpm/yarn,
an `.nvmrc`, or a required Node version.

## Outline

```
## Environment Setup

### Node.js

<required version line + .nvmrc note>

<select the version>

<install dependencies>

<optional: env-file / scripts note>
```

## Formatting example (canonical: nvm + npm)

````markdown
## Environment Setup

### Node.js

Requires **Node.js 20+** (see `.nvmrc`).

```bash
# Select the project's Node version
nvm install        # reads .nvmrc
nvm use

# Install dependencies
npm ci
```

Copy the example env file before running:

```bash
cp .env.example .env
```
````

## Formatting example (pnpm)

````markdown
### Node.js (pnpm)

Requires **Node.js 20+** and [pnpm](https://pnpm.io/).

```bash
corepack enable
pnpm install
```
````

## Injection rule

- Heading: `## Environment Setup`, with a `### Node.js` sub-heading.
- Canonical position: **section 4**, after `## Installation` and before `## Usage`.
- If `## Environment Setup` already exists, add or replace the `### Node.js` block only — leave any
  `### Python` / `### Java` siblings untouched.
- Pin the Node version and reference `.nvmrc` if the project has one.
- Prefer `npm ci` (lockfile-exact) over `npm install` for the documented setup path.

## Table-of-contents entry

```markdown
- [Environment Setup](#environment-setup)
```
