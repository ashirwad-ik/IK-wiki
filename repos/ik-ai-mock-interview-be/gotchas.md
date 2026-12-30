# ik-ai-mock-interview-be — gotchas

Running list of surprises. Add dated inline notes freely.

## 🔥 `SessionLayer.get_session()` returns a NEW session per call when no session is injected (2026-12-10, INV-1274)

Outside FastAPI's DI path — e.g. instantiating `WebhookService(db_session=None)` from a background task — `SessionLayer.get_session()` calls `SessionLocal()` on every access. `transaction_scope(session_A)` commits A (nothing was written on it); the repository's UPDATE then runs on session B and is silently rolled back when B is garbage-collected. Symptom: the code runs, logs success, DB shows no change.

**Rule:** any service invoked outside a FastAPI route (background task, lifespan hook, standalone script) must pass an explicit session into the service, and close it in `finally`:

```python
from database.session_layer import new_session
session = new_session()
try:
    WebhookService(db_session=session).some_batch_job(...)
finally:
    session.close()
```

See `main.py::_run_stuck_interview_sweep` for the canonical pattern.

## 🔥 Batch transactions get poisoned by one locked row (2026-12-10, INV-1274)

Running N UPDATEs inside a single `transaction_scope` means one row that hits `innodb_lock_wait_timeout` rolls back the whole batch — no rows written, Sentry shows one `TimeoutError → OperationalError → OperationalError → DataBaseError` chain. For any sweeper / batch job over rows that might carry zombie locks, open a **separate `transaction_scope` per row** and per-row `except Exception: logger.exception(...); skipped.append(id)` so one bad row only skips itself. See `services/webhook/terminate_session_webhook.py::sweep_stuck_interviews`.

## 🔥 Branch off `qa`, not `main`

**Discovered 2026-11-20.** `main` is only used for infra / CI batched work (last entries are all `PF-9` CI conversion). Product feature PRs merge **directly to `qa`** on this repo. Branching from `main` picks up every main-only commit your feature doesn't own and makes the PR diff against `qa` look like 171 files / 15k lines when the real change is ~10 files.

`qa` is ahead of `main` by ~100 commits at any given time. Check `git log --oneline origin/qa ^origin/main` to see the divergence yourself.

## 🔥 Deploy workflow is `workflow_dispatch` only + guarded to `qa`

The `.github/workflows/deploy-qa.yml` job starts with:

```yaml
if [ "${{ github.ref }}" != "refs/heads/qa" ]; then exit 1; fi
```

So:
- You must click Run workflow manually (nothing auto-triggers deploy on merge).
- The branch selector in the GitHub UI must resolve to `qa`. Running from a feature branch or `main` is rejected at step 1 of the job.
- Merge your PR to `qa` first → then Run workflow.

## 🔥 Alembic migrations are NOT run by the deploy workflow

The deploy only ships the ECS task image. **DevOps runs the migration manually** after deploy: `python scripts/migration_helper.py migrate` against QA MySQL (or the equivalent ECS exec). Without it, any endpoint relying on the new schema will 500 on INSERT.

Flag the migration explicitly in the PR description so DevOps picks it up.

Re-checked 2026-12-31 (INV-1471): `build-qa.yml` builds/pushes the image, `deploy-qa.yml` swaps the ECS task image, the Dockerfile `CMD` is plain `uvicorn`, and nothing calls `migration_helper`/`upgrade_database` at startup. `MIGRATION_CUTOVER` is the real-deploy switch, not a DB migration. Merging to `qa` does not deploy, so the safe order is: merge → DevOps runs the migration → build-qa → deploy-qa. (The ECS task definition lives in AWS and could override the command; not visible from the repo.)

## MySQL: a downgrade can't drop an index a foreign key uses

`op.drop_index` on the FK column's index before `op.drop_table` fails with error 1553. Drop the table directly (its indexes go with it). Found while testing migration `021` (INV-1471) up/down on local MySQL; `017`'s downgrade has the same shape.

## `commit-lint` CI is a branch-name regex, not commit-message

The job name is misleading. The actual check is:

```
RX='((FRON|MLE|UC|UG|UL|UO|UPST|ST|SET|IET|UPLEVEL|CP|INV|revert|PF|TA|AA|OG|PDC)-[0-9]+)|qa|staging|main|master|production|migration/.*'
echo "$BRANCH" | grep -qE "^${RX}$"
```

Branch must match that regex at the start. `feat/INV-1187-...` fails because of the `feat/` prefix. Name branches `INV-1187-...` (or whichever ticket prefix) directly.

Only BE and FE enforce this; Worker didn't at one point but was added later.


## 🔥 `authentication_user` table is reflected at import time

**Impact: can't import `main` without MySQL that already contains `authentication_user`.** Not created by this repo's migrations — owned by another service.

- Where: `models/ai_mock_interview_user_auth_model.py` — `Table("authentication_user", ..., autoload_with=engine)` at class-definition time.
- Why it hurts: merely importing the module opens a DB connection and reflects the table.
- Workaround for local dev: get a seed/dump from the service that owns the table and load it into `sessionlayer_db` before running migrations or uvicorn.
- **Open question for manager:** which service owns `authentication_user`; is there a seed/dump; or should local use a shared dev MySQL?

