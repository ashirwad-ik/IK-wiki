# uplevel — shipping to QA, settings, and local testing

Core Django app (`ikickstart/uplevel`, Python 3.9, Django 2.2.5, DRF 3.11.0, MySQL). Checked against `origin/qa` on 2026-12-24.
QA site: `uptest.interviewkickstart.com`. Production site: `uplevel.interviewkickstart.com`.

## Shipping to QA
- **Merging or pushing to `qa` does not deploy.** Run Actions → `build-and-deploy-qa` on branch `qa` (`gh workflow run qa.yml --ref qa`). It takes about 12 minutes: build, then web, celery worker and celery beat.
- `qa` is not protected. The team merges a branch into `qa` locally and pushes; a PR whose commits land that way is marked Merged by GitHub on its own.
- The only PR check is commit-lint: the branch name starts with a ticket key, and each commit subject contains one. **No tests run in CI.**
- The deploy ships everything on `qa`, other people's commits included.

## Settings and secrets
- Settings come from **AWS Parameter Store** (`/qa/<NAME>`, `/prod/<NAME>`), copied into `uplevel/.env` **while the image is built** (`environment_settings/scripts/fetch_creds_from_ssm.py`). A new value needs a new build, not only a restart.
- **GitHub repository secrets never reach the app.** They are for the build and deploy only.
- `os.environ["ENVIRONMENT"]` is written both `QA` and `Qa` in the code: compare it without case.
- A QA-only default in `uplevel/settings.py` is accepted by the team for non-sensitive QA access. Guard it by environment, so production stays empty and refuses calls.

## Server-to-server endpoints
- Pattern: `X-Internal-Api-Key` compared (constant time) with one dedicated setting per caller; an empty setting refuses every call. Examples: `partner_integrations` internal view, `upsurge/authentication.py`.
- Reviewers expect: PRs to `master` (not `production`), key checks as a DRF authentication class in the app's `authentication.py`, serializers in `serializers.py`, viewsets instead of `APIView`, `request.headers` instead of `request.META`. Page lists with a class from `common/pagination.py`, not by hand. All review learnings: [code-review-learnings](../../workflows/code-review-learnings.md).
- Sentry already filters the `X-Internal-Api-Key` header (`uplevel/sentry_utils.py`).
- **An unknown URL answers 200 with an HTML "page does not exist" page, not 404.** To see whether an endpoint is deployed, check for JSON: a keyed endpoint answers 403 JSON without its key.
- `api/public/v1/job` allows writes and returns recruiter details: do not give it to other apps.

## Testing locally
- `requirements.txt` does not install cleanly on Apple Silicon with `python:3.9`: old `reportlab` fails to compile with the new gcc.
- The full app needs MySQL and many settings. For a small view, a standalone project with the same Django and DRF versions and stand-in models is quick, but it does not prove MySQL or middleware behaviour.
