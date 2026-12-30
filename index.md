# Index

Catalog. One line per page. Start here.

## Projects

- [`projects/career-tools.md`](projects/career-tools.md) — **Career Tools (PDC-642)** lead-magnet workspace (Dexity). Hub: scope (resume-first), phases, branches, deploy, artifacts, open questions. Ashirwad owns the Resume FE+integration.

## Repos

- [`repos/career-tools-fe/overview.md`](repos/career-tools-fe/overview.md) — Career Tools FE: Next.js 16, Vercel, workspace shell + typed API clients. Resume, Jobs, Roadmap, Salary pages built 2026-12-16 (uncommitted; see inbox/2026-12-16-career-tools-fe-pages-built.md).
- [`repos/career-tools-fe/gotchas.md`](repos/career-tools-fe/gotchas.md) — FE traps: no localhost sign-in, no `@/` in tests, S3 PUT bypasses `apiFetch`, polled background work.
- [`repos/career-tools-be/overview.md`](repos/career-tools-be/overview.md) — Career Tools BE: Django 5.2 + DRF, Postgres, ECS; resume/jobs/analyses/onboarding endpoints built.
- [`repos/career-tools-be/gotchas.md`](repos/career-tools-be/gotchas.md) — BE traps: S3/TASK_MODE config, placeholder scoring, OpenAI resume reading, no prod deploy workflow yet.
- [`repos/ik-ai-mock-interview-be/overview.md`](repos/ik-ai-mock-interview-be/overview.md) — BE: FastAPI, MySQL, Cognito, LiveKit.
- [`repos/ik-ai-mock-interview-be/architecture.md`](repos/ik-ai-mock-interview-be/architecture.md) — BE components, data flow, request lifecycle.
- [`repos/ik-ai-mock-interview-be/conventions.md`](repos/ik-ai-mock-interview-be/conventions.md) — BE commit style, PR flow, CI.
- [`repos/ik-ai-mock-interview-be/integrations.md`](repos/ik-ai-mock-interview-be/integrations.md) — BE external connections.
- [`repos/ik-ai-mock-interview-be/gotchas.md`](repos/ik-ai-mock-interview-be/gotchas.md) — BE known blockers.
- [`repos/ai-mock-interview-fe-v2/overview.md`](repos/ai-mock-interview-fe-v2/overview.md) — **Live FE (V2)**: `main`/`qa`, Vercel deploy, exit surfaces, feedback gate.
- [`repos/ai-mock-interview-fe-v2/gotchas.md`](repos/ai-mock-interview-fe-v2/gotchas.md) — FE traps: Focus Mode z-stacking vs the Sphere IDE overlay, hint index mismatch, the `next dev` e2e nudge.
- V1 FE archived → [`repos/_archived/ik-ai-mock-interview-fe/`](repos/_archived/ik-ai-mock-interview-fe/) (superseded by V2).
- [`repos/uplevel/gotchas.md`](repos/uplevel/gotchas.md) — Up Level core app: QA deploy is manual, where settings come from, internal endpoints, local testing.

## Workflows

- [`workflows/release-flow.md`](workflows/release-flow.md) — QA-first release flow, branch-base rule, CI gate, Jira mapping.
- [`workflows/story-pointing.md`](workflows/story-pointing.md) — Story pointing guide (0.25–3 SP). Source: Confluence PM.
- [`workflows/ticket-descriptions.md`](workflows/ticket-descriptions.md) — When to update a Jira description; required sections; sizing-justification template; handling the SDLC bot.
- [`workflows/code-review-learnings.md`](workflows/code-review-learnings.md) — **Read before writing code, raising a PR or reviewing code.** Checklist and learnings from PR review comments, all repos.
- [`workflows/automation-gate.md`](workflows/automation-gate.md) — The rebase trap: green MR to `main` blocked by E2E gate; why SHAs change on rebase; how to re-promote through staging.

## Services

- [`services/cognito.md`](services/cognito.md) — Cognito JWT verification.
- [`services/livekit.md`](services/livekit.md) — Real-time rooms, tokens, webhooks, hitch cascade.
- [`services/sentinel.md`](services/sentinel.md) — Auth service (`ik-auth` repo): login, cookies, `source_app`, account and Salesforce sync behaviour.
- [`services/s3.md`](services/s3.md) — Transcript storage.
- [`services/dynamodb.md`](services/dynamodb.md) — Reports + user metadata.
- [`services/sentry.md`](services/sentry.md) — Error tracking (FE).
- [`services/langfuse.md`](services/langfuse.md) — LLM observability + prompts (Resume Analyzer done; CareerOps via INV-1073).
- [`services/metabase.md`](services/metabase.md) — Metabase DB names for AIMI (QA = `Uptest DB`, prod = `Uplevel`) + where to look for logs.

## Integrations

- [`integrations/fe-be-contract.md`](integrations/fe-be-contract.md) — FE ↔ BE: URLs, auth, API key, LiveKit handshake.
- [`integrations/career-tools-contract.md`](integrations/career-tools-contract.md) — Career Tools FE↔BE: resume flow, object shapes, what's not in the contract yet.

## Environment

- [`env/README.md`](env/README.md) — Env-var registry. Names only, never values.

## Tickets

