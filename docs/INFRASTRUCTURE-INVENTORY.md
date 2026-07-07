# OtterOps Infrastructure Inventory

Date: 2026-07-06
Host: `otterops.husky-escalator.ts.net` (`100.95.40.101`, LAN `10.0.0.33`)

This is the authoritative inventory for services owned by the `otterops` repository. Media, AI, and otternet workloads are not owned by this stack.

## Shared Docker Networks

| Network | Subnet | Gateway | Internal | Purpose |
|---|---:|---:|---:|---|
| `dmz-net` | `172.20.0.0/24` | `172.20.0.1` | no | Cloudflared and Traefik edge network |
| `frontend-net` | `172.20.1.0/24` | `172.20.1.1` | yes | Frontend-facing app network |
| `backend-net` | `172.20.2.0/24` | `172.20.2.1` | no | Backend service and Traefik network |
| `download-net` | `172.20.3.0/24` | `172.20.3.1` | no | Reserved shared download network |
| `mgmt-net` | `172.20.4.0/24` | `172.20.4.1` | no | Monitoring and admin tools |
| `security-net` | `172.20.5.0/24` | `172.20.5.1` | no | Security tooling and Traefik |
| `immich-net` | `172.20.6.0/24` | `172.20.6.1` | yes | Reserved for future/non-ops image services |

## Services

| Service | Purpose | Ports | Networks | Persistent volumes / binds | Backup | Health / readiness | Dependencies |
|---|---|---|---|---|---|---|---|
| `traefik` | Reverse proxy, TLS entrypoints, dashboard, metrics | Publishes `80`, `2283`, `3000`, `3001`, `5055`, `6767`, `7878`, `8000`, `8080`, `8081`, `8082`, `8085`, `8096`, `8191`, `8989`, `9000`, `9090`, `9093`, `9696` | `dmz-net`, `frontend-net`, `backend-net`, `download-net`, `mgmt-net`, `security-net` | `traefik/config`, `traefik/logs`, Docker socket read-only | config and logs backed up | `traefik healthcheck --ping`; `http://127.0.0.1/ping` | Docker socket, TLS cert files |
| `cloudflared` | Cloudflare tunnel connector | no host ports; tunnel metrics inside container | `dmz-net` | `secrets/cloudflare_token` | token included in repo backup only if secrets are backed up manually; not in scheduled backup mounts | `cloudflared --version`; tunnel registered connections | `traefik` |
| `prometheus` | Metrics collection and alert dispatch | served by Traefik entrypoint `9090` | `mgmt-net`, `frontend-net`, `backend-net`, `download-net` | `monitoring/prometheus/config`, `monitoring/prometheus/data` | config and data backed up | `/-/ready`, compose healthcheck on `127.0.0.1:9090` | `alertmanager`, scrape targets |
| `grafana` | Dashboards for Prometheus and Loki | served by Traefik entrypoint `3000` | `mgmt-net`, `frontend-net` | `monitoring/grafana/config`, `monitoring/grafana/data`, `monitoring/grafana/dashboards` | config, data, dashboards backed up | `/api/health` | `prometheus`, `loki`, `grafana_admin_password` secret |
| `loki` | Log storage backend for Grafana | internal `3100` only | `mgmt-net` | `monitoring/loki-config.yml`, `monitoring/loki/data` | data backed up | `loki -verify-config` | none |
| `promtail` | Docker/system/Traefik log shipping to Loki | no host ports | `mgmt-net` | `monitoring/promtail-config.yml`, `/var/log`, Docker container logs, `traefik/logs` | config backed up as part of repo; host logs excluded | config syntax check | `loki` |
| `alertmanager` | Receives Prometheus alerts and sends notifications | served by Traefik entrypoint `9093` | `mgmt-net` | `monitoring/alertmanager/config`, `monitoring/alertmanager/data` | config and data backed up | `/-/ready`, compose healthcheck on `127.0.0.1:9093` | Prometheus |
| `cadvisor` | Container metrics | direct host `8888 -> 8080`; Traefik entrypoint `8081` | `mgmt-net` | read-only host mounts: `/`, `/var/run`, `/sys`, `/var/lib/docker`, `/dev/disk` | no persistent app data | `/healthz`; Prometheus target `cadvisor` | Docker host |
| `node-exporter` | Host metrics | direct host `9100` | `mgmt-net` | read-only host mounts: `/proc`, `/sys`, `/` | no persistent app data | root metrics endpoint; Prometheus target `node-exporter` | Docker host |
| `dozzle` | Container log viewer | served by Traefik entrypoint `8082` | `mgmt-net` | Docker socket read-only | no persistent app data | `/dozzle healthcheck` | Docker socket |
| `portainer` | Docker management UI | served by Traefik entrypoint `9000`; container also exposes `8000`, `9443` internally | `mgmt-net` | `portainer/data`, Docker socket | data backed up | no container healthcheck | Docker socket |
| `termix` | Browser terminal tool | direct host `8083 -> 8080` | `mgmt-net` | `termix/data` | data backed up | no container healthcheck | none |
| `fail2ban` | Traefik log monitoring and bans | host network | host network | `fail2ban/config`, `fail2ban/fail2ban-db`, `/var/log`, `traefik/logs` | config and DB backed up | `fail2ban-client ping` | Traefik logs |
| `autoheal` | Restarts unhealthy labeled containers | no host ports | `mgmt-net`, `download-net` | Docker socket | no persistent app data | no container healthcheck | Docker socket |
| `backup` | Scheduled config/data backups | no host ports | `mgmt-net` | read-only mounts for otterops data; archive at `/home/otterammo/otterops/backups/archive`; temp at `/home/otterammo/otterops/backups/tmp` | owns scheduled backup output | no container healthcheck; logs show schedule loaded | Docker socket read-only |
| `docker-gc` | Conservative Docker cleanup | no host ports | `mgmt-net` | Docker socket, `docker-gc/docker-gc-exclude` | exclude file backed up | no container healthcheck | Docker socket |

## Non-Owned Services Observed On Host

| Service / project | Status after cleanup | Notes |
|---|---|---|
| `spotify-stats` | stopped | Repository and named volumes preserved; freed ports `3000` and `8000` |
| `homeassistant` | running | Not owned by otterops |

