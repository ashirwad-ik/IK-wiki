# LiveKit

Real-time audio/video for the live interview session.

## Flow

1. FE calls BE `POST /api/v1/ai_mock_interview/user/{id}/launch`.
2. BE mints a room + access token via `services/agent/livekit_adapter.py` and returns them.
3. FE connects to the LiveKit URL (`NEXT_PUBLIC_LIVEKIT_URL`) with the token via `livekit-client` / `@livekit/components-react` on the `/session/[roomId]` route.
4. When the room ends, LiveKit calls BE webhook `POST /api/v1/ai_mock_interview/webhook/livekit-webhook` (`room_finished`). BE kicks off transcript ([`s3.md`](s3.md)) and report ([`dynamodb.md`](dynamodb.md)) processing.

```mermaid
sequenceDiagram
    FE->>BE: POST /launch
    BE->>LiveKit: mint room + token
    LiveKit-->>BE: {room, token}
    BE-->>FE: {room, token, url}
    FE->>LiveKit: connect(room, token)
    LiveKit->>BE: POST /webhook/livekit-webhook (room_finished)
    BE->>S3: write transcript
    BE->>DynamoDB: write report
```

## Code

- BE: `services/agent/livekit_adapter.py` (tokens + room), `services/external/livekit_service.py` (admin ops), `routers/*` for the webhook.
- FE: `livekit-client`, `@livekit/components-react`, `AgentProvider` wrapping only the `/session` route.

## Env vars (names only)

| Side | Var |
|---|---|
| BE | `LIVEKIT_API_KEY` 🔑, `LIVEKIT_API_SECRET` 🔑, `LIVEKIT_URL` |
| FE | `NEXT_PUBLIC_LIVEKIT_URL`; plus `NEXT_PUBLIC_LIVEKIT_API_KEY` / `_SECRET` are present but likely vestigial — see `repos/ik-ai-mock-interview-fe/gotchas.md` |

See [`../env/README.md`](../env/README.md).

## Stay / hitch cascade (unresolved, 2026-11-13)

Found via INV-1185. The agent worker is in a **separate repo** called `uplevel-livekit-worker` — not in this workspace. Worker is dispatched by `RoomConfiguration(agents=[RoomAgentDispatch(agent_name="uplevel-livekit-worker")])` in BE `services/agent/livekit_adapter.py` (~L81), applied **once at room creation** — if it leaves, nothing auto-re-dispatches it.

Cascade when Chrome's native "Leave site?" prompt briefly hitches WebRTC:
1. Agent worker sees candidate "disconnect", leaves the room.
2. Room goes empty → LiveKit's `empty_timeout` fires (small default).
3. LiveKit posts `room_finished` → BE `terminate_session_webhook.py` marks interview `ABORTED` with no grace.

**Two-part fix (not yet implemented):**
- BE (`ik-ai-mock-interview-be`): raise `empty_timeout` to ~120s in `RoomConfiguration`; add minimum-duration guard in the `room_finished` webhook handler before marking ABORTED.
- Worker (`uplevel-livekit-worker`): 30–60s grace period before leaving on candidate disconnect; resume on reconnect.

Part 1 alone stops ABORTED rows but leaves the candidate reconnecting to a silent (no-agent) room.

See [`../repos/ik-ai-mock-interview-be/gotchas.md`](../repos/ik-ai-mock-interview-be/gotchas.md) and [`../repos/ai-mock-interview-fe-v2/overview.md`](../repos/ai-mock-interview-fe-v2/overview.md) → "Stay flow + mic cascade".

## `room_finished` delivery gap on ungraceful disconnect (2026-12-10, INV-1274)

`room_finished` is the BE's only end-of-interview signal. It does not always fire on ungraceful disconnects (force-quit the browser, close the laptop, lose network): the AI worker is still a participant so `empty_timeout` never elapses, and if the client dies ungracefully no `disconnect` event is sent. The interview row stays `IN_PROGRESS` with `end_time = NULL` forever — the audit's D-9 ("missing from History") and RP-7 ("0 / 45 min") findings both trace here.

**Backstop shipped (INV-1274):** in-process `asyncio` sweeper on the BE's FastAPI `lifespan`, every 5 min on every replica. Sweeps any `IN_PROGRESS` row past `start_time + scheduled_duration_minutes + 15 min` grace to `ABORTED` via the same atomic `terminate_if_in_progress` guard the webhook uses — race-safe with a late webhook on the same row. Per-row transactions so one locked row doesn't poison the batch. Env vars (optional): `STUCK_INTERVIEW_SWEEP_INTERVAL_SECONDS` (default 300), `STUCK_INTERVIEW_SWEEP_GRACE_MINUTES` (default 15).

**Root-cause fix (not yet shipped):** subscribe the BE to LiveKit's `participant_left` webhook so the close fires within seconds of candidate disconnect regardless of room state. Blocked on LiveKit project / worker-repo access.

See [`../inbox/2026-12-10-stuck-interview-sweeper.md`](../inbox/2026-12-10-stuck-interview-sweeper.md) and [`../tickets/INV-1274.md`](../tickets/INV-1274.md).

## Agent deploys: LiveKit CLI 3 needs `LIVEKIT_LEGACY_AUTH=1` (2026-12-29)

The worker's deploy workflows install the latest CLI each run. From 3.0 the CLI refuses API-key login ("no user is signed in") unless `LIVEKIT_LEGACY_AUTH=1` is set; worker PR #44 sets it. A failed deploy also means changes to the env secret (`PROD_ENV_FILE`) are not live: updating the secret alone does nothing until a deploy succeeds. See [`inbox/2026-12-29-hints-saved-in-prod-and-tracking-audit.md`](../inbox/2026-12-29-hints-saved-in-prod-and-tracking-audit.md).

## Open questions

- Confirm FE-side LiveKit secret can be removed (server-side token is the design).
- Who owns `uplevel-livekit-worker` repo access? Needed to ship Part 2 of the Stay-cascade fix **and** the `participant_left` root-cause fix for INV-1274.
