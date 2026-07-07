# Traefik

Reverse proxy and edge router for the media stack.

## Entry points
| Entry point | Port | Purpose |
| --- | --- | --- |
| web | 80 | Public HTTP entry point |
| jellyfin | 8096 | Jellyfin |
| jellyseerr | 5055 | Jellyseerr |
| sonarr | 8989 | Sonarr |
| radarr | 7878 | Radarr |
| prowlarr | 9696 | Prowlarr |
| bazarr | 6767 | Bazarr |
| qbittorrent | 8080 | qBittorrent Web UI |
| grafana | 3000 | Grafana |
| prometheus | 9090 | Prometheus |
| alertmanager | 9093 | Alertmanager |
| web-ui | 3001 | Web UI |
| cadvisor | 8081 | cAdvisor |
| dozzle | 8082 | Dozzle |
| portainer | 9000 | Portainer |
| traefik | 8085 | Traefik dashboard |

## Configuration
- Dynamic config: `traefik/config/middlewares.yml`, `traefik/config/tls.yml`, `traefik/config/public-routes.yml`
- TLS certificates: `traefik/config/certs`
- Access logs: `traefik/logs/access.log`

## Public routes

Cloudflared receives the public hostnames from Cloudflare-managed tunnel ingress and forwards them to `http://traefik:80` on `dmz-net`.

`traefik/config/public-routes.yml` owns the gateway routes:

| Hostname | Upstream | Notes |
| --- | --- | --- |
| `otterammo.xyz` | `http://otternet:3002` | Public custom Web UI on the `otternet` host |
| `jellyfin.otterammo.xyz` | `http://ottermedia.husky-escalator.ts.net:8096` | `ottermedia` Jellyfin over Tailscale |
| `jellyseerr.otterammo.xyz` | `http://ottermedia.husky-escalator.ts.net:5055` | `ottermedia` Jellyseerr over Tailscale |

These public routes are intentionally file-provider routes owned by the gateway/Traefik layer. Do not re-add app-specific public Traefik labels to the `ottermedia` media containers unless the gateway route is not viable.

`http://otternet` is the local intranet Homepage through Caddy. `https://otterammo.xyz` is the public custom Web UI and is routed directly to `otternet:3002`.

## Access
- Dashboard: `https://<TAILSCALE_HOST>:8085`
- Portainer: `https://<TAILSCALE_HOST>:9000`
- Public HTTP: port `80` for Cloudflared/public routes

## TLS
- Private Tailscale routes use the certificate files in `traefik/config/certs/tailscale.crt` and `traefik/config/certs/tailscale.key`.
- See `traefik/CERTS.md` for expiry checks and rotation steps.

## Requirements
- Docker socket mounted read-only at `/var/run/docker.sock`
- Networks: `dmz-net`, `frontend-net`, `backend-net`, `security-net`, `download-net`, `mgmt-net`

## Start/stop
```bash
docker compose up -d
docker compose logs -f traefik
```
