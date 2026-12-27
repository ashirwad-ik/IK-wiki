# 2026-12-28 — Resume rich text shipped to qa; production PRs to main

Repos: career-tools-fe, career-tools-be. Tickets: INV-1248 (rich text), INV-1291 (FE + integration), INV-1387, INV-1292.

## Shipped to qa
- FE #21, #22, plus direct pushes to `qa`:
  - bold via Cmd/Ctrl+B (summary, experience and project bullets, volunteering bullets, award descriptions)
  - personal details as separate fields (name and email required)
  - draggable profile link cards
  - one project GitHub link shown as an icon; project description dropped, every point is a bullet
  - link checks: project link must be GitHub; LinkedIn/GitHub/LeetCode/Codeforces/CodeChef labels must match their site
  - Apply all marks cards Applied; applied suggestions leave Issues to fix and the section counts
  - editor column scrollbar hidden; no page overscroll bounce
- BE #12:
  - `resumes/pdf.py`: profile links print as their words, project GitHub/link icon, no repeated project line
  - `resumes/parsing.py`: link labels taken from the words they sit on; project description only from the name's line; `parse-v5`

## Production PRs (to main)
- FE #25 (branch `INV-1291`) and BE #15 (branch `INV-1248`): only Ashirwad's commits, cherry-picked onto `main`.
  - FE #25 has local mock data and the sign-in bypass removed.
  - Network jobs (INV-1273) was taken out of BE with revert commits; it gets its own PR later.
- Closed: FE #23/#24 and BE #13/#14.
  - #23 and #13 promoted all of `qa`, which the user didn't want.
  - #24 and #14 had a branch name that failed commit lint.

## Gotchas learned
- `main` is nearly empty: FE has only a README; BE has only accounts/config.
  - Cherry-picked feature PRs can't build: Vercel fails and BE lint/tests fail.
  - They need the foundation PRs first: Utkarsh setup and sign-in, Nikita layout and API layer, Madhav resumes app.
  - Madhav's resume work has no PR to `main` yet.
- BE ruff I001 on such a branch is a false alarm: modules missing from the branch get sorted as third-party. Don't apply `--fix`.
- Org commit lint (`ikickstart/.github` reusable-commit-lint) checks two things:
  - the branch name must be a ticket id (e.g. `INV-1291`) or qa/main/etc.
  - every commit subject must contain a ticket id
  - Not yet active on `main` (FE/BE PR #2 unmerged).
- Backend single `url` per project: multiple project links need a backend change. Backend keeps Markdown only in the summary, bullets and descriptions.

## Ticket sizing (recommended)
- Keep: INV-1387 at 2, INV-1292 at 1, INV-1291 at 2.
- INV-1248: 1 → 2 (scope grew: personal details, link checks, drag reorder, Apply all state, BE PDF/parser).
