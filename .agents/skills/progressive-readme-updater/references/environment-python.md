# Reference: Environment Setup — Python

Use for requests about a Python development environment — venv, `uv`, `requirements.txt`,
`pyproject.toml`, conda, or a required interpreter version.

## Outline

```
## Environment Setup

### Python

<required version line>

<create + activate the isolated environment>

<install dependencies>

<optional: activate-on-each-shell note / deactivate>
```

## Formatting example (canonical: stdlib venv)

````markdown
## Environment Setup

### Python

Requires **Python 3.11+**.

```bash
# Create and activate an isolated environment
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

Deactivate with `deactivate` when you're done.
````

## Formatting example (uv — preferred for new projects)

````markdown
### Python (uv)

Requires **Python 3.11+** and [`uv`](https://docs.astral.sh/uv/).

```bash
uv sync                 # creates .venv and installs from pyproject.toml / uv.lock
uv run python -m app    # run inside the managed environment
```
````

## Injection rule

- Heading: `## Environment Setup`, with a `### Python` sub-heading so Node/Java can coexist.
- Canonical position: **section 4**, after `## Installation` and before `## Usage`.
- If `## Environment Setup` already exists, add or replace the `### Python` block only — leave any
  `### Node` / `### Java` siblings untouched.
- Always pin the interpreter version. Show **create → activate → install** in that order.
- Include the Windows activation variant as an inline comment.

## Table-of-contents entry

```markdown
- [Environment Setup](#environment-setup)
```
