# AGENTS.md

Instructions for AI coding agents other than Claude Code (Copilot, Codex, Cursor, etc.).

The canonical agent instructions for this repo live in **`CLAUDE.md`**. Read it first and follow it. The workflow, commands, conventions and doc map there apply to every agent.

Notes for non-Claude agents:

- The shared workflow uses Matt Pocock's skills. Codex has them as the `mattpocock-skills` plugin. Without them, follow the same discipline by hand: settle the idea, write `specs/NNN-*/spec.md` and its tickets in `specs/NNN-*/issues/`, build one ticket at a time test-first, and review against the spec before moving on.
- Claude Code's hooks (the merge gate and format-on-edit) don't run for you. Do their jobs by hand:
  - Run `./scripts/check.sh` (or `./scripts/check.ps1`) and see it pass before saying work is done.
  - Never push to `main` directly. Open a PR and merge only once `gh pr checks` is green.
- Review against the shared rules in `~/source/repos/home/docs/review.md` (what to check, severity levels, loop limits) and this repo's `REVIEW.md`. Fix each finding or answer it in the PR's "Review findings not fixed".
- The review panel (`/review-panel`) is Claude Code only. Without it, review the branch once per lens (security, code, smells, UX, UI) against those rules before opening the PR, and write the result to `specs/NNN-*/reviews/round-N/review-<lens>.md` with the same `VERDICT:` first line, so the dashboard still shows it.
