# OtterOps Network Architecture

Last reviewed: 2026-07-30

## Overview

`otterops` runs the operations and gateway stack for `otterops.husky-escalator.ts.net`. The stack uses Docker Compose, externally managed Docker bridge networks, Traefik entrypoints, Cloudflared public ingress, and Tailscale MagicDNS for cross-host access.

Traefik still publishes entrypoints for several sibling-stack services so existing ports and routes remain stable. That does not make `otterops` the owner of media, AI, or `otternet` application data.

## Host Boundary

| Item | Value |
|---|---|
| Hostname | `otterops` |
| Tailscale MagicDNS | `otterops.husky-escalator.ts.net` |
| Tailscale IPv4 | `100.95.40.101` |
| LAN IPv4 | `10.0.0.33/24` |
| Primary LAN interface | `eno1` |
| Default gateway | `10.0.0.1` |

## Topology

```mermaid
graph TB
    PUBLIC[Public users]
    TAILNET[Tailscale and LAN users]
    CF[Cloudflare]
    CFD[cloudflared<br/>dmz-net]
    TR[Traefik<br/>dmz/frontend/backend/download/mgmt/security]
    OPS[Local ops services<br/>Grafana, Prometheus, Alertmanager,<br/>Dozzle, Portainer, cAdvisor]
    DIRECT[Direct host publishes<br/>Termix, node-exporter, cAdvisor]
    OTTERNET[otternet upstream<br/>otternet:3002]
    OTTERMEDIA[ottermedia upstream<br/>ottermedia.husky-escalator.ts.net]

    PUBLIC --> CF --> CFD --> TR
    TAILNET --> TR
    TAILNET --> DIRECT
    TR --> OPS
    TR --> OTTERNET
    TR --> OTTERMEDIA
```

## Docker Networks

All networks in `networks.yml` are external. Create them before starting the stack; do not delete or recreate shared networks during normal maintenance.

| Network | Bridge gateway | Current otterops members | Purpose |
|---|---:|---|---|
| `dmz-net` | `172.20.0.1/24` | `traefik`, `cloudflared` | Public tunnel edge and reverse proxy ingress |
| `frontend-net` | `172.20.1.1/24` | `traefik`, `grafana`, `prometheus` | Frontend-adjacent gateway and monitoring reachability |
| `backend-net` | `172.20.2.1/24` | `traefik`, `prometheus` | Backend gateway and monitoring reachability |
| `download-net` | `172.20.3.1/24` | `traefik`, `prometheus`, `autoheal` | Preserved shared download entrypoint network |
| `mgmt-net` | `172.20.4.1/24` | `traefik`, `prometheus`, `grafana`, `alertmanager`, `loki`, `promtail`, `cadvisor`, `node-exporter`, `dozzle`, `portainer`, `termix`, `backup`, `docker-gc`, `autoheal` | Monitoring and administration |
| `security-net` | `172.20.5.1/24` | `traefik` | Security/gateway segment |
| `immich-net` | `172.20.6.1/24` | none | Declared for shared compatibility; no current local otterops service |

`fail2ban` uses host networking so it can inspect host logs and apply host-level bans.

## Traefik Entrypoints

Traefik owns host entrypoints and must keep the existing ports unless an explicit migration is planned.

| Host port | Entrypoint | Current local route or role |
|---:|---|---|
| `80` | `web` | Cloudflared public routes from `traefik/config/public-routes.yml` |
| `2283` | `immich` | Preserved shared entrypoint; no local otterops container route |
| `3000` | `grafana` | Grafana |
| `3001` | `web-ui` | Preserved gateway entrypoint; no local otterops container route |
| `5055` | `jellyseerr` | Preserved media entrypoint; public route forwards to `ottermedia` |
| `6767` | `bazarr` | Preserved media entrypoint; no local otterops container route |
| `7878` | `radarr` | Preserved media entrypoint; no local otterops container route |
| `8000` | `tunarr` | Preserved media entrypoint; no local otterops container route |
| `8080` | `qbittorrent` | Preserved media entrypoint; no local otterops container route |
| `8081` | `cadvisor` | cAdvisor through Traefik |
| `8082` | `dozzle` | Dozzle |
| `8085` | `traefik` | Traefik dashboard |
| `8096` | `jellyfin` | Preserved media entrypoint; public route forwards to `ottermedia` |
| `8191` | `flaresolverr` | Preserved media entrypoint; no local otterops container route |
| `8989` | `sonarr` | Preserved media entrypoint; no local otterops container route |
| `9000` | `portainer` | Portainer |
| `9090` | `prometheus` | Prometheus and Traefik metrics entrypoint |
| `9093` | `alertmanager` | Alertmanager |
| `9696` | `prowlarr` | Preserved media entrypoint; no local otterops container route |

