---
name: review-branchout-pr
description: Review a single PR in a branchout repo. Reads BRANCHOUT_NAME and BRANCHOUT_GITHUB_ORG from Branchoutfile. Approves obvious-clean PRs; requests changes on anything that is not an obvious approve; only asks the user in the rare case where there is no context to judge the change at all.
user_invocable: true
argument-hint: "{repo} {N} [{principal}]"
---

# /review-branchout-pr — Review a Single Branchout PR

Review a specific PR against the branchout's conventions and submit a review on GitHub.
This is the skill the review orchestrator (`review-branchout-prs.sh`) dispatches for
every PR it picks up; without it the dispatched session has nothing to run.

## Usage

- `/review-branchout-pr {repo} {N} [{principal}]` — review PR #{N} in the given repo on
  behalf of `{principal}`. The orchestrator always passes the principal (its `-u` user).

## Configuration

- **Branchout name**: read `BRANCHOUT_NAME` from `Branchoutfile` in the project root
- **GitHub owner** (`{org}`): `BRANCHOUT_GITHUB_ORG` from `Branchoutfile` if set, otherwise `BRANCHOUT_NAME`
- **Principal** (`{principal}`) — whose review queue is being served: the third argument.
  This skill is shared, so never hardcode a user. When run by hand without it, use `{actor}`
  if that is a human login; if `{actor}` is a bot, ask who the review is for.
- **Actor** (`{actor}`) — the identity this session actually reviews as: resolve at runtime, see below
- **Conventions**: loaded from `conventions.md` in this skill directory
- **Process**: loaded from `process.md` in this skill directory

### Principal vs actor

`{actor}` is whoever the session's `gh` token belongs to — often a workers GitHub App
reviewing on `{principal}`'s behalf. **Never assume the actor is `{principal}`.** Resolve
it before submitting anything:

```
gh auth status 2>&1 | grep -B1 'Active account: true' | grep 'Logged in to' | sed -E 's/.*account ([^ ]+).*/\1/' | sed 's/\[bot\]$//'
```

`gh api user` does **not** work here (403 under a GitHub App installation token) and
`gh auth status` exits non-zero whenever any configured account is broken (ignore its exit
code). A `SessionStart` hook normally supplies `{actor}` in context already — prefer that
and only shell out if it is absent.

**Normalise both sides before comparing any two logins.** `gh` renders the same bot
identity three different ways, so a raw string compare silently fails:

| Source | Rendering |
|---|---|
| `gh auth status` | `{app-slug}[bot]` |
| `--json author` (`gh pr view` / `gh pr list`) | `app/{app-slug}` |
| `--json reviews` → `.author.login` | `{app-slug}` |

Reduce to the bare login — strip a leading `app/` and a trailing `[bot]` — and compare
that. Human logins are unaffected.

## Steps

### 1. Determine branchout scope

Read `BRANCHOUT_NAME` and `BRANCHOUT_GITHUB_ORG` from `Branchoutfile` in the project root.
Use `{org}` as the GitHub owner for all `gh` commands.

### 2. Review the PR

Follow the process defined in `process.md`, applying the conventions from `conventions.md`.

```
gh pr view {N} --repo {org}/{repo} --json title,body,author,headRefName,baseRefName,files,additions,deletions
gh pr diff {N} --repo {org}/{repo}
gh pr checks {N} --repo {org}/{repo}
gh pr view {N} --repo {org}/{repo} --json reviews,comments
```

### 3. Submit the review on GitHub

**Decide — don't defer.** Every PR resolves to approve or request-changes. Asking the
user is a rare exception, not a fallback for "complex" or "large."

- **Approve** (`gh pr review {N} --repo {org}/{repo} --approve`) **only when it's an
  obvious approve** — changes are clean with at most minor, non-blocking observations.
  Print a summary and complete — this signals "task completed" to the orchestrator.
- **Request changes** (`gh pr review {N} --repo {org}/{repo} --request-changes`) for
  **everything that is not an obvious approve** — convention violations, bugs, unclear
  correctness, scope creep, or any genuine reservation. This is the default when it's
  not clearly good: put the specific concerns in the body so the author can act on them.
  A complex or large diff is *not* a reason to ask — verify it and then decide.
- **Comment + ask the user** (`gh pr review {N} --repo {org}/{repo} --comment`, then ask
  a question) is reserved for the **rare** case where you genuinely cannot judge the PR
  at all because there is no context to assess it against — not for "I'm somewhat unsure"
  (that's a request-changes). Only reach here when a decision is impossible without input.

**Self-approval.** GitHub rejects `--approve` only when `{actor}` *is* the PR author.
Compare the PR's `author.login` against `{actor}` — **not** against `{principal}`, and
**bare login against bare login** (see Configuration): a bot-authored PR reports
`app/{app-slug}` while `{actor}` resolves to `{app-slug}`, so an unnormalised compare
misses the one case that matters and `--approve` fails with
`422 Can not approve your own pull request`. A PR authored by `{principal}` is freely
approvable when the actor is a different login, which is the normal
bot-reviews-the-user's-work case. Only when they genuinely match, degrade to `--comment`,
state the verdict you would have given, and say why it could not be recorded as an
approval.

**Never merge** — review only, unless explicitly asked.

## Output Format

```
## {BRANCHOUT_NAME}/{repo}#{N}: {title}
**Decision**: {approved|requested changes|needs attention}
**Reviewed by**: {actor}
**Summary**: {1-2 sentence summary}
```

The orchestrator parses these lines. For `**Reviewed by**:` emit the bare resolved login —
not `{principal}`, not a description — so the verdict records which identity produced it.

## Self-Improvement

When this skill encounters a situation it doesn't handle well, update the relevant file:

- **New conventions** → update `conventions.md`
- **Process changes** → update `process.md`
- **Skill mechanics** → update this file
- **Learnings** → append to Known Issues below, under a group heading for the kind of problem

### How to land a skill update

This skill ships in the `branchout-skills` plugin, so the installed copy is read-only.
Changes go to the `Branchout/branchout-skills` repository (cloned in the branchout
projection at `skills/branchout-skills`); follow its `AGENTS.md` for validation, the
separate version-bump commit and the marketplace follow-up.

**Never edit a shared working copy in place.** Several sessions can hold the same clone,
so an edit made there lands on whatever branch happens to be checked out, or sits
uncommitted until someone else's `git switch` collides with it.

Work in a worktree and raise a PR against `main`:

```
git -C {branchout-skills-clone} worktree add .worktrees/{topic} -b skill/{topic} origin/main
```

Edit there, commit signed (`-S`), push, and open a PR **requesting `{principal}`'s review**
(`--reviewer {principal}`). The orchestrator only discovers PRs that request
`{principal}`'s review or are assigned to them, so an unrouted PR may never be reviewed.
If `{principal}` authored the PR, GitHub refuses the review request — use
`--assignee {principal}` instead. Confirm the routing landed:

```
gh pr view {N} --repo {org}/{repo} --json reviewRequests,assignees
```

- **Never commit skill edits directly to `main`**, and never leave them uncommitted in a shared clone.
- **Never reuse a branch whose PR has merged** — the remote branch is gone.
- **Never `git restore` or `git checkout --` a modified file in a shared clone** to clear the way.
  Those edits are usually another session's unpushed work.

If the review that produced the learning is still in flight, finish and submit that review
first, then write the entry. A skill update must never delay a verdict.

## Known Issues

Learnings from past reviews, grouped by the kind of problem they help with and ordered
oldest-first within each group. Add an entry under the group it belongs to, dated, newest
last. Appending here is a code change like any other — see Self-Improvement.

_None yet._
