# Career Tools (PDC-642) — project hub

Signed-in **Career Tools workspace** that works as a **lead magnet** for Dexity (formerly Interview Kickstart).
Learners/prospects upload a resume and use a set of independent tools; each tool funnels to a program-advisor (PA)
request or webinar registration. Two repos: [`career-tools-fe`](../repos/career-tools-fe/overview.md) (Next.js on
Vercel) and [`career-tools-be`](../repos/career-tools-be/overview.md) (Django on IK-Common ECS).

**Brand: Dexity only** (confirmed in the approach doc). One FE build is brand-aware, but only Dexity is deployed/tested.

## Who

- Product: Sneha Jha, Sanjana Ghatkamble. BE/contract: Madhav Sharma. FE/BE: Nikita Anil Gupta. QA: Madharapakam
  Dhanunjaya. Parent-ticket assignee: Dipen Dadhaniya.
- **Ashirwad (this wiki's owner)** owns the **Resume-section frontend + integration** — tickets
  [INV-1291](../tickets/INV-1291.md) and [INV-1292](../tickets/INV-1292.md). (In the meeting summaries Ashirwad is
  referred to by the pet name "Ether Hunt / Ethan Hunt" — same person, not a separate dev.)

## The tools (menu order, from `src/config/tools.ts`)

Resume · Jobs (Job Finder, Application Tracker, Experiences) · LinkedIn Optimizer · Career roadmap · Salary Analyzer.
All eight pages currently exist as **`coming-soon` stubs** inside the workspace shell.

## Ashirwad's scope — resume-first

First pass: **build the entire Resume section UI and wire it to the backend** (the typed API clients already exist in
`career-tools-fe/src/api`). The Resume section is large: library, editor (edit/rename/clone/tailor), analysis, create-new-resume
flow (upload → parse → "Is this you?" → create). Other tools come later, one at a time. **Not Ashirwad's job:** the
landing page (built on Canvas/dexity.com) and the **LinkedIn Optimizer** (leave its page empty).

**Scope is resume-first by evidence, not just plan:** the live API contract (`career-tools-fe/docs/api-contract.md`,
15 Dec) covers only Resume / Uploads / Resumes / Analyses / Jobs / Onboarding. Its §11 explicitly says Salary, Career
Ops, LinkedIn Optimizer, Career roadmap, PA request and lead events are **not in this contract**. So the backend is
ready for resume + jobs first; the other tools are later phases.

## The three scope sources (they disagree — see approach doc §1)

| Source | Scope |
|---|---|
| BRD | Interview experiences, pre-approved before publish. |
| Slack (Sneha) | Job application tracker in BigQuery; apply gated by match threshold (tentative 90); PAs see Network applications. |
| Prototype artifact | The full journey (all tools, onboarding, gates, staff views). |

Known conflicts to settle before those phases: experience moderation (pre-approve vs post-and-hide), apply threshold
(90 vs per-job 70/75), who sees applications (placements team vs PA). Full list: approach doc §10 (12 open questions).

## Phases (approach doc §9 — proposal, PM to confirm; note Ashirwad's ask is resume-first which reorders this)

0 Foundations (shell, upload+parse, onboarding, PA dialog, webinar, gates) · 1 Jobs · 2 Experiences · 3 Resume ·
4 Roadmap+Salary · 5 Later (resume editor, LinkedIn, alerts, testimonials, post-learner).

## Deployment & environments

- **FE:** Vercel. `qa` branch → `https://qa-career-tools.dexity.com`; `main` → production (`career-tools.dexity.com`).
  PR = CI only. **You cannot sign in on localhost or on `*.vercel.app` preview URLs** — auth cookies belong to the
  brand parent domain, so **test sign-in on QA**, or run locally behind the HTTPS proxy on `local.dexity.com`.
- **BE:** IK-Common ECS (ik-terraform `career-tools` stack). `qa` branch → QA, `main` → prod (prod workflow not added
  yet). QA API: `https://qa-career-tools-api.dexity.com`.
- **Local sign-in workaround (meeting):** run FE locally and bypass auth via the HTTPS proxy on the brand domain, or
  push straight to QA. Ashirwad leans toward pushing FE to QA (simpler merges); Nikita prefers local. **Decision still
  open** — see open questions below.

## Branches (live, 2026-12-15)

- FE current checkout: `INV-1301-career-tools-workspace` (the workspace skeleton + typed API clients + approach doc).
  Base the Resume-section branch off this. Also present: `origin/qa`, `origin/main`, `PDC-642-starter/-auth/-commit-lint`.
- Resume-section work lives on `career-tools-resume-section` (base `qa`, worktree `career-tools-fe-resume`): PR #5
  merged; **PR #8 → `qa` open** (2026-12-17, editor + Target Context UI — [INV-1291](../tickets/INV-1291.md)).
- BE current checkout: `INV-1312-CareerTools-qa`. Also: `INV-1309/-1351`, `origin/qa`, `origin/main`.

## Artifacts (source material — read via connectors, do not web-fetch)

- **UI prototype:** "[Sneha] Career Tools Journey" — `https://claude.ai/artifact/NF3bHmfJnrR5s329EYojmy` (org-shared,
  owned by Sneha; ~8k-line single-file vanilla-JS mock, localStorage, sample data). Rebuild its screens/copy/flows in
  this repo's stack — do **not** port its code.
- **API contract:** Claude Doc `https://claude.ai/artifact/NNGx4tjhfR4FKH5SNSJ4fi` (needs Claude Docs connector). A
  copy is checked in at `career-tools-fe/docs/api-contract.md` — treat the checked-in copy as the working contract.

## Jira

- Parent: **PDC-642** "[AI POD] [CP] Career Tools <> Lead Magnets" (PDC project, Critical, status Dev In-Progress,
  reporter Sneha, assignee Dipen). Description field is a placeholder — real spec is in the BRD field + artifacts.
- Ashirwad's stories live in the **INV** (Innovation-POD) project: INV-1291, INV-1292 (both To Do, assigned Ashirwad,
  reporter Nikita, no description — detail is in the artifacts/contract). Related INV keys seen in commits: INV-1301,
  -1293, -1303 (FE); INV-1309/-1310/-1311/-1312/-1351/-1352/-1354 (BE).

## Open questions for Ashirwad (raised 2026-12-15, unanswered)

1. Base branch for the Resume FE work — confirm `INV-1301-career-tools-workspace`?
2. Local-proxy dev vs push-straight-to-QA?
3. Split INV-1291 / INV-1292 into finer sub-tickets, or keep as-is?

See [log.md](../log.md) for the indexing entry.
