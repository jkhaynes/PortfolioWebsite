# JessBuilds Portfolio Constitution
<!-- Starter constitution from the project template. Tailor it to this project: fill the bracketed placeholders and bump the version. -->

## Core Principles

### I. Spec Before Code
Every feature starts as a spec in `specs/NNN-feature-name/` (`spec.md`, then tickets in `issues/`; `plan.md` and `tasks.md` in features planned before 2026-12-23). Small changes (bug fixes, refactors, tweaks) may skip the spec, but anything that adds user-visible behavior may not. When implementation shows the spec is wrong, the spec is updated first, then the code.

### II. Test-First (NON-NEGOTIABLE)
Tests are written before implementation and must fail before any production code is written (red, green, refactor). Code written before its test is deleted and rewritten test-first. See `docs/testing.md` for what to test at which level.

### III. One Shared Workflow
Every feature is built in its own git worktree under `.worktrees/NNN-feature-name` on branch `NNN-feature-name`, one ticket at a time, test-first. The finished branch passes a code review and then the review panel before its PR. `CLAUDE.md` (Workflow) names the skills and the guide.

### IV. Simplicity
Build the smallest thing that satisfies the spec. No speculative abstractions, no features outside the current spec. Added complexity must be justified in the spec or an ADR.

### V. Decisions Are Recorded
Architectural decisions (libraries, data stores, patterns, notable trade-offs) are captured as ADRs in `docs/adr/`. `docs/architecture.md` reflects the current system, and `docs/state.md` is updated at the end of each working session.

## Technical Constraints

- Stack: Next.js (App Router), React, TypeScript, Tailwind CSS; static site on Vercel; Playwright with axe for tests.
- Secrets never live in source control.
- No backend, forms, accounts or cookies. Contact is mailto; the resume is a static PDF.
- Every page works in all three themes (Light, Dark, Pokémon), at phone and desktop widths, by keyboard and with reduced motion, and passes axe.
- Free tooling only: no paid CI minutes and no API-billed actions.

## Development Workflow

- One feature per worktree and branch; the main checkout stays on `main`, which stays releasable.
- Every change passes `scripts/check`, and every review finding is fixed or answered in the PR.
- Commit messages: one short imperative sentence, e.g. "Add the MCP server to the pricewatch case study".

## Governance

This constitution supersedes other practice docs when they conflict. Amendments need the owner's agreement, with the version bumped (MAJOR for removed or redefined principles, MINOR for added ones, PATCH for wording) and a short note of what changed.

**Version**: 1.0.0 | **Ratified**: 2026-10-20 | **Last Amended**: 2026-12-23

Amendment 1.0.0 (2026-12-23): principle III is the shared workflow, in place of Spec Kit and Superpowers, which are retired. No engineering rule changed.
