# career-tools-be — gotchas

- **Uploads need S3 configured.** `POST /v1/uploads` answers 503 `uploads_unavailable`/`storage_unavailable` while
  `RESUMES_BUCKET` is empty. Local S3 via `AWS_ENDPOINT_URL` (e.g. a MinIO/localstack) or a real bucket.
- **`TASK_MODE` controls where background work runs.** `inline` only for local request-time runs; `thread` for the web
  process pool; `sqs` needs `QUEUE_URL` and a separate `run_worker`. Parse/analysis/tailor/JD-read are all async (202).
- **Scores, ATS checks, suggestions, job keywords are placeholder logic** — in the final response shape, but not real
  intelligence yet. Backend still owns scoring; FE only draws bands/shapes.
- **Resume reading uses OpenAI** (`OPENAI_API_KEY`, `OPENAI_PARSE_MODEL`, `OPENAI_OCR_MODEL`) with OCR fallback for
  scanned PDFs. Empty key → reading can't run locally.
- **Job ids are integers**, everything else (resume/upload/analysis) UUID. Jobs also carry a display `code` (`"J3"`).
- Tests need Postgres running (`docker compose up -d db`) and settings from env/`.env`.
- Prod deploy workflow (`main`) **does not exist yet** — only QA (`deploy-qa.yml`). Prod added once ik-terraform prod
  stack is applied.
- Anything in progress after 15 min is marked failed; poll GETs stop client-side at 3 min.
- **Job board sync has no scheduler.** `jobs/career_ops.py` refreshes when someone opens the board (`refresh_if_due`), and deletes jobs that closed at the source (`Resume.job` becomes null).
- **Match score depends on `Job.keywords`.** One keyword gives either 35 or 98, so synced jobs need keywords from the description too, not only the source's skill tags.
- **Network jobs on QA are samples** from `seed_demo_jobs` (`demo-*`). Up Level source notes: [inbox/2026-12-24](../../inbox/2026-12-24-network-jobs-from-uplevel.md).
- **Branches off a near-empty `main`:** ruff I001 fires because app modules missing from the branch sort as third-party. That's a false alarm; don't `--fix`.
- **Projects have a single `url`;** Markdown is kept only in the summary, bullets and descriptions.
