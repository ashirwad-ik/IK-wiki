# Log

Append-only. One line per event. Format: `## [YYYY-MM-DD] <verb> | <scope> | <subject>`.

## [2026-12-17] handoff | INV-1291 | Session digest for fresh agent: worktree state, uncommitted artifact-style editor rewrite, QA parser blocker, user UI rule → `tickets/INV-1291-session-2026-12-17.md` | INV-1291

Verbs: `seed`, `learn`, `fix`, `lint`, `rename`, `archive`.

## [2026-12-22] learn | career-tools-fe | INV-1291 QA delivery through PR #16 and inline formatting follow-up
## [2026-12-22] lint | career-tools-fe | Reconciled stale PR status and PDF export notes with GitHub and the checked-in routes

---

## [2026-11-08] seed | wiki | initial scaffold + routing rules
## [2026-11-08] seed | ik-ai-mock-interview-be | overview, architecture, conventions, integrations, gotchas from first-onboarding analysis
## [2026-11-08] seed | ik-ai-mock-interview-fe | overview, architecture, conventions, integrations, gotchas from first-onboarding analysis
## [2026-11-08] seed | services | cognito, livekit, sentinel, s3, dynamodb, sentry stubs
## [2026-11-08] seed | integrations | fe-be-contract from cross-repo onboarding doc
## [2026-11-08] seed | env | registry + naming traps (AWS_ACCESS_KEY_ID_1 suffix, FE committed .env.*)
## [2026-11-09] learn | ik-ai-mock-interview-fe | INV-1156 feedback form moved to report page; feedback-status gate; localhost cookie limit; gh account method
## [2026-11-09] learn | integrations | FE no-user route shape vs BE /user/{id} routes; feedback-status short-path alias (INV-1157)
## [2026-11-09] learn | workflow | QA-first release flow (feature to qa, QA test, then production is live; main unused); apiConstants cherry-pick gotcha; INV-1156/1157 In Review
## [2026-11-09] lint | fe + be repos | default-branch lines said main; corrected to production-live. Notion-vs-manager main contradiction flagged, not resolved
## [2026-11-09] learn | workflow + be | backend deploy-qa fires automation-testing-gate via e2e job (only if real deploy); build-qa does not; prod workflows do not
## [2026-11-09] lint | fe | FE conventions said no in-repo workflows; corrected (vercel-deploy.yml is in-repo, fires gate on qa and production). Open question on gate ownership answered in part
## [2026-11-09] learn | fe-v2 + be + workflow | INV-1156/1157 feedback gate; real FE is ai-mock-interview-fe-v2 (main/qa, prod=main); BE PRs #30-#32, FE PRs #3-#8; automation-testing-gate SHA-scoped, never reported on production PR
## [2026-11-09] lint | fe + tickets | V1 FE overview flagged as superseded; PR-number ambiguity flags in INV-1156/1157 resolved
## [2026-11-10] learn | be + fe-v2 + workflow | INV-1157 three-bug saga (path, login_source, Depends lambda) masked as 503; reuse-QA/single-production-PR (#32) rule; PM FE redesign may supersede FE #8
## [2026-11-10] learn | be + tickets | INV-1157 BE PR #32 QA-verified, awaiting manager merge + deploy-production; FE redesign pending PM artifacts (FE #8 may be superseded)
## [2026-11-11] learn | wiki | CLAUDE.md: wiki-first context rule (consult wiki before scratch analysis; near-source-of-truth, live code wins)
## [2026-11-11] seed | wiki | AGENTS.md added (vendor-neutral wiki-first entry for non-Claude agents)
## [2026-11-13] learn | fe-v2 + be + services/livekit | INV-1184/1185/1186 Stay flow: FE bfcache guard + reactive mic icon + end-click layout shipped on QA PR; mic-after-Stay cascade (Chrome hitch → agent leaves → empty_timeout → room_finished → ABORTED) requires two-part fix (BE empty_timeout + webhook guard, worker grace period in separate uplevel-livekit-worker repo), not yet implemented, awaiting manager alignment
## [2026-11-13] seed | services/langfuse + tickets/INV-1073 | CareerOps Langfuse plan extracted from two 2026-11-12 artifacts: 4 OpenAI touch-points (profile_analysis, resume_rewrite, resume_ocr, scraper/openai_client), house standard (SDK v4, @observe, mask_otel_spans, prompts by label), 5 blocking questions for Aritra/EM; Resume Analyzer = reference (Aritra, done)
## [2026-11-16] learn | fe-v2 + tickets | INV-1183/1185/1186 release PR #22 qa→main: three exit surfaces separated (native prompt / focus-leave card / end-click card); new useFocusLeaveOnce hook (no window.blur, debounced mouseleave, beforeunload-cancel); LiveKit disconnectOnPageLeave:false keeps agent on Cancel; INV-1184 duplicate of INV-1186; mic cascade BE/worker fix still unshipped
## [2026-11-17] seed | workflows/release-flow + fe-v2 + tickets | Direct-push-to-qa rule adopted for FE v2 and newer repos (no PR per iteration; vercel-deploy fires on qa push; final PR = qa→main only when the full set is verified; PR #22 closed to stop CI firing on every push). INV-1201 idle rewrite: 60/120/180 s chain, button-only dismiss, PresenceCard suppressed when BeforeYouGo/end-click confirm is open. INV-1202 gate card: report_status==='READY' gate, completed/returning variants by interview_status, brand-highlight cyan accents, star focus-outline removed, Unlock pinned bottom with light-default dark-hover, no-report page clicks unblocked. Outstanding: BE field for questions_asked denominator.
## [2026-11-19] learn | fe-v2 + tickets/INV-1186 | Artifact-polish pass on qa: PresenceCard matches artifact literally (hand icon, Are you still there?, Irene body, Check N/3 under bar, Next check in 1 minute / Ending in 1 minute footer, flat card, click-blocker overlay); useIdle cadence 60/60/60/60 (1-min after 3rd check); no-report loader fixed at useGetReportByIdApi source by treating NOT_STARTED as terminal (no 4-min poll, no history-cache dependency); NoAnalysis copy reverted to PM-approved original; BeforeYouGoDialog brown countdown, white bordered miss-items, light-blue How-to-get-there panel with layered white tip cards. Direct pushes to qa (c052798..9f521b1). Standing rule: push only when prompted.
## [2026-11-20] seed | tickets/INV-1187 + fe-v2 + be + uplevel-livekit-worker | PDC-490 hint feature local impl across 3 repos (RPC request_hint, BE /hint + /hints/summary, interview_hints table migration 017, inline HintCard matching mockup); local e2e blocked on Google OAuth redirect URI allowlist + cookie domain scoping; nothing pushed; local test-mode harness stripped; full ticket + blocker list in inbox/2026-11-20-INV-1187-local-env-blocked.md
## [2026-11-20] learn | INV-1187 | pushed 3 PRs to qa (be#40, worker#17, fe#32); gap1+2 closed; gap3 (FE moduleHint DSA-hardcoded) known follow-up
## [2026-11-20] learn | INV-1187 | rebased all 3 branches onto qa; worker prompts.py conflict resolved; FE branch renamed to pass commit-lint; be#40 11 files / worker#17 4 files / fe#33 9 files; ready for user review
## [2026-11-20] learn | INV-1187 | round 2: BE #42 (penalty table latest spec), Worker #19 (LLM-picks + user force_tier + cap 50 + code context all modules), FE pushed straight to qa (new copy on card, force_tier wiring); ticket description is stale, LLM-picks diverges from ticket on purpose with manager verbal confirm; deploy order BE → Worker → FE; BE/Worker need manual Deploy QA workflow (workflow guard is `refs/heads/qa` only)
## [2026-11-20] learn | ik-ai-mock-interview-be | branch off `qa`, NOT `main` — devs merge feat branches directly to qa; branching from main picks up every unmerged main-only commit and bloats the PR diff
## [2026-11-20] learn | infra | deploy-qa workflows on BE + Worker gate on `github.ref == refs/heads/qa` with `workflow_dispatch` only; FE is the only repo that auto-deploys on push to qa (Vercel); Alembic migrations are NOT run by the BE deploy workflow, DevOps runs `scripts/migration_helper.py migrate` manually
## [2026-11-20] learn | infra | `commit-lint` CI job is actually a branch-name regex check (not commit-message); must start with `(INV|PDC|PF|…)-[0-9]+`; `feat/INV-…` prefix fails and blocks merge
## [2026-11-23] learn | INV-1187 | demo-day ship: 12 FE commits direct to qa (hint card polish, whitelist, JSON leak defence, round-2 review fixes); worker PRs #20/#21/#22/#25/#26 all merged (walkthrough prose/format/tightening + Behavioural whitelist + malformed-JSON salvage); no new BE PRs
## [2026-11-23] learn | INV-1187 | Behavioural Walkthrough leaked because worker BEHAVIOURAL_MODULES blacklist missed BEHAVIOURAL_MULTITOPIC and FE default fallback was 'DSA'; fix = four-layer whitelist (worker decide_tier, worker canonical module in RPC, FE nextTierAfter, FE hook clamp)
## [2026-11-23] learn | INV-1187 | LLM returned malformed {"tier","text"} JSON (text missing closing quote); worker now has 3-tier parse (strict json → regex salvage → safe-generic fallback); FE mirrors salvage as last line of defence so raw JSON never reaches the card
## [2026-11-23] learn | infra | report-generation pipeline (Worker → S3 → Lambda → /webhook/report-status) is failing today; all today's interviews stuck on "Report processing". Not in our code — upstream Lambda or S3 trigger is broken. Stuck interviews need manual Lambda re-trigger from DevOps to recover; new interviews will work once pipeline fixed
## [2026-11-24] ship | INV-1187 | UX overhaul to candidate-picks-tier: FE hint-card rewritten as picker+result, worker drops decide_tier/HintLadder/ladder prompt inputs, Langfuse prompt reshape (tier given, model only generates text); dock Hint button never closes card, Back arrow returns to picker; picker penalties driven by useGetInterviewStatusApi.interview_round not worker per-question module
## [2026-11-24] ship | INV-1187 | BE wires up score-penalty subtraction in student_report_service._apply_hint_penalties: subtracts per-category deltas from domain_specific_feedback + summary.score, max(0, score+delta) clamp so scores never go negative; response gains hints_penalties, hints_total_penalty, per-entry hint_penalty; zero-hint interviews short-circuit (regression-safe)
## [2026-11-24] ship | INV-1187 | consolidated release PRs: Worker #33 → main (clean INV-1187 cherry-pick, 7 commits), BE #59 → production (INV-1187 + INV-1202 + INV-1157, 10 commits, carries migration 017_add_interview_hints_table — must run before code deploy), FE #43 → main (44 commits spanning INV-1156/1183/1185/1186/1201/1202/migration + INV-1187)
## [2026-11-24] learn | infra | qa branch-protected against force-push on worker repo (`protected branch hook declined`); hard-reset-to-match-release-SHA plan is both impossible on prod and destroys 15+ commits of other people's work; SHA mismatch between qa and a cherry-pick release branch is normal — cherry-pick always produces new SHAs
## [2026-11-24] learn | ai-mock-interview-fe-v2 | INV-1187 polish cannot be cherry-picked onto main standalone — edits feedback-rating-dialog.tsx (INV-1202), before-you-go-dialog.tsx (INV-1186), useIdle.ts (INV-1201); single-ticket "pure" PR hits DU conflicts; only works stacked on #29 or consolidated like #43
## [2026-11-24] learn | infra | commit-lint CI on worker qa re-walks main..qa history after every merge; old non-compliant commit `ade44f1` (INV-0 from Sept 2026, author Macbook fs) keeps failing the post-merge check on unrelated PRs; cosmetic, deploy still succeeds
## [2026-11-24] ship | INV-1187 | prod hotfix: worker main binds `force_tier` but Langfuse prompt `mock-interview-hint` v1 reads `{{tier}}` — literal placeholder → LLM defaults to Nudge for every Approach/Walkthrough click. One-line fix binds `tier` AND keeps `force_tier` for backward-compat. PR #35 → main, PR #36 → qa (manager-approve). Worker deploy is workflow_dispatch — merge alone does not deploy
## [2026-11-24] learn | infra | worker commit-lint regex does NOT allow a colon between type and ticket: `fix: INV-1187: ...` fails, `fix INV-1187: ...` passes. First hotfix push failed on this; `--amend` + force-push-with-lease to feature branch is the recovery (branch protection only guards main/qa)
## [2026-11-24] learn | ik-ai-mock-interview-be | hint `_PENALTIES` covers only DSA/BACKEND_ENGINEERING/ML/BEHAVIOURAL; any other module (SYSTEM_DESIGN, new round types, misstored enum) silently returns `{}` from `_PENALTIES.get((module, tier), {})` so NO score penalty is applied server-side, even though FE picker shows the deduction copy driven by `interview_round`. UI promise vs server disagree silently — worth a separate ticket
## [2026-11-24] learn | langfuse+code | QA-works-prod-fails on hint tier bug caused by half-swap: Langfuse prompt (global singleton on `production` label) updated to new `{{tier}}` contract, but Worker PR #33 not merged to main yet. QA worker had new code, prod worker had old. Lesson: Langfuse prompt changes go to ALL environments at once; code changes must land in every target branch before flipping the prompt
## [2026-11-26] learn | langfuse | MCP add command (langfuse-mcp pkg); v1 traces endpoint 410 after 2026-11-16
## [2026-11-27] learn | workflow | automation gate — rebase changes SHA; gate re-promote through staging to unblock main merge
## [2026-11-27] learn | CLAUDE.md | no chat-session labels (SP1/SP2 etc.) in PRs, commits, Confluence, Jira, Slack
## [2026-11-27] learn | services/langfuse + tickets/INV-1073 | full Langfuse implementation playbook (per-product user_id rules, OpenAI drop-in trap, SSM→ECS task-def gotcha, media-upload masking, chat prompts, one project + env+label split); CareerOps tracing code on staging awaiting task-def wiring
- 2026-12-01 — Re-synced workflows/story-pointing.md with Confluence PM/3146612780 (Applied AI SP examples); content unchanged, date bumped.
- 2026-12-03 — Added tickets/INV-1188.md (CareerOps golden dataset plan): scope locked to 3 prompts (no OCR), per-field keep/skip table, data sources (BQ `ik-marketing-data` tables 4045 + 5786, scraper table TBD in CareerOps prod Postgres), Metabase MCP connected, decisions + open items.

