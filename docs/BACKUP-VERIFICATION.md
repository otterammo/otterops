# OtterOps Backup Verification

Date: 2026-07-06

## Service

Backups are handled by `offen/docker-volume-backup` in the `backup` service.

Runtime log confirms the schedule was loaded:

```text
Successfully scheduled backup from environment with expression 0 2 * * *
```

## Schedule And Retention

| Setting | Value |
|---|---|
| Cron | `0 2 * * *` |
| Retention | `7` days |
| Destination | `/home/otterammo/otterops/backups/archive` |
| Temp dir | `/home/otterammo/otterops/backups/tmp` |
| Compression | gzip |

## Included In Scheduled Backups

| Source | Archive path |
|---|---|
| `traefik/config` | `traefik-config` |
| `traefik/logs` | `traefik-logs` |
| `monitoring/prometheus/config` | `prometheus-config` |
| `monitoring/prometheus/data` | `prometheus-data` |
| `monitoring/grafana/config` | `grafana-config` |
| `monitoring/grafana/data` | `grafana-data` |
| `monitoring/grafana/dashboards` | `grafana-dashboards` |
| `monitoring/alertmanager/config` | `alertmanager-config` |
| `monitoring/alertmanager/data` | `alertmanager-data` |
| `monitoring/loki/data` | `loki-data` |
| `fail2ban/config` | `fail2ban-config` |
| `fail2ban/fail2ban-db` | `fail2ban-db` |
| `portainer/data` | `portainer-data` |
| `termix/data` | `termix-data` |
| `docker-gc/docker-gc-exclude` | `docker-gc-exclude` |

## Intentionally Excluded

- Media service data and media libraries.
- AI service data.
- Otternet gateway data.
- Host-level logs outside mounted backup paths.
- Docker volumes from unrelated projects.
- SQLite WAL/SHM/journal files matching the configured exclude regexp.

## Restore Procedure

Manual restore documentation exists in `scripts/restore-backup.sh`, but it is oriented toward manual backups produced by `scripts/backup-all.sh`. Automated archives from `offen/docker-volume-backup` should be restored by extracting the relevant archive contents into the matching repo paths before restarting affected services.

## Warnings

- The automated archive filename still uses the legacy prefix `media-server-backup-%Y%m%d-%H%M%S.tar.gz`; behavior was not changed during finalization.
- The backup destination is local to the otterops host. Add an off-host copy target before considering backups complete for disaster recovery.

