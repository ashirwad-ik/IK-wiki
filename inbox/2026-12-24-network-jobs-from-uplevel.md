# Network jobs from Up Level — investigation (no code, no ticket yet)

Repos read: `uplevel` (`master`), `career-tools-be` and `career-tools-fe` (`origin/qa`). Goal: show Up Level's live jobs in Career Tools → Job Finder → Network jobs.

## Up Level
- Page `/jobs/search/` calls `api/student/v1/jobs`: needs a student session, 20 per page max. Model `upsurge.Job`; skills, locations and domains are join tables.
- `api/public/v1/job/?status=LIVE` exists with DRF token auth. From the code (not called): full read/write viewset for any valid token, returns `recruiter_email`, `manager_comments` and applicant count, and gives skills/locations as ids only. No caller found in the repo.
- Newest service-to-service pattern: `partner_integrations` internal view (`X-Internal-Api-Key` checked against a dedicated setting).
- "Posted at" on the page is `created_at` in the viewer's timezone; the list sorts by `published_date`.

## Data (Metabase table `upsurge_job`, 2026-12-24)
- `Uplevel` (prod): 107 live. No live row has an expiry date; jobs close by becoming PAUSED. All located jobs are US (country spelled `United States` or `USA`), 9 have no location. Descriptions are HTML. 65 have two or fewer skills.
- `Uptest DB` (QA): 137 live, newest published 2025-11-25.

## Career Tools
- FE Job Finder is already wired to `GET /v1/jobs?source=network`.
- BE has `Job.source=network`, unique `(source, external_id)`, and `jobs/career_ops.py` as the sync pattern for the board. That sync is triggered by opening the board, not by a scheduler, and deletes closed jobs.
- Network Apply is browser state only; no backend endpoint yet.