## [2026-12-04] learn | INV-1188 | Confirmed Career Ops-Prod Postgres (Metabase DB 32) as 3rd source; mapped scraper + resume tables; drafted Madhav extraction request; 7 open items.

## [2026-12-07] archive | INV-1073 + INV-1188 + INV-1235 | CareerOps Langfuse chain closed — INV-1073 Done (PRs #12/#13/#14 merged, #15 rollup), INV-1188 Closed scope-reduced (local CSVs delivered: 150+100+22; Langfuse upload dropped), INV-1235 Won't Do (depends on INV-1188 upload). Driver: CareerOps being superseded by upcoming product revamp. Lineage gotcha surfaced: `resumes_resumerewrite.id` ≠ `resumes_resumeanalysis.id` (two PK namespaces, join via `rr.analysis_id`). Local decrypted PII under `career-ops/data/` to delete after ticket admin. Digest: inbox/2026-12-07-careerops-sunset-tickets-closed.md.
- 2026-12-07 — Added services/metabase.md: Metabase DB mapping for AIMI (QA = Uptest DB, prod = Uplevel) + when to use DB vs logs.

## [2026-12-08] seed | workflows/ticket-descriptions | Added Jira ticket-description cadence guide: when to update (To Do → In Progress + ship/close-out), required sections, reusable sizing-justification template (3-slot: Reference → Our reality → Verdict), SP reduction conventions (-1 for scope cut, more when no code shipped, hold for broken baseline assumption), SDLC-bot reply pattern. Short pointer added to ~/.claude/CLAUDE.md and IK/AGENTS.md (parity). Learnt from the CareerOps sunset chain (INV-1073/1234/1235).

