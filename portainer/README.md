# Portainer

Docker container management UI for the local host.

## Access
- `https://<TAILSCALE_HOST>:9000` (Traefik entrypoint `portainer`)

## Configuration
- Image tag is pinned with `PORTAINER_VERSION` in `version_pins`.
- Data is stored in `portainer/data` and mounted at `/data`.
- Portainer connects to the local Docker daemon through `/var/run/docker.sock`.
- Initial setup happens in the web UI on first launch.

## Environment
- `TZ`
- `TAILSCALE_HOST`

## Start/stop
```bash
docker compose up -d portainer
docker compose logs -f portainer
```

## Notes
- The stock Portainer image is scratch-based, so the stack checks container uptime instead of a native health endpoint.
- Edge Agent support is not routed through Traefik in this stack. Add a dedicated TCP exposure for port `8000` if you need it.
