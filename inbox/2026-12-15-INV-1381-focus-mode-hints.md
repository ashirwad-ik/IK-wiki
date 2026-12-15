# 2026-12-15 — INV-1381 Focus Mode split + hint UX overhaul (fe-v2)

**Repo:** ai-mock-interview-fe-v2. FE-only. Ticket page: `tickets/INV-1381.md`. New gotchas: `repos/ai-mock-interview-fe-v2/gotchas.md`.

**Origin:** a small normal-view bug — the hint card (`w-[22rem]`, bottom-left) overlapped the editor because the stage column had no min-width (`min-w-0`). Fixing it grew into the full Focus Mode + hint rework.

**Delivered:** stage min-width guard; Focus Mode Question/Transcript split with Hint + camera controls; opens collapsed (full-width editor); inline hints anchored under their question/sub-question; cross-mode hint persistence via a shared `revealedHints` store (no extra API calls); `formatHintText` to normalise Walkthrough steps; normal view keeps the hint card (no Question-tab hints).

**Key learnings (folded into gotchas.md):** z-40 focus view can't stack a popover above the z-45 WorkspaceLayer IDE → render root-sibling at z-47; never re-mount WorkspaceLayer (reloads the Sphere iframe); the top-of-IDE hairline is inside the cross-origin Sphere iframe (not stylable); worker hint `question_index` ≠ UI `Q{n}` (pin to `questions.at(-1).n`); `next dev` injects a `next upgrade --agent=security` nudge that halts e2e once — never run it, just re-run.

**Scope check:** only DSA + data-analytics (coding) rounds exercise Focus Mode / inline hints; behavioural + ML (non-coding) have no such surface and are unaffected. Confirmed hint rows in `ai_mock_interview_hints` (Metabase) for all four tested interviews. Sentry (`ai-mock-interviewer-fe`) clean — no new issues from these changes.

**Shipped:** qa PRs #48–#54 (all merged). Prod PR **#55 → main** open (our 8 files only; excludes the unrelated INV-1202 `history/page.tsx` dim-on-refresh change that also sits on qa). SP = 2 (FE, adjusted up from 1 because the deferred hint-persistence follow-up plus normal/Focus separation and formatting all landed here). Not merged.