## [2026-12-10] ship | INV-1274 (+ services/livekit + repos/ik-ai-mock-interview-be/gotchas) | Stuck-interview sweeper: in-process asyncio task on FastAPI lifespan sweeps IN_PROGRESS rows past deadline to ABORTED via the atomic terminate_if_in_progress guard the webhook uses. QA merged across PRs #62/#63/#64; prod #65 open. 7 historical+repro rows cleared cleanly (incl. audit D-9 ML DL + NLP). Two reusable BE gotchas recorded: SessionLayer.get_session() returns a fresh session per call when invoked outside FastAPI DI (pass an explicit new_session + close in finally); shared-transaction batch jobs get poisoned by one lock-wait timeout (open one transaction_scope per row). Root-cause fix (participant_left subscription) deferred — blocked on LiveKit project access. Digest: inbox/2026-12-10-stuck-interview-sweeper.md.

## [2026-12-11] ship | INV-1274 (+ workflows/automation-gate + workflows/release-flow) | Prod-verified on https://mi.interviewkickstart.com (interview f8501851-…, Behavioural, actual=2min ABORTED via webhook, not sweeper). Re-landed via shared-SHA pattern after PR #65 was structurally stuck on automation-testing-gate: reverted qa (PR #66), fresh branch off origin/production tip, single commit e4cf74b, PR #67 qa with Create-a-merge-commit, deploy-qa recorded gate pass for e4cf74b, PR #68 production from same branch cleared gate automatically. Pattern codified in workflows/automation-gate.md (Pattern A shared-SHA + Pattern B admin/revert-reland, with 3 preconditions and the "don't blanket-adopt" caveat). Side finding: production ai_mock_interview_hints table has 0 rows ever (hint persistence broken or not wired on prod) — out of scope for INV-1274, needs a child ticket under INV-1248. Digest: inbox/2026-12-11-INV-1274-prod-verify-and-shared-SHA-pattern.md.
## [2026-12-15] learn | metabase | AIMI Product Health dashboard id 381 (metabase.interviewkickstart.com/dashboard/381) is THE production stakeholder dashboard — health ratings, content & quality, round/topic/difficulty/source splits. Default view Web source + past 13 days. First stop whenever asked about AIMI prod health or quality

