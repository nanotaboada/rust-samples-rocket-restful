---
name: pre-commit
description: Run this project's pre-commit checklist (CHANGELOG, cargo fmt, clippy, tests, coverage, build, Docker build, CodeRabbit, docs and ADR checks) and propose a branch name and commit message. Use before proposing any commit.
---

# Pre-commit checklist

Before running the checklist, run `git fetch origin`. If the current branch is behind `origin/master`, stop and rebase before proceeding.

Run the pre-commit checklist for this project:

1. *(Skippable)* Update `CHANGELOG.md` `[Unreleased]` section — add an entry
   under the appropriate subsection (Added / Changed / Fixed / Removed)
   describing the changes made, referencing the issue number. Skip this step
   if the CHANGELOG was already updated immediately before invoking
   `/pre-commit` (e.g. during release branch preparation via `/pre-release`).
2. Run `cargo fmt` — formats code in place.
3. Run `cargo clippy --all-targets --all-features -- -D warnings` — must pass clean.
4. Run `cargo test` — all tests must pass.
5. Run `cargo tarpaulin --fail-under 80` — coverage must be ≥80%.
6. Run `cargo build` — must succeed.
7. If Docker is running, run `docker compose build` — must succeed with no
   errors. Skip this step with a note if Docker Desktop is not running.
8. If `coderabbit` CLI is installed, run `coderabbit review --uncommitted --agent`:
   - If actionable/serious findings are reported, stop and address them before proposing the commit.
   - If only nitpick-level findings, report them and continue to the commit proposal.
   - If `coderabbit` is not installed, skip this step with a note.
9. If this commit introduces or changes an architectural decision, update
   `CLAUDE.md` and create the relevant ADR in `docs/adr/` (see the
   `create-adr` skill).
10. If this commit adds, removes, or changes an endpoint, a dependency, or how
    the project is run, update `README.md` and the relevant path instructions
    in `.coderabbit.yaml`.

Run steps 2–6, run step 7 (docker build), check steps 9–10, then run step 8 (CodeRabbit review) if available, report the results clearly, then propose a branch name and commit message for my approval using the format `type(scope): description (#issue)` (max 80 chars; types: `feat` `fix` `chore` `docs` `test` `refactor` `ci` `perf`) followed by the co-author line Claude Code provides for the current model. Do not create the branch or commit until I explicitly confirm.