TLS is configured by `traefik/config/tls.yml` with `sniStrict: true` and the Tailscale certificate files mounted at `/config/certs/tailscale.crt` and `/config/certs/tailscale.key`.

## Public Gateway Routes

Cloudflared connects to Traefik on `dmz-net`. Public routing is declared in `traefik/config/public-routes.yml`.

| Public hostname | Traefik router | Upstream | Owner of upstream workload |
|---|---|---|---|
| `otterammo.xyz` | `public-otternet` | `http://otternet:3002` | `otternet` |
| `jellyfin.otterammo.xyz` | `public-jellyfin` | `http://ottermedia.husky-escalator.ts.net:8096` | `ottermedia` |
| `jellyseerr.otterammo.xyz` | `public-jellyseerr` | `http://ottermedia.husky-escalator.ts.net:5055` | `ottermedia` |

The `public-chain` middleware applies global rate limiting and security headers. It does not add application authentication; authentication is handled by the upstream applications where present.

## Local Admin Routes

Admin and monitoring services use Traefik labels with ``Host(`otterops.husky-escalator.ts.net`)`` and their dedicated entrypoints.

| Service | Port | Upstream container port | Notes |
|---|---:|---:|---|
| Grafana | `3000` | `3000` | Uses `secrets/grafana_admin_password` |
| Prometheus | `9090` | `9090` | Also receives Traefik metrics |
| Alertmanager | `9093` | `9093` | Receives Prometheus alerts |
| cAdvisor | `8081` | `8080` | Also directly published on host `8888` |
| Dozzle | `8082` | `8080` | Docker socket read-only |
| Portainer | `9000` | `9000` | Docker socket and `portainer/data` |
| Traefik dashboard | `8085` | `api@internal` | Router service is Traefik internal API |

The current compose labels do not attach the `admin-chain` middleware to these local admin routes. See [External Access Audit](../history/external-access-audit.md) before broadening reachability.

## Direct Host Publishes

These ports bypass Traefik and TLS:

| Service | Host port | Container port | Use |
|---|---:|---:|---|
| `termix` | `8083` | `8080` | Browser terminal |
| `cadvisor` | `8888` | `8080` | Direct cAdvisor metrics/UI |
| `node-exporter` | `9100` | `9100` | Host metrics |

## Monitoring Flow

Prometheus runs on `mgmt-net` and is also attached to `frontend-net`, `backend-net`, and `download-net` for scrape reachability. Current local scrape targets include:

- `prometheus` at `http://localhost:9090/metrics`
- `node-exporter` at `http://node-exporter:9100/metrics`
- `cadvisor` at `http://cadvisor:8080/metrics`
- `traefik` at `http://traefik:9090/metrics`
- `alertmanager` at `http://alertmanager:9093/metrics`

Grafana reads Prometheus at `http://prometheus:9090` and Loki at `http://loki:3100`. Promtail ships host logs, Docker container logs, and Traefik access logs to Loki.

## Operational Checks

From `otterops`:

```bash
COMPOSE_ENV_FILES=port_pins,.env,version_pins docker compose config --quiet
COMPOSE_ENV_FILES=port_pins,.env,version_pins docker compose ps
```

Network-specific checks:

```bash
docker network inspect dmz-net frontend-net backend-net download-net mgmt-net security-net immich-net
curl -kfsS https://otterops.husky-escalator.ts.net:3000/api/health
curl -fsS http://otterops.husky-escalator.ts.net:9100/metrics >/dev/null
```

## Related Docs

- [Infrastructure Inventory](../infrastructure-inventory.md)
- [External Access Audit](../history/external-access-audit.md)
- [Monitoring Verification](../operations/monitoring-verification.md)
- [Internal DNS Strategy](internal-dns-strategy.md)
