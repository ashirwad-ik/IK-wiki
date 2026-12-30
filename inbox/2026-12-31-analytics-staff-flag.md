# Staff flag on AI Mock Interview analytics events (INV-1485)

- Parent work: PDC-800. Frontend only: `getIsStaff()` in `src/utils/auth.ts`, used in `src/services/analytics.ts`.
- QA: PR 75, merged. Production: PR 76 to `main` from branch `PDC-800`, open on 2026-12-31.
- Checked on QA: staff account true on all events, non-staff account false on all events. Not checked on QA: guest and `@dexity.com` (unit tests cover both).
- Left out: relabelling past events (user emails are encrypted in MySQL; would need backend approval) and the dashboard filter.
- Details merged into `repos/ai-mock-interview-fe-v2/gotchas.md`, section Analytics.
