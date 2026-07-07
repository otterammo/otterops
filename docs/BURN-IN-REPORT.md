# OtterOps Burn-In Report

Date: 2026-07-06

## Compose

`COMPOSE_ENV_FILES=port_pins,.env,version_pins docker compose config --quiet` passed on the otterops host.

## Container State

| Service | State |
|---|---|
| `alertmanager` | running, healthy |
| `autoheal` | running, healthy |
| `backup` | running, no healthcheck |
| `cadvisor` | running, healthy |
| `cloudflared` | running, healthy |
| `docker-gc` | running, no healthcheck |
| `dozzle` | running, healthy |
| `fail2ban` | running, healthy |
| `grafana` | running, healthy |
| `loki` | running, healthy |
| `node-exporter` | running, healthy |
| `portainer` | running, no healthcheck |
| `prometheus` | running, healthy |
| `promtail` | running, healthy |
| `termix` | running, no healthcheck |
| `traefik` | running, healthy |

## Endpoint Checks

| Check | Result |
|---|---|
| Grafana `/api/health` on port `3000` | `200` |
| Prometheus `/-/ready` on port `9090` | `200` |
| Alertmanager `/-/ready` on port `9093` | `200` |
| Dozzle on port `8082` | `200` |
| Portainer on port `9000` | `200` |
| Traefik dashboard on port `8085` | `200` / redirect from root as expected |
| Traefik ping | `200` |
| node-exporter metrics | `200` |
| cAdvisor metrics | `200` |

## Warnings

- Cloudflared logs include a QUIC receive buffer warning; tunnel connections still registered successfully.
- Cloudflared public ingress still includes media hostnames, but media services were not migrated.
- Several dashboards and admin surfaces have no Traefik auth middleware attached.
- UFW is inactive; published Docker ports are reachable on all host interfaces allowed by the surrounding network.
- Backup archives are stored locally on the same host unless an external/off-host destination is added.

## Rollback

Rollback capability is preserved:

- Old Optiplex data was not deleted by this task.
- `spotify-stats` repository and Docker volumes remain on otterops.
- No Docker volumes were pruned or removed.
- No Docker images were pruned.

