# career-tools-be — overview

Career Tools API. Python 3.12, Django 5.2 LTS + DRF, Postgres 16 (psycopg 3), uv, ruff, pytest + pytest-django,
gunicorn + whitenoise, django-cors-headers, PyJWT, Sentry (optional). Docker/compose for local. Runs on IK-Common ECS
(ik-terraform `career-tools` stack). Hub: [projects/career-tools.md](../../projects/career-tools.md).

Remote: `git@github-ik:ikickstart/career-tools-be.git`.

## Apps / endpoints (all under `/v1/`, no trailing slash, authenticated by default)

- **accounts** — `User` keyed by token `sub`; `/v1/me`, `/v1/auth/sync` (profile sync), `/v1/auth/refresh`,
  `/v1/auth/logout`. Token: RS256, `kid` header, claims `sub`/`type`/`exp`, public key from
  `<AUTH_BASE_URL>/auth/public-key/` (cached 1 h).
- **resumes** — uploads (`/v1/uploads`, `/complete`, `/file`, presigned S3) + library
  (`/v1/resumes`, `/{id}`, `/primary`, `/copies`, `/tailor`). Sub-modules: files/storage (S3), extract/ocr/parsing/reading
  (OpenAI resume reading, OCR for scanned PDFs), scoring, roles, content, tasks. Views split in `resumes/views/`.
- **analyses** — `POST /v1/analyses` (`resume_review`, `job_match`), `GET /v1/analyses/{id}`. Pollable (queued →
  running → completed/failed). Results are placeholder logic in final shape.
- **jobs** — `GET /v1/jobs` (board/network/mine, filters, match ranking, pagination), `GET /v1/jobs/{id}`, add from
  pasted JD. `python manage.py seed_demo_jobs` seeds sample jobs on QA.
- **onboarding** — `GET /v1/onboarding/options`, `GET/PATCH /v1/me/onboarding`.
- **worker** — background task runner. `TASK_MODE`: `inline` (in request, local), `thread` (web-process pool), `sqs`
  (`QUEUE_URL` + `run_worker` command). `integrations/` has `aws.py`, `openai.py`.

The resume-first slice is **substantially built** (see commits INV-1309/-1310/-1311/-1312/-1351/-1352/-1354) and the
response shapes are pinned by end-to-end tests against the contract.

## Auth

Users sign in on auth.interviewkickstart.com (cookies `access_token` 15 min / `refresh_token` 30 days on brand parent
domain). Every `/v1/` endpoint reads the token from the cookie (else `Authorization: Bearer`), verifies RS256, user =
`sub`; first authed request creates the `accounts.User`. `/v1/auth/refresh` re-exchanges the refresh cookie.

## Settings & deploy

All settings read once in `config/env.py`. Deployed: task gets `SETTINGS_SECRET_ARN` → Secrets Manager
`career-tools/<env>/backend`. Local: env then `.env`. Key vars: `DJANGO_SECRET_KEY`, `DATABASE_*` (`career_tools`),
`AUTH_BASE_URL`, `AUTH_INTERNAL_API_KEY` (optional, lets `/v1/auth/sync` read name/email from auth service),
`CORS_ALLOWED_ORIGINS`, `RESUMES_BUCKET` + `UPLOAD_*`, `QUEUE_URL`/`TASK_MODE`, `OPENAI_API_KEY`/`OPENAI_*_MODEL`,
`SENTRY_DSN`. **Names only — never values.** Deploy: `qa` branch → QA (`deploy-qa.yml`: OIDC role, ECR push, migrate
task on Fargate, rolling deploy); `main` prod workflow not added yet. Health: `GET /healthz`. Admin: `/ops/`.

## Conventions

DRF views under `/v1/`, authed by default, `request.user` = `accounts.User`, never read token/cookies directly. Every
endpoint has a test (happy path, 401, invalid input, each handled failure); other services faked at HTTP layer. Settings
only via `config/env.py`. Raise DRF exceptions, never swallow. Logs: `logger.<lvl>("<area>.<event>", extra={...})`, ids
only. Calls to other services pass a `timeout`. Model changes ship a migration (`makemigrations --check` clean). Run
`/check` before finishing.

Gotchas: [gotchas.md](gotchas.md).