## Python 3.14 can't build the deps

`pydantic==2.11.7` → `pydantic-core` has no 3.14 wheel, and its Rust/PyO3 build rejects 3.14. **Pin to Python 3.12.** `uv venv --python 3.12 .venv` works cleanly.

## AWS env vars use the `_1` suffix

Code reads `AWS_ACCESS_KEY_ID_1`, `AWS_SECRET_ACCESS_KEY_1`, `AWS_DEFAULT_REGION`. The README sample `.env` shows `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_REGION` — **stale, do not copy**. No `.env.example` in repo.

## Migrations go through a helper, not `alembic` directly

`scripts/migration_helper.py migrate` injects `sqlalchemy.url` from `DATABASE_URL` (alembic.ini is blank). Raw `alembic upgrade head` will fail.

## Scoped SQLAlchemy sessions only

Use `session_manager` from `database/session_layer.py`. **Never construct a raw `Session`** — pool + scoping is handled centrally.

## CORS is `*` + credentials

`CORSMiddleware(allow_origins=["*"], allow_credentials=True)` is browser-rejected. Real origins must be allow-listed at the ALB/gateway layer (unconfirmed). See [`integrations.md`](integrations.md).

## `MIGRATION_CUTOVER` controls whether deploys actually deploy

When the repo variable is `false`, dispatched `deploy-*` workflows run in shadow mode (image tagged `shadow-<sha>`, no ECS update). A green dispatch is not proof of a real deploy. Confirm the variable's current state before assuming. It also decides whether `automation-testing-gate` fires: shadow `deploy-qa` leaves the gate "Expected" forever. See [`../../workflows/release-flow.md`](../../workflows/release-flow.md).

## README is stale in places

The README references "Lambda" framing — the actual runtime is ECS. Treat the README as background colour, not ground truth.

## No tests, no linter config

Nothing runs on PR besides commit-lint. Adding a test locally is fine; confirm house test approach with the manager before committing a test suite.

---

## Open questions for manager (unresolved)

- Ownership + bootstrap of `authentication_user`.
- Where real FE/admin origins are allow-listed (CORS).
- Current state of `MIGRATION_CUTOVER`.
- Testing policy + preferred framework.
- Secrets delivery for dev/QA (Cognito pool, LiveKit, AWS, DynamoDB tables, S3 bucket).

## feedback-status path and QA deploy (INV-1157)

The FE gate calls `GET /interview/{id}/feedback-status` (short path). The `/user/{user_id}/...` variant 404s from the FE, which made the gate always show. If this endpoint is not deployed to QA, the response reads as "not submitted" and the report gate reappears. Deploy BE (`deploy-qa`) before testing FE. See [`../ai-mock-interview-fe-v2/overview.md`](../ai-mock-interview-fe-v2/overview.md) and [`../../workflows/release-flow.md`](../../workflows/release-flow.md).

## LiveKit `empty_timeout` + `room_finished` cascade (2026-11-13, unresolved)

Native "Leave site?" dialog hitches WebRTC → agent worker leaves → `empty_timeout` → `room_finished` → interview `ABORTED`. Canonical write-up in [`../../services/livekit.md`](../../services/livekit.md#stay--hitch-cascade-unresolved-2026-11-13).

## Handler pitfalls found in INV-1157 (2026-11-10)

All three surface to the client only as `{"code":"UNEXPECTED_ERROR","message":"Service unavailable"}` (503); the real error is in logs/Sentry.

- **`login_source` kwarg:** `@require_authentication()` injects `login_source` into every handler (from the "support both login" change). A handler without `login_source: str = None` raises `TypeError: unexpected keyword argument 'login_source'`.
- **`Depends(get_service(Service))`, no lambda:** `get_service(Service)` already returns a FastAPI dependency. `Depends(lambda: get_service(Service))` injects the function, giving `AttributeError: 'function' object has no attribute ...`.
- **Route prefix:** use the short path `/interview/{id}/...` to match the FE and other routes, not `/user/{user_id}/...`.
- Sentry: check only after `deploy-qa` and after hitting the endpoint. Unrelated noise: `/auth/refresh` NotAuthorized (token expiry).

## `ai_mock_interview_questions_asked` statuses (INV-1486, PRs open 2026-12-31)

- `PLANNED` = saved at launch and never reached. The worker reports the rest when the interview ends: `COMPLETED` = the learner replied (not that the answer was right), `ASKED` = no spoken reply, `SKIPPED` = passed over.
- `asked_at` is the launch time for `PLANNED` and `SKIPPED` rows, and for every row saved before this change. Filter by status before using it as a real time.
- Question selection treats every status as seen, so a learner is steered away from planned questions they were never asked. Left as is.
- Guests get no `PLANNED` rows at launch, so their interviews only have rows for questions that were asked.
- Local tests need `DATABASE_URL` set to a SQLite file holding `learning_topic` and `authentication_user` tables, because `tests/conftest.py` imports the models.
