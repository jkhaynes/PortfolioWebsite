# CLAUDE.md

<!-- Keep this file short. It loads into every session. Put detail in docs/ and link to it. -->

## Project

**JessBuilds portfolio** (https://www.jessbuilds.dev): Jessica Haynes's portfolio site for recruiters and hiring managers, with case studies for her featured projects and three themes (Light, Dark, Pokémon).
Full product context: `docs/prd.md`. Current status and next step: `docs/state.md`.

## Commands

```bash
# Install: npm ci
# Run:     npm run dev                    # http://127.0.0.1:3010 (use `npx next dev -p <port>` for another port)
# Build:   npm run build
# Test:    npm run test:e2e               # Playwright (Chromium, plus Firefox and WebKit for theme specs); starts the dev server, or `E2E_SERVER=start` for `next start`
# Lint:    npm run lint
# Format:  npm run format                 # Prettier; CI fails on unformatted files (format:check)
# Check:   ./scripts/check.sh             # format check, lint, build, test (on the build); the one definition of green
# Board:   python ~/source/repos/home/scripts/dashboard.py --open   # live, read-only view of every feature
```

## Stack

Next.js (App Router) + React + TypeScript + Tailwind CSS, a static site deployed by Vercel from `main`; Playwright with axe for tests. Why: `docs/adr/0002-nextjs-on-vercel.md`.

## Conventions

- Layout: routes in `src/app/` (case studies under `src/app/work/<slug>/`), shared UI in `src/components/`, content in `src/data/`, theme and game logic in `src/lib/`, images in `public/`, tests in `tests/e2e/`.
- Every UI change works in all three themes (Light, Dark, Pokémon), at phone and desktop widths, with keyboard focus and reduced motion, and passes the axe checks.
- No em dashes in site copy or docs (`tests/e2e/copy-dashes.spec.ts` checks the copy).
- No backend, forms or cookies: contact is mailto, the resume is a static PDF.
- Never commit secrets. Local config goes in a gitignored `.env` (see `.env.example`).

## Temporary files

- Name throwaway files in the repo `<name>.tmp.<ext>` (gitignored by `*.tmp.*`).
- Temp folders, downloads and logs go in the session scratchpad, not the repo.
- Delete files with a plain `rm` on the exact file. Never `rm -rf`.

## Where things live

| Need                             | Read                                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------------- |
| What we're building and why      | `docs/prd.md`                                                                         |
| How the site fits together       | `docs/architecture.md`                                                                |
| Why a past decision was made     | `docs/adr/` (index in `docs/adr/README.md`)                                           |
| How to test                      | `docs/testing.md`                                                                     |
| Non-negotiable engineering rules | `.specify/memory/constitution.md`                                                     |
| What reviewers check here        | `REVIEW.md` (shared rules: `~/source/repos/home/docs/review.md`)                      |
| Feature specs and tickets        | `specs/NNN-feature-name/` (features 1 to 23: `docs/superpowers/` and the PRD roadmap) |

Read these when the task needs them, not up front. The skills in `.claude/skills/` (`plan-work`, `implement-work`, `create-pr` and the rest) are legacy: don't use them unless asked.

## Workflow

This project follows the shared workflow in `~/source/repos/home/docs/workflow.md`: Matt Pocock's skills to plan and build, then `/review-panel` before the PR. Read it before starting a feature, a bug fix or a review. If that file isn't on this machine, stop and ask the owner.

Particular to this project:

- The constitution's process rules that name Spec Kit or Superpowers are retired; the shared workflow replaces them. Its engineering rules still apply.
- Mockups: a feature with new or changed UI gets a mockup on a claude.ai Design canvas in place of `/prototype`. The spec waits for the owner's explicit approval, recorded in `specs/NNN-*/mockup.md` (canvas link, an `Approved: YYYY-MM-DD` line, what was approved), with a copy of the canvas files in `specs/NNN-*/mockup/`.
- Feature numbers continue the PRD roadmap, from 024.
- Tests in a worktree use their own port: `$env:E2E_PORT = "3024"` in PowerShell before `npm run test:e2e` or `./scripts/check.sh`, so Playwright never reuses another checkout's server on 3010.
- The merge-gate hook (`.claude/hooks/merge-gate.py`) blocks merging on red, pushing to `main`, and local merges of a branch whose PR checks aren't green.

Before ending a session:

- Update `docs/state.md` (what changed, what's next, any blockers).
- Made a real architectural decision (library, data store, pattern, trade-off)? Add an ADR in `docs/adr/`.
- Changed how components connect? Update `docs/architecture.md`.
- Did a bug reach `main`? Log it under Escaped bugs in `docs/state.md` and close the loop.

## Learned rules

<!-- Short rules from owner corrections, dated. -->

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
