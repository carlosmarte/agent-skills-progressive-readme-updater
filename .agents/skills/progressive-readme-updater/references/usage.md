# Reference: Usage

Use for requests about how to run or use the project — quickstart, examples, CLI commands, or a
minimal code snippet.

## Outline

```
## Usage

<1-line lead>

<the smallest runnable example, in a fenced block>

<optional: a second example for a common variation>
<optional: link to fuller docs / examples dir>
```

## Formatting example (CLI)

````markdown
## Usage

Run the tool against a target directory:

```bash
mytool scan ./src --report report.json
```

Common flags:

```bash
mytool scan ./src --fix          # apply fixes in place
mytool scan ./src --format table # human-readable output
```
````

## Formatting example (library / code)

````markdown
## Usage

```python
from mypkg import Client

client = Client(api_key="...")
result = client.run("hello")
print(result)
```

See [`examples/`](examples/) for end-to-end scenarios.
````

## Injection rule

- Heading: `## Usage`. Canonical position: **section 5**, after `## Environment Setup` and before
  `## CI / GitHub Actions`.
- Lead with the **smallest** example that actually runs; defer advanced flags to a second block.
- Tag code fences with the correct language (`bash`, `python`, `js`, …) so syntax highlighting and
  copy buttons work.
- If the section exists, replace its body; don't append a second `## Usage`.

## Table-of-contents entry

```markdown
- [Usage](#usage)
```
