---
name: create-pr
description: Create a GitHub pull request following Make conventions. Use this skill whenever the user says "create PR", "open PR", "make a PR", "submit a PR", "open a pull request", or similar. Generates a conventional-commit title, auto-summarises changes from commits, and includes a Jira ticket reference in the description.
allowed-tools: Bash, AskUserQuestion, Skill
---

# Create PR

Create a GitHub pull request following Make engineering conventions.

## Step 1 — Guard: existing open PR

Run:
```
gh pr view --json url,state --jq 'select(.state == "OPEN") | .url' 2>/dev/null
```
If this prints a URL, an open PR already exists for this branch. Print the URL and **stop**. Closed or merged PRs don't block.

## Step 2 — Detect base branch

Run:
```
gh repo view --json defaultBranchRef --jq '.defaultBranchRef.name'
git fetch origin <base> --quiet
```

## Step 3 — Read commit history

Run:
```
git log --oneline origin/<base>..HEAD
```
Use **commit messages only** (no diff) as the basis for all generated content.

## Step 4 — Discover Jira ticket

Try in order, matching case-insensitively (`[A-Za-z]+-\d+`, e.g. `mak-123` or `MAK-123`):
1. `git branch --show-current`
2. Commit messages from Step 3
3. If still not found: ask the user for the ticket ID using AskUserQuestion

Use the UPPERCASE key in the Jira URL (Step 8) and the lowercase key in the branch name (Step 5).

If the user skips or provides nothing: print a warning ("No Jira ticket found — description will use a placeholder URL") and set ticket to `TODO`. Continue.

## Step 5 — Confirm branch name

Follow [Conventional Branch](https://conventional-branch.github.io): `<type>/<jira-key>-<short-slug>`
- Types: `feat`, `fix`, `hotfix` (urgent prod fix), `release` (release prep), `chore` (docs, refactor, test, ci, build, style, deps — anything not changing behaviour)
- All lowercase, including the Jira key; `a-z0-9` and hyphens; no leading/trailing/double hyphens; max ~50 chars
- Omit the key segment if no ticket was found
- Example: `feat/mak-123-oauth2-login-flow`
- If the repo documents its own branch convention, follow the repo instead

Use the current branch name as the suggestion if it already follows the convention; otherwise derive one from the commits. Ask the user to confirm or change it using AskUserQuestion.

If the confirmed name differs from the current branch, rename it locally:
```
git branch -m <branch-name>
```

## Step 6 — Push if needed

Invoking this skill counts as the user's approval to push this branch.

Check whether the current branch has a remote tracking branch:
```
git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null
```
If this fails (no upstream), or the branch was renamed in Step 5, run:
```
git push -u origin <branch-name>
```
Otherwise, if there are unpushed commits (`git status -sb` shows `ahead`), run `git push`.

## Step 7 — Generate PR title

Format: `type(scope): short description`

Rules:
- Derive type and short description from the commit messages
- Valid types: `feat`, `fix`, `chore`, `refactor`, `perf`, `docs`, `test`, `ci`, `build`, `style`, `revert`
- The title type can be more precise than the branch type (e.g. branch `chore/...`, title `refactor: ...`)
- Scope is **optional** — include it only when clearly applicable (e.g. a changed module/package/area)
- No ticket ID in the title
- Keep it under 72 characters

Examples:
- `feat(auth): add OAuth2 login flow`
- `fix: handle null user on session expiry`
- `chore(deps): upgrade lodash to 4.17.21`

## Step 8 — Generate PR description

Use the `visual-pr` skill (via the Skill tool) to generate the description. Append the ticket URL at the end:

```
<visual-pr content>

https://make.atlassian.net/browse/{JIRA-ID}
```

Rules:
- Append the Jira URL after the last section, on its own line.
- If no ticket was found, use `https://make.atlassian.net/browse/TODO`.

## Step 9 — Ask: draft or ready for review?

Ask the user using AskUserQuestion:
- "Ready for review" → create as a normal open PR
- "Draft" → add `--draft` flag

## Step 10 — Create the PR

Run `gh pr create` with:
- `--title` — the generated title (Step 7)
- `--body` — the formatted description (Step 8)
- `--base` — the default branch (Step 2)
- `--draft` — only if the user chose draft (Step 9)

## Step 11 — Done

Print the PR URL returned by `gh pr create`. Nothing else.
