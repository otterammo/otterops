# OtterOps Secrets

Local secrets are stored under `secrets/` and are not committed.

## Required Files

| File | Service | Description |
|---|---|---|
| `secrets/cloudflare_token` | Cloudflared | Cloudflare tunnel token |
| `secrets/grafana_admin_password` | Grafana | Grafana admin password |

## Permissions

```bash
chmod 700 secrets
chmod 600 secrets/*
```
