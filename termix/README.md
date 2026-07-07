# Termix

Web-based server management platform for SSH and related administrative access.

## Access

- `http://<SERVER_IP>:8083` by default
- Override the host port with `TERMIX_PORT` in `port_pins` or `.env`
- The Web UI admin dashboard links to `http://<TAILSCALE_HOST>:<TERMIX_PORT>` when `TAILSCALE_HOST` is set

## Configuration

- Image tag is pinned with `TERMIX_VERSION` in `version_pins`.
- Host port defaults are pinned with `TERMIX_PORT` in `port_pins`.
- Container listens on internal port `8080` via `PORT=8080`.
- Persistent data is stored in `termix/data` and mounted at `/app/data`.
- The service attaches to `mgmt-net`.

## Start/stop

```bash
docker compose up -d termix
docker compose logs -f termix
```

## Notes

- Termix is exposed directly through the host port defined by `TERMIX_PORT`; it is not routed through Traefik.
- Remote desktop support is not enabled by default. Add `guacd` only if you need that Termix feature.
