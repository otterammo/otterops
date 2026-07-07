# Backup

Scheduled otterops backups using `offen/docker-volume-backup`.

## What Gets Backed Up

- Traefik config and logs
- Prometheus config and data
- Grafana config, dashboards, and data
- Alertmanager config and data
- Loki data
- Fail2ban config and database
- Portainer data
- Termix data
- Docker GC exclude file

Media service backups are intentionally not mounted from this repository.

## Schedule And Retention

- `BACKUP_CRON` default: `0 2 * * *`
- `BACKUP_RETENTION_DAYS` default: `7`
- `BACKUP_DESTINATION` default: `/mnt/external/backups`
- `BACKUP_TEMP_DIR` default: `/mnt/external/backup/.tmp`
- Archive name: `media-server-backup-%Y%m%d-%H%M%S.tar.gz`

## Requirements

- Backup destination exists and is writable on the host.
- Docker socket is mounted read-only for container coordination.

## Start/stop

```bash
docker compose up -d backup
docker compose logs -f backup
```
