2026-09-16: Baseline review batch-a. Created STATE.md and JOURNAL.md alongside STATE.template.md (template preserved). Pre-existing dirty tree (PostHog/Sentry/Cloudflare Pages additions) stashed under label pre-baseline-review-20260916-preserved-local-edits for owner review — potential paid-service exposure not committed. Two Dependabot PRs (#3, #5) pending.

- 2026-09-27: Remove the optional personal security contact and preserve private reporting guidance through a reviewed maintenance pull request.
- 2026-12-09 Template gains githooks/pre-commit + commit-msg (ported from theprawnskills) so new repos inherit STATE.md/JOURNAL.md enforcement; AGENTS.md obligation 5 documents enabling via core.hooksPath.
- 2026-12-30 Wave B1 template upgrade: reusable-ci@v1 caller (allow_no_tests + advance_green), approve-green dispatch, Team-Safe lefthook.yml, summary/greetings workflows removed, STATE.md reformatted to VERIFIED/INFERRED/PENDING/BLOCKED.
- 2026-12-30: bun-workflow-fixtures removed; it asserted the old inline ci.yml build steps, superseded by reusable-ci bun detection.
- 2026-12-30: Wave B1 CI adoption complete; first reusable-ci runs blocked by anti-weakening on the workflow-edit commits themselves (by design), green advances on this journal-only commit.
