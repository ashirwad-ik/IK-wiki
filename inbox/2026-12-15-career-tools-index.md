# 2026-12-15 — Career Tools (PDC-642) indexed into the wiki

Fresh indexing of the Career Tools lead-magnet project from Ashirwad's source material (meeting summaries, UI
prototype artifact, API contract artifact, PDC-642 + INV-1291/1292, and the two local repos).

## Key facts

- Two repos under `~/Desktop/IK/code/carrer-tools/`: `career-tools-fe` (Next.js 16 / Vercel) and `career-tools-be`
  (Django 5.2 / DRF / ECS). Dexity-only lead magnet; each tool funnels to a PA request or webinar.
- **Resume-first scope confirmed by the live contract**: `career-tools-fe/docs/api-contract.md` (15 Dec) covers only
  uploads/resumes/analyses/jobs/onboarding; §11 excludes Salary, Career Ops, LinkedIn, roadmap, PA request, lead events.
- Backend resume+jobs slice is **substantially built** (commits INV-1309/-1310/-1311/-1312/-1351/-1352/-1354), shapes
  pinned by e2e tests. Scores/ATS/suggestions are placeholder logic in final shape.
- Frontend has the **workspace shell + typed API clients** (`src/api/*`) done; all 8 tool pages are `coming-soon`
  stubs. Ashirwad's job: build the Resume section UI + wire it (INV-1291) and the create-new-resume flow (INV-1292).
- Branches: FE on `INV-1301-career-tools-workspace`, BE on `INV-1312-CareerTools-qa`. Deploy: `qa`→QA, `main`→prod
  (BE prod workflow not added yet). No sign-in on localhost/preview — test on QA or the local HTTPS proxy.
- Ashirwad = "Ether Hunt / Ethan Hunt" in the meeting summaries (pet name, same person).
- `docs/approach-PDC-642.md` is a full FE plan: route map, building blocks, per-tool breakdown, phases, 12 open qs.

## Pages created

`projects/career-tools.md` (hub), `repos/career-tools-{fe,be}/{overview,gotchas}.md`,
`integrations/career-tools-contract.md`, `tickets/INV-1291.md`, `tickets/INV-1292.md`; `index.md` updated.

## Open (asked Ashirwad, unanswered): base branch, local-proxy vs push-to-QA, ticket splitting.
