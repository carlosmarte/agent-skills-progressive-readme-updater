# Reference: Installation

Use for requests about installing the project or adding it as a dependency — including
`npx skill add`, `npm install`, `pip install`, `uv add`, or "how do I get this".

## Outline

```
## Installation

<1-line lead: what the install produces>

<the primary install command, in a fenced block with the right language tag>

<optional: alternative installers as a short list or sub-fences>
<optional: verify-the-install command>
```

## Formatting examples

### Agent-skill install (`npx skill add`)

````markdown
## Installation

Install this skill into your project's `.agents/skills/` directory:

```bash
npx skill add <owner>/<repo>/<skill-name>
```

This vendors the skill's `SKILL.md` and bundled files. Verify it was added:

```bash
ls .agents/skills/<skill-name>/SKILL.md
```
````

### One-shot install of every skill in the repo

````markdown
Install all skills at once:

```bash
curl -fsSL https://raw.githubusercontent.com/<owner>/<repo>/main/install.sh | bash
```
````

### npm package

````markdown
## Installation

```bash
npm install <package-name>
# or
pnpm add <package-name>
```
````

### Python package

````markdown
## Installation

```bash
pip install <package-name>
# or, with uv
uv add <package-name>
```
````

## Injection rule

- Heading: `## Installation`. Canonical position: **section 3**, immediately after the
  description / Table of Contents and before `## Environment Setup`.
- If `## Installation` already exists, replace its body only; keep the heading and position.
- Keep one **primary** command first; relegate alternatives to a list or `# or` comments.

## Table-of-contents entry

```markdown
- [Installation](#installation)
```
