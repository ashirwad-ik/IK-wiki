# 2026-12-11 — INV-1274 production verification + shared-SHA release pattern + hint-persistence finding

## What shipped

INV-1274 (stuck-interview sweeper) is live on production and verified against the original tab-close repro.

- Fresh production interview `f8501851-a93f-4b73-a30f-866661172b19` (Behavioural, scheduled 60 min). Candidate closed the browser tab after ~2 min.
- Result on prod: `status = ABORTED`, `end_time = 2026-12-11 11:10:51 UTC`, `actual_duration_minutes = 2`, `report_status = READY`.
- 2 min (not 60) proves the close came through the real-time webhook path, not the sweeper safety net. Both halves of the fix are intact on production.

See [`../tickets/INV-1274.md`](../tickets/INV-1274.md) for the full writeup.

## Release pattern we had to invent: shared-SHA

PR #65 (the first production PR for this ticket, SHA `5e4567b`) sat stuck on `automation-testing-gate` "Expected — Waiting for status to be reported" for hours even with Ratul's approval. The reason — and the fix — are worth codifying.

### Why #65 was stuck

The gate is SHA-scoped: it checks whether the exact tip commit SHA of the PR has a recorded E2E pass from `deploy-qa`'s `e2e` job. The sweeper had been shipped to qa as 3 iterative feature commits (#62/#63/#64). The production PR was a fresh cherry-pick / re-apply onto `origin/production`, which produced a 4th brand-new SHA `5e4567b`. That SHA had never been on qa, so the gate was never going to see a pass for it. It wasn't a transient problem; it was structurally impossible.

### What we did

1. **PR #66** reverted #62/#63/#64 from qa in one PR (three `git revert -m 1 <merge-sha>` commits). Merged by the user.
2. Cut a fresh branch `INV-1274-stuck-interview-sweeper` off **`origin/production` tip**. Copied the final sweeper (5 files) in as **one commit** `e4cf74b` with author `Ashirwad <ashirwad.singh@interviewkickstart.com>`.
3. **PR #67** opened branch → qa, merged with **Create a merge commit** (preserves the branch commit's SHA in qa history). deploy-qa ran against qa, the `e2e` job recorded a pass against `e4cf74b`.
4. Smoke test on qa: `cccf653a-4900-4b15-9780-ec9911018d5a`, actual_duration=1 min, webhook-closed.
5. **PR #68** opened **the same branch** → production. Same tip SHA `e4cf74b`. Gate observed the recorded qa pass for `e4cf74b` and cleared automatically. Merged.

### Pattern and its limits

Codified in [`../workflows/automation-gate.md`](../workflows/automation-gate.md) as **Pattern A — shared-SHA release**, alongside **Pattern B — admin merge or revert-and-re-land** for when A doesn't fit. Three conditions must hold for A:

1. Final shape of the fix is known up front (no iterative debugging on qa).
2. The qa PR can be merged with Create-a-merge-commit (not Squash — squash invents a new SHA).
3. The branch is based on `origin/production`, not `origin/qa`.

Don't blanket-adopt it. Debugging-heavy tickets will violate condition 1. The real long-term fix belongs on the gate itself (compare tree content or a semantic hash instead of binding to a SHA) — worth raising with the gate owner (Dipen) whenever other infra feedback comes up.

## New finding: hints are not persisted on production

While verifying the above interview, noticed the hint usage wasn't recorded:

- `ai_mock_interview_hints` had zero rows for `f8501851-…`.
- The entire production `ai_mock_interview_hints` table has **0 rows total**, `MAX(served_at) = NULL`.

So this isn't specific to one interview — hint persistence looks broken (or never wired) on production. Possibilities worth investigating:
- Hint-request handler doesn't insert into `ai_mock_interview_hints` on prod.
- Hints are going to a different table or a different service (worker / lambda) that we haven't mapped.
- A feature flag or env var gating hint persistence is off on prod.

Out of scope for INV-1274 (per user); needs a fresh child ticket under INV-1248 to investigate the `/hint` request path in `ik-ai-mock-interview-be` + the worker and confirm where the write should happen. Not opened yet.

## Follow-ups

- Open a child ticket under INV-1248 for "hints not persisted on production" once the user confirms.
- Option B of INV-1274 (subscribe BE to LiveKit `participant_left` webhook) still gated on LiveKit project access from infra.
- INV-1273 (deploy report Lambda) is the only child of INV-1248 still open; needs the INV-1230 assignee for the Lambda repo + deploy mechanism before Phase 1 repro.
