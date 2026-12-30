# Saving which interview questions were asked and answered (INV-1486)

- Parent work: PDC-800. PRs into `qa`, open on 2026-12-31: backend https://github.com/ikickstart/ik-ai-mock-interview-be/pull/84 (deploy first), worker https://github.com/ikickstart/uplevel-livekit-worker/pull/47. Branch `PDC-800` in both, based on production.
- Before: all rows in `ai_mock_interview_questions_asked` were `PLANNED`, with `asked_at` = launch time.
- After: the worker posts once at the end of the interview to `POST /interview/{id}/questions`. Status meanings are in the backend gotchas page.
- Checked locally with both services together. Not yet checked on QA.
- Left out: past interviews, dashboard cards, question selection.
