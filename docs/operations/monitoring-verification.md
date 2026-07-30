# OtterOps Monitoring Verification

Date: 2026-07-06

## Prometheus Targets

All required targets are up:

| Job | Scrape URL | Health |
|---|---|---|
| `prometheus` | `http://localhost:9090/metrics` | up |
| `node-exporter` | `http://node-exporter:9100/metrics` | up |
| `cadvisor` | `http://cadvisor:8080/metrics` | up |
| `traefik` | `http://traefik:9090/metrics` | up |
| `alertmanager` | `http://alertmanager:9093/metrics` | up |

The Alertmanager scrape job was added during finalization because it was missing after initial migration.

## Grafana

Grafana health returned `database: ok`.

Provisioned datasources:

| Name | Type | URL |
|---|---|---|
| Prometheus | `prometheus` | `http://prometheus:9090` |
| Loki | `loki` | `http://loki:3100` |

Dashboards available through the Grafana API:

| Dashboard |
|---|
| Media Stack Overview - Dynamic |
| Node Exporter Full |
| Traefik Official Standalone Dashboard |

## Loki And Logs

Promtail is healthy and ships:

- `/var/log`
- Docker container logs from `/var/lib/docker/containers`
- Traefik access logs from `traefik/logs`

## Future Scrape Targets

These should be added after the related host migrations, not during this task:

| Future host | Suggested targets |
|---|---|
| `ottermedia` | node-exporter, cAdvisor, Traefik if present, media app exporters where available |
| `otterai` | node-exporter, cAdvisor, Open WebUI health/metrics if available, Ollama/runtime metrics if added |
| `otternet` | node-exporter, cAdvisor, gateway/router metrics, Traefik if present |

