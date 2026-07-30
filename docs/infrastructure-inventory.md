# OtterOps

Last reviewed: 2026-07-30

## Purpose

`otterops` owns the operational infrastructure stack for the `otterops` host. It is the local source of truth for Docker Compose orchestration, Traefik gateway configuration, Cloudflared tunnel connectivity, monitoring, logging, management tools, scheduled backups, Fail2ban, and conservative Docker cleanup.

This repo does not own media libraries, media application data, AI workloads, or the `otternet` docs portal. Traefik may route to sibling-host services, but those upstream services remain owned by their source repos.

## Ownership

| Item | Owner / Location |
|---|---|
| Source repo | `/home/otterammo/otterops` |
| Compose orchestrator | `docker-compose.yml` |
| External network declarations | `networks.yml` |
| Local secrets | `secrets/` |
| Operational docs | `docs/` |
| Architecture docs | `docs/architecture/` |
| Operations docs | `docs/operations/` |
| Reference docs | `docs/reference/` |
| Audit and migration history | `docs/history/` |
| Backup helpers | `scripts/` |
| Federated docs entrypoint | `docs/infrastructure-inventory.md` |

The root compose file includes these service stacks:

- `backup/docker-compose.yml`
- `cloudflared/docker-compose.yml`
- `docker-gc/docker-compose.yml`
- `dozzle/docker-compose.yml`
- `fail2ban/docker-compose.yml`
- `monitoring/docker-compose.yml`
- `portainer/docker-compose.yml`
- `termix/docker-compose.yml`
- `traefik/docker-compose.yml`

## Host Inventory

| Host fact | Value |
|---|---|
| Linux hostname | `otterops` |
| Tailscale MagicDNS | `otterops.husky-escalator.ts.net` |
| Tailscale IPv4 | `100.95.40.101` |
| LAN IPv4 | `10.0.0.33/24` on `eno1` |
| Default gateway | `10.0.0.1` |
| Primary Docker project | `otterops` |

Shared Docker networks are external and must already exist before deployment:

| Network | Bridge gateway | Local role |
|---|---:|---|
| `dmz-net` | `172.20.0.1/24` | Cloudflared and Traefik edge network |
| `frontend-net` | `172.20.1.1/24` | Frontend-facing gateway and selected monitoring reachability |
| `backend-net` | `172.20.2.1/24` | Backend gateway and monitoring reachability |
| `download-net` | `172.20.3.1/24` | Preserved shared download entrypoint network |
| `mgmt-net` | `172.20.4.1/24` | Monitoring and admin tooling |
| `security-net` | `172.20.5.1/24` | Security/gateway network |
| `immich-net` | `172.20.6.1/24` | Declared external network; no local otterops service currently attached |

## Service Inventory

