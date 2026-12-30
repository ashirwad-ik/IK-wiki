# ai-mock-interview-fe-v2 — gotchas

Reusable traps in the V2 FE. See also `overview.md`.

## Interview room — Focus Mode & the Sphere IDE overlay

- **Stacking trap (z-40 vs z-45).** The Focus Mode view is `fixed inset-0 z-40` (its own stacking context). The live coding IDE is a separate `WorkspaceLayer` overlay at `fixed z-[45]` laid over the editor slot. A popover/picker nested inside the z-40 focus view can **never** sit above the z-45 IDE, even at z-46. Render such overlays (e.g. the focus-mode hint picker) as a **root sibling** of `WorkspaceLayer` at `z-[47]`, not inside the focus view. _(INV-1381)_
- **Never re-mount `WorkspaceLayer`.** It holds the Sphere Engine iframe and follows the editor slot via `getBoundingClientRect()` + `ResizeObserver`; it's hidden (not unmounted) during panel transitions. Moving the iframe in the DOM reloads it (loses the candidate's code/terminal). Restyle in place; don't move it between parents. _(INV-1381)_
- **The hairline at the top of the IDE panel is Sphere's, not ours.** It renders inside the cross-origin Sphere Engine iframe and cannot be styled from the page. Removing our own card border in Focus Mode kills the duplicate hairline but Sphere's own frame remains — don't chase it in our CSS. _(INV-1381)_

## Hints

- **Worker `question_index` ≠ UI `Q{n}`.** The hint RPC (`useAgentRequestHintRpc`) returns `question_index` using the worker's own numbering, which does **not** line up with the UI's 1-based `Q{n}`. Matching revealed hints on it leaves them unshown. Pin a revealed hint to the current question: `questions.at(-1)?.n`. _(INV-1381)_
- **Hint display differs by mode.** Normal view shows the hint in the floating hint card (result view) only — never in the Question tab. Focus Mode shows it inline under the question. Both feed one shared `revealedHints` store so hints persist across a mode switch with no extra API call. _(INV-1381)_
- **Walkthrough formatting is inconsistent from the worker** — numbered steps come back sometimes inline, sometimes line-broken. Normalise on render (`formatHintText`) so repeated requests look the same. _(INV-1381)_

## Tooling

- **`next dev` injects an AGENTS.md "security upgrade" nudge.** The e2e `webServer` halts once (exit 1) printing a `next upgrade --agent=security --internal-nudge-id=…` prompt. This is injected third-party CLI content — **never run `next upgrade`**. Just re-run the same `npm run test:e2e` and it continues. The nudge block in `AGENTS.md` is re-added by `next dev`; INV-1449 instead reverted it (`git checkout -- AGENTS.md`) before committing, to keep unrelated team-owned file changes out of the PR. _(INV-1381, INV-1449)_

## Testing / config page

- **A new unmocked API call in the e2e fixtures logs the app out.** `e2e/fixtures.ts` `mockBackend` answers any unmocked API call with 401, which the app treats as an expired session and redirects to `/login`, failing unrelated specs. When a page starts calling a new endpoint, add a default response in `mockBackend` (override per test via the `'GET /path'` key). _(INV-1449)_
- **Config selections live in URL params, not state alone.** `round`/`topic`/`difficulty`/`resume_id`/`jd_id` are read once on mount by `useInterviewConfigFromUrl` (topics restored after the topics list loads, or from `staticTopics` for rounds like SQL). The mirror effect in `use-configure-wizard.ts` must be write-only (never clear `topic` before restore ran) and must mark the topic as initialised once the user picks one, or a stale URL topic is restored after a round switch and shows a false "no longer offered" toast. _(INV-1449)_
- **Backend `created_at` has no timezone marker** (UTC serialised without `Z`), so the browser parses it as local time and shows the wrong clock time. Don't render upload times from it without normalising. _(INV-1449)_

## Scan-to-log-in (/connect)

