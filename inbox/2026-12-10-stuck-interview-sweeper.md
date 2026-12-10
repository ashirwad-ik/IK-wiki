# 2026-12-10 — INV-1274: stuck-interview sweeper + two SessionLayer traps

## What shipped

An in-process `asyncio` background sweeper on the AIMI BE's FastAPI `lifespan`, running every 5 minutes on every replica. It finds any `ai_mock_interviews` row still `IN_PROGRESS` past `start_time + scheduled_duration_minutes + 15 min` grace and flips it to `ABORTED` via the same atomic `terminate_if_in_progress` UPDATE the `room_finished` webhook uses — race-safe with a late webhook on the same row. QA-merged + deployed. Production PR open (#65).

## Why the bug existed

LiveKit's `room_finished` webhook is the only signal the BE gets that an interview has ended. On ungraceful disconnects (force-quit the browser, close the laptop, lose network) the webhook sometimes never arrives — the AI worker is still a participant so `empty_timeout` never elapses, and if the client dies ungracefully no `disconnect` event is sent. The row stays `IN_PROGRESS` with `end_time = NULL` forever, is missing from History, and the report page spins on "Generating your analysis report". Audit findings **D-9** and **RP-7** from 2026-11-25 both trace to this one failure mode.

## Why this is a backstop, not the root fix

Root-cause fix is subscribing the BE to LiveKit's `participant_left` webhook so the close fires within seconds of the candidate disconnecting, regardless of room state. That needs LiveKit project access we don't have today — tracked as a follow-up.

The sweeper closes the user-visible symptom (stuck rows → terminal state within ~5 min of deadline) without needing any infra change.

## Two SessionLayer traps hit during verification

Both landed as follow-up PRs (#63 and #64) before the sweep actually wrote. Add to BE gotchas.

**Trap 1 — `SessionLayer.get_session()` returns a fresh session per call when no session is injected.** Outside FastAPI's dependency injection, instantiating any service with `db_session=None` makes `SessionLayer` call `SessionLocal()` on every `.get_session()` access. `transaction_scope(session_A)` commits session A (with no writes); the repository's UPDATE then runs on session B and is silently rolled back on GC. Symptom: sweep logs say it ran, DB shows nothing changed. Fix: pass a real `new_session()` into the service when invoked from a background task, and close it in `finally`.

**Trap 2 — one shared transaction across a batch gets poisoned by a single lock-wait timeout.** The first sweep implementation ran all N UPDATEs under one `transaction_scope`. One historical zombie row holding its row lock → MySQL `innodb_lock_wait_timeout` fires on that UPDATE → the entire batch rolls back → no rows swept, Sentry shows one `DataBaseError` chain `TimeoutError → OperationalError → OperationalError → DataBaseError`. Fix: open a separate `transaction_scope` per row, log and skip on exception.

## Evidence on QA

Seven rows swept cleanly on the first post-deploy sweep:

| Interview ID | Round · Topic | start → end (UTC) |
|---|---|---|
| `5bbf622c-…` | DSA · DP | 2026-11-23 18:48 → 19:48 |
| `44744e32-…` | ML · Deep Learning *(audit D-9)* | 2026-11-25 12:04 → 13:04 |
| `47438427-…` | ML · NLP *(audit D-9)* | 2026-11-25 12:31 → 13:31 |
| `1ef36379-…` | DSA · DP | 2026-11-27 11:43 → 12:43 |
| `0d22e685-…` | ML · CV | 2026-11-27 12:34 → 13:34 |
| `bc6d53e8-…` | Behavioural | 2026-12-04 04:17 → 05:17 |
| `2741c5b5-…` | Behavioural *(Dec-10 reproduction)* | 2026-12-10 08:28 → 09:28 |

Regression check: fresh ML · Generative AI interview `bcb304e1-…` closed via the normal webhook in **3 min** (honest duration, not 60) — webhook happy path is intact.

## Follow-ups

- Production PR #65 waiting on admin-merge (automation-testing-gate "Expected" is documented; see `workflows/release-flow.md`).
- Open a ticket for LiveKit `participant_left` subscription once infra grants worker-repo / LiveKit project access.
