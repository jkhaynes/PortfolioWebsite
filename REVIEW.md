# REVIEW.md

What reviewers check in this project, on top of the shared rules in `~/source/repos/home/docs/review.md` (what to check everywhere, severity, loop limits, the review panel).

## Don't flag

- Copies of an approved canvas under `specs/*/mockup/`, kept byte-for-byte as approved.
- Next.js's generated `next-env.d.ts`.

## Review paths

The panel skips a lens when no changed file matches its paths. A lens not listed always runs.

- ux: `src/**`, `public/**`
- ui: `src/**`, `public/**`

## Learned review rules

<!-- Added by the escaped-bugs loop: when a bug reaches the default branch that a reviewer should have caught, add a one-line rule here, dated, with a link to the entry in docs/state.md. -->
