# Automation testing gate — the rebase trap

How the "main merge blocked" problem actually works, and how to unblock it.

## The gate rule

Before any MR into `main` can be merged, an automation gate checks **two** things against the exact commit SHA sitting at the tip of the MR:

1. **That SHA was merged to `staging` first.** The gate keeps a record of what SHA landed on staging.
2. **E2E automation passed on that same SHA.** QA's E2E pipeline runs against staging after every staging merge and tags its pass/fail against the SHA that was merged.

Both must be YES for the `main` merge to proceed. One NO and the MR sits blocked, no matter how green the in-repo CI looks.

## Why it breaks after a rebase

A commit's SHA is a hash of its content *and* its parent. When you rebase your branch onto a newer `main`, Git replays each commit on top of the new base — **new parent → new SHA on every commit**, even if the diff is byte-identical.

The gate watches SHAs, not diffs. So:

1. You merge your branch to `staging`. Tip SHA on staging is `ABCD`.
2. QA's E2E runs on `ABCD` → passes. Gate now knows: `ABCD` is on staging + green.
3. You open an MR to `main` from the same branch tip `ABCD`. Gate says yes to both checks. Good so far.
4. **Before you can merge, someone else's PR lands on `main`.**
5. You rebase your MR onto the new `main`. Your top commit is now `EFGH` (same diff, different hash).
6. Gate re-runs: is `EFGH` on staging? **No.** Did E2E pass on `EFGH`? **No** — it ran on `ABCD`. Merge blocked.

## How to unblock

Push the rebased branch to `staging` again so the gate sees the new SHA on staging and E2E re-runs on it:

1. `git rebase origin/main` on your branch (you already did this above).
2. Open or update the `staging` MR pointing at the same rebased branch; merge it to `staging`.
3. Wait for E2E automation to run and pass on the **new** SHA (`EFGH`).
4. Now the `main` MR's gate checks will pass; merge it.

Short form: **any time you rebase, you re-promote through staging before main can accept it.** The in-repo CI passing again isn't enough — the external E2E has to re-pass on the new SHA.

## How to avoid it

- Prefer **merge** over **rebase** on the `main`-targeted MR when the base has moved — merge commits preserve the original SHAs the gate already approved. Only an option where the team allows merge commits on `main` (check repo policy).
- Keep the gap between staging-merge and main-merge short. The longer the wait, the higher the chance someone else lands first and forces a rebase.
- If you *must* rebase, do it once, push to staging first, let E2E finish, then merge to main — in that order.

## Signals that it's this problem, not something else

- In-repo CI on the MR is **green**, but the merge button is **disabled** or the merge is refused.
- The gate check in the MR shows a message along the lines of "commit not found on staging" or "no passing E2E run for this SHA."
- A recent `git log --oneline` shows your branch tip is a new commit (post-rebase) that doesn't exist on `origin/staging`.

If you see all three, this is the rebase trap. Do the re-promote through staging above.

## Scope

This document is about the external E2E automation gate guarding `main`. In-repo GitHub Actions (`ci.yml`, `backend-deploy.yml`, `vercel-deploy.yml`) are a separate layer and don't enforce this rule — they check code hygiene and deployments, not E2E coverage.

## AIMI-specific: the cherry-pick trap on production PRs (2026-12-11, INV-1274)

For the AIMI repos (`ik-ai-mock-interview-be`, `ik-ai-mock-interview-fe`), the release flow is **not** `qa → main` with rebase — it's a separate `qa` PR and a separate `production` PR, each with its own branch base (see [`release-flow.md`](release-flow.md)). The gate is still SHA-scoped and still QA-flow only (`deploy-qa`'s `e2e` job is the only thing that fires it in BE; FE's `vercel-deploy` fires it on qa and production, but production never records a pass there either). So if the production PR's tip SHA was never on qa, the gate shows "Expected — Waiting for status to be reported" forever. On the AIMI BE this is the normal case because the production branch is cherry-picked / re-applied onto `origin/production`, which produces a brand-new SHA the gate has never seen.

