https://golf-ri.com 

## Security configuration

| Setting | Where | Notes |
|---|---|---|
| `SESSION_SECRET` | `.env` | **Required.** The app refuses to start without it. Use a long random value (e.g. `openssl rand -hex 32`). |
| `CORS_ORIGINS` | `.env` (optional) | Comma-separated extra browser origins allowed to call the API. Defaults to `https://golf-ri.com`, `https://www.golf-ri.com` and local dev origins. |

- The API is rate limited per client (300 requests/minute). This relies on `trust proxy 1`, i.e. exactly one
  reverse proxy (nginx) in front that sets `X-Forwarded-For`.
- `POST /api/tee-times/refresh/*` is used by the admin page. It is rate limited, has a per-course/date
  cooldown and a cap on concurrent refreshes (HTTP 429 when exceeded).
- Sessions (booking-site logins) exist only for `/api/foreup` and `/api/teesnap` and live in a bounded in-memory store.
- The container publishes port 3000 on loopback only, runs read-only, non-root, with no capabilities.

### Deploying

Pushes to `master` build the image, run Supabase migrations and deploy over SSH. Every step is in
[`build-and-deploy.yml`](.github/workflows/build-and-deploy.yml); the server has no deploy script. If the new
version does not answer, the previous image is put back (database migrations are not undone). The key belongs to the
`deploy-golf` server user, which may run only the docker commands in that workflow.

Changes to `docker-compose.yml` are applied by hand: update `~/ri-tee-times` on the server before the deploy runs.
The workflow stops before touching the app if the two files differ.