## [2026-12-15] ship | INV-1381 (+ repos/ai-mock-interview-fe-v2/gotchas) | Focus Mode question/transcript split + hint UX overhaul. Origin: normal-view hint-card overlapped the editor (stage had no min-width). Delivered: stage min-width guard; Focus Mode split with Hint+camera, opens collapsed; inline hints anchored under question/sub-question; cross-mode hint persistence via shared revealedHints store (no extra API calls); formatHintText for consistent Walkthrough steps; normal view keeps the hint card only. qa PRs #48-#54 merged; prod PR #55 to main open (our 8 files only, excludes unrelated INV-1202 history dim-on-refresh). Only DSA + data-analytics coding rounds use Focus Mode/inline hints; behavioural+ML unaffected. Sentry clean, hint rows confirmed in Metabase. SP 2 (FE, up from 1). New FE gotchas page: z40-vs-z45 IDE overlay stacking, never re-mount WorkspaceLayer, Sphere iframe hairline is cross-origin, worker question_index != UI Q{n}, next dev security-upgrade e2e nudge. Digest: inbox/2026-12-15-INV-1381-focus-mode-hints.md.

## [2026-12-15] index | career-tools | Fresh index of Career Tools (PDC-642): project hub, both repos, FE↔BE contract, INV-1291/1292 | PDC-642
## [2026-12-16] ingest | career-tools-fe | Resume matched to prototype; Jobs/Roadmap/Salary pages built (uncommitted)
## [2026-12-16] update | career-tools-fe | Resume-only worktree career-tools-fe-resume for QA; full work kept in original

