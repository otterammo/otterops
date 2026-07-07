# OtterOps External Access Audit

Date: 2026-07-06

## Summary

`otterops` uses Traefik as the main entrypoint and Cloudflared as a tunnel connector. The host firewall is permissive: UFW is inactive, nftables/iptables INPUT policy is accept, and Docker-published ports are bound to `0.0.0.0` and `::`.

Access is therefore controlled primarily by network reachability, Traefik Host/SNI rules, application authentication, and upstream Tailscale/Cloudflare policy.

## TLS

| Certificate | Subject | SAN | Validity |
|---|---|---|---|
| Tailscale cert | `otterops.husky-escalator.ts.net` | `otterops.husky-escalator.ts.net` | 2026-07-02 to 2026-09-30 |

Traefik has `sniStrict: true`, so HTTPS requests must use a configured hostname/SNI.

## Cloudflared

The tunnel is active and registered multiple QUIC connections. The tunnel configuration is supplied remotely by Cloudflare and currently advertises these ingress rules in logs:

| Hostname | Service |
|---|---|
| `otterammo.xyz` | `http://traefik:80` |
| `jellyfin.otterammo.xyz` | `http://traefik:80` |
| `jellyseerr.otterammo.xyz` | `http://traefik:80` |

Traefik owns the matching public routers in `traefik/config/public-routes.yml` through the file provider. The routes live in the gateway layer because `ottermedia` is a dedicated media appliance and should not own public ingress labels.

## Public Gateway Routes

| Public hostname | Cloudflared service | Traefik router | Upstream | Expected response |
|---|---|---|---|---|
| `otterammo.xyz` | `http://traefik:80` | `public-otternet` | `http://otternet:3002` | Public custom Web UI |
| `jellyfin.otterammo.xyz` | `http://traefik:80` | `public-jellyfin` | `http://ottermedia.husky-escalator.ts.net:8096` | Jellyfin, redirects `/` to `/web/` |
| `jellyseerr.otterammo.xyz` | `http://traefik:80` | `public-jellyseerr` | `http://ottermedia.husky-escalator.ts.net:5055` | Jellyseerr, redirects `/` to `/login` |

`ottermedia.husky-escalator.ts.net` is the canonical Tailscale MagicDNS record for the logical `ottermedia` host. It is used instead of a raw Tailscale IP for public gateway upstreams.

`http://otternet` remains the local intranet Homepage served by Caddy. The public apex domain intentionally bypasses Caddy/Homepage and points to the custom Web UI container on `otternet:3002`.

## Traefik Routes

| Service | EntryPoint / port | Host rule | Auth observed | Classification |
|---|---:|---|---|---|
| Grafana | `grafana` / `3000` | `otterops.husky-escalator.ts.net` | Grafana login, anonymous disabled | tailnet/LAN reachable |
| Prometheus | `prometheus` / `9090` | `otterops.husky-escalator.ts.net` | no app auth | tailnet/LAN reachable |
| Alertmanager | `alertmanager` / `9093` | `otterops.husky-escalator.ts.net` | no app auth | tailnet/LAN reachable |
| Dozzle | `dozzle` / `8082` | `otterops.husky-escalator.ts.net` | no app auth in compose | tailnet/LAN reachable |
| Portainer | `portainer` / `9000` | `otterops.husky-escalator.ts.net` | Portainer login | tailnet/LAN reachable |
| cAdvisor | `cadvisor` / `8081` | `otterops.husky-escalator.ts.net` | no app auth | tailnet/LAN reachable |
| Traefik dashboard | `traefik` / `8085` | `otterops.husky-escalator.ts.net` | no middleware auth in labels | tailnet/LAN reachable |
| Public custom Web UI | `web` / `80` | `otterammo.xyz` | no app auth for landing page; admin password for `/admin` | public via Cloudflared |
| Jellyfin public | `web` / `80` | `jellyfin.otterammo.xyz` | Jellyfin app auth | public via Cloudflared |
| Jellyseerr public | `web` / `80` | `jellyseerr.otterammo.xyz` | Jellyseerr/Jellyfin app auth | public via Cloudflared |

## Direct Host Publishes

| Service | Host port | Binding | Auth observed | Classification |
|---|---:|---|---|---|
| Traefik entrypoints | many, including `80`, `3000`, `8000`, `8080-8082`, `8085`, `9000`, `9090`, `9093` | `0.0.0.0` and `::` | per routed service | LAN/tailnet reachable |
| cAdvisor direct metrics | `8888` | `0.0.0.0` and `::` | no app auth | LAN/tailnet reachable |
| node-exporter direct metrics | `9100` | `0.0.0.0` and `::` | no app auth | LAN/tailnet reachable |
| Termix direct app | `8083` | `0.0.0.0` and `::` | app-dependent | LAN/tailnet reachable |

## Internal / Local Only

| Service | Reason |
|---|---|
| Loki | no host port, no Traefik router |
| Promtail | no host port, no Traefik router |
| Autoheal | no host port, no Traefik router |
| Backup | no host port, no Traefik router |
| Docker GC | no host port, no Traefik router |
| Cloudflared | no Traefik router; outbound tunnel connector |
| Fail2ban | host network but no app listener |

## Warnings

- UFW is inactive and Docker exposes published ports on all interfaces.
- Prometheus, Alertmanager, Dozzle, cAdvisor, node-exporter, and Traefik dashboard do not have an authentication middleware in the current compose labels.
- `traefik/config/middlewares.yml` references `authelia@docker`, but no Authelia service is present in this repo and no route labels attach that middleware.
- Direct `8888` and `9100` metrics ports bypass Traefik/TLS.

## Recommendations

- Add an explicit host firewall or Docker `DOCKER-USER` policy when ready.
- Add authentication middleware for Prometheus, Alertmanager, Dozzle, cAdvisor, and Traefik dashboard.
- Prefer routing metrics through authenticated Traefik routes or restricting direct metrics ports to the tailnet/LAN.
- Keep public media routes in `traefik/config/public-routes.yml` or a gateway-owned successor, not in media container labels.
