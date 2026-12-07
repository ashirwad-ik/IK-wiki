# 2026-12-07 — CareerOps sunset: closing INV-1073 / INV-1188 / INV-1235

## Decision (manager call, verbal)

CareerOps as a product is being superseded by an upcoming revamp (new tool).
The current `career-ops` repo is expected to be deprecated. All three
Langfuse-adjacent CareerOps tickets are being closed with final-state
comments so Jira history reflects actual delivered scope.

## INV-1073 — Prompt migration + tracing  →  DONE

Completed end-to-end:
- Langfuse tracing on all 4 OpenAI call-sites + `@observe` on 2 Celery
  entry points (`run_resume_analysis_task`, `generate_rewrite_task`).
- 5 prompts migrated to Langfuse Prompt Management (chat type, v1 byte-identical).
- Code swapped to `langfuse.get_prompt(..., label="production").compile(...)`
  with `langfuse_prompt=` passed on `responses.parse`.
- PRs: career-ops#12 (merged), #13 (merged), #14 (merged); rollup #15
  (status last seen OPEN — verify in GH before posting close comment).

## INV-1188 — Golden dataset  →  CLOSED, scope reduced

Local work completed; **Langfuse upload step dropped** per sunset.
- Scope: 3 prompts (profile_extraction, job_analysis, resume_rewrite); OCR
  stayed dropped (prod errors on image PDFs).
- Data pulled from BQ `ik-marketing-data` (Resume Analysis 4045 +
  GQL data 5786) and CareerOps-Prod Postgres (Metabase DB 32).
- Decryption coordinated with Utkarsh (he has the Fernet / `v1:` keys):
  - 150/150 BQ resumes decrypted (round 1).
  - 22/75 Postgres resumes decrypted (round 1 — my ID list bug;
    I had sent `rewrite_id` thinking it was `analysis_id`).
  - 53 remaining Postgres IDs scripted in
    `career-ops/data/for_utkarsh/decrypt_postgres_v2.py` but never sent
    because the ticket was sunset the same day.
- Pipeline: `career-ops/data/scripts/01_merge_decrypted.py` (dedupe + merge
  decrypted text) → `02_pii_strip.py` (regex mask of email / phone / URL).
- Final local golden CSVs under `career-ops/data/clean_pii/`:
  150 profile_extraction + 100 job_analysis + 22 resume_rewrite.
- Known lineage gotcha (recorded so no one re-derives it):
  **`resumes_resumerewrite.id` ≠ `resumes_resumeanalysis.id`** — two
  different PK namespaces. Join via `rr.analysis_id` on the rewrite table.

## INV-1235 — Langfuse evals  →  WON'T DO

Depends on INV-1188's upload step (dropped). Scoring strategy was scoped
(code-only on profile_extraction + job_analysis; code + LLM-judge on
resume_rewrite's 2 free-text fields) but no evaluator code was written.
Closed as superseded by the new initiative.

## Data handling note

`career-ops/data/` is gitignored. Contains decrypted PII (real names,
emails, phones — URL/email/phone masked in `clean_pii/` only). Per
Utkarsh's handoff message: delete local copies once no longer needed.
Deletion pending.

## Files touched this session

- `career-ops/data/raw/` — pulled CSVs + 2 decrypted JSONLs from Utkarsh
  (Drive links expire 2026-12-18).
- `career-ops/data/clean/` — merged (decrypted text joined in).
- `career-ops/data/clean_pii/` — PII-stripped final CSVs.
- `career-ops/data/scripts/01_merge_decrypted.py`,
  `02_pii_strip.py` — reproducible pipeline.
- `career-ops/data/for_utkarsh/decrypt_postgres_v2.py` — 53-ID follow-up
  decrypt (not sent; project sunset).
