# INV-1291 — Resume editor + Target Context UI shipped to `qa` (PR #8)

Repo: `career-tools-fe` · worktree `career-tools-fe-resume` · branch `career-tools-resume-section` (base `qa`).
PR: https://github.com/ikickstart/career-tools-fe/pull/8 → `qa` (open, Ashirwad to merge manually).

## What landed
- **Resume editor — per-line editing:** click a summary line, a work-experience bullet, or the skills line to edit it in its own card. Shared "Suggested edits" cards with **Copy**, missing-keyword chips, and an "Issues to fix" default view ("Select a line").
- **Work experience:** per-bullet + per-header cards; add/delete bullet, add/delete entry. Clicking the WE nav lands on the first entry's first bullet.
- **Target Context page** + **Resume library** refinements (Make Primary, nested cards, search bar, spacing).
- **Polish:** custom dropdown chevron on the resume selector; per-section "Edit directly" textarea heights (skills/interests short, personal tall, others 7); reduced corner rounding on toolbar/section buttons; content column widened `max-w-[1360px]→1560px` in shared `workspace-shell.tsx` (affects all tool pages — intentional).

## Key facts / decisions
- **Bullet-id uniqueness fix (confirmed FE bug):** bullet ids are now entry-scoped (`e1b1`, `e2b1`) so they stay unique within a resume per contract §9.
- **Local-only dev mocks** (`src/api/mock-resumes.ts`, `src/api/mock-analyses.ts`): gated behind `NEXT_PUBLIC_DEV_MOCK_RESUMES=1` (only in `.env.local`) **and** a compile-time `MOCK_ENABLED` false → dead code in QA/prod, never hits the network. Dev-only auto-run of mock analysis on editor load so the Issues list shows locally.
- **Local reading doc** `docs/resume-ui-reference.local.md` was **deliberately NOT committed/pushed** — stays local only.
- **Backend gaps flagged in-UI (not in contract):** PDF export (`GET /v1/resumes/{id}/pdf`) and PDF/Word job-description parsing — shown as "coming soon". Apply-suggestion + keyword add are in-browser-then-PUT by design, not gaps.
- Scores recompute BE-side via `rescore()` on every write; base-resume `scores.match` is UI-only (null from BE).

## Verified
tsc clean · ESLint/Prettier clean · Vitest 120/120 · `next build` all routes · stacks below 1100px (mobile/tablet OK).

## Repo convention added
`CLAUDE.md` + new `AGENTS.md`: "UI changes — follow the user, don't improvise" rule (committed to the repo, team-shared, not internal scratch).
