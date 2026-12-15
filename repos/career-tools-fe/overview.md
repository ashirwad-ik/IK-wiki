# career-tools-fe — overview

Career Tools web app. Next.js 16 (App Router), React 19, TS strict, Tailwind 4 + shadcn/ui, TanStack Query, zod,
Vitest + Testing Library (jsdom), ESLint 9 + Prettier, npm, Node 22. Vercel deploy. Brand picked from hostname
(Dexity only in practice). Hub: [projects/career-tools.md](../../projects/career-tools.md).

Remote: `git@github-ik:ikickstart/career-tools-fe.git` (company identity `ashirwad-ik` / `github-ik`).

## What's already built (starter + skeleton)

- **Auth** through shared `auth.interviewkickstart.com`: Google/LinkedIn/Facebook SSO + email/password, sign-up, email
  verification (6-digit code when `REQUIRE_EMAIL_VERIFICATION`), password reset. FE never sees tokens (httpOnly cookies).
  `src/lib/auth.ts`, `/login`, `/login/callback`, `/signup`, `/forgot-password`. Profile sync: `POST /v1/auth/sync`.
- **`apiFetch`** (`src/lib/api.ts`): `credentials: 'include'`, one shared `POST /v1/auth/refresh` on 401 then retry;
  `SessionExpiredError` → login, `ServiceUnavailableError` → "try again".
- **Session** via `GET /v1/me` (`SessionProvider`); `(protected)` layout redirects signed-out → `/login?redirect=`.
- **Workspace shell** (`src/components/workspace/`: sidebar, top-bar, workspace-shell, tool-page, page-header,
  more-tools) at `src/app/(protected)/(workspace)/layout.tsx`. All 8 tool pages exist as **`coming-soon` stubs**.
- **Typed API clients** in `src/api/` (one file per resource, zod-validated, built on `request.ts` + `poll.ts`):
  `uploads.ts`, `resumes.ts`, `resume-content.ts`, `analyses.ts`, `jobs.ts`. **This is what the Resume UI wires into.**
- `src/config/tools.ts` — the tool registry (routes, labels, icons, colours, status). Menu/home/pages read it.
- Vercel deploy workflow, CI (lint/format/typecheck/test/build), Sentry (optional), husky pre-commit.

## Layout

`src/app` routes · `src/lib` (env, brand, redirect, api, auth) · `src/api` (BE clients) · `src/providers`
(Brand/Query/Session) · `src/components` (`auth/`, `workspace/`, `ui/` = shadcn) · `src/config/tools.ts` ·
`src/__tests__` (+ `helpers/contract-samples.ts` = contract sample answers for tests).

## Contract

`docs/api-contract.md` is the working API contract (copied from Madhav's contract page, 15 Dec). `docs/approach-PDC-642.md`
is the full FE approach/plan (routes map, building blocks, per-tool breakdown, phases, 12 open questions).

## Deploy

`qa` → `qa-career-tools.dexity.com` (Preview, aliased); `main` → production. `vercel.json` sets
`git.deploymentEnabled:false` (deploys only from the workflow). Required env: `NEXT_PUBLIC_DEFAULT_BRAND`,
`NEXT_PUBLIC_{IK,DEXITY}_API_BASE_URL`, `NEXT_PUBLIC_{IK,DEXITY}_AUTH_BASE_URL`; optional `NEXT_PUBLIC_SENTRY_DSN`.

## Conventions (from CLAUDE.md)

Never hard-code brand/domain/URL — use `useBrand()`/`brandConfig()`. BE calls only via `apiFetch` inside TanStack
Query hooks; never read cookies/tokens. URL redirect targets through `safeRedirect`. Log failures
`console.error('[career-tools] <what>', { ids })` — ids only. Import project files by **relative path, not `@/`**
(Vitest can't resolve `@/`). DOM tests start `// @vitest-environment jsdom`. Only `NEXT_PUBLIC_*` env, added to
`env.ts` + `check-env.mjs` + `.env.example` + README. Every change ships with tests; run `/check` before commit.
Prettier: no semicolons, single quotes, 120 cols.

Gotchas: [gotchas.md](gotchas.md).