- [`tickets/INV-1156.md`](tickets/INV-1156.md) — FE feedback gate on report (V2 PRs #3–#7 merged; prod #8 open; PM redesign may supersede).
- [`tickets/INV-1157.md`](tickets/INV-1157.md) — BE feedback-status endpoint (prod PR #32 open, QA-verified).
- [`tickets/INV-1073.md`](tickets/INV-1073.md) — CareerOps → Langfuse tracing + prompts — **DONE 2026-12-07** (career-ops PRs #12 #13 #14, rollup #15).
- [`tickets/INV-1188.md`](tickets/INV-1188.md) — CareerOps golden dataset — **CLOSED 2026-12-07, scope reduced** (local CSVs delivered; Langfuse upload dropped — CareerOps sunset).
- [`tickets/INV-1235.md`](tickets/INV-1235.md) — CareerOps Langfuse evals — **WON'T DO 2026-12-07** (depends on INV-1188 upload; CareerOps sunset).
- [`tickets/INV-1183.md`](tickets/INV-1183.md) — Tab close: native prompt only (fe-v2 PR #22).
- [`tickets/INV-1185.md`](tickets/INV-1185.md) — "Before you go" card on focus-leave (fe-v2 PR #22).
- [`tickets/INV-1186.md`](tickets/INV-1186.md) — End-click confirmation below 25% elapsed (fe-v2 PR #22).
- [`tickets/INV-1187.md`](tickets/INV-1187.md) — **DONE** · PDC-490 hint feature: candidate-picks picker, score penalty subtracted at report time, consolidated release PRs open (FE #43 → main, BE #59 → production, Worker #33 → main).
- [`tickets/INV-1274.md`](tickets/INV-1274.md) — LiveKit webhooks not reaching backend: stuck-interview sweeper (in-process asyncio on BE lifespan). **DONE 2026-12-11** (prod PRs #67 qa + #68 production, shared SHA `e4cf74b`).
- [`tickets/INV-1449.md`](tickets/INV-1449.md) — Guest reload persistence + recent-resume dropdown (US-7/US-8): BE `GET /documents`, FE picker; prod PRs BE #75, FE #59 open; SP 1.
- [`tickets/INV-1471.md`](tickets/INV-1471.md) — Hard stop at scheduled time (BE #82, merged qa, tested) + Sphere workspace table/revive/retention/cleanup (BE #83, migration 021) + FE time-up view (fe-v2 #77); SP 2.
- [`tickets/INV-1381.md`](tickets/INV-1381.md) — Focus Mode question/transcript split + hint UX overhaul (origin: normal-view hint-card overlap). **QA-done 2026-12-15**, prod PR #55 → main open (fe-v2 PRs #48–#54 merged to qa). SP 2.
- [`inbox/2026-12-29-hints-saved-in-prod-and-tracking-audit.md`](inbox/2026-12-29-hints-saved-in-prod-and-tracking-audit.md) — Hints now saved in production (cause, fix, evidence interview IDs) + state of every PDC-800 tracking item.
- [`inbox/2026-12-24-network-jobs-from-uplevel.md`](inbox/2026-12-24-network-jobs-from-uplevel.md) — Up Level jobs as the source for Career Tools Network jobs: APIs, data, existing sync pattern.
- [`inbox/2026-12-22-inv-1291-resume.md`](inbox/2026-12-22-inv-1291-resume.md) — Resume QA delivery and inline formatting follow-up.
- [`tickets/INV-1291.md`](tickets/INV-1291.md) — Career Tools Resume section FE + integration (Ashirwad). QA delivery through PR #16, plus the inline formatting backlog.
- [`tickets/INV-1467.md`](tickets/INV-1467.md) — /connect scan-to-log-in QR (Done, live on prod): device-link, `?e=` environment, PRs #60–#69.
- [`tickets/INV-1479.md`](tickets/INV-1479.md) — email code on sign-up + mandatory phone number: tested on QA, production PR #74 open.
  - [`tickets/INV-1291-session-2026-12-17.md`](tickets/INV-1291-session-2026-12-17.md) — fresh-agent handoff: current worktree state, in-flight uncommitted work (artifact-style editor rewrite, sticky layout, MoreTools placement, mock resumes, target-context page), QA parser blocker, standing user rules.
- [`tickets/INV-1248.md`](tickets/INV-1248.md) — Resume bold text, profile links, project GitHub link (Ashirwad). On `qa`; production PRs FE #25, BE #15.
- [`tickets/INV-1273.md`](tickets/INV-1273.md) — Career Tools Network jobs from Up Level (Ashirwad). Backend PR open to `qa`; the Up Level feed is not built yet.
- [`tickets/INV-1292.md`](tickets/INV-1292.md) — Career Tools create-new-resume flow (Ashirwad). **To Do**, no PR.
- [`tickets/INV-1464.md`](tickets/INV-1464.md) — Deploy report-generation Lambda fix for code spilling between interviews (B2/D-8). Code confirmed fixed, not yet deployed to QA/prod. Supersedes INV-1230/INV-1273 numbering.

## Operational

- [`README.md`](README.md) — Team-facing explainer.
- [`CLAUDE.md`](CLAUDE.md) — Agent routing + rules.
- [`log.md`](log.md) — Append-only changelog.
