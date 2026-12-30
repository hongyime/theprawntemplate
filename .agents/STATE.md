# STATE

**Updated:** 2026-12-30 SGT
**Branch:** `main`

## VERIFIED

- Template repo for new hongyime repos: AGENTS.md, .agents/ scaffolding,
  SECURITY.md, STANDARDS.md, dependabot/labeler and security workflows.
- githooks/pre-commit + commit-msg enforce STATE.md staging (12 KB cap) and
  JOURNAL.md lines for feat/fix/refactor/perf/revert commits; enable per
  clone with `git config core.hooksPath githooks`.
- 2026-12-30 Wave B1: summary.yml + greetings.yml removed; ci.yml is a thin
  caller to theprawnsource reusable-ci@v1 (allow_no_tests, advance_green);
  approve-green.yml dispatch caller added; lefthook.yml = Team-Safe Core,
  lefthook-local.yml gitignored, JOURNAL.md merge=union in .gitattributes.

## INFERRED

- New repos created from this template inherit the factory CI/green flow;
  existing repos adopt it only when their ci.yml becomes a caller.

## PENDING

- Replace allow_no_tests with real tests in repos created from this template.
- Owner review of stashed 2026-09-16 local edits (telemetry/deploy) still open.

## BLOCKED

- None.
