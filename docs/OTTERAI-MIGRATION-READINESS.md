# OtterAI Migration Readiness

Date: 2026-07-06

This document prepares the future `otterai` migration. No AI services were migrated or changed during otterops finalization.

## Current Source Repository

Observed locally at `/home/otterammo/otterai`.

Current compose service:

| Service | Image | Host port | Container port | Persistent data |
|---|---|---:|---:|---|
| `open-webui` | `ghcr.io/open-webui/open-webui:${OPEN_WEBUI_VERSION:-main}` | `${OPEN_WEBUI_PORT:-3002}` | `8080` | `open-webui/data:/app/backend/data` |

Ollama and other model runtimes are intentionally not part of the current `otterai` repo yet.

## Estimated Downtime

Expected downtime for the current Open WebUI-only migration: 5 to 15 minutes, mostly for final data sync and container start.

Downtime will increase if Ollama, model storage, GPU runtime setup, or additional AI services are added before migration.

## Required Docker Networks

Current compose uses the default project network only.

Recommended target posture before migration:

| Network | Need |
|---|---|
| default `otterai` network | required for current Open WebUI compose |
| `mgmt-net` | optional for monitoring/log access |
| future `ai-net` | optional if model runtimes are added and should be isolated |

Do not attach AI services to otterops networks until the final target design is chosen.

## Persistent Volumes And Data

Required:

- `open-webui/data`

Validate SQLite files after copy:

- `open-webui/data/webui.db`
- `open-webui/data/webui.db-shm`
- `open-webui/data/webui.db-wal`

Recommended copy strategy:

1. Stop Open WebUI on the source host.
2. Copy the repo and data.
3. Start Open WebUI on the target host.
4. Validate login, conversations, users, and model/provider settings.

## Environment Variables

Current compose uses:

| Variable | Purpose |
|---|---|
| `OPEN_WEBUI_VERSION` | image tag |
| `OPEN_WEBUI_PORT` | host port, default `3002` |
| `TZ` | container timezone |

The current `.env` contains many inherited stack variables that are not used by the current Open WebUI compose. Clean this before migration if the repo remains AI-only.

## Secrets

No local secret file is required by the current compose file.

Before migration, verify whether Open WebUI has provider tokens or credentials stored in its SQLite data or environment.

## Rollback Strategy

1. Keep the source `otterai` repo and data intact.
2. Do not delete source containers or volumes after first target start.
3. If validation fails, stop the target container and restart source Open WebUI.
4. Keep DNS/routes unchanged until validation passes.

## Validation Checklist

- `docker compose config --quiet`
- Open WebUI container starts.
- Host port responds.
- Existing login works.
- Existing user data/conversations are present.
- Provider/model configuration is intact.
- Logs show no database migration errors.
- If monitoring is added, Prometheus target is up.
- Rollback restart on source host is tested or clearly documented.

## Future Additions To Plan Separately

- Ollama or other model runtime placement.
- GPU runtime and driver requirements.
- Model storage path and backup policy.
- Open WebUI public/tailnet route.
- Monitoring metrics endpoint.
- Backup inclusion in otterops or otterai backup policy.

