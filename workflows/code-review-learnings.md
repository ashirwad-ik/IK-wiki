# Code review learnings (all IK repos)

The one place for what reviewers teach us. It holds the general lesson, not the specific bug.

**Read it** before writing code in an IK repo, before raising a PR, and at the start of any code review.
**Add to it** every time a PR gets review comments (see "Adding a learning").

These are defaults. If a repo clearly does something else, follow the repo.

## Checklist before raising a PR

**Branch and PR**
- [ ] Target the branch the team merges into. Check it, do not assume: `gh api repos/<owner>/<repo> --jq .default_branch`, and where recent merged PRs went. "Main" in a comment can mean a branch named `master`.
- [ ] The PR has only our own commits, on top of the latest target branch.
- [ ] Say in the description what was tested and what was not.

**Fits the codebase**
- [ ] Open two or three similar pieces of code in the same app and copy their structure. Working code that ignores the team's pattern still gets sent back.
- [ ] Each piece is in its usual file. No new file that mixes several kinds of code.
- [ ] Search for a shared helper or base class before writing the logic by hand.
- [ ] Use the framework's own feature for the job, and the right one.
- [ ] Prefer the clear, modern way to call something over the low-level one.

**Safe**
- [ ] Existing callers still work: run the real caller's code against the change where possible.
- [ ] No secret in code. A missing or empty secret refuses access.
- [ ] Only the needed fields are returned. No personal or internal data.
- [ ] The number of database queries does not grow with the number of rows.

**After a review comment**
- [ ] Fix the comment, then look for the same kind of problem in the rest of the PR before pushing.
- [ ] Answer a "why?" comment with the reason, not only a code change.

## Learnings

### General
| Learning | Why | Seen in |
|---|---|---|
| Match the team's pattern before writing, not after review | Most comments were about structure, not bugs | uplevel PR 535 |
| One comment usually has relatives: check the whole PR for the same kind of issue | Avoids another review round | uplevel PR 565 |
| Confirm the target branch from the repo itself | The PR had to be raised again | uplevel PR 535 |
| Never bring a whole environment branch into a PR | Reviewers cannot see the real change | career-tools-be PR 16 |

### Django and DRF
| Learning | Why | Seen in |
|---|---|---|
| Checking who is calling (key, token) is an authentication class in `authentication.py`. A permission class decides what a known caller may do | Each has its own job in DRF | uplevel PR 535 |
| Serializers go in `serializers.py`, not next to the view | People know where to look | uplevel PR 535 |
| Use a viewset registered on the router, not `APIView` (uplevel) | Team style, and less code | uplevel PR 535 |
| Read headers with `request.headers.get("X-Name")`, not `request.META["HTTP_X_NAME"]` | Uses the header's real name | uplevel PR 565 |
| Page a list with the shared pagination class, not by slicing. Found in our own review | Less code, same behaviour as other lists | uplevel PR 565 |

### Frontend
None yet.

## Adding a learning
1. Turn the comment into a rule that helps on a different PR. Leave out ticket details and code.
2. If a row already covers it, add the PR to "Seen in". A repeated learning belongs in the checklist.
3. If it holds for one repo only, name the repo in the row and add the detail to `repos/<repo>/`.
4. Do not add a comment that was a misunderstanding or a one-off.
