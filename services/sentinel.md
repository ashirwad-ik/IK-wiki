# Sentinel (IK auth service)

IK's own authentication service. Owns login/sign-up/password reset/token refresh. Fronts AWS Cognito.

## Role

- FE authenticates against Sentinel, not Cognito directly.
- Sentinel sets HttpOnly cookies on the FE origin containing Cognito-issued JWTs.
- BE verifies the JWTs via Cognito's JWKS (see [`cognito.md`](cognito.md)).

## FE touchpoints

- `src/utils/apiUtils.ts` → `sentinelFetch()` — calls Sentinel without the auto-logout-on-401 behaviour of the primary `apiClient()`.
- `AuthProvider`, `src/utils/auth.ts` handle login/refresh orchestration.
- `/auth/refresh` is the refresh endpoint hit by `apiClient()`'s single-flight 401 handler.

## Hosts (shape only — values in team password manager / env)

| Env | `NEXT_PUBLIC_SENTINEL_AUTH_BASE_URL` shape |
|---|---|
| QA | `https://qa-auth.interviewkickstart.com` |
| Prod | `https://auth.interviewkickstart.com` |

## Behaviour worth knowing (read from the `ik-auth` code, 2026-12-30)

- **`source_app` is on `qa`, not yet on `production`.** Production ignores the field rather than rejecting it, so sign-up and login should still work, but the app is not recorded.
- **`/auth/users/me/`:** production has only `PATCH` (saves email or phone) and `DELETE` (soft-deletes the account). `GET` is on `qa` and returns 404 while `ID_SYNC_ENABLED` is off. Without it, the AI Mock Interview frontend can't look up a missing number for users who are already logged in; they are asked at their next login.
- **Social accounts:** an email registered with Google can't be joined by LinkedIn, Meta or Apple. This is deliberate and shows as "Account already exists".
- **Salesforce sync can hold an account.** If the phone number matches an existing customer but the email doesn't, `user_system_links` is `failed` with `held: phone-only match to customer …`. Seen once on QA; whether that is the intended result for real users is a question for the auth team.
- To check saved data, see [`metabase.md`](metabase.md).

## Not in this wiki

Sentinel's own internals. It is a separate Django service in the `ikickstart/ik-auth` repo (branches `qa`, `production`); read it there when context extends that far.
