# OtterOps

Operational infrastructure for the homelab host.

## Services

- Traefik
- Cloudflared
- Prometheus
- Grafana
- cAdvisor
- Node Exporter
- Alertmanager
- Loki
- Promtail
- Autoheal
- Dozzle
- Portainer
- Termix
- Fail2ban
- Docker GC
- Backup

## Layout

- `docker-compose.yml`: root compose entrypoint
- `networks.yml`: external shared Docker networks
- service directories at repo root
- `docs/`: operations documentation
- `scripts/`: backup and restore helpers
- `secrets/`: local secrets, not committed

## Required Files

```bash
cp .env.example .env
mkdir -p secrets
chmod 700 secrets
printf '%s' '<cloudflare-token>' > secrets/cloudflare_token
printf '%s' '<grafana-admin-password>' > secrets/grafana_admin_password
chmod 600 secrets/*
```

Review `port_pins` and `version_pins` before deployment.

## Networks

This repo uses shared external Docker networks. Create them once on the host before deploying:

```bash
docker network create --subnet 172.20.0.0/24 --gateway 172.20.0.1 dmz-net
docker network create --subnet 172.20.1.0/24 --gateway 172.20.1.1 --internal frontend-net
docker network create --subnet 172.20.2.0/24 --gateway 172.20.2.1 backend-net
docker network create --subnet 172.20.3.0/24 --gateway 172.20.3.1 download-net
docker network create --subnet 172.20.4.0/24 --gateway 172.20.4.1 mgmt-net
docker network create --subnet 172.20.5.0/24 --gateway 172.20.5.1 security-net
docker network create --subnet 172.20.6.0/24 --gateway 172.20.6.1 --internal immich-net
```

If a network already exists, do not recreate it.

## Deploy

```bash
export COMPOSE_ENV_FILES=port_pins,.env,version_pins
docker compose config --quiet
docker compose up -d
```

## Update

```bash
export COMPOSE_ENV_FILES=port_pins,.env,version_pins
docker compose pull
docker compose up -d
```

## Backup And Restore

The `backup` service backs up otterops-owned configs and data only. Its archive destination is configured with `BACKUP_DESTINATION`.

Manual backup:

```bash
./scripts/backup-all.sh
```

Manual restore:

```bash
./scripts/restore-backup.sh <backup-file>
```

## Ports

Port defaults are in `port_pins`. Traefik owns shared host entrypoints for media, ops, and otternet routes.

## Health Checks

```bash
export COMPOSE_ENV_FILES=port_pins,.env,version_pins
docker compose ps
```

Admin endpoints to verify include Grafana, Prometheus, Alertmanager, cAdvisor, Dozzle, Portainer, Termix, and the Traefik dashboard.

## Documentation

- Network architecture: `docs/architecture/network-architecture.md`
- Secrets reference: `docs/reference/secrets.md`
- Repository independence report: `docs/history/independence-audit.md`
