# Reference: Git / GitHub delivery

How to commit the README change and (only on request) open a pull request. Loaded at step 7 of the
skill workflow.

## Hard guardrail

- **All GitHub operations go through the `gh` CLI.** `gh pr create`, `gh pr view`, `gh issue create`.
- **The `github-create_pull_request` MCP tool is forbidden.** Do not call it, and do not fall back
  to it if `gh` fails — surface the `gh` error to the user instead.

## Commit

Stage only `README.md` so unrelated working-tree changes don't ride along:

```bash
git add README.md
git status --short                      # confirm README.md is the only staged path
```

If you are on the default branch (`main`/`master`), branch first:

```bash
git switch -c readme/<section-slug>     # e.g. readme/python-env
```

Commit with a focused message:

```bash
git commit -m "docs(readme): add Python environment setup section"
```

## Pull request — only when the user asks

Open a PR only if the user requested one (`--pr`, "open a PR", "raise a PR"):

```bash
git push -u origin HEAD
gh pr create \
  --title "docs(readme): add Python environment setup" \
  --body  "Adds the Environment Setup (Python) section using the progressive README template."
```

Then report the PR URL from `gh pr create`'s output.

## Do / don't

- **Do** keep the diff confined to `README.md` (plus, at most, a new `.github/workflows/*.yml` when
  the user explicitly asked to scaffold a workflow).
- **Don't** amend or force-push someone else's branch.
- **Don't** open a PR, push, or commit when the user only asked to update the file locally — leave
  the change in the working tree and say so.
