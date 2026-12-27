# career-tools-fe — gotchas

- **No sign-in on localhost or preview URLs.** Auth cookies are set on the brand parent domain
  (`.dexity.com` / `.interviewkickstart.com`), so the browser won't send them to `localhost` or `*.vercel.app`.
  To sign in locally: `/etc/hosts` → `local.dexity.com`, `npm run certs`, `npm run dev` + `sudo npm run proxy` (port
  443), open `https://local.dexity.com`. Otherwise test on QA.
- **Vitest can't resolve the `@/` alias** (no `vitest.config.ts` — kept out of coverage). Import project files by
  **relative path**. After `npx shadcn add`, rewrite the new component's `@/` imports to relative.
- **`apiFetch` always sends `Content-Type: application/json`.** The resume **upload to S3** is a bare `PUT` with
  exactly `upload.headers` and **no credentials** — do not route it through `apiFetch`; use `fetch` directly (the
  presigned URL + method + headers come from `POST /v1/uploads`). Approach doc §5.3 flags this.
- **Background work is polled, not pushed.** Upload parse, analysis, job-from-JD, tailoring all answer 202; poll the
  GET every ~2 s until final, stop at 3 min. Use TanStack Query `refetchInterval` / the `poll.ts` helper.
- **Scores/ATS/suggestions/keywords are placeholder logic** on the backend, but in the **final response shape**. Build
  the UI to the shape; don't hard-code numbers. Where a field is missing, show "Coming soon" (never invent a value).
- **Job ids are integers** (with a display `code` like `"J3"`); resume/upload/analysis ids are UUIDs.
- CORS: the backend must list the FE origin (QA domains + local ones) or every API call fails.
- Prettier is strict in CI (no semicolons, single quotes, 120 cols) — run `/check` before committing.
- **Org commit lint:** branch name must be a ticket id (`INV-123`) or qa/main/staging, and every commit subject needs a ticket id. Name feature branches after the ticket.
- **`main` is nearly empty (README only, as of 2026-12-28).** A PR to `main` with only feature commits can't build on Vercel until the setup/sign-in and workspace PRs land.
