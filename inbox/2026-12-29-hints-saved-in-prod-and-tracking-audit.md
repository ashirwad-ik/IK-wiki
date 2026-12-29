# AIMI hints saved in production + tracking audit (PDC-800)

## Hints: fixed and verified in production (2026-12-29)

- **Cause:** the worker had no `BACKEND_URL` / `CENTRAL_AUTH_INTERNAL_API_KEY` in production, so hints were shown but never saved. The values were added to the worker's `PROD_ENV_FILE` GitHub secret on 2026-12-14, but the production deploys that day (#22, #23) failed, so they never went live.
- **Why the deploys failed:** the workflow installs the latest LiveKit CLI each run. CLI 3.0 needs a signed-in user unless `LIVEKIT_LEGACY_AUTH=1` is set.
- **Fix:** [worker PR #44](https://github.com/ikickstart/uplevel-livekit-worker/pull/44) sets that variable in both deploy workflows (QA via PR #45). `deploy-prod` #24 succeeded 2026-12-29 09:56 UTC (3:26 PM IST).
- **Evidence:** `ai_mock_interview_hints` had 0 production rows before, 13 after, across three test interviews:
  - `682394d7-65b4-4b71-991b-b22132a9a1d1`: 5 `hint_requested` events in BigQuery, 5 rows saved, same question index and tier. Primary evidence.
  - `a1c4b981-b6fd-4f1d-bf1b-05c9a81e5385`: 4 rows.
  - `ca0f8986-ac6a-4c6c-824a-7c4eaeb0c831`: 4 rows.
- `served_at` is NULL on all 13 rows; use `created_at` for the time.
- Hints used before this deploy cannot be recovered; only the clicks exist (BigQuery `hint_requested`).
- **Not yet checked:** that the score penalty shows on a production report. It is applied when the report is read, not stored in MySQL. Until now it had no rows to act on in production.

## Tracking state of the other PDC-800 items (checked 2026-12-29)

- **Questions asked/answered:** every `ai_mock_interview_questions_asked` row is `PLANNED` in QA and production; nothing updates it. The worker knows what was asked (`utils/session_store.py`) but does not tell the backend.
- **Session end reason:** in BigQuery events only (`source` in `event_data`); "questions ran out" is not a separate reason.
- **Interruptions/silence:** worker code sends to Langfuse; production data not confirmed; longest silence not measured.
- **Code editor:** no per-run tracking for analytics, no language field.
- **Resume/JD:** upload and processing recorded; whether the interviewer used them is not.
- **Rating box:** ratings saved; no event when the box is shown.
- **Report failure reason and time:** not stored. The report generator tells a too-short transcript from a real error, but sends both to the backend as `FAILED`.
- **Staff/test flag on events:** not built. Dashboard 381 already excludes staff through its Excluded Accounts list.

## Useful pointers

- Metabase DB 22 is BigQuery; `Tech_ML_Projects.ai_mock_interviewer_analytics` holds frontend events, interview id is in `path`. It cannot be joined to MySQL in one card.
- Report generator source is on `uplevel-lambdas` branch `UPLEVEL-4115-reportgen-lambda` (`ai-mock-interview-report-generation/main.py`); `main` has only a placeholder. Deployed version not confirmed.
