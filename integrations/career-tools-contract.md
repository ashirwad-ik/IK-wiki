# Career Tools FE ↔ BE contract

**Source of truth:** `career-tools-fe/docs/api-contract.md` (checked in, copied from Madhav's contract page 15 Dec).
This page is a durable summary; verify against that file (and the backend) before it matters. Hub:
[projects/career-tools.md](../projects/career-tools.md).

## Basics

Base URL local `http://localhost:8000`, QA `https://qa-career-tools-api.dexity.com`. JSON, `credentials:"include"`
(sends `access_token` cookie). On 401 → one `POST /v1/auth/refresh` then retry; second 401 = sign in again. No
trailing slash, ISO-8601 UTC. UUID ids for resume/upload/analysis; **integer ids for jobs** (+ display `code`).
Background work = 202, poll GET every 2 s until final, stop at 3 min; >15 min = failed.

Errors: 400 `{"<field>":["msg"]}`; 400/404/409/503 `{"detail","code"}` (switch on `code`); 401 `{"detail"}`;
500 `{"detail","request_id"}`.

## Resume Analyzer flow (the main flow Ashirwad builds)

1. Upload: `POST /v1/uploads` → PUT file to S3 (bare fetch, exact headers, no creds) → `POST /v1/uploads/{id}/complete`
   → poll `GET /v1/uploads/{id}` until `parsed` (`profile` filled: facts, suggested_roles, `uncertain` rows to flag on
   "Is this you?").
2. Create resume: `POST /v1/resumes` with `upload_id` (first resume becomes primary). Or blank / from content.
3. General analysis: `POST /v1/analyses` (`resume_review`) → poll `GET /v1/analyses/{id}` until `completed`.
4. Edit + save: `PUT /v1/resumes/{id}` (replace) or `POST /v1/resumes/{id}/copies` (save as copy).
5. Pick/add a job: `GET /v1/jobs`, `GET /v1/jobs/{id}`, or `POST /v1/jobs` (pasted JD ≥12 words) → poll until `ready`.
6. Tailor: `POST /v1/resumes/{id}/tailor` with `job_id` → tailored copy (base unchanged).
7. Job analysis: `POST /v1/analyses` (`job_match`) on the tailored resume → poll, apply, PUT.
8. Library: `GET /v1/resumes?kind=base|tailored`, `/copies`, `PATCH` (rename/target role), `/primary`, DELETE, `/tailor`.
9. PDF download: `GET /v1/resumes/{id}/pdf` renders the saved resume and returns a signed `url` plus `expires_at`.
   The frontend client and backend route exist. The renderer takes plain resume text and would need support for inline
   bold, clickable spans and any link icons required in the PDF.

## Objects (key fields)

- **Resume**: `id, name, kind(base|tailored), is_primary, target_role{key,title}, job, made_from, upload_id,
  scores{resume,ats,match}, content`. Lists omit `content`. Scores recomputed on every save.
- **Analysis `resume_review`**: `verdict(strong≥80/fair60-79/needs_changes), scores, score_parts, ats_checks[6]
  (pass|check|fix), matched/missing_keywords, suggestions[]`. `probable_resume` = score after all suggestions applied.
- **Analysis `job_match`**: `job{id,code,title,company,match_bar}, scores{match,probable_match,resume,ats},
  clears_bar, matched/missing_keywords, suggestions[]`. Banner: "Tailoring for {title},{company}: {match} of {match_bar}".
- **Suggestion**: `id, target{section,entry,bullet}, severity(high|med|low), title, why, current, suggested`.
  Apply in-browser (bullet/summary/skills) then PUT; grey out if the line no longer equals `current`.
- **Job**: `id, code, source(board|network|user), status(ready|extracting|failed), title, company, location, market,
  work_mode, salary, role, visa_sponsorship, keywords, match_bar, posted_at, description, match{...}`. Lists omit
  description/keyword arrays. Query: `source,q,role,work_mode,market,posted_within,visa,sort,resume_id,page,page_size`.
- **Resume content** (§9): `personal, summary, experience[], education[], skills[], projects[], certifications[],
  awards[], publications[], volunteering[], interests[]`. Unique ids per resume (`e1`,`e1b1`). Limits: text 3000 chars,
  50 entries/section, 40 bullets/entry, 100 skills, 20 links.
- **Onboarding**: `GET /v1/onboarding/options` (markets, goals, stages, timelines, 15 target roles, steps);
  `GET/PATCH /v1/me/onboarding`.

## Not in this contract (later phases / other repos)

Salary Insights, Career Ops, LinkedIn Optimizer, Career roadmap, program-advisor request, lead events, applications
(`/v1/applications` is "coming next", §10), saved jobs, experiences. Build against mocks for those; wire when the
contract grows. Approach doc §8 lists the proposed shapes.
