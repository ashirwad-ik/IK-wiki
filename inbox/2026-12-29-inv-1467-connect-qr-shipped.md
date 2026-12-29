# 2026-12-29 — INV-1467 /connect scan-to-log-in shipped to prod

- Prod live on `mi.dexity.com` and `mi.interviewkickstart.com`; verified end to end on prod (scan 200, approve 204, login + redirect to setup with round preselected).
- Three contract details found only by testing, none in the original endpoint list: status word `CONSUMED`; approve `context.product`; `environment` (`qa` / `prod-dexity` / `prod-ik`) on scan/approve, carried in the QR as `?e=`.
- Review fix: scanned QR no longer replaced by the local refresh timer.
- Testing without the app: local helper played the phone (scan/approve with a web access token); prod auth rate-limits link creation, so don't loop many creates.
- Follow-up outside the ticket: mobile app release reading `?e=`.
