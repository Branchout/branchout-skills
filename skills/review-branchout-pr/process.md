# PR Review Process

Steps to follow when reviewing each PR.

## 1. Gather context

```
gh pr view {N} --repo {org}/{repo} --json title,body,author,headRefName,baseRefName,files,additions,deletions
```

## 2. Read the diff

```
gh pr diff {N} --repo {org}/{repo}
```

## 3. Check CI status

Use the PR build, not the branch build:
```
gh pr checks {N} --repo {org}/{repo}
```

## 4. Check for existing reviews

Understand prior feedback before adding your own:
```
gh pr view {N} --repo {org}/{repo} --json reviews,comments
```

If there are existing reviews with unaddressed feedback, note it in your review.

## 5. Review the changes

**Check the projection root's `AGENTS.md` (and any `REVIEW.md` it points to) for
projection-wide conventions, then check for a repo-local review checklist.** Some repos document their own
"what a reviewer must validate before approving" in a file their `AGENTS.md`,
`CLAUDE.md` or `CONTRIBUTING.md` points to — commonly `REVIEW.md`. `conventions.md` is
branchout-wide and cannot encode a specific repo's own checks. If the target repo has
such a file, apply it in full alongside everything below.

Apply all conventions from `conventions.md` plus general review criteria:

- **Correctness** — logic errors, edge cases, off-by-one
- **Security** — OWASP top 10, credentials in code, injection vectors
- **Style** — consistency with existing codebase patterns
- **Scope** — does the PR do what the title says? Flag scope creep

## 6. Submit the review

Use `gh pr review` with `--approve`, `--request-changes`, or `--comment`.

Format the review body as:
```
## Review

{Brief summary of what the PR does}

### Issues (if any)

**{Issue title}** — {description and suggestion}

### What looks good (if notable)

- {positive observation}
```