## [2026-12-17] ship | career-tools-fe | INV-1291 Resume editor + Target Context UI → PR #8 to qa. Per-line editing (summary/bullet/skills in own card), shared Copy suggestion cards, "Issues to fix" default view, per-bullet/per-header Work Experience, library + selector + sizing polish. Entry-scoped bullet-id fix (contract §9). Local-only dev mocks (mock-resumes/mock-analyses) gated by NEXT_PUBLIC_DEV_MOCK_RESUMES + compile-time flag = dead code in QA/prod. Local reading doc docs/resume-ui-reference.local.md deliberately NOT pushed. BE gaps flagged in-UI: PDF export + PDF/Word JD parse. Verified tsc/eslint/prettier, Vitest 120/120, next build.

## [2026-12-17] ship | career-tools-fe | INV-1291 polish → PR #10 to qa (PR #8 merged; PR #9 closed/superseded). Projects = per-bullet editor like Work experience (shared generic item editor); nav lands on header card; uniform Add/Delete labels + trash icon on all deletes + no divider; inline resume rename (pencil, PATCH /resumes/{id}); unsaved-changes leave guard + banner clears after save; multiline line breaks preserved on display; spacebar-in-filled-boxes fix; empty-volunteering box fixed; Interests sub-box dropped (display-only); Target Context dropdown job picker + auto-select + icon empty state + uniform card heights + custom chevrons + no stray loader; top bar grouped/sized + sticky panels flush under bar. Dead code removed (ResumePreview + content-utils helpers). Added feature backlog to ticket (rich-text/links/icons: plain-string fields → Markdown is smallest BE change, PDF renderer must honour it). Verified tsc/eslint/prettier, Vitest 120/120, next build.