Two ways to unblock, pick by situation:

### Pattern A — shared-SHA release (preferred for straightforward fixes)

Base one branch on `origin/production`, land the whole change as a **single commit**, PR it to `qa` first with **Create a merge commit** (preserves the branch commit's SHA in qa history), deploy-qa so the gate records a pass against that SHA, then open the production PR from the **same branch**. The gate observes the recorded QA pass for that SHA and clears.

Conditions that must hold for this to work:
1. The final shape of the fix is known up front (no iterative debugging on qa after the first push).
2. The qa PR can be merged with **Create a merge commit** (not Squash, which invents a new SHA on qa).
3. The branch is based on `origin/production`, not `origin/qa` — otherwise the production PR drags qa-only commits into production.

If debugging after the qa deploy forces new commits, this pattern dies: either iterate locally and force-push once (then re-open the qa PR), or fall back to Pattern B.

### Pattern B — admin merge or revert-and-re-land

When Pattern A isn't viable (iterative debugging, multiple qa PRs already merged, squash-only qa, …) you have two exits:

- **Admin merge on the production PR.** Legitimate; ask the manager or repo admin. Not a failure.
- **Revert the feature from `qa`**, then re-land it as one clean commit following Pattern A. Costs one revert PR and a brief feature-off window on qa, but gives a clean history on both branches. This is what INV-1274 did (PR #66 revert, PRs #67/#68 re-land) after PR #65 was stuck.

### Worked example (INV-1274, 2026-12-10 → 2026-12-11)

- Original mistake: shipped the sweeper as 3 feature commits across 3 qa PRs (#62/#63/#64), then cherry-picked/squashed onto `origin/production` as a 4th brand-new SHA `5e4567b` (PR #65). Gate on #65 was never going to pass — that SHA didn't exist on qa.
- Fix: PR #66 reverted #62/#63/#64 from qa. New branch `INV-1274-stuck-interview-sweeper` cut off `origin/production` tip, final-shape sweeper copied in as one commit `e4cf74b`. PR #67 landed it on qa with Create a merge commit; deploy-qa recorded the gate pass against `e4cf74b`. PR #68 opened from the same branch to production; gate cleared on the recorded pass; merged.

### The "Update branch" trap (INV-1436 / INV-1449, 2026-12-24)

A production PR can show "This branch is out-of-date with the base branch" when production gained commits after you branched. That banner is cosmetic if the merge is clean and the gate is already green on the PR tip. **Do not click Update branch** (merge-commit or rebase): it mints a new tip SHA the gate has never seen (rebase also force-pushes). Merge the PR as is, with Create a merge commit.

If it was already clicked (INV-1436 #71): open a PR from the same branch into `qa`, merge it with Create a merge commit, wait for deploy-qa to record the pass for that tip, and the production PR clears with no new commits. The qa PR may list production's commits as +/- lines; if `qa` already has the same content under other SHAs the net change is empty (check with `git merge-tree --write-tree origin/qa <branch>` and diff against qa's tree). Reviewer approval does not satisfy the gate; only an admin override would.

BE `production` *does* block merging while BEHIND (merge button greyed; classic protection not readable without admin, ruleset shows strict=false, so trust the PR's `mergeStateStatus`). Clean route used for INV-1449 (2026-12-28): new branch off current `origin/production`, cherry-pick the single commit (verify identical `git patch-id`), qa PR with merge commit, deploy-qa, production PR from same branch → gate green + CLEAN; close the old PR with a link.

### Don't adopt as a blanket "always do this"

Pattern A is a workaround for how this gate is wired, not an engineering ideal. The real long-term fix is on the gate itself — compare tree content (or a semantic hash of the diff) instead of binding to a commit SHA, so cherry-picks carry the pass automatically. Worth flagging to the gate owner (Dipen) when raising unrelated infra feedback; it would make both patterns above unnecessary.
