# 2026-12-24 — INV-1449 recent resumes + reload persistence; gate Update-branch trap

Repos: ai-mock-interview-fe-v2, ik-ai-mock-interview-be.
- Shipped to qa and raised production PRs: BE #75 (single commit `11b523a`, shared SHA with qa PR #72), FE #59 (INV-1449 commits only, cherry-picked onto main).
- New endpoint `GET /documents?document_type=RESUME` (24h, de-duped by sha256, PARSED only). FE dropdown uses design-system Select; height bounded by viewport only.
- Gotchas folded into fe-v2 gotchas (e2e unmocked 401, URL-param config restore, UTC-without-marker timestamps).
- Gate: clicking GitHub's Update branch on a production PR creates an unseen SHA (INV-1436 #71). Fix is a no-op qa PR from the same branch (#76) merged with a merge commit. Documented in workflows/automation-gate.md.
- Jira: INV-1449 description rewrite (scope, PRs, SP 0.25 -> 1 vs FE "Build a section ... connect to an existing API") drafted; Jira write was blocked by connector permissions, user pastes manually.
