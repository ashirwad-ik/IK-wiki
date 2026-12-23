# Ticket description cadence (Jira)

How to keep a Jira ticket description honest and stakeholder-readable, from pick-up to close-out. Two mandatory touch-points, same template both times.

Learnt the hard way on the CareerOps sunset tickets (INV-1073 / INV-1234 / INV-1235, 2026-12-07..08): descriptions that only say "we did some work locally" get rejected by the SDLC bot and the maintainer review. Every description must end with a linked artefact (or an explicit "nothing to link") and a sizing justification that cites the official baseline.

## When to touch the description

| Trigger | What to do |
|---|---|
| **To Do → In Progress** | Update the description with scope, expected deliverables, and a story-point justification citing the [Applied AI Story Pointing Guide](https://uplevel-watch.atlassian.net/wiki/spaces/PM/pages/3146612780/Applied+AI+story+pointing+examples). Resolve any open SDLC-bot feedback. |
| **After shipping (or on close-out / Won't Do)** | Revisit the description and the story-point value against actual effort, complexity and scope changes. Explicitly justify any delta from the original estimate. Add a "Delivered-work link" section pointing at the PR / doc / dashboard. |

If scope changes mid-flight, treat it as a mini-close-out: re-run the "after shipping" step at the moment of change, don't wait for the final close.

## Required sections in every description

1. **Scope** — one paragraph. What's in, what's out.
2. **Expected deliverables** — bullet list. What a reviewer will be able to click when this is done.
3. **Status** (updated at close) — one line stating the real end state. Scope-reduced / Won't Do / Done end-to-end.
4. **Related** — links to parent / sibling tickets, upstream PRDs, sibling PRs.
5. **Delivered-work link (addressing the SDLC bot)** — PR, doc, dashboard, Slack-thread write-up, or an explicit *"nothing to link, closing as Won't Do"*. Never leave this empty if the SDLC bot has already asked.
6. **Sizing justification** — see template below.

## Sizing-justification template (reusable shape)

Three bullets, same three slots each. Reviewer can one-click every citation.

```markdown
### Sizing justification — <N> SP (<optional: "not M" / "adjusted from M">)

Reference: [Applied AI Story Pointing Guide](https://uplevel-watch.atlassian.net/wiki/spaces/PM/pages/3146612780/Applied+AI+story+pointing+examples).

* **<Comparator example name>** — <SP band, row, link to the table row>. Assumption printed in the guide: *"<quoted assumption>."* <Why it does or does not fit our work.>
* **<Second comparator or scope note>** — <same shape>.
* **<Verdict>** — <lands at X SP because Y>. Delivered as <PR / doc / nothing countable>.
```

Slot meanings:

| Slot | What goes there | Why it matters |
|---|---|---|
| **Reference** | Named guide example + SP + row + anchor link + quoted assumption | Reviewer lands on the exact row being cited — no "trust me" |
| **Our reality** | File paths, module names, PR numbers | Everything is grep-able / clickable — no hand-waving |
| **Verdict** | One-line conclusion | Reviewer doesn't have to synthesise it |

## Story-point reduction conventions

- **-1 for scope-cut tickets** where the ticket's code mostly landed but the explicit deliverable (deploy / upload / publish) did not. Example: INV-1234 landed the extraction + cleaning pipeline but not the Langfuse upload → 2 SP → 1 SP.
- **-1 and often more** when no code shipped at all, only a thinking artefact. Compare against the 0.25 SP row 2 *"Small ad-hoc report"* baseline — a strategy table matches this shape better than a 1 SP coding task. Example: INV-1235 → 1 SP → 0.25 SP.
- **+1 (hold at the higher band)** when a baseline assumption printed in the guide does not hold (e.g. "Langfuse provisioned" but Langfuse was in fact net-new). Example: INV-1073 held at 3 SP against a nominal 2 SP comparator.
- **Prefer "Won't Do" over 0 SP** when the ticket genuinely delivered nothing countable.

## Handling the SDLC bot

The SDLC-bot comment ("this ticket is resolved, but nothing it delivered is linked") is addressed in two places:

1. Inside the description, under *Delivered-work link*. Keep the whole picture — PR, doc, or an honest "nothing to link".
2. As a reply on the bot's own comment. Keep this short: paste the link plus a one-sentence scope note so the link is not misread.

If the ticket delivered nothing countable, say so directly in the reply — reviewers consistently prefer a straight *"no PR, no doc; closing as Won't Do"* over fabricated references.

## Clean ticket description — section order (reference: INV-1436)

[INV-1436](../tickets/INV-1436.md) is the model description: a reader can see the problem, the boundaries, the evidence and the sizing without opening the code. Use this order (it supersedes the shorter "Required sections" list above when writing a full description; the same content, in reading order):

1. **User story** — "As a <user>, I want <outcome> so that <value>", then the **problem** with a short repro (numbered steps) and the root cause in one paragraph.
2. **One block per problem** when a single ticket covers several (e.g. "Problem / repro 1", "Problem / repro 2"), each with its own repro and finding. If an item turned out not reproducible, say so and keep it as a closing verification, not an open defect.
3. **Scope (in)**, **Scope (out)**, **Definition of done** — in that order. Out-of-scope names what is deliberately untouched (other repos, vendor templates, adjacent behaviour). Definition of done is checkable on QA, one bullet per condition.
4. **Work done / proof**:
   - Code changes: file path and what changed, one line each.
   - For anything verified through real interviews or runs, a small table of the real records (interview id, round/topic, length, status, which finding it evidences), read from the QA Metabase DB (`Uptest DB`, read-only, aggregates and ids only, never personal data or file names). It lets stakeholders confirm the value against real rows.
   - Proof screenshots: a heading/title per screenshot saying what it shows, with the interview id at the top where one applies. The assistant writes the titles and leaves the images; the human pastes the screenshots (screenshots are never ingested by an agent).
5. **Delivered-work link** — QA PRs and the final production PR. If the final PR is not raised or linked yet, leave that line empty/"link once raised"; the human fills it in.
6. **Status** — one line with the real end state.
7. **Sizing justification** — the template above, naming the original estimate, why the delivered scope moved it (or not), the band matched, the upper band ruled out, and the verdict.

Keep it in the team's vocabulary (see "Chat-session vocabulary stays out"). Do not copy a specific ticket's wording; restate the sections for the ticket at hand.

## Chat-session vocabulary stays out

Per `~/Desktop/IK/AGENTS.md` ("Chat-session context stays in chat"): never let planning labels (`SP1`, "phase 0", "slice A"), first-person bug narratives ("my first list was wrong", "cost one round-trip to catch"), or "as discussed in chat" leak into a Jira description, comment, or sibling PR. Describe the work in the team's own vocabulary, not the scoping vocabulary used to plan it.

## Ticket-readiness pattern (what makes a ticket "well-written")

Before work starts, a Jira description should survive the SDLC readiness bot's check without a follow-up comment. The bot (and any reviewer) checks for four things — write them in, don't wait to be asked:

1. **What does this ticket deliver?** Name the exact sub-items/bugs/deliverables *this* ticket fixes — by their own ids if they have any (e.g. "Delivers: US-7, US-8, F-5"). If the ticket only *tracks* a larger list (a audit/umbrella ticket covering many issues), say plainly which subset is in scope here versus merely catalogued for later.
2. **How will we know it's done?** A concrete, checkable condition — "each listed item no longer reproduces on QA," not "it's fixed."
3. **What's out of scope?** Name the sibling/separate tickets that cover the rest, so a reviewer doesn't wonder whether you forgot something.
4. **What's the approach?** One or two lines on how the in-scope items will be grouped and worked (e.g. "FE items in one PR, worker/prompt items in another") — enough to orient a reviewer, not a full plan.

This applies at any size: a single bug ticket answers all four in a sentence each; an umbrella/audit ticket (many sub-items rolled under one parent, each with its own id) needs it most, since "delivers" is exactly where readers get lost without an explicit subset.

Keep this pattern generic — don't copy a specific ticket's wording into a new one; restate the four answers for the ticket at hand.

## Worked examples

- [INV-1073](../tickets/INV-1073.md) — SP held at 3 SP (vs nominal 2 SP comparator) because the Langfuse-provisioned assumption didn't hold.
- [INV-1234](../tickets/INV-1234.md) — SP reduced 2 → 1 on scope cut; delivery link is [career-ops#16](https://github.com/ikickstart/career-ops/pull/16).
- [INV-1235](../tickets/INV-1235.md) — SP reduced 1 → 0.25 because only a strategy table shipped, no code.