| Service | What it does | Access / ports | Networks | Persistent paths and secrets |
|---|---|---|---|---|
| `traefik` | Reverse proxy, TLS entrypoints, dashboard, metrics, public gateway file routes | Publishes `80`, `2283`, `3000`, `3001`, `5055`, `6767`, `7878`, `8000`, `8080`, `8081`, `8082`, `8085`, `8096`, `8191`, `8989`, `9000`, `9090`, `9093`, `9696` | `dmz-net`, `frontend-net`, `backend-net`, `download-net`, `mgmt-net`, `security-net` | `traefik/config`, `traefik/logs`, Docker socket read-only |
| `cloudflared` | Cloudflare tunnel connector into Traefik | No host port; outbound tunnel only | `dmz-net` | `secrets/cloudflare_token` |
| `prometheus` | Metrics collection and alert dispatch | Traefik entrypoint `9090` | `mgmt-net`, `frontend-net`, `backend-net`, `download-net` | `monitoring/prometheus/config`, `monitoring/prometheus/data` |
| `grafana` | Dashboards for Prometheus and Loki | Traefik entrypoint `3000` | `mgmt-net`, `frontend-net` | `monitoring/grafana/config`, `monitoring/grafana/data`, `monitoring/grafana/dashboards`, `secrets/grafana_admin_password` |
| `loki` | Log storage backend | Internal `3100`; no host port or Traefik router | `mgmt-net` | `monitoring/loki-config.yml`, `monitoring/loki/data` |
| `promtail` | Docker, host, and Traefik log shipping to Loki | No host port | `mgmt-net` | `monitoring/promtail-config.yml`, `/var/log`, Docker container logs, `traefik/logs` |
| `alertmanager` | Prometheus alert receiver | Traefik entrypoint `9093` | `mgmt-net` | `monitoring/alertmanager/config`, `monitoring/alertmanager/data` |
| `cadvisor` | Container metrics | Traefik entrypoint `8081`; direct host `8888 -> 8080` | `mgmt-net` | Read-only host mounts for rootfs, Docker, sysfs, and disk metadata |
| `node-exporter` | Host metrics | Direct host `9100 -> 9100` | `mgmt-net` | Read-only host mounts for `/proc`, `/sys`, and `/` |
| `dozzle` | Container log viewer | Traefik entrypoint `8082` | `mgmt-net` | Docker socket read-only |
| `portainer` | Docker management UI | Traefik entrypoint `9000` | `mgmt-net` | `portainer/data`, Docker socket |
| `termix` | Browser terminal tool | Direct host `8083 -> 8080` | `mgmt-net` | `termix/data` |
| `fail2ban` | Traefik log monitoring and host bans | Host network; no app listener documented | host network | `fail2ban/config`, `fail2ban/fail2ban-db`, `/var/log`, `traefik/logs` |
| `autoheal` | Restarts unhealthy labeled containers | No host port | `mgmt-net`, `download-net` | Docker socket |
| `backup` | Scheduled local backups for otterops-owned config/data | No host port | `mgmt-net` | Reads service paths; writes archives under `/home/otterammo/otterops/backups/archive` |
| `docker-gc` | Conservative image/container cleanup | No host port | `mgmt-net` | Docker socket, `docker-gc/docker-gc-exclude` |

## Access Model

Traefik owns host entrypoints. Admin surfaces are reached through the Tailscale hostname with TLS and the service port:

| Service | URL |
|---|---|
| Grafana | `https://otterops.husky-escalator.ts.net:3000/` |
| Prometheus | `https://otterops.husky-escalator.ts.net:9090/` |
| Alertmanager | `https://otterops.husky-escalator.ts.net:9093/` |
| Portainer | `https://otterops.husky-escalator.ts.net:9000/` |
| Dozzle | `https://otterops.husky-escalator.ts.net:8082/` |
| cAdvisor through Traefik | `https://otterops.husky-escalator.ts.net:8081/` |
| Traefik dashboard | `https://otterops.husky-escalator.ts.net:8085/` |

Direct host publishes bypass Traefik:

| Service | URL / endpoint |
|---|---|
| Termix | `http://otterops.husky-escalator.ts.net:8083/` |
| cAdvisor direct metrics | `http://otterops.husky-escalator.ts.net:8888/` |
| node-exporter metrics | `http://otterops.husky-escalator.ts.net:9100/metrics` |

Public ingress is Cloudflared to Traefik on the `web` entrypoint. `otterops` owns the gateway route definitions in `traefik/config/public-routes.yml`; upstream services stay owned by their source repos.

| Public hostname | Traefik service | Upstream |
|---|---|---|
| `otterammo.xyz` | `public-otternet` | `http://otternet:3002` |
| `jellyfin.otterammo.xyz` | `public-jellyfin` | `http://ottermedia.husky-escalator.ts.net:8096` |
| `jellyseerr.otterammo.xyz` | `public-jellyseerr` | `http://ottermedia.husky-escalator.ts.net:5055` |

