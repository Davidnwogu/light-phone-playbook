# Companion server

Needed when sign-in can't happen on the phone, content needs conversion, secrets must stay off
the device, or the only good library is not on the SDK allow-list (e.g. Python-only).
Pattern from light-audible (FastAPI + Postgres + S3 bucket on Railway, Nov 2026).

## Shape

- **Setup web pages** behind a password (HTTP Basic) where the user signs in to the third-party
  service from a computer browser and gets a pairing code.
- **Pairing:** the phone posts a short-lived 6-digit code (lockout after 5 tries, 10-minute
  expiry) and gets a device token. Store only token hashes; re-pairing revokes old tokens.
- **Phone API** with bearer-token auth. Use stable error bodies, but have the tool classify
  failures by **HTTP status first** and never require a JSON body on errors.
- **Third-party client isolated in one module** behind an interface, with a fake for tests.
- Encrypt stored third-party credentials (e.g. Fernet with a key from env).
- Heavy work (downloads, conversion) in a background worker with retries, and recovery of
  stuck jobs on restart. The phone polls a status endpoint.
- Serve large media from presigned bucket URLs, so audio never passes through the server.

## Hosting

- Railway deploys on push to `main`, with Root Directory set to `/server` and watch paths
  `/server/**`, so tool-only merges don't redeploy. The user prefers GitHub-push deploys over
  the Railway CLI and creates Railway resources themselves.
- Keep it portable: plain Postgres via `DATABASE_URL` with Alembic migrations, S3-compatible
  storage with a configurable endpoint.
- Railway services sleep when idle. The first request can take more than 30 s, so the tool
  retries a timeout once and shows "Connecting…" instead of an error.

## Phone-side lessons

- **Clock skew:** record the server's clock offset from the `Date` header of each response and
  stamp writes with `device now + offset`. Also clamp on the server.
- **Offline:** queue outgoing writes (positions) in DataStore and send them later; resolve
  "local unsent newer than server" in favour of local.
- **Normalize pasted server addresses:** no scheme, trailing slash, `/setup/` path, `http://`.
- **Expiring URLs:** keep `expires_at`, refresh before reuse if close to expiry.
- **Never let an empty sync from the third party delete local data** (an empty library response
  deleting every book was light-audible's most serious follow-up).

## Repo layout

`server/` and `tool/` in one repo is easy while private. If the tool might be submitted to
Light (public repo required), put the server in its own repo from the start.