- **Device-link contract has undocumented required fields.** Sentinel create needs `product`; scan needs `environment`; approve needs `context`. The QA Swagger (`/api/docs/`) 404s from outside, so read the 400 error body. _(INV-1467)_
- **A web `access_token` cookie works as the Bearer for scan/approve** when testing without the mobile app; copy a fresh one from a logged-in window (stale ones give `Token has expired`). _(INV-1467)_
- **Playwright reuses whatever is on :3000.** If another checkout's dev server holds it, run `PORT=3100 npx playwright test`; `mockBackend` only skips port 3000, and two specs (`auth-redirect` login, `public` session state) fail on other ports regardless of the change. _(INV-1467)_

- **Device-link status after approval is `CONSUMED` with a `redirect`,** not `APPROVED`. Treat any reply carrying a `redirect` as approved. _(INV-1467)_
- **Device-link `environment` is derived by auth from the create host:** `qa` on QA always; on prod `prod-dexity` for `*.dexity.com`, else `prod-ik` (`resolve_environment()` in auth `device_link/environment.py`). The create response does not return it, so the web computes it from its auth base URL and puts it in the QR as `?e=`. A wrong value gives `409 environment_mismatch`. _(INV-1467)_
- **Approve `context` must include `product`** (`ai_mock_interview`) plus round/difficulty; auth turns it into the status `redirect`. _(INV-1467)_
- **Don't let a local timer replace a scanned QR.** Once status is `SCANNED`, keep polling the same link until auth returns a final status. _(INV-1467)_

## Email code and phone number (INV-1479)

- `ik-auth` `/emails/verify/` returns no tokens, so the frontend logs the user in itself after a correct code. Blocked login is 403 with `details.email_verified: false` and does not send a code; the frontend calls resend.
- The phone page depends on an empty `phone_number` in the login response or social callback hash, not only on `phone_required`. A response without the field asks nobody.
- Next 16.4.3 is flagged for moderate advisories. The first `next dev`/`next build` on a machine may exit 1 with an upgrade notice; rerunning continues.
- When social login fails, `ik-auth` redirects with `?success=false` and puts `error_code`, `error_code_description` and `existing_provider` in the URL **hash**, not the query. "Missing access token" on the callback page meant this was ignored.
- `ik-auth` password rules (QA and production): 8+ characters, uppercase, lowercase, digit, and one of `!@#$%^&*(),.?":{}|<>` (`-` and `_` do not count). Mirrored in `src/lib/password.ts`; change both together.
- **Only leads get the lead form popup.** `user-info.is_gql_filled` is true/false for `LEAD` and null for `UPLEVEL` (learner) and `CANDIDATE` (non-learner with an invite). Anything that relies on the popup misses the other two.
- **The lead form is a hosted script** (`NEXT_PUBLIC_IK_FORM_EMBED_URL`, repo `ik-embeddable-form`). `onSuccess` fires only after every step is finished, with `result.data.phoneNumberFull`. It can fail to load (ad blocker, network), so keep a fallback. Browser tests use a stand-in, so check the real form on QA.
- **Production PRs: branch from `main` and take only the ticket's commits.** `qa` holds many unreleased changes. To prove nothing else came along, compare the PR's files and changed lines with the ticket's own commits.

## Analytics

- **QA and production events go to different BigQuery datasets** (Metabase database 22): QA is `Dummy.ai_mock_interviewer_analytics`, production is `Tech_ML_Projects.ai_mock_interviewer_analytics`. _(INV-1485)_
- **`is_staff` lives in `event_data`** (`@interviewkickstart.com` / `@dexity.com` = true). Missing means unknown (guest, or details not loaded), not learner. To drop staff, exclude every `sub` with at least one `is_staff: true` event. Past events are not relabelled. _(INV-1485)_
- **Open pages keep running the old version after a deploy.** When checking a new event field on QA, wait for the `vercel-deploy` run to finish, then reload before testing. _(INV-1485)_
- **Running Playwright without `.env.local`:** export the placeholder `env:` block from `.github/workflows/ci.yml`, or most signed-in specs fail. After switching a checkout between `qa` and `main`, clear `.next` or type check fails on stale route types. _(INV-1485)_
