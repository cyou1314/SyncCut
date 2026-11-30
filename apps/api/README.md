# SyncCut API

Node.js 22+ control-plane service.

## Current endpoints

- `GET /health` — checks API and PostgreSQL availability.
- `POST /webhooks/feishu/bitable/:connectionId` — receives a Bitable workflow/automation HTTP notification, validates its per-connection Bearer secret, validates the record reference, and stores an idempotent event in `feishu_event_inbox`.
- `POST /api/console/devices/pairing-code` and `GET /api/console/devices` — generate one-time pairing codes and list tenant-owned Mac devices.
- `POST /api/agent/pair`, `GET /api/agent/me`, `POST /api/agent/heartbeat`, and `POST /api/agent/unpair` — pair, identify, heartbeat, and revoke a Mac device.
- `GET /api/agent/jobs/next` — lease the next `sync_assets` job for the authenticated device and return short-lived asset download URLs.
- `POST /api/agent/jobs/:jobId/heartbeat`, `/complete`, and `/fail` — maintain the process-fenced lease and report job results.
- `GET /api/console/assets` and `POST /api/console/devices/:deviceId/jobs` — list archived asset versions and queue selected versions for a tenant-owned device.

Job lifecycle requests require the `X-SyncCut-Agent-Session` header. The Mac agent keeps one stable session ID for its process so a restarted or superseded agent cannot complete another process's lease.

The Webhook endpoint deliberately returns quickly. A background worker reads the event inbox, fetches the full Bitable record and attachments, updates the asset index, and creates the cloud distribution copy.

## Local setup

```bash
cp .env.example .env
# Fill DATABASE_URL and server-only Feishu credentials.
npm install
npm test
npm start
```

Apply all numbered migrations in order to a dedicated private PostgreSQL database before starting the API.

## Modules

- `src/feishu-auth.mjs`: current self-built-app token provider; server-side only.
- `src/bitable-client.mjs`: Bitable record read and media download adapter.
- `src/bitable-webhook.mjs`: Webhook authentication, validation and event de-duplication.
- `src/credential-crypto.mjs`: AES-256-GCM helper for encrypted credential persistence.
- `src/server.mjs`: HTTP entrypoint.

## Not implemented yet

- Feishu OAuth login/member identity mapping and connection management UI.
- External Feishu app installation and multi-tenant authorization.
- Production deployment of the M2.2/M2.3 hardening and device-sync migrations, followed by the updated API/Worker rollout.
- Real Mac acceptance of pairing, automatic task polling, signed downloads, failure retry, and offline recovery. M2.3 code and CI coverage are implemented; live-device acceptance remains pending.
- Jianying UI automation, media-library batch import, and timeline adapter.

The Feishu console is available at `/feishu.html` when `PUBLIC_ORIGIN`, `FEISHU_APP_ID`, `FEISHU_APP_SECRET`, and `SYNC_CREDENTIAL_ENCRYPTION_KEY` are configured. Apply every migration first. Feishu OAuth and Bitable operations require real-account verification; see `docs/FEISHU_APP_SETUP.md` for limits.