TLS configuration lives in `traefik/config/tls.yml`. The default certificate paths are `/config/certs/tailscale.crt` and `/config/certs/tailscale.key`, with `sniStrict: true`.

## Monitoring

Monitoring is local to the `monitoring/` stack:

- Prometheus scrapes `prometheus`, `node-exporter`, `cadvisor`, `traefik`, and `alertmanager`.
- Grafana uses Prometheus at `http://prometheus:9090` and Loki at `http://loki:3100`.
- Loki stores logs under `monitoring/loki/data`.
- Promtail ships `/var/log`, Docker container logs, and Traefik access logs from `traefik/logs`.

Open [Monitoring Verification](operations/monitoring-verification.md) for current dashboard and target checks.

## Backup and Recovery

The `backup` service uses `offen/docker-volume-backup` with:

| Setting | Value |
|---|---|
| Cron | `0 2 * * *` |
| Retention | `7` days |
| Archive path | `/home/otterammo/otterops/backups/archive` |
| Temp path | `/home/otterammo/otterops/backups/tmp` |
| Compression | gzip |

Scheduled backups include Traefik config/logs, Prometheus config/data, Grafana config/data/dashboards, Alertmanager config/data, Loki data, Fail2ban config/database, Portainer data, Termix data, and the Docker GC exclusion file. Media, AI, otternet, unrelated Docker volumes, and host logs outside explicit mounts are intentionally excluded.

For recovery, extract the needed archive contents into the matching repo-local bind paths, then restart the affected service. Legacy helper scripts live in `scripts/backup-all.sh` and `scripts/restore-backup.sh`; review [Backup Verification](operations/backup-verification.md) before relying on them for automated-archive restores.

## Secrets and Credentials

Secrets may be named in docs, but plaintext values must not be copied into docs.

| Secret location | Used by | Purpose |
|---|---|---|
| `secrets/cloudflare_token` | `cloudflared` | Cloudflare tunnel token |
| `secrets/grafana_admin_password` | `grafana` | Grafana admin password |
| `.env` | Compose | Local runtime values such as `TAILSCALE_HOST`, backup paths, and notification settings |

Expected permissions:

```bash
chmod 700 secrets
chmod 600 secrets/*
```

Open [Secrets](reference/secrets.md) for the reference-only secret map.

## Verification

From `otterops`:

```bash
find docs -maxdepth 3 -type f -name '*.md' | sort
test ! -d docs/superpowers
COMPOSE_ENV_FILES=port_pins,.env,version_pins docker compose config --quiet
COMPOSE_ENV_FILES=port_pins,.env,version_pins docker compose ps
```

From `otternet`, after pulling refreshed source docs:

```bash
test -f /home/otterammo/otterops/docs/infrastructure-inventory.md
docker compose up -d docs
curl -fsS http://otternet:8000/federated/otterops/infrastructure-inventory/ >/dev/null
```

Do not restore strict missing-link validation in `otternet` until both `otterops/docs` and `ottermedia/docs` are clean under the federated mount.

## Related Docs

| Need | Open next |
|---|---|
| Network topology, entrypoints, and gateway routes | [Network Architecture](architecture/network-architecture.md) |
| Cross-host naming rules | [Internal DNS Strategy](architecture/internal-dns-strategy.md) |
| Monitoring targets, dashboards, and logs | [Monitoring Verification](operations/monitoring-verification.md) |
| Backup contents, retention, and restore notes | [Backup Verification](operations/backup-verification.md) |
| Secret file map and permissions | [Secrets](reference/secrets.md) |
| Public exposure and route risk notes | [External Access Audit](history/external-access-audit.md) |
| Repo independence and migration constraints | [Independence Audit](history/independence-audit.md) |
| AI migration readiness notes | [OtterAI Migration Readiness](history/otterai-migration-readiness.md) |
| Last burn-in status and endpoint checks | [Burn-In Report](history/burn-in-report.md) |
