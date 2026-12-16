# 2026-12-16 — career-tools-fe: Resume matched to prototype; Jobs, Roadmap, Salary pages built

Repo: `career-tools-fe`, branch `career-tools-resume-frontend-integration` (INV-1294 / PDC-642). **All changes UNCOMMITTED** on top of `0c63705`. Push still blocked: `ashirwad-ik` has no write access to `ikickstart/career-tools-fe` — nothing pushed.

## State of the work
- `/check` green: tsc, eslint, prettier, 134 Vitest tests (21 files), `npm run build` OK.
- Resume (by main session, verified light+dark):
  - Top bar: theme btn = white circle + navy icon; Back = ghost w/ white 55% inset border; Register = white bg, fixed `#062f7e` text (theme-independent).
  - PageHeader: 24px title, icon centred, `below` slot holds tabs. Target context = `ctaClass` in `resume-library.tsx` (tint-strong bg, primary border, `text-brand-ink`, 3px tint ring, navy "Set up" chip).
  - Row menu labels: Edit / Rename / Tailor resume (base) or Convert to base (tailored, disabled — no API) / Clone / Make primary / Delete resume. Tailor → `/resume/{id}?tailor=1` (page passes `openTailor`).
  - Name click → read-only view dialog. Tailored tab: Job title + Job ID cols, search only.
  - Shared modal parts: `src/components/resume/modal.tsx` (640px, 20px title, actions left, link-style Cancel).
  - Editor rebuilt to prototype 3-col layout (`resume-editor.tsx`): section list w/ issue counts; bar (back, picker, Run analysis glow btn, Save → "Save your changes" dialog: copy vs replace, Download PDF disabled); tailor strip; match line; clickable `ResumePaper` (`resume-paper.tsx`, always-white page); right: score rings + panel (SectionEditor + section suggestions + missing-keyword chips). Analysis dialog shows ATS checks.
  - Hooks added: `useSaveCopy`, `useTailorToJob` accepts `jobId` (job code like J3 → direct tailor).
  - New tokens in globals.css: `ok-soft, warn-text, warn-soft, danger-text, danger-soft` (light+dark). Dialog scrim fixed to dark rgb (brand-ink is light in dark mode).
- Jobs (agent): `src/components/jobs/*`, finder uses real `src/api/jobs.ts`; tracker/experiences/alerts/apply from `src/sample-data/jobs.ts` via `components/jobs/queries.ts`. Extra "Added by you" tab; alerts card placement guessed; letter-tile logos.
- Roadmap + Salary (agent): `src/components/roadmap/*`, `src/components/salary/*`, sample data `src/sample-data/{roadmap,salary}.ts` behind `queries.ts` hooks (no backend contract — §11). `CareerToolFrame` wraps PageHeader because ToolPage lacks title/subtitle props.
- LinkedIn optimizer intentionally not built.

## Decisions (user)
- Replicate the prototype artifact exactly ("[Sneha] Career Tools Journey", claude.ai artifact NF3bHmfJnrR5s329EYojmy, 8k lines). Read it via `read_shared_artifact` (each read prompts the user — can't be disabled by Claude).
- Sample/stale data allowed ONLY in centralized `src/sample-data/*` behind hooks, so QA swaps to backend per hook. Must not reach QA as fake data where a backend exists.
- Keep table flush inside list card (user rejected nested bordered table card, even though prototype CSS has `.tw` border).

## Gotchas
- Local preview needs `.env.local` (git-ignored: API base `http://localhost:8000`, `NEXT_PUBLIC_DEV_BYPASS_AUTH=1`) + uncommitted dev-bypass in `src/providers/session-provider.tsx` (never commit) + a local mock BE. The mock (`mock-be.mjs`) and artifact copy lived in a session scratchpad that has been **wiped** — must be recreated to see data locally.
- `npm run build` while `npm run dev` runs kills/confuses the dev server; restart dev after building.
- When committing: exclude `src/providers/session-provider.tsx`, `.env.local`, untracked `AGENTS.md`.

## Open
- Commit not yet approved by user. Flip `src/config/tools.ts` statuses from `coming-soon` when ready. Consider ToolPage `title/subtitle` props and setting tool colour on dialogs.

## Update — two worktrees (2026-12-16)
- **Full work** stays in `~/Desktop/IK/code/carrer-tools/career-tools-fe` (branch `career-tools-resume-frontend-integration`, uncommitted): Resume + Jobs (finder/tracker/experiences) + Roadmap + Salary + `src/sample-data/*` + local dev-auth bypass in `session-provider.tsx`.
- **Resume-only worktree** for QA testing: `~/Desktop/IK/code/carrer-tools/career-tools-fe-resume` (branch `career-tools-resume-section`, from `0c63705`, uncommitted). Contains Resume Overview, Create/Edit Resume, shared navbar/page-header/ToolPage, dialog scrim fix, globals.css tokens, resume hooks + tests. Jobs/Roadmap/Salary/LinkedIn reverted to committed "coming soon" stubs; no sample data; no auth bypass (real sign-in + QA API vars via user's `.env.local`). tsc/eslint/prettier/119 tests pass; build not run (needs env).
- Nothing pushed (no write access for `ashirwad-ik`). The Resume-only branch is the one meant to reach QA.
