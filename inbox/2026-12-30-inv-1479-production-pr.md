# 2026-12-30 INV-1479 phone number from the lead form, production PR

- Phone number moved from the sign-up form to the existing lead form; `/phone-number` stays for non-leads and as the fallback. QA PR #71 merged, production PR #74 open.
- Checked on QA with four new accounts: numbers saved in both databases, Salesforce leads linked.
- `qa` holds many unreleased changes, so the production branch was built from `main` with only this ticket's commits.
- Learned: which users see the lead form, how `ik-auth` production treats `source_app`, `ik-auth` databases in Metabase and their encrypted columns, "phone-only match" holds in the Salesforce sync.

Details: [[tickets/INV-1479]], [[services/sentinel]], [[services/metabase]], [[repos/ai-mock-interview-fe-v2/gotchas]].
