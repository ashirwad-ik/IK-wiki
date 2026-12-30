# 2026-12-31 — INV-1471 hard stop + Sphere workspace tracking

- Hard stop (BE #82) merged to qa and proven on QA: interview `482e2aed…` ended 45:00 after start, COMPLETED, report READY.
- FE showed "Agent Disconnected" on the time-up end; fix in fe-v2 #77 routes to the existing InterviewStateGate view.
- Sphere workspaces now recorded in `ai_mock_interview_sphere_workspaces` (BE #83, migration 021); revive after restart; `retention_time_total`; one-time cleanup script.
- Re-confirmed from code: `build-qa`/`deploy-qa` only build and swap the ECS image; the Dockerfile CMD is plain uvicorn. Migrations are run by hand. Merging to qa does not deploy (workflow_dispatch), so the order is merge → migration → build/deploy.
- MySQL gotcha: a downgrade that drops an index used by a foreign key fails (error 1553); drop the table instead.
