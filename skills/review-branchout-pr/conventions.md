# Review Conventions

Branchout-wide conventions to check during PR reviews. This is the base set that ships with
the skill. A projection adds its own conventions in its root `AGENTS.md` (or a `REVIEW.md` it
points to), and repo-specific checks belong in that repo's own `REVIEW.md` / `AGENTS.md` /
`CLAUDE.md`, not here.

## General

- **No skip workarounds** — never skip verification steps (`-DskipTests`, `--no-verify`, disabling a test, etc.) to work around failures. Fix the root cause.
- **No IDE or machine-local files** — `.idea/`, `.vscode/`, `.settings/`, `.classpath`, `.project`, `settings.local.json` and the like should not be committed.
- **Tests accompany behaviour changes** — a change in behaviour comes with a test that would fail without it.
- **Smaller PRs preferred** — one logical change per PR.