## [2026-12-21] update | career-tools-fe | INV-1291 — Resume suggestions + missing keywords UX. Rewrote `SuggestedEditCard`: editable textarea pre-filled with `suggested`, button "Apply" (was "Copy"); becomes "Applied" after click and re-enables as "Apply" if the user edits the suggested text. Suggestion and resume content are fully independent — editing the original line never mutates the suggestion, editing the suggestion never touches the resume until Apply. Removed previous auto-hide filter: suggestions always stay visible after Apply. Missing-keyword chips + "Missing: ..." caption + Skill match % now compute from `remainingMissingKeywords(content, review.missing_keywords)` — case-insensitive, word-boundary scan across the whole `ResumeContent` JSON (summary, skills, interests, every entry's text). Chips disappear once the user types the keyword anywhere, applies a suggestion that introduces it, or hits Apply all. Local branch only (`fix-resume-suggestions-and-keywords`, off qa tip `bd70375`) — not pushed. Checks: prettier, eslint, tsc, vitest 160/160.

## [2026-12-23] learn | workflows/ticket-descriptions | Added the ticket-readiness pattern (generic, no specific ticket content): the 4 questions a well-written Jira description answers before work starts — what it delivers (name the exact sub-items for an umbrella/audit ticket, not just the parent), how we'll know it's done, what's out of scope, what's the approach. Matches the SDLC readiness bot's check; sourced from its comment pattern on INV-1248 (now INV-1463).

## [2026-12-24] ship | ai-mock-interview-fe-v2 + ik-ai-mock-interview-be | INV-1449 reload persistence + recent-resume dropdown: BE #72 qa merged, #75 production open; FE #56-#58 qa merged, #59 main open. SP 0.25 -> 1. Added tickets/INV-1449.md, fe-v2 gotchas (e2e unmocked 401, URL-param restore, UTC timestamps), and the Update-branch trap to workflows/automation-gate.md (INV-1436 #71 fixed via no-op qa PR #76).

## [2026-12-24] learn | workflows/ticket-descriptions | Added the clean-description section order (user story/problem, per-problem blocks, scope in/out + DoD, work done + proof with Metabase interview table and titled screenshot slots, delivered-work links, status, sizing) with INV-1436 as the reference.
## [2026-12-24] investigate | career-tools-be, uplevel | Up Level jobs as the source for Network jobs

## [2026-12-24] update | tickets | AIMI QA audit umbrella renumbered INV-1248 -> INV-1463 (content unchanged, moved because of story-point spill). Updated parent refs in tickets/INV-1436.md and INV-1449.md. Older INV-1248 mentions from 2026-12-11 (INV-1274 era) left as-is: a different, earlier umbrella.

