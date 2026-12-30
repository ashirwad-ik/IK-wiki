# Metabase

Where IK databases live, how to find the AIMI app's data, and the fastest path to running a one-off query.

## Databases for AI Mock Interview

Metabase exposes the AIMI MySQL databases under these names:

| Metabase name | Role | Engine | Host clue |
|---|---|---|---|
| `Uptest DB` | **QA / staging** | MySQL | matches `uptest.interviewkickstart.com` |
| `Uplevel` | **Prod** | MySQL | main AIMI production DB |
| `Upstage DB` | Older staging (rarely touched) | MySQL | — |

For any QA bug verification, pick **`Uptest DB`**. For a prod check, **`Uplevel`**.

`ik-auth` has its own Postgres databases: `IK Auth - QA` (id 24) and `IK Auth - Prod` (id 28). Useful tables: `users`, `user_applications` (`source_app`), `sso_users`, `user_system_links` (Salesforce status and `last_error`).

**Emails are encrypted** in both `ik-auth` `users` and `ai_mock_interview_user_data`, so filtering by email returns nothing even when the account exists. Match by account id (`ai_mock_interview_user_data.sub` = `ik-auth` `users.id`) or creation time. The phone number is readable in `ai_mock_interview_user_data` but encrypted in `ik-auth`, where you can only confirm that one is saved.

DB 22 is BigQuery: `Tech_ML_Projects.ai_mock_interviewer_analytics` holds AIMI frontend events (interview id in `path`, details in `event_data`). It can't be joined to the MySQL DBs in one card.

## How to find AIMI tables

All AIMI tables are prefixed `ai_mock_interview*` (14 tables as of 2026-12-07). Common ones:

- `ai_mock_interviews` — one row per interview.
- `ai_mock_interview_hints` — hints saved per interview.
- `ai_mock_interview_feedbacks` — post-interview candidate feedback.
- `ai_mock_interview_questions_asked` — planned questions, with what happened to each (statuses: see the backend gotchas page).
- `ai_mock_interview_rounds` — round-level breakdown.

Browse: Metabase sidebar → **Browse data** → `Uptest DB` → search `ai_mock_interview`.

## Prove you're on the live DB (sanity check)

Before relying on any DB answer, one query to confirm the DB is alive and is actually the env you think:

```sql
SELECT COUNT(*) AS total_interviews,
       MAX(created_at) AS most_recent,
       COUNT(CASE WHEN created_at >= NOW() - INTERVAL 7 DAY THEN 1 END) AS last_7d
FROM ai_mock_interviews;
```

- QA (`Uptest DB`): small numbers, a handful of interviews per day, `most_recent` within hours.
- Prod (`Uplevel`): large counts, dozens to hundreds per day.
- Dead/snapshot DB: zero or stale `most_recent`.

## Logs — where to look instead of Elastic

For AIMI, Metabase answers most "did X save?" questions faster than Elastic:

- **Did the data persist?** → query the relevant `ai_mock_interview_*` table. Row count + `created_at` is the truth.
- **Where did the request fail?** → if persistence failed, then go to logs. QA API-level telemetry sits in Elastic (`qa-orion.interviewkickstart.com` → index `qa-api-telemetry-*`), but it is summarized (`is_error`, `is_success`) and does not carry request paths at the top level. Worker-side logs (LiveKit worker) ship to CloudWatch via `watchtower`.
- **Prefer DB first.** Reach for logs only when the DB says the write never happened and you need to know *why*.

## Running a one-off query

1. Top-right **+ New** → **SQL query**.
2. Pick the database from the top-left dropdown (`Uptest DB` for QA).
3. Paste SQL → **▶ Run** (or `Cmd+Return`).

MySQL gotchas: `rows` is a reserved word; use `row_count` or backticks. `created_at` is in UTC.

## Key dashboards

- **AIMI Product Health (prod, stakeholder-facing)** — [metabase.interviewkickstart.com/dashboard/381](https://metabase.interviewkickstart.com/dashboard/381?date_range=past13days~&source=Web) · dashboard id `381`. The most important production dashboard: health ratings, content & quality, difficulty / round / topic / source splits, learners-vs-leads-vs-guests. Stakeholders read this for product status. Default view is Web source over past 13 days. Use this as the first stop whenever asked about AIMI production health, quality, or round-level trends. Tabs include `26 - Content & Quality`. Filters: `date_range`, `difficulty`, `learners___leads___guests`, `round`, `source`, `topic`, `tab`.

## Related

- [[fe-be-contract]] — how FE / BE / worker connect.
- [[langfuse]] — LLM traces + prompts for AIMI.
- See `env/README.md` for env-var names (values never live in the wiki).
