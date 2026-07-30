# OtterOps Independence Audit

Date: 2026-07-05

## Dependency Report

No active compose files, scripts, secrets, or service configs depend on files from sibling repositories.

The backup service now backs up otterops-owned configs and data only. It no longer mounts media repository paths.

## Removed Compatibility Shims

All split-time symlinks were removed from `~/media`. Otterops service paths are now repo-local.

## Environment Strategy

- `.env.example` is the committed template.
- `.env` is the local runtime file and is not committed.
- `port_pins` contains shared port defaults.
- `version_pins` contains image version defaults.
- `secrets/` contains `cloudflare_token` and `grafana_admin_password`, and is not committed.

## Network Strategy

`networks.yml` declares shared Docker networks as external. The networks must be created on the host before deployment. Existing networks were not deleted or recreated.

Required networks:

- `dmz-net`
- `frontend-net`
- `backend-net`
- `download-net`
- `mgmt-net`
- `security-net`
- `immich-net`

## Layout Notes

Service directories remain at the repository root to preserve existing bind mount paths and operational familiarity. Standard support directories include `docs/`, `scripts/`, and `secrets/`.

## Verification

Run:

```bash
export COMPOSE_ENV_FILES=port_pins,.env,version_pins
docker compose config --quiet
docker compose ps
```

## Technical Debt

- The backup helper scripts are inherited from the original stack and should be reviewed for exact otterops restore coverage.
- Traefik still owns entrypoints for services in other repos; this is intentional shared networking, not a filesystem dependency.

## Recommendations Before Machine Migration

- Decide which host will own shared network creation.
- Decide whether Traefik remains the single ingress point or moves to the future gateway host.
- Test backup restore into a clean clone before moving services.