## [2026-12-24] update | tickets/INV-1273 | Network jobs from Up Level: backend PR open to qa, decisions and open items recorded.

## [2026-12-24] investigate | tickets/INV-1273 | Network jobs on QA shows 0: backend and frontend are fine, the Up Level feed is not built yet. Reproduced locally with the QA code of both repos.

## [2026-12-24] update | tickets/INV-1273 | Up Level live jobs feed: uplevel PR 523 open to qa; QA key and deploy steps recorded.

## [2026-12-24] learn | uplevel | New page: manual QA deploy, settings from Parameter Store at build time, internal endpoint pattern, local testing limits.

## [2026-12-24] ship | career-tools-be, uplevel | INV-1273: live jobs feed and its QA defaults are on QA.

## [2026-12-28] ship | career-tools-fe, career-tools-be | INV-1248: resume rich text on qa; production PRs FE #25, BE #15 (own commits only)
## [2026-12-28] ship | ai-mock-interview-fe-v2 | INV-1467: /connect QR login on QA (#60, #61); prod draft #62 waiting on prod auth + mobile e2e
## [2026-12-28] lint | wiki | fix INV-1467 index indent; remove INV-1464 index line committed by mistake (page not committed yet)
## [2026-12-28] ship | uplevel, career-tools-be | INV-1273: production PRs for Up Level's jobs feed (uplevel #535) and Network jobs (career-tools-be #17, own commit only, waits on the jobs app)
- 2026-12-28 INV-1449: BE prod PR #75 replaced by clean cherry-pick #78 via qa #77; documented BEHIND-blocks-merge on BE production.
## [2026-12-28] lint | tickets/INV-1436, INV-1449 | Production PRs (BE #71, BE #78, FE #59) confirmed merged on GitHub; status lines updated.

## [2026-12-29] ship | ai-mock-interview-fe-v2 | INV-1479: email code on sign-up and mandatory phone number on QA (#65)

## [2026-12-29] update | ai-mock-interview-fe-v2 | QA/production addresses for both brands (Dexity priority); INV-1479 QA findings and social login error format

## [2026-12-29] ship | ai-mock-interview-fe-v2 | INV-1479: sign-in after email code and social login errors, PR #66 to qa

## [2026-12-29] update | ai-mock-interview-fe-v2 | INV-1479: country list and password rules PR open to qa

## [2026-12-29] ship | uplevel-livekit-worker | Hints saved in production, verified on 682394d7; LiveKit CLI 3 deploy fix; PDC-800 tracking audit

## [2026-12-29] ship | ai-mock-interview-fe-v2 | INV-1467 done: /connect QR live and verified on prod; CONSUMED status, scanned-QR timer fix, ?e= environment (#62, #69) | INV-1467

## [2026-12-30] ship | uplevel | Live jobs feed PR 565 to master, replaces PR 535; review comments addressed | INV-1273

## [2026-12-30] add | all repos | Central code review learnings page, with a rule to read it and add to it

## [2026-12-30] ship | ai-mock-interview-fe-v2 | INV-1479: phone number from the lead form on QA (#71), verified with four new accounts; production PR #74 open

## [2026-12-30] learn | services/sentinel, services/metabase | ik-auth production vs qa behaviour, Salesforce phone-only holds, ik-auth databases and encrypted emails

## [2026-12-30] lint | services/sentinel, fe-v2 gotchas | Sentinel's repo is ik-auth (open question closed); user is signed in automatically after the email code
- 2026-12-31 — INV-1485 staff flag on analytics events: QA checked, production PR open; added Analytics gotchas for ai-mock-interview-fe-v2 ([digest](inbox/2026-12-31-analytics-staff-flag.md)).
- 2026-12-31 — INV-1471: hard stop proven on QA; Sphere workspace tracking PR (#83, migration 021) and FE time-up view (#77) open; re-confirmed migrations are manual; MySQL FK-index downgrade gotcha ([digest](inbox/2026-12-31-INV-1471-hard-stop-and-sphere-workspaces.md)).
- 2026-12-31 — INV-1486: question tracking (backend #84, worker #47) open into qa; documented question statuses ([digest](inbox/2026-12-31-question-tracking.md)).
